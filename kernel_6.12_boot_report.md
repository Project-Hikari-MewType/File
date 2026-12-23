# MT6991 (`dash`) — Kernel 6.12 Bringup Test Report

## Environment & Test Target
- **Device:** Xiaomi `dash` (`MT6991`, 12 GiB DRAM, SKhynix UFS 4.10 `HN8T171EJKX151`, panel `panel-p10u-42-02-0a-dsc-vdo` 1280×2772)
- **Kernel Build:** `6.12.122-android16-7-Hikari_MewType` (`#1 SMP PREEMPT`, clang 18.0.0, commit/build `ad7cb98a5a70a778599b5e21dd408165e19ee3f9`)
- **Boot Target:** Recovery ramdisk (`vendor_boot` `ramdisk[1]`, `type=2`, `name=recovery`)
- **Logs Collected:** `console-ramoops-0`, `dmesg-ramoops-0`, `dmesg-ramoops-1`, `expdb.img`

---

## Summary of Current Boot Status

After repacking `vendor_boot.img` with the fixed `mrdump.ko` in **both** ramdisks, the kernel now gets through all 161 first-stage recovery modules, starts second-stage `init` (`1.279s`), starts `servicemanager`/`healthd`, and launches `/system/bin/recovery` (`2.016s`).

It then hits a **fatal kernel NULL pointer dereference at `10.725s`** caused by **`tinysys-scmi.ko` failing Linux 6.12 SCMI vendor protocol validation**.

---

## 1. Fatal Crash — `tinysys-scmi` Missing `vendor_id` → `ise_lpm` NULL Dereference (P0)

### Log Excerpt (`console-ramoops-0` / `dmesg-ramoops-0`)
```text
[    0.447166][   T13] arm-scmi arm-scmi.0.auto: SCMI Protocol v1.0 'mtk:mtk' Firmware version 0x5353504d
[    0.447322][   T13] scmi_module: missing vendor_id for protocol 0x80
[    0.447333][   T13] scmi_module: SCMI Protocol 0x80 not found!
... (repeats 100+ times during boot) ...

[   10.725000][   T85] Unable to handle kernel NULL pointer dereference at virtual address 0000000000000000
[   10.725070][   T85] Internal error: Oops: 0000000096000005 [#1] PREEMPT SMP
[   10.725398][   T85] CPU: 7 UID: 0 PID: 85 Comm: kworker/u32:2 Tainted: G        W  O
[   10.725418][   T85] Workqueue: ISE_LPM_WQ ise_lpm_work_handle [ise_lpm]
[   10.725443][   T85] pc : ise_lpm_work_handle+0x44/0x470 [ise_lpm]
[   10.725453][   T85] lr : ise_lpm_work_handle+0x38/0x470 [ise_lpm]
[   10.725535][   T85] x0 : 0000000000000000
[   10.725542][   T85] Call trace:
[   10.725546][   T85]  ise_lpm_work_handle+0x44/0x470 [ise_lpm]
[   10.725555][   T85]  process_scheduled_works+0x1c8/0x94c
[   10.725570][   T85]  worker_thread+0x1b0/0x4c8
[   10.725602][   T85] Code: 97fee2e2 f90062a0 d0000021 91058421 (f9400008)
[   10.755850][   T85] Kernel panic - not syncing: Oops: Fatal exception
```

### Root Cause
1. In Linux **6.12**, `drivers/firmware/arm_scmi/driver.c` (`scmi_vendor_protocol_check`) strictly requires a non-empty `.vendor_id` in `struct scmi_protocol` for any vendor protocol (`id >= 0x80`).
2. `tinysys-scmi.ko`'s `scmi_tinysys_protocol` registers `.id = 0x80` with `.vendor_id = NULL`, so registration is rejected and `scmi_tinysys_probe()` never executes.
3. At `10.725s`, `ise_lpm_work_handle()` calls `get_scmi_tinysys_info()` (`+0x34`), receives `NULL` (`x0 = 0`), and immediately dereferences `_tinfo->sdev` (`ldr x8, [x0]` at `+0x44`) without checking for `NULL`.

### Recommended Fix
1. **In `tinysys-scmi`** (where `scmi_tinysys_protocol` is defined), set `.vendor_id` matching the `'mtk:mtk'` firmware string reported by `arm-scmi`:
   ```c
   const struct scmi_protocol scmi_tinysys_protocol = {
       .id = SCMI_PROTOCOL_TINYSYS, /* 0x80 */
       .owner = THIS_MODULE,
       .vendor_id = "mtk",
       .sub_vendor_id = "mtk",
       ...
   };
   ```
2. **In `drivers/misc/mediatek/ise_lpm/ise_lpm.c` (`ise_lpm_work_handle`):** add a `NULL` check after `get_scmi_tinysys_info()`:
   ```c
   _tinfo = get_scmi_tinysys_info();
   if (!_tinfo || !_tinfo->sdev)
       return;
   ```

---

## 2. Packaging Issue — `mrdump.ko` Fix Must Be Synced to Both `vendor_boot` Ramdisks (P0)

- The earlier `0.417s` boot crash (`Modules: module mrdump: unsupported RELA relocation: 311` = `R_AARCH64_ADR_GOT_PAGE` on 6 undefined `__weak` `kallsyms_*` symbols in `mrdump_cblock_late_init`) was **successfully fixed** in the updated `mrdump.ko` (`147064` bytes, `0` GOT relocs).
- **Packaging bug:** In the rebuilt `vendor_boot.img`, only **`ramdisk[0]`** (default boot, `type=1`) received the updated `mrdump.ko` (and rebuilt `pkvm_*.ko`). **`ramdisk[1]`** (`recovery`, `type=2`) still contained the old `146336`-byte `mrdump.ko` with 12 GOT relocations.
- **Action:** Ensure the build/repack pipeline updates `lib/modules/` in **both** `vendor_ramdisk00` (default) and `vendor_ramdisk01` (`recovery`).

---

## 3. Secondary Bringup Issues Observed in `console-ramoops-0`

### A. UFS (`16810000.ufshci`) Never Probed (P1)
- `initcall_blacklist=ufshcd_core_init` is on cmdline; `ufs_wlun_bootstrap.ko`, `phy-mtk-ufs.ko`, and `ufs-mediatek-mod-ise.ko` all loaded cleanly, yet `16810000.ufshci` emitted no probe output and no `/dev/block/sd*` devices appeared.
- Resulting userspace failures:
  ```text
  [    1.178264][    T1] init: Failed to open device-mapper: No such file or directory
  [    1.178276][    T1] init: DM_DEV_STATUS failed for system_ext_a: Bad file descriptor
  [    7.008538][    T1] init: wait for '/dev/block/mapper/preloader_raw_a' timed out and took 5008ms
  ```
- **Action:** Check if `16810000.ufshci` is deferred waiting on `ise_lpm` / `tinysys-scmi` (which `ufs-mediatek-mod-ise` depends on) or another regulator/clock supplier once `tinysys-scmi` is fixed.

### B. USB Type-C Role Detection (ADB) & Battery Missing in Recovery (P1)
- `mtu3` probed expecting `usb psy: mtk-master-charger` and `typec: rt-pd-manager`, then immediately dropped the port (`ssusb_mode_sw_work_v2: host to none` → `mtu3 16701000.usb0: port off`), and `healthd` logged `No battery devices found`.
- **Cause:** `tcpc_class.ko`, `tcpc_mt6379.ko`, `rt_pd_manager.ko`, `mt6379-chg.ko`, and `mt6379-battery.ko` are **present** in `ramdisk[1]`'s `lib/modules/`, but **missing from `ramdisk[1]`'s `modules.load`** (`161` lines, ending at `extdev_io_class`; compare with `ramdisk[0]`'s `243` lines).
- **Action:** Add the Type-C / PD / charger / battery modules to recovery's `modules.load` so USB gadget/ADB and `healthd` work in recovery.

### C. Display Artifacts (Vertical Green/Blue Stripes → Black Screen) (P1)
- Observed behavior: Xiaomi boot logo → vertical colored stripes → black screen.
- Relevant log lines during `mediatek-drm` / panel probe (`panel-p10u-42-02-0a-dsc-vdo`, `1280x2772`):
  ```text
  [    0.797020][    T1] mminfra_check_scmi_status: not support mminfra scmi
  [    0.853619][    T1] [DISP][E]mtk_ddp_comp_init, VDISP_AO get clock fail!
  [    0.872405][    T1] [DISP][E]mtk_ddp_comp_set_larb OVL_EXDMA0 failed to parse mediatek,larb
  [    0.979670][  T314] [DISP]mtk_drm_crtc_init_para, 15914, failed to get default timing
  [    0.979993][  T314] [DISP][mtk_drm_kms_lateinit line:9899]mtk_smi_init_power_off
  ```
- **Action:** Re-test display after fixing `tinysys-scmi` (which broke `mminfra` SCMI), and check the `VDISP_AO` clock / `OVL_EXDMA0` LARB / default timing errors if artifacts persist.

### D. Malformed `modules.softdep` Entries (6 Lines, Non-Fatal) (P2)
- First-stage `init` logged `init: softdep lines in modules.softdep must have at least 4 entries` 6 times.
- Six lines in `lib/modules/modules.softdep` (in both ramdisks) are missing a space after `pre:` / `post:` (e.g., `softdep mt6991_dcm pre:mtk_dcm.ko`, `softdep mtk_vdisp_v2 post:mediatek-drm`, `softdep mtk_vmm_notifier_mt6991 pre:mtk-scpsys*`), causing Android `modprobe` to ignore them.

### E. Non-Fatal Dynamic SCS Patching Warning (P2)
- At `0.505s`, right before `vcp_v2` init:
  ```text
  WARNING: CPU: 4 PID: 1 at arch/arm64/kernel/pi/patch-scs.c:147 __pi_scs_handle_fde_frame+0x154/0x160
  Call trace: __pi_scs_handle_fde_frame -> module_finalize -> load_module
  ```
- Non-fatal, taints kernel `[W]`; indicates an `.eh_frame` / PAC→SCS patching mismatch in `vcp_v2.ko`.

---

## 4. Testing / Debug Note: `mrdump.ko` + Preloader `aee` Auth Trap

When a panic occurs with unmodified `mrdump.ko` loaded:
1. `mrdump.ko` writes `aee_exp_type = 1` into `RAM_CONSOLE` (`0x88081000`).
2. On the next warm boot, Preloader sees `RAM_CONSOLE detect abnormal boot aee_exp_type:1` and tries to load the `aee` sub-image (`984320` bytes) from `lk_a`.
3. `lk_a`'s `aee` sub-image fails signature verification (`[SEC] img auth fail(0x101004)` → `ASSERT FAILED at platform/mt6991/src/core/partition.c:421`) — expected on this test device since it uses a patched/exploited LK — trapping the device in Preloader emergency download mode (`0e8d:2000`) until a cold power cycle, which wipes `pstore`.

**Workaround used to capture these `pstore` logs:** Temporarily stubbing `aee_rr_rec_exp_type`, `mrdump_common_die`, `ipanic`, and `ipanic_die` in `mrdump.ko` allows Linux's normal `vpanic()` to flush `console-ramoops-0` / `dmesg-ramoops-0` and warm-reboot cleanly into Fastboot (`Vol-`) without triggering Preloader's `aee` path. Consider adding a debug config/flag to disable `mrdump` panic trapping on bringup builds (and do not touch `lk_a` or worry about AVB/lock-state warnings).

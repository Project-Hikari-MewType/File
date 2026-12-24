# Xiaomi `dash` (MT6991) — Linux 6.12 Kernel Bringup Report

- **Kernel:** `6.12.122-android16-7-Hikari_MewType #1` (`312ed0feda5a8f7e87b4369d015c12fcb9b2776d`)
- **Target:** Xiaomi `dash` (`MT6991` / Dimensity 9400, 12 GiB DRAM, UFS 4.10)
- **Logs analyzed:** `console-ramoops-0` (4,205 lines), `dmesg-ramoops-0` (`Oops#1`), `dmesg-ramoops-1` (`Panic#2`)

---

## 1. Confirmed Fixed in This Build

- **SCMI Vendor Protocol `0x80` (`tinysys-scmi.ko`):** Now loads cleanly:
  ```text
  [    0.442622][   T13] scmi_module: Loaded SCMI Vendor Protocol 0x80 - mtk mtk 0
  ```
  *(Minor follow-up: `arm-scmi` logs `Detected UNSUPPORTED higher version 0x10000 for protocol 0x80. Trying version 0x0.` — setting `.supported_version = 0x10000` in `scmi_tinysys_protocol` will silence this warning.)*
- **`ise_lpm` NULL dereference:** Resolved (`ise_lpm_freerun_en 0`, `ise_lpm_deinit_bypass 0`).
- **UFS controller (`16810000.ufshci`):** Unblocked and now probing — successfully reached `ufshcd-mtk 16810000.ufshci: device reset done` at `1.547s`.
- **Charger / Type-C / PD (`mt6379-charger`, `tcpc_mt6379`, `rt-pd-manager`):** Added to recovery `modules.load` (263 entries) and probing cleanly.
- **`patch-scs.c:147` warning in `vcp_v2.ko`:** Resolved.

---

## 2. Active Blocking Issue (P0): kCFI Failure in `ufs-mediatek-dbg.ko`

### Crash Signature (`1.549s`)

Immediately after `16810000.ufshci: device reset done`, on the first UFS UIC command (`ufshcd_dme_get_attr` → `ufshcd_send_uic_cmd` → `trace_ufshcd_uic_command`), kCFI traps and panics the kernel:

```text
[    1.547928][   T85] ufshcd-mtk 16810000.ufshci: device reset done
[    1.549202][  T208] CFI failure at trace_ufshcd_uic_command+0xac/0xdc (target: probe_ufshcd_uic_command+0x0/0x198 [ufs_mediatek_dbg]; expected type: 0xfa55a7bd)
[    1.549255][  T208] Internal error: Oops - CFI: 00000000f2008228 [#1] PREEMPT SMP
...
[    1.549695][  T208] x17: 00000000fa55a7bd x16: 00000000ea15e367
...
[    1.549737][  T208] Call trace:
[    1.549741][  T208]  trace_ufshcd_uic_command+0xac/0xdc
[    1.549750][  T208]  ufshcd_add_uic_command_trace+0x108/0x11c
[    1.549758][  T208]  __ufshcd_send_uic_cmd+0x88/0x1e4
[    1.549775][  T208]  ufshcd_send_uic_cmd+0x48/0x128
[    1.549798][  T208]  ufshcd_dme_get_attr+0x9c/0x218
[    1.549807][  T208]  ufs_mtk_link_startup_notify+0x1b8/0x2ac [ufs_mediatek_mod_ise]
[    1.549844][  T208]  ufshcd_device_init+0x98/0x19b4
[    1.549854][  T208]  ufshcd_probe_hba+0x44/0x7cc
[    1.549860][  T208]  ufshcd_async_scan+0x40/0x3fc
...
[    1.584199][  T208] Kernel panic - not syncing: Oops - CFI: Fatal exception
```

### Root Cause

`ufs-mediatek-dbg.ko` discovers tracepoints dynamically via `for_each_kernel_tracepoint()` and registers probes with `tracepoint_probe_register(tp, (void *)probe_fn, NULL)`. Because of the `(void *)` cast, the compiler does **not** type-check callback signatures against Linux 6.12's `<trace/events/ufs.h>`.

In Linux 6.12, the `ufshcd_*` tracepoints replaced `const char *dev_name` with `struct ufs_hba *hba` (and `struct scsi_device *sdev, struct ufs_hba *hba` for `ufshcd_command`). Calling the stale 6.6-signature callbacks trips `CONFIG_CFI_CLANG`.

### Exhaustive kCFI Audit Across All `vendor_boot.img` Modules

Every tracepoint probe across all modules in `vendor_boot.img` was checked against all `1,909` `__probestub_*` kCFI type hashes in this `boot.img`'s kernel:

- **Passing (`0` mismatches):** `ufs-mediatek-mod-ise.ko`, `blocktag.ko`, `mtk-mmc-dbg.ko`, `pidmap.ko`, `bootprof.ko`, `aee_aed.ko`, `mkp.ko`, `pkvm_mkp.ko`, `mtk_pbm.ko`.
- **Failing (`8` mismatches, all in `ufs-mediatek-dbg.ko`):** The 3 `android_vh_ufs_*` hooks match, while **all 8 `ufshcd_*` hooks mismatch**:

| Tracepoint | Callback in `ufs-mediatek-dbg.ko` | Module kCFI Hash | Kernel 6.12 Expected Hash | Status |
|---|---|---|---|---|
| `ufshcd_command` | `probe_ufshcd_command` | `0xdc9a4770` | `0x690b0165` | **MISMATCH** |
| `ufshcd_uic_command` | `probe_ufshcd_uic_command` | `0xea15e367` | `0xfa55a7bd` | **MISMATCH (hit at 1.549s)** |
| `ufshcd_clk_gating` | `probe_ufshcd_clk_gating` | `0x011fb475` | `0x1e8e022a` | **MISMATCH** |
| `ufshcd_profile_clk_scaling` | `probe_ufshcd_profile_clk_scaling` | `0x1ed3df64` | `0xa6a384fb` | **MISMATCH** |
| `ufshcd_wl_runtime_suspend` | `probe_ufshcd_runtime_suspend` | `0x35ad542b` | `0xaba7e416` | **MISMATCH** |
| `ufshcd_wl_runtime_resume` | `probe_ufshcd_runtime_resume` | `0x35ad542b` | `0xaba7e416` | **MISMATCH** |
| `ufshcd_wl_suspend` | `probe_ufshcd_system_suspend` | `0x35ad542b` | `0xaba7e416` | **MISMATCH** |
| `ufshcd_wl_resume` | `probe_ufshcd_system_resume` | `0x35ad542b` | `0xaba7e416` | **MISMATCH** |
| `android_vh_ufs_send_command` | `probe_android_vh_ufs_send_command` | `0x9794acbb` | `0x9794acbb` | OK |
| `android_vh_ufs_compl_command` | `probe_android_vh_ufs_compl_command` | `0x9794acbb` | `0x9794acbb` | OK |
| `android_vh_ufs_send_tm_command` | `probe_android_vh_ufs_send_tm_command` | `0xb92c98e1` | `0xb92c98e1` | OK |

### Exact Required Linux 6.12 Prototypes (Extracted From `boot.img` `.BTF`)

Update all 8 probe functions in `ufs-mediatek-dbg.c` to match the kernel's exact prototypes (replacing `dev_name` usage inside the bodies with `dev_name(hba->dev)` where needed):

```c
static void probe_ufshcd_command(void *data, struct scsi_device *sdev,
				 struct ufs_hba *hba,
				 enum ufs_trace_str_t str_t,
				 unsigned int tag, u32 doorbell,
				 u32 hwq_id, int transfer_len, u32 intr,
				 u64 lba, u8 opcode, u8 group_id);

static void probe_ufshcd_uic_command(void *data, struct ufs_hba *hba,
				     enum ufs_trace_str_t str_t,
				     u32 cmd, u32 arg1, u32 arg2, u32 arg3);

static void probe_ufshcd_clk_gating(void *data, struct ufs_hba *hba, int state);

static void probe_ufshcd_profile_clk_scaling(void *data, struct ufs_hba *hba,
					     const char *profile_info,
					     s64 time_us, int err);

/* Same signature for runtime_suspend, runtime_resume, system_suspend, system_resume: */
static void probe_ufshcd_runtime_suspend(void *data, struct ufs_hba *hba,
					 int err, s64 usecs,
					 int dev_state, int link_state);
static void probe_ufshcd_runtime_resume(void *data, struct ufs_hba *hba,
					int err, s64 usecs,
					int dev_state, int link_state);
static void probe_ufshcd_system_suspend(void *data, struct ufs_hba *hba,
					int err, s64 usecs,
					int dev_state, int link_state);
static void probe_ufshcd_system_resume(void *data, struct ufs_hba *hba,
				       int err, s64 usecs,
				       int dev_state, int link_state);
```

---

## 3. Secondary / Non-Fatal Observations

1. **UFS regulator registration error (`0.664s`):**
   ```text
   [    0.664371][    T1] mt6373-regulator mt6373-regulator: failed to register VBUCK4_UFS, ret=-22
   ```
   Currently non-fatal (`ufshcd_populate_vreg` assumes regulators are already enabled by LK), but worth checking `VBUCK4_UFS` DT constraints (`-EINVAL`).
2. **Display / DRM handover warnings (`0.819s–0.985s`):**
   - `mminfra_check_scmi_status: not support mminfra scmi`
   - `mtk_ddp_comp_init, VDISP_AO get clock fail!`
   - `mtk_ddp_comp_set_larb OVL_EXDMA0 failed to parse mediatek,larb`
   - `mtk_drm_crtc_init_para, 15914, failed to get default timing`
   - Note: Because UFS panicked at `1.549s` before partitions/SurfaceFlinger started, the vertical-stripe screen glitch occurs right after `mtk_drm_kms_lateinit` (`0.984s`) with no userspace frame rendered yet. Re-evaluate display once UFS mounts and userspace boots.
3. **Stale module split-BTF (`5` occurrences):**
   `BPF: [1711xx] Invalid name_offset:2847xxx` — harmless, caused by incremental module build against an updated `vmlinux` BTF (`str_len=2838922`). A clean module rebuild will clear it.
4. **Malformed `modules.softdep` lines (`6` lines, unchanged):**
   Missing space after `pre:`/`post:` in `mt6991_dcm`, `mtk_vdisp_v2`, and `mtk_vmm_notifier_mt6991` (`init: softdep lines in modules.softdep must have at least 4 entries`).

---

## 4. Testing Environment Note (`mrdump` / Preloader)

Because this test unit intentionally uses an MTK Little Kernel (`lk_a`) exploit, any kernel panic with stock `mrdump.ko` sets `aee_exp_type = 1` in `RAM_CONSOLE`, causing Preloader to drop into emergency download mode (`0e8d:2000`) instead of warm-rebooting with `pstore` intact. During bringup, these logs were captured by temporarily bypassing `mrdump`'s panic handler in a debug `vendor_boot`. Adding a temporary bringup Kconfig/cmdline flag to skip `mrdump` panic capture (or disabling `mrdump` during bringup) will make log capture much faster for testing.

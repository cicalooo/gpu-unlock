# gpu-unlock (`rtx3090-custom`)

Custom, hardware-narrowed fork of [`zagitta/gpu-unlock`](https://github.com/zagitta/gpu-unlock) (branched from `3.0.0-beta` @ [`50c30a3`](https://github.com/zagitta/gpu-unlock/commit/50c30a31f92f37d590bc0047c841cb42c22654c4)) tailored specifically for a **single GeForce RTX 3090 (Non-Ti, GA102)** running on **Arch Linux**, **Liquorix (`linux-lqx`)**, **open NVIDIA DKMS (`nvidia-all`)**, **mkinitcpio (`systemd`)**, and **Limine**.

> [!NOTE]
> This branch is intentionally scoped to a single workstation configuration. Non-GA102 initramfs firmware declarations are stripped, multi-distribution packaging is untested on this fork, and upstream general-purpose support lives at [`zagitta/gpu-unlock`](https://github.com/zagitta/gpu-unlock).

---

## Target Hardware & Host Stack

| Component | Target Specification |
| --- | --- |
| **GPU** | Single ASUS GeForce RTX 3090 (Non-Ti), GA102 `10de:2204` (`1043:87b5`), VBIOS `94.02.42.00.B2` |
| **VRAM / Power** | 24 GiB GDDR6X (24×1 GB clamshell front/back), `350 W` default / `375 W` max TGP |
| **PCIe / BAR1** | PCIe Gen 3 x16 at `0000:01:00.0` (primary display), **32 GiB Resizable BAR1** active |
| **CPU / Chipset** | Intel Core i9-10850K on Z490 |
| **Primary Kernel** | `linux-lqx` (`7.3.6-lqx1-1-lqx`, AUR) — default boot entry **`Liquorix GPU Unlock`** |
| **Fallback Kernel** | `linux-zen` (`7.3.6-zen1-1-zen`, Arch `extra`) + frozen pre-unlock `-backup` entries |
| **NVIDIA Driver** | Non-proprietary open kernel modules (`nvidia-open-dkms-tkg` `620.73.04`) via [`Frogging-Family/nvidia-all`](https://github.com/Frogging-Family/nvidia-all) |
| **Initramfs / Boot** | `mkinitcpio` (`systemd`, `kms`, `MODULES=()`) + Limine v12 (`/boot/EFI/BOOT/limine.conf`) |

---

## Modifications Over Upstream `3.0.0-beta`

### 1. Auto-Gated PCIe P2P (`p2p=-1` default)
- **Files:** [`kernel/gpu_unlock/device.h`](kernel/gpu_unlock/device.h), [`kernel/gpu_unlock/main.c`](kernel/gpu_unlock/main.c), [`kernel/gpu_unlock/recipes.h`](kernel/gpu_unlock/recipes.h), [`kernel/gpu_unlock/recipes.c`](kernel/gpu_unlock/recipes.c), [`kernel/gpu_unlock/unlock.c`](kernel/gpu_unlock/unlock.c)
- Upstream `3.0.0-beta` unconditionally prepends 8 `p2p_privileged` writes on `ga10x`, forcing 10 writes (2 SEC2 Booter launches).
- Added `count_nvidia_gpus()` and `p2p` module parameter (`-1` = auto, `0` = off, `1` = on). On a single-GPU host (`< 2` NVIDIA display devices), P2P writes and `gu_pcie_p2p_check()` are skipped, cutting GA102 privileged writes from **10 → 2** (**1 SEC2 Booter launch**) and logging `stage=prepare p2p=0 writes=2`.

### 2. Clamshell GDDR6X `hwmon` Optimization & Thermal Thresholds
- **File:** [`kernel/gpu_unlock/vram.c`](kernel/gpu_unlock/vram.c)
- **Batched `Hottest` MMIO reads:** For `GU_VRAM_GDDR`, `read_hottest()` caches `FBPA_DQR_VALID` once per FBPA controller and `FBPA_DQR` once per subpartition word across both `[31:24]` and `[23:16]` clamshell chip bytes, reducing BAR0 MMIO reads during `sensors` / `coolercontrol` polling.
- **Thermal limits:** Exposes `HWMON_T_MAX` (`95.0 °C`) and `HWMON_T_CRIT` (`105.0 °C`) on channel 0 (`Hottest`) without requiring BAR0 access. All 24 chips (`A0.0`–`F1.1`) remain individually readable.

### 3. 32 GiB ReBAR1 Verification & S3 Firmware Cache Persistence
- **Files:** [`kernel/gpu_unlock/unlock.c`](kernel/gpu_unlock/unlock.c), [`kernel/gpu_unlock/main.c`](kernel/gpu_unlock/main.c)
- **BAR1 tracking:** Records `pci_resource_len(pdev, 1)` (`bar1_before`) on claim and resume entry, logs `bar1_mib=` at `stage=handover` and `stage=flr`, and warns if BAR1 changes across unlock/FLR.
- **S3 `keep_firmware=1` (default):** Retains the prepared firmware bundle in RAM after boot unlock when `resume=1` and `runtime_resume=0`, allowing `resume_noirq` to re-unlock without issuing `request_firmware()` against suspended storage. Freed cleanly on module exit.

### 4. GA102-Only `MODULE_FIRMWARE` Declarations
- **File:** [`kernel/gpu_unlock/firmware.c`](kernel/gpu_unlock/firmware.c)
- Keeps only the 4 GA102 assets in `MODULE_FIRMWARE(...)` so `mkinitcpio` embeds solely what the RTX 3090 needs rather than pulling unused Turing (`gsp_tu10x.bin`), Ada, and GA100 blobs into every initramfs on a 1 GiB `/boot` ESP:
  - `gpu-unlock/610.43.03/booter_load_ga102.bin`
  - `gpu-unlock/610.43.03/gsp_ga10x.bin`
  - `gpu-unlock/610.43.03/gsp_boot_ga102.bin`
  - `gpu-unlock/610.43.03/gsp_boot_desc_ga102.bin`

### 5. `mkinitcpio` `systemd` Hook Drop-In Fix
- **File:** [`packaging/boot/mkinitcpio.conf`](packaging/boot/mkinitcpio.conf)
- Passes `-b "${_optmoduleroot-}"` to `modinfo` so `zz-gpu-unlock.conf` reliably detects `gpu_unlock` and writes plain `gpu_unlock` into `etc/modules-load.d/MODULES.conf` (compatible with `mkinitcpio` `systemd` hook + `MODULES=()`).

---

## Module Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `targets` | *(unset)* | `"all"` or comma-separated PCI addresses (set to `gpu_unlock.targets=0000:01:00.0` on boot cmdline) |
| `p2p` | `-1` | `-1` = auto (enable only when ≥ 2 NVIDIA GPUs exist), `0` = off, `1` = on |
| `keep_firmware` | `Y` | Retain firmware cache in RAM across S3 suspend/resume |
| `resume` | `Y` | Re-unlock after suspend-to-RAM (`resume_noirq`) |
| `runtime_resume` | `N` | Experimental runtime PM re-unlock |
| `vram_temps` | `Y` | Publish per-chip GDDR6X `hwmon` temperatures |

---

## Build & Install (Arch Linux)

```sh
# Build and install gpu-unlock-dkms + gpu-unlock-firmware
cd packaging/arch
makepkg -sif
```

Kernel cmdline (Limine `/Liquorix GPU Unlock` entry):

```text
gpu_unlock.targets=0000:01:00.0
```

> [!IMPORTANT]
> **What is intentionally NOT in this fork:**
> - No VBIOS power-limit or P-state clock overrides for GA102 (stock 350 W / 375 W board limits preserved).
> - No ECC enablement (no `EEN` InfoROM object on stock GeForce RTX 3090).
> - Other GPU families (`TU10x`, `AD10x`, `GA100`) will not have their firmware auto-included in `mkinitcpio` initramfs images unless restored in [`firmware.c`](kernel/gpu_unlock/firmware.c).

---

## Verification

Unit tests & module build:

```sh
make -C kernel/gpu_unlock KDIR="/usr/lib/modules/$(uname -r)/build" clean all
bash tests/pcie/bar1.sh && bash tests/pm/runtime.sh && bash tests/vbios/power.sh
```

Observed runtime verification on `7.3.6-lqx1-1-lqx` + `nvidia-open-dkms-tkg 620.73.04`:

```text
pci 0000:01:00.0: gpu_unlock: stage=prepare p2p=0 writes=2
pci 0000:01:00.0: gpu_unlock: pass=1/2 attempt=1 target=0x82381c value=0x88888888 first_before=0x241177 after=0x88888888
pci 0000:01:00.0: gpu_unlock: pass=2/2 attempt=1 target=0x823820 value=0x8 first_before=0x241177 after=0x8
pci 0000:01:00.0: gpu_unlock: stage=handover wpr2=0x5f54000:0x0 cmd=0x3 devsta=0x9 gsp_cpuctl=0x10 chip=0xb72000a1 bar1_mib=32768
pci 0000:01:00.0: gpu_unlock: stage=handoff ret=0 state=4 retained=0 pages=0/20606 cleanup=0
pci 0000:01:00.0: gpu_unlock: unlocked
nvidia 0000:01:00.0: gpu_unlock: 24 VRAM temperatures as hwmon7
```

Post-boot check commands:

```sh
uname -r
journalctl -k -b | rg -i 'gpu_unlock'
lspci -vv -s 01:00.0 | rg 'Region 1|LnkSta'
sensors 'vram-pci-*'
nvidia-smi
```

---

## License & Attribution

- Kernel module & packaging scripts: **GPL-2.0-only** (`licenses/GPL-2.0.txt`).
- Upstream project: [`zagitta/gpu-unlock`](https://github.com/zagitta/gpu-unlock).
- Firmware extraction & third-party notices: see [`firmware/NOTICE.md`](firmware/NOTICE.md) and [`licenses/`](licenses/).

# A7R5 Flashing, Trust-Environment & Recovery Workbench (a7r5-rea · ArakiW Fork)

[![Ko-fi](https://img.shields.io/badge/Ko--fi-请我喝冰可乐%20%7C%20Buy%20me%20a%20Cold%20Cola-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arakiw)

[简体中文](README.md) | **English** | [Upstream README](README_UPSTREAM.md)

A fork of [`Liwenru88/a7r5-rea`](https://github.com/Liwenru88/a7r5-rea) serving as the companion **flashing workbench, updater trust-key installer, on-demand SSH launcher, `/tmp/jiritsu/` cleaner, and RP2040-Zero RAM Fastboot recovery/downgrade toolkit** for **[`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware)** (targeting **Sony A7R V / ILCE-7RM5 stock firmware v4.00** on **macOS Apple Silicon**).

> **Disclaimer**: This repository contains **source-only maintenance scripts, trust-update tooling, and documentation**. It distributes **zero Sony proprietary firmware binaries (`BODYDATA.DAT`, `appFw.so`, `cpapp-b.bin`), personal camera backups, or private user data**. Users must legally obtain Sony's official v4.00 firmware package themselves. Partition flashing carries hardware risk—always ensure a fully charged battery and reliable USB connection. For the full original upstream documentation, see [README_UPSTREAM.md](README_UPSTREAM.md).

![Platform](https://img.shields.io/badge/platform-macOS%20Apple%20Silicon-black)
![Target](https://img.shields.io/badge/camera-Sony%20A7R%20V%20(ILCE--7RM5)-blue)
![Base](https://img.shields.io/badge/stock%20base-v4.00-orange)
![Fix](https://img.shields.io/badge/stock%204.00%20trust-Issue%20%234%20Fixed-brightgreen)
![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20Non--Commercial-lightgrey)
![Repo](https://img.shields.io/badge/repo-source%20only-brightgreen)

---

## Highlights & Fixes Over Upstream

| Feature | Status & Details |
|---|---|
| **1. Pure Stock v4.00 Trust-Update Fix (Issue #4, Hardware Verified)** | ✅ Fixes safety-gate rejections on untouched stock v4.00 A7R V bodies when running `scripts/trust_update/update_trust.py`, where `/etc/ld.so.preload` is either absent (`ENOENT`) or a dangling symlink pointing to an absent `/tmp/ld.so.preload` (`ELOOP`):<br>• Updates in-camera `capture_gate.c`, `capture_cleanup.c`, and `native_gate.c` in [`scripts/trust_update/builder.py`](scripts/trust_update/builder.py) with strict `preload_absent` validation (never allows unknown preload libraries)<br>• Synchronizes host-side preload baseline and post-operation checks in [`scripts/trust_update/operations.py`](scripts/trust_update/operations.py)<br>• Adds offline unit test coverage in [`scripts/trust_update/test_trust_update.py`](scripts/trust_update/test_trust_update.py) (36/36 passing) |
| **2. Direct Key Pairing with `ArakiW/sony-a7r5-custom-firmware`** | ✅ Shares the publicly authorized community research RSA-2048 signing identity shipped in `a7r5-dat-tool/keys/research-public.pem` (SHA-256 `7f65b296...858a`):<br>• Run the one-time **trust environment update** to install the research public key into `/dev/cnflasha1`<br>• Flash any custom `BODYDATA.DAT` built from [`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware) directly via SD card without repeating trust setup |
| **3. Full Upstream Maintenance & Recovery Suite** | ✅ Retains all upstream tools intact:<br>• **One-Click Trust Update** (`scripts/trust_update/update_trust.py --engine libjit` is required on pure stock v4.00 bodies without a `/etc/ld.so.preload` baseline; bodies with an existing preload baseline may use `--engine kit` for zero `/tmp/jiritsu/` writes. Automatic `cnflasha1.img` backup with resume & dual SHA-256 verification)<br>• **RP2040-Zero RAM Fastboot Recovery & MODE5 Forced Flash/Downgrade** ([`a7r5-fastboot/`](a7r5-fastboot/README.md))<br>• **On-Demand Camera SSH** (`scripts/ssh_start/start_ssh.py`), **`/tmp/jiritsu/` FAT12 Cleaner** (`scripts/clean_jiritsu/clean_jiritsu.py`), and **DAT Unpack/Verify/Pack CLI** ([`a7r5-dat-tool/`](a7r5-dat-tool/README.md)) |

---

## End-to-End Flashing & Recovery Flow

```mermaid
flowchart LR
    A["1. Host Setup<br/>Homebrew + uv + bootstrap.sh"] --> B["2. Connect Camera via USB (MSC)<br/>Stock v4.00 Body"]
    B --> C["3. One-Time Trust Update<br/>update_trust.py --engine libjit"]
    C --> D["4. Build Custom Firmware<br/>ArakiW/sony-a7r5-custom-firmware"]
    D --> E["5. Copy BODYDATA.DAT (cp -X)<br/>Insert Slot 1 & In-Camera Update"]
    E -.->|"Recovery or Version Downgrade"| F["RP2040 RAM Fastboot<br/>1_enter → 2_activate → 3_trigger_sd_update"]
```

---

## Quick Start (macOS Apple Silicon)

### 1. Environment Setup

```sh
git clone https://github.com/ArakiW/a7r5-rea.git
cd a7r5-rea

xcode-select --install
brew install uv llvm lld e2fsprogs libusb

uv python install 3.14
A7R5_BUILD_PYTHON="$(uv python find 3.14)" sh scripts/bootstrap.sh
chmod 600 a7r5-dat-tool/keys/research-signing-private.pem
```

### 2. One-Time Updater Trust Setup (Stock v4.00)

1. Confirm the camera is running **stock v4.00**, battery is fully charged, and any vertical grip is detached.
2. Set `MENU → Setup → USB → USB Connection Mode → Mass Storage (MSC)` and connect to your Mac via USB.
3. Run the read-only precheck, then run the automated trust updater (prompts for `sudo` to claim the USB interface—do not unplug or power off mid-run):

```sh
# 1) Read-only precheck
./scripts/trust_update/一键更新信任环境.command --check-only --firmware-version 4.00

# 2) Dump cnflasha1 backup & install research public key
#    Pure stock v4.00 has no /etc/ld.so.preload baseline, so use libjit; the kit engine rejects it by design.
#    The one-click launcher now defaults to libjit.
.venv/bin/python -B scripts/trust_update/update_trust.py --engine libjit
```

Keep the automatically saved `.local/trust-update-*/cnflasha1.img` backup safe on your Mac. If an interrupted session leaves the camera in `0336` service mode, run `.venv/bin/python -B scripts/trust_update/update_trust.py --restore-only`.

If the capture download hits a USB timeout, the session is preserved and can be resumed without re-downloading completed chunks:

```sh
.venv/bin/python -B scripts/trust_update/update_trust.py --engine libjit --resume .local/trust-update-<timestamp>-<id>
```

### 3. Build & Flash Custom Firmware

Build your signed `BODYDATA.DAT` in **[`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware)** pointing `public_key` / `private_key` to this repo's `a7r5-dat-tool/keys/research-public.pem` and `research-signing-private.pem`.

**⚠️ macOS SD Card Pitfall**: Avoid dragging `BODYDATA.DAT` in Finder—Finder creates a hidden `._BODYDATA.DAT` AppleDouble sidecar file that causes the Sony updater to reject the file as an invalid version. Copy cleanly via Terminal onto the **Slot 1** SD card root:

```sh
# Replace /Volumes/UNTITLED with your Slot 1 mount point (verify via diskutil list)
rm -f /Volumes/UNTITLED/BODYDATA.DAT /Volumes/UNTITLED/._BODYDATA.DAT
cp -X /path/to/BODYDATA.DAT /Volumes/UNTITLED/BODYDATA.DAT
xattr -c /Volumes/UNTITLED/BODYDATA.DAT
sync && diskutil eject /Volumes/UNTITLED
```

Insert into **SLOT 1** and run `MENU → Setup → Setup Option → Version → Software Update`.

### 4. RP2040-Zero RAM Fastboot Recovery & Version Downgrade (MODE5)

For brick recovery or downgrading a custom firmware version string (e.g., `4.54 → 0.00 → 4.11`), place the target `BODYDATA.DAT` on Slot 1 and use an RP2040-Zero flashed with `uart_boot.ino.uf2`:

```sh
./a7r5-fastboot/1_enter_fastboot.sh
./a7r5-fastboot/2_activate_usb.sh --quick
./a7r5-fastboot/3_trigger_sd_update.sh
```

---

## Offline Unit Tests

```sh
.venv/bin/python -B -m unittest discover -s scripts/trust_update -v
```

---

## Credits & License

- Upstream workbench: [`Liwenru88/a7r5-rea`](https://github.com/Liwenru88/a7r5-rea)
- Companion custom firmware: [`ArakiW/sony-a7r5-custom-firmware`](https://github.com/ArakiW/sony-a7r5-custom-firmware) (forked from [`Hearts-Ace/sony-a7r5-custom-firmware`](https://github.com/Hearts-Ace/sony-a7r5-custom-firmware))
- Community research references: [`Erlla/sony-a7m4-custom-firmware`](https://github.com/Erlla/sony-a7m4-custom-firmware), [`Aestate/A7R5-Toolbox`](https://github.com/Aestate/A7R5-Toolbox), [`DavidBuchanan314/ILCE-7M4-RE`](https://github.com/DavidBuchanan314/ILCE-7M4-RE), [`ma1co/Sony-PMCA-RE`](https://github.com/ma1co/Sony-PMCA-RE)
- License: Inherits upstream [`LICENSE`](LICENSE) (Apache-2.0) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md); original fork additions are for personal non-commercial research use.

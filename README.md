# Acer Nitro V 15 (ANV15-41-R2M0) Hackintosh EFI — Full AMD Radeon 660M iGPU Acceleration

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.7.3-0B0D12?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-7C5CFF?style=flat-square)
![iGPU](https://img.shields.io/badge/Radeon%20660M%20iGPU-Metal%203%20Acceleration%20Working-16A34A?style=flat-square)
![Display](https://img.shields.io/badge/Display-1080p%20144Hz%20%2B%20Brightness-2563EB?style=flat-square)
![Wireless](https://img.shields.io/badge/MT7921-Wi--Fi%206%20%2B%20Bluetooth%20Working-0D9488?style=flat-square)

> [!IMPORTANT]
> **AMD Radeon 660M (Rembrandt / RDNA 2) iGPU Hardware Acceleration WORKS on macOS Tahoe 26.7.3.**
> Powered by **[Radeonized v0.1.1](https://github.com/FranciumOS-org/Radeonized)** (`RembrandtGPU.kext` + `/Library/Extensions/RBAMDFramebuffer.kext`), this build delivers full **Metal 3** hardware acceleration, GPU-accelerated macOS compositor and OpenGL, native **1920x1080 @ 144 Hz / 60 Hz** internal display output, and working brightness control — no software VESA fallback.

OpenCore 1.0.8 EFI configuration for the **Acer Nitro V 15 (ANV15-41-R2M0)** running **macOS Tahoe 26.7.3 (Build 25G342, Darwin 25.6.0)** with **full AMD Radeon 660M Metal 3 iGPU acceleration**, native MediaTek MT7921 Wi-Fi 6, working MediaTek Bluetooth audio and pairing, battery percentage readout, internal audio, I2C touchpad, and NVIDIA RTX 2050 hardware power-off.

![macOS Tahoe 26.7.3 with AMD Radeon 660M Metal 3 iGPU Acceleration on Acer Nitro V 15](assets/tahoe.jpg)

---

## System Specifications

| Component | Hardware | Status in macOS Tahoe 26.7.3 |
| :--- | :--- | :--- |
| **Laptop Model** | Acer Nitro V 15 (`ANV15-41-R2M0`) | Supported |
| **Bootloader** | OpenCore `1.0.8` | Configured (`MacBookPro16,2` SMBIOS) |
| **CPU** | AMD Ryzen 5 7535HS (6C/12T, Zen 3+ Rembrandt) | Working (27 AMD Tahoe kernel patches, `RestrictEvents` brand string) |
| **iGPU** | AMD Radeon 660M (`1002:1681`, RDNA 2) | Working with Metal 3 via Radeonized `v0.1.1` (requires `RBAMDFramebuffer.kext` in `/Library/Extensions`) |
| **dGPU** | NVIDIA GeForce RTX 2050 (`10DE:25AD` + Audio `10DE:2291`) | Powered off on macOS via `SSDT-dGPU-Off.aml` (`\_SB.PCI0.GPP0.PG00._OFF`); unaffected in Windows |
| **RAM** | 16 GB DDR5-4800 | Working |
| **Storage** | Dual PCIe NVMe SSDs | Working (`NVMeFix 1.1.3` APST power management) |
| **Display** | 15.6" FHD (`1920x1080`) @ 144 Hz / 60 Hz eDP | Working (internal display, brightness slider, `BrightnessKeys 1.0.3`) |
| **Audio** | Realtek ALC245 | Working (`SimpleHDA 1.0.3`, `alcid=11`) |
| **Ethernet** | Realtek RTL8111 GbE | Working (`RealtekRTL8111 3.0.0`) |
| **Wi-Fi** | MediaTek MT7921 (`PCI 14C3:7961`) | Working (`AirportMtkWlan 2.4.3`, native Wi-Fi 6) |
| **Bluetooth** | MediaTek MT7921 (`USB 13D3:3606`) | Working (`flxxxxddd/SimpleMtkBtFw 1.1.0` + `SimpleMtkBtPatcher 1.1.0` + `BlueToolFixup 2.7.2`) |
| **USB Controllers** | AMD Rembrandt xHCI (`1022:161D`, `161E`, `15D6`, `15D7`) | Working (`USBToolBox` + `UTBMap` + `XhciNudge 1.0.0` single-MSI fix) |
| **Keyboard** | Internal PS/2 Keyboard (`10251758`) | Working (`VoodooPS2Controller 2.3.7` patched for `10251758`, `ps2kbdonly=1`) |
| **Touchpad** | PixArt I2C Touchpad (`PIXA3848` on `AMDI0010`) | Working with multi-touch gestures (`VoodooI2C 2.9.1` + `VoodooI2CHID 1.0`) |
| **Battery** | Acer EC0 (`\_SB.BAT1`) | Working percentage and charging status (`SSDT-EC.aml` laptop-safe + `ECEnabler` + `SMCBatteryManager`) |

---

## Working Features

- [x] Full Metal 3 hardware acceleration on AMD Radeon 660M via Radeonized `v0.1.1`
- [x] Native 1920x1080 display at 144 Hz and 60 Hz with working brightness slider and Fn brightness keys
- [x] Native Wi-Fi 6 on MediaTek MT7921 (`AirportMtkWlan 2.4.3`)
- [x] Bluetooth on MediaTek MT7921: pairing, passkeys, A2DP speakers/headphones, and AirPods audio (`HCI_Read_Clock` fix)
- [x] Smooth USB input and full USB speeds on AMD single-MSI xHCI controllers (`XhciNudge 1.0.0`)
- [x] Internal speakers and headphone jack (`SimpleHDA 1.0.3`, `alcid=11`)
- [x] Realtek RTL8111 Gigabit Ethernet
- [x] Internal PS/2 keyboard (`10251758`) and PixArt I2C multi-touch trackpad
- [x] Battery percentage and power state reporting
- [x] NVIDIA RTX 2050 hardware power-off on macOS to reduce battery drain and fan noise
- [x] NVMe SSD low-power states (`NVMeFix 1.1.3`)
- [x] Apple ID / iCloud (once you generate a unique `MacBookPro16,2` SMBIOS)

## Known Limitations and Non-Working Features

- [ ] **NVIDIA GeForce RTX 2050 (Disabled by Default)**: Intentionally powered off on macOS via `SSDT-dGPU-Off.aml` to save battery and reduce heat while using the Radeon 660M iGPU. Experimental NVIDIA Metal support is available via [NullMoth (`nullmoth/nvidia-macos-driver`)](https://github.com/nullmoth/nvidia-macos-driver) if you disable `SSDT-dGPU-Off.aml` (untested in this EFI).
- [ ] **HDMI Out and USB-C DisplayPort Alt Mode**: HDMI is wired to the disabled NVIDIA dGPU; USB-C DisplayPort PHY bring-up is not yet supported in Radeonized `v0.1.1`.
- [ ] **Apple Continuity over Bluetooth (AirDrop, Handoff, Universal Clipboard)**: Bluetooth runs in third-party dongle mode (`THIRD_PARTY_DONGLE`) for stability and audio support, which disables Bluetooth-based Continuity features on macOS. Unused `awdl0` beaconing is disabled via `-mtknoawdl` to save Wi-Fi power.
- [ ] **Display Blanking, Lid Sleep, and Deep Sleep (S3/S0ix)**:
  - Radeonized `v0.1.1` `RBAMDFramebuffer` does not yet cut eDP panel power on `kConnectionPower`, so display-only sleep leaves the backlight lit.
  - Modern AMD S0ix (Modern Standby) laptops do not support native macOS S3 deep sleep. Shut down macOS when transporting the laptop.
- [ ] **WebGL Antialiasing Quirk (Radeonized `v0.1.1`)**: Some WebGL pages requesting `antialias: true` may render white; disable WebGL MSAA or hardware acceleration in the affected browser if encountered.
- [ ] **Bluetooth Microphone (HFP)**: Works in CVSD mode (8 kHz) only; wideband speech (mSBC) is not supported.

---

## ACPI Tables (`EFI/OC/ACPI`)

| File | Purpose |
| :--- | :--- |
| `SSDT-EC.aml` | Laptop-safe EC table: keeps real `\_SB.PCI0.LPC0.EC0` enabled (required for `\_SB.BAT1` battery readout and EC queries) and injects a dummy `EC` (`ACID0001`) device for macOS. Do not replace with a desktop `SSDT-EC` that disables `EC0`. |
| `SSDT-dGPU-Off.aml` | Calls `\_SB.PCI0.GPP0.PG00._OFF ()` under `If (_OSI ("Darwin"))` only. Cuts power (`PWEN = 0`), disables PCIe link (`LNKD = 1`), and clears `EC0.VGAF` for the NVIDIA RTX 2050 on macOS without affecting Windows. |
| `SSDT-PLUG-ALT.aml` | Configures ACPI CPU device definitions for macOS. |
| `SSDT-USBX.aml` | Injects Apple USB power properties (`EC-USBX`). |

---

## Kexts (`EFI/OC/Kexts`)

| Kext | Version | Purpose |
| :--- | :--- | :--- |
| `Lilu.kext` | `1.7.2` | Core kernel patching framework (must load first) |
| `RembrandtGPU.kext` | `1.0.0` | Radeonized `v0.1.1` Lilu plugin for AMD Radeon 660M/680M (pairs with `/Library/Extensions/RBAMDFramebuffer.kext`) |
| `BrightnessKeys.kext` | `1.0.3` | Maps laptop Fn brightness keys |
| `ECEnabler.kext` | `1.0.6` | Allows macOS to read 16-bit Embedded Controller battery fields |
| `SimpleHDA.kext` | `1.0.3` | Audio driver for Realtek ALC245 on macOS Tahoe (requires `keepsyms=1` and `alcid=11`) |
| `VirtualSMC.kext` | `1.3.8` | Apple SMC emulator |
| `SMCBatteryManager.kext` | `1.3.8` | Battery status and percentage reporting |
| `RealtekRTL8111.kext` | `3.0.0` | Realtek RTL8111 Gigabit Ethernet |
| `RestrictEvents.kext` | `1.1.6` | Patches macOS restrictions and injects `AMD Ryzen 5 7535HS` CPU brand string |
| `USBToolBox.kext` | `1.2.0` | USB port mapping loader |
| `UTBMap.kext` | `1.1` | Custom Acer Nitro V 15 USB map (`XHC1`, `XHC2`, `XHC4`, with internal BT on `XHC1 -> HS03` as Type `255`) |
| `AppleMCEReporterDisabler.kext` | `1.2` | Disables Intel-only `AppleMCEReporter` on AMD CPUs |
| `VoodooPS2Controller.kext` | `2.3.7` | PS/2 keyboard (`VoodooPS2Keyboard` enabled, patched for Acer `10251758`; `VoodooInput`/`Mouse`/`Trackpad` disabled to avoid I2C conflict) |
| `VoodooI2C.kext` + `VoodooI2CHID.kext` | `2.9.1` / `1.0` | PixArt `PIXA3848` I2C touchpad with gestures (`VoodooGPIO`, `VoodooI2CServices`, `VoodooInput` enabled) |
| `AirportMtkWlan.kext` | `2.4.3` | Native MediaTek MT7921 Wi-Fi 6 driver for macOS Tahoe (requires `Kernel -> Quirks -> DisableIoMapper = true`) |
| `XhciNudge.kext` | `1.0.0` | Fixes the AMD Rembrandt single-MSI xHCI bug (`1022:161D`/`161E`/`15D6`/`15D7`) that otherwise causes 2-second USB input lag and stalls Bluetooth firmware uploads |
| `NVMeFix.kext` | `1.1.3` | Improves non-Apple NVMe SSD power management (APST) |
| `BlueToolFixup.kext` | `2.7.2` | Third-party USB Bluetooth stack fix for macOS |
| `SimpleMtkBtFw.kext` | `1.1.0` | MediaTek MT7921 Bluetooth firmware uploader (`flxxxxddd` fork, `BT_RAM_CODE_MT7961_1_2_hdr.bin`) |
| `SimpleMtkBtPatcher.kext` | `1.1.0` | MediaTek Bluetooth HCI compatibility and AirPods/AAC-ELD audio clock patcher (`flxxxxddd` fork) |

Note: `WhateverGreen.kext` is intentionally excluded because it conflicts with Radeonized (`RembrandtGPU.kext`).

---

## Key OpenCore Settings, Boot Arguments, and NVRAM

### Active Boot Arguments (`7C436110-AB2A-4BBB-A880-FE41995C9F82`)

```text
npci=0x2000 alcid=11 -v debug=0x100 keepsyms=1 ps2kbdonly=1 -mtknoawdl xhcinudge=1
```

| Argument | Purpose |
| :--- | :--- |
| `npci=0x2000` | Required PCI resource allocation flag for AMD platforms |
| `alcid=11` | Realtek ALC245 audio layout ID for `SimpleHDA` |
| `-v debug=0x100` | Verbose boot and halt-on-panic for troubleshooting (optional: remove both once verified for a clean Apple-logo boot) |
| `keepsyms=1` | Required for `SimpleHDA` symbol resolution and panic readability (keep even if removing `-v`) |
| `ps2kbdonly=1` | Keeps `VoodooPS2Controller` in keyboard-only mode so `VoodooI2C` owns the touchpad |
| `-mtknoawdl` | Disables unused `awdl0` Wi-Fi beaconing (saves Wi-Fi power and reduces latency when AirDrop is unused) |
| `xhcinudge=1` | Nudges AMD single-MSI xHCI controllers every 1 ms (1000 Hz) for smooth external mice, USB webcams, and fast Bluetooth firmware upload (use `xhcinudge=4` if you prefer slightly lower idle CPU wakeups on battery, or `xhcinudge=0` to disable) |

Warning: Do not add `msgbuf=1048576` on macOS Tahoe with this AMD configuration; it triggers an early boot reset.

### Additional NVRAM Variables

- **`7C436110-AB2A-4BBB-A880-FE41995C9F82`**:
  - `csr-active-config`: `ZwoAAA==` (`0x0A67`) — required by Radeonized to load `/Library/Extensions/RBAMDFramebuffer.kext`
  - `bluetoothExternalDongleFailed`: `AA==` (`00`) — forces macOS `bluetoothd` onto the working third-party dongle path
  - `bluetoothInternalControllerInfo`: `AAAAAAAAAAAAAAAAAAA=` (14 zero bytes) — prevents `bluetoothd` from crashing in a 30-second watchdog loop looking for an Apple Broadcom module
- **`4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`**:
  - `revcpu`: `1` (Integer)
  - `revcpuname`: `AMD Ryzen 5 7535HS` (String) — paired with `PlatformInfo -> Generic -> ProcessorType = 1537` (6-core)
- **Important OpenCore Quirks**:
  - `Kernel -> Quirks -> DisableIoMapper = true` (required for `AirportMtkWlan` DMA rings)
  - `Kernel -> Quirks -> CustomSMBIOSGuid = true` + `PlatformInfo -> UpdateSMBIOSMode = Custom` (isolates `MacBookPro16,2` SMBIOS to macOS only so Windows still sees `Acer Nitro ANV15-41` and **Acer NitroSense** continues working when dual-booting through OpenCore)
  - `Kernel -> Quirks -> SetApfsTrimTimeout = 0` (avoids 10-30 s APFS TRIM stalls at boot)
  - `Misc -> Boot -> LauncherOption = Full` (registers OpenCore cleanly in UEFI firmware) and `HideAuxiliary = true` (clean macOS + Windows picker; press `Spacebar` to reveal Recovery/tools)
  - `Misc -> Debug -> Target = 0` (prevents OpenCore from filling the EFI partition with `opencore-*.txt` logs)

---

## BIOS Settings

Configure these settings in BIOS before booting OpenCore:

- **Secure Boot**: Disabled
- **Fast Boot**: Disabled
- **SATA / Storage Mode**: AHCI
- **TPM**: Disabled (if causing boot issues)
- **UMA Frame Buffer Size (Note for ANV15-41 BIOS V1.52)**: Acer's InsydeH2O `V1.52` firmware locks the Radeon 660M UMA carve-out to the default **512 MB** (custom `AMD CBS` values revert on save). Leave VRAM at stock 512 MB — Metal 3 acceleration runs cleanly on 512 MB.

---

## Installation and Setup Guide

### 1. Generate Your Own SMBIOS (Required)

The `config.plist` in this repository has sanitized placeholder values under `PlatformInfo -> Generic` (`CHANGE_ME_GENSMBIOS`). Before booting or signing into Apple services:

1. Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) or OpenCore's `macserial` and generate a **`MacBookPro16,2`** SMBIOS.
2. Fill in `SystemSerialNumber`, `MLB`, `SystemUUID`, and a 6-byte `ROM` in `EFI/OC/config.plist`.
3. Validate `EFI/OC/config.plist` with OpenCore 1.0.8 `ocvalidate`.

### 2. Install macOS Tahoe

1. Create a macOS Tahoe installer USB using the standard Dortania OpenCore method.
2. Copy the `EFI` folder from this repository to the USB's EFI partition.
3. Boot from the USB via OpenCore and install macOS.
4. Once installed, copy the `EFI` folder to your internal drive's active EFI System Partition (`EFI/OC` and `EFI/BOOT`).

### 3. Complete Radeonized Graphics Acceleration Setup

`EFI/OC/Kexts/RembrandtGPU.kext` is only one half of Radeonized. To get full Metal 3 acceleration, native brightness control, and 144 Hz display support:

1. Download the latest release from [FranciumOS-org/Radeonized](https://github.com/FranciumOS-org/Radeonized).
2. Run the **Radeonize** macOS app (or install `RBAMDFramebuffer.kext` into `/Library/Extensions/` and rebuild the Auxiliary Kernel Collection as documented in the Radeonized README).
3. Ensure `WhateverGreen.kext` stays disabled/removed and `csr-active-config` remains `0x0A67` (`ZwoAAA==`).

Note: Because `RembrandtGPU.kext` embeds a machine-specific VBIOS extracted from ACPI, running the Radeonize app on your own laptop is recommended if you have a different BIOS version or sub-model.

### 4. Windows Dual-Boot Recommendations

If dual-booting with Windows on the same machine:

- **Disable Windows Fast Startup**: Fast Startup leaves hardware initialized in hibernation state and can cause macOS to hang at `EXITBS:START` after shutting down Windows. Disable it in Control Panel Power Options or in Administrator PowerShell:
  ```powershell
  Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power' -Name HiberbootEnabled -Value 0
  ```
- **Fix Windows/macOS Clock Offset**: Configure Windows to use UTC hardware clock:
  ```powershell
  Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation' -Name RealTimeIsUniversal -Type DWord -Value 1
  ```
- **Avoid Resetting NVRAM on Acer InsydeH2O Firmware**: Running `Reset NVRAM` from OpenCore can wipe custom UEFI boot entries on this laptop (causing it to boot straight to Windows until OpenCore is re-registered via `bcdedit`). OpenCore's `NVRAM -> Delete` list already refreshes required keys automatically on every boot.
- **MediaTek Bluetooth Cold-Boot Tip**: If Bluetooth fails to appear after a warm reboot from Windows, perform a full Shut Down, unplug power for 30 seconds, and cold-boot into macOS.

---

## Optional Optimizations (macOS)

These tweaks are completely optional. Apply any of them after installing macOS if you want longer battery life or a cleaner boot:

- **Battery and Background Wakeup Tuning (`pmset`)**: Run in macOS Terminal to disable unnecessary background wakeups and enable Low Power Mode on battery:
  ```sh
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0
  sudo pmset -b lowpowermode 1
  ```
- **Lower Refresh Rate on Battery**: In **System Settings -> Displays**, switch from **144 Hz** to **60 Hz** when unplugged to save display and GPU power.
- **Reduce Transparency**: In **System Settings -> Accessibility -> Display**, enable **Reduce Transparency** to reduce macOS Tahoe glass/blur GPU overhead.
- **Exclude Windows/NTFS Drives from Spotlight**: In **System Settings -> Spotlight -> Search Privacy**, add your Windows and NTFS data partitions to stop `mds_stores` from burning CPU/battery indexing them.
- **Clean Apple-Logo Boot**: Once your build is verified, remove `-v` and `debug=0x100` from `boot-args` (keep `keepsyms=1` for `SimpleHDA`).

---

## Building the EFI From Scratch (Optional)

If you prefer building your own EFI instead of using the prebuilt `EFI/` folder in this repository:

1. **Base OpenCore Structure**:
   - Download **OpenCore 1.0.8 (Release)** from [Acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) and copy `X64/EFI/BOOT` and `X64/EFI/OC` (keeping `OpenRuntime.efi`, `OpenCanopy.efi`, `ResetNvramEntry.efi`, and a Tahoe-compatible APFS/HFS+ driver such as `HfsPlus.efi`).
   - Start `EFI/OC/config.plist` from `Docs/Sample.plist`.
2. **Apply AMD Vanilla Tahoe Kernel Patches**:
   - Download `patches.plist` from [AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) and merge its 27 `Kernel -> Patch` entries into `config.plist`.
   - Set the 6-core count (`06` hex) in the `algrey - Force cpuid_cores_per_package` patches for the Ryzen 5 7535HS.
3. **Compile and Add ACPI Tables (`EFI/OC/ACPI`)**:
   - Compile the laptop-safe `SSDT-EC.aml` (keeps `\_SB.PCI0.LPC0.EC0` enabled and adds dummy `ACID0001` device) and `SSDT-dGPU-Off.aml` (calls `\_SB.PCI0.GPP0.PG00._OFF ()` under `_OSI ("Darwin")` only) using ACPICA `iasl`. Full ASL source for both tables is included in [AI-GUIDE.md](AI-GUIDE.md).
   - Add `SSDT-USBX.aml` and `SSDT-PLUG-ALT.aml` (or generate via SSDTTime from your live DSDT).
4. **Map USB Ports in Windows**:
   - Run [USBToolBox](https://github.com/USBToolBox/tool) on Windows to generate `UTBMap.kext` for your laptop. Ensure the MediaTek Bluetooth port (`XHC1 -> HS03`, `13D3:3606`) is mapped as **Internal (`255`)**.
5. **Download and Place Kexts (`EFI/OC/Kexts`)**:
   - Gather every kext listed in the **Kexts** table above in the exact load order documented in [AI-GUIDE.md](AI-GUIDE.md) (do not include `WhateverGreen.kext` or `AppleALC.kext`).
   - Patch `VoodooPS2Controller.kext/Contents/Info.plist` for Acer keyboard ID `10251758`, disable its bundled `VoodooInput`/`VoodooPS2Mouse`/`VoodooPS2Trackpad` plugins in `config.plist`, and enable `VoodooI2C`'s bundled `VoodooGPIO`, `VoodooI2CServices`, and `VoodooInput`.
6. **Configure Quirks, NVRAM, and SMBIOS**:
   - Set `Kernel -> Quirks -> DisableIoMapper = true`, `SetApfsTrimTimeout = 0`, `Misc -> Boot -> LauncherOption = Full`, and `PlatformInfo -> Generic -> ProcessorType = 1537`.
   - Add the `boot-args`, `csr-active-config` (`ZwoAAA==`), Bluetooth dongle NVRAM keys (`bluetoothExternalDongleFailed`, `bluetoothInternalControllerInfo`), and `RestrictEvents` CPU name keys (`revcpu`, `revcpuname`) listed in the **Key OpenCore Settings** section above (plus matching `NVRAM -> Delete` entries).
   - Generate a unique `MacBookPro16,2` SMBIOS using `GenSMBIOS` / `macserial`.
7. **Validate Before Booting**:
   - Run OpenCore 1.0.8 `ocvalidate EFI/OC/config.plist` and confirm `0 issues` before copying to a USB drive or internal EFI partition.
   - After installing macOS Tahoe, run the **Radeonize** app from [FranciumOS-org/Radeonized](https://github.com/FranciumOS-org/Radeonized) to embed your laptop's VBIOS in `RembrandtGPU.kext` and install `/Library/Extensions/RBAMDFramebuffer.kext`.

---

## Optional AI Assistant Reference

If you use an AI coding assistant to customize, rebuild, or troubleshoot this EFI on your machine, point it to **[AI-GUIDE.md](AI-GUIDE.md)**. It contains the complete hardware/ACPI/PCI/USB map, exact ASL source code for the custom SSDTs, required kext load order, critical pitfalls to avoid, and macOS verification commands.

---

## Frequently Asked Questions (FAQ)

### Does AMD Radeon 660M (Rembrandt / RDNA 2) have hardware GPU acceleration on macOS?
Yes. Older Hackintosh guides state that Ryzen 6000/7000 Rembrandt RDNA 2 integrated GPUs (Radeon 660M / 680M, PCI ID `1002:1681`) have no macOS acceleration. That is no longer true: using **[Radeonized v0.1.1](https://github.com/FranciumOS-org/Radeonized)** (`RembrandtGPU.kext` in OpenCore + `RBAMDFramebuffer.kext` in `/Library/Extensions/`), the Radeon 660M runs with full **Metal 3** hardware acceleration, GPU-accelerated macOS compositor, OpenGL support, native 144 Hz / 60 Hz refresh rates, and working brightness control on macOS Sequoia and macOS Tahoe 26.7.3.

### Why does System Information show "AMD Radeon 680M" on a Radeon 660M laptop?
This is expected behavior in Radeonized `v0.1.1`. Both the Radeon 660M and Radeon 680M share the Rembrandt `1002:1681` PCI device ID, and Radeonized reports the GPU name as `AMD Radeon 680M` with Metal 3 enabled.

### Does the NVIDIA GeForce RTX 2050 work in macOS?
It is **disabled by default in this EFI**, but modern NVIDIA GPUs (including Ampere/RTX 2050) can run on macOS experimentally using **[NullMoth (`nullmoth/nvidia-macos-driver`)](https://github.com/nullmoth/nvidia-macos-driver)**. In this build, `SSDT-dGPU-Off.aml` (verified against Acer Nitro V 15 OEM ACPI `SSD9`) calls `\_SB.PCI0.GPP0.PG00._OFF ()` under macOS only to physically cut power (`PWEN = 0`) to the RTX 2050 — maximizing laptop battery life and keeping fans quiet while the Radeon 660M iGPU drives the internal display. If you want to test NullMoth (for example, to use the RTX 2050 or dGPU-wired HDMI), simply set `SSDT-dGPU-Off.aml` to `Enabled = false` in `EFI/OC/config.plist` (`ACPI -> Add`). Windows is always unaffected.

### Do MediaTek MT7921 Wi-Fi 6 and Bluetooth work?
Yes. Native Wi-Fi 6 works via `AirportMtkWlan 2.4.3`, and Bluetooth audio (headphones, speakers, AirPods), passkeys, and pairing work via `flxxxxddd/SimpleMtkBtFw 1.1.0` + `SimpleMtkBtPatcher 1.1.0` + `BlueToolFixup 2.7.2` + `XhciNudge 1.0.0`. Because Bluetooth runs in third-party dongle mode (`THIRD_PARTY_DONGLE`) for stability, Bluetooth-based Apple Continuity features (AirDrop, Handoff) are disabled.

### Can I use this EFI on another AMD Ryzen 5 7535HS / Ryzen 7 7735HS / 6800H laptop?
You can use it as a reference, but you should adjust machine-specific items first:
- Generate your own `MacBookPro16,2` SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`).
- For 8-core CPUs (such as Ryzen 7 6800H / 7735HS), change the core-count byte in the AMD Vanilla `cpuid_cores_per_package` patches from `06` to `08` and set `ProcessorType = 3841`.
- Map your own USB ports with `USBToolBox` (`UTBMap.kext`) and verify your laptop's dGPU ACPI `_OFF` path before enabling `SSDT-dGPU-Off.aml`.
- Run the **Radeonize** app on your laptop so it extracts your machine's VBIOS and installs `/Library/Extensions/RBAMDFramebuffer.kext`.

### Does macOS virtualization (Docker Desktop / Parallels) work on AMD Ryzen?
No. Apple's `Hypervisor.framework` does not support AMD CPUs on Hackintosh systems. Use Windows, Linux, or a non-Hypervisor.framework VM solution if you need virtualization.

---

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, NVMeFix, RestrictEvents, BrightnessKeys, and BlueToolFixup
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) for AMD Vanilla macOS kernel patches
- [FranciumOS-org / Radeonized](https://github.com/FranciumOS-org/Radeonized) for AMD Rembrandt (Radeon 660M/680M) Metal 3 graphics and framebuffer drivers
- [Arxusion / AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) for native MediaTek MT7921 Wi-Fi 6 on macOS Tahoe
- [flxxxxddd / SimpleMtkBtFw](https://github.com/flxxxxddd/SimpleMtkBtFw) and [laobamac / SimpleMtkBtFw](https://github.com/laobamac/SimpleMtkBtFw) for MediaTek MT7921 Bluetooth firmware and AirPods/HCI patches
- [MonkaKokosowa / XhciNudge](https://github.com/MonkaKokosowa/XhciNudge) for fixing the AMD Rembrandt single-MSI xHCI interrupt bug
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) and [Acidanthera VoodooPS2](https://github.com/acidanthera/VoodooPS2) for touchpad and keyboard support
- [USBToolBox](https://github.com/USBToolBox/kext) for USB port mapping
- [1Revenger1 / ECEnabler](https://github.com/1Revenger1/ECEnabler) for Embedded Controller battery field support
- [Mieze / RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) for Realtek Ethernet support
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide

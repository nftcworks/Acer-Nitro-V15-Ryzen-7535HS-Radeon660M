# Acer Nitro V 15 (ANV15-41-R2M0) Hackintosh EFI

![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.7.3-0B0D12?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-7C5CFF?style=flat-square)
![iGPU](https://img.shields.io/badge/Radeon%20660M-Metal%203%20(Daily)-16A34A?style=flat-square)
![dGPU](https://img.shields.io/badge/RTX%202050-Metal%204%20(Experimental)-2563EB?style=flat-square)
![Wireless](https://img.shields.io/badge/MT7921-Wi--Fi%206%20%2B%20BT%20%2B%20AirDrop%20%2B%20Continuity-0D9488?style=flat-square)

> [!IMPORTANT]
> **Recommended daily driver: AMD Radeon 660M (`Radeonized v0.1.1`)** — full **Metal 3** hardware acceleration, **144 Hz / 60 Hz**, working brightness slider, and cooler/quieter laptop thermals (RTX 2050 powered off via `SSDT-dGPU-Off.aml`).
> **Experimental RTX 2050 option also verified:** Dual-EFI booting with **[NullMoth 2.8.1](https://github.com/nullmoth/nvidia-macos-driver)** + **[PrimeBridge 0.7.1](https://github.com/myvoow/PrimeBridge)** enables **4 GB Metal 4** acceleration on the internal panel (`~71.9 Hz`), without brightness control and at higher temperatures.

OpenCore 1.0.8 EFI for the **Acer Nitro V 15 (`ANV15-41-R2M0`)** running **macOS Tahoe 26.7.3 (Build 25G342, Darwin 25.6.0)** (`MacBookPro16,2` SMBIOS).

![macOS Tahoe 26.7.3 on Acer Nitro V 15](assets/tahoe.jpg)

---

## Hardware Overview

| Component | Hardware | Status in macOS Tahoe 26.7.3 |
| :--- | :--- | :--- |
| **Laptop** | Acer Nitro V 15 (`ANV15-41-R2M0`) | Supported (InsydeH2O BIOS `V1.52`) |
| **CPU** | AMD Ryzen 5 7535HS (6C/12T, Zen 3+) | Working (27 AMD Tahoe kernel patches, `RestrictEvents`) |
| **iGPU (Default)** | AMD Radeon 660M (`1002:1681`, 512 MB UMA) | **Metal 3**, 144 Hz / 60 Hz, brightness slider via [Radeonized `v0.1.1`](https://github.com/FranciumOS-org/Radeonized) (Fn keys unverified) |
| **dGPU** | NVIDIA RTX 2050 (`10DE:25AD`, 4 GB) | Powered off by default via `SSDT-dGPU-Off.aml` (optional experimental Metal 4 via NullMoth + PrimeBridge) |
| **Audio** | Realtek ALC245 | Working internal speakers (`SimpleHDA 1.0.3`, `alcid=11`) |
| **Wi-Fi / BT** | MediaTek MT7921 (`14C3:7961` / `13D3:3606`) | Wi-Fi 6, Bluetooth, AirDrop (`awdl0`), and Continuity (`AirportMtkWlan 2.4.4` + `AirportMtkBt 2.4.4` + `XhciNudge 1.0.0`) |
| **Ethernet** | Realtek RTL8111 GbE | Working (`RealtekRTL8111 3.0.0`) |
| **Input** | PS/2 Keyboard (`10251758`) + PixArt Touchpad (`PIXA3848`) | Working (`VoodooPS2Controller 2.3.7` kbd-only + `VoodooI2C 2.9.1` / `VoodooI2CHID 1.0`) |
| **USB / Storage** | AMD Rembrandt xHCI + Dual NVMe SSDs | Working (`USBToolBox` + `UTBMap` + `XhciNudge 1.0.0` + `NVMeFix 1.1.3`) |
| **Battery** | Acer EC0 (`\_SB.BAT1`) | Working percentage and AC/battery state (`SSDT-EC.aml` + `ECEnabler` + `SMCBatteryManager`) |

---

## Working vs. Known Limitations

**Working (Daily AMD 660M EFI):**
- Full **Metal 3** hardware acceleration on Radeon 660M (`1920x1080` @ `144 Hz` / `60 Hz`) + brightness slider
- Native **Wi-Fi 6**, **Bluetooth**, **bidirectional AirDrop (`awdl0` Strategy B)**, **Apple Continuity**, and smooth USB input (`AirportMtkWlan 2.4.4` + `AirportMtkBt 2.4.4` + `XhciNudge 1.0.0`)
- Realtek ALC245 internal speakers, RTL8111 Ethernet, PS/2 keyboard, multi-touch I2C trackpad, battery readout
- RTX 2050 ACPI power-off (`SSDT-dGPU-Off.aml`) and dual-boot **Acer NitroSense** preservation (`CustomSMBIOSGuid = true`)

**Known Limitations:**
- **Sleep / Lid Close / Display Blanking:** Unresolved in both GPU modes (AMD S0ix is unsupported on macOS, and `RBAMDFramebuffer` does not cut eDP panel power on sleep). Shut down macOS when transporting.
- **iPhone Mirroring:** Unsupported on Hackintosh (Apple requires Apple Silicon or T2 hardware).
- **BIOS `V1.52` VRAM Lock:** Acer `V1.52` reverts custom AMD CBS UMA values on save, keeping the Radeon 660M carve-out at **512 MB** (do not force `UMAF`/`SREP`).
- **Built-in Webcam:** `ACER HD User Facing` is detected, but slow camera startup / freezing in Photo Booth remains unresolved.
- **Other Minor Limits:** No HDMI/USB-C DP output in AMD mode (HDMI is wired to the RTX 2050); WebGL MSAA (`antialias: true`) can render white on Radeonized.

---

## GPU Modes: AMD 660M (Default) vs. Experimental NVIDIA RTX 2050

| Feature | AMD 660M (`Radeonized v0.1.1`) — Default | NVIDIA RTX 2050 (`NullMoth 2.8.1` + `PrimeBridge 0.7.1`) |
| :--- | :--- | :--- |
| **API / VRAM** | **Metal 3** / 512 MB UMA carve-out | **Metal 4** / **4 GB** dedicated VRAM |
| **Internal Panel** | **144 Hz / 60 Hz**, zero tearing | **~71.9 Hz** (`direct-copy-engine`, single-buffered) |
| **Brightness Slider** | **Works** | **Does not work** (`AppleDisplay`, no `AppleBacklightDisplay`) |
| **Thermals / Battery** | **Cool & quiet** (RTX 2050 powered off) | **Hotter & louder** (~78-79 C GPU core on desktop load) |
| **HDMI Port** | Disabled | Available (external HDMI stability/rates still unverified) |

**Verified RTX 2050 Test Summary:**
- On a secondary `F12` Dual-EFI profile (`NullMoth 2.8.1` + `PrimeBridge 0.7.1` dev snapshot `c139af5` with `c241ca6` flicker fix, `3dde18b` timing fix, and `NVRM_EVENT_WAIT=1`), the internal display ran in `direct-copy-engine` mode (`1920x1080 @ 71.89 Hz`) with **Metal 4**, and initial black flicker under animations was mostly resolved after the follow-up update and switching output back to **Realtek ALC245**.
- Sustained video/GPU benchmarks and external HDMI output still need testing; **stick with AMD 660M as the daily driver** for battery life, brightness control, and lower heat. *(Technical Dual-EFI wiring notes are in [AI-GUIDE.md](AI-GUIDE.md).)*

![macOS Tahoe 26.7.3 Experimental NVIDIA RTX 2050 Metal 4 via NullMoth and PrimeBridge](assets/tahoe-nvidia.jpg)

---

## Quick Setup Guide

1. **Generate Your Own SMBIOS (Required):**
   The `EFI/OC/config.plist` in this repo uses placeholder SMBIOS values (`CHANGE_ME_GENSMBIOS`). Run [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) for **`MacBookPro16,2`**, fill in `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` under `PlatformInfo -> Generic`, and validate with OpenCore 1.0.8 `ocvalidate`.
2. **BIOS Settings:**
   Disable **Secure Boot** and **Fast Boot**, set SATA/Storage to **AHCI**, and leave Radeon UMA VRAM at stock **512 MB** (`V1.52`).
3. **Install macOS Tahoe & Radeonized:**
   Install macOS Tahoe 26.7.3 with this `EFI/`, then run the **Radeonize** app from [FranciumOS-org/Radeonized](https://github.com/FranciumOS-org/Radeonized) so it embeds your machine's VBIOS in `RembrandtGPU.kext` and installs `/Library/Extensions/RBAMDFramebuffer.kext` (keep `WhateverGreen.kext` removed and `csr-active-config` = `ZwoAAA==`).
4. **Windows Dual-Boot Settings (Admin PowerShell):**
   - Disable Fast Startup (prevents `EXITBS:START` hangs) and enable UTC clock:
     ```powershell
     Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power' -Name HiberbootEnabled -Value 0
     Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\TimeZoneInformation' -Name RealTimeIsUniversal -Type DWord -Value 1
     ```
   - **Acer NitroSense** works out of the box when booting Windows via OpenCore (`CustomSMBIOSGuid = true` + `UpdateSMBIOSMode = Custom`).
   - **Do not run `Reset NVRAM`** casually on Acer InsydeH2O BIOS — it can wipe custom UEFI boot entries. If Bluetooth disappears after rebooting from Windows, perform a full Shut Down for 30 seconds and cold-boot.

---

## Optional macOS Tweaks

- **Power & Battery (`pmset`):** Disable wakeups and enable Low Power Mode on battery (note: macOS `pmset` applies `lowpowermode 1` on battery, though the menu-bar battery icon stays white on AMD):
  ```sh
  sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0 womp 0
  sudo pmset -b lowpowermode 1
  ```
- **Lower Power & Heat:** Switch to **60 Hz** on battery (**System Settings -> Displays**) and enable **Reduce Transparency** (**Accessibility -> Display**).
- **Stop NTFS Spotlight Indexing:** Add your Windows and NTFS data drives in **System Settings -> Spotlight -> Search Privacy**.
- **Third-Party Mouse Speed & Smooth Scrolling:** Install **LinearMouse** or **Mos** (macOS caps third-party mouse acceleration/scrolling awkwardly by default).
- **Clean Boot Picker:** Remove `-v` and `debug=0x100` from `boot-args` once everything is verified (always keep `keepsyms=1`).

---

## Technical Reference (Expandable)

<details>
<summary>ACPI Tables, Kexts, Boot Arguments, and NVRAM Details</summary>

### ACPI (`EFI/OC/ACPI`)
- `SSDT-EC.aml`: Laptop-safe EC table keeping `\_SB.PCI0.LPC0.EC0` enabled (for `\_SB.BAT1`) + dummy `EC` (`ACID0001`).
- `SSDT-dGPU-Off.aml`: Calls `\_SB.PCI0.GPP0.PG00._OFF ()` under `_OSI ("Darwin")` only to cut RTX 2050 power (`PWEN = 0`) without affecting Windows.
- `SSDT-PLUG-ALT.aml`, `SSDT-USBX.aml`: Standard AMD CPU & USB power properties.

### Key Kexts (`EFI/OC/Kexts`)
- **Core / Graphics / Display:** `Lilu 1.7.2`, `RembrandtGPU 1.0.0`, `BrightnessKeys 1.0.3`, `RestrictEvents 1.1.6`
- **Power / Battery / Storage:** `VirtualSMC 1.3.8`, `SMCBatteryManager 1.3.8`, `ECEnabler 1.0.6`, `AppleMCEReporterDisabler 1.2`, `NVMeFix 1.1.3`
- **Audio / Network:** `SimpleHDA 1.0.3`, `RealtekRTL8111 3.0.0`, `AirportMtkWlan 2.4.4`
- **USB / Bluetooth:** `USBToolBox 1.2.0`, `UTBMap 1.1` (BT `13D3:3606` on `XHC1 -> HS03` as `255`), `XhciNudge 1.0.0`, `AirportMtkBtFw 2.4.4`, `AirportMtkBtPatcher 2.4.4`
- **Input:** `VoodooPS2Controller 2.3.7` (keyboard only, `10251758`-patched), `VoodooI2C 2.9.1` + `VoodooI2CHID 1.0` (`PIXA3848`)

### Boot Arguments & NVRAM
```text
npci=0x2000 alcid=11 -v debug=0x100 keepsyms=1 ps2kbdonly=1 xhcinudge=1 bt_pcie_srs=1 bt-transport-override=0
```
- **Never add `msgbuf=1048576` or `slide=0`** (both break boot on this Tahoe + AMD firmware).
- `7C436110-AB2A-4BBB-A880-FE41995C9F82`: `csr-active-config = ZwoAAA==` (`0x0A67`). `AirportMtkBt 2.4.4` remaps `13D3:3606` to native `SRS_7922` Continuity (`bt_pcie_srs=1 bt-transport-override=0`), so `bluetoothExternalDongleFailed` / `bluetoothInternalControllerInfo` are removed from `NVRAM -> Add` (and kept in `NVRAM -> Delete`).
- `4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`: `revcpu = 1`, `revcpuname = AMD Ryzen 5 7535HS` (`ProcessorType = 1537`).
- Quirks: `DisableIoMapper = true`, `CustomSMBIOSGuid = true`, `UpdateSMBIOSMode = Custom`, `SetApfsTrimTimeout = 0`, `LauncherOption = Full`, `HideAuxiliary = true`, `Target = 0`.

</details>

<details>
<summary>Building the EFI From Scratch (Optional)</summary>

1. Start from **OpenCore 1.0.8 Release** (`OpenRuntime.efi`, `OpenCanopy.efi`, `ResetNvramEntry.efi`, `HfsPlus.efi`, `Docs/Sample.plist`).
2. Merge the 27 AMD Tahoe kernel patches from [AMD-OSX/AMD_Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) and set `06` hex cores in `cpuid_cores_per_package`.
3. Compile `SSDT-EC.aml` and `SSDT-dGPU-Off.aml` (ASL sources in [AI-GUIDE.md](AI-GUIDE.md)) plus `SSDT-USBX.aml` and `SSDT-PLUG-ALT.aml`.
4. Map USB ports on Windows with [USBToolBox](https://github.com/USBToolBox/tool) (`13D3:3606` as Type `255`).
5. Add all kexts in load order (without `WhateverGreen.kext` or `AppleALC.kext`), patch `VoodooPS2Controller` for `10251758`, apply quirks/NVRAM/SMBIOS, validate with `ocvalidate`, and run **Radeonize** in macOS.

</details>

<details>
<summary>FAQ</summary>

- **Why does System Information show "AMD Radeon 680M"?** Both Radeon 660M and 680M share PCI ID `1002:1681`; Radeonized `v0.1.1` names both `AMD Radeon 680M`.
- **Can I use this on a Ryzen 7 7735HS / 6800H?** Yes — generate a fresh `MacBookPro16,2` SMBIOS, set core count to `08` (`ProcessorType = 3841`), map your own USB ports, verify your dGPU `_OFF` ACPI path, and run Radeonize on your machine.
- **Does Docker Desktop / Parallels (`Hypervisor.framework`) work?** No — `Hypervisor.framework` does not support AMD Hackintosh CPUs.

</details>

---

## AI Assistant Reference

For complete ACPI/PCI maps, custom SSDT ASL sources, kext load order, pitfalls, and Dual-EFI NVIDIA RTX 2050 notes, see **[AI-GUIDE.md](AI-GUIDE.md)**.

## Credits

- [Acidanthera](https://github.com/acidanthera) (OpenCore, Lilu, VirtualSMC, NVMeFix, RestrictEvents, BrightnessKeys, BlueToolFixup)
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) (AMD Vanilla kernel patches)
- [FranciumOS-org / Radeonized](https://github.com/FranciumOS-org/Radeonized) (AMD Rembrandt Metal 3 iGPU & framebuffer drivers)
- [NullMoth (`nullmoth/nvidia-macos-driver`)](https://github.com/nullmoth/nvidia-macos-driver) & [myvoow / PrimeBridge](https://github.com/myvoow/PrimeBridge) (Experimental RTX 2050 Metal 4 & muxless iGPU GOP bridge)
- [Arxusion / AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) (Native Wi-Fi 6, `AirportMtkBt` Continuity, and Strategy B AirDrop), [MonkaKokosowa / XhciNudge](https://github.com/MonkaKokosowa/XhciNudge)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [USBToolBox](https://github.com/USBToolBox/kext), [1Revenger1 / ECEnabler](https://github.com/1Revenger1/ECEnabler), [Mieze / RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X), [Dortania](https://dortania.github.io/OpenCore-Install-Guide/)

---

## License

The OpenCore configuration, custom SSDTs, and documentation in this repository are licensed under the **[MIT License](LICENSE)**.

Bundled third-party kexts, drivers, and patches (OpenCore, Acidanthera kexts, AMD Vanilla patches, Radeonized, AirportMtkWlan, SimpleMtkBtFw, XhciNudge, VoodooI2C, VoodooPS2, USBToolBox, ECEnabler, and RealtekRTL8111) remain subject to their respective upstream open-source licenses. Provided as-is with no warranty; not affiliated with Apple Inc. or Acer Inc.

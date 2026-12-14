# AI Assistant Technical Reference — Acer Nitro V 15 (ANV15-41-R2M0) Hackintosh

This file is an optional, machine-friendly technical specification and troubleshooting reference for AI coding assistants (and advanced users) working on an **Acer Nitro V 15 (`ANV15-41-R2M0`)** Hackintosh running **macOS Tahoe 26.7.3 (Build 25G342, Darwin 25.6.0)** with **OpenCore 1.0.8**.

---

## 1. Verified Hardware Map

| Subsystem | Exact Hardware / Identifier | ACPI / Bus Path | macOS Driver / Handling |
| :--- | :--- | :--- | :--- |
| **CPU** | AMD Ryzen 5 7535HS (6C/12T, Zen 3+ Rembrandt) | `\_SB.PLTF.C000..C00B` | 27 AMD Vanilla Tahoe kernel patches (`CoreCount = 0x06`), `AppleMCEReporterDisabler`, `RestrictEvents` (`revcpu=1`, `ProcessorType=1537`) |
| **iGPU** | AMD Radeon 660M (`PCI\VEN_1002&DEV_1681`, rev `0x0B`) | Internal eDP 1920x1080 @ 144 Hz / 60 Hz | Radeonized `v0.1.1`: `RembrandtGPU.kext` (OpenCore) + `/Library/Extensions/RBAMDFramebuffer.kext` (AuxKC, SIP `0x0A67`); brightness slider works (Fn keys unverified) |
| **dGPU** | NVIDIA GeForce RTX 2050 (`PCI\VEN_10DE&DEV_25AD`) | `\_SB.PCI0.GPP0.PEGP` (`PCI(0101)#PCI(0000)`) | Disabled on default AMD EFI via `SSDT-dGPU-Off.aml` (`\_SB.PCI0.GPP0.PG00._OFF ()`); optional experimental Metal 4 via Dual-EFI (`NullMoth 2.8.1` + `PrimeBridge 0.7.1`, see Section 7) |
| **dGPU Audio** | NVIDIA HDA (`PCI\VEN_10DE&DEV_2291`) | `\_SB.PCI0.GPP0.NHDA` (`PCI(0101)#PCI(0001)`) | Powered off with `GPP0` via `PG00._OFF ()` |
| **Audio** | Realtek ALC245 | HDEF / AZAL | `SimpleHDA 1.0.3` (`alcid=11`, requires `keepsyms=1`) |
| **Ethernet** | Realtek RTL8111 GbE | `GPP5.RTL8` | `RealtekRTL8111 3.0.0` |
| **Wi-Fi** | MediaTek MT7921 (`PCI\VEN_14C3&DEV_7961`) | PCIe (`DisableIoMapper=true` required) | `AirportMtkWlan 2.4.4` (Tahoe build, Strategy B `awdl0` / AirDrop active) |
| **Bluetooth** | MediaTek MT7921 (`USB\VID_13D3&PID_3606`, `MI_00`) | `\_SB.PCI0.GP17.XHC1` -> Port `PRT3` (`HS03`, Type `255`) | `AirportMtkBtFw 2.4.4` + `AirportMtkBtPatcher 2.4.4` (`bt_pcie_srs=1 bt-transport-override=0`, native `SRS_7922` Continuity) |
| **USB xHCI** | AMD Rembrandt single-MSI xHCI (`1022:161D`, `161E`, `15D6`, `15D7`) | `XHC1` (`161E`), `XHC2`, `XHC4` | `USBToolBox 1.2.0` + `UTBMap 1.1` + `XhciNudge 1.0.0` (`xhcinudge=1`) |
| **Keyboard** | Internal PS/2 Keyboard (`10251758`) | PS/2 | `VoodooPS2Controller 2.3.7` (`VoodooPS2Keyboard` only, `Info.plist` patched for `10251758`, `ps2kbdonly=1`) |
| **Touchpad** | PixArt I2C Touchpad (`PIXA3848`) | `AMDI0010` I2C | `VoodooI2C 2.9.1` (`VoodooGPIO`, `VoodooI2CServices`, `VoodooInput`) + `VoodooI2CHID 1.0` |
| **Embedded Controller** | Acer EC0 (`PNP0C09`) + Battery (`\_SB.BAT1`) + Lid (`\_SB.LID0`, `PNP0C0D`) | `\_SB.PCI0.LPC0.EC0` (all 6 DSDT mutexes `SyncLevel = 0`, battery in `SystemMemory` `ERAM`) | Laptop-safe `SSDT-EC.aml` (keeps `EC0` enabled + dummy `EC` `ACID0001`) + `ECEnabler 1.0.6` + `SMCBatteryManager 1.3.8` |
| **NVMe SSDs** | Dual PCIe NVMe SSDs | PCIe NVMe | `NVMeFix 1.1.3` + `SetApfsTrimTimeout = 0` |

---

## 2. Hard Rules and Known Pitfalls (Do Not Violate)

If an AI assistant edits this EFI or troubleshoots this laptop, **follow every rule below**:

1. **Plist XML Serialization (Critical — Causes 0.43 s Boot Panic `CR2=0x150`):**
   - On Windows, NEVER write macOS `.plist` files with raw `.NET XmlDocument.OuterXml`. It emits `<!DOCTYPE plist ... []>` and `<true />` / `<false />` (spaces before `/>`), which breaks XNU `OSUnserializeXML` and causes an immediate early kernel panic (`CR2=0x150`, no kext summary).
   - Always strip `[]` from `DOCTYPE`, convert `<(true|false|array|dict) />` to `<$1/>`, use UTF-8 without BOM with LF newlines, and validate `config.plist` with OpenCore 1.0.8 `ocvalidate` before writing to a live EFI.
2. **Never Add `msgbuf=1048576` on macOS Tahoe + AMD:**
   - Setting `msgbuf=1048576` in `boot-args` causes an immediate early kernel reset right after OpenCore hands off to macOS Tahoe on this platform.
3. **Never Enable `WhateverGreen.kext` or `-wegnoegpu` Alongside Radeonized:**
   - Radeonized (`RembrandtGPU.kext` + `RBAMDFramebuffer.kext`) explicitly conflicts with `WhateverGreen.kext`. Keep `WhateverGreen.kext` removed/disabled and keep `csr-active-config = ZwoAAA==` (`0x0A67`).
4. **Never Replace `SSDT-EC.aml` With a Desktop EC SSDT:**
   - Desktop `SSDT-EC.aml` templates return `_STA = 0` for `\_SB.PCI0.LPC0.EC0` under Darwin, keeping `ECOK = 0` and breaking `\_SB.BAT1` battery percentage (`0% / not installed`). Keep `EC0` active and inject only a separate dummy `EC` (`ACID0001`) device.
5. **Never Remove `XhciNudge.kext`:**
   - The four AMD Rembrandt xHCI controllers (`1022:161D`, `161E`, `15D6`, `15D7`) expose only 1 MSI interrupt vector, while `AppleUSBXHCI` places transfer completions on interrupter 1. Without `XhciNudge.kext`, every USB transfer stalls ~2 seconds until the MFINDEX wraparound — making external mice jumpy and causing MediaTek Bluetooth firmware upload (~1,500 WMT packets) to take ~50 minutes and hit `busy timeout[0], (60s): 'Wireless_Device'`.
   - Load `XhciNudge.kext` before Bluetooth kexts. Use `xhcinudge=4` (250 Hz, balanced battery/latency) or `xhcinudge=1` (1000 Hz gaming mice).
6. **Avoid Duplicate `VoodooInput.kext`:**
   - Keep `VoodooPS2Controller.kext/Contents/PlugIns/VoodooInput.kext`, `VoodooPS2Mouse.kext`, and `VoodooPS2Trackpad.kext` disabled (`false`). Only `VoodooI2C`'s bundled `VoodooInput.kext` should be enabled (`true`).
7. **MediaTek MT7921 (`13D3:3606`) Bluetooth, AirDrop, and Continuity Architecture:**
   - Do not mix `AirportMtkBt*` with `BlueToolFixup` or `SimpleMtkBt*` kexts, and never load `SimpleMtkWlan.kext` alongside `AirportMtkWlan.kext`.
   - **`AirportMtkWlan v2.4.4` Full Suite (`AirportMtkWlan.kext` + `AirportMtkBtFw.kext` + `AirportMtkBtPatcher.kext`)** maps `13D3:3606` to Apple's native `SRS_7922` Continuity mode, fixes Tahoe `bluetoothd` (`#53`) and USB device-request panics (`#56`), and enables Strategy B multi-channel `awdl0` / AirDrop (`#54`).
   - Required boot-args: `bt_pcie_srs=1 bt-transport-override=0` (and remove `-mtknoawdl`). Remove `bluetoothExternalDongleFailed` and `bluetoothInternalControllerInfo` from `NVRAM -> Add` while keeping both in `NVRAM -> Delete` under `7C436110-AB2A-4BBB-A880-FE41995C9F82`.
   - *(Legacy dongle-mode fallback if ever needed without AirDrop/Continuity: `BlueToolFixup 2.7.2` + `flxxxxddd/SimpleMtkBtFw 1.1.0` + `SimpleMtkBtPatcher 1.1.0` + `bluetoothInternalControllerInfo`/`bluetoothExternalDongleFailed` in `NVRAM -> Add`.)*
8. **Required Flags and Quirks That Must Stay Enabled:**
   - `Kernel -> Quirks -> DisableIoMapper = true` (required for `AirportMtkWlan` physical DMA rings).
   - `Kernel -> Quirks -> CustomSMBIOSGuid = true` + `PlatformInfo -> UpdateSMBIOSMode = Custom` (prevents OpenCore from injecting `MacBookPro16,2` into Windows, which otherwise breaks **Acer NitroSense** with "This version not supported").
   - `Kernel -> Quirks -> SetApfsTrimTimeout = 0` (prevents 10-30 s APFS TRIM boot hangs).
   - `keepsyms=1` in `boot-args` (required for `SimpleHDA`).
   - `Misc -> Boot -> LauncherOption = Full`, `HideAuxiliary = true`, and `Misc -> Debug -> Target = 0`.
9. **Kexts to Never Add on Ryzen 7535HS + Tahoe:**
   - Do NOT add `CPUFriend` (Intel-only), `AMDRyzenCPUPowerManagement` / `SMCAMDProcessor` (panic-prone on modern Ryzen + Sequoia/Tahoe, no idle battery gain), or `GenericUSBXHCI` (obsolete/panics).
10. **Never Edit or Delete EFI Partitions Blindly:**
    - On dual-SSD setups (Windows SSD + macOS/Storage SSD), verify the active EFI System Partition volume GUID and presence of `\EFI\Microsoft\Boot\bootmgfw.efi` before touching anything. Do not delete the secondary macOS GPT disk's empty ESP partition.
    - Always make a timestamped backup and verify SHA-256 after writing `config.plist` or kexts.
    - Avoid `Reset NVRAM` on Acer InsydeH2O BIOS unless prepared to re-register `\EFI\OC\OpenCore.efi` with `bcdedit`.

---

## 3. Exact ASL Source Code for Custom SSDTs

Compile both files with ACPICA `iasl`:

```sh
iasl SSDT-EC.dsl
iasl SSDT-dGPU-Off.dsl
```

### `SSDT-EC.dsl` (Laptop-Safe EC Table — Keeps `EC0` Active)

```asl
DefinitionBlock ("", "SSDT", 2, "ACRSYS", "ECLaptop", 0x00001000)
{
    External (_SB_.PCI0.LPC0, DeviceObj)

    Scope (\_SB.PCI0.LPC0)
    {
        Device (EC)
        {
            Name (_HID, "ACID0001")
            Method (_STA, 0, NotSerialized)
            {
                If (_OSI ("Darwin"))
                {
                    Return (0x0F)
                }
                Else
                {
                    Return (Zero)
                }
            }
        }
    }
}
```

### `SSDT-dGPU-Off.dsl` (Verified Against Acer Nitro V 15 OEM `SSD9`)

In OEM `SSD9`, `\_SB.PCI0.GPP0.PG00._OFF ()` sets `\_SB.PCI0.LPC0.EC0.VGAF = Zero`, calls `M219 (0x04, Zero)`, disables the PCIe link (`LNKD = One`), asserts PERST# (`REST = Zero`), and cuts the RTX 2050 power rail (`PWEN = Zero`).

```asl
DefinitionBlock ("", "SSDT", 2, "ACRSYS", "dGPUOff", 0x00001000)
{
    External (_SB_, DeviceObj)
    External (_SB_.PCI0.GPP0.PG00._OFF, MethodObj)

    Scope (_SB)
    {
        Device (RMD1)
        {
            Name (_HID, "RMD10000")
            Method (_INI, 0, NotSerialized)
            {
                If (_OSI ("Darwin"))
                {
                    If (CondRefOf (\_SB.PCI0.GPP0.PG00._OFF))
                    {
                        \_SB.PCI0.GPP0.PG00._OFF ()
                    }
                }
            }
        }
    }
}
```

---

## 4. Required Kext Load Order (`Kernel -> Add`)

Keep this exact dependency order:

1. `Lilu.kext`
2. `RembrandtGPU.kext`
3. `BrightnessKeys.kext`
4. `ECEnabler.kext`
5. `SimpleHDA.kext`
6. `VirtualSMC.kext`
7. `SMCBatteryManager.kext`
8. `RealtekRTL8111.kext`
9. `RestrictEvents.kext`
10. `USBToolBox.kext`
11. `AppleMCEReporterDisabler.kext`
12. `UTBMap.kext`
13. `VoodooPS2Controller.kext` -> `VoodooPS2Keyboard.kext` (other PS2 plugins `Enabled = false`)
14. `VoodooI2C.kext` plugins (`VoodooGPIO`, `VoodooI2CServices`, `VoodooInput`) -> `VoodooI2C.kext` -> `VoodooI2CHID.kext`
15. `AirportMtkWlan.kext` (`2.4.4`, `MinKernel = 25.0.0`, `MaxKernel = 25.99.99`)
16. `XhciNudge.kext` (`1.0.0`, must load before `AirportMtkBt*`)
17. `AirportMtkBtFw.kext` (`2.4.4`)
18. `AirportMtkBtPatcher.kext` (`2.4.4`)
19. `NVMeFix.kext` (`1.1.3`)

---

## 5. Diagnostic and Verification Commands (macOS Terminal)

```sh
# Boot args and NVRAM keys
nvram boot-args

# Loaded kexts check
kmutil showloaded --list-only | grep -i -E "Rembrandt|RBAMD|XhciNudge|AirportMtk|SimpleHDA|Brightness|NVMeFix|ECEnabler|Voodoo"

# Graphics Metal 3 check
system_profiler SPDisplaysDataType

# RTX 2050 power-off check (should return no active 10de:25ad PEGP device)
ioreg -l | grep -i -E "PEGP|NHDA|10de|25ad"

# Bluetooth & AWDL check (expect active awdl0 and working Continuity/AirDrop)
system_profiler SPBluetoothDataType
ifconfig awdl0

# Battery check
pmset -g batt

# Confirm CPU brand string (expect AMD Ryzen 5 7535HS)
sysctl -n machdep.cpu.brand_string
```

---

## 6. Known Unresolved Platform Constraints (Do Not Chase Dead Ends)

- **Display blanking on sleep**: `Radeonized v0.1.1` (`RBAMDFramebuffer.cpp` `setAttributeForConnection()`) acknowledges `kConnectionPower` without cutting panel power. Wait for an upstream Radeonized update rather than blind register writes.
- **S0ix / Lid deep sleep**: This laptop uses AMD Modern Standby (S0ix), which macOS x86_64 does not support natively; `AppleClamshellCausesSleep` is `No` and lid close, sleep, display blanking, and reliable wake remain unresolved in both AMD and NVIDIA modes.
- **HDMI / USB-C DP external displays (AMD mode)**: HDMI is wired to the NVIDIA RTX 2050 (powered off by default via `SSDT-dGPU-Off.aml` for battery life); USB-C DP PHY bring-up is not yet supported in Radeonized `v0.1.1`.
- **Locked 512 MB UMA VRAM (ANV15-41 BIOS V1.52)**: Acer's InsydeH2O `V1.52` firmware reverts custom `AMD CBS` `UMA_SPECIFIED` / `2G` settings on save. Do not advise `Smokeless_UMAF` or `SREP` for VRAM changes on `V1.52`.
- **Low Power Mode UI indicator**: `pmset -g live` / `NSProcessInfo` confirms Low Power Mode (`1` on battery, `0` on AC) is active when configured, but the menu-bar battery icon stays white on AMD Hackintosh (no `X86PlatformPlugin` wattage savings verified).
- **Built-in webcam (`ACER HD User Facing`)**: USB device is enumerated, but slow startup / freezing in Photo Booth remains unresolved.
- **iPhone Mirroring**: Unsupported on Hackintosh (requires Apple Silicon or T2 hardware). Wi-Fi 6, Bluetooth, AirDrop (`awdl0`), and Continuity work via `AirportMtkWlan v2.4.4` + `AirportMtkBt v2.4.4`. Note: during an earlier Bluetooth pairing attempt in NVIDIA mode, `bluetoothd` logged transient `SIGBUS` / APFS page-in errors before recovering and connecting a headset (`diskutil verifyVolume /` and SMART passed afterward; unresolved).

---

## 7. Experimental Dual-EFI NVIDIA RTX 2050 Mode (`NullMoth 2.8.1` + `PrimeBridge 0.7.1`)

Verified on **macOS Tahoe 26.7.3** using a second OpenCore EFI partition (booted via `F12`) sharing the same macOS volume and `AuxiliaryKernelExtensions.kc`. **Daily recommendation remains AMD 660M mode** for built-in screen brightness control and lower thermals.

### Dual-EFI Split
- **Primary EFI (Default — AMD 660M Mode):**
  - `SSDT-dGPU-Off.aml = true`, `RembrandtGPU.kext = true`, AMD Vanilla `Fix PAT` patches `= true`, `boot-args` includes `-nvoff -primeoff`.
- **Secondary EFI (`F12` — NVIDIA RTX 2050 Mode):**
  - `SSDT-dGPU-Off.aml = false` (RTX 2050 powered on), `RembrandtGPU.kext = false`, `AMFIPass.kext` (`1.4.1`) added after `Lilu.kext`.
  - AMD Vanilla `Fix PAT` patches (`_mtrr_update_action`) **disabled** (required by PrimeBridge so write-combined GOP framebuffer copies avoid 20x slowdown; `PA6 WC` verified).
  - `Misc -> Boot -> LauncherOption = Disabled` (never overwrite primary default UEFI boot entry) and `Misc -> Security -> Vault = Optional`.
  - `PrimeBridge.kext` installed in the secondary EFI `EFI/OC/Kexts/` ONLY.
  - `boot-args` includes: `-rbgpuoff nvfb=1 nvaccel=1 nvfbheads=4 nvfbforce=1 nvcursor=0 -nvrmnoflip -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0`.

### Verified Results (`NullMoth 2.8.1` + `PrimeBridge 0.7.1` dev `c139af5`)
- **Active Drivers / AuxKC:** Shared `AuxiliaryKernelExtensions.kc` must include `com.rembrandtgpu.fb` (`0.1.0`) alongside `com.nullmoth.NVRM`, `NVAccel`, `NVRMFB`, and `NVRMAGDC` (`2.8.1`) so switching between EFIs does not break AMD mode.
- **Renderer / Display:** `NVIDIA GeForce RTX 2050`, **4 GB VRAM**, **Metal 4**, `PrimeMode = direct-copy-engine`, `1920x1080 @ 71.89 Hz` (from `143.78 Hz` physical panel timing).
- **Flicker Mitigation:** Installing the upstream PrimeBridge frame-copy flicker fix (`c241ca6`) and `c139af5` snapshot (`3dde18b` timing fix + `NVRM_EVENT_WAIT=1` in `/Library/GPUBundles/nvmtl/nvrm610.conf`) mostly resolved earlier severe black flicker under animations (sustained video playback and external HDMI remain unverified).

### Known NVIDIA Mode Limits & Pitfalls
- **No Brightness Control:** Synthetic display registers as `AppleDisplay` (no `AppleBacklightDisplay`) because the panel stays physically wired to the AMD iGPU.
- **High Thermals / Fans:** Live `NVAccel` telemetry under desktop load measured **78-79 C** RTX core temp at 19-23% GPU utilization; use AMD mode for everyday laptop use, or test RTX mode with an external HDMI monitor plugged in before boot (native HDMI output, avoids synthetic forcing).
- **Audio Output Selection:** NullMoth `2.8.1` installs `NMXAudio.kext` (`1.0.0`) alongside `SimpleHDA` (`1.0.3`); verify **System Settings -> Sound -> Output** uses **Realtek ALC245 (Internal Analog Speaker)** if macOS defaults to `ATI R6xx (HDMI)`.
- **EFI Partition Targeting:** `diskNsM` numbers can shift across boots on dual-SSD laptops; always match the secondary NVIDIA EFI by partition UUID and confirm `-rbgpuoff` + `nvfb=1` in `config.plist` before editing.

### NVIDIA Mode Verification Commands
```sh
/usr/bin/python3 -I /Library/PrimeBridge/primebridge.py doctor --report
system_profiler SPDisplaysDataType SPAudioDataType
sysctl debug.nvaccel_iop_ok debug.nvaccel_surface_gpu_timeouts debug.nvaccel_iop_copy_skip
ioreg -r -c NVAccel -d 1 -l -w0 | grep -Eo '"(Temperature\(C\)|GPU Core Utilization %)"=[0-9]+'
kmutil inspect -a x86_64 -A /Library/KernelCollections/AuxiliaryKernelExtensions.kc | grep -E 'rembrandtgpu|NVRM|NVAccel|NMXAudio'
```

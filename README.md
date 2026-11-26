<div align="center">

# Shelby Recovery Tool - Android

![Shelby Recovery Tool](app-screens.png)

**Version:** 2.0 (Trial / Testing Build)
**Platform:** Android (APK)

</div>

MediaTek device management and flashing tool that runs directly on an Android device via USB OTG — no PC required. Control a target device's Fastboot/ADB state, flash firmware, manage root, and flash GSIs straight from your phone.

> ⚠️ **This is a trial/testing build.** Not stable, not final. Expect bugs — if you're a developer, pull it, test it, and help fix what breaks.

## 🆕 Features
- 🔧 **Fastboot Devices** — detect devices and read GETVAR info
- 📱 **ADB Tool** — getprop, shell, push & reboot
- 📦 **Firmware Flasher** — flash stock ROM images through Fastboot
- 🔓 **Shelby Root & Unroot** — root and restore boot images
- ⚡ **Shelby GSI Flash** — normal & empty-partition methods
- 🔄 **Power** — reboot and power-off options

## Requirements
- Android device with **USB OTG (host mode) support** — required to talk to the target device over USB
- Storage access permission (`MANAGE_EXTERNAL_STORAGE`) granted on first launch
- A USB-OTG adapter/cable to connect your target MediaTek device

## Installation
1. Download `Shelby_Recovery_Tool_v2_0.apk` from [Releases](../../releases).
2. Enable **Install unknown apps** for your browser/file manager.
3. Install the APK and grant storage + USB permissions when prompted.
4. Connect your target device via USB OTG and launch the tool.

## Permissions Used
| Permission | Why |
|---|---|
| `INTERNET` | Driver/firmware lookups, update checks |
| `MANAGE_EXTERNAL_STORAGE` | Read/write firmware images and backups |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Legacy storage access on older Android versions |

## Reporting Bugs
This is an early test build — if something breaks:
- Open an [Issue](../../issues) with your phone model, Android version, the tool section you were using, and a logcat snippet if you have one
- Note the target device's chipset and the operation attempted (flash, root, GSI, etc.)

## Developers
Developed with passion by the **Shelby Team**.

## License
See [LICENSE](LICENSE).

## Disclaimer
Flashing, rooting, and GSI operations can brick a target device if images don't match its exact chipset/model. Back up before writing anything.

---
#ShelbyRecoveryTool #AndroidTools #Fastboot #ADB #MediaTek #AndroidDevelopment

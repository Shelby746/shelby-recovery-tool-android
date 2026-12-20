<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A84FF,100:6C5CE7&height=210&section=header&text=SHELBY%20RECOVERY%20TOOL&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Android%207.0%2B%20%E2%80%A2%20MediaTek%20Servicing%20over%20USB%20OTG&descAlignY=58&descSize=17" width="100%" alt="SHELBY RECOVERY TOOL — Android 7.0+ • MediaTek Servicing over USB OTG" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=0A84FF&center=true&vCenter=true&width=680&lines=MediaTek%20servicing%20from%20an%20Android%20phone;Fastboot%20%E2%80%A2%20ADB%20%E2%80%A2%20GSI%20%E2%80%A2%20Root;USB%20OTG%20host%20mode;No%20PC%20%E2%80%A2%20No%20root%20on%20the%20host%20phone" alt="Typing animation" />
</div>

<h1 align="center">Shelby Recovery Tool — Android</h1>

<p align="center">
  MediaTek device servicing and firmware flashing from an Android phone over USB OTG.<br />
  No PC, no external ADB binary, no root on the host phone.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android%207.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/USB%20OTG-555555?style=for-the-badge&logo=usb&logoColor=white" alt="USB OTG" />
  <img src="https://img.shields.io/badge/Version%202.0%20trial-F59E0B?style=for-the-badge&logo=statuspage&logoColor=white" alt="Version 2.0 trial" />
  <img src="https://img.shields.io/badge/MediaTek-EC1C24?style=for-the-badge&logo=mediatek&logoColor=white" alt="MediaTek" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT license" /></a>
</p>

<p align="center">
  <img src="app-screens.png" alt="Shelby Recovery Tool v2.0: storage access, device session, menu and settings" width="720" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#download">Download</a> &nbsp;·&nbsp;
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#permissions">Permissions</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

---

## Overview

Shelby Recovery Tool runs a MediaTek service workflow on an Android phone acting
as a USB host. With an OTG adapter, the phone controls a target device through
Fastboot and ADB, flashes stock firmware, installs Generic System Images, manages
root images and works on individual partitions — without a desktop.

The app ships as a single APK. It does not require root on the phone that runs
it, and it does not need an external `adb` or `fastboot` binary.

> **Trial build.** v2.0 is published for testing. Back up the target device and
> keep the matching stock firmware before writing anything.

## Features

| Area | What it does |
| --- | --- |
| **Fastboot devices** | Detect attached devices and read `getvar` information. |
| **ADB tool** | `getprop`, shell commands, file push and reboot targets. |
| **Firmware flasher** | Write stock ROM images through Fastboot. |
| **Shelby Root & Unroot** | Flash patched boot images and restore stock boot images. |
| **Shelby GSI Flash** | Standard and empty-partition methods, including devices with limited `super` partition space. |
| **Partition manager** | Browse, back up, flash and erase partitions from the phone. |
| **Power** | Reboot and power-off options for the target device. |

The 2.0 menu also exposes storage status, connection steps, device identifiers,
DA protocol state and security configuration on the device session screen.

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby_Recovery_Tool_v2.0.apk`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/Shelby_Recovery_Tool_v2.0.apk) | 2.7 MB | `46e82b4b3852a7280bd70d8d918cba40221dbbaf4d677c28bbc377b6094c2185` |
| [`empty_partition.img`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/empty_partition.img) | 328 KB | `d872995e3adbfbf649a3930bffa7800a3f10e9aa227e6401ee3e8e7363a8ba12` |

The [v2.0 release](https://github.com/Shelby746/shelby-recovery-tool-android/releases/tag/v2.0)
lists both files. The previous
[v1.9 release](https://github.com/Shelby746/shelby-recovery-tool-android/releases/tag/v1.9)
remains available for comparison.

`empty_partition.img` is the blank image that accompanies the empty-partition GSI
method. It is not a firmware image for a specific device.

### Verify a download

```powershell
Get-FileHash .\Shelby_Recovery_Tool_v2.0.apk -Algorithm SHA256
```

On Linux or macOS:

```bash
sha256sum Shelby_Recovery_Tool_v2.0.apk
```

## Install

1. Download `Shelby_Recovery_Tool_v2.0.apk` from Releases.
2. Allow installation from unknown sources for the browser or file manager used
   to open the APK.
3. Install the APK and grant storage access when prompted. The app opens on the
   storage screen until `MANAGE_EXTERNAL_STORAGE` is granted.
4. Connect the target device through a USB OTG adapter and launch the tool.
5. Grant the USB permission dialog for the target device.

For ADB operations, USB debugging must be enabled and authorised on the target.
For Fastboot operations, the target must be in the bootloader or Fastbootd.

## Requirements

| Requirement | Notes |
| --- | --- |
| Host phone | Android 7.0 or newer, with USB host (OTG) support |
| Adapter | USB OTG adapter or cable compatible with the host phone |
| Target device | Exposes an ADB, Fastboot or Fastbootd interface |
| Storage | Free space for firmware images and partition backups |

USB host mode is a hardware feature. Some phones have an OTG-capable port but do
not provide enough power for the target; use a powered hub or a Y-cable in that
case.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Driver and firmware lookups, update checks |
| `MANAGE_EXTERNAL_STORAGE` | Read and write firmware images and backups |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Legacy storage access on older Android versions |

The APK is distributed outside Google Play. Verify the SHA-256 value before
installing a build obtained from anywhere other than this repository.

## What is in this repository

| Path | Contents |
| --- | --- |
| `app-screens.png` | Four 2.0 screens: storage access, device session, menu and settings |
| `RELEASE_NOTES_v2.0.md` | The 2.0 change list and trial-build status |
| `bug_report.md` | Bug report template |
| `LICENSE` | MIT license |

This repository distributes the 2.0 trial APK and its documentation. It does not
contain the Android source. The v1.9 source tree is published in the
[Shelby Recovery ADB Tool](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)
repository.

## Related builds

| Build | Platform | Where |
| --- | --- | --- |
| Shelby Recovery Tool 2.2 | Windows x64 | [Python and PySide6 desktop application](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source) |
| Shelby Recovery Tool 1.0.0 | Linux x64 | [Electron bundle](https://github.com/Shelby746/shelby-recovery-tool-linux-version) |
| Shelby Recovery ADB Tool 1.9 | Android | [Source and signed APKs](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code) |
| SHELBY VIBECODER 02 | Windows x64 | [Desktop agent console](https://github.com/Shelby746/Shelby-VibeCode-21) |

## Troubleshooting

### The target device is not detected

- Confirm the host phone supports USB host mode and that the adapter is an OTG
  adapter, not a charge-only cable.
- Try a different cable and port. Some phones require the adapter to be connected
  before the target is powered on.
- For Fastboot operations, put the target in the bootloader first. For ADB, enable
  USB debugging and accept the authorisation prompt on the target.

### Storage access is still blocked

`MANAGE_EXTERNAL_STORAGE` is granted from the system settings, not from a normal
runtime dialog on newer Android versions. Open **Settings → Apps → Shelby REC
Tool → Permissions → Files and media** and allow access, then reopen the app.

### A GSI install fails with a space error

The target's `super` partition may not have room for the selected image. Use the
empty-partition method and the supplied `empty_partition.img`, and confirm that
the GSI, boot and vbmeta images match the target's Android version and ABI.

### Installation is blocked

Android blocks APKs from unknown sources by default. Allow the browser or file
manager used to open the APK under **Install unknown apps**, then retry.

## FAQ

<details>
<summary>Does the host phone need root?</summary>

No. The app uses the Android USB Host API and implements the ADB and Fastboot
protocols in the application. Root is only relevant on the target device when a
root workflow is being performed.
</details>

<details>
<summary>Does it need a PC or platform-tools?</summary>

No. There is no desktop component and no external `adb` or `fastboot` binary.
</details>

<details>
<summary>Where is the source code for 2.0?</summary>

This repository publishes the 2.0 trial APK, screenshots and release notes. The
v1.9 Android Studio project is published in the
[ADB Tool repository](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code).
</details>

<details>
<summary>Why does the app ask for all-files access?</summary>

Firmware packages, boot images and partition backups are read from and written to
shared storage. The app has no scoped-storage alternative for arbitrary image
paths.
</details>

<details>
<summary>Can it flash any MediaTek device?</summary>

The Fastboot, ADB and partition operations are generic. The firmware and GSI
flows still depend on images that match the target chipset, partition layout and
Android version. A mismatched image can brick the device.
</details>

## Warning

Flashing, rooting and GSI operations can brick a target device when images do not
match its exact chipset and model. Back up the device before writing anything,
keep a copy of the stock firmware, and do not disconnect USB during a flash.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Shelby.

<p align="center">
  <img src="app-screens.png" alt="Shelby Recovery Tool for Android" width="720" />
</p>

<h1 align="center">Shelby Recovery Tool — Android</h1>

<p align="center">
  MediaTek device servicing and firmware flashing from an Android phone over USB OTG.<br />
  No PC, no external ADB binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84?style=flat-square" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/transport-USB%20OTG-555?style=flat-square" alt="USB OTG" />
  <img src="https://img.shields.io/badge/version-2.0-0A84FF?style=flat-square" alt="Version 2.0" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#requirements">Requirements</a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

## Overview

Shelby Recovery Tool runs a MediaTek service workflow directly on an Android
device acting as USB host. With an OTG adapter, the phone controls a target
device through Fastboot and ADB, flashes stock firmware, installs Generic System
Images, and manages root images — without a desktop.

The app is a single APK. It does not require root on the phone that runs it.

## Features

- **Fastboot devices** — detect attached devices and read `getvar` information.
- **ADB tool** — `getprop`, shell commands, file push and reboot targets.
- **Firmware flasher** — write stock ROM images through Fastboot.
- **Root and unroot** — flash patched boot images and restore stock boot images.
- **GSI flash** — standard and empty-partition methods for devices with limited
  `super` partition space.
- **Power control** — reboot and power-off options for the target device.

## Requirements

- Android 7.0 or newer on the host phone.
- USB OTG (host mode) support — required to communicate with the target device.
- Storage access permission (`MANAGE_EXTERNAL_STORAGE`) granted on first launch.
- A USB OTG adapter or cable compatible with the target device.

## Installation

1. Download `Shelby_Recovery_Tool_v2.0.apk` from [Releases](../../releases).
2. Allow installation from unknown sources for the browser or file manager used
   to open the APK.
3. Install the APK and grant storage and USB permissions when prompted.
4. Connect the target device through USB OTG and launch the tool.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Driver and firmware lookups, update checks |
| `MANAGE_EXTERNAL_STORAGE` | Read and write firmware images and backups |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Legacy storage access on older Android versions |

## Troubleshooting

Report an issue with the host phone model, Android version, the tool section in
use, the target device chipset, and the operation attempted. A `logcat` capture
helps when the failure is reproducible.

Open an [issue](../../issues) for bugs and [releases](../../releases) for builds.

## Warning

Flashing, rooting and GSI operations can brick a target device when images do
not match its exact chipset and model. Back up the device before writing
anything.

## License

MIT — see [LICENSE](LICENSE).

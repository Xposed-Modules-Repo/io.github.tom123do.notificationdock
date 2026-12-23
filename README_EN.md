<div align="center">

# Ongoing Notification Dock

**Turn ongoing notifications into a few small icons at the top of the notification shade**

[![ROM](https://img.shields.io/badge/ROM-HyperOS%204%20%2F%20Android%2017-ff6900?style=flat-square)](#compatibility-tested-environment)
[![Device](https://img.shields.io/badge/Device-Redmi%20K40%20(alioth)-1f6feb?style=flat-square)](#compatibility-tested-environment)
[![Framework](https://img.shields.io/badge/Framework-LSPosed-6e56cf?style=flat-square)](#compatibility-tested-environment)
[![Version](https://img.shields.io/badge/Module-0.8.0-2ea44f?style=flat-square)](#changelog)
[![Status](https://img.shields.io/badge/Status-hobby%20%2F%20personal%20use-8b949e?style=flat-square)](#disclaimer)

[English（AI translation）](README_EN.md) | [简体中文](README.md)

[GitHub repository](https://github.com/tom123Do/K40-Notification-Dock) · [Releases / download](https://github.com/tom123Do/K40-Notification-Dock/releases)

</div>

> [!NOTE]
> **Translation notice:** This English document is an **AI translation** of the original Chinese README ([README.md](README.md)). It is provided for convenience only; if there is any discrepancy, the Chinese original prevails.
>
> This is a **personal, hobby-use tool written with AI assistance**, intended for **entertainment and learning only**. It has been tested **only on a third-party HyperOS 4 (澎湃 OS 4) port for Redmi K40 (alioth)**. Do not install it on other devices, ROMs or versions. Updates are irregular and maintenance is not guaranteed.

---

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Compatibility (Tested Environment)](#compatibility-tested-environment)
  - [ROM Source](#rom-source)
- [Installation & Usage](#installation--usage)
- [Limitations & Risks](#limitations--risks)
- [Privacy & Data](#privacy--data)
- [Repository Structure](#repository-structure)
- [Build from Source](#build-from-source)
- [Changelog](#changelog)
- [Disclaimer](#disclaimer)

---

## Preview

<p align="center">
  <img src="docs/images/dock-open.png" alt="Expanded notification shade: three round icons to the right of the large clock" width="900">
</p>

When the notification shade is expanded, the docked ongoing notifications show up as round icons to the right of the large clock. Tap an icon to temporarily reveal the notifications of that app, tap again to dock them back. When the shade is collapsed, the icons disappear with the system panel — nothing is left behind on the home screen or lock screen.

Icons do not pop in abruptly; they **fade and slide in/out smoothly, mirroring the alpha, scale and translation of the system clock**:

| Expand · fade in | Collapse · fade out |
| :---: | :---: |
| ![fade-in animation](docs/images/fade-in.gif) | ![fade-out animation](docs/images/fade-out.gif) |

> The screenshot and GIFs come from screen recordings on a real K40. Only the clock, date, carrier and icon area are kept; no notification content or account info is included.

---

## Features

- **Ongoing notification → icon**: Uses the target app list configured in the original "常驻通知栏收纳栏" (Ongoing Notification Dock) app and turns currently displayed ongoing notifications into small icons at the top of the shade.
- **Tap to reveal / dock**: Tap an icon to temporarily show the docked notifications of that app; tap again to dock them back.
- **Long-press for settings**: Long-pressing a regular app's icon opens that app's system notification settings.
- **Special system USB / LSPosed icons**: Android's ongoing USB notifications (USB debugging, USB connection/charging, grouped notifications merged automatically) are shown as a built-in USB glyph; the LSPosed ongoing status notification is shown with the LSPosed icon.
- **Sync with clock animation**: Every frame, the icons mirror the system large clock's (`big_time`) alpha, translation and scale, fading out proportionally to its displacement. Icons are hidden and ignore touches on the lock screen or while the shade is closed.
- **Lock-screen protection**: When the device is locked, hidden notifications are restored and the icon bar is hidden.
- **Lightweight, zero permissions**: The APK declares no permissions at all (not even INTERNET). The code runs only inside the `com.android.systemui` process; it does not access the network, collect or upload any data.

---

## Compatibility (Tested Environment)

| Item | Value |
| --- | --- |
| Device | Redmi K40 / M2012K11AC / codename `alioth` |
| OS | Third-party port of **HyperOS 4 (澎湃 OS 4)**, version `OS4.0.0.9.XKHCNXM` |
| Android | Android 17 (SDK 37) |
| Build | `CP2A.260605.016` / fingerprint `Redmi/alioth/alioth:17/CP2A.260605.016/OS4.0.0.9.XKHCNXM:user/release-keys` |
| SystemUI | `17.03.260226.r` (versionCode `202602260`) |
| Root / framework | Magisk 30.7 + Zygisk Next 1.5.3 + **LSPosed 2.2.3 (7982)**, API 102 |
| Prerequisite app | **常驻通知栏收纳栏** installed and configured (package `dev.k40.dock`, tested 0.1.0-alpha) |
| Module | `io.github.tom123do.notificationdock` **0.8.0** (versionCode 8), minSdk 30 / targetSdk 35 (manifest values) |
| Screen / layout | Portrait, default display size only |

**Only the single environment above has been verified on a real device.** Other devices, other HyperOS versions, the official system, other ROMs, other resolutions / display sizes / fonts have not been verified.

### ROM source

For transparency, here is the origin of the HyperOS 4 environment used for testing:

- Nature: a **third-party port of HyperOS 4 for Redmi K40** — not an official OTA from Xiaomi for K40, and not anyi11's Build4.
- File name: `OS4.0.0.9.XKHCNXM-alioth.zip`
- Size: `6,269,986,378` bytes
- SHA-256: `b5efa3a9ecf70a7d0d1f76e1555974ad341392d02133ad6c6b2a0103a9496703`
- The `META-INF/com/google/android/updater-script` inside the zip is signed `By: @CoolJuvenile`, dated `20.08.2026`.
- The zip contains super / boot / vendor_boot images and install scripts — i.e. a complete flashable package.

> This repository **does not provide or distribute** that ROM, and has no affiliation with the porter or Xiaomi. To reproduce, find the ROM yourself and verify its hash; flashing is at your own risk.

---

## Installation & Usage

### Prerequisites

1. Redmi K40 (alioth) with an unlocked bootloader, rooted with Magisk, and LSPosed enabled.
2. The original "**常驻通知栏收纳栏**" app (`dev.k40.dock`) installed and configured: at least the docking mode (tested with `mode=2`) and the target app list.
3. You know how to use Recovery, ADB, and how to disable modules in LSPosed.

> [!CAUTION]
> **Enable a brick-rescue module before installing!** The author's own phone additionally uses the Magisk module **RescueX v3.5.11** (a watchdog-style rescue module; not included in this repository). Note that **a rescue module is not a silver bullet** — it has not been confirmed that such watchdogs can monitor and automatically disable an LSPosed module that crashes SystemUI repeatedly. Also prepare Recovery / ADB / LSPosed safe mode to disable the module, before installing.

### Installing

1. Download and install [`release/Dock-0.8.0.apk`](https://github.com/tom123Do/K40-Notification-Dock/releases/download/v0.8.0/Dock-0.8.0.apk).
   - APK SHA-256: `405525562364E34AA39DE0A1BD31E349AFFDDEE526A7CBB55B60DC818D0027DC`; application ID: `io.github.tom123do.notificationdock`.
2. Open LSPosed Manager → Modules → enable "常驻通知栏收纳为图标".
3. In scope, tick **only "System UI (`com.android.systemui`)"**.
4. Reboot the phone, or restart SystemUI once to load the module:
   ```sh
   adb shell su -c 'killall com.android.systemui'
   ```
5. Unlock the device, pull down the notification shade and check: the ongoing notifications of the target apps should now be docked as round icons to the right of the large clock.

### Usage

- **Tap an icon**: temporarily expand the docked notifications of that icon; tap again to dock them back.
- **Long-press an icon**: opens the system notification settings for that app (does nothing for `android.usb` and `android.lsposed`).
- At most **12 icons** are shown (6 per row, up to 2 rows).
- After changing the target list in the original app, the dock refreshes automatically within about 2 seconds; no reboot needed.

### Uninstall / rollback

1. Disable this module in LSPosed, then restart SystemUI or reboot; or
   ```sh
   adb uninstall io.github.tom123do.notificationdock
   ```
2. Once the module stops running, the previously hidden ongoing notifications are displayed normally again by the system.

---

## Limitations & Risks

**Compatibility limits**

- Tightly coupled to HyperOS 4's SystemUI internals: resource ids `normal_shade_header`, `big_time`, `date_time`, and class names / method signatures of `NotificationStackScrollLayout`, `ShadeExpansionStateManager`, `NotificationPanelViewController`. Minor ROM updates, themes, fonts, display size / DPI, tablets / foldables, landscape, split screen, control-center style, other clock styles, etc. may cause missing icons, misalignment or unresponsive taps.
- **Tested only on K40 in portrait with default display size.** In landscape or on wide screens the icon bar is not shown at all.
- The `android.usb` / `android.lsposed` special handling targets this HyperOS 4 build's notification ids/channels and the LSPosed ongoing notification channel; other versions may not be recognized.
- Maximum 12 icons (2 rows × 6); further targets are not shown.
- The LSPosed icon uses the LSPosed Manager icon; if Manager is not installed that icon is skipped.

**Functional limits**

- The module has no settings UI of its own; it fully reuses the configuration of the original "常驻通知栏收纳栏" app (SharedPreferences file `dev.k40.dock/dock`: `mode` and `apps`). If a future original-app update renames or changes the config format, the module may stop working.
- Only `mode=2` (dock mode) has been verified; other `mode` values are unverified.
- New apps are not docked automatically; add target apps in the original app first.

**Risk notice**

- This module runs inside the **SystemUI** process. Any failure may crash SystemUI, cause a crash loop, make the notification shade / status bar disappear, black-screen the device, or prevent unlocking. In extreme cases Recovery / ADB / brick rescue may be needed.
- The code is a local, pure view-layer hook with no network and no permissions, but that does not make it safe on arbitrary ROMs.
- This is a personal hobby project: **updates are irregular**, maintenance is not promised, and future system versions are not guaranteed to be supported.

---

## Privacy & Data

- Before release, all code, the build script, manifest, assets and the APK under `release/` were reviewed: they contain **no** author name, email, device serial number, local paths, account nicknames, notification titles/bodies, or original screenshots.
- The only device-related string in the source is the generic codename `alioth` (in a layout comment).
- The APK **declares no permissions** (no INTERNET), does not use the network, and does not collect or upload any data.
- The module only reads the original app's local configuration (`mode`, `apps`) to decide which notification rows to dock; it does not store or output notification titles or bodies.
- The LSPosed log prefix is `Dock `, printing only mode, icon count, position/size and shown/hidden state — no package names or notification content; exception logs may include system class names.
- Screenshots/GIFs in this repository are cropped to the clock, date, carrier and icons only, and contain no notification content.

---

## Repository Structure

```text
.
├─ README.md                  # Chinese README (original)
├─ README_EN.md               # English README (AI translation)
├─ CHANGELOG.md               # Version history
├─ docs/
│  └─ images/                 # Screenshot and animations
├─ release/
│  └─ Dock-0.8.0.apk          # Signed APK (debug key)
└─ source/
   ├─ Dock.java               # Module source
   ├─ AndroidManifest.xml     # Manifest (version, label, LSPosed metadata)
   ├─ build.ps1               # Windows build script
   └─ assets/xposed_init      # Entry class name
```

> `source/` does not include the third-party Xposed API jar; add it yourself before building (see below).

---

## Build from Source

**Requirements**

- Windows + PowerShell (script written to be PowerShell 5.1 compatible)
- JDK with `javac` (JDK 26 used for testing; bytecode target Java 8)
- Android SDK: `platforms/android-36` and `build-tools/36.0.0`, by default under `%LOCALAPPDATA%\Android\Sdk` (edit `$sdk` in `source/build.ps1` if yours differs)
- **Xposed API jar**: must contain package `de.rovb.android.xposed` (`XposedBridge`, `XposedHelpers`, `XC_MethodHook`, `XSharedPreferences`, etc.). Obtain it yourself and put it at `source/api.jar` (this repo does not ship that third-party jar)
- Signing uses `%USERPROFILE%\.android\debug.keystore` (alias `androiddebugkey`, password `android`); the release APK is debug-signed too. Replace it with your own keystore for a real release, and note that different signatures cannot upgrade-install over each other.

**Build**

```powershell
cd source
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
# output: source\Dock-0.8.0.apk
```

Pipeline: `javac` compile → `d8` dexing (`classes.dex`) → `aapt` package resources & manifest → `aapt add classes.dex` → `zipalign` → `apksigner sign` → `apksigner verify`.

**Secondary development**

You are welcome to download the source to study it, or hand it to an AI to modify it for you. Just keep the source attribution and take responsibility for your modified version. If you do, double-check the module name, scope, version and README wording.

---

## Changelog

| Version | Date | Notes |
| --- | --- | --- |
| **0.8.0** | 2026-12-23 | Renamed to "常驻通知栏收纳为图标"; added HyperOS 4 / LSPosed / K40 tags and Chinese + English docs; privacy review completed; unified log prefix to `Dock `; added preview images and public-repo metadata. Application ID renamed to `io.github.tom123do.notificationdock`; same features as 0.7. |
| 0.7 | 2026-12-23 | Icons now fade in/out with the system large clock (alpha, scale, translation); removed the hard cut-in and the brief single-frame flicker on collapse. |
| 0.1 – 0.6 | 2026-12 | Internal iterations: ongoing-notification detection, docking, icon bar, tap to reveal/dock, long-press notification settings, special USB/LSPosed icons, lock-screen handling, etc. Not released. |

See [CHANGELOG.md](CHANGELOG.md) for details (Chinese only).

---

## Disclaimer

This is a personal, **entertainment-only** hobby tool provided "as is", without any express or implied warranty. **It has only been tested on the author's own Redmi K40 (alioth) running a third-party HyperOS 4 port (`OS4.0.0.9.XKHCNXM` / Android 17)**, and has not been verified on any other device, ROM or version.

Using this module — as well as flashing ROMs, rooting, LSPosed, etc. — may cause data loss, system instability, unbootable devices or voided warranties; **you bear all such risks yourself**. Enable a brick-rescue module and back up your data before installing. The author is not liable for any direct or indirect loss arising from the use of, or inability to use, this module.

Please follow the laws and regulations of your jurisdiction and do not use this project for any unlawful purpose. This project is not affiliated with Xiaomi, HyperOS, Redmi, LSPosed or their affiliates; all trademarks belong to their respective owners.

This project is **updated irregularly** and may stop being maintained at any time. If you need changes, download the source and send it to an AI for secondary development.

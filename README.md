<div align="center">

# Statusbar Order Overlay

**Reorder your Android status bar icons, with no ROM editing required.**

<img width="1234" height="455" alt="preview" src="https://github.com/user-attachments/assets/225bddf6-9744-4e38-a05b-8a340ee70a28" />

</div>

---

## Purpose

**Statusbar Order Overlay** is a systemless Magisk module that ships a Runtime Resource Overlay (RRO). It overrides the framework's `config_statusBarIcons` list to change the order in which status bar icons are displayed.

By default, the mobile network group (network type + signal bars) is drawn **before** Wi-Fi. This module places the **mobile group after Wi-Fi** and leaves every other icon in its original position, with the battery icon last.

---

> **Note:** The network type icon (e.g. `5G+`) is drawn inside the mobile icon's own layout in SystemUI. This module moves the **whole group** and can't change the order inside it. Doing that would require a separate SystemUI layout overlay.

---

## Requirements

- Android 11 or newer (`minSdk 30`)
- Root access through **Magisk**, **KernelSU**, or **APatch**
- A device with a `/product` partition (most modern devices)

---

## Download

Click the button below to download the latest flashable module:

<div align="center">

[![Download](https://img.shields.io/badge/Download-StatusbarOrderOverlay.zip-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jonjeexe/StatusbarOrderOverlay/releases/download/Main/StatusbarOrderOverlay.zip)

</div>

---

## Installation

You can flash the module with **any root manager**:

1. **Download** the ZIP from the button above.
2. Open your root manager:
   - **Magisk** → *Modules* → *Install from storage*
   - **KernelSU** → *Module* → *Install*
   - **APatch** → *Module* → *Install module*
3. Select `StatusbarOrderOverlay.zip` and flash it.
4. **Reboot** your device.
5. The overlay is enabled automatically on boot.

---

## Verify it's working

Run this in a terminal (or through `adb shell` with root):

```bash
cmd overlay list | grep io.github.jonjexe.overlay
```

A line starting with `[x]` means the overlay is **enabled** 🎉

To enable it by hand:

```bash
su -c "cmd overlay enable --user 0 io.github.jonjexe.overlay"
```

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Icons didn't change | Reboot once more and run the verify command above |
| Overlay not listed | Make sure the module is enabled in your root manager, then reboot |
| Bootloop | Boot to recovery or safe mode and remove the module from `/data/adb/modules/statusbar-order-overlay` |

---

## Build from source

```bash
git clone https://github.com/jonjeexe/StatusbarOrderOverlay.git
cd StatusbarOrderOverlay
./gradlew assembleRelease
```

The overlay APK is produced by the project's **GitHub Actions** workflow on every push.

> If `aapt2` errors on the `isStatic` / `priority` attributes, point the build to a `framework-res.apk` pulled from your ROM (see the comment in `app/build.gradle`).

---

## Module structure

```
 StatusbarOrderOverlay.zip
 ┣ module.prop
 ┣ customize.sh
 ┣ service.sh                  ← enables the overlay on boot
 ┣ META-INF/com/google/android
 ┗ system/product/overlay
    ┗ StatusbarOrderOverlay.apk
```

---

## Credits

- Created by **[@jonjexe](https://github.com/jonjeexe)**
- Android Open Source Project, for the overlay framework

---

<div align="center">

⭐ If you like this module, consider **starring** the repo!

</div>

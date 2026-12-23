# Blur Control Center

A custom control center for Android (built with **Xiaomi HyperOS** in mind) written in **Kotlin**, featuring real-time GPU blur (`RenderEffect`), customizable glass styles (**Blur**, **Frosted Glass**, and **Liquid Glass**), spring-physics animations, and **Shizuku** integration.

![Platform](https://img.shields.io/badge/Platform-Android%2012%2B-3DDC84?logo=android&logoColor=white)
![API](https://img.shields.io/badge/API-31%E2%80%9335-blue)
![Kotlin](https://img.shields.io/badge/Kotlin-100%25-7F52FF?logo=kotlin&logoColor=white)
![Releases](https://img.shields.io/github/v/release/Wisdito/BlurControlCenter?label=Release&color=2088FF)

---

## Features

### Design & Glass Engine
* **True full-screen overlay** covering both the status bar and navigation bar.
* **GPU-accelerated blur (`RenderEffect`)** from a single `MediaProjection` frame (with an automatic fallback to accessibility `takeScreenshot`, and a `#CC141418` background on `FLAG_SECURE` screens).
* **3 glass presets:**
  * **Classic Blur:** clean blurred background with a translucent dark tint.
  * **Frosted Glass:** heavy blur with a translucent frosted layer and subtle top highlight border.
  * **Liquid Glass:** diagonal specular gradient, boosted saturation, and dynamic **gyroscope parallax** reflections.
* **Auto Day/Night Theme:** save separate presets for light and dark mode and switch automatically based on the system theme.

### Animations & Interaction
* **Spring Physics:** fluid open/close transitions, elastic press feedback on buttons, and rubber-band overscroll on sliders.
* **Staggered entrance animations** across sections and the 4×4 tile grid.
* **Subtle haptic feedback** (configurable or toggleable).
* **Long-press expansion** for Wi-Fi, Bluetooth, Brightness, and a multi-stream Volume mixer, plus natural swipe-up dismissal from any empty area.

### Smart Media Player
* **Dynamic artwork colors** extracted automatically from the active `MediaSession` cover art.
* **Animated waveform progress bar** with interactive scrubbing (`seekTo`).
* **Audio output switcher** (speaker, Bluetooth devices, and battery level when exposed).

### Utilities & Shizuku
* **Shizuku-powered toggles:** Mobile Data, Wi-Fi, Bluetooth, Airplane Mode, Location, Battery Saver, and refresh rate (**60 Hz / 120 Hz**).
* **Extra controls:** **NFC**, **Hotspot**, **Screen Timeout** cycle, and **Flashlight strength levels** (Android 13+).
* **Battery indicator** in the header (percentage, charging status, and temperature).
* **Drag & Drop layout editor** to reorder tiles, toggle visibility, and switch sizes (1×1 or 2×1 pill).
* **Export / Import configuration** as JSON directly from the main app.

---

## Requirements

* **Android 12 (API 31)** or higher (`compileSdk` / `targetSdk 35`).
* **[Shizuku](https://shizuku.rikka.app/)** installed and running (for restricted system toggles).
* Required app permissions:
  * Accessibility Service
  * Notification Access
  * Modify System Settings (brightness and rotation)
  * Do Not Disturb Access
  * Location (to read the connected Wi-Fi SSID)
  * Screen Capture (`MediaProjection`) for real-time blur

---

## Installation

1. Go to the **[Releases](../../releases)** section of this repository.
2. Download the latest `app-debug.apk` from the most recent release.
3. Open the APK on your device and install it (enable *Install from unknown sources* if prompted).
   * *Updating from an older version?* Just install the new APK over the existing one to keep your permissions and settings.
4. Open **Blur Control Center** and grant the required permissions.

### Recommended HyperOS Setup

To prevent HyperOS from killing or restricting the service in the background:

1. **Restricted Settings** (if Accessibility or Notification Access is grayed out):  
   *Settings ▸ Apps ▸ Blur Control Center ▸ ⋮ (top right) ▸ Allow restricted settings*.
2. **Autostart:** enable it on the app info page.
3. **Battery saver:** set it to **No restrictions**.
4. **Lock in Recents:** open multitasking, long-press the app card, and tap the **lock** icon.

---

## Building from Source

### Option 1: GitHub Actions (No PC required)
This repository includes `.github/workflows/build.yml`, which automatically unzips `BlurControlCenter.zip`, applies any required patches, and builds the debug APK on every push to `main` or `master`.

### Option 2: Android Studio
1. Extract `BlurControlCenter.zip`.
2. Open the folder in **Android Studio** and wait for Gradle sync to finish.
3. Go to **Build ▸ Build Bundle(s) / APK(s) ▸ Build APK(s)**.
4. Find the output at `app/build/outputs/apk/debug/app-debug.apk`.

---

## Known Notes

* The **`MediaProjection`** permission resets after every device reboot; until granted again, the panel falls back to accessibility screenshots.
* The swipe-down trigger uses an invisible strip on the right side of the status bar (while active, it replaces the native Control Center gesture in that corner).
* **Screen Recording** (`com.miui.screenrecorder`) and **Smart Hub** depend on HyperOS system packages; if unavailable, they fall back to the corresponding settings screen.
* 

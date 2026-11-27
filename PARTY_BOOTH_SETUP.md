# Samsung Galaxy Tab A9+ Party Photobooth — Custom Setup & Changelog

This fork of `android-photobooth` has been customized specifically for running an unattended, kiosk-style party photobooth on a **Samsung Galaxy Tab A9+ (Wi-Fi)**.

---

## Customizations Made

1. **Paywall, Ads & Photo Limits Removed**
   - `PhotoQuotaPolicy.kt`, `PhotoQuotaRepository.kt`, `MonetizationViewModel.kt`: Unlimited photos always enabled; ads and Play Billing disabled.
2. **Offline/Local Stability (Firebase Telemetry Disabled)**
   - `AndroidManifest.xml`: Disabled Firebase Performance, Crashlytics, and Analytics collection so local builds never crash on rotation or network calls without a production Firebase key.
3. **Landscape-First 4-Shot Capture (Locked for Guests)**
   - `TemplateModels.kt` & `CameraCaptureManager.kt`: Default output resolution set to **1800×1200 (6×4 landscape)** for both single photos and the 2×2 grouped grid, with `ImageCapture` target rotation matched to the tablet's landscape display.
   - `CaptureScreen.kt`: Locked to **4-shot 2×2 mode** with **normal colors** (`PhotoFilter.NONE`). Framing and color filter pickers are hidden so guests cannot accidentally change settings.
4. **Per-Shot Preview & Retake**
   - `CaptureScreen.kt` & `CaptureViewModel.kt`: After each of the 4 shots, a 4-second review screen shows the photo with **Keep & Next (4s)** (auto-advances hands-free) and **Retake Shot** (deletes that shot and restarts the 3-second countdown).
5. **6-File Export per Session (`Pictures/Photobooth/<EventName>/`)**
   - `CaptureViewModel.kt`: Every completed 4-shot session exports 6 files to the tablet's public `Pictures/Photobooth/<EventName>/` folder (via Android MediaStore):
     - 4 individual landscape JPEGs (`photo_*.jpg`)
     - 1 grouped 2×2 landscape JPEG (`group_*.jpg`)
     - 1 boomerang GIF playing forwards & backwards (`1 → 2 → 3 → 4 → 3 → 2`, `boomerang_*.gif`)
   - Saving to `Pictures/Photobooth/<EventName>/` keeps events separate and lets **Google Photos Backup** sync them live on Wi-Fi (and automatically queue uploads when offline).
6. **All-in-One Session QR Code + Full Event Album QR Code**
   - `ImageUploader.kt`: Switched `AnonymousUploader` to use **Catbox (`files.catbox.moe`)** first for reliable direct links.
   - `GalleryViewModel.kt` & `docs/session.html`: Tapping **QR Code** uploads all 6 session files to Catbox and generates a QR code pointing to `https://backpocket718.github.io/android-photobooth/session.html?...` displaying the 2×2 group shot, boomerang GIF, all 4 individual photos, and a link to the full event album.
   - `SettingsModels.kt`, `SettingsRepository.kt`, `SettingsScreen.kt`: Added **Full Event Album URL** under **Settings → Event**.
   - `CaptureScreen.kt`: Displays a **"Full Event Album"** QR code in the bottom-right corner whenever the booth is idle, plus a **Gallery** button in the bottom-left corner.
7. **Auto-Return Timers & Kiosk Mode**
   - `GalleryScreen.kt` & `NavGraph.kt`: Automatically returns to the live **Tap-to-Capture** screen after **25 seconds** of inactivity on the post-capture share screen (or **10 seconds** when browsing from the corner Gallery button), resetting whenever a guest taps or types.
   - `MainActivity.kt`: Keeps the screen awake permanently (`FLAG_KEEP_SCREEN_ON`) and hides both the status bar and Samsung navigation/taskbar in immersive fullscreen mode.
   - `HomeScreen.kt`: Added a **Kiosk Mode (Lock to App)** button with one-tap `startLockTask()` and a shortcut to Android Security Settings.

---

## Building & Deploying on Any Computer

### Prerequisites
- **JDK 21** (e.g., Eclipse Temurin 21) with `JAVA_HOME` pointing to the JDK
- **Android SDK** (Platform 37, Build-Tools 36, Platform-Tools/`adb`)
- `local.properties` in the project root:
  ```properties
  sdk.dir=C\:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
  ```
- Placeholder `app/google-services.json` (already included locally for debug builds)

### Build & Install Commands (Windows PowerShell)
```powershell
# Build debug APK
.\gradlew.bat assemblePlayDebug

# Install onto connected tablet (with USB Debugging enabled)
adb install -r app\build\outputs\apk\play\debug\app-play-debug.apk

# Launch app
adb shell monkey -p com.charles.photobooth -c android.intent.category.LAUNCHER 1
```

---

## Party Day Checklist

1. **GitHub Pages (One-time):** In GitHub (`Backpocket718/android-photobooth`), go to **Settings → Pages → Source: Deploy from a branch (`main`, `/docs`)** so `docs/session.html` is live.
2. **Create a Google Photos Shared Album** for the event and copy its share link.
3. **In Android Photobooth → Settings → Event:**
   - Set **Event Name** (e.g., `Christmas Party 2026`)
   - Paste the Google Photos link into **Full Event Album URL**
4. **In Google Photos on the Tab A9+:**
   - **Photos settings → Backup → Back up device folders →** turn on the event's `Photobooth` folder.
5. **Lock into Kiosk Mode:**
   - On the Home screen, tap **🔒 Kiosk Mode (Lock to App)** → enable **Pin app** in Security Settings (with PIN required to unpin) → tap **Pin App Now** → tap **Start Photobooth**!

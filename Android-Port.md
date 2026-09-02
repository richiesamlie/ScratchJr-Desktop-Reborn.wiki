# Android Port

ScratchJr Reborn includes a modern native Android port targeting **Android 16 (API 36)** with backward compatibility to **Android 8.0 (API 26)**. It runs on both tablets and handheld smartphones in landscape mode, maintaining full project interchangeability with the desktop editions.

---

## Architecture Overview

```text
┌─────────────────────────────── Android Native Shell ───────────────────────────────┐
│ MainActivity.kt         (Activity lifecycle, intent dispatch, immersive full screen)│
│  ├─ AndroidBridge.kt    (@JavascriptInterface bridge methods exposed to webview)    │
│  │    ├─ MediaCache.kt  (Bounded 50-entry synchronized LRU chunking cache)         │
│  │    ├─ WebChromeClient(Camera / microphone permission grants)                     │
│  │    └─ FileProvider   (Secure content:// URI provider for .sjr project exports)   │
│  └─ AndroidDatabaseManager (SQLiteOpenHelper with WAL mode & atomic .bak rotation)  │
└─────────────────────────────────────────────────────────────────────────────────────┘
        │ Bridge: `window.AndroidInterface`
        │ Security: androidx.webkit.WebViewAssetLoader
┌─────────────────────────────────── WebView ─────────────────────────────────────────┐
│ 4 Pages (assets/www/*.html)                                                         │
│  ├─ hostClient.js       (Binds webhost.js when AndroidInterface is present)        │
│  ├─ webhost.js          (Implements ScratchJrBridge contract over native calls)     │
│  ├─ webav.js            (MediaRecorder Opus recording & Canvas camera snapshot feed)│
│  └─ app.bundle.js       (esbuild bundle with responsive frame scale & touch mapping)│
└─────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Features & Hardening

### 1. Storage & Crash Durability
- **SQLite WAL Mode**: Write-Ahead Logging is enabled on `DbOpenHelper`, providing per-transaction durability against crashes and low-memory process kills (`am kill` process-death recovery verified).
- **Atomic File Swaps**: Media asset writes use `java.nio.file.Files.move(REPLACE_EXISTING)` with `.bak` backup rotation, eliminating race windows.
- **LRU Bridge Cache**: `MediaCache.kt` uses a synchronized 50-entry LRU cache, purged on `onTrimMemory(TRIM_MEMORY_MODERATE)`.

### 2. Smartphone & Tablet Responsive Scaling
- **The Problem**: ScratchJr's layout was originally designed for ~740px–768px minimum vertical heights. On smartphones in landscape, high DPI yields CSS viewport heights of only ~360px–412px, which previously pushed the block palette and script workspace off-screen.
- **The Solution**: `applyResponsiveFrameScale()` dynamically calculates `currentUiScale = window.innerHeight / 740` when height < 740px. Containers (`#frame`, `#libframe`, `#paintframe`) scale to fit the physical viewport, and `Events.getTargetPoint()` normalizes touch coordinates by `currentUiScale` for 1:1 touch precision.

### 3. Audio & Camera Subsystem
- **Opus Audio**: Microphone recordings are captured via `MediaRecorder` using standard Opus encoding inside WebM containers, avoiding deprecated native codecs.
- **Canvas Camera**: Live camera feeds stream into an HTML5 `<video>` element with an interactive cropping rectangle, snapping snapshots directly onto an in-memory `<canvas>`.

### 4. Project Interoperability (.sjr)
- **Import from Files**: `MainActivity.kt` handles `android.intent.action.VIEW` for `.sjr` files, queues the base64 content-URI stream, and flushes it into `PlatformBridge.loadProjectFromSjr` upon lobby load.
- **Native Share Sheet**: Exporting a project writes to `cacheDir/exports/` and fires an `Intent.createChooser` with `FileProvider` URI grants.

---

## Building the Android App

### Prerequisites
- **JDK**: Java 17 or Java 21 (ensure `JAVA_HOME` is set).
- **Android SDK**: `cmdline-tools`, platform `android-36`, build-tools `36.0.0`.
- **Node.js**: Node 20+.

### Step-by-Step Build Commands

1. **Build Web Assets**:
   ```powershell
   npm run build:android
   ```
   *Compiles the TypeScript renderer bundle and packages web assets into `android/app/src/main/assets/`.*

2. **Assemble Debug APK**:
   ```powershell
   cd android
   .\gradlew assembleDebug
   ```
   *Output APK: `android/app/build/outputs/apk/debug/app-debug.apk`*

3. **Assemble Release APK & AAB**:
   Set environment variables for signing (or build unsigned):
   ```powershell
   $env:ANDROID_KEYSTORE_FILE = "path/to/keystore.jks"
   $env:ANDROID_KEYSTORE_PASSWORD = "your-keystore-password"
   $env:ANDROID_KEY_ALIAS = "your-key-alias"
   $env:ANDROID_KEY_PASSWORD = "your-key-password"

   .\gradlew assembleRelease bundleRelease
   ```

---

## Testing & Sideloading

Install directly to an emulator or connected physical device via ADB:

```powershell
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

### Launch & Permissions
```powershell
adb shell am start -n org.scratchjr.android.debug/org.scratchjr.android.MainActivity
```

### Viewing Logs
```powershell
adb logcat -s ScratchJr-JS AndroidBridge Chromium
```

### Running Instrumented Database Tests
```powershell
cd android
.\gradlew connectedDebugAndroidTest
```
*(Runs the 6 SQLite persistence, atomicity, and migration test suites on the connected device).*

# ScratchJr Reborn Wiki

Documentation for **ScratchJr Reborn** (v2.18.0) — a modernized
universal multi-target port of ScratchJr for **Web & PWA (in-browser)**, **Desktop (Tauri v2 & Electron 45)**, and **Native Android**, built on Rust, Electron,
a native Kotlin shell, and WebAssembly SQLite with a fully typed, sandboxed architecture.

## Universal Platforms

- **🌐 [Web & PWA Online](https://richiesamlie.github.io/ScratchJr-Desktop-Reborn/play/)**: Instant access in any browser (Chromebooks, iPads, PCs) or installable as an offline PWA.
- **🚀 [Lightweight Desktop (Tauri v2 + Rust)](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: Ultra-fast, minimal memory (~30MB) native desktop edition for Windows (`.msi` / `.exe` / `.zip`).
- **🖥️ [Universal Desktop (Electron 45)](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: Battle-tested desktop builds for Windows (`.msi` / `.zip`), macOS (Intel & Apple Silicon), and Linux (`x64` / `arm64`).
- **📱 [Android App](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: High-performance Kotlin shell APK/AAB for Android 7.0+ (`compileSdk = 37`, `targetSdk = 36`, `minSdk = 24`).

## Documentation Index

- **[[Development-Guide]]**: building, running, testing (unit + CDP harnesses), packaging, and releasing for Web/PWA, Desktop, and Android.
- **[[Web-Port]]**: WebAssembly SQLite in-browser, IndexedDB persistence, Service Worker offline caching, and GitHub Pages dual-page deployment.
- **[[Android-Port]]**: native Android architecture, Kotlin shell, bridge specifications, ADB debugging, and phone responsive layout.
- **[[Engine-Architecture]]**: the editor engine, runtime execution model, Reborn blocks, and the modular seams (`EnginePorts` + `modelRegistry`).
- **[[IPC-Inventory]]**: every IPC channel between main and renderer, transport model, and how to add one.
- **[[Import-Export]]**: the `.sjr` project format — 1-click lobby export button, Ctrl+S editor export, drag-drop import, Android Intent import, and native Share Sheet export.
- **[[Changelog]]**: release history.

## Architecture at a glance (Quad-Host Model)

```text
┌──────────────────────── Renderer (sandboxed, strict TypeScript) ────────────────────────────────────────────────────────┐
│  UI singletons (Thumbs / Palette / ScriptsPane / SoundPicker / Undo…)                                                  │
│        ▲  EnginePorts (typed seam)      │ modelRegistry (WeakMap refs)                                                 │
│  editor/engine + editor/blocks          ▼                                                                              │
│  hostClient.js: routes to electronClient.js, tauriClient.js, webhost.js (Android), or browserClient.js (Web/PWA)       │
└───────────────┬───────────────────────────────────┬───────────────────────────────────────────┬────────────────────────┘
                │ (Electron IPC / Tauri Invoke)     │ (AndroidInterface bridge)                 │ (In-browser WASM / IDB)
┌───────────────▼──────────────┐  ┌─────────────────▼─────────────────────────┐  ┌──────────────▼────────────────────────┐
│ Desktop Backends             │  │ Android Native Shell (Kotlin / API 36)    │  │ Browser & PWA Host (browserClient.js) │
│ Electron 45 & Tauri v2 (Rust)│  │ AndroidBridge.kt + WebSecurityUtils.kt    │  │ WebAssembly sql.js (in-memory SQLite) │
│ db-intents / db.rs → media/  │  │ AndroidDatabaseManager.kt (SQLite WAL)    │  │ IndexedDB + Web Locks multi-tab guard │
└──────────────────────────────┘  └───────────────────────────────────────────┘  └───────────────────────────────────────┘
```

Key invariants:

- **Host-Neutral Web Core**: The web renderer runs identically in Electron, Tauri v2, Android WebView, and modern web browsers via `hostClient.js`.
- The renderer sends **no SQL text** — `src/lib/db-intents.ts` (Electron), `src-tauri/src/db.rs` (Tauri), `AndroidDatabaseManager.kt` (Android), and `src/browserClient.js` (Web) enforce strict table, column, and operator allowlists and compose parameterized SQL.
- `editor/engine` and `editor/blocks` have **zero runtime imports** of UI singletons or the `ScratchJr` god object; they use `EnginePorts`.
- Element→model lookups go through `modelRegistry.ts` — there are no `div.owner` expandos left.
- Media assets live as **files** under `Documents\ScratchJR\media` (Desktop), `files/media/` (Android), or IndexedDB store `media` (Web) with atomic `.bak` rotation on writes.
- Multi-resolution & mobile displays: Multi-resolution scaling (`1024×768` to `2560×1440`) and sub-740px smartphone responsive scaling (`currentUiScale = innerHeight / 740`) with 1:1 touch coordinate mapping.

## Quick Links
- **[Live Web App](https://richiesamlie.github.io/ScratchJr-Desktop-Reborn/play/)**
- **[Latest Releases](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases)**
- **[Source Code Repository](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn)**
- **[Sponsor on GitHub](https://github.com/sponsors/richiesamlie)**

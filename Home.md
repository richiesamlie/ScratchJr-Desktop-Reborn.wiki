# ScratchJr Reborn Wiki

Documentation for **ScratchJr Reborn** (v2.13.4) — a modernized
universal multi-target port of ScratchJr for **Web & PWA (in-browser)**, **Desktop (Tauri v2 & Electron)**, and **Native Android**, built on Rust, Electron,
a native Kotlin shell, and WebAssembly SQLite with a fully typed, sandboxed architecture.

## Universal Platforms

- **🌐 [Web & PWA Online](https://richiesamlie.github.io/ScratchJr-Desktop-Reborn/play/)**: Instant access in any browser (Chromebooks, iPads, PCs) or installable as an offline PWA.
- **🚀 [Lightweight Desktop (Tauri v2 + Rust)](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: Ultra-fast, minimal memory (~30MB) native desktop edition for Windows (`.msi` / `.exe` / `.zip`).
- **🖥️ [Universal Desktop (Electron)](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: Battle-tested desktop builds for Windows (`.msi` / `.zip`), macOS (Intel & Apple Silicon), and Linux (`x64` / `arm64`).
- **📱 [Android App](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/latest)**: High-performance Kotlin shell APK/AAB for Android 7.0+ (API 24 to 36).

## Documentation Index

- **[[Development-Guide]]**: building, running, testing (unit + CDP harnesses), packaging, and releasing for Web/PWA, Desktop, and Android.
- **[[Web-Port]]**: WebAssembly SQLite in-browser, IndexedDB persistence, Service Worker offline caching, and GitHub Pages dual-page deployment.
- **[[Android-Port]]**: native Android architecture, Kotlin shell, bridge specifications, ADB debugging, and phone responsive layout.
- **[[Engine-Architecture]]**: the editor engine, runtime execution model, and the modular seams (EnginePorts + model registry).
- **[[IPC-Inventory]]**: every IPC channel between main and renderer, transport model, and how to add one.
- **[[Import-Export]]**: the `.sjr` project format — 1-click lobby export button, Ctrl+S editor export, drag-drop import, Android Intent import, and native Share Sheet export.
- **[[Changelog]]**: release history.

## Architecture at a glance (Tri-Host Model)

```
┌──────────────────────── Renderer (sandboxed, strict TypeScript) ────────────────────────────────────────────────────────┐
│  UI singletons (Thumbs / Palette / ScriptsPane / Undo…)                                                                │
│        ▲  EnginePorts (typed seam)      │ modelRegistry (WeakMap refs)                                                 │
│  editor/engine + editor/blocks          ▼                                                                              │
│  hostClient.js: routes to window.scratchjr (desktop), webhost.js (Android), or browserClient.js (Web/PWA)               │
└───────────────┬───────────────────────────────────┬───────────────────────────────────────────┬────────────────────────┘
                │ (Electron IPC)                    │ (AndroidInterface bridge)                 │ (In-browser WASM / IDB)
┌───────────────▼──────────────┐  ┌─────────────────▼─────────────────────────┐  ┌──────────────▼────────────────────────┐
│ Desktop Main Process         │  │ Android Native Shell (Kotlin / API 36)    │  │ Browser & PWA Host (browserClient.js) │
│ ipc-handlers → db-intents    │  │ AndroidBridge.kt (direct media)           │  │ WebAssembly sql.js (in-memory SQLite) │
│ data-store → Documents/media │  │ AndroidDatabaseManager.kt (SQLite WAL)    │  │ IndexedDB backing (db_bytes & media)  │
└──────────────────────────────┘  └───────────────────────────────────────────┘  └───────────────────────────────────────┘
```

Key invariants:

- **Host-Neutral Web Core**: The web renderer runs identically in Electron, Android WebView, and modern web browsers via `hostClient.js`.
- The renderer sends **no SQL text** — `src/lib/db-intents.ts` composes parameterized statements on desktop; `AndroidDatabaseManager.kt` executes parameterized SQLite with WAL journaling on Android; `src/browserClient.js` runs parameterized statements in in-memory `sql.js` on Web.
- `editor/engine` and `editor/blocks` have **zero runtime imports** of UI singletons or the `ScratchJr` god object; they use `EnginePorts`.
- Element→model lookups go through `modelRegistry.ts` — there are no `div.owner` expandos left.
- Media assets live as **files** under `Documents\ScratchJR\media` (Desktop), `files/media/` (Android), or IndexedDB store `scratchjr-media` (Web) with atomic `.bak` rotation on writes.
- Mobile displays: Sub-740px smartphone displays use dynamic responsive scaling (`currentUiScale = innerHeight / 740`) with 1:1 touch coordinate mapping.

## Quick Links
- **[Live Web App](https://richiesamlie.github.io/ScratchJr-Desktop-Reborn/play/)**
- **[Latest Releases](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases)**
- **[Source Code Repository](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn)**

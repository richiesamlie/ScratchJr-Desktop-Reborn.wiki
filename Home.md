# ScratchJr Reborn Wiki

Documentation for **ScratchJr Reborn** (v1.9.0-android / v1.8.x) — a modernized
cross-platform port of ScratchJr for Windows, macOS, Linux, and Android, built on Electron
and a native Kotlin shell with a fully typed, sandboxed architecture.

## Documentation Index

- **[[Development-Guide]]**: building, running, testing (unit + CDP harnesses), packaging, and releasing for Desktop and Android.
- **[[Android-Port]]**: native Android architecture, Kotlin shell, bridge specifications, ADB debugging, and phone responsive layout.
- **[[Engine-Architecture]]**: the editor engine, runtime execution model, and the modular seams (EnginePorts + model registry).
- **[[IPC-Inventory]]**: every IPC channel between main and renderer, transport model, and how to add one.
- **[[Import-Export]]**: the `.sjr` project format — drag-drop import, File-menu export, Android Intent import, and native Share Sheet export.
- **[[Changelog]]**: release history.

## Architecture at a glance (Dual-Host Model)

```
┌──────────────────────── Renderer (sandboxed, strict TypeScript) ────────────────────────┐
│  UI singletons (Thumbs / Palette / ScriptsPane / Undo…)                                 │
│        ▲  EnginePorts (typed seam)      │ modelRegistry (WeakMap refs)                  │
│  editor/engine + editor/blocks          ▼                                               │
│  hostClient.js: routes to window.scratchjr (desktop) or webhost.js (Android)            │
└───────────────────────────┬───────────────────────────────────┬─────────────────────────┘
                            │ (Electron IPC)                    │ (AndroidInterface bridge)
┌───────────────────────────▼──────────────┐  ┌─────────────────▼─────────────────────────┐
│ Desktop Main Process                     │  │ Android Native Shell (Kotlin / API 36)    │
│ ipc-handlers → db-intents → sql.js       │  │ AndroidBridge.kt + MediaCache.kt (LRU)    │
│ data-store → Documents/ScratchJR/media   │  │ AndroidDatabaseManager.kt (SQLite WAL)    │
└──────────────────────────────────────────┘  └───────────────────────────────────────────┘
```

Key invariants:

- **Host-Neutral Web Core**: The web renderer runs identically in Electron and Android WebView via `hostClient.js`.
- The renderer sends **no SQL text** — `src/lib/db-intents.ts` composes parameterized statements on desktop; `AndroidDatabaseManager.kt` executes parameterized SQLite with WAL journaling on Android.
- `editor/engine` and `editor/blocks` have **zero runtime imports** of UI singletons or the `ScratchJr` god object; they use `EnginePorts`.
- Element→model lookups go through `modelRegistry.ts` — there are no `div.owner` expandos left.
- Media assets live as **files** under `Documents\ScratchJR\media` (Desktop) or `files/media/` (Android) with atomic `.bak` rotation on writes.
- Mobile displays: Sub-740px smartphone displays use dynamic responsive scaling (`currentUiScale = innerHeight / 740`) with 1:1 touch coordinate mapping.

## Quick Links
- **[Latest Releases](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases)**
- **[Source Code Repository](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn)**

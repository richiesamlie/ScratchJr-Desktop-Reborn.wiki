# ScratchJr Reborn Wiki

Documentation for **ScratchJr Desktop Reborn** (v1.7.x) — a modernized desktop
port of ScratchJr for Windows, macOS, and Linux, built on Electron 43 with a
fully typed, sandboxed architecture.

## Documentation Index

- **[[Development-Guide]]**: building, running, testing (unit + CDP harnesses), packaging, releasing.
- **[[Engine-Architecture]]**: the editor engine, runtime execution model, and the v1.7 seams (EnginePorts + model registry).
- **[[IPC-Inventory]]**: every IPC channel between main and renderer, transport model, and how to add one.
- **[[Import-Export]]**: the `.sjr` project format — drag-drop import, File-menu export, what rides inside the file.
- **[[Changelog]]**: release history.

## Architecture at a glance (v1.7)

```
┌────────────── Renderer (sandboxed, no Node) ──────────────┐
│  UI singletons (Thumbs / Palette / ScriptsPane / Undo…)   │
│        ▲  EnginePorts (typed seam)      │ modelRegistry   │
│  editor/engine + editor/blocks          ▼ (WeakMap refs)  │
│         window.scratchjr  = preload bridge (IPC only)     │
└──────────────────────────┬────────────────────────────────┘
                           │ structured DB intents / media IO
┌──────────────────────────▼────────────────────────────────┐
│ Main process: ipc-handlers → db-intents → sql.js           │
│              data-store → Documents/ScratchJR/media files  │
└────────────────────────────────────────────────────────────┘
```

Key invariants:

- The renderer sends **no SQL text** — `src/lib/db-intents.ts` composes
  parameterized statements from allowlisted tables/columns.
- `editor/engine` and `editor/blocks` have **zero runtime imports** of UI
  singletons or the `ScratchJr` god object; they use `EnginePorts`.
- Element→model lookups go through `modelRegistry.ts` — there are no
  `div.owner` expandos left.
- Media assets live as **files** under `Documents\ScratchJR\media`; the
  database stores project rows only. Legacy base64 rows are migrated on first
  launch and still readable as fallback.
- Legacy tablet/iOS wrappers are replaced by a modular `src/app/src/platform/`
  layer (`PlatformBridge`, `IO`, `MediaLib`) with backward-compatible aliases,
  eliminating dead mobile hooks.

## Quick Links
- **[Latest Releases](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases)**
- **[Source Code Repository](https://github.com/richiesamlie/ScratchJr-Desktop-Reborn)**

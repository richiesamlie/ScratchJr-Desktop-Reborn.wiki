# Editor Engine Architecture

How the ScratchJr Reborn editor (`v2.15.0`) works under the hood — the modular decoupling seams, the module graph, the runtime execution model, and the UI coordination. Read this before touching editor logic.

## Decoupling seams (read this first)

Three architectural seams keep the engine decoupled, host-agnostic, and testable:

- **`EnginePorts` (`src/app/src/editor/engine/ports.ts`)** — a typed interface installed once at boot (`entry/editor.ts`). Engine modules call `enginePorts().thumbsUpdatePages()`-style methods instead of importing UI singletons; there are zero runtime imports of `../ui/*` or the `ScratchJr` god object from `editor/engine/` or `editor/blocks/`.
- **`modelRegistry` (`src/app/src/editor/modelRegistry.ts`)** — a kind-tagged `WeakMap` replacing the legacy `div.owner` expando graph. Lookups use `getModelRefAs<Sprite>(el, 'sprite')` and DOM walkers use `findUpModelRefEl(el)`. A read-only debug hook lives at `window.__modelRefs` for tests/diagnostics.
- **Pure Geometry & Isolated Paint Canvas (`src/app/src/geom/GeometryMath.ts` & `src/app/src/painteditor/PaintCanvas.ts`)** — Bézier evaluation, point smoothing, curve downsampling, and polygon winding live in DOM-free `GeometryMath.ts`, while the paint editor uses its own dedicated offscreen canvas rather than `ScratchJr.workingCanvas`.

## Module graph (high level)

```text
ScratchJr (static orchestrator: story state, autosave, focus, statics;
           engine reaches it only via EnginePorts state accessors)
  ├── Stage          — pages[], current page, sprite/page operations, SD/HD resolution
  │     └── Page     — sprites list, backgrounds, trail canvas, current sprite, encode/decode
  │           └── Sprite — DOM div + image/svg asset, sounds, scripts, color/fade/trail state
  │                 └── Scripts — block containers, strip decode (recreateStrip)
  │                       └── Block / BlockArg — visual blocks, .next/.prev/.inside chains
  ├── Runtime        — thread scheduler (setInterval-driven state machine)
  │     └── Thread   — per-running-script execution state (thisblock, waitTimer, stack…)
  │           └── Prims — the primitives (Home, Say, Emote, Crayon, Move, FlipX, RandomPos, Color, Fade…)
  ├── Thumbs         — sprite strip + storyboard page strip UI, thumbnails, drag math
  ├── Palette / ScriptsPane / UI — block palette (comfortRatio spacing), script editing, chrome
  ├── SoundPicker / SoundLib — curated 16-sound modal picker & custom audio import
  ├── Undo           — snapshot-based undo (Project.getUndo + action)
  ├── Library        — character/background picker (media.json-backed)
  └── Events         — global pointer/touch/mouse drag & gesture normalization
```

## The runtime execution model

Scripts are block chains. When the green flag (or a touch/bump/color/message trigger) starts a script:

1. `ScratchJr.startCurrentPageStrips(['onflag', 'ontouch', ...])` finds matching
   top blocks and calls `Runtime.addRunScript(spr, block)`.
2. `Runtime` owns a `setInterval` tick loop (`Runtime.ts`) that calls
   `stepAll()` → `step(n)` per running thread.
3. `step(n)` is the state machine:
   - `waitTimer > 0` → decrement and return (primitives may span multiple ticks)
   - `yield` set by a primitive → return (e.g. a running animation)
   - `thisblock == null` → `endCase()` (thread finished)
   - otherwise → `runPrim()` — dispatch to `Prims[blocktype]`
4. Primitives advance the thread by setting `strip.thisblock = strip.thisblock.next!`
   (or pushing onto `stack` for `repeat`, or setting `waitTimer`/`yield` for
   multi-tick behavior like motion easing, `randompos`, `wait`, and `waitrandom`).

## Limits & layout constraints

| Limit / area | Where | Current value |
|---|---|---|
| Pages per project | `window.Settings.maxPages` in `Thumbs.updatePages` | `10` (`src/app/settings.json`) |
| Character sidebar height | `#library .spritethumbs` `max-height` | `calc(100% - 10.29vh-px)` |
| + button visibility | `.addsprite` / `#emptypage` | always visible (sized/pinned to fit) |
| Maximum canvas dimension | `SVG2Canvas.ts` / `Paint.ts` | `4096px` clamp (prevents OOM crashes) |

**Hard boundary:** `#blockspalette` (z-index 10) starts at the left
panel's bottom and covers everything below it in the left column. Left-column
UI must end above that line.

## Extending the editor

- **New primitive**: add the method to `Prims` (dispatch is by `blocktype`),
  register the block in `BlockSpecs.setupBlocksSpecs()` and `setupPalettesDef()`, add localized strings across all 12 locale files (`src/app/localizations/*.json`), and cover it with a
  jsdom test in `tests/unit/`.
- **New project data field**: add it to the typed bags in `Project.ts`
  (`ProjectData`/`PageData`/`SpriteData`), write it in
  `Sprite.getSpriteData()`/`Page.encodePage()`, read it in
  `Page.loadPageData()`/`Project.recreateObject()`, and extend the round-trip
  tests.
- **New IPC channel**: follow the checklist in [[IPC-Inventory]].

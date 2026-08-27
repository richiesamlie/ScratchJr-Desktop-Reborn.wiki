# Import & Export (.sjr)

`.sjr` files are the shareable project format: a ZIP containing
`project/data.json` (the project bag) plus every referenced user asset under
`project/{characters,backgrounds,sounds,thumbnails}/`.

## Import (drag & drop)

Drag one or more `.sjr` files **anywhere onto the lobby window**. Each file:

1. Is decoded and loaded via jszip (`IO.loadProjectFromSjr`).
2. `project/data.json` is validated against the format version.
3. The name is deduplicated ("My Project" → "My Project 2").
4. A new project row is created (`isgift = 1`, shown with a bow).
5. Every non-library asset is written into the media store
   (`Documents\ScratchJR\media\<md5>.<ext>`) — characters and backgrounds also
   get generated thumbnails and `usershapes` / `userbkgs` rows.
6. The lobby refreshes automatically once all assets settle.

Notes:

- **Library assets are not embedded** in `.sjr` files by design: the built-in
  characters/sounds ship with the app on every install, so referencing them
  locally always works.
- Sample-project assets are likewise excluded (they ship with the app).
- Projects exported from newer app versions are rejected with an upgrade
  message (format major-version check).

## Export

Two menu items under **File** (editor):

| Menu item | What it does |
|-----------|--------------|
| **Export Project (.sjr)...** | Zips the currently open project (`IO.zipProject`): `project/data.json` + every referenced user asset, STORE-compressed, base64 over IPC → native save dialog → binary write as `<Project Name>.sjr`. |
| **Export Stage as PNG...** | Composites the current page at **960×720** (opaque background, no thumbnail mask) using the same painter the thumbnails use (`Page.renderStageToCanvas`), then saves through a native save dialog. |

## Where data lives after import/export

```
Documents\ScratchJR\
├── scratchjr.sqllite          ← project rows (PROJECTS), usershapes/userbkgs,
│                                 PROJECTFILES only for legacy fallback
├── scratchjr.sqllite.bak      ← rolling backup
└── media\                     ← asset bytes as individual files
    └── <md5>.<ext>, <name>.<ext>
```

- Export reads assets from `media\` first; legacy in-database base64 rows are
  still readable as a fallback (pre-1.7.0 databases keep working).
- Import writes land as files; nothing user-facing is stored inside the
  database anymore.
- Uninstalling with `REMOVE_DATABASE=1` removes the whole `ScratchJR` folder,
  media included.

## Implementation map

| Piece | Location |
|-------|----------|
| Export zip build | `IO.zipProject` (`src/app/src/platform/IO.ts`) — jszip 3 `generateAsync` |
| Import merge | `IO.loadProjectFromSjr` — jszip 3 `loadAsync` + per-entry `async('binarystring')` |
| Menu wiring | `src/main.ts` (items) → `export-project-request` / `export-stage-request` events → `entry/editor.ts` handlers |
| Save dialogs | `save-sjr-file` / `save-stage-png` channels in `src/main/ipc-handlers.ts` |

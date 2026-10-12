# Import & Export (.sjr)

`.sjr` files are the shareable project format: a ZIP containing
`project/data.json` (the project bag) plus every referenced user asset under
`project/{characters,backgrounds,sounds,thumbnails}/`.

## Import

Multiple ways to import `.sjr`, `.zip`, and legacy `.sqlite` / `.db` projects:

| Method | Where | What it does |
|---|---|---|
| **1-Click Lobby Import Card** | Lobby (home screen) | Tap the dedicated "Open" project card in the Lobby to launch the native file picker (`.sjr`, `.zip`, `.sqlite`). |
| **Drag & Drop** | Lobby (home screen) | Drag and drop one or more `.sjr`, `.zip`, or legacy `.sqlite` files anywhere onto the lobby window. |
| **Menu: Import Project (.sjr)...** | Desktop File Menu | Click `File > Import Project (.sjr)...` on Electron or Tauri desktop builds to open the native file dialog. |
| **Keyboard Shortcut (`Ctrl+O` / `Cmd+O`)** | Desktop & Web | Triggers the file selection dialog to import a project. |

### Import Processing Flow

1. The archive is decoded and loaded via jszip (`IO.loadProjectFromSjr`) or SQLite WASM (`IO.loadProjectsFromSqlite`).
2. `data.json` is located (resilient to case, subfolders, and Windows `\` path separators).
3. The project format version is verified against compatibility limits (supports legacy `1.x`, modern `2.x`, `desktop-vX.Y.Z`).
4. The project name is deduplicated ("My Project" → "My Project 2").
5. Non-library assets are written to the media store (`media/<md5>.<ext>`) with generated thumbnails for `usershapes` and `userbkgs`.
6. On Web / PWA, debounced database transactions are flushed down to IndexedDB (`database_flush`).
7. The lobby refreshes in-place with `snap.wav` without page reload.

Notes:

- **Library assets are not embedded** in `.sjr` files by design: the built-in
  characters/sounds ship with the app on every install, so referencing them
  locally always works.
- Sample-project assets are likewise excluded (they ship with the app).
- Corrupted individual assets are isolated with warnings and do not fail the overall project import.

## Export

Multiple ways to export a project:

| Method | Where | What it does |
|---|---|---|
| **1-Click Lobby Export (`exportit.svg`)** | Lobby (project card) | Long-press or right-click any project card to reveal the green export button. Exports `.sjr` instantly without opening the editor. |
| **Keyboard Shortcut (`Ctrl+S`)** | Editor | Saves the latest project changes to SQLite, zips the project, and prompts to download/save as `<Project Name>.sjr`. |
| **Menu: Export Project (.sjr)...** | Desktop File Menu | Zips the open project (`IO.zipProject`): `project/data.json` + every referenced user asset, base64 over IPC → native save dialog. |
| **Menu: Export Stage as PNG...** | Desktop File Menu | Composites the current page at **960×720** (opaque background) using `Page.renderStageToCanvas`, saving as PNG. |
| **Web / Browser Download** | Web / PWA | Triggers native browser download of `<Project Name>.sjr`. |


## Android Import & Export

On Android, `.sjr` projects are fully interchangeable with desktop `.sjr` files:

### Android Import (Files & Apps)
- Tapping a `.sjr` file in Google Drive, Files, WhatsApp, or email opens ScratchJr via `android.intent.action.VIEW`.
- `MainActivity.kt` opens the content URI via `ContentResolver`, streams base64 data, and queues the payload.
- Upon lobby load (`document.body[data-scratchjr-page="home"]`), the payload is flushed to `PlatformBridge.loadProjectFromSjr()`.
- Assets are unpacked into `files/media/`, and the project row is inserted into SQLite with `isgift = 1` (rendered with a gift ribbon).

### Android Export (System Share Sheet)
- Tapping the Project Info ribbon tab in the editor provides **For Parents** / Share options.
- `AndroidBridge.sendSjrUsingShareDialog` / `sendExportedSjr` writes the `.sjr` package to `cacheDir/exports/`.
- Launches the native Android Share Sheet (`Intent.createChooser`) with `FileProvider` URI permission grants (`FLAG_GRANT_READ_URI_PERMISSION`).
- Can be shared directly to Google Drive, Nearby Share / Quick Share, email, or messaging apps.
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


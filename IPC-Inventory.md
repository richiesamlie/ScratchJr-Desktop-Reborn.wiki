# IPC Channel Inventory

Complete map of IPC between the main process (`src/main/ipc-handlers.ts`, `src-tauri/src/commands.rs`) and
the renderer. The renderer never touches `ipcRenderer` directly — it goes
through the preload bridge exposed as `window.scratchjr` (`src/preload.ts`,
typed by `IpcBridge` in `src/types/globals.d.ts`, adapted in
`src/electronClient.js` and `src/tauriClient.js`).

## Transport model

- **14 request/response channels** — `ipcRenderer.invoke` / `ipcMain.handle` (async, Promise-based; `io_getfile` and `io_getmedia` share the project media reader handler)
- **1 push channel** (renderer → main) — `ipcRenderer.send` / `ipcMain.on` (`app-closed-acked`)
- **6 push events** (main → renderer) — `webContents.send` / bridge callbacks (`app-close`, `databaseRestored`, `keyboard-shortcut`, `import-project-request`, `export-project-request`, `export-stage-request`)
- **0 `sendSync`** — the old synchronous transport was fully removed
- No raw `ipcRenderer` is exposed; only the named bridge methods cross the context bridge (`21` methods on `window.scratchjr`).

## Database access: intents, not SQL

`database_stmt` and `database_query` accept **structured intents**, not SQL
strings. The renderer sends `{ op, table, row?/where?/items?/order?/id? }`;
`src/lib/db-intents.ts` (and `src-tauri/src/db.rs` in Tauri) validates against allowlisted tables/columns and
composes parameterized SQL. Failure codes are distinct:

| Code | Meaning |
|------|---------|
| `-1` | Database not open |
| `-2` | Intent rejected (validation) |
| `-3` | SQL execution error |

The renderer logs the reason on every failure; success returns the INSERT
rowid or the changed-row count, exactly like the legacy contract.

## Main → Renderer (push events)

| Channel | Payload | Purpose |
|---------|---------|---------|
| `app-close` / `scratchjr:app-close` | none | Close handshake start; renderer saves then replies via `app-closed-acked` |
| `databaseRestored` / `scratchjr:database-restored` | none | DB restored from backup/`.restore`; lobby reloads |
| `scratchjr:restore-failed` | none | Tauri backup restore failed; logs error in renderer console |
| `keyboard-shortcut` | `'save' \| 'undo' \| 'redo' \| 'new' \| 'import'` | Global shortcut relay (Electron) |
| `import-project-request` / `scratchjr:import-project` | none | Menu or `CmdOrCtrl+O` asked to import a project; renderer opens file dialog / imports project |
| `export-stage-request` / `scratchjr:export-stage` | none | Menu asked for a stage PNG; renderer composes 960×720 and calls `save-stage-png` |
| `export-project-request` / `scratchjr:export-project` | none | Menu asked for a `.sjr` export; renderer zips the open project and calls `save-sjr-file` |

> Note: Tauri v2 emits typed `scratchjr:*` window events (`Emitter::emit` in `src-tauri/src/lib.rs`, subscribed via `window.__TAURI__.event.listen` in `src/tauriClient.js`), matching Electron's `webContents.send` push events without `eval()`.

## Renderer → Main (fire-and-forget send)

| Channel | Payload | Purpose |
|---------|---------|---------|
| `app-closed-acked` | none | Final ack: flush + save + close + exit |

## Renderer → Main (invoke/handle)

### Database

| Channel | Args | Return |
|---------|------|--------|
| `database_stmt` | intent (`DbIntent` structured object or JSON string) | rowid (INSERT) / changes (UPDATE, DELETE); negative = failure code |
| `database_query` | intent (`DbIntent` structured object or JSON string) | JSON rows array string; `'[]'` when unavailable |

### Settings & Resources

| Channel | Args | Return |
|---------|------|--------|
| `io_getsettings` | — | CSV: documentsPath, isTablet (`false`), soundPerm (`YES`), cameraPerm (`YES`) |
| `io_gettextresource` | filename | file contents or null |
| `io_getLang` | — | string from `--lang=xx` or null |

### File I/O (project-scoped)

| Channel | Args | Return |
|---------|------|--------|
| `io_setfile` | `{name, contents(base64)}` | name or -1 |
| `io_getfile` | name | base64 contents or null |
| `io_remove` | name | true/false |
| `io_cleanassets` | fileType ('png','svg','wav'→'webm') | true (deletes unreferenced assets) |
| `io_getmd5` | data | md5 hex or null |

### Media I/O

Media bytes live as files under `Documents\ScratchJR\media` (legacy base64
rows in `PROJECTFILES` are still readable). Direct single-call `io_getmedia`
is the primary transport.

| Channel | Args | Return |
|---------|------|--------|
| `io_getmedia` | name | full base64 or null (direct single-roundtrip) |
| `io_setmedia` | base64, ext | `<md5>.<ext>` (content-addressed) |
| `io_setmedianame` | base64, name, ext | `<name>.<ext>` |

### Audio

| Channel | Args | Return |
|---------|------|--------|
| `io_getAudioData` | name | `data:audio/(mp3\|wav\|webm\|ogg\|mp4);base64,...` or null |

### Export features

| Channel | Args | Return |
|---------|------|--------|
| `save-stage-png` | `{dataUrl, suggestedName}` | saved path or null (native save dialog) |
| `save-sjr-file` | `{dataB64, suggestedName}` | saved path or null (native save dialog) |

## How to add a channel

1. **`preload.ts` & `tauriClient.js`** — add the method to the `contextBridge.exposeInMainWorld`
   object (`ipcRenderer.invoke` for Electron; `tauriInvoke` for Tauri v2).
2. **`globals.d.ts`** — extend `IpcBridge` and `ScratchJrBridge` so all sides typecheck.
3. **Electron main side** — register `ipcMain.handle`/`on` in `ipc-handlers.ts`.
   For anything reaching the database, build a `DbIntent` via
   `src/lib/db-intents.ts` instead of passing SQL text.
4. **Tauri backend side** — register the command in `src-tauri/src/commands.rs` and
   expose it in `tauri::generate_handler![...]` in `src-tauri/src/lib.rs`.
5. If it's a menu-driven flow: add the menu item in `main.ts` (Electron) and `lib.rs` (Tauri),
   push an event, and handle it in the relevant entry file.

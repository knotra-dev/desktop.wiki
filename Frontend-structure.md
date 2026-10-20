# How the app works

```mermaid
flowchart TD
    UI["React UI"] --> Native["Desktop: Rust client"]
    UI --> Browser["Browser: fetch"]
    Native --> Engine["Knotra Engine"]
    Browser --> Engine
```

The app edits and displays workflows. The engine runs them and stores their execution history and output files.

| Local data | Where it lives |
| --- | --- |
| Native drafts, cache, and events | `workspace.sqlite` in the app's data directory |
| Browser drafts and settings | localStorage |
| Browser event history | IndexedDB |

To save a portable copy, open **Settings → Workspace → Export backup**. This produces a JSON file of drafts, package files, settings, and demo history. **Choose backup** previews that file before replacing local drafts. Engine runs and their output files need a separate [engine backup](https://github.com/knotra-dev/engine/wiki/Deployment#backups).

## Find the code

These paths are relative to the `desktop/` checkout created in [Development](Development).

| Path | Change it for… |
| --- | --- |
| `src/features/pipelines` | Canvas, YAML editor, package files |
| `src/features/engine` | Runs, Inbox, artifacts, execution views |
| `src/components` | Shared controls, graph, and code editor |
| `src/lib/engine` | Browser client and API validation |
| `src-tauri/src/backend` | Native networking and SQLite storage |
| `src/locales` | English and Russian interface text |

Reuse existing controls and Tailwind theme colors. Styles enter through `src/styles/index.css`; graph/editor integration styles stay beside their feature.

[Source](https://github.com/knotra-dev/desktop/tree/main/src) · [Native backend](https://github.com/knotra-dev/desktop/tree/main/src-tauri/src/backend)

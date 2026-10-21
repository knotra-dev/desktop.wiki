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

Saved model/MCP metadata and desired/applied engine snapshots live in app data; API keys and MCP tokens live in the system credential store. Existing-engine access tokens are session-only. These credentials are excluded from workspace backups.

To save a portable copy, open **Settings → Workspace → Export backup**. This produces a JSON file of drafts, package files, settings, and archived local history. **Choose backup** previews that file before replacing local drafts. Engine runs and their output files need a separate [engine backup](https://github.com/knotra-dev/engine/wiki/Deployment#backups).

## Find the code

These paths are relative to the `desktop/` checkout created in [Development](Development).

| Path | Change it for… |
| --- | --- |
| `src/features/pipelines` | Canvas, YAML editor, package files |
| `src/features/engine` | Runs, Inbox, response forms, artifacts, activity, and replay |
| `src/features/onboarding` | Optional first-launch tour and learning pipeline |
| `src/features/resources` | Model providers, external MCP servers, engine controls, and desktop MCP configuration |
| `src/components` | Shared controls, graph, and code editor |
| `src/lib/engine` | Browser client and API validation |
| `src-tauri/src/backend` | Native networking and SQLite storage |
| `src-tauri/src/setup` and `src-tauri/src/setup.rs` | Saved sources, credentials, discovery, owned runtime, and idle source application |
| `src/lib/desktopControl.ts`, `src/app/useDesktopControl.ts`, and `src-tauri/src/control.rs` | Live app MCP bridge, revisions, guarded edits, and session replay |
| `scripts/prepare-runtime.py` | Bundle matching engine CLI and sandbox helpers |
| `src/locales` | English and Russian interface text |

```mermaid
flowchart TD
    src["src/"] --> app["app/: startup, navigation, dialogs, persistence"]
    src --> features["features/: pipelines, engine, onboarding, resources"]
    src --> components["components/: shared graph and editor"]
    src --> lib["lib/: client, validation, storage"]
```

Use Tailwind utilities for layout and presentation. Reuse named light/dark colors in `src/styles/theme.css` and shared controls such as `button`, `icon-button`, `text-button`, `status`, and `node-icon` in `src/styles/primitives.css`. Styles enter through `src/styles/index.css`; feature state/descendant selectors and graph/editor integration stay beside the feature. Preserve base form/editor defaults and the vendor cascade layer.

[Source](https://github.com/knotra-dev/desktop/tree/main/src) · [Native backend](https://github.com/knotra-dev/desktop/tree/main/src-tauri/src/backend)

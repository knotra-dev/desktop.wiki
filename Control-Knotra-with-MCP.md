# Control Knotra with MCP

An assistant can create and edit pipelines, manage sources, and run workflows through Knotra's own MCP server. Its changes update the same workspace, Settings, and engine session shown in the app. **Keep Knotra open with its workspace loaded.**

This is separate from [adding external MCP tools to pipeline blocks](MCP-tools).

## Connect your assistant

1. Open **Settings → Control Knotra with MCP**.
2. Expand **MCP client configuration** and choose **Copy configuration**.
3. Add that server configuration to your assistant's MCP settings and connect it.
4. Have the assistant read `knotra://guide` and `knotra://schema/v1` before authoring pipelines.

The copied configuration uses the bundled Knotra CLI over stdio and points to the running app's local authenticated bridge. Use the configuration produced by your installed app rather than copying another computer's paths. The private bridge descriptor holds session authentication; it is not a model credential or a public engine endpoint.

## What the assistant can do

| Task | Tools |
| --- | --- |
| Inspect the app or show a section | `app_status`, `app_navigate` |
| Create, inspect, edit, delete, or validate drafts | `pipeline_list`, `pipeline_get`, `pipeline_create`, `pipeline_update`, `pipeline_delete`, `pipeline_validate` |
| Publish an immutable definition to the engine | `pipeline_publish` |
| Discover models and manage saved sources | `model_source_list`, `model_source_catalog`, `model_source_save`, `model_source_refresh`, `model_source_remove` |
| Start or inspect account login | `model_source_sign_in`, `model_source_sign_in_status`, `model_source_sign_in_cancel` |
| Discover and manage external MCP servers | `mcp_server_list`, `mcp_server_discover`, `mcp_server_save`, `mcp_server_refresh`, `mcp_server_remove` |
| Start, stop, or connect the engine | `engine_status`, `engine_start`, `engine_stop`, `engine_connect`, `engine_disconnect` |
| Run, inspect, cancel, resume, answer human requests, and manage artifacts | `engine_call`, `artifact_download` |

Account sign-in still requires the user to finish login. Saved API keys and tokens are write-only and are never returned by the tools. Source changes follow the same safe idle application as Settings changes.

## Author a pipeline that appears in the app

Ask the assistant to list sources and engine resources, read the authoring guide and schema, then create or edit the pipeline using those actual IDs. The schema defines block types, ports, bindings, and resource declarations. Assign sources and model IDs through each node's declared model alias; use engine-provided sandbox profiles and explicitly allowed MCP tools.

For an existing draft, read `pipeline_get` first and pass its returned revision as `expectedRevision` when updating or deleting. Omitted package files, entrypoint, and graph positions are preserved. File content is base64, including text files. Draft writes are saved locally and appear in the visual editor.

Unseen revisions are rejected. Unsaved drafts require an explicit `allowDirty:true`; the assistant should read and retain the intended edits first. Focused editing fields and open dialogs can reject changes or navigation as busy. Finish the edit in the app, read the latest state, then retry.

`pipeline_validate` reports local diagnostics. Publishing creates an immutable engine definition and does not start a run. For execution, read engine profiles/resources, publish, then use `engine_call` with `op:start`, the definition ID, profile, inputs, artifacts, and a durable `operationId`.

## Observe work and retry safely

`engine_call` has a fixed command vocabulary. It can list runs, instances, history, and human requests; respond using that request's output schema; and cancel, resume, or resolve work. Follow `nextCursor` for paginated results. `artifact_download` returns checked metadata and base64 bytes within the bridge's 8 MiB response limit; open larger files in the app.

Most app mutations require a unique `requestId`. Within the same app session, retry an uncertain action with the same ID and identical arguments. These receipts do not survive app restarts: after restarting, list/read and reconcile state before retrying an uncertain create or edit. A definitive busy rejection requires a new request ID after checking current state. Never reuse an ID for a different payload.

Engine writes use separate durable `operationId` receipts that survive restarts. `pipeline_publish` needs both IDs. In `engine_call` with `op:respond`, `requestId` identifies the human request; `operationId` identifies the durable response command. Do not substitute one for the other.

[User guide: control Knotra](https://knotra-dev.github.io/docs/en/docs/guides/control-knotra/) · [Engine connection](Engine-connection) · [Engine CLI](https://github.com/knotra-dev/engine/wiki/CLI)

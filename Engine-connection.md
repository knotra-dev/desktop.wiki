# Connect an engine

Start an engine using its [getting started guide](https://github.com/knotra-dev/engine/wiki/Getting-started).

1. Open **Settings** in Desktop.
2. Enter **Engine base URL** — usually `http://127.0.0.1:8787`.
3. Click **Save address**. Enter an access token if the engine requires one.
4. Click **Connect engine**.

The engine supplies model profiles, tools, and execution. Configure provider keys on the engine, not in Desktop.

| Connection | Requirement |
| --- | --- |
| Local native app | Engine running at the saved address |
| Browser preview | Engine started with `--cors-origin http://127.0.0.1:1420` |
| Remote engine | HTTPS and a bearer token |

Tokens last only for the session. Disconnecting clears them.

## If it won't connect

- **Connection refused:** check the engine is running and the address is correct.
- **Browser blocks the request:** make the engine's CORS origin match the preview URL exactly.
- **Remote HTTP rejected:** use HTTPS.
- **Command result uncertain:** use **Reconcile** on the original engine before submitting it again.

[Engine setup](https://github.com/knotra-dev/engine/wiki/Deployment) · [HTTP API](https://github.com/knotra-dev/engine/wiki/HTTP-API)

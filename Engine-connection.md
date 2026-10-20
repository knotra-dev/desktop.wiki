# Connect an engine

Start an engine using its [getting started guide](https://github.com/knotra-dev/engine/wiki/Getting-started).

1. Open **Settings** in Desktop.
2. Enter **Engine base URL** — usually `http://127.0.0.1:8787`.
3. Click **Save address**. For the default local setup, leave **Engine access token** empty.
4. Click **Connect engine**.

## Where do I get a token?

The person running the engine sets its token through `KNOTRA_TOKEN`. If you connect to someone else's server, ask its owner for the HTTPS address and token.

For your own local engine, a token is optional. To create one, stop the running engine and run these commands from your already configured engine checkout:

```sh
export KNOTRA_TOKEN="$(openssl rand -hex 32)"
printf '%s\n' "$KNOTRA_TOKEN"
make dev
```

Paste the printed value into **Engine access token**, then click **Connect engine**. Paste only the value, without `Bearer `. Keep it private and reuse the same value in `KNOTRA_TOKEN` on later starts; generating another token changes what clients must enter.

`quickstart` runs a local engine without a token. Leave the field empty for that setup.

| Connection | Requirement |
| --- | --- |
| Local native app | No token by default; use the configured value if `KNOTRA_TOKEN` was set for `serve` |
| Browser preview | Engine started with `--cors-origin http://127.0.0.1:1420` |
| Remote engine | HTTPS and a bearer token |

Tokens last only for the session. Disconnecting clears them.

## If it won't connect

- **Connection refused:** check the engine is running and the address is correct.
- **Browser blocks the request:** make the engine's CORS origin match the preview URL exactly.
- **Remote HTTP rejected:** use HTTPS.
- **Command result uncertain:** use **Reconcile** on the original engine before submitting it again.

[Engine setup](https://github.com/knotra-dev/engine/wiki/Deployment) · [HTTP API](https://github.com/knotra-dev/engine/wiki/HTTP-API)

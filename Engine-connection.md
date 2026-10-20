# Connect an engine

Desktop needs a separate running engine. Follow the [engine setup](https://github.com/knotra-dev/engine/wiki/Getting-started) first; keep its terminal open.

1. Open **Settings** in Desktop.
2. In **Engine base URL**, enter `http://127.0.0.1:8787` for the default local setup (without `/v1`). For another engine, get the full URL from its owner, including `https://`.
3. Click **Save address**. For the default local setup, leave **Engine access token** empty.
4. Click **Connect engine**.

You should see **Connected**, an engine ID, `knotra.desktop/1`, and a profile count. Next: [run your first workflow](Using-the-app).

## Browser preview needs one extra setting

For Desktop at `http://127.0.0.1:1420`, stop the engine with **Ctrl+C** in its terminal. For the source setup, restart from the configured `engine` folder:

```sh
KNOTRA_CORS_ORIGIN=http://127.0.0.1:1420 make dev
```

If you used quickstart, rerun your original command with `--cors-origin http://127.0.0.1:1420` added. Keep its `--dir`, provider, model and port options.

Reconnect in Desktop. The origin must match the browser URL exactly; `localhost` and `127.0.0.1` differ. Native Desktop does not need this setting.

## Where do I get a token?

**The default local quickstart needs no token.** For someone else's engine, ask its owner for the HTTPS address and token; a GitHub token will not work.

For a source engine started with `make dev`, its operator sets `KNOTRA_TOKEN`. To add one locally, stop that engine with **Ctrl+C**, then run in its configured `engine` folder (macOS/Linux shell; requires `openssl`):

```sh
export KNOTRA_TOKEN="$(openssl rand -hex 32)"
printf '%s\n' "$KNOTRA_TOKEN"
make dev
```

Paste the printed value into **Engine access token** and click **Connect engine**. Do not include `Bearer `. Keep the value private. For a browser preview, use the CORS command above instead of `make dev` in this same terminal.

The export lasts only in that terminal. Later starts must set `KNOTRA_TOKEN` to the same saved value; generating another changes the required token. `quickstart` does not enable token protection through this variable.

Desktop keeps the token only until you disconnect or close the app; enter it again when reconnecting.

## If it won't connect

- **Connection refused:** check the engine terminal is still running and its address matches Desktop.
- **Browser blocks the request:** restart with the CORS setting above.
- **No profiles available:** the engine operator must load a profile; the standard setup creates `local`.
- **Remote HTTP rejected:** use HTTPS.
- **Command result uncertain:** use **Reconcile** on the original engine before submitting it again.

[Engine setup](https://github.com/knotra-dev/engine/wiki/Deployment) · [HTTP API](https://github.com/knotra-dev/engine/wiki/HTTP-API)

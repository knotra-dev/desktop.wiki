# Connect an engine

Native Desktop can manage its own local engine or connect to an engine you run independently. Browser preview connects to an existing engine.

## Start the app-owned local engine

1. Add a [model source](Models-and-environments) or [MCP server](MCP-tools) in Settings. Saving connections does not start the engine.
2. Open **Settings → Local engine** and choose **Start local engine**. Docker must be available for local workflow services. Ollama is required only for an Ollama source.
3. When the engine is ready, return to the pipeline and select each block's source, model, tools, or code environment.

After its first setup, the configured engine starts automatically when you open Knotra. **Stop local engine** keeps sources and saved runs, and suppresses another automatic start during that app session. Closing Desktop stops this app-owned process; it does not erase its saved engine data.

Model-source and MCP-server edits are saved immediately and apply automatically once **all unfinished runs** finish. Running, paused, retrying, and human-waiting workflows keep their admitted connections. Complete or cancel those runs before expecting the new configuration to apply. Settings shows when changes are pending, applying, or being retried after a failure; a manual engine restart is not required.

## Connect an existing engine

Follow the [engine setup](https://github.com/knotra-dev/engine/wiki/Getting-started) first. Compose runs it independently of Desktop.

**Using browser preview?** Apply the [CORS setting below](#browser-preview-needs-one-extra-setting) before connecting. Native Desktop can connect immediately.

1. Open **Settings → Existing engine**.
2. In **Engine base URL**, enter `http://127.0.0.1:8787` for the default independent local setup, without `/v1`. For another engine, get its full HTTPS URL from its owner.
3. Click **Save address**. Leave **Engine access token** empty for an unprotected loopback engine; remote engines require a token.
4. Click **Connect engine**.

You should see **Connected**, an engine ID, `knotra.desktop/1`, and a profile count. This engine supplies its own connections and runtime settings. Local saved sources do not rewrite it, and background local startup does not replace your selected existing-engine session. **Use local engine** switches back explicitly.

Next: [run your first pipeline](Using-the-app).

## Browser preview needs one extra setting

For Desktop at `http://127.0.0.1:1420`, create `compose.browser.yaml` beside `compose.container.yaml`:

```yaml
services:
  engine:
    environment:
      KNOTRA_CORS_ORIGIN: http://127.0.0.1:1420
```

Run in that folder:

```sh
docker compose -f compose.container.yaml -f compose.browser.yaml up -d --wait
```

Use both `-f` files whenever you restart this engine for browser preview. Setting the variable only in the host terminal does not pass it into the container.

For the source setup, stop `make dev` with **Ctrl+C**, then restart from the configured `engine` folder:

```sh
KNOTRA_CORS_ORIGIN=http://127.0.0.1:1420 make dev
```

If you used quickstart, rerun your original command with `--cors-origin http://127.0.0.1:1420` added. Keep its `--dir`, provider, model and port options.

Reconnect in Desktop. The origin must match the browser URL exactly; `localhost` and `127.0.0.1` differ. Native Desktop does not need this setting.

## Where do I get a token?

**The default local setup needs no token.** For someone else's engine, ask its owner for the HTTPS address and token; a GitHub token will not work.

Advanced, source setup only: for an engine started with `make dev`, its operator sets `KNOTRA_TOKEN`. To add one locally, stop that engine with **Ctrl+C**, then run in its configured `engine` folder (macOS/Linux shell; requires `openssl`):

```sh
export KNOTRA_TOKEN="$(openssl rand -hex 32)"
printf '%s\n' "$KNOTRA_TOKEN"
make dev
```

Paste the printed value into **Engine access token** and click **Connect engine**. Do not include `Bearer `. Keep the value private. For browser preview, prefix `make dev` with `KNOTRA_CORS_ORIGIN=http://127.0.0.1:1420`.

The export lasts only in that terminal. Later starts must set `KNOTRA_TOKEN` to the same saved value; generating another changes the required token. `quickstart` does not enable token protection through this variable.

For Compose, use the same `export` and `printf` commands, then rerun your Compose `up -d --wait` command instead of `make dev` (both `-f` files for browser preview). Compose passes the token to the engine and CLI.

Desktop keeps the token only until you disconnect or close the app; enter it again when reconnecting.

## If it won't connect

- **Connection refused:** in the Compose folder, run `docker compose -f compose.container.yaml ps`; the engine should be healthy, and its address must match Desktop. For a source engine, check its terminal is still running.
- **`Failed to fetch` in the browser:** restart with the CORS setting above, then reconnect.
- **No profiles available:** the engine operator must load a profile; the standard setup creates `local`.
- **Remote HTTP rejected:** use HTTPS.
- **Command result uncertain:** use **Reconcile** on the original engine before submitting it again.

[Engine setup](https://github.com/knotra-dev/engine/wiki/Deployment) · [Engine CLI](https://github.com/knotra-dev/engine/wiki/CLI) · [HTTP API](https://github.com/knotra-dev/engine/wiki/HTTP-API) · [User guide](https://knotra-dev.github.io/docs/en/docs/getting-started/)

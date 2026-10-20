# Test and build

Complete [development setup](Development), then run these in a terminal inside `desktop`:

| Command | Result |
| --- | --- |
| `make check` | Style checks and tests pass; TypeScript/Vite creates `dist/` |
| `make native-check` | Rust formatting passes and tests report `ok`; the live-engine test is ignored |
| `make e2e` | Playwright starts the preview and reports passed tests; live-engine tests are skipped by default |
| `make desktop-build` | App and platform installers appear under `src-tauri/target/release/bundle/` |

Before the first `make e2e`, run `make e2e-install` in the same folder to download Chromium. Keep port `1420` free; stop a running native dev app first. A successful command ends without errors and returns to the shell prompt.

## Use a real engine

For live tests, [start a local development engine](Engine-connection) without a token and enable browser CORS. It needs the `local` profile, Docker, and the profile's model (default: Ollama `qwen3.5:9b`). Keep it running; use a second terminal in `desktop`:

```sh
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 make e2e
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 \
  cargo test --locked --manifest-path src-tauri/Cargo.toml \
  real_engine_commands_events_and_artifacts -- --ignored
```

Replace the endpoint if your engine uses another address. Expect the browser live tests to run instead of skip, and the Rust command to report `real_engine_commands_events_and_artifacts ... ok`. These tests create runs and artifacts; use a development engine. The Rust command also needs the native dependencies from [development setup](Development).

## Build just the macOS app

```sh
bun run desktop:build -- --bundles app
```

Output: `src-tauri/target/release/bundle/macos/Knotra.app`. Signing and notarization are not configured.

[CI workflow](https://github.com/knotra-dev/desktop/blob/main/.github/workflows/check.yml) · All commands: `make help`.

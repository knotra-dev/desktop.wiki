# Test and build

Complete [development setup](Development), then run these in a terminal inside `desktop`:

| Command | Result |
| --- | --- |
| `make check` | Biome, Python runtime/snapshot checks, frontend tests, and TypeScript/Vite build pass; output is `dist/` |
| `make native-check` | Rust formatting passes and tests report `ok`; the live-engine test is ignored |
| `make e2e` | Playwright starts the preview and reports passed tests; live-engine tests are skipped by default |
| `make desktop-build` | Prepares the matching bundled engine/helpers, then builds the app and platform installers under `src-tauri/target/release/bundle/` |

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

## Build the native runtime

Native development and packaging run `bun run runtime:prepare` automatically before starting Vite or building the frontend. This needs the matching engine checkout and its Go toolchain, as described in [Development](Development). Runtime checks include source support for saved connections, HTTP MCP discovery, and the desktop MCP control bridge. A missing feature fails preparation before replacing the existing runtime.

Use `KNOTRA_ENGINE_SOURCE` when the engine is not in the default sibling `../engine` folder. Runtime manifests record the engine revision, dirty state, platform, and file hashes. CI's native unit tests do not build or run a packaged app.

## Build just the macOS app

```sh
bun run desktop:build -- --bundles app
```

Output: `src-tauri/target/release/bundle/macos/Knotra.app`. For a local debug app, use `bun run desktop:build --debug --bundles app`; its output is under `src-tauri/target/debug/bundle/macos/`. Distribution signing and notarization require release configuration.

Frontend browser tests cover onboarding, model catalogs, per-block resources, external MCP Settings, tool arguments/results, human forms, activity views, and live app-control responses using fixtures. Native tests cover persistence, credential boundaries, safe source application, and the authenticated bridge. Real engine/provider acceptance remains separate.

[CI workflow](https://github.com/knotra-dev/desktop/blob/main/.github/workflows/check.yml) · All commands: `make help`.

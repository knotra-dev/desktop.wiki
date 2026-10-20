# Test and build

Run from the desktop checkout after `make install`:

| Command | Result |
| --- | --- |
| `make check` | Formatting/lint, engine snapshot tests, frontend tests, TypeScript and Vite build |
| `make native-check` | Rust formatting and tests; needs Tauri system dependencies |
| `make e2e` | Browser tests; starts the preview server automatically |
| `make desktop-build` | Native app and platform bundles |

Before your first browser test, install Chromium with `make e2e-install`.

## Use a real engine

Default browser tests use fixtures. Live-engine tests need a development engine and [browser CORS](Engine-connection):

```sh
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 make e2e
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 \
  cargo test --locked --manifest-path src-tauri/Cargo.toml \
  real_engine_commands_events_and_artifacts -- --ignored
```

These tests create runs and artifacts. Use [the development workspace](https://github.com/knotra-dev/dev) for paired engine/Desktop acceptance.

## Build just the macOS app

```sh
bun run desktop:build -- --bundles app
```

Output: `src-tauri/target/release/bundle/macos/Knotra.app`. Signing and notarization are not configured.

[CI workflow](https://github.com/knotra-dev/desktop/blob/main/.github/workflows/check.yml) · All commands: `make help`.

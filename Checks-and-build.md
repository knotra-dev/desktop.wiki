## Commands

| Command | Checks or output |
| --- | --- |
| `make check` | Biome formatting/imports/React lint, contract snapshot tests, frontend tests and build |
| `make native-check` | Rust formatting and tests; requires [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) |
| `make e2e-install` | Download Chromium explicitly; checks never install browsers |
| `make e2e` | Browser tests against a contract fixture; starts the preview server |
| `make desktop-build` | Native app and platform bundles; includes frontend build |
| `make format` | Format frontend code and Rust |

Run `make check` before submitting changes. `make help` lists individual lint/test/build targets; package scripts remain available for Tauri and Playwright.

## macOS app only

```sh
bun run desktop:build -- --bundles app
```

Output: `src-tauri/target/release/bundle/macos/Knotra.app`. Signing/notarization are not configured.

## Real-engine acceptance

Use a development engine with the bundled `local` profile and [preview CORS](Engine-connection). These tests create definitions, runs and artifacts.

```sh
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 make e2e
KNOTRA_E2E_ENDPOINT=http://127.0.0.1:8787 \
  cargo test --locked --manifest-path src-tauri/Cargo.toml real_engine -- --ignored
```

| Scope | Where |
| --- | --- |
| Desktop CI | `make check`, `make e2e`, `make native-check` |
| River/PostgreSQL + isolated Docker tools + browser/native clients | `make integration` in [knotra-dev/dev](https://github.com/knotra-dev/dev) |

Workspace CI checks a pinned engine/desktop pair. Integration uses a fixed HTTP inference provider; live-model acceptance is separate.

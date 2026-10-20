# Run locally

Install Make, **Bun 1.3.10**, and Python 3. The native app also needs Rust from [rust-toolchain.toml](https://github.com/knotra-dev/desktop/blob/main/rust-toolchain.toml) and the [Tauri system dependencies](https://v2.tauri.app/start/prerequisites/).

```sh
git clone https://github.com/knotra-dev/desktop.git
cd desktop
make install
make desktop
```

For a browser preview instead:

```sh
make dev
```

Open `http://127.0.0.1:1420`. Native development and browser preview share port `1420`; run one at a time.

You can edit drafts and try the guided demo offline. For real runs, [start and connect an engine](Engine-connection); Desktop does not start one.

Use [knotra-dev/dev](https://github.com/knotra-dev/dev) when changing the engine and Desktop together.

Next: [Using the app](Using-the-app) · [Checks and build](Checks-and-build). All commands: `make help`.

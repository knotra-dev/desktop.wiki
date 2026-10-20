## Prerequisites

Make, Bun **1.3.10**, Rust from [rust-toolchain.toml](https://github.com/knotra-dev/desktop/blob/main/rust-toolchain.toml) and [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

## Start

From the desktop checkout:

```sh
make install
make desktop
```

| Mode | Command | Address |
| --- | --- | --- |
| Native app | `make desktop` | Native window |
| Browser preview | `make dev` | `http://127.0.0.1:1420` |

Run one mode at a time; both use port `1420`. Guided demo works offline.

[Connect an engine](Engine-connection) separately. For paired engine/desktop work, use [knotra-dev/dev](https://github.com/knotra-dev/dev).

Run `make` for all commands. Next: [checks and build](Checks-and-build).

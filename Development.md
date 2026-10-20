# Run locally

Install [Git](https://git-scm.com/downloads/), [Node.js **22.12+**](https://nodejs.org/en/download), [Bun **1.3.10**](https://bun.sh/docs/installation#installing-older-versions), and [Python 3](https://www.python.org/downloads/). Check versions with `node --version` and `bun --version`.

For Make, macOS users run `xcode-select --install` in Terminal; Linux users install `make` through their package manager. On Windows, use the Bun equivalents below. The native app also needs [Tauri's prerequisites for your OS](https://v2.tauri.app/start/prerequisites/), including Rust; the repository selects its Rust version automatically.

## Open a browser preview

In Terminal (macOS/Linux) or PowerShell (Windows), choose the folder where you keep projects and run:

```sh
git clone https://github.com/knotra-dev/desktop.git
cd desktop
make install
make dev
```

On Windows, replace `make install` with `bun install --frozen-lockfile`, and `make dev` with `bun run dev`.

Wait for Vite to print its local URL, then open **http://127.0.0.1:1420**. Keep this terminal open. Edits under `src/` appear in the browser; **Ctrl+C** stops the preview.

## Open the native app

Stop the browser preview first. From the same `desktop` folder:

```sh
make desktop
```

On Windows, use `bun run desktop:dev`.

A **Knotra** window opens after Rust finishes compiling; the first build can take a while. Native development and browser preview share port `1420`.

If memory runs short during the first build, run `ollama stop qwen3.5:9b` in another terminal. This frees model memory without deleting it; the next workflow loads it again. Finish the build before running a workflow.

You can edit drafts and try the guided demo offline. For real runs, [start and connect an engine](Engine-connection); Desktop does not start one.

Use [knotra-dev/dev](https://github.com/knotra-dev/dev) when changing the engine and Desktop together.

Next: [Using the app](Using-the-app) · [Checks and build](Checks-and-build). Run `make help` from `desktop` to list project commands.

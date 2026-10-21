# Update the engine snapshot

Desktop keeps a copy of engine schemas, OpenAPI, fixtures, and starter examples in `vendor/engine`. Frontend checks use that snapshot without an engine checkout. Native development and packaging also build a bundled runtime from a matching engine checkout; see [Development](Development). The contract snapshot and bundled binaries serve separate purposes.

```mermaid
flowchart TD
    Engine["Change and commit engine"] --> Sync["Sync that commit"]
    Sync --> Check["Update clients and run checks"]
    Check --> Desktop["Commit Desktop with its snapshot"]
```

For contributors changing the engine contract: first commit the engine change. This example assumes `desktop` and `engine` are sibling clones (as in the dev workspace). Open a terminal in `desktop`:

```sh
ENGINE_COMMIT=$(git -C ../engine rev-parse HEAD)
python3 scripts/sync-engine.py ../engine "$ENGINE_COMMIT"
python3 scripts/sync-engine.py ../engine "$ENGINE_COMMIT" --check
make check
```

`ENGINE_COMMIT` is the full SHA of your last engine commit. To sync another published commit, fetch it in the engine clone and use its SHA from GitHub instead. If your clones are elsewhere, replace every `../engine` with that engine folder's path.

Both sync commands should print `engine snapshot matches` followed by that SHA. `--check` only compares files and fails if they differ. Uncommitted engine edits are never copied.

Review `git diff -- vendor/engine`, then commit that directory with the Desktop changes, including `manifest.json` (source SHA and hashes). Don't edit it by hand: the next sync replaces it.

For HTTP/SSE changes, update native and browser clients and their tests. Push both repositories, then pin their revisions in [dev/repos.lock.json](https://github.com/knotra-dev/dev/blob/main/repos.lock.json).

[Sync script](https://github.com/knotra-dev/desktop/blob/main/scripts/sync-engine.py) · [Checks and build](Checks-and-build)

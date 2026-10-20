# Update the engine snapshot

Desktop keeps a copy of engine schemas, OpenAPI, fixtures, and starter examples in `vendor/engine`. A normal desktop build does not need an engine checkout.

```mermaid
flowchart TD
    Engine["Change and commit engine"] --> Sync["Sync that commit"]
    Sync --> Check["Update clients and run checks"]
    Check --> Desktop["Commit Desktop with its snapshot"]
```

Run from the desktop checkout. Replace `ENGINE_COMMIT` with the engine commit SHA:

```sh
python3 scripts/sync-engine.py ../engine ENGINE_COMMIT
python3 scripts/sync-engine.py ../engine ENGINE_COMMIT --check
make check
```

Don't edit `vendor/engine` by hand: sync replaces it. Commit its manifest too; it records the source revision and file hashes.

For HTTP/SSE changes, update native and browser clients and their tests. Push both repositories, then pin their revisions in [dev/repos.lock.json](https://github.com/knotra-dev/dev/blob/main/repos.lock.json).

[Sync script](https://github.com/knotra-dev/desktop/blob/main/scripts/sync-engine.py) · [Checks and build](Checks-and-build)

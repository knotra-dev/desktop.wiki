Change canonical files in [engine](https://github.com/knotra-dev/engine), then sync an explicit commit. Never edit [vendor/engine](https://github.com/knotra-dev/desktop/tree/main/vendor/engine) by hand. Desktop builds need no engine checkout.

```mermaid
flowchart LR
  source["Update engine sources"] --> engine["Commit engine"]
  engine --> sync["Sync engine commit"]
  sync --> check["Update both clients and run checks"]
  check --> desktop["Commit desktop, snapshot and manifest"]
  desktop --> lock["Push both; pin revisions in dev"]
```

Run from the desktop checkout; replace `ENGINE_COMMIT` with the engine commit SHA:

```sh
python3 scripts/sync-engine.py ../engine ENGINE_COMMIT
python3 scripts/sync-engine.py ../engine ENGINE_COMMIT --check
```

| Rule | Requirement |
| --- | --- |
| HTTP/SSE changes | Update browser/native clients and their tests; preserve protocol values, errors, validation and credential handling. |
| Desktop commit | Include client changes, the complete snapshot and its manifest. |
| Paired changes | Pin engine and desktop commits in [dev/repos.lock.json](https://github.com/knotra-dev/dev/blob/main/repos.lock.json). |

[Sync script](https://github.com/knotra-dev/desktop/blob/main/scripts/sync-engine.py) · [Checks and build](Checks-and-build) · [Contributing](Contributing)

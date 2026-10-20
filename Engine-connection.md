Start the engine using its [deployment guide](https://github.com/knotra-dev/engine/wiki/Deployment), then save its address in **Settings**.

```mermaid
flowchart LR
    desktop["Desktop / browser"] -->|HTTP / SSE| engine["Engine API"]
    engine --> profiles["Model profiles and credentials"]
    engine --> execution["Execution and artifacts"]
```

| Connection | Requirement |
| --- | --- |
| Local engine | Default: `http://127.0.0.1:8787` |
| Browser preview | Engine flag: `--cors-origin http://127.0.0.1:1420` |
| Remote engine | HTTPS and a token |

Desktop connects to the engine; it does not launch it. Model credentials stay in engine profiles, separate from exported drafts.

[Engine CLI](https://github.com/knotra-dev/engine/wiki/CLI) · [Desktop API](https://github.com/knotra-dev/engine/blob/main/docs/api/desktop-v1.md) · [Offline demo and app workflows](https://knotra-dev.github.io/docs/)

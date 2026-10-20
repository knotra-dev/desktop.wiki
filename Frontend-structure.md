```mermaid
flowchart TD
  src["src/"] --> app["app/: startup, navigation, dialogs, persistence"]
  src --> features["features/: pipelines, engine, demo, resources"]
  src --> components["components/: shared graph and editor"]
  src --> lib["lib/: client, validation, storage"]
```

Source: [app](https://github.com/knotra-dev/desktop/tree/main/src/app) · [features](https://github.com/knotra-dev/desktop/tree/main/src/features) · [components](https://github.com/knotra-dev/desktop/tree/main/src/components) · [lib](https://github.com/knotra-dev/desktop/tree/main/src/lib)

| Styling | Rule |
| --- | --- |
| Layout/presentation | Use Tailwind utilities. |
| Entry point | Import styles through [src/styles/index.css](https://github.com/knotra-dev/desktop/blob/main/src/styles/index.css). |
| Palette | Reuse the dark/light named Tailwind colors in [theme.css](https://github.com/knotra-dev/desktop/blob/main/src/styles/theme.css). |
| Shared controls | Reuse `button`, `icon-button`, `text-button`, `status` and `node-icon` in [primitives.css](https://github.com/knotra-dev/desktop/blob/main/src/styles/primitives.css). |
| Custom CSS | Keep state/descendant selectors and graph/editor integration beside the feature. Preserve form/editor defaults in the base layer and the separate vendor cascade layer. |

[Development](Development) · [Contributing](Contributing)

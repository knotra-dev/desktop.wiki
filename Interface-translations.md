| Area | Rule |
| --- | --- |
| Language | Settings → Language selects English/Russian. Initial choice follows browser/webview language; workspace backups include the saved preference. |
| Catalogs | Add the same stable semantic key to [en.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/en.json) and [ru.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/ru.json). |
| Labels | Use `t('settings.language')` from [useI18n()](https://github.com/knotra-dev/desktop/blob/main/src/lib/i18n.tsx). Keep named parameters identical, e.g. `t('shell.countPendingReviews', { count })`. |
| Enums/editor | Translate enum labels through keys; preserve protocol values. Map CodeMirror's original English phrase tokens to catalog keys. |
| Content | Preserve names, YAML, prompts, engine messages, model output and artifact bytes verbatim. Translate interface text; format dates and sizes with the selected locale. |
| Validator errors | Reserve `message()` for frontend validators; never pass engine or user content to it. |
| Starters | Localize text when creating a draft. Preserve it thereafter; upgrades retain edited drafts and execution history. |

From the desktop checkout, after changing translations:

```sh
make test
make e2e
```

Checks cover catalog keys/placeholders, legacy workspace compatibility, persistence, accessibility, editor search, and preservation of authoring data, demo history and engine cache during language switching.

[Checks and build](Checks-and-build) · [Contributing](Contributing)

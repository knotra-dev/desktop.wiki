# Translate the interface

The app supports English and Russian. The initial choice follows the browser/webview language; Settings and workspace backups retain the saved preference. Complete [development setup](Development); paths below are relative to your `desktop` folder.

1. Add the same key to [en.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/en.json) and [ru.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/ru.json).
2. In the React component, import `useI18n` from `src/lib/i18n.tsx` using the relative path from that component, then call `t` with the key.
3. Keep named parameters identical in both languages.

For example, inside a component in `src/components/`:

```tsx
import { useI18n } from '../lib/i18n';

function LanguageLabel() {
  const { t } = useI18n();
  return <span>{t('settings.language')}</span>;
}
```

Use an existing key when its meaning matches. Translate interface labels; keep pipeline names, YAML, prompts, engine messages, model output, and protocol values unchanged.

Use `message()` only for frontend validator messages. Editor translations map CodeMirror's original phrase tokens to catalog keys.

From a terminal in `desktop`:

```sh
make test
make e2e-install
make e2e
```

Tests cover matching catalog keys and `{parameter}` names, legacy workspace compatibility, persistence, accessibility, editor search, and preservation of authoring data, legacy backups, and engine cache during language switching. Run `make dev`, open its URL, then change **Settings → Language** between English and Russian: the changed label should switch immediately while user content stays unchanged.

[Translation helper](https://github.com/knotra-dev/desktop/blob/main/src/lib/i18n.tsx) · [Checks and build](Checks-and-build)

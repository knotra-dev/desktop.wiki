# Translate the interface

The app supports English and Russian. Users choose a language in **Settings → Language**.

1. Add the same key to [en.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/en.json) and [ru.json](https://github.com/knotra-dev/desktop/blob/main/src/locales/ru.json).
2. Read it through `useI18n()` and `t('settings.language')`.
3. Keep named parameters identical in both languages.

Translate labels, not user data: leave pipeline names, YAML, prompts, engine messages, model output, and files unchanged. Preserve protocol values behind translated labels.

Use `message()` only for frontend validator messages. Editor translations map CodeMirror's original phrase tokens to catalog keys.

```sh
make test
make e2e
```

[Translation helper](https://github.com/knotra-dev/desktop/blob/main/src/lib/i18n.tsx) · [Checks and build](Checks-and-build)

Run [checks](Checks-and-build) before submitting a pull request. Explain the behavior changed and the checks performed.

| Owner | Responsibility |
| --- | --- |
| [Engine](https://github.com/knotra-dev/engine) | Execution and model credentials |
| Desktop | Authoring and observation |
| [Development workspace](https://github.com/knotra-dev/dev) | Paired changes and real client acceptance |

Preserve protocol values, errors, validation, credential handling and accessibility. HTTP/SSE changes must update both native and browser clients and their tests. Keep lint suppressions narrow and explain them.

- [Update the engine contract](Engine-contract)
- [Translate the interface](Interface-translations)
- [Frontend structure and styling](Frontend-structure)

Keep detailed desktop guides in this Wiki. Preserve attribution and the [MIT license](https://github.com/knotra-dev/desktop/blob/main/LICENSE); follow the [code of conduct](https://github.com/knotra-dev/desktop/blob/main/CODE_OF_CONDUCT.md).

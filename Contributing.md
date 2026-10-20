# Submit a change

Make changes in your local `desktop/` checkout ([setup](Development)), then run [the relevant checks](Checks-and-build) there. Fix any reported failures before opening a pull request on GitHub. In the PR, explain what changed and which checks you ran.

| Change | Remember |
| --- | --- |
| UI | Reuse existing controls, preserve keyboard access, update both languages |
| HTTP or events | Update native and browser clients and their tests |
| Engine schemas or examples | [Sync the engine snapshot](Engine-contract) |
| Engine and Desktop together | Use [the development workspace](https://github.com/knotra-dev/dev) |

Execution and provider credentials belong to the engine. Keep validation, errors, and credential handling intact.

Keep guides in this Wiki. Preserve existing attribution, the [MIT license](https://github.com/knotra-dev/desktop/blob/main/LICENSE), and the [code of conduct](https://github.com/knotra-dev/desktop/blob/main/CODE_OF_CONDUCT.md).

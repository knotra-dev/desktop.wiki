# Choose models and code environments

Save connections once in Settings, then choose the connection needed by each block. **Resources** shows these selections grouped by block and offers setup actions.

## Add a model source

1. Open **Settings → Model providers → Add source**.
2. Choose OpenAI API, Anthropic API, another OpenAI-compatible API, ChatGPT account (Codex), Claude account (Claude Code), or local Ollama.
3. Give the source a name. For an API, provide its key and base URL when required. For an account, use the signed-in account or complete sign-in. Ollama must be running locally.
4. Choose **Load models** to retrieve the available catalog, then **Save source**.
5. Select a Model or AI agent block. Choose its **Source**, then **Model** from that source's list.

You can keep several sources, including several APIs from the same provider, alongside Codex and Claude. For example, one block can draft with a Codex model while another reviews with an Anthropic API model. Loading a catalog does not generate text.

Use **Refresh models** on a saved source to update its catalog. If an API cannot list models, source setup provides a model ID fallback. Normal block selection uses the saved source and model pickers. Missing saved selections remain visible so you can repair them deliberately.

Sources and catalogs return after an app restart. API keys stay in the system credential store, outside pipeline files and workspace backups. Leaving the key empty while editing retains a saved key when allowed. Saving a source does not start the engine. See [Engine connection](Engine-connection) for automatic startup and safe application of source changes.

## Choose a code environment

Start or connect an engine, select a Code or AI agent block, and choose its **Code environment**. The picker lists environments supplied by the connected engine, including Python and Node.js where configured. Custom engine environments appear in the same picker.

For an AI agent, enable only the needed permissions:

- **Read files**
- **Write files**
- **Run commands**

The engine must support each selected permission. A Code block requires an environment that can execute processes. An offline saved selection can be edited, but engine availability is checked before a run.

Desktop chooses existing environments. Creating a custom environment or installing its runtime is an engine-profile task; there is no host command or runtime creator in Settings. See [engine configuration](https://github.com/knotra-dev/engine/wiki/Configuration).

## What does “writer” mean?

`writer` is an internal alias connecting a block to a saved model source. It is not a provider, account, or model name. Knotra creates or adjusts the binding when you choose a block's source and model, keeping other blocks' choices intact.

The same principle applies to sandbox and MCP aliases. **Workflow → Resources → Advanced resource bindings** exposes them for direct file-level edits. Changing a shared binding there affects every block that uses it. Credentials are supplied by the engine; pipelines contain references, not secret values.

## Connect to someone else's engine

An existing engine supplies its own profiles, model connections, MCP servers, and code environments. Local saved sources do not rewrite that engine's configuration. The app displays the resources that engine exposes; richer local catalogs are available for the app-owned local engine.

[User guide: block connections](https://knotra-dev.github.io/docs/en/docs/guides/block-connections/) · [Use MCP tools](MCP-tools) · [Start or connect an engine](Engine-connection)

# Use MCP tools in pipelines

**Settings → MCP servers** connects external tools for pipeline blocks. To let an assistant operate Knotra itself, use [Control Knotra with MCP](Control-Knotra-with-MCP) instead.

This Settings flow supports HTTP MCP endpoints over HTTPS, or HTTP on localhost. Local command/stdio servers still require an engine profile; Settings does not run arbitrary host commands.

## Add a server

1. Open **Settings → MCP servers → Add server**.
2. Enter a readable **Server name** and its **MCP server URL**. Use the MCP endpoint rather than the service's website. URLs cannot include credentials, query parameters, or fragments.
3. If required, enter the access token without the `Bearer` prefix.
4. Choose **Connect and load tools**. Knotra lists the server's tools and descriptions without calling them.
5. Enable the tools you want pipelines to use, then save the server. Newly discovered tools are not enabled automatically.

Saved servers, catalogs, and enabled-tool lists persist across app restarts. Tokens stay in the system credential store. When changing a URL with a saved token, re-enter a token for the new address or choose **Remove saved token**. The old token is not silently sent to a different address.

Use **Refresh tools** after the server's catalog changes. Refresh preserves existing choices and does not grant new tools. Missing or disabled selections remain visible for repair or removal. Changes apply to the local engine once all unfinished workflows finish, including paused and human-waiting runs.

## Call a tool from a Tool block

1. Add a Tool block and select it.
2. Choose its **MCP server**, then a tool from the enabled list.
3. Fill in the tool's arguments. Simple schemas show labeled fields; advanced JSON and input bindings are available for complex or dynamic arguments.
4. Connect the result to the next block or a workflow output.

Selecting a tool sets compatible defaults for its result: tools with an advertised output schema use structured output; content-only tools return an array of content items. Existing custom output contracts are preserved. Use **Use tool response format** when you want to replace a custom result schema with the selected tool's format.

When changing tools, review the arguments. **Remove unsupported fields** explicitly removes fields that the new tool cannot accept while retaining compatible ones. Custom bindings and other blocks are not rewritten silently.

## Give an AI agent tools

Select an AI agent block and check the individual tools it may use under each server. The agent decides when to call these tools during its task. Enabling a tool in Settings makes it available for selection; it does not automatically grant it to every agent.

The engine checks server availability, credentials, and permissions at admission. With an existing engine, configure its MCP connections in its profiles; its advertised tools appear in block selection. See [engine configuration](https://github.com/knotra-dev/engine/wiki/Configuration).

[User guide: MCP tools](https://knotra-dev.github.io/docs/en/docs/guides/mcp-tools/) · [Models and environments](Models-and-environments) · [Run and review](Using-the-app)

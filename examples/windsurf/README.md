# TubeTranscript MCP for Windsurf

Add the hosted TubeTranscript MCP server to Windsurf with a [Pro API key](https://tubetranscript.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo). Windsurf can also sign in with OAuth if you omit the `headers` entry, which we have not tested; see the [main README](../../README.md#windsurf). Back to the [main README](../../README.md).

1. Open `~/.codeium/windsurf/mcp_config.json`.
2. Paste the contents of [mcp_config.json](mcp_config.json) into it.
3. Replace the `tt_live_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX` placeholder with your API key.
4. Save the file.
5. Refresh the MCP server list in Cascade.
6. Confirm that `get_transcript` and the other tools appear in the tool list.

Windsurf uses `serverUrl` for remote servers, where Cursor uses `url`. One server serves every tool; `https://tubetranscript.io/api/mcp/tools` is an alias. The full tool list, limits and error codes are in the [MCP setup guide](https://tubetranscript.io/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo).

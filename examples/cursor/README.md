# TubeTranscript MCP for Cursor

Add the hosted TubeTranscript MCP server to Cursor. It signs in with OAuth (free account), so no API key is needed. Back to the [main README](../../README.md).

1. Create `.cursor/mcp.json` in the project root, or `~/.cursor/mcp.json` for all projects.
2. Paste the contents of [mcp.json](mcp.json) into it.
3. In Cursor's MCP settings, click **Connect** next to `tubetranscript`, then sign in and allow access in the browser.
4. Confirm that `tubetranscript` shows its tools.

Cursor detects the Streamable HTTP transport from the URL. One server serves every tool; `https://tubetranscript.io/api/mcp/tools` is an alias of the same server. Free accounts get `get_transcript`, `get_video_comments` and `get_channel_videos`; the AI tools need Pro.

To use a [Pro API key](https://tubetranscript.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo) instead of OAuth, add `"headers": { "Authorization": "Bearer tt_live_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" }` to the entry and add `.cursor/mcp.json` to `.gitignore`, because the file would then contain your key. The full tool list, limits and error codes are in the [MCP setup guide](https://tubetranscript.io/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo).

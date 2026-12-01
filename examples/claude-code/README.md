# TubeTranscript MCP for Claude Code

Register the hosted TubeTranscript MCP server with the Claude Code CLI. It signs in with OAuth (free account), so no API key is needed. Back to the [main README](../../README.md).

1. Run the command below to register `tubetranscript`.
2. Inside Claude Code, run `/mcp`, choose `tubetranscript` and authenticate in the browser.
3. Run `claude mcp list` and confirm the server connects.
4. Start a new Claude Code session so the tools load.

```bash
claude mcp add --transport http tubetranscript https://tubetranscript.io/api/mcp
```

Add `--scope user` to make it available in every project. To use a [Pro API key](https://tubetranscript.io/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo) instead, export it as `TUBETRANSCRIPT_API_KEY` and add a header:

```bash
claude mcp add --transport http tubetranscript https://tubetranscript.io/api/mcp \
  --header "Authorization: Bearer $TUBETRANSCRIPT_API_KEY"
```

```bash
claude mcp list
```

## A starter prompt

```text
Use get_transcript to fetch https://www.youtube.com/watch?v=jNQXAC9IVRw and summarize it in five bullet points. If the status is "processing", wait about a minute and call it again.
```

If a video has no captions, `get_transcript` transcribes the audio and returns `status: "processing"` first. The full tool list, limits and error codes are in the [MCP setup guide](https://tubetranscript.io/docs/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp_repo).

# claude-twitter-scrape

## MCP servers

This project configures the [SocialData](https://socialdata.tools/) MCP server in `.mcp.json`
(HTTP transport, `https://api.socialdata.tools/mcp`).

The server's `Authorization` header reads from the `SOCIALDATA_API_KEY` environment variable
rather than a hard-coded token, so the credential never lives in git history.

To use it:

1. Copy `.env.example` to `.env`.
2. Set `SOCIALDATA_API_KEY` to your SocialData API bearer token.
3. Export the variable in your shell (or use a tool like `direnv`) before launching Claude Code
   so it can substitute `${SOCIALDATA_API_KEY}` into `.mcp.json`.

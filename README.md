# claude-twitter-scrape

Twitter/X data access via the [SocialData](https://socialdata.tools) MCP server, wired up for use with Claude Code.

## Setup

This repo defines a project-scoped MCP server in [`.mcp.json`](./.mcp.json) that connects Claude Code to SocialData's hosted MCP endpoint over HTTP.

1. Get an API key from [socialdata.tools](https://socialdata.tools).
2. Export it in your shell before starting Claude Code:

   ```sh
   export SOCIALDATA_API_KEY="your-api-key-here"
   ```

3. Start Claude Code in this directory. It will pick up `.mcp.json` automatically and prompt you to approve the project-scoped `socialdata` server.

The `Authorization` header in `.mcp.json` references `${SOCIALDATA_API_KEY}` rather than a literal key, so no secret is committed to the repo — Claude Code expands the environment variable at connection time.

### Equivalent CLI setup

The same server can be registered directly with the `claude` CLI instead of via `.mcp.json`:

```sh
claude mcp add --transport http socialdata https://api.socialdata.tools/mcp \
    --header "Authorization: Bearer YOUR_API_KEY"
```

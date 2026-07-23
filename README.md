# readyon

## Figma MCP

This repo is configured to use Figma's remote MCP server so that Claude Code (and other MCP-compatible tools) can pull design context — frames, components, styles, and images — directly from Figma files.

Configuration lives in [`.mcp.json`](./.mcp.json) at the repo root:

```json
{
  "mcpServers": {
    "figma": {
      "type": "http",
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

### Using it

1. Open this repo in Claude Code.
2. On first use of a Figma tool, Claude Code will prompt you to authenticate via OAuth against your Figma account.
3. Once authenticated, you can ask Claude Code to reference a Figma file/frame URL (e.g. "look at this Figma frame and implement it: `<figma-url>`") and it will fetch design context through the MCP server.

No local Figma desktop app or Dev Mode seat is required — this uses Figma's hosted MCP server. If you'd rather use the local Dev Mode MCP server (requires the Figma desktop app running with Dev Mode MCP enabled, on a Dev or Full seat), swap the `figma` entry's `url` for `http://127.0.0.1:3845/mcp`.

# Installing UnitX Financial OS MCP (`https://unitxfi.com/mcp`)

UnitX exposes **50 live production MCP tools** over Streamable HTTP (`JSON-RPC 2.0`, MCP `2025-03-26`). Zero authentication is required for all market intelligence, Sensum PIT verification, Φ-GDI stress testing, 15 bps real-friction backtesting, and Polymarket/Hyperliquid scanning tools.

## Claude Code
```bash
claude mcp add --transport http unitx https://unitxfi.com/mcp
```

## Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "unitx": {
      "url": "https://unitxfi.com/mcp"
    }
  }
}
```

## Stdio Fallback (Older Clients)
```json
{
  "mcpServers": {
    "unitx": {
      "command": "node",
      "args": ["./bin/unitx-mcp-stdio.mjs"]
    }
  }
}
```

## Verify Live Connection
```bash
curl -sS https://unitxfi.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

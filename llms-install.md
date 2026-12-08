# Install Commlo in Cline

Commlo is a remote MCP server over streamable HTTP. It needs no API key, no authentication and nothing to install locally.

- URL: `https://public.commlo.com/mcp`
- Transport: streamable HTTP

Add this entry to Cline's MCP settings (`cline_mcp_settings.json`, via MCP Servers, Configure):

```json
{
  "mcpServers": {
    "commlo": {
      "url": "https://public.commlo.com/mcp",
      "type": "streamableHttp"
    }
  }
}
```

## Test prompts

Replace the placeholder with a real address, and use a weekday date.

- **Chicago:** "Using Commlo, what is the morning commute to downtown Chicago from <home address in the Chicago suburbs> on <date>, including monthly cost?"
- **New York / New Jersey:** "Using Commlo, what is the morning commute to Manhattan from <home address in New Jersey or Long Island> on <date>?"
- **Washington, DC:** "Using Commlo, what is the morning commute to downtown Washington, DC from <home address in Maryland or Virginia> on <date>?"

Support: info@commlo.com. More: https://commlo.com/connect

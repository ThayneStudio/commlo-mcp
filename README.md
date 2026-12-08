# Commlo MCP server

<img src="icons/icon-400.png" alt="Commlo" width="120">

Commlo gives the commute to downtown for a US home address, for one service date: the drive or walk to a rail station, then the scheduled train. This repository documents Commlo's public MCP server. It contains documentation only.

**Endpoint:** `https://public.commlo.com/mcp` (remote, streamable HTTP, no authentication)

## Connect

**Claude (claude.ai):** Customize, Connectors, Add custom connector. Enter the URL above and choose "No sign in".

**Claude Code:**

```bash
claude mcp add --transport http commlo https://public.commlo.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "commlo": { "url": "https://public.commlo.com/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "commlo": { "type": "http", "url": "https://public.commlo.com/mcp" }
  }
}
```

**Windsurf** (`mcp_config.json`):

```json
{
  "mcpServers": {
    "commlo": { "serverUrl": "https://public.commlo.com/mcp" }
  }
}
```

**ChatGPT:** add a custom connector (or, in developer mode, a custom MCP server) with the URL above and "No authentication". Availability depends on your plan and workspace settings.

**Cline:** see [llms-install.md](llms-install.md).

## Try it on Glama

Commlo is listed as a Glama connector: https://glama.ai/mcp/connectors/com.commlo/commute-network. There you can browse the server's tools, check its quality score, and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector).

[![Commlo MCP connector](https://glama.ai/mcp/connectors/com.commlo/commute-network/badges/score.svg)](https://glama.ai/mcp/connectors/com.commlo/commute-network)

## Tools

| Tool | What it does | Key parameters |
|---|---|---|
| `commute_lookup` | Commute to downtown for one address: up to 5 options, nearest station first, with fares, parking and total monthly cost where an agency's fares are tabled. | `service_date` (required); `address_text`, or `address_id`, or `components`; `direction`, `terminal_id`, `window_id`, `arrive_by`, `depart_after`, `options` (1 to 5, default 3) |
| `commute_lookup_batch` | The same lookup for up to 10 addresses in one call. One result per address; a failed address gets its own error entry. | `service_date` and `addresses` (required); `direction`, `terminal_id`, `window_id`, `arrive_by`, `depart_after`, `options` (1 to 3, default 1) |
| `station_info` | Facts about one Metra station in the Chicago area on one date: its routes and the downtown terminals it serves. | `service_date` (required); `station_id` or `name`; same time options as above |
| `report_issue` | Sends Commlo a report that a commute answer, a missing address or coverage is wrong. Returns a reference id. Takes no names, emails or phone numbers. | `service_date`, `category`, `description` (required); `address_id` or `address_text`, `station_id`, `route_id`, `trip_id`, `expected` |

`window_id` is one of `inbound_am`, `outbound_pm`, `inbound_offpeak`, `outbound_offpeak`, `weekend_daytime`, `early_late`. `direction` is `inbound` or `outbound`. Each tool also takes an optional `context` object, which assistants fill only with facts the user volunteered. Full schemas are in the MCP `tools/list` response.

## Coverage

- **Chicago:** Metra and the 'L', with monthly commute cost.
- **New York / New Jersey commuter rail:** LIRR, Metro-North and NJ Transit.
- **New York City:** subway, Staten Island Railway, NYC Ferry and NY Waterway.
- **Washington, DC:** Metro, MARC and VRE.

Monthly cost is available for Chicago only. An address outside coverage returns the covered areas.

## Links

- Site and setup: https://commlo.com/connect
- Privacy: https://commlo.com/privacy
- Terms: https://commlo.com/terms
- Support: info@commlo.com

`server.json` is the MCP Registry record for this server.

## License

MIT. The license covers this documentation only, not the Commlo service or its data.

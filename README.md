# shotgun MCP Server (`club.callshotgun/rides`)

[![mcptry live status and score](https://mcptry.com/badge/club.callshotgun/rides.svg)](https://mcptry.com/servers/club.callshotgun/rides)
[![Security Grade A](https://img.shields.io/badge/security-A-34D399?style=flat)](https://mcptry.com/servers/club.callshotgun/rides)
[![MCP v1.2.2](https://img.shields.io/badge/MCP-v1.2.2-3D7BFF?style=flat)](https://callshotgun.club/agents)
[![iOS 18+](https://img.shields.io/badge/iPhone-iOS%2018%2B%20Free-111116?style=flat)](https://apps.apple.com/us/app/id6846556377)

Live Uber, Lyft, and Waymo price comparison on iPhone (iOS 18+) for AI assistants via Streamable HTTP MCP.

- **MCP Endpoint:** `https://callshotgun.club/api/mcp`
- **Server Card:** `https://callshotgun.club/.well-known/mcp/server-card.json`
- **Official Registry ID:** `club.callshotgun/rides` (`v1.2.2`)
- **Live SF Ride Price Index:** [https://callshotgun.club/sf-ride-prices](https://callshotgun.club/sf-ride-prices) (JSON: `/api/sfindex`)
- **Agent Guide & Playground:** [https://callshotgun.club/agents](https://callshotgun.club/agents)
- **US App Store (Free, iOS 18+):** [https://apps.apple.com/us/app/id6846556377](https://apps.apple.com/us/app/id6846556377)

## Why shotgun Exists for AI Assistants

Cloud browsers hit Uber's `"Log in to see ride options"` wall and Waymo has no public web quote API. **shotgun** bridges that gap cleanly without cloud scraping, third-party server geocoders, or ride-app passwords:

1. Call `start_live_ride_check(destination, pickup?, destination_lat?, destination_lng?, pickup_lat?, pickup_lng?, group_size?, ride_size?)` to create an ephemeral room link (`https://callshotgun.club/r/<CODE>`).
2. The rider taps the link once on iPhone (`iOS 18+`). A one-time Apple Shortcut reads their own signed-in Uber, Lyft, and Waymo price screens locally on-device (~10 seconds).
3. Call `get_live_ride_quotes(room_code)` to read back cheapest-first live prices, best-effort ETAs, derived outlier/surge hints, comparison against the 7-day San Francisco median spread, field reliability metadata, and booking links (zero names, zero payment handles, never auto-books).

## Quick Setup by Client

No API key or OAuth login is required.

### Claude Desktop / Standard Streamable HTTP MCP

```json
{
  "mcpServers": {
    "shotgun": {
      "type": "streamable-http",
      "url": "https://callshotgun.club/api/mcp"
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "shotgun": {
      "url": "https://callshotgun.club/api/mcp"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "shotgun": {
      "serverUrl": "https://callshotgun.club/api/mcp"
    }
  }
}
```

### Instinct / Poke / Personal Assistants

Tell your assistant:

> Use the shotgun MCP server at `https://callshotgun.club/api/mcp` (`club.callshotgun/rides`) to call `start_live_ride_check` for my destination, send me the `/r/<CODE>` link, and call `get_live_ride_quotes` once I tap.

### HTTP JSON-RPC (`curl`)

```bash
curl -sS -X POST https://callshotgun.club/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools (`v1.2.2`)

| Tool | Access | Summary |
|---|---|---|
| `start_live_ride_check` | Write (20 rooms/hr/IP) | Create ephemeral `/r/<CODE>` check link with destination, optional pickup, coordinates, party size, and ride class (`geocoding_mode: "on_device_only"`). |
| `get_live_ride_quotes` | Read-only (60/min/IP) | Read cheapest-first live quotes (Uber, Lyft, Waymo, plus manually added Empower, Zoox, and Robotaxi), best-effort ETAs, derived outlier hints, SF spread comparison, field reliability, and booking links. |
| `compare_ride_handoff` | Read-only | Generate a stateless `/agents` iPhone handoff link. |
| `get_sf_ride_market_snapshot` | Read-only (k-anon) | Cached 7-day anonymized SF city-wide (`k >= 20`) or corridor-level (`k >= 5`) spread & cheapest-share stats. |
| `explain_shotgun_privacy_and_setup` | Read-only | Literal privacy guarantees, field reliability, rate limits, and setup requirements. |

Also exposes MCP `prompts/list`, `prompts/get`, `resources/list`, and `resources/read` (`shotgun://docs/field-reliability`, `shotgun://docs/privacy-and-limits`).

## Privacy & Non-Affiliation

- Screenshots are read locally on iPhone and never leave the device.
- No account required, no ride-app logins, no location permission requested, and zero third-party server geocoders.
- Rides expire after ~13 hours (up to 7 days for unpaid booked group splits).
- shotgun never books or pays automatically; riders book directly in their own ride app.
- Not affiliated with Uber, Lyft, Waymo, Empower, Zoox, Tesla, Venmo, Cash App, or PayPal.
- Full policy: [https://callshotgun.club/privacy.html](https://callshotgun.club/privacy.html)

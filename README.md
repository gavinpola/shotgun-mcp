# shotgun MCP Server (`club.callshotgun/rides`)

[![mcptry live status and score](https://mcptry.com/badge/club.callshotgun/rides.svg)](https://mcptry.com/servers/club.callshotgun/rides)
[![Security Grade A](https://img.shields.io/badge/security-A-34D399?style=flat)](https://mcptry.com/servers/club.callshotgun/rides)
[![Verified on Glama Grade A](https://img.shields.io/badge/Glama-Verified%20Grade%20A-34D399?style=flat)](https://glama.ai/mcp/connectors/club.callshotgun/rides)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/gavinpola/shotgun-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gavinpola-shotgun-mcp-b089b69d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gavinpola-shotgun-mcp-b089b69d)
[![MCP v1.2.2](https://img.shields.io/badge/MCP-v1.2.2-3D7BFF?style=flat)](https://callshotgun.club/agents)
[![iOS 18+](https://img.shields.io/badge/iPhone-iOS%2018%2B%20Free-111116?style=flat)](https://apps.apple.com/us/app/id6846556377)

Compare live **Uber, Lyft, and Waymo** ride prices all at once from Claude, ChatGPT, Cursor, Windsurf, Instinct, Muse, or any Streamable HTTP MCP client. No API key, no OAuth setup, no refresh tokens, and no cloud scraping.

- **Hosted Remote MCP Endpoint:** `https://callshotgun.club/api/mcp` (`Streamable HTTP`)
- **Discovery Cards:** SEP-2127 `https://callshotgun.club/.well-known/mcp.json` (`/api/mcp/server-card`) & SEP-1649 `https://callshotgun.club/.well-known/mcp/server-card.json`
- **Verified Directory Listings:** [Glama Connectors (Grade A, 100% Healthy)](https://glama.ai/mcp/connectors/club.callshotgun/rides) · [mcptry (100/100, Security A)](https://mcptry.com/servers/club.callshotgun/rides) · [mcpservers.org](https://mcpservers.org/servers/gavinpola/shotgun-mcp) · [TensorBlock MCP Index](https://www.tensorblock.co/mcp/servers/github-gavinpola-shotgun-mcp-b089b69d)
- **Official MCP Registry ID:** `club.callshotgun/rides` (`v1.2.2`)
- **Live San Francisco Ride Price Index:** [https://callshotgun.club/sf-ride-prices](https://callshotgun.club/sf-ride-prices) (JSON: `/api/sfindex`)
- **Interactive Agent Guide & Playground:** [https://callshotgun.club/agents](https://callshotgun.club/agents)
- **US App Store (Free, iOS 18+):** [https://apps.apple.com/us/app/id6846556377](https://apps.apple.com/us/app/id6846556377)

## How shotgun Compares to Other Rideshare MCP Options

Most rideshare MCP setups only cover one service, return generic estimates, or require API keys, Playwright browser scraping, or manually extracted private tokens. **shotgun** checks all three apps locally on the rider's iPhone in one hosted Streamable HTTP connector:

| Option | Apps Covered | Pricing Source | Auth / Setup | Hosted Remote MCP |
|---|---|---|---|---|
| **shotgun (`club.callshotgun/rides`)** | **Uber + Lyft + Waymo** (+ manual Empower, Zoox, Robotaxi) | **Live personal signed-in prices** read locally on iPhone (~10s) | **Zero API keys, zero OAuth, zero tokens** (free iOS 18+ app + 1-time Shortcut) | **Yes** (`https://callshotgun.club/api/mcp`, `100/100` on mcptry) |
| Official Uber Rides MCP (`mcp.uber.com`) | Uber only | 3P estimates (`get_estimates_between_two_locations`, developer preview) | Requires Uber Developer allowlisted `3p.rides.mcp` scope + OAuth | Yes |
| Community Uber/Lyft comparison MCPs | Uber + Lyft (no Waymo) | Third-party pricing API | Requires bringing your own paid pricing API URL & key | Local stdio |
| Lyft Playwright MCPs | Lyft only | Headless browser automation | Local Playwright setup; fragile against logins/CAPTCHAs | Local stdio |
| Unofficial Waymo MCPs | Waymo only | Reverse-engineered private rider API | Requires manually extracting `WAYMO_REFRESH_TOKEN` | Local stdio |

## Why shotgun Works Without Cloud Scraping

Cloud browsers hit Uber's `"Log in to see ride options"` wall, Lyft has no public pricing API, and Waymo has no public web quote API. **shotgun** bridges that gap cleanly on-device:

1. Call `start_live_ride_check(destination, pickup?, destination_lat?, destination_lng?, pickup_lat?, pickup_lng?, group_size?, ride_size?)` to create an ephemeral room link (`https://callshotgun.club/r/<CODE>`).
2. The rider taps the link once on iPhone (`iOS 18+`). A one-time Apple Shortcut opens their own signed-in Uber, Lyft, and Waymo apps and reads each price locally on-device (~10 seconds).
3. Call `get_live_ride_quotes(room_code)` to read back cheapest-first live prices, best-effort ETAs, derived outlier/surge hints, comparison against the 7-day San Francisco median spread, field reliability metadata, and booking links (zero names, zero payment handles, never auto-books).

Even before a rider taps on iPhone, agents can call `get_sf_ride_market_snapshot` for live rolling 7-day anonymized San Francisco city-wide (`k >= 20`) and 6-corridor (`k >= 5`) Uber, Lyft, and Waymo spreads.

## Quick Setup by Client

No API key or OAuth login is required.

### Claude Code CLI

```bash
claude mcp add --transport http shotgun https://callshotgun.club/api/mcp
```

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

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "shotgun": {
      "type": "http",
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

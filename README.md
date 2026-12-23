# Aurum Transfers MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aurum-transfers-aurum-transfers-mcp-0496e8dc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aurum-transfers-aurum-transfers-mcp-0496e8dc)

**Free global travel comparison for any AI assistant. Paste one URL, no sign-up, no API key.**

```
https://aurum-transfers.com/mcp
```

Aurum Transfers is a global travel-affiliate comparison site. This remote [Model Context Protocol](https://modelcontextprotocol.io) server lets Claude, ChatGPT, Cursor, VS Code, Gemini CLI and other MCP clients look up Aurum Transfers' approved travel partners worldwide and hand the traveler direct booking links, right when they ask about an airport transfer, an airport lounge, a tour, a hotel, a car rental, an eSIM, travel insurance or a destination guide. Aurum Transfers does not operate transfers, tours or stays itself; bookings are completed on the partner's own website.

- **Endpoint:** `https://aurum-transfers.com/mcp`
- **Transport:** Streamable HTTP (MCP protocol 2025-06-18)
- **Authentication:** none
- **Price:** free
- **Access:** read-only (every tool is annotated `readOnlyHint: true`)
- **Official MCP Registry:** `com.aurum-transfers/aurum-transfers` v2.0.0
- **Setup guides:** https://aurum-transfers.com/ai
- **Privacy:** https://aurum-transfers.com/privacy (see "Public AI Connector (MCP Server)")

## Tools (12)

| Tool | What it does |
| --- | --- |
| `search_destinations` | Find Aurum Transfers pages for a destination, airport (name or 3-letter code such as MBJ) or country, with the exact canonical page URL for each match. |
| `get_travel_hubs` | List the main Aurum Transfers hubs with their exact URLs: destinations, airports, airport transfers, lounges, hotels, car rental, tours and things to do, and travel videos. |
| `get_partner_offers` | Find approved booking partners for a destination, airport code or country across transfers, tours, lounges, stays, car rental, eSIM, flights or insurance, with any active promo code, the comparison page and tracked booking links. |
| `list_partners` | Browse or filter the full approved partner roster by travel category or 2-letter ISO country code. |
| `get_airport_transfers` | Look up approved airport transfer partners serving an airport (IATA code such as MBJ, CUN, LHR, JFK) or city, with priced options when available and active promos. |
| `get_airport_lounges` | Look up airport lounge pass partners and lounge options for an IATA airport code or city, with the canonical Aurum lounge comparison page. |
| `get_tours_and_experiences` | Look up approved tour and activity partners, including priced Viator experiences when available, for a destination or country. |
| `get_active_deals_and_promos` | Retrieve currently active, non-expired, terms-approved partner promotions and coupon codes. |
| `get_travel_essentials` | Look up approved eSIM, travel insurance, car rental, stays/hotels and flight partners, plus the flight delay compensation hub, for a country or destination. |
| `get_destination_overview` | Return a travel brief for a destination, country or airport code: canonical Aurum page, matching regional guidebook hubs, related travel guides and top transfer partner booking links. |
| `search_guidebooks` | Search Aurum Transfers travel guides and regional guidebook hubs (covering all 288 destination guidebooks) by destination, topic or keyword. |
| `list_region_hubs` | List regional and sub-regional travel hubs (such as The Caribbean, Asia-Pacific or Western Europe) with country coverage and canonical URLs. |

Partner tools return `bookingUrl` links. Show these links to the traveler so they can open and book on the partner's website in their own browser; do not prefetch or click `/go/` links automatically.

## Resources (14)

`llms.txt`, `llms-full.txt`, `sitemap.xml`, the AI connector documentation (`/ai`), the MCP server card, the Agentic Resource Discovery file (`/.well-known/ard.json`), and the destinations, airports, airport transfers, airport lounges, hotels and stays, car rental, tours and things to do, and travel videos hubs.

## Setup

All configurations point to the same public endpoint. More assistants (Grok, Gemini, Microsoft Copilot Studio, Perplexity) are covered at https://aurum-transfers.com/ai.

### Claude Code

```bash
claude mcp add --transport http aurum-transfers https://aurum-transfers.com/mcp
```

In Claude apps, add `https://aurum-transfers.com/mcp` as a custom remote MCP connector under Settings > Connectors. Guide: https://aurum-transfers.com/ai/claude

### ChatGPT

Workspace admins on ChatGPT Business, Enterprise or Edu can add it under Plugins > + > Add custom MCP server with the URL `https://aurum-transfers.com/mcp` and no authentication. Guide: https://aurum-transfers.com/ai/chatgpt

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "aurum-transfers": {
      "type": "http",
      "url": "https://aurum-transfers.com/mcp"
    }
  }
}
```

Or run **MCP: Add Server** from the Command Palette, choose HTTP, and enter the URL. Guide: https://aurum-transfers.com/ai/vscode

### Gemini CLI (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "aurum-transfers": {
      "httpUrl": "https://aurum-transfers.com/mcp"
    }
  }
}
```

### Cursor, Windsurf and other MCP clients

```json
{
  "mcpServers": {
    "aurum-transfers": {
      "type": "http",
      "url": "https://aurum-transfers.com/mcp"
    }
  }
}
```

## Try asking

- "Compare airport transfer options from Montego Bay airport (MBJ) to Negril."
- "Which airport lounges can I book at Heathrow?"
- "Find tours in Lisbon and any active promo codes."
- "What eSIM and travel insurance options are there for Japan?"

## Example prompts and listings

- Server card: https://aurum-transfers.com/mcp/server-card
- Discovery: https://aurum-transfers.com/.well-known/mcp.json
- Glama connector: https://glama.ai/mcp/connectors/com.aurum-transfers/aurum-transfers

## About this repository

This repository holds public documentation only. The server itself is hosted at `https://aurum-transfers.com/mcp`. `server.json` matches the Official MCP Registry entry.

Product names are used only to describe technical compatibility with the open Model Context Protocol. Aurum Transfers is independent and is not affiliated with or endorsed by any AI provider.

Published by Aurum Transfers Limited. Licensed under the [MIT License](LICENSE).

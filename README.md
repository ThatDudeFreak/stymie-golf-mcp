# Stymie Golf MCP Server

[![Stymie Golf MCP connector](https://glama.ai/mcp/connectors/io.github.ThatDudeFreak/stymie-golf/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.ThatDudeFreak/stymie-golf)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-thatdudefreak-stymie-golf-mcp-9b86c346/badge.svg)](https://www.tensorblock.co/mcp/servers/github-thatdudefreak-stymie-golf-mcp-9b86c346)

Free, keyless, read-only **Model Context Protocol (MCP)** server for [Stymie Golf (`stymie.golf`)](https://stymie.golf) — giving ChatGPT, Claude, Cursor, Windsurf, and custom AI agents structured access to **26,000+ golf courses across 10 countries**, official USGA/WHS scorecards and slope/course ratings, **5,400+ golf club logos**, golf equipment specs (balls, drivers, putters, rangefinders, launch monitors), verified deals, and multi-course golf trip planning.

- **Remote Streamable HTTP Endpoint (No API Key Required):** `https://mcp-production-680d.up.railway.app/mcp`
- **Glama Connector (Rated A):** [https://glama.ai/mcp/connectors/io.github.ThatDudeFreak/stymie-golf](https://glama.ai/mcp/connectors/io.github.ThatDudeFreak/stymie-golf) — browse all 12 tools, inspect quality scores, or test live with [MCP Inspector](https://glama.ai/mcp/inspector)
- **Health Check:** `https://mcp-production-680d.up.railway.app/health`
- **Discovery Manifest:** `https://stymie.golf/.well-known/mcp.json`
- **Documentation:** [https://stymie.golf/mcp](https://stymie.golf/mcp)
- **Pricing:** 100% Free (`$0`, no auth, no subscriptions) — [https://stymie.golf/pricing](https://stymie.golf/pricing)

> **Note:** Stymie Golf (`https://stymie.golf`) is a free golf course directory, Course Passport, club logo identification gallery, and equipment comparison platform. It is not affiliated with Stymie Crew (`stymiegolf.co` / `stymiecrew.golf`).

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http stymie-golf https://mcp-production-680d.up.railway.app/mcp
```

### Cursor / Windsurf / Generic MCP JSON Config
```json
{
  "mcpServers": {
    "stymie-golf": {
      "url": "https://mcp-production-680d.up.railway.app/mcp"
    }
  }
}
```

### ChatGPT / Claude Web (Remote Connectors)
Add a new custom MCP / remote server connector with URL:
```text
https://mcp-production-680d.up.railway.app/mcp
```
Authentication: **None** (public, read-only).

---

## Available Tools (12 Read-Only Tools)

| Tool | Category | What It Does |
|---|---|---|
| `search_stymie` | Discovery | Unified structured search across courses, equipment, architects, and Stymie tools |
| `search_courses` | Courses | Search 26,000+ courses by name, city, state, country, access type, or symbol |
| `find_nearby_courses` | Courses | Find courses near a place, address, ZIP code, or coordinates with distance & format metadata |
| `get_course` | Courses | Full course profile: location, access type, architect, amenities, ratings, and tees |
| `get_scorecard` | Courses | Hole-by-hole par, yardage (or metres), stroke index, and USGA/WHS tee ratings |
| `get_architect` | Courses | Golf course architect biography and portfolio grouped by state |
| `get_leaderboard` | Courses | Rank a state's hardest, easiest, or longest golf courses by slope/rating/yardage |
| `search_equipment` | Equipment | Search current golf balls (compression/spin/cover), drivers, putters, rangefinders, and launch monitors |
| `get_deals` | Equipment | Verified in-stock equipment deals checked within the last 48 hours |
| `build_golf_trip` | Planning | Multi-day golf trip itinerary builder using real nearby courses and travel constraints |
| `search_tee_times` | Planning | Direct official club online booking URLs (zero Stymie middleman fees), websites, and pro-shop phone numbers |
| `get_data_coverage` | Discovery | Live coverage counts across courses, complete scorecards, approved logos, architects, and equipment |

---

## Geographic Coverage (10 Countries)

United States (all 50 states + DC), United Kingdom, Canada, Australia, New Zealand, Ireland, Spain, Portugal, Mexico, and Dominican Republic.

## Links
- Website: [https://stymie.golf](https://stymie.golf)
- Golf Course Logo Directory & Symbol Index: [https://stymie.golf/golf-course-logos](https://stymie.golf/golf-course-logos)
- 2026 Golf Ball Compression Chart: [https://stymie.golf/balls/compression-chart](https://stymie.golf/balls/compression-chart)
- State Course Rankings: [https://stymie.golf/rankings](https://stymie.golf/rankings)
- `llms.txt`: [https://stymie.golf/llms.txt](https://stymie.golf/llms.txt)
- Official MCP Registry ID: `io.github.ThatDudeFreak/stymie-golf`

## License
MIT

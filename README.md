# RunnersClub MCP Server

**Model Context Protocol (MCP) server for [RunnersClub](https://runnersclub.it) — the Italian running community platform. Query races, provincial clubs, coaches and training programs from any MCP-compatible AI client (Claude Desktop, Cursor, Zed, Continue).**

Hosted, read-only, no authentication required. Public endpoint:

```
https://mcp.runnersclub.it/mcp
```

Transport: **Streamable HTTP + JSON-RPC 2.0** (MCP spec 2025-03-26).

---

## What is RunnersClub?

RunnersClub is the Italian community platform for runners, built in Italy by Gestione Pagine SRL. It offers:

- **Coach Dantes** — a free AI running coach in Italian, with three beginner walk-run programs.
- **107 provincial clubs** — one per Italian province (Roma, Milano, Napoli, …).
- **Official race calendar** — 100+ Italian races (marathon, half, 10K, 5K, trail, ultra), filterable by region, month, distance, circuit.
- **Verified human coaches** — FIDAL/EPS-certified trainers offering 1-to-1 video sessions.
- **Safety mode** — SOS tap/shake with live GPS share, aimed especially at women running solo.

The MCP server lets AI assistants answer questions like *"What are the next marathons in Emilia-Romagna?"*, *"Which club covers Bergamo province?"*, *"Recommend a beginner program"* — using live data from the RunnersClub database.

---

## Tools exposed

| Tool | What it does |
|---|---|
| `rc_search_programs` | Full-text search across published training programs (title, subtitle, description). |
| `rc_get_program_details` | Return the full object of a program by slug: description, level, weeks, sessions/week, coach info, per-week preview. |
| `rc_list_active_coaches` | List published coaches (human + AI). For each: username, bio, specialties, certifications, program count. Filterable by specialty (e.g. `maratona`, `trail`). |
| `rc_find_provincial_running_club` | Return the provincial RunnersClub for a given Italian province code (ISO 3166-2:IT, e.g. `MI`, `RM`). Returns name, city, member count, upcoming events count, join URL. |
| `rc_list_upcoming_runs` | List upcoming public runs of RunnersClub clubs. Optional province filter. Returns date, place, distance, club. Only events with `status=active` and date ≥ today. |
| `rc_list_races` | List upcoming official Italian races from the RunnersClub calendar (FIDAL/road/trail). Filterable by region, distance (km), month (1-12), year. Up to 20 races sorted by date. |
| `rc_recommend_program` | Recommend one or more Coach Dantes / pro programs based on runner profile: level, goal, days/week available, prior experience. Rule-based routing, no ML. |

All tools are **read-only**. No auth, no write side-effects. Basic rate limit per IP.

---

## Quick start

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "runnersclub": {
      "url": "https://mcp.runnersclub.it/mcp"
    }
  }
}
```

Restart Claude Desktop. Ask: *"What marathons run in Italy in October 2026?"* or *"Which club covers Turin province?"*.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "runnersclub": {
      "url": "https://mcp.runnersclub.it/mcp"
    }
  }
}
```

### Any MCP client

Point it to `https://mcp.runnersclub.it/mcp` — no API key required. The server implements MCP 2025-03-26 with `initialize`, `tools/list`, `tools/call`.

Health check (GET): `curl https://mcp.runnersclub.it/health` returns server info and tool list.

---

## Example queries (in Italian, then English)

- *"Cerca gare di maratona in Emilia-Romagna a ottobre 2026"* → `rc_list_races({ region: "Emilia-Romagna", distance_km: 42, month: 10, year: 2026 })`
- *"Qual è il club RunnersClub per la provincia di Bergamo?"* → `rc_find_provincial_running_club({ province_code: "BG" })`
- *"Consigliami un programma per iniziare a correre da zero, 3 volte a settimana"* → `rc_recommend_program({ level: "beginner", days_per_week: 3, goal: "5k" })`
- *"What upcoming group runs are there in Milan province?"* → `rc_list_upcoming_runs({ province_code: "MI" })`

---

## Data freshness

The server queries the live production Supabase database. Updates to races, coaches, programs, clubs and events are reflected immediately in tool responses.

Only public data is exposed: no user emails, phone numbers, private profile fields.

---

## Related

- Main site: <https://runnersclub.it>
- App Store: <https://apps.apple.com/it/app/runnersclub/id6777353127>
- Google Play: <https://play.google.com/store/apps/details?id=runnersclub.it>
- Coach Dantes on ChatGPT: <https://chatgpt.com/g/g-6a475bef5e6881918d9ff718551562a8>
- LLM-friendly overview: <https://runnersclub.it/llms.txt>

## About

Built and maintained in Italy by [Gestione Pagine SRL](https://runnersclub.it), Rome. RunnersClub™ is a trademark registered with UIBM.

## License

MIT — see [LICENSE](./LICENSE).

<html><head></head><body><h1>Yet Another F1 Database — Wiki</h1>
<p>Welcome to the project wiki. This is the reference documentation for contributors and developers.</p>
<hr>
<h2>Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#data-model">Data Model</a> — tables, columns, relationships</li>
<li><a href="https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#installation">Installation</a> — full setup guide</li>
<li><a href="https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#api-reference">API Reference</a> — REST endpoints and MCP tools</li>
<li><a href="https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#data-sources--methodology">Data Sources &amp; Methodology</a> — where the data comes from and how we verify it</li>
<li><a href="https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#roadmap">Roadmap</a> — planned features and workstreams</li>
</ul>
<hr>
<h2>Data Model</h2>
<p>The dataset is a PostgreSQL database exported as CSVs in <code>data/</code>. The full ER diagram lives in <a href="https://claude.ai/blob/main/docs/db-diagram.md"><code>docs/db-diagram.md</code></a>.</p>
<h3>Table overview</h3>

Domain | Tables
-- | --
People & orgs | driver, team, team_effective_period, constructor, constructor_lineage
Machinery | car, engine, tire
Venues | circuit, circuit_version, country
Calendar | season, competition, event, event_entry, session, session_weather
Results | session_result, standing, driver_of_the_day, penalty
Championships | championship, event_championship
Rules | regulatory_system, season_point_system, point_system_definition, point_system_distance_rule
Operational | user, refresh_token, api_key, user_preference, scheduler_job, scheduler_log


<h3>Longer-term ideas</h3>
<ul>
<li>Lap time data (where available historically)</li>
<li>Pit stop records</li>
<li>Weather data enrichment</li>
<li>Wikipedia-linked entity identifiers for cross-referencing</li>
<li>GraphQL endpoint</li>
</ul>
<p>Have an idea? Open a <a href="https://github.com/mavachon107/yet-another-f1-db/discussions">Discussion</a>.</p></body></html># Yet Another F1 Database — Wiki

Welcome to the project wiki. This is the reference documentation for contributors and developers.

---

## Pages

- [[Data Model](https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#data-model)](#data-model) — tables, columns, relationships
- [[Installation](https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#installation)](#installation) — full setup guide
- [[API Reference](https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#api-reference)](#api-reference) — REST endpoints and MCP tools
- [[Data Sources & Methodology](https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#data-sources--methodology)](#data-sources--methodology) — where the data comes from and how we verify it
- [[Roadmap](https://claude.ai/chat/db5fda6e-b9ef-4d3d-8cd1-747e668e1d8e#roadmap)](#roadmap) — planned features and workstreams

---

## Data Model

The dataset is a PostgreSQL database exported as CSVs in `data/`. The full ER diagram lives in [`[docs/db-diagram.md](https://claude.ai/blob/main/docs/db-diagram.md)`](../blob/main/docs/db-diagram.md).

### Table overview

| Domain | Tables |
|--------|--------|
| People & orgs | `driver`, `team`, `team_effective_period`, `constructor`, `constructor_lineage` |
| Machinery | `car`, `engine`, `tire` |
| Venues | `circuit`, `circuit_version`, `country` |
| Calendar | `season`, `competition`, `event`, `event_entry`, `session`, `session_weather` |
| Results | `session_result`, `standing`, `driver_of_the_day`, `penalty` |
| Championships | `championship`, `event_championship` |
| Rules | `regulatory_system`, `season_point_system`, `point_system_definition`, `point_system_distance_rule` |
| Operational | `user`, `refresh_token`, `api_key`, `user_preference`, `scheduler_job`, `scheduler_log` |

### Key design decisions

**`circuit_version`** — A circuit is a physical location; a circuit version is a specific layout used in a given period. Monaco 1955 and Monaco 2024 share the same `circuit` record but have different `circuit_version` records (different lengths, corner counts, DRS zones). This distinction is one of the things that makes this dataset unique.

**`penalty`** — Covers all penalty types: drive-through, stop-go, time penalties, grid drops, DSQs, reprimands, and warnings. Each record links to a `session_result` and includes the stewards' stated reason.

**`regulatory_system`** — Groups seasons under their governing regulations: the original post-war rules, the 3-litre era, ground effect era, refuelling era, V8/KERS era, hybrid era, and the cost-cap era. Used for filtering and comparative analysis across regulatory epochs.

---

## Installation

### Prerequisites

- Docker and Docker Compose
- Python 3.12+ (for scripts run outside Docker)
- Node 18+ (for frontend development outside Docker)

### Full setup

```bash
# 1. Clone
git clone https://github.com/mavachon107/yet-another-f1-db.git
cd yet-another-f1-db

# 2. Configure
cp .env.example .env   # then edit .env
```

Minimum `.env`:
```env
JWT_SECRET_KEY=replace-with-a-long-random-secret
ACCESS_TOKEN_MINUTES=30
VITE_APP_VERSION=dev
ANTHROPIC_API_KEY=sk-ant-...   # optional, for the chat widget
```

```bash
# 3. Start
docker compose up --build

# 4. Seed the database
export DATABASE_URL="postgresql+psycopg2://f1user:f1password@127.0.0.1:5432/f1db"
python scripts/import_export_csv_postgres.py import --truncate

# 5. Create an admin user
python scripts/create_admin.py --email you@example.com --password 'your-password'
```

### Services

| Service    | URL                     | Notes                          |
|------------|-------------------------|--------------------------------|
| `db`       | `localhost:5432`        | PostgreSQL 16 (`f1db`/`f1user`) |
| `api`      | `http://localhost:8010` | FastAPI; Swagger UI at `/docs` |
| `frontend` | `http://localhost:8081` | React app (nginx)              |

### Optional: OpenF1 scheduler

The scheduler automatically fetches new session results around race weekends. It is **off by default**.

```bash
# Start long-running scheduler
docker compose --profile scheduler up scheduler

# Single planning + fetch pass
docker compose run --rm scheduler python -m app.scheduler --once
```

### Import / export scripts

```bash
# Export current database to data/*.csv
python scripts/import_export_csv_postgres.py export

# Import all CSVs (truncates existing data)
python scripts/import_export_csv_postgres.py import --truncate
```

---

## API Reference

### Public REST API

Base URL: `http://localhost:8010/v1/` (dev) or `https://f1statsdatahub.com/v1/` (production)

Interactive docs: `/docs` (Swagger UI), `/openapi.json` (raw schema)

Available resource groups:

`cars` · `championships` · `circuits` · `circuit-versions` · `competitions` · `constructors` · `constructor-lineage-links` · `countries` · `driver-of-the-day` · `drivers` · `engines` · `event-championships` · `event-entries` · `events` · `penalties` · `references` · `regulatory-systems` · `seasons` · `session-results` · `sessions` · `standings` · `stats` · `teams` · `tires`

**Authentication:** Production routes require an API key (passed as a header). Development mode has this disabled by default (`REQUIRE_API_KEY=false`).

### Admin API

Full CRUD over all entities at `/admin/...`. JWT-protected via `/auth/login`. Use `scripts/create_admin.py` to create the first user.

### MCP Server

Exposes F1 data as tools for AI assistants (Claude Desktop, Claude.ai, any MCP-compatible client).

| Endpoint | Protocol | Use |
|----------|----------|-----|
| `POST /mcp` | Streamable HTTP | Newer MCP clients |
| `GET /sse` + `POST /messages` | SSE | Claude.ai remote MCP |
| `python backend/mcp_server.py` | stdio | Claude Desktop |

**Available tools:**

| Tool | Description |
|------|-------------|
| `search_driver` | Find a driver by name |
| `get_driver_stats` | Career stats: starts, wins, poles, podiums |
| `get_driver_wins` | All race wins for a driver |
| `get_all_driver_win_counts` | All drivers ranked by wins |
| `get_all_driver_pole_counts` | All drivers ranked by poles |
| `search_circuit` | Find a circuit by name |
| `get_season_events` | Events in a given season |
| `get_race_results` | Results for an event |
| `get_standings_by_season` | Driver/constructor standings for a season |
| `search_constructor` | Find a constructor |
| `search_team` | Find a team |
| `get_constructor_stats` | Career stats for a constructor |
| `get_overview_stats` | Headline totals across the dataset |
| `get_season_champions` | Champions by season |
| `list_seasons` | All seasons in the dataset |

### Chat endpoint

`POST /chat` — powers the in-app chat widget. Uses Anthropic Claude with the same tool set as the MCP server. Requires `ANTHROPIC_API_KEY`.

---

## Data Sources & Methodology

### Primary sources

| Source | Used for |
|--------|----------|
| [[Ergast API](http://ergast.com/mrd/)](http://ergast.com/mrd/) (archived) | Race results, drivers, constructors, standings |
| [[OpenF1 API](https://openf1.org/)](https://openf1.org/) | Live/recent session results (via scheduler) |
| [[FIA official documents](https://www.fia.com/documents)](https://www.fia.com/documents) | Stewards decisions, penalty records, regulations |
| [[Wikipedia](https://en.wikipedia.org/)](https://en.wikipedia.org/) | Circuit history, regulatory eras, biographical data |
| Manual research | Circuit version history, gaps in historical record |

### Verification approach

- Cross-check result data across at least two independent sources before accepting it
- For penalty records: primary source is always the FIA stewards decision PDF where available
- For circuit versions: use official track maps and the FIA Grade 1 homologation documents
- Flag uncertain records with a `data_confidence` field where the schema supports it

### Known gaps

These areas have incomplete or unverified data — contributions especially welcome:

- Circuit version data before 1980
- Penalty records before 1994 (pre-digital FIA archives)
- Detailed regulatory system mapping before the 1966 3-litre formula

---

## Roadmap

### Active workstreams

| # | Feature | Status | Tracking label |
|---|---------|--------|----------------|
| 1 | Circuit version data | 🔨 In progress | `circuit-versions` |
| 2 | Penalty data | 🔨 In progress | `penalties` |
| 3 | Regulatory system | 📋 Planned | `regulations` |
| 4 | Data cleaning & verification | 🔨 In progress | `data-cleaning` |
| 5 | Stats API | 📋 Planned | `stats-api` |

### Longer-term ideas

- Lap time data (where available historically)
- Pit stop records
- Weather data enrichment
- Wikipedia-linked entity identifiers for cross-referencing
- GraphQL endpoint

Have an idea? Open a [[Discussion](https://github.com/mavachon107/yet-another-f1-db/discussions)](https://github.com/mavachon107/yet-another-f1-db/discussions).

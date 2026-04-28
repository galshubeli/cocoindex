# Podcasts to Knowledge (FalkorDB)

<p align="center">
<img width="2428" alt="cocoindex code" src="https://github.com/user-attachments/assets/31883195-eab2-4ba2-9b02-f97901086e66" />
</p>


Converts YouTube podcast/interview sessions into a structured knowledge graph with CocoIndex — written to **FalkorDB** (a Cypher-compatible graph database that runs as a Redis module).

This example mirrors [`conversation_to_knowledge`](../conversation_to_knowledge/) but swaps the SurrealDB target for FalkorDB.

<div align="center">

[![Discord](https://img.shields.io/discord/1314801574169673738?logo=discord&color=5B5BD6&logoColor=white)](https://discord.com/invite/zpA9S2DR7s)
[![GitHub](https://img.shields.io/github/stars/cocoindex-io/cocoindex?color=5B5BD6)](https://github.com/cocoindex-io/cocoindex)
[![Documentation](https://img.shields.io/badge/Documentation-394e79?logo=readthedocs&logoColor=00B9FF)](https://cocoindex.io/docs/getting_started/quickstart)
[![License](https://img.shields.io/badge/license-Apache%202.0-5B5BD6?logoColor=white)](https://opensource.org/licenses/Apache-2.0)
[![PyPI Downloads](https://static.pepy.tech/badge/cocoindex/month)](https://pepy.tech/projects/cocoindex)
[![CI](https://github.com/cocoindex-io/cocoindex/actions/workflows/CI.yml/badge.svg?event=push&color=5B5BD6)](https://github.com/cocoindex-io/cocoindex/actions/workflows/CI.yml)
[![release](https://github.com/cocoindex-io/cocoindex/actions/workflows/release.yml/badge.svg?event=push&color=5B5BD6)](https://github.com/cocoindex-io/cocoindex/actions/workflows/release.yml)


🌟 Please help star [CocoIndex](https://github.com/cocoindex-io/cocoindex) if you like this project!
</div>
<img width="3840" height="2174" alt="diagram" src="https://github.com/user-attachments/assets/97e312c7-4446-485a-b59e-0af82266c4ba" />

**Pipeline:**
1. Read YouTube URLs from plain text files
2. Download audio via `yt-dlp`, transcribe with speaker diarization via AssemblyAI
3. Extract metadata, speakers, and thematic statements via LLM (`openai/gpt-5.4-mini`)
4. Resolve duplicate entities (persons, techs, orgs) using CocoIndex's `entity_resolution` utility (embedding similarity via faiss + LLM confirmation via pydantic-ai)
5. Store the knowledge graph in FalkorDB: sessions, statements, persons, techs, orgs, and their relationships

## Prerequisites

- Python 3.11+
- [FFmpeg](https://ffmpeg.org/) installed (required by `yt-dlp` for audio extraction)
- Docker (for FalkorDB)
- An [AssemblyAI API key](https://www.assemblyai.com/) (for transcription with speaker diarization)
- An OpenAI API key (for LLM extraction via litellm)

## Setup

### 1. Start FalkorDB

Run FalkorDB with persistent storage via Docker. The official image bundles the FalkorDB Redis module + the FalkorDB Browser UI:

```sh
docker run -d \
  --name falkordb \
  -p 6379:6379 \
  -p 3000:3000 \
  -v falkordb-data:/var/lib/falkordb/data \
  falkordb/falkordb:latest
```

This persists data in a Docker volume (`falkordb-data`) across container restarts. Port `6379` is the Redis-protocol endpoint; port `3000` serves the FalkorDB Browser UI.

### 2. Set environment variables

```sh
# Required
export ASSEMBLYAI_API_KEY="..."
export OPENAI_API_KEY="sk-..."

# Optional (shown with defaults)
export FALKORDB_URI="falkor://localhost:6379"
export FALKORDB_GRAPH="yt_conversations"
export INPUT_DIR="./input"
export LLM_MODEL="openai/gpt-5.4-mini"
export RESOLUTION_LLM_MODEL="openai/gpt-5-mini"
```

### 3. Install dependencies

```sh
pip install -e .
```

### 4. Add YouTube URLs

Edit `input/sample.txt` (or create new `.txt` files under `input/`). One URL per line, `#` for comments:

```
# AI podcasts
https://www.youtube.com/watch?v=VIDEO_ID_1
https://www.youtube.com/watch?v=VIDEO_ID_2
```

## Run

Build/update the knowledge graph:

```sh
cocoindex update conv_knowledge.app
```

This is incremental — re-running skips sessions that haven't changed (per-session memoization via `@coco.fn(memo=True)`).

## Visualize the Knowledge Graph

FalkorDB ships with a built-in web UI for exploring graphs.

1. Open [http://localhost:3000](http://localhost:3000) in your browser.
2. Connect to your local instance with the defaults (host `falkordb`, port `6379` from the container's perspective; the bundled UI talks to the local module directly).
3. Select the `yt_conversations` graph from the dropdown.
4. Use the **Schema** tab to browse node labels and relationship types, and the **Query** tab to run Cypher.

You can also query directly from the CLI:

```sh
redis-cli -p 6379 GRAPH.QUERY yt_conversations \
  "MATCH (s:session) RETURN s.id, s.name LIMIT 10"
```

### Example queries (Cypher)

See all sessions:

```cypher
MATCH (s:session) RETURN s.id, s.name, s.description, s.date
```

Find all statements a person made:

```cypher
MATCH (p:person)-[:person_statement]->(s:statement)
RETURN p.name AS speaker, s.statement
ORDER BY p.name
```

Explore the full graph around a person:

```cypher
MATCH (p:person)
OPTIONAL MATCH (p)-[:person_session]->(sess:session)
OPTIONAL MATCH (p)-[:person_statement]->(stmt:statement)
RETURN p.name, collect(DISTINCT sess.name) AS sessions,
       collect(DISTINCT stmt.statement) AS statements
```

Find all entities involved in a statement:

```cypher
MATCH (s:statement)-[:statement_mentions]->(e)
RETURN s.id, s.statement,
       collect(CASE WHEN labels(e)[0] = 'person' THEN e.name END) AS persons,
       collect(CASE WHEN labels(e)[0] = 'tech'   THEN e.name END) AS techs,
       collect(CASE WHEN labels(e)[0] = 'org'    THEN e.name END) AS orgs
```

Top N techs mentioned by the most distinct persons:

```cypher
MATCH (t:tech)<-[:statement_mentions]-(s:statement)<-[:person_statement]-(p:person)
WITH t, count(DISTINCT p) AS person_count, collect(DISTINCT p.name) AS persons
RETURN t.name, persons, person_count
ORDER BY person_count DESC
LIMIT 10
```

## Schema

```
Nodes:  session, statement, person, tech, org
Edges:  session_statement   (session -> statement)
        person_session      (person  -> session)
        person_statement    (person  -> statement)
        statement_mentions  (statement -> person | tech | org)   ← polymorphic
```

The `statement_mentions` relation is **polymorphic** in its `to` endpoint — a single statement may mention any combination of persons, techs, and orgs. The FalkorDB connector supports this via `mount_relation_target(..., to_table=[person_table, tech_table, org_table])` and per-call `to_table=` disambiguation in `declare_relation`.

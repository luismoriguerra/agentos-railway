# Data Architecture Document

## Pal Agent - Data Storage and Flow

**Version:** 1.0
**Last Updated:** 2026-01-30

---

## 1. Data Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DATA ARCHITECTURE OVERVIEW                          │
└─────────────────────────────────────────────────────────────────────────────┘

                         ┌─────────────────────────────┐
                         │        PAL AGENT            │
                         └─────────────┬───────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         │                             │                             │
         ▼                             ▼                             ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│      DuckDB         │    │     PostgreSQL      │    │     PostgreSQL      │
│   (User Content)    │    │   (Vector Store)    │    │  (Session Store)    │
│                     │    │                     │    │                     │
│  /data/pal.db       │    │   pal_knowledge     │    │  (auto-managed)     │
│                     │    │   pal_contents      │    │                     │
├─────────────────────┤    ├─────────────────────┤    ├─────────────────────┤
│ • notes             │    │ • vector embeddings │    │ • chat_history      │
│ • bookmarks         │    │ • document contents │    │ • user_profile      │
│ • people            │    │ • metadata          │    │ • user_memory       │
│ • meetings          │    │                     │    │ • session_state     │
│ • projects          │    │                     │    │                     │
│ • (user-defined)    │    │                     │    │                     │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
         │                             │                             │
         ▼                             ▼                             ▼
  ┌─────────────┐            ┌─────────────────┐           ┌─────────────┐
  │ SQL Queries │            │ Semantic Search │           │  Context    │
  │ CRUD Ops    │            │ Hybrid Matching │           │  Injection  │
  └─────────────┘            └─────────────────┘           └─────────────┘
```

---

## 2. Storage Systems

### 2.1 DuckDB (User Content)

#### Purpose
Store user's actual data that they might want to query, export, or analyze.

#### Configuration

```python
from pathlib import Path
from os import getenv

data_dir = Path(getenv("DATA_DIR", "."))
data_dir.mkdir(parents=True, exist_ok=True)
duckdb_path = str(data_dir / "pal.db")
```

#### Characteristics

| Property | Value |
|----------|-------|
| Type | Embedded SQL database |
| Location | `$DATA_DIR/pal.db` (default: `./pal.db`) |
| Engine | DuckDB |
| Access | Local file, single-process |
| Persistence | File-based, survives restarts |
| Schema | Dynamic (created by agent) |

#### Table Schemas (Created Dynamically)

```sql
-- Notes table (typical structure)
CREATE TABLE notes (
    id INTEGER PRIMARY KEY,
    content TEXT NOT NULL,
    tags TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Bookmarks table (typical structure)
CREATE TABLE bookmarks (
    id INTEGER PRIMARY KEY,
    url TEXT NOT NULL,
    title TEXT,
    description TEXT,
    tags TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- People table (typical structure)
CREATE TABLE people (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    company TEXT,
    role TEXT,
    email TEXT,
    notes TEXT,
    met_at DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Meetings table (typical structure)
CREATE TABLE meetings (
    id INTEGER PRIMARY KEY,
    title TEXT,
    date DATE,
    participants TEXT,  -- Comma-separated or JSON
    notes TEXT,
    action_items TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Projects table (typical structure)
CREATE TABLE projects (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT DEFAULT 'active',
    start_date DATE,
    end_date DATE,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### 2.2 PostgreSQL + PgVector (Knowledge Store)

#### Purpose
Store vector embeddings and document contents for semantic search.

#### Configuration

```python
from agno.knowledge import Knowledge
from agno.knowledge.embedder.openai import OpenAIEmbedder
from agno.vectordb.pgvector import PgVector, SearchType
from db import db_url, get_postgres_db

agent_db = get_postgres_db(contents_table="pal_contents")

pal_knowledge = Knowledge(
    name="Pal Knowledge",
    vector_db=PgVector(
        db_url=db_url,
        table_name="pal_knowledge",
        search_type=SearchType.hybrid,
        embedder=OpenAIEmbedder(id="text-embedding-3-small"),
    ),
    contents_db=agent_db,
)
```

#### Tables

##### pal_knowledge (Vector Embeddings)

```sql
CREATE TABLE pal_knowledge (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    embedding VECTOR(1536),  -- OpenAI text-embedding-3-small dimensions
    content_id UUID REFERENCES pal_contents(id),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for efficient search
CREATE INDEX ON pal_knowledge USING ivfflat (embedding vector_cosine_ops);
CREATE INDEX ON pal_knowledge USING gin (metadata);
```

##### pal_contents (Document Store)

```sql
CREATE TABLE pal_contents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT,                    -- Document title
    content TEXT,                 -- Full document content
    meta_data JSONB,              -- Additional metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX ON pal_contents (name);
CREATE INDEX ON pal_contents USING gin (meta_data);
```

#### Metadata Schema

```json
{
  "title": "notes table schema",
  "context": "Schema for user's notes",
  "tags": ["schema", "duckdb"],
  "source": "save_learning",
  "timestamp": "2026-01-30T10:30:00Z",
  "user_id": "default"  // For future multi-user support
}
```

---

### 2.3 PostgreSQL (Session Store)

#### Purpose
Store chat history, user profile, and user memories. Managed automatically by Agno.

#### Configuration

```python
agent_db = get_postgres_db(contents_table="pal_contents")

pal = Agent(
    db=agent_db,
    read_chat_history=True,
    num_history_runs=5,
    # ... other config
)
```

#### Tables (Auto-managed by Agno)

```sql
-- Chat history (managed by Agno)
CREATE TABLE agent_sessions (
    id UUID PRIMARY KEY,
    agent_id TEXT NOT NULL,
    user_id TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE agent_messages (
    id UUID PRIMARY KEY,
    session_id UUID REFERENCES agent_sessions(id),
    role TEXT NOT NULL,  -- 'user', 'assistant', 'system'
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User profile (structured facts)
CREATE TABLE user_profiles (
    id UUID PRIMARY KEY,
    user_id TEXT NOT NULL,
    key TEXT NOT NULL,
    value TEXT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, key)
);

-- User memories (unstructured observations)
CREATE TABLE user_memories (
    id UUID PRIMARY KEY,
    user_id TEXT NOT NULL,
    observation TEXT NOT NULL,
    embedding VECTOR(1536),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 3. Data Flow Diagrams

### 3.1 Note Capture Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         NOTE CAPTURE DATA FLOW                             │
└────────────────────────────────────────────────────────────────────────────┘

  User: "Note: decided to use Postgres for the project"
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 1: Check for existing schema                                        │
  │                                                                          │
  │ search_learnings("notes schema")                                         │
  │         │                                                                │
  │         ▼                                                                │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                      POSTGRESQL                                     │  │
  │ │  pal_knowledge ──► Vector search with "notes schema"               │  │
  │ │        +                                                            │  │
  │ │  pal_contents  ──► Retrieve matching document                      │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │         │                                                                │
  │         ▼                                                                │
  │    Returns: "CREATE TABLE notes (id INTEGER PRIMARY KEY, ...)"          │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 2: Insert the note                                                  │
  │                                                                          │
  │ run_query("INSERT INTO notes (content) VALUES (...)")                   │
  │         │                                                                │
  │         ▼                                                                │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                        DUCKDB                                       │  │
  │ │  /data/pal.db                                                       │  │
  │ │        │                                                            │  │
  │ │        ▼                                                            │  │
  │ │  notes table ──► New row inserted                                  │  │
  │ │  ┌─────┬────────────────────────────────────┬───────────────────┐  │  │
  │ │  │ id  │ content                            │ created_at        │  │  │
  │ │  ├─────┼────────────────────────────────────┼───────────────────┤  │  │
  │ │  │ 1   │ "decided to use Postgres for..."  │ 2026-01-30 10:30  │  │  │
  │ │  └─────┴────────────────────────────────────┴───────────────────┘  │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  Response: "Saved your note about Postgres."
```

### 3.2 Learning Save Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                       SAVE LEARNING DATA FLOW                              │
└────────────────────────────────────────────────────────────────────────────┘

  Agent calls:
  save_learning(
      title="notes table schema",
      learning="CREATE TABLE notes (...)",
      context="Schema for user's notes",
      tags=["schema"]
  )
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 1: Create document                                                  │
  │                                                                          │
  │ document = {                                                             │
  │     "name": "notes table schema",                                       │
  │     "content": "CREATE TABLE notes (...)",                              │
  │     "meta_data": {                                                      │
  │         "context": "Schema for user's notes",                           │
  │         "tags": ["schema"],                                             │
  │         "timestamp": "2026-01-30T10:30:00Z"                             │
  │     }                                                                    │
  │ }                                                                        │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 2: Generate embedding                                               │
  │                                                                          │
  │ OpenAIEmbedder(id="text-embedding-3-small")                             │
  │         │                                                                │
  │         ▼                                                                │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                      OPENAI API                                     │  │
  │ │                                                                     │  │
  │ │  Input: "notes table schema CREATE TABLE notes (...)"              │  │
  │ │  Output: [0.023, -0.045, 0.012, ... ] (1536 dimensions)            │  │
  │ │                                                                     │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 3: Store in PostgreSQL                                              │
  │                                                                          │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                      POSTGRESQL                                     │  │
  │ │                                                                     │  │
  │ │  pal_contents:                                                      │  │
  │ │  ┌──────────────────────────────────────────────────────────────┐  │  │
  │ │  │ id: abc-123                                                   │  │  │
  │ │  │ name: "notes table schema"                                   │  │  │
  │ │  │ content: "CREATE TABLE notes (...)"                          │  │  │
  │ │  │ meta_data: {"context": "...", "tags": [...]}                │  │  │
  │ │  └──────────────────────────────────────────────────────────────┘  │  │
  │ │                                                                     │  │
  │ │  pal_knowledge:                                                     │  │
  │ │  ┌──────────────────────────────────────────────────────────────┐  │  │
  │ │  │ id: xyz-789                                                   │  │  │
  │ │  │ embedding: [0.023, -0.045, 0.012, ...]                       │  │  │
  │ │  │ content_id: abc-123 (reference)                              │  │  │
  │ │  │ metadata: {"tags": ["schema"]}                               │  │  │
  │ │  └──────────────────────────────────────────────────────────────┘  │  │
  │ │                                                                     │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Hybrid Search Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        HYBRID SEARCH DATA FLOW                             │
└────────────────────────────────────────────────────────────────────────────┘

  search_learnings("database table structure")
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 1: Generate query embedding                                         │
  │                                                                          │
  │ OpenAIEmbedder(id="text-embedding-3-small")                             │
  │         │                                                                │
  │         ▼                                                                │
  │ query_embedding = [0.018, -0.032, 0.045, ...]                           │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 2: Perform hybrid search                                            │
  │                                                                          │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                      VECTOR SEARCH                                  │  │
  │ │                                                                     │  │
  │ │  SELECT * FROM pal_knowledge                                       │  │
  │ │  ORDER BY embedding <=> query_embedding                            │  │
  │ │  LIMIT 10                                                          │  │
  │ │                                                                     │  │
  │ │  Results:                                                          │  │
  │ │  1. "notes table schema" (score: 0.92)                             │  │
  │ │  2. "bookmarks table schema" (score: 0.88)                         │  │
  │ │  3. "DuckDB constraint fix" (score: 0.75)                          │  │
  │ │                                                                     │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  │ ┌────────────────────────────────────────────────────────────────────┐  │
  │ │                      KEYWORD SEARCH                                 │  │
  │ │                                                                     │  │
  │ │  SELECT * FROM pal_contents                                        │  │
  │ │  WHERE content ILIKE '%table%' OR content ILIKE '%structure%'      │  │
  │ │                                                                     │  │
  │ │  Results:                                                          │  │
  │ │  1. "notes table schema"                                           │  │
  │ │  2. "people table schema"                                          │  │
  │ │                                                                     │  │
  │ └────────────────────────────────────────────────────────────────────┘  │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │ STEP 3: Combine and rank results                                         │
  │                                                                          │
  │ Hybrid scoring: (0.7 * vector_score) + (0.3 * keyword_score)            │
  │                                                                          │
  │ Final results:                                                           │
  │ 1. "notes table schema" - CREATE TABLE notes (...)                      │
  │ 2. "bookmarks table schema" - CREATE TABLE bookmarks (...)              │
  │ 3. "people table schema" - CREATE TABLE people (...)                    │
  │                                                                          │
  └──────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Data Lifecycle

### 4.1 User Content Lifecycle (DuckDB)

```
┌─────────────────────────────────────────────────────────────────────┐
│                 USER CONTENT LIFECYCLE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CREATE                                                             │
│  ──────                                                             │
│  User: "Note: ..." → INSERT INTO notes (content) VALUES (...)      │
│  User: "Create table X" → CREATE TABLE X (...)                     │
│                                                                     │
│  READ                                                               │
│  ────                                                               │
│  User: "Show my notes" → SELECT * FROM notes                       │
│  User: "Notes about X" → SELECT * FROM notes WHERE content LIKE...  │
│                                                                     │
│  UPDATE                                                             │
│  ──────                                                             │
│  User: "Update note 5 to ..." → UPDATE notes SET content = ...     │
│                                                                     │
│  DELETE                                                             │
│  ──────                                                             │
│  User: "Delete note 5" → DELETE FROM notes WHERE id = 5            │
│  (Agent should confirm before deleting)                             │
│                                                                     │
│  PERSISTENCE                                                        │
│  ───────────                                                        │
│  • Data survives agent restarts                                     │
│  • Data survives container restarts (if volume mounted)            │
│  • No automatic expiration                                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Learning Content Lifecycle (PostgreSQL)

```
┌─────────────────────────────────────────────────────────────────────┐
│                 LEARNING CONTENT LIFECYCLE                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CREATE                                                             │
│  ──────                                                             │
│  Agent: save_learning(title, learning, context, tags)              │
│  • Generates embedding                                              │
│  • Stores in pal_contents                                          │
│  • Stores vector in pal_knowledge                                  │
│                                                                     │
│  READ                                                               │
│  ────                                                               │
│  Agent: search_learnings("query")                                  │
│  • Generates query embedding                                        │
│  • Hybrid search (vector + keyword)                                │
│  • Returns ranked results                                          │
│                                                                     │
│  UPDATE                                                             │
│  ──────                                                             │
│  Not directly supported. Agent creates new learnings.              │
│  Old learnings remain (append-only pattern).                       │
│                                                                     │
│  DELETE                                                             │
│  ──────                                                             │
│  Not directly supported from agent.                                │
│  Admin can clean up via direct DB access.                          │
│                                                                     │
│  PERSISTENCE                                                        │
│  ───────────                                                        │
│  • Permanent until manually deleted                                 │
│  • No automatic expiration                                          │
│  • Consider periodic cleanup for stale learnings                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.3 Session Data Lifecycle (PostgreSQL)

```
┌─────────────────────────────────────────────────────────────────────┐
│                 SESSION DATA LIFECYCLE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CHAT HISTORY                                                       │
│  ────────────                                                       │
│  • Created: Every message exchange                                  │
│  • Read: num_history_runs=5 (last 5 sessions)                      │
│  • Retention: Permanent (no auto-cleanup)                          │
│                                                                     │
│  USER PROFILE                                                       │
│  ────────────                                                       │
│  • Created: update_user_profile(key, value)                        │
│  • Read: get_user_profile() → Dict                                 │
│  • Update: update_user_profile (overwrites same key)               │
│  • Retention: Permanent                                             │
│                                                                     │
│  USER MEMORY                                                        │
│  ───────────                                                        │
│  • Created: add_user_memory(observation)                           │
│  • Read: search_user_memory(query)                                 │
│  • Retention: Permanent (append-only)                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Retention & Cleanup

### 5.1 Retention Policies

| Data Type | Default Retention | Cleanup Strategy |
|-----------|-------------------|------------------|
| DuckDB (notes, etc.) | Permanent | User-initiated DELETE |
| Learnings | Permanent | Admin cleanup (manual) |
| Chat History | Permanent | Consider TTL policy |
| User Profile | Permanent | Update overwrites |
| User Memory | Permanent | Admin cleanup (manual) |

### 5.2 Recommended Cleanup Queries

```sql
-- Clean up old chat sessions (if implementing TTL)
DELETE FROM agent_messages
WHERE session_id IN (
    SELECT id FROM agent_sessions
    WHERE created_at < NOW() - INTERVAL '90 days'
);

DELETE FROM agent_sessions
WHERE created_at < NOW() - INTERVAL '90 days';

-- Clean up duplicate learnings (if needed)
DELETE FROM pal_knowledge
WHERE id NOT IN (
    SELECT DISTINCT ON (content_id) id
    FROM pal_knowledge
    ORDER BY content_id, created_at DESC
);

-- Vacuum DuckDB (optional, for performance)
-- Run from DuckDB CLI or agent
VACUUM;
ANALYZE;
```

---

## 6. Backup & Recovery

### 6.1 Backup Strategy

```
┌─────────────────────────────────────────────────────────────────────┐
│                      BACKUP STRATEGY                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  DUCKDB (/data/pal.db)                                             │
│  ─────────────────────                                              │
│  • File-based backup (copy the .db file)                           │
│  • Schedule: Daily                                                  │
│  • Command: cp /data/pal.db /backups/pal_$(date +%Y%m%d).db       │
│                                                                     │
│  POSTGRESQL                                                         │
│  ──────────                                                         │
│  • Use pg_dump for logical backups                                 │
│  • Schedule: Daily                                                  │
│  • Command: pg_dump -h $DB_HOST -U $DB_USER -d $DB_DATABASE \     │
│             -t pal_knowledge -t pal_contents > backup.sql          │
│                                                                     │
│  DOCKER VOLUMES                                                     │
│  ──────────────                                                     │
│  • Use volume backup tools (e.g., docker cp)                       │
│  • Or mount to cloud storage (S3, GCS)                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.2 Recovery Procedure

```bash
# DuckDB Recovery
cp /backups/pal_20260130.db /data/pal.db

# PostgreSQL Recovery
psql -h $DB_HOST -U $DB_USER -d $DB_DATABASE < backup.sql

# Verify integrity
python -c "
from agents.pal import pal
pal.print_response('What tables do I have?', stream=True)
"
```

---

## 7. Performance Considerations

### 7.1 Index Strategy

```sql
-- PostgreSQL indexes for pal_knowledge
CREATE INDEX idx_pal_knowledge_embedding
ON pal_knowledge USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);  -- Adjust based on data size

CREATE INDEX idx_pal_knowledge_metadata
ON pal_knowledge USING gin (metadata);

CREATE INDEX idx_pal_knowledge_created
ON pal_knowledge (created_at DESC);

-- PostgreSQL indexes for pal_contents
CREATE INDEX idx_pal_contents_name
ON pal_contents (name);

CREATE INDEX idx_pal_contents_fulltext
ON pal_contents USING gin (to_tsvector('english', content));

-- DuckDB indexes (created as needed)
CREATE INDEX idx_notes_created ON notes (created_at DESC);
CREATE INDEX idx_notes_content ON notes USING FULLTEXT (content);
```

### 7.2 Query Optimization

| Query Pattern | Optimization |
|---------------|--------------|
| Schema lookup | Index on metadata->tags |
| Recent notes | Index on created_at DESC |
| Content search | Full-text index |
| Vector search | IVFFlat index (tune lists parameter) |

### 7.3 Scaling Considerations

```
┌─────────────────────────────────────────────────────────────────────┐
│                   SCALING CONSIDERATIONS                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CURRENT: Single-user, single-instance                              │
│  ─────────────────────────────────────                              │
│  • DuckDB: Fine for thousands of records                           │
│  • PostgreSQL: Fine for millions of vectors                        │
│  • No horizontal scaling needed                                     │
│                                                                     │
│  FUTURE: Multi-user scaling                                         │
│  ──────────────────────────────                                     │
│  • Add user_id to all tables                                       │
│  • Partition by user_id                                            │
│  • Consider per-user DuckDB files                                  │
│  • Use connection pooling (PgBouncer)                              │
│                                                                     │
│  VECTOR SCALING (if millions of embeddings)                        │
│  ──────────────────────────────────────────                        │
│  • Tune IVFFlat lists parameter                                    │
│  • Consider HNSW index for better recall                           │
│  • Partition vector table by time                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 8. Security & Access Control

### 8.1 Data Access Patterns

| Data Type | Who Accesses | How |
|-----------|--------------|-----|
| DuckDB | Agent only | DuckDbTools |
| pal_knowledge | Agent only | LearningMachine |
| pal_contents | Agent only | LearningMachine |
| Chat history | Agno framework | Automatic |
| User profile | Agent + Agno | LearningMachine |

### 8.2 Sensitive Data Handling

```
┌─────────────────────────────────────────────────────────────────────┐
│                 SENSITIVE DATA CONSIDERATIONS                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  WHAT MIGHT BE SENSITIVE:                                           │
│  ─────────────────────────                                          │
│  • User notes (personal thoughts, passwords, keys)                 │
│  • People data (contacts, relationships)                           │
│  • Research findings (competitive intel)                           │
│  • Chat history (all conversations)                                │
│                                                                     │
│  CURRENT PROTECTIONS:                                               │
│  ────────────────────                                               │
│  • Database credentials in env vars (not in code)                  │
│  • No data exposed to external APIs (except OpenAI)                │
│  • DuckDB file has local permissions only                          │
│                                                                     │
│  RECOMMENDED ADDITIONS:                                             │
│  ──────────────────────                                             │
│  • Encrypt DuckDB file at rest                                     │
│  • Use SSL for PostgreSQL connections                              │
│  • Implement row-level security for multi-user                     │
│  • Audit logging for data access                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 9. Data Model Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ENTITY RELATIONSHIP DIAGRAM                         │
└─────────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────────┐
  │                              DUCKDB                                      │
  │                                                                          │
  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                 │
  │  │   notes     │    │  bookmarks  │    │   people    │                 │
  │  ├─────────────┤    ├─────────────┤    ├─────────────┤                 │
  │  │ id (PK)     │    │ id (PK)     │    │ id (PK)     │                 │
  │  │ content     │    │ url         │    │ name        │                 │
  │  │ tags        │    │ title       │    │ company     │                 │
  │  │ created_at  │    │ description │    │ role        │                 │
  │  └─────────────┘    │ tags        │    │ notes       │                 │
  │                     │ created_at  │    │ met_at      │                 │
  │                     └─────────────┘    │ created_at  │                 │
  │                                        └─────────────┘                 │
  │                                                                          │
  │  ┌─────────────┐    ┌─────────────┐                                     │
  │  │  meetings   │    │  projects   │                                     │
  │  ├─────────────┤    ├─────────────┤                                     │
  │  │ id (PK)     │    │ id (PK)     │                                     │
  │  │ title       │    │ name        │                                     │
  │  │ date        │    │ description │                                     │
  │  │ participants│    │ status      │                                     │
  │  │ notes       │    │ start_date  │                                     │
  │  │ action_items│    │ end_date    │                                     │
  │  │ created_at  │    │ created_at  │                                     │
  │  └─────────────┘    └─────────────┘                                     │
  │                                                                          │
  └─────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────────┐
  │                            POSTGRESQL                                    │
  │                                                                          │
  │  ┌─────────────────────┐        ┌─────────────────────┐                 │
  │  │   pal_knowledge     │        │   pal_contents      │                 │
  │  ├─────────────────────┤        ├─────────────────────┤                 │
  │  │ id (PK)             │───────►│ id (PK)             │                 │
  │  │ embedding VECTOR    │        │ name                │                 │
  │  │ content_id (FK)     │        │ content             │                 │
  │  │ metadata JSONB      │        │ meta_data JSONB     │                 │
  │  │ created_at          │        │ created_at          │                 │
  │  └─────────────────────┘        └─────────────────────┘                 │
  │                                                                          │
  │  ┌─────────────────────┐        ┌─────────────────────┐                 │
  │  │  agent_sessions     │        │  agent_messages     │                 │
  │  ├─────────────────────┤        ├─────────────────────┤                 │
  │  │ id (PK)             │◄───────│ session_id (FK)     │                 │
  │  │ agent_id            │        │ id (PK)             │                 │
  │  │ user_id             │        │ role                │                 │
  │  │ created_at          │        │ content             │                 │
  │  └─────────────────────┘        │ created_at          │                 │
  │                                 └─────────────────────┘                 │
  │                                                                          │
  │  ┌─────────────────────┐        ┌─────────────────────┐                 │
  │  │   user_profiles     │        │   user_memories     │                 │
  │  ├─────────────────────┤        ├─────────────────────┤                 │
  │  │ id (PK)             │        │ id (PK)             │                 │
  │  │ user_id             │        │ user_id             │                 │
  │  │ key                 │        │ observation         │                 │
  │  │ value               │        │ embedding VECTOR    │                 │
  │  │ updated_at          │        │ created_at          │                 │
  │  └─────────────────────┘        └─────────────────────┘                 │
  │                                                                          │
  └─────────────────────────────────────────────────────────────────────────┘
```

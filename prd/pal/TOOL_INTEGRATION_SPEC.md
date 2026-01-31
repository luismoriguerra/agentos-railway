# Tool & Integration Specification

## Pal Agent - Tools and External Integrations

**Version:** 1.0
**Last Updated:** 2026-01-30

---

## 1. Tool Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TOOL ARCHITECTURE                                 │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────┐
                              │    PAL AGENT    │
                              └────────┬────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         │                             │                             │
         ▼                             ▼                             ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│  EXPLICITLY DEFINED │    │  EXPLICITLY DEFINED │    │ AUTO-INJECTED BY    │
│                     │    │                     │    │ LearningMachine     │
│     MCPTools        │    │    DuckDbTools      │    │                     │
│     (Exa API)       │    │                     │    │  Learning Tools     │
│                     │    │                     │    │                     │
├─────────────────────┤    ├─────────────────────┤    ├─────────────────────┤
│ • web_search_exa    │    │ • run_query         │    │ • save_learning     │
│ • company_research  │    │ • describe_table    │    │ • search_learnings  │
│ • people_search     │    │ • show_tables       │    │ • update_user_prof  │
│ • get_code_context  │    │                     │    │ • get_user_profile  │
│ • crawling_exa      │    │                     │    │ • add_user_memory   │
│                     │    │                     │    │ • search_user_mem   │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
         │                             │                             │
         ▼                             ▼                             ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│   Exa Research API  │    │     DuckDB File     │    │     PostgreSQL      │
│   (Remote HTTPS)    │    │   (/data/pal.db)    │    │     (PgVector)      │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
```

---

## 2. MCP Tools (Exa Research API)

### 2.1 Configuration

```python
EXA_API_KEY = getenv("EXA_API_KEY", "")
EXA_MCP_URL = (
    f"https://mcp.exa.ai/mcp?exaApiKey={EXA_API_KEY}&tools="
    "web_search_exa,"
    "get_code_context_exa,"
    "company_research_exa,"
    "crawling_exa,"
    "people_search_exa"
)

tools = [MCPTools(url=EXA_MCP_URL)]
```

### 2.2 Tool Specifications

#### 2.2.1 web_search_exa

| Property | Value |
|----------|-------|
| **Purpose** | General web search |
| **When to Use** | Research topics, find articles, get current info |
| **Input** | Query string (natural language) |
| **Output** | List of search results with titles, URLs, snippets |

```
┌─────────────────────────────────────────────────────────────────────┐
│                      web_search_exa                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:                                                             │
│  {                                                                  │
│    "query": "event sourcing best practices 2024"                   │
│  }                                                                  │
│                                                                     │
│  OUTPUT:                                                            │
│  {                                                                  │
│    "results": [                                                     │
│      {                                                              │
│        "title": "Event Sourcing: A Complete Guide",                │
│        "url": "https://example.com/event-sourcing",                │
│        "snippet": "Event sourcing stores state changes..."         │
│      },                                                             │
│      ...                                                            │
│    ]                                                                │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Usage Examples:**
- "Research serverless databases"
- "Find articles about Rust async programming"
- "What are the latest trends in AI agents"

---

#### 2.2.2 company_research_exa

| Property | Value |
|----------|-------|
| **Purpose** | Get company information |
| **When to Use** | User asks about a specific company |
| **Input** | Company name or domain |
| **Output** | Company details: funding, team, products, news |

```
┌─────────────────────────────────────────────────────────────────────┐
│                    company_research_exa                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:                                                             │
│  {                                                                  │
│    "company": "Anthropic"                                          │
│  }                                                                  │
│                                                                     │
│  OUTPUT:                                                            │
│  {                                                                  │
│    "name": "Anthropic",                                            │
│    "description": "AI safety company...",                          │
│    "founded": "2021",                                              │
│    "funding": "$4.5B+",                                            │
│    "founders": ["Dario Amodei", "Daniela Amodei"],                 │
│    "products": ["Claude"],                                         │
│    "recent_news": [...]                                            │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Usage Examples:**
- "Tell me about Stripe"
- "What does Vercel do?"
- "Research the company Neon"

---

#### 2.2.3 people_search_exa

| Property | Value |
|----------|-------|
| **Purpose** | Find information about people |
| **When to Use** | User wants to learn about a person |
| **Input** | Person's name, optionally with context |
| **Output** | Professional info, social profiles, articles |

```
┌─────────────────────────────────────────────────────────────────────┐
│                     people_search_exa                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:                                                             │
│  {                                                                  │
│    "query": "Dario Amodei Anthropic"                               │
│  }                                                                  │
│                                                                     │
│  OUTPUT:                                                            │
│  {                                                                  │
│    "results": [                                                     │
│      {                                                              │
│        "name": "Dario Amodei",                                     │
│        "role": "CEO, Anthropic",                                   │
│        "linkedin": "...",                                          │
│        "twitter": "...",                                           │
│        "bio": "Former VP of Research at OpenAI..."                 │
│      }                                                              │
│    ]                                                                │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Usage Examples:**
- "Who is the CEO of OpenAI?"
- "Find info about Sarah from Anthropic"
- "Research John Carmack"

---

#### 2.2.4 get_code_context_exa

| Property | Value |
|----------|-------|
| **Purpose** | Find code examples and documentation |
| **When to Use** | Technical questions, code snippets, API docs |
| **Input** | Technical query |
| **Output** | Code examples, documentation links, tutorials |

```
┌─────────────────────────────────────────────────────────────────────┐
│                    get_code_context_exa                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:                                                             │
│  {                                                                  │
│    "query": "Python asyncio gather example"                        │
│  }                                                                  │
│                                                                     │
│  OUTPUT:                                                            │
│  {                                                                  │
│    "results": [                                                     │
│      {                                                              │
│        "title": "asyncio.gather() Tutorial",                       │
│        "url": "...",                                               │
│        "code_snippet": "async def main():\n    await ...",         │
│        "language": "python"                                        │
│      }                                                              │
│    ]                                                                │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Usage Examples:**
- "How to use React useEffect"
- "DuckDB window functions example"
- "FastAPI authentication tutorial"

---

#### 2.2.5 crawling_exa

| Property | Value |
|----------|-------|
| **Purpose** | Extract content from a specific URL |
| **When to Use** | User provides a URL to read |
| **Input** | URL |
| **Output** | Page content (text, structured data) |

```
┌─────────────────────────────────────────────────────────────────────┐
│                       crawling_exa                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:                                                             │
│  {                                                                  │
│    "url": "https://docs.agno.com/getting-started"                  │
│  }                                                                  │
│                                                                     │
│  OUTPUT:                                                            │
│  {                                                                  │
│    "url": "https://docs.agno.com/getting-started",                 │
│    "title": "Getting Started with Agno",                           │
│    "content": "# Getting Started\n\nAgno is a framework...",       │
│    "links": ["...", "..."]                                         │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Usage Examples:**
- "Read this article: https://..."
- "What does this page say: https://..."
- "Summarize https://example.com/blog/post"

---

### 2.3 MCP Error Handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `ConnectionError` | API unreachable | Inform user, suggest retry |
| `AuthenticationError` | Invalid API key | Check EXA_API_KEY |
| `RateLimitError` | Too many requests | Wait and retry |
| `TimeoutError` | Slow response | Retry with longer timeout |

---

## 3. DuckDB Tools

### 3.1 Configuration

```python
from agno.tools.duckdb import DuckDbTools
from pathlib import Path
from os import getenv

data_dir = Path(getenv("DATA_DIR", "."))
duckdb_path = str(data_dir / "pal.db")

tools = [DuckDbTools(db_path=duckdb_path)]
```

### 3.2 Tool Specifications

#### 3.2.1 run_query

| Property | Value |
|----------|-------|
| **Purpose** | Execute any SQL query |
| **When to Use** | CRUD operations, DDL, queries |
| **Input** | SQL statement |
| **Output** | Query results or success message |

```
┌─────────────────────────────────────────────────────────────────────┐
│                         run_query                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  EXAMPLE 1: CREATE TABLE                                            │
│  ───────────────────────                                            │
│  INPUT:  "CREATE TABLE notes (id INTEGER PRIMARY KEY, content TEXT)"│
│  OUTPUT: "Table 'notes' created successfully"                       │
│                                                                     │
│  EXAMPLE 2: INSERT                                                  │
│  ────────────────────                                               │
│  INPUT:  "INSERT INTO notes (content) VALUES ('Use Postgres')"     │
│  OUTPUT: "1 row inserted"                                           │
│                                                                     │
│  EXAMPLE 3: SELECT                                                  │
│  ────────────────────                                               │
│  INPUT:  "SELECT * FROM notes WHERE content LIKE '%Postgres%'"     │
│  OUTPUT: [{"id": 1, "content": "Use Postgres", ...}]               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 3.2.2 describe_table

| Property | Value |
|----------|-------|
| **Purpose** | Get table schema |
| **When to Use** | Check table structure |
| **Input** | Table name |
| **Output** | Column definitions |

```
┌─────────────────────────────────────────────────────────────────────┐
│                       describe_table                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:  "notes"                                                    │
│                                                                     │
│  OUTPUT:                                                            │
│  ┌──────────────┬──────────────┬──────────┐                        │
│  │ column_name  │ column_type  │ nullable │                        │
│  ├──────────────┼──────────────┼──────────┤                        │
│  │ id           │ INTEGER      │ NO       │                        │
│  │ content      │ VARCHAR      │ YES      │                        │
│  │ tags         │ VARCHAR      │ YES      │                        │
│  │ created_at   │ TIMESTAMP    │ YES      │                        │
│  └──────────────┴──────────────┴──────────┘                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 3.2.3 show_tables

| Property | Value |
|----------|-------|
| **Purpose** | List all tables in database |
| **When to Use** | Check what tables exist |
| **Input** | None |
| **Output** | List of table names |

```
┌─────────────────────────────────────────────────────────────────────┐
│                        show_tables                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  INPUT:  (none)                                                     │
│                                                                     │
│  OUTPUT:                                                            │
│  ["notes", "bookmarks", "people", "meetings"]                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.3 DuckDB SQL Patterns

```sql
-- Pattern: Safe ID generation (avoids constraint errors)
INSERT INTO notes (id, content) VALUES (
    (SELECT COALESCE(MAX(id), 0) + 1 FROM notes),
    'My note content'
);

-- Pattern: Upsert (insert or update)
INSERT OR REPLACE INTO people (id, name, company)
VALUES (1, 'Sarah', 'Anthropic');

-- Pattern: Search with LIKE
SELECT * FROM notes
WHERE content ILIKE '%postgres%';

-- Pattern: Recent items
SELECT * FROM notes
ORDER BY created_at DESC
LIMIT 10;

-- Pattern: Filter by date
SELECT * FROM meetings
WHERE date >= CURRENT_DATE - INTERVAL 7 DAY;
```

---

## 4. Learning Tools (Auto-Injected)

### 4.1 Injection Mechanism

```
┌─────────────────────────────────────────────────────────────────────┐
│                  HOW LEARNING TOOLS ARE INJECTED                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Agent Configuration:                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ learning=LearningMachine(                                    │   │
│  │     knowledge=pal_knowledge,                                 │   │
│  │     learned_knowledge=LearnedKnowledgeConfig(                │   │
│  │         mode=LearningMode.AGENTIC                            │   │
│  │     ),                                                       │   │
│  │     user_profile=UserProfileConfig(...),                     │   │
│  │     user_memory=UserMemoryConfig(...),                       │   │
│  │ )                                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                              ▼                                      │
│  Agno Framework automatically injects:                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ • save_learning()      ◄── LearnedKnowledgeConfig           │   │
│  │ • search_learnings()   ◄── LearnedKnowledgeConfig           │   │
│  │ • update_user_profile()◄── UserProfileConfig                │   │
│  │ • get_user_profile()   ◄── UserProfileConfig                │   │
│  │ • add_user_memory()    ◄── UserMemoryConfig                 │   │
│  │ • search_user_memory() ◄── UserMemoryConfig                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Learning Tool Specifications

#### 4.2.1 save_learning

| Property | Value |
|----------|-------|
| **Purpose** | Store knowledge for future recall |
| **When to Use** | After CREATE TABLE, research, error fixes |
| **Backed By** | PostgreSQL + PgVector |

```
┌─────────────────────────────────────────────────────────────────────┐
│                        save_learning                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SIGNATURE:                                                         │
│  save_learning(                                                     │
│      title: str,      # Short title for the learning               │
│      learning: str,   # The actual knowledge/content               │
│      context: str,    # Why/when this was learned                  │
│      tags: list[str]  # Categorization tags                        │
│  )                                                                  │
│                                                                     │
│  EXAMPLE:                                                           │
│  save_learning(                                                     │
│      title="notes table schema",                                   │
│      learning="CREATE TABLE notes (id INTEGER PRIMARY KEY, ...)",  │
│      context="Schema for user's notes table",                      │
│      tags=["schema", "duckdb"]                                     │
│  )                                                                  │
│                                                                     │
│  INTERNAL FLOW:                                                     │
│  1. Combine title + learning + context into document               │
│  2. Generate embedding via OpenAIEmbedder                          │
│  3. Store vector in pal_knowledge table                            │
│  4. Store content in pal_contents table                            │
│  5. Index metadata (tags, timestamp)                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 4.2.2 search_learnings

| Property | Value |
|----------|-------|
| **Purpose** | Find previously saved knowledge |
| **When to Use** | Before CREATE TABLE, when context needed |
| **Search Type** | Hybrid (vector + keyword) |

```
┌─────────────────────────────────────────────────────────────────────┐
│                      search_learnings                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SIGNATURE:                                                         │
│  search_learnings(query: str) -> List[Document]                    │
│                                                                     │
│  EXAMPLE:                                                           │
│  results = search_learnings("notes table schema")                  │
│                                                                     │
│  OUTPUT:                                                            │
│  [                                                                  │
│      {                                                              │
│          "title": "notes table schema",                            │
│          "content": "CREATE TABLE notes (...)",                    │
│          "context": "Schema for user's notes",                     │
│          "tags": ["schema"],                                       │
│          "score": 0.95                                             │
│      }                                                              │
│  ]                                                                  │
│                                                                     │
│  SEARCH MODES:                                                      │
│  • Vector: Semantic similarity ("database structure" → "schema")   │
│  • Keyword: Exact match ("notes table")                            │
│  • Hybrid: Both combined (best results)                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 4.2.3 User Profile Tools

```
┌─────────────────────────────────────────────────────────────────────┐
│                    USER PROFILE TOOLS                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  update_user_profile(key: str, value: str)                         │
│  ──────────────────────────────────────────                        │
│  Store structured facts about the user.                            │
│                                                                     │
│  Example:                                                           │
│  update_user_profile("preferred_language", "Python")               │
│  update_user_profile("timezone", "PST")                            │
│  update_user_profile("role", "Software Engineer")                  │
│                                                                     │
│  get_user_profile() -> Dict                                        │
│  ────────────────────────────                                      │
│  Retrieve all stored user facts.                                   │
│                                                                     │
│  Example output:                                                    │
│  {                                                                  │
│      "preferred_language": "Python",                               │
│      "timezone": "PST",                                            │
│      "role": "Software Engineer"                                   │
│  }                                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 4.2.4 User Memory Tools

```
┌─────────────────────────────────────────────────────────────────────┐
│                    USER MEMORY TOOLS                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  add_user_memory(observation: str)                                 │
│  ─────────────────────────────────                                 │
│  Store unstructured observations about the user.                   │
│                                                                     │
│  Example:                                                           │
│  add_user_memory("User prefers concise responses")                 │
│  add_user_memory("User is working on a startup")                   │
│  add_user_memory("User likes to save research findings")           │
│                                                                     │
│  search_user_memory(query: str) -> List[Memory]                    │
│  ──────────────────────────────────────────────                    │
│  Search through stored observations.                               │
│                                                                     │
│  Example:                                                           │
│  search_user_memory("response preferences")                        │
│  → ["User prefers concise responses"]                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. Tool Selection Logic

### 5.1 Decision Tree

```
┌─────────────────────────────────────────────────────────────────────┐
│                   TOOL SELECTION DECISION TREE                      │
└─────────────────────────────────────────────────────────────────────┘

  User Request
       │
       ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ Is this about EXTERNAL INFORMATION?                              │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │ YES                                 │ NO
              ▼                                     ▼
  ┌──────────────────────┐              ┌──────────────────────┐
  │ What kind of info?   │              │ Is this about USER   │
  └──────────┬───────────┘              │ DATA storage?        │
             │                          └──────────┬───────────┘
  ┌──────────┴──────────┐                          │
  │                     │               ┌──────────┴──────────┐
  ▼                     ▼               │ YES                 │ NO
General?            Specific?           ▼                     ▼
  │                     │      ┌────────────────┐   ┌────────────────┐
  ▼                     ▼      │ DuckDbTools    │   │ Is this about  │
web_search_exa    company?     │ run_query      │   │ KNOWLEDGE?     │
                  people?      └────────────────┘   └────────┬───────┘
                  code?                                      │
                  url?                              ┌────────┴────────┐
                    │                               │ YES             │ NO
         ┌──────────┴──────────┐                    ▼                 ▼
         ▼          ▼          ▼          ┌────────────────┐   Just respond
   company_   people_    get_code_        │ save_learning  │   (no tool)
   research   search     context or       │ search_learning│
   _exa       _exa       crawling_exa     └────────────────┘
```

### 5.2 Tool Selection Matrix

| User Intent | Primary Tool | Secondary Tool |
|-------------|--------------|----------------|
| "Note: ..." | `run_query` (INSERT) | `search_learnings` (check schema) |
| "Research X" | `web_search_exa` | `save_learning` (if asked to save) |
| "Tell me about Company" | `company_research_exa` | - |
| "Who is Person" | `people_search_exa` | - |
| "How to code X" | `get_code_context_exa` | - |
| "Read this URL" | `crawling_exa` | - |
| "Create a table" | `run_query` (DDL) | `save_learning` (save schema) |
| "Show my notes" | `run_query` (SELECT) | - |
| "What do you know about X" | `search_learnings` | `run_query` (if in DuckDB) |

---

## 6. Integration Dependencies

### 6.1 Dependency Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                    INTEGRATION DEPENDENCIES                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐           │
│  │   Exa API   │     │   OpenAI    │     │ PostgreSQL  │           │
│  │             │     │             │     │             │           │
│  │ EXA_API_KEY │     │OPENAI_API_KEY    │ DB_HOST     │           │
│  │             │     │             │     │ DB_PORT     │           │
│  │ Optional    │     │ Required    │     │ DB_USER     │           │
│  │             │     │             │     │ DB_PASS     │           │
│  └──────┬──────┘     └──────┬──────┘     └──────┬──────┘           │
│         │                   │                   │                   │
│         ▼                   ▼                   ▼                   │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐           │
│  │  MCPTools   │     │ GPT-5.2     │     │  PgVector   │           │
│  │  (research) │     │ (reasoning) │     │  (vectors)  │           │
│  └─────────────┘     │ Embeddings  │     └─────────────┘           │
│                      │ (learning)  │                               │
│                      └─────────────┘                               │
│                                                                     │
│  ┌─────────────┐                                                   │
│  │   DuckDB    │     No external dependency                        │
│  │             │     Just a local file                             │
│  │ DATA_DIR    │                                                   │
│  └─────────────┘                                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.2 Graceful Degradation

| Dependency | If Unavailable | Affected Features |
|------------|----------------|-------------------|
| Exa API | Inform user, continue | Research tools only |
| OpenAI API | Agent cannot function | All features |
| PostgreSQL | Learning disabled | save_learning, search_learnings |
| DuckDB | User data storage broken | Notes, bookmarks, people |

---

## 7. Rate Limits & Quotas

### 7.1 Known Limits

| Service | Limit | Handling |
|---------|-------|----------|
| OpenAI API | Varies by tier | Retry with backoff |
| Exa API | ~1000 req/day (free) | Cache results, inform user |
| DuckDB | No external limits | N/A |
| PostgreSQL | Connection pool | Pool management |

### 7.2 Retry Strategy

```python
# Recommended retry configuration
RETRY_CONFIG = {
    "max_retries": 3,
    "base_delay": 1.0,  # seconds
    "max_delay": 60.0,
    "exponential_base": 2,
}

# Retry flow
# Attempt 1: Immediate
# Attempt 2: Wait 1 second
# Attempt 3: Wait 2 seconds
# Attempt 4: Wait 4 seconds
# ... up to max_delay
```

---

## 8. Security Considerations

### 8.1 API Key Management

| Key | Storage | Never |
|-----|---------|-------|
| `OPENAI_API_KEY` | Environment variable | In code, logs, responses |
| `EXA_API_KEY` | Environment variable | In code, logs, responses |
| `DB_PASS` | Environment variable | In code, logs, responses |

### 8.2 SQL Injection Prevention

```python
# DuckDbTools uses parameterized queries internally
# But agent generates SQL, so we rely on:
# 1. LLM understanding of safe SQL
# 2. DuckDB's limited permissions (file-based)
# 3. Instruction to not execute dangerous queries
```

### 8.3 Data Isolation

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DATA ISOLATION MODEL                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CURRENT: Single-user model                                         │
│  ─────────────────────────────                                      │
│  • One DuckDB file per deployment                                   │
│  • One set of PostgreSQL tables per deployment                      │
│  • No user_id filtering needed                                      │
│                                                                     │
│  FUTURE: Multi-user model (if needed)                               │
│  ──────────────────────────────────────                             │
│  • Add user_id to all tables                                        │
│  • Filter all queries by user_id                                    │
│  • Separate DuckDB files per user                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

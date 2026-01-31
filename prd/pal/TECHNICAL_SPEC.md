# Technical Specification Document (TSD)

## Pal Agent - Technical Design

**Version:** 1.0
**Author:** [TBD]
**Framework:** Agno
**Last Updated:** 2026-01-30

---

## 1. System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           PAL SYSTEM ARCHITECTURE                           │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────┐
                              │   User Input    │
                              └────────┬────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AGNO AGENT (Pal)                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         OpenAIResponses                              │   │
│  │                           (gpt-5.2)                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│         ┌──────────────────────────┼──────────────────────────┐            │
│         │                          │                          │            │
│         ▼                          ▼                          ▼            │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────────┐   │
│  │   MCPTools   │         │ DuckDbTools  │         │ LearningMachine  │   │
│  │   (Exa API)  │         │  (User Data) │         │   (Knowledge)    │   │
│  └──────┬───────┘         └──────┬───────┘         └────────┬─────────┘   │
│         │                        │                          │              │
└─────────┼────────────────────────┼──────────────────────────┼──────────────┘
          │                        │                          │
          ▼                        ▼                          ▼
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────────────┐
│   Exa Research   │    │     DuckDB       │    │      PostgreSQL          │
│   API (Remote)   │    │  (/data/pal.db)  │    │                          │
│                  │    │                  │    │  ┌────────────────────┐  │
│  • web_search    │    │  • notes         │    │  │   pal_knowledge    │  │
│  • company_info  │    │  • bookmarks     │    │  │   (vector table)   │  │
│  • people_search │    │  • people        │    │  └────────────────────┘  │
│  • code_context  │    │  • meetings      │    │  ┌────────────────────┐  │
│  • crawling      │    │  • projects      │    │  │   pal_contents     │  │
│                  │    │                  │    │  │   (document store) │  │
└──────────────────┘    └──────────────────┘    │  └────────────────────┘  │
                                                │  ┌────────────────────┐  │
                                                │  │   session tables   │  │
                                                │  │   (chat history)   │  │
                                                │  └────────────────────┘  │
                                                └──────────────────────────┘
```

---

## 2. Component Specifications

### 2.1 Agent Configuration

```python
# File: agents/pal.py

Agent(
    id="pal",                              # Unique identifier
    name="Pal",                            # Display name
    model=OpenAIResponses(id="gpt-5.2"),   # LLM model
    db=agent_db,                           # PostgreSQL connection
    instructions=instructions,              # System prompt
    learning=LearningMachine(...),         # Learning configuration
    tools=[MCPTools(...), DuckDbTools(...)], # Available tools

    # Context Configuration
    add_datetime_to_context=True,          # Include timestamp
    add_history_to_context=True,           # Include chat history
    read_chat_history=True,                # Load previous sessions
    num_history_runs=5,                    # Last 5 conversations
    markdown=True,                         # Markdown formatting
)
```

### 2.2 Database Schema

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA STORAGE DESIGN                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  POSTGRESQL (Managed by Agno Framework)                             │
│  ═══════════════════════════════════════                            │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ TABLE: pal_knowledge                                         │   │
│  │ ─────────────────────────────────────────────────────────── │   │
│  │ id           UUID PRIMARY KEY                                │   │
│  │ embedding    VECTOR(1536)        -- OpenAI embedding         │   │
│  │ content_id   UUID                -- Reference to contents    │   │
│  │ metadata     JSONB               -- tags, timestamp, etc.    │   │
│  │ created_at   TIMESTAMP                                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ TABLE: pal_contents                                          │   │
│  │ ─────────────────────────────────────────────────────────── │   │
│  │ id           UUID PRIMARY KEY                                │   │
│  │ name         TEXT                -- Document title           │   │
│  │ content      TEXT                -- Full document content    │   │
│  │ meta_data    JSONB               -- Additional metadata      │   │
│  │ created_at   TIMESTAMP                                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  DUCKDB (User Data - Created Dynamically)                           │
│  ═════════════════════════════════════════                          │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ TABLE: notes                                                 │   │
│  │ ─────────────────────────────────────────────────────────── │   │
│  │ id           INTEGER PRIMARY KEY                             │   │
│  │ content      TEXT                                            │   │
│  │ tags         TEXT                                            │   │
│  │ created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ TABLE: bookmarks                                             │   │
│  │ ─────────────────────────────────────────────────────────── │   │
│  │ id           INTEGER PRIMARY KEY                             │   │
│  │ url          TEXT                                            │   │
│  │ title        TEXT                                            │   │
│  │ description  TEXT                                            │   │
│  │ tags         TEXT                                            │   │
│  │ created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ TABLE: people                                                │   │
│  │ ─────────────────────────────────────────────────────────── │   │
│  │ id           INTEGER PRIMARY KEY                             │   │
│  │ name         TEXT                                            │   │
│  │ company      TEXT                                            │   │
│  │ role         TEXT                                            │   │
│  │ notes        TEXT                                            │   │
│  │ met_at       DATE                                            │   │
│  │ created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tool Integrations

### 3.1 MCP Tools (Exa Research API)

```python
EXA_MCP_URL = (
    f"https://mcp.exa.ai/mcp?exaApiKey={EXA_API_KEY}&tools="
    "web_search_exa,"          # General web search
    "get_code_context_exa,"    # Code/documentation lookup
    "company_research_exa,"    # Company information
    "crawling_exa,"            # URL content extraction
    "people_search_exa"        # People/profile search
)
```

| Tool | Purpose | Input | Output |
|------|---------|-------|--------|
| `web_search_exa` | General web search | Query string | Search results |
| `company_research_exa` | Company information | Company name | Funding, team, products |
| `people_search_exa` | People lookup | Person name | Social profiles, info |
| `get_code_context_exa` | Code/docs search | Query string | Code examples, docs |
| `crawling_exa` | URL extraction | URL | Page content |

### 3.2 DuckDB Tools

```python
DuckDbTools(db_path="/data/pal.db")
```

| Tool | Purpose |
|------|---------|
| `run_query` | Execute SQL queries |
| `describe_table` | Get table schema |
| `show_tables` | List all tables |

---

## 4. Learning Machine Configuration

```python
LearningMachine(
    knowledge=pal_knowledge,  # Where to store learnings

    # User Profile - structured facts about the user
    user_profile=UserProfileConfig(mode=LearningMode.AGENTIC),

    # User Memory - unstructured observations
    user_memory=UserMemoryConfig(mode=LearningMode.AGENTIC),

    # Learned Knowledge - schemas, fixes, research
    learned_knowledge=LearnedKnowledgeConfig(mode=LearningMode.AGENTIC),
)
```

### 4.1 Learning Mode Explanation

```
┌─────────────────────────────────────────────────────────────────────┐
│                      LEARNING MODES                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  AGENTIC (Selected)                                                 │
│  ──────────────────                                                 │
│  • LLM autonomously decides when to learn                           │
│  • Uses instructions to guide learning decisions                    │
│  • Most flexible, requires good prompting                           │
│                                                                     │
│  ALWAYS                                                             │
│  ──────                                                             │
│  • Every interaction triggers learning                              │
│  • Can lead to noise/over-learning                                  │
│                                                                     │
│  NEVER                                                              │
│  ─────                                                              │
│  • Learning disabled                                                │
│  • Agent has no persistent memory                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Injected Tools by LearningMachine

| Tool | Source Config | Function Signature |
|------|---------------|-------------------|
| `save_learning` | `LearnedKnowledgeConfig` | `save_learning(title, learning, context, tags)` |
| `search_learnings` | `LearnedKnowledgeConfig` | `search_learnings(query) -> List[Document]` |
| `update_user_profile` | `UserProfileConfig` | `update_user_profile(key, value)` |
| `get_user_profile` | `UserProfileConfig` | `get_user_profile() -> Dict` |
| `add_user_memory` | `UserMemoryConfig` | `add_user_memory(observation)` |
| `search_user_memory` | `UserMemoryConfig` | `search_user_memory(query) -> List[Memory]` |

---

## 5. Knowledge Base Configuration

```python
pal_knowledge = Knowledge(
    name="Pal Knowledge",
    vector_db=PgVector(
        db_url=db_url,                              # PostgreSQL connection
        table_name="pal_knowledge",                 # Vector storage table
        search_type=SearchType.hybrid,              # Vector + Keyword
        embedder=OpenAIEmbedder(id="text-embedding-3-small"),
    ),
    contents_db=agent_db,                           # Document storage
)
```

### 5.1 Search Type Comparison

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SEARCH TYPES                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  VECTOR (Semantic)                                                  │
│  ─────────────────                                                  │
│  Query: "database schema"                                           │
│  Finds: "CREATE TABLE users..." (semantically similar)              │
│  Pros: Understands meaning                                          │
│  Cons: May miss exact matches                                       │
│                                                                     │
│  KEYWORD (Exact)                                                    │
│  ──────────────                                                     │
│  Query: "notes table"                                               │
│  Finds: Documents containing "notes" AND "table"                    │
│  Pros: Precise matching                                             │
│  Cons: Misses synonyms                                              │
│                                                                     │
│  HYBRID (Selected) ✓                                                │
│  ──────────────────                                                 │
│  Combines both approaches                                           │
│  Query: "notes schema"                                              │
│  Finds: "CREATE TABLE notes..." (exact + semantic)                  │
│  Pros: Best of both worlds                                          │
│  Cons: Slightly more compute                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Flow Diagrams

### 6.1 Save Learning Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                     save_learning() DATA FLOW                              │
└────────────────────────────────────────────────────────────────────────────┘

  LLM decides to call:
  save_learning(
      title="notes table schema",
      learning="CREATE TABLE notes (...)",
      context="Schema for user's notes",
      tags=["schema"]
  )
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    LearningMachine                                  │
│                                                                     │
│   1. Combines title + learning + context into a document           │
│                                                                     │
│   2. Adds metadata (tags, timestamp, user_id)                       │
│                                                                     │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
┌──────────────────────┐       ┌──────────────────────┐
│    OpenAIEmbedder    │       │     contents_db      │
│                      │       │   (pal_contents)     │
│ text-embedding-3-small       │                      │
│                      │       │ Stores the actual    │
│ Converts text to     │       │ text content         │
│ 1536-dim vector      │       │                      │
└──────────┬───────────┘       └──────────────────────┘
           │
           ▼
┌──────────────────────┐
│      PgVector        │
│   (pal_knowledge)    │
│                      │
│ Stores the vector    │
│ embedding for        │
│ semantic search      │
└──────────────────────┘
```

### 6.2 Note Capture Workflow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    NOTE CAPTURE WORKFLOW                                   │
└────────────────────────────────────────────────────────────────────────────┘

  User: "Note: decided to use Postgres"
                     │
                     ▼
         ┌──────────────────────┐
         │ 1. search_learnings  │
         │    ("notes schema")  │
         └──────────┬───────────┘
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
   Schema Found?        Schema NOT Found?
          │                   │
          │                   ▼
          │          ┌─────────────────────┐
          │          │ 2. CREATE TABLE     │
          │          │    notes (...)      │
          │          └──────────┬──────────┘
          │                     │
          │                     ▼
          │          ┌─────────────────────┐
          │          │ 3. save_learning    │
          │          │    (schema only)    │
          │          └──────────┬──────────┘
          │                     │
          └──────────┬──────────┘
                     │
                     ▼
         ┌──────────────────────┐
         │ 4. INSERT INTO notes │
         │    (content, tags)   │
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │ 5. Confirm to user   │
         │    "Saved your note" │
         └──────────────────────┘
```

### 6.3 Learning Lifecycle

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    LEARNING LIFECYCLE                                      │
└────────────────────────────────────────────────────────────────────────────┘

  SESSION 1: User asks to create a notes table
  ─────────────────────────────────────────────

         User: "Create a notes table"
                     │
                     ▼
         ┌──────────────────────┐
         │ 1. LLM runs SQL:     │
         │    CREATE TABLE notes│
         │    (id, content, ...)│
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │ 2. LLM calls:        │
         │    save_learning(    │
         │      title="notes    │
         │        table schema",│
         │      learning="CREATE│
         │        TABLE..."     │
         │    )                 │
         └──────────┬───────────┘
                    │
                    ▼
              [Stored in DB]


  SESSION 2: User asks to add a note (later, different session)
  ───────────────────────────────────────────────────────────────

         User: "Save a note: Use PostgreSQL"
                     │
                     ▼
         ┌──────────────────────┐
         │ 1. LLM calls:        │
         │    search_learnings( │
         │      "notes schema"  │
         │    )                 │
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │ 2. Gets back:        │
         │    "CREATE TABLE     │
         │     notes (id, ...)" │
         │                      │
         │    Now knows table   │
         │    structure!        │
         └──────────┬───────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │ 3. LLM runs SQL:     │
         │    INSERT INTO notes │
         │    (content) VALUES  │
         │    ('Use PostgreSQL')│
         └──────────────────────┘
```

---

## 7. Prompt Engineering Design

### 7.1 Instruction Structure

```
┌─────────────────────────────────────────────────────────────────────┐
│                   SYSTEM PROMPT STRUCTURE                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. IDENTITY & PURPOSE                                              │
│     "You are Pal, a personal agent that learns..."                  │
│                                                                     │
│  2. STORAGE SYSTEMS                                                 │
│     Clear separation of DuckDB vs Learning System                   │
│                                                                     │
│  3. DECISION MATRIX                                                 │
│     | User says X | Store in Y | NOT in Z |                         │
│                                                                     │
│  4. TOOL USAGE GUIDELINES                                           │
│     When to call save_learning with examples                        │
│                                                                     │
│  5. WORKFLOW EXAMPLES                                               │
│     Step-by-step for common operations                              │
│                                                                     │
│  6. AVAILABLE TOOLS                                                 │
│     List of research tools and their purposes                       │
│                                                                     │
│  7. PERSONALITY                                                     │
│     Tone and behavior guidelines                                    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 7.2 Critical Design Decision: Dual Storage

```
┌─────────────────────────────────────────────────────────────────────┐
│           WHY TWO STORAGE SYSTEMS?                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  PROBLEM:                                                           │
│  Without clear separation, the LLM would mix user data              │
│  (notes, bookmarks) with system knowledge (schemas, fixes)          │
│                                                                     │
│  SOLUTION:                                                          │
│  ┌─────────────────────┐    ┌─────────────────────────────┐        │
│  │      DuckDB         │    │     Learning System         │        │
│  │   (User Content)    │    │   (System Knowledge)        │        │
│  ├─────────────────────┤    ├─────────────────────────────┤        │
│  │ "Note: Use Postgres"│    │ Schema: CREATE TABLE notes  │        │
│  │ "Bookmark: url..."  │    │ Fix: Use AUTOINCREMENT      │        │
│  │ "Met Sarah today"   │    │ Research: Event sourcing    │        │
│  └─────────────────────┘    └─────────────────────────────┘        │
│           ↑                              ↑                         │
│           │                              │                         │
│    User can query this            Agent uses this to               │
│    "Show my notes"                remember and improve             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 8. Context Management

```python
# Context Configuration
add_datetime_to_context=True,   # Agent knows current time
add_history_to_context=True,    # Recent messages included
read_chat_history=True,         # Load from database
num_history_runs=5,             # Last 5 conversation runs
```

### 8.1 Context Window Composition

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CONTEXT WINDOW LAYOUT                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    SYSTEM PROMPT                             │   │
│  │              (instructions variable)                         │   │
│  │                    ~2000 tokens                              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    DATETIME CONTEXT                          │   │
│  │    "Current time: 2026-01-30 10:30:00 PST"                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  CHAT HISTORY (5 runs)                       │   │
│  │    [Previous conversation 1]                                 │   │
│  │    [Previous conversation 2]                                 │   │
│  │    ...                                                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                   USER MESSAGE                               │   │
│  │         "Save a note: Use PostgreSQL"                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 9. Environment Variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `OPENAI_API_KEY` | Yes | - | LLM and embeddings |
| `EXA_API_KEY` | No | "" | Research tools (optional) |
| `DATA_DIR` | No | "." | DuckDB storage location |
| `DB_HOST` | No | localhost | PostgreSQL host |
| `DB_PORT` | No | 5432 | PostgreSQL port |
| `DB_USER` | No | - | PostgreSQL user |
| `DB_PASS` | No | - | PostgreSQL password |
| `DB_DATABASE` | No | - | PostgreSQL database |

---

## 10. File Structure

```
agents/
└── pal.py
    ├── Imports (lines 1-32)
    ├── Setup & Configuration (lines 34-64)
    │   ├── Database connection
    │   ├── Data directory setup
    │   ├── MCP URL construction
    │   └── Knowledge base initialization
    ├── Instructions (lines 66-165)
    │   └── System prompt with guidelines
    └── Agent Creation (lines 167-198)
        └── Agent instantiation with all config
```

---

## 11. Deployment

### 11.1 Docker Configuration

| Aspect | Specification |
|--------|---------------|
| Base Image | Python 3.11+ |
| Port | 8000 (via AgentOS) |
| Volumes | `/data` for DuckDB persistence |
| Database | PostgreSQL with pgvector extension |
| Secrets | Environment variables for API keys |

### 11.2 Railway Deployment

```json
{
  "build": {
    "builder": "DOCKERFILE"
  },
  "deploy": {
    "startCommand": "python -m app.main",
    "restartPolicyType": "ON_FAILURE"
  }
}
```

---

## 12. Testing Strategy

### 12.1 Test Commands

```bash
# Unit test the agent
python -m agents.pal

# Expected output: Agent responds to "Tell me about yourself"
```

### 12.2 Test Matrix

| Test Type | What to Test | Expected Result |
|-----------|--------------|-----------------|
| Smoke Test | Agent responds to basic query | Response received |
| Integration | DuckDB operations work | Table created, data inserted |
| Learning | save_learning persists data | Data retrievable via search |
| Research | Exa tools return results | Valid search results |
| History | Context maintained across runs | Previous context referenced |

### 12.3 Test Scenarios

| Scenario | Input | Expected Behavior |
|----------|-------|-------------------|
| Create note | "Note: Use Postgres" | Creates table if needed, inserts note |
| Save bookmark | "Bookmark https://..." | Stores URL with metadata |
| Research | "Research event sourcing" | Returns web search results |
| Schema recall | (After creating table) "Add another note" | Uses existing schema without CREATE |
| Error learning | (After fixing an error) | Saves error pattern to learnings |

---

## 13. API Reference

### 13.1 Agent Tools Summary

| Category | Tool | Description |
|----------|------|-------------|
| **Research** | `web_search_exa` | General web search |
| | `company_research_exa` | Company information |
| | `people_search_exa` | People lookup |
| | `get_code_context_exa` | Code/docs search |
| | `crawling_exa` | URL content extraction |
| **Data** | `run_query` | Execute DuckDB SQL |
| | `describe_table` | Get table schema |
| | `show_tables` | List all tables |
| **Learning** | `save_learning` | Store knowledge |
| | `search_learnings` | Query knowledge |
| | `update_user_profile` | Update user facts |
| | `get_user_profile` | Retrieve user facts |
| | `add_user_memory` | Store observation |
| | `search_user_memory` | Query observations |

---

## 14. Monitoring & Observability

### 14.1 Key Metrics

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| Response Time | Time to generate response | > 5 seconds |
| Error Rate | Failed requests / total | > 5% |
| Learning Saves | save_learning calls / hour | < 1 (may indicate issue) |
| Knowledge Size | Total documents in vector DB | > 10,000 (may need cleanup) |

### 14.2 Logging

```python
# Recommended logging points
- Agent initialization
- Tool calls (input/output)
- Learning saves/searches
- Error occurrences
- Session start/end
```

---

## 15. Security Considerations

| Concern | Mitigation |
|---------|------------|
| API Key Exposure | Environment variables, not in code |
| SQL Injection | DuckDB parameterized queries |
| Data Isolation | Per-user databases (if multi-tenant) |
| PII in Learnings | User controls what gets saved |
| Rate Limiting | Implement at AgentOS level |

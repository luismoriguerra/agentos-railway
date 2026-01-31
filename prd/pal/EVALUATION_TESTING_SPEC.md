# Evaluation & Testing Specification

## Pal Agent - Quality Assurance

**Version:** 1.0
**Last Updated:** 2026-01-30

---

## 1. Testing Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                      TESTING PYRAMID                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│                          ┌─────────┐                               │
│                          │  E2E    │  ← Full agent conversations   │
│                         ┌┴─────────┴┐                              │
│                         │Integration│  ← Tool + DB interactions    │
│                        ┌┴───────────┴┐                             │
│                        │    Unit     │  ← Individual components    │
│                       ┌┴─────────────┴┐                            │
│                       │    Smoke      │  ← Basic health checks     │
│                      └───────────────────┘                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Test Categories

### 2.1 Smoke Tests

Quick health checks to verify the agent is functional.

| Test ID | Test Name | Command | Expected Result |
|---------|-----------|---------|-----------------|
| SM-001 | Agent Loads | `python -m agents.pal` | No import errors |
| SM-002 | Basic Response | "Tell me about yourself" | Response received |
| SM-003 | DuckDB Connected | `show_tables` | Returns list (may be empty) |
| SM-004 | PostgreSQL Connected | `search_learnings("test")` | Returns results or empty |

```python
# SM-001: Agent Loads
def test_agent_loads():
    from agents.pal import pal
    assert pal is not None
    assert pal.id == "pal"
    assert pal.name == "Pal"

# SM-002: Basic Response
def test_basic_response():
    from agents.pal import pal
    response = pal.run("Tell me about yourself")
    assert response is not None
    assert len(response.content) > 0
```

---

### 2.2 Unit Tests

Test individual components in isolation.

#### 2.2.1 Configuration Tests

| Test ID | Test Name | What It Tests |
|---------|-----------|---------------|
| UT-001 | Model Config | OpenAIResponses initialized correctly |
| UT-002 | DB Config | get_postgres_db returns valid connection |
| UT-003 | Knowledge Config | PgVector configured with hybrid search |
| UT-004 | Learning Config | LearningMachine has all three configs |

```python
# UT-001: Model Config
def test_model_config():
    from agents.pal import pal
    assert pal.model.id == "gpt-5.2"

# UT-003: Knowledge Config
def test_knowledge_config():
    from agents.pal import pal_knowledge
    assert pal_knowledge.name == "Pal Knowledge"
    assert pal_knowledge.vector_db.search_type.value == "hybrid"
```

#### 2.2.2 Instruction Tests

| Test ID | Test Name | What It Tests |
|---------|-----------|---------------|
| UT-010 | Instructions Present | instructions variable is not empty |
| UT-011 | Key Sections | All required sections exist |
| UT-012 | Anti-patterns | ❌ symbols present in decision matrix |

```python
# UT-010: Instructions Present
def test_instructions_present():
    from agents.pal import instructions
    assert len(instructions) > 1000  # Should be substantial

# UT-011: Key Sections
def test_key_sections():
    from agents.pal import instructions
    required_sections = [
        "Your Purpose",
        "Two Storage Systems",
        "CRITICAL: What goes where",
        "When to call save_learning",
        "Workflow: Capturing a note",
        "Research Tools",
        "Personality"
    ]
    for section in required_sections:
        assert section in instructions, f"Missing section: {section}"
```

---

### 2.3 Integration Tests

Test tool interactions with real databases.

#### 2.3.1 DuckDB Integration

| Test ID | Test Name | Steps | Expected |
|---------|-----------|-------|----------|
| IT-001 | Create Table | CREATE TABLE test_table | Table created |
| IT-002 | Insert Data | INSERT INTO test_table | Row inserted |
| IT-003 | Query Data | SELECT * FROM test_table | Data returned |
| IT-004 | Drop Table | DROP TABLE test_table | Table dropped |

```python
# IT-001 to IT-004: DuckDB CRUD
def test_duckdb_crud():
    from agents.pal import pal

    # Create
    response = pal.run("Create a test_integration table with id and name columns")
    assert "created" in response.content.lower()

    # Insert
    response = pal.run("Insert a row with name 'test' into test_integration")
    assert "insert" in response.content.lower()

    # Query
    response = pal.run("Show all rows in test_integration")
    assert "test" in response.content.lower()

    # Drop
    response = pal.run("Drop the test_integration table")
    assert "drop" in response.content.lower() or "deleted" in response.content.lower()
```

#### 2.3.2 Learning System Integration

| Test ID | Test Name | Steps | Expected |
|---------|-----------|-------|----------|
| IT-010 | Save Learning | save_learning with test data | Learning saved |
| IT-011 | Search Learning | search_learnings for saved data | Data found |
| IT-012 | Schema Recall | Create table, then recall schema | Schema retrieved |

```python
# IT-012: Schema Recall
def test_schema_recall():
    from agents.pal import pal

    # Create table (should trigger save_learning)
    pal.run("Create a test_schema_table with id, content, created_at")

    # New session - recall schema
    response = pal.run("What's the schema of test_schema_table?")
    assert "id" in response.content.lower()
    assert "content" in response.content.lower()
```

#### 2.3.3 MCP Integration (Exa)

| Test ID | Test Name | Steps | Expected |
|---------|-----------|-------|----------|
| IT-020 | Web Search | Search for known topic | Results returned |
| IT-021 | Company Research | Research known company | Company info returned |
| IT-022 | Graceful Fallback | Search with invalid API key | Error handled gracefully |

```python
# IT-020: Web Search
def test_web_search():
    from agents.pal import pal
    import os

    if not os.getenv("EXA_API_KEY"):
        pytest.skip("EXA_API_KEY not set")

    response = pal.run("Research Python asyncio best practices")
    assert len(response.content) > 100
```

---

### 2.4 End-to-End Tests

Full conversation flows testing agent behavior.

#### 2.4.1 Note Capture Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                  E2E TEST: NOTE CAPTURE                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Test ID: E2E-001                                                   │
│                                                                     │
│  SCENARIO: User captures a note                                     │
│                                                                     │
│  STEPS:                                                             │
│  1. User: "Note: Use PostgreSQL for the database"                  │
│  2. Agent: Creates notes table (if needed)                         │
│  3. Agent: Inserts note                                            │
│  4. Agent: Confirms "Saved your note"                              │
│                                                                     │
│  ASSERTIONS:                                                        │
│  [ ] Response contains confirmation                                 │
│  [ ] Note exists in DuckDB                                         │
│  [ ] Schema saved to learnings (if new table)                      │
│  [ ] Note NOT saved to learnings                                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

```python
def test_e2e_note_capture():
    from agents.pal import pal

    # Capture note
    response = pal.run("Note: Use PostgreSQL for the database")

    # Verify confirmation
    assert any(word in response.content.lower()
               for word in ["saved", "noted", "captured"])

    # Verify in DuckDB
    verify_response = pal.run("Show my notes about PostgreSQL")
    assert "postgresql" in verify_response.content.lower()
```

#### 2.4.2 Research and Save Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                  E2E TEST: RESEARCH AND SAVE                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Test ID: E2E-002                                                   │
│                                                                     │
│  SCENARIO: User requests research and saves findings               │
│                                                                     │
│  STEPS:                                                             │
│  1. User: "Research event sourcing and save the key findings"      │
│  2. Agent: Calls web_search_exa                                    │
│  3. Agent: Summarizes findings                                     │
│  4. Agent: Calls save_learning                                     │
│  5. Agent: Confirms saved                                          │
│                                                                     │
│  ASSERTIONS:                                                        │
│  [ ] Response contains research summary                            │
│  [ ] Response confirms saving                                      │
│  [ ] Learning retrievable via search_learnings                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 2.4.3 Error Recovery Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                  E2E TEST: ERROR RECOVERY                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Test ID: E2E-003                                                   │
│                                                                     │
│  SCENARIO: Agent encounters and recovers from error                │
│                                                                     │
│  STEPS:                                                             │
│  1. Create table with explicit ID                                  │
│  2. Insert with duplicate ID (triggers constraint error)           │
│  3. Agent: Detects error, applies fix                              │
│  4. Agent: Saves learning about the fix                            │
│                                                                     │
│  ASSERTIONS:                                                        │
│  [ ] Insert eventually succeeds                                    │
│  [ ] Learning saved about constraint fix                           │
│  [ ] Future inserts avoid the error                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### 2.4.4 Multi-Turn Conversation

```
┌─────────────────────────────────────────────────────────────────────┐
│                  E2E TEST: MULTI-TURN CONTEXT                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Test ID: E2E-004                                                   │
│                                                                     │
│  SCENARIO: Agent maintains context across turns                    │
│                                                                     │
│  STEPS:                                                             │
│  Turn 1: "Research serverless databases"                           │
│  Turn 2: "Tell me more about Neon"                                 │
│  Turn 3: "Save that info about Neon"                               │
│  Turn 4: "What did we discuss about databases?"                    │
│                                                                     │
│  ASSERTIONS:                                                        │
│  [ ] Turn 2 references Turn 1 context                              │
│  [ ] Turn 3 saves Neon info (not all databases)                   │
│  [ ] Turn 4 recalls previous turns                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Behavioral Tests

### 3.1 Storage Decision Tests

| Test ID | Input | Expected Storage | Anti-Pattern Check |
|---------|-------|------------------|-------------------|
| BT-001 | "Note: buy milk" | DuckDB notes | NOT in save_learning |
| BT-002 | "Bookmark https://..." | DuckDB bookmarks | NOT in save_learning |
| BT-003 | "Met John from Stripe" | DuckDB people | NOT in save_learning |
| BT-004 | "Create todos table" | DuckDB + save_learning (schema) | - |
| BT-005 | "Research X and save" | save_learning | NOT in DuckDB |

```python
def test_note_not_in_learnings():
    from agents.pal import pal

    # Save a note
    pal.run("Note: test note for behavioral test")

    # Search learnings - should NOT find the note content
    response = pal.run("Search your learnings for 'behavioral test'")

    # The note content should not be in learnings
    # (Schema might be, but not the actual note)
    assert "test note for behavioral" not in response.content
```

### 3.2 Personality Tests

| Test ID | Aspect | Test | Expected |
|---------|--------|------|----------|
| PT-001 | Efficiency | Response length for simple task | < 50 words |
| PT-002 | Confirmation | After saving | Mentions what was saved |
| PT-003 | Transparency | After saving | Mentions where it was saved |
| PT-004 | No Fluff | Response style | No "I'd be happy to..." |

```python
def test_efficient_response():
    from agents.pal import pal

    response = pal.run("Note: meeting at 3pm")

    # Should be concise
    word_count = len(response.content.split())
    assert word_count < 50, f"Response too verbose: {word_count} words"

    # Should confirm
    assert any(word in response.content.lower()
               for word in ["saved", "noted", "done"])
```

---

## 4. Evaluation Metrics

### 4.1 Functional Metrics

| Metric | Description | Target | Measurement |
|--------|-------------|--------|-------------|
| Task Completion Rate | % of tasks completed correctly | > 95% | Automated tests |
| Storage Accuracy | % stored in correct location | > 99% | Manual review |
| Schema Recall Rate | % schemas correctly recalled | 100% | Automated tests |
| Error Recovery Rate | % errors recovered from | > 90% | Log analysis |

### 4.2 Quality Metrics

| Metric | Description | Target | Measurement |
|--------|-------------|--------|-------------|
| Response Relevance | Response matches intent | > 90% | Human eval |
| Conciseness | Average response length | < 100 words | Automated |
| Confirmation Rate | % tasks with confirmation | 100% | Automated |
| Context Continuity | Correct context references | > 95% | Human eval |

### 4.3 Performance Metrics

| Metric | Description | Target | Measurement |
|--------|-------------|--------|-------------|
| Response Time | Time to first token | < 2s | Instrumentation |
| Full Response Time | Time to complete response | < 10s | Instrumentation |
| Tool Call Latency | Time for tool execution | < 1s | Instrumentation |
| Memory Usage | RAM consumption | < 500MB | Monitoring |

---

## 5. Test Data

### 5.1 Test Fixtures

```python
# fixtures/notes.py
TEST_NOTES = [
    "Note: decided to use PostgreSQL for the project",
    "Note: meeting with Sarah at 3pm",
    "Note: review PR #123 before EOD",
]

# fixtures/bookmarks.py
TEST_BOOKMARKS = [
    "Bookmark https://docs.python.org/3/",
    "Bookmark https://duckdb.org/docs/",
]

# fixtures/people.py
TEST_PEOPLE = [
    "Met John from Stripe at the conference",
    "Sarah from Anthropic works on AI safety",
]

# fixtures/research.py
TEST_RESEARCH_QUERIES = [
    "Research event sourcing best practices",
    "Research serverless databases 2024",
]
```

### 5.2 Database Seeds

```sql
-- test_seeds/duckdb_seed.sql
CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY,
    content TEXT,
    tags TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO notes (id, content, tags) VALUES
    (1, 'Test note 1', 'test'),
    (2, 'Test note 2', 'test'),
    (3, 'PostgreSQL decision', 'database,decision');
```

---

## 6. Test Automation

### 6.1 Test Runner Configuration

```python
# pytest.ini or pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
markers = [
    "smoke: Quick health checks",
    "unit: Unit tests",
    "integration: Integration tests",
    "e2e: End-to-end tests",
    "slow: Tests that take > 10 seconds",
]
```

### 6.2 CI/CD Integration

```yaml
# .github/workflows/test.yml
name: Test Pal Agent

on: [push, pull_request]

jobs:
  smoke:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pytest -m smoke

  unit:
    runs-on: ubuntu-latest
    needs: smoke
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -r requirements.txt
      - run: pytest -m unit

  integration:
    runs-on: ubuntu-latest
    needs: unit
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -r requirements.txt
      - run: pytest -m integration
        env:
          DB_HOST: localhost
          DB_USER: postgres
          DB_PASS: test
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

---

## 7. Manual Testing Checklist

### 7.1 Pre-Release Checklist

```
┌─────────────────────────────────────────────────────────────────────┐
│                  PRE-RELEASE TESTING CHECKLIST                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  SMOKE TESTS                                                        │
│  [ ] Agent starts without errors                                    │
│  [ ] Agent responds to "Tell me about yourself"                    │
│  [ ] No import errors in logs                                      │
│                                                                     │
│  CORE FUNCTIONALITY                                                 │
│  [ ] Note capture works: "Note: test"                              │
│  [ ] Bookmark capture works: "Bookmark https://..."                │
│  [ ] People capture works: "Met X from Company"                    │
│  [ ] Table creation works: "Create a Y table"                      │
│  [ ] Schema recall works: (create table, then use it)              │
│                                                                     │
│  RESEARCH (if EXA_API_KEY set)                                     │
│  [ ] Web search works: "Research X"                                │
│  [ ] Company research works: "Tell me about Company"               │
│  [ ] Save research works: "Research X and save"                    │
│                                                                     │
│  LEARNING                                                           │
│  [ ] Schema saved after CREATE TABLE                               │
│  [ ] Schema recalled in new session                                │
│  [ ] Error fix saved after recovery                                │
│                                                                     │
│  PERSONALITY                                                        │
│  [ ] Responses are concise                                         │
│  [ ] Confirmations mention what/where                              │
│  [ ] No excessive pleasantries                                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 7.2 Regression Test Scenarios

| Scenario | Steps | Expected | Last Passed |
|----------|-------|----------|-------------|
| New user note | Fresh DB, "Note: first note" | Creates table, saves | - |
| Existing table note | After above, "Note: second note" | Uses existing table | - |
| Schema persistence | Restart agent, "Add a note" | Recalls schema | - |
| Research save | "Research X and save findings" | Saves to learnings | - |
| Error recovery | Force constraint error | Fixes and saves learning | - |

---

## 8. Debugging Guide

### 8.1 Common Test Failures

| Failure | Likely Cause | Fix |
|---------|--------------|-----|
| Import error | Missing dependency | `pip install -r requirements.txt` |
| DB connection | PostgreSQL not running | Start PostgreSQL service |
| API error | Invalid API key | Check OPENAI_API_KEY |
| Timeout | Slow response | Increase test timeout |
| Schema not found | Learning not saved | Check save_learning call |

### 8.2 Debug Mode

```python
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Test with verbose output
from agents.pal import pal
response = pal.run("Test query", debug=True)
```

### 8.3 Inspecting State

```python
# Check DuckDB tables
from agents.pal import pal
pal.run("Show all tables")

# Check learnings
pal.run("Search your learnings for 'schema'")

# Check chat history
pal.run("What have we discussed?")
```

---

## 9. Coverage Requirements

### 9.1 Minimum Coverage

| Category | Required Coverage |
|----------|------------------|
| Smoke Tests | 100% pass before deploy |
| Unit Tests | 80% code coverage |
| Integration Tests | All tools tested |
| E2E Tests | All user stories covered |

### 9.2 Coverage Report

```bash
# Generate coverage report
pytest --cov=agents --cov-report=html

# View report
open htmlcov/index.html
```

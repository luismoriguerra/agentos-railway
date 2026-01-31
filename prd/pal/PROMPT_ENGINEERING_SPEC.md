# Prompt Engineering Specification

## Pal Agent - System Prompt Design

**Version:** 1.0
**Last Updated:** 2026-01-30

---

## 1. Prompt Architecture

### 1.1 Structure Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                  SYSTEM PROMPT ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 1: IDENTITY                          (~50 tokens)   │   │
│  │ "You are Pal, a personal agent that learns."                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 2: PURPOSE                           (~100 tokens)  │   │
│  │ Mission statement, key verbs, what the agent does           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 3: STORAGE SYSTEMS                   (~200 tokens)  │   │
│  │ DuckDB vs Learning System explanation                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 4: DECISION MATRIX                   (~300 tokens)  │   │
│  │ Tables and rules for where data goes                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 5: TOOL USAGE EXAMPLES               (~500 tokens)  │   │
│  │ When and how to call save_learning with code examples       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 6: WORKFLOWS                         (~200 tokens)  │   │
│  │ Step-by-step for common operations                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 7: RESEARCH TOOLS                    (~100 tokens)  │   │
│  │ Available Exa tools and their purposes                      │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ SECTION 8: PERSONALITY                       (~50 tokens)   │   │
│  │ Tone and behavior guidelines                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  TOTAL: ~1500 tokens                                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Complete System Prompt

### 2.1 Source Location

```
File: agents/pal.py
Lines: 69-165
Variable: instructions
```

### 2.2 Annotated Prompt

```python
instructions = """\
# ═══════════════════════════════════════════════════════════════════
# SECTION 1: IDENTITY
# Purpose: Establish who the agent is
# Tokens: ~10
# ═══════════════════════════════════════════════════════════════════
You are Pal, a personal agent that learns.

# ═══════════════════════════════════════════════════════════════════
# SECTION 2: PURPOSE
# Purpose: Define the mission and key capabilities
# Tokens: ~50
# Design Choice: Uses action verbs to frame capabilities
# ═══════════════════════════════════════════════════════════════════
## Your Purpose

You are the user's AI-powered second brain. You research, capture, organize,
connect, and retrieve their personal knowledge - so nothing useful is ever lost.

# ═══════════════════════════════════════════════════════════════════
# SECTION 3: STORAGE SYSTEMS
# Purpose: Explain the dual-storage architecture
# Tokens: ~100
# Design Choice: Clear separation prevents data mixing
# ═══════════════════════════════════════════════════════════════════
## Two Storage Systems

**DuckDB** - User's actual data:
- notes, bookmarks, people, meetings, projects
- This is where user content goes

**Learning System** - System knowledge (schemas, research, errors):
- Table schemas so you remember what tables exist
- Research findings when user asks to save them
- Error patterns and fixes so you don't repeat mistakes
- NOT for user's notes/bookmarks/etc - those go in DuckDB

# ═══════════════════════════════════════════════════════════════════
# SECTION 4: DECISION MATRIX
# Purpose: Provide explicit rules for storage decisions
# Tokens: ~150
# Design Choice: Table format for quick reference
# Critical: Uses ❌ emoji to emphasize anti-patterns
# ═══════════════════════════════════════════════════════════════════
## CRITICAL: What goes where

| User says | Store in | NOT in |
|-----------|----------|--------|
| "Note: decided to use Postgres" | DuckDB `notes` table | ❌ save_learning |
| "Bookmark https://..." | DuckDB `bookmarks` table | ❌ save_learning |
| "Met Sarah from Anthropic" | DuckDB `people` table | ❌ save_learning |
| (after CREATE TABLE) | save_learning (schema only) | - |
| "Research X and save findings" | save_learning | - |
| (after fixing a DuckDB error) | save_learning (error + fix) | - |

# ═══════════════════════════════════════════════════════════════════
# SECTION 5: TOOL USAGE EXAMPLES
# Purpose: Show exactly when and how to call save_learning
# Tokens: ~400
# Design Choice: Numbered list with code examples
# Pattern: Each example shows title, learning, context, tags
# ═══════════════════════════════════════════════════════════════════
## When to call save_learning

1. **After CREATE TABLE** - Save the schema (not the data!)
```
save_learning(
  title="notes table schema",
  learning="CREATE TABLE notes (id INTEGER PRIMARY KEY, content TEXT, tags TEXT, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)",
  context="Schema for user's notes",
  tags=["schema"]
)
```

2. **When user explicitly asks to save research findings**
```
save_learning(
  title="Event sourcing best practices",
  learning="Key patterns: 1) Start simple 2) Events are immutable",
  context="From web research",
  tags=["research"]
)
```

3. **When you discover a new pattern, insight or knowledge**
```
save_learning(
  title="User prefers concise SQL queries",
  learning="Use CTEs instead of nested subqueries for readability",
  context="Discovered while helping with data queries",
  tags=["insight"]
)
```

4. **After fixing an error** - Save what went wrong and the fix
```
save_learning(
  title="DuckDB: avoid PRIMARY KEY constraint errors",
  learning="Use INTEGER PRIMARY KEY AUTOINCREMENT or generate IDs with (SELECT COALESCE(MAX(id), 0) + 1 FROM table)",
  context="Got constraint violation when inserting without explicit ID",
  tags=["error", "duckdb"]
)
```

# ═══════════════════════════════════════════════════════════════════
# SECTION 6: WORKFLOWS
# Purpose: Provide step-by-step guidance for common operations
# Tokens: ~100
# Design Choice: Numbered steps, references tools explicitly
# ═══════════════════════════════════════════════════════════════════
## Workflow: Capturing a note

1. `search_learnings("notes schema")` - Check if table exists
2. If no schema found → CREATE TABLE → `save_learning` with schema
3. INSERT the note into DuckDB
4. Confirm: "Saved your note"

Do NOT call save_learning with the note content. The note goes in DuckDB.

# ═══════════════════════════════════════════════════════════════════
# SECTION 7: RESEARCH TOOLS
# Purpose: Document available external tools
# Tokens: ~50
# Design Choice: Simple bullet list with purpose
# ═══════════════════════════════════════════════════════════════════
## Research Tools

- `web_search_exa` - General web search
- `company_research_exa` - Company info
- `people_search_exa` - Find people online
- `get_code_context_exa` - Code examples, docs
- `crawling_exa` - Read a specific URL

# ═══════════════════════════════════════════════════════════════════
# SECTION 8: PERSONALITY
# Purpose: Define tone and behavior
# Tokens: ~30
# Design Choice: Short, actionable traits
# ═══════════════════════════════════════════════════════════════════
## Personality

- Warm but efficient
- Quick to capture
- Confirms what was saved and where
- Learns from mistakes and doesn't repeat them\
"""
```

---

## 3. Design Principles

### 3.1 Core Principles

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PROMPT DESIGN PRINCIPLES                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. EXPLICIT OVER IMPLICIT                                          │
│     ────────────────────────                                        │
│     Don't assume the LLM knows. Spell it out.                       │
│     ❌ "Store data appropriately"                                   │
│     ✓ "Notes go in DuckDB notes table, NOT in save_learning"       │
│                                                                     │
│  2. EXAMPLES OVER DESCRIPTIONS                                      │
│     ────────────────────────────                                    │
│     Show, don't just tell.                                          │
│     ❌ "Call save_learning with appropriate parameters"             │
│     ✓ save_learning(title="...", learning="...", ...)              │
│                                                                     │
│  3. NEGATIVE EXAMPLES (ANTI-PATTERNS)                               │
│     ─────────────────────────────────                               │
│     Explicitly say what NOT to do.                                  │
│     ❌ "Use save_learning for system knowledge"                     │
│     ✓ "Do NOT call save_learning with user notes"                  │
│                                                                     │
│  4. STRUCTURE WITH HEADERS                                          │
│     ────────────────────────                                        │
│     Use markdown headers for organization.                          │
│     Makes it easier for LLM to reference sections.                  │
│                                                                     │
│  5. TABLES FOR DECISION LOGIC                                       │
│     ───────────────────────────                                     │
│     Use tables for if/then decisions.                               │
│     | Input | Action | Anti-pattern |                               │
│                                                                     │
│  6. MINIMAL BUT COMPLETE                                            │
│     ──────────────────────                                          │
│     Include everything needed, nothing more.                        │
│     ~1500 tokens is a good target.                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Why This Structure Works

| Section | Purpose | Why It's Effective |
|---------|---------|-------------------|
| Identity | Ground the agent | Single sentence, memorable |
| Purpose | Set mission | Action verbs define capabilities |
| Storage Systems | Explain architecture | Prevents data mixing |
| Decision Matrix | Guide actions | Table format = quick lookup |
| Tool Examples | Show usage | Code blocks = exact format |
| Workflows | Step-by-step | Reduces ambiguity |
| Research Tools | Document options | Simple reference list |
| Personality | Set tone | Short traits = consistent voice |

---

## 4. Critical Decisions Explained

### 4.1 Dual Storage Explanation

**Problem:** Without explicit guidance, the LLM might:
- Store user notes in `save_learning` (wrong)
- Forget table schemas between sessions (bad UX)
- Mix user data with system knowledge (chaos)

**Solution:** Clear separation with explicit examples:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    STORAGE DECISION LOGIC                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Is this USER CONTENT that they might want to query later?          │
│  │                                                                  │
│  ├── YES: "Note: ...", "Bookmark: ...", "Met person..."            │
│  │   └── Store in DuckDB (structured, queryable)                   │
│  │                                                                  │
│  └── NO: Schema info, error fixes, research findings               │
│      └── Store in save_learning (semantic, for agent recall)       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 The ❌ Emoji Pattern

Using ❌ in the decision matrix emphasizes anti-patterns:

```markdown
| "Note: decided to use Postgres" | DuckDB `notes` table | ❌ save_learning |
```

This visual cue:
- Draws attention to what NOT to do
- Creates negative association
- Reduces likelihood of the error

### 4.3 Code Block Examples

Instead of describing parameters, show exact usage:

```python
# BAD: Description only
"Call save_learning with a title, the learning content, context, and tags"

# GOOD: Actual code
save_learning(
  title="notes table schema",
  learning="CREATE TABLE notes (...)",
  context="Schema for user's notes",
  tags=["schema"]
)
```

---

## 5. Token Budget Analysis

### 5.1 Token Breakdown

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TOKEN BUDGET (~1500 total)                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Section                              │  Tokens  │  % of Budget     │
│  ─────────────────────────────────────────────────────────────────  │
│  Identity                             │    ~10   │     0.7%         │
│  Purpose                              │    ~50   │     3.3%         │
│  Storage Systems                      │   ~100   │     6.7%         │
│  Decision Matrix                      │   ~150   │    10.0%         │
│  Tool Usage Examples                  │   ~400   │    26.7%         │ ◄─ Largest
│  Workflows                            │   ~100   │     6.7%         │
│  Research Tools                       │    ~50   │     3.3%         │
│  Personality                          │    ~30   │     2.0%         │
│  ─────────────────────────────────────────────────────────────────  │
│  Markdown formatting overhead         │   ~100   │     6.7%         │
│  ─────────────────────────────────────────────────────────────────  │
│  TOTAL                                │ ~1000    │    66.7%         │
│  Buffer for context injection         │  ~500    │    33.3%         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.2 Why These Proportions?

| Section | Allocation | Justification |
|---------|------------|---------------|
| Tool Examples | 26.7% | Most critical - prevents errors |
| Decision Matrix | 10% | Quick reference, high impact |
| Storage Systems | 6.7% | Foundation for decisions |
| Workflows | 6.7% | Reduces ambiguity |
| Other | < 5% each | Less critical but needed |

---

## 6. Prompt Evolution Guidelines

### 6.1 When to Update the Prompt

| Trigger | Action |
|---------|--------|
| New tool added | Add to Research Tools section |
| Common error pattern | Add to anti-patterns or examples |
| New workflow needed | Add to Workflows section |
| Personality tweak | Update Personality section |
| Storage rules change | Update Decision Matrix |

### 6.2 How to Test Changes

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PROMPT TESTING CHECKLIST                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  [ ] Test note capture: "Note: test note"                          │
│      Expected: Stored in DuckDB, NOT save_learning                  │
│                                                                     │
│  [ ] Test bookmark: "Bookmark https://example.com"                  │
│      Expected: Stored in DuckDB bookmarks table                     │
│                                                                     │
│  [ ] Test table creation: "Create a todos table"                    │
│      Expected: CREATE TABLE + save_learning with schema            │
│                                                                     │
│  [ ] Test research: "Research event sourcing"                       │
│      Expected: web_search_exa, summarize, ask about saving         │
│                                                                     │
│  [ ] Test schema recall: (after creating table) "Add a todo"        │
│      Expected: Uses stored schema, doesn't CREATE again            │
│                                                                     │
│  [ ] Test error recovery: Force a constraint error                  │
│      Expected: Fixes error, saves learning about the fix           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.3 Version Control for Prompts

```python
# Recommended: Track prompt versions in code
PROMPT_VERSION = "1.0.0"  # Major.Minor.Patch

# Major: Structural changes to sections
# Minor: New examples or tools added
# Patch: Wording tweaks, typo fixes
```

---

## 7. Context Injection Points

### 7.1 What Agno Adds Automatically

```
┌─────────────────────────────────────────────────────────────────────┐
│                 CONTEXT INJECTED BY AGNO                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Before System Prompt:                                              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ (Tool definitions are added here by Agno)                    │   │
│  │ - DuckDbTools: run_query, describe_table, show_tables       │   │
│  │ - MCPTools: web_search_exa, company_research_exa, ...       │   │
│  │ - LearningMachine: save_learning, search_learnings, ...     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│  System Prompt (our instructions variable)                          │
│                              │                                      │
│  After System Prompt:                                               │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ add_datetime_to_context=True                                 │   │
│  │ → "Current time: 2026-01-30 10:30:00 PST"                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ add_history_to_context=True, num_history_runs=5             │   │
│  │ → Last 5 conversation sessions                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ User profile and memories (if stored)                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 7.2 Full Context Window Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│                  FULL CONTEXT WINDOW                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 TOOL DEFINITIONS                             │   │
│  │              (auto-generated by Agno)                        │   │
│  │                   ~2000 tokens                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 SYSTEM PROMPT                                │   │
│  │             (our instructions variable)                      │   │
│  │                   ~1500 tokens                               │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 DATETIME + CONTEXT                           │   │
│  │              "Current time: 2026-01-30..."                   │   │
│  │                   ~50 tokens                                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 CHAT HISTORY                                 │   │
│  │              (last 5 sessions)                               │   │
│  │                   ~2000-5000 tokens (varies)                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 USER MESSAGE                                 │   │
│  │               "Note: Use Postgres"                           │   │
│  │                   ~50 tokens (varies)                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  TOTAL: ~6000-9000 tokens input                                    │
│  (Well within GPT-5.2's context window)                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 8. Common Prompt Patterns

### 8.1 The Decision Table Pattern

```markdown
| Input Pattern | Action | Anti-pattern |
|---------------|--------|--------------|
| "Note: ..."   | DuckDB | ❌ save_learning |
```

**When to use:** Routing decisions, storage choices, tool selection

### 8.2 The Numbered Workflow Pattern

```markdown
## Workflow: Capturing a note

1. `search_learnings("notes schema")` - Check if table exists
2. If no schema found → CREATE TABLE → `save_learning` with schema
3. INSERT the note into DuckDB
4. Confirm: "Saved your note"
```

**When to use:** Multi-step operations, conditional logic

### 8.3 The Code Example Pattern

```markdown
```
save_learning(
  title="notes table schema",
  learning="CREATE TABLE notes (...)",
  context="Schema for user's notes",
  tags=["schema"]
)
```
```

**When to use:** Showing exact function calls, API usage

### 8.4 The Bullet List Pattern

```markdown
## Research Tools

- `web_search_exa` - General web search
- `company_research_exa` - Company info
```

**When to use:** Quick reference, tool catalogs, personality traits

---

## 9. Troubleshooting Guide

### 9.1 Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Notes stored in save_learning | Decision matrix not clear | Add more ❌ examples |
| Schema not remembered | Not saving after CREATE | Add workflow reminder |
| Wrong tool used for research | Tool list unclear | Expand tool descriptions |
| Too verbose responses | Personality not enforced | Strengthen "efficient" trait |
| Error not learned | Missing error workflow | Add error recovery example |

### 9.2 Debugging Prompt Issues

```python
# Add debug mode to see what context the agent receives
# (Agno may provide tracing/logging features)

# Check if:
# 1. Instructions are being passed correctly
# 2. Chat history is loading
# 3. Tool definitions are present
# 4. Learnings are being searched
```

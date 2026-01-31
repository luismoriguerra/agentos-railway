# Business Specification Document (BRD)

## Pal - Personal Agent that Learns

**Version:** 1.0
**Status:** Implemented
**Product Owner:** [TBD]
**Last Updated:** 2026-01-30

---

## 1. Executive Summary

Pal is an AI-powered personal knowledge assistant designed to function as a user's "second brain." It captures, organizes, connects, and retrieves personal knowledge so that nothing useful is ever lost.

---

## 2. Problem Statement

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PAIN POINTS                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. Information Fragmentation                                       │
│     └── Users store notes in multiple apps, lose track of info     │
│                                                                     │
│  2. No Persistent Memory                                            │
│     └── Traditional chatbots forget context between sessions       │
│                                                                     │
│  3. Manual Organization Overhead                                    │
│     └── Users spend time tagging, categorizing, searching          │
│                                                                     │
│  4. Repeated Research                                               │
│     └── Users re-research topics they've explored before           │
│                                                                     │
│  5. Lost Learnings                                                  │
│     └── Error fixes, insights, patterns are not captured           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Target Users

| User Persona | Description | Primary Use Cases |
|--------------|-------------|-------------------|
| Knowledge Workers | Researchers, analysts, developers | Capture research, track contacts, save bookmarks |
| Entrepreneurs | Founders, business owners | Track meetings, people, project notes |
| Lifelong Learners | Students, self-improvers | Save learnings, organize study notes |

---

## 4. Product Vision

```
┌─────────────────────────────────────────────────────────────────────┐
│                         PRODUCT VISION                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  "An AI assistant that REMEMBERS and LEARNS"                        │
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │
│  │  CAPTURE    │  │  ORGANIZE   │  │   CONNECT   │  │  RETRIEVE  │ │
│  │             │  │             │  │             │  │            │ │
│  │ Notes       │  │ Structured  │  │ Semantic    │  │ Natural    │ │
│  │ Bookmarks   │  │ storage     │  │ links       │  │ language   │ │
│  │ People      │  │ Auto-       │  │ across      │  │ queries    │ │
│  │ Meetings    │  │ categorize  │  │ knowledge   │  │            │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. Functional Requirements

### 5.1 Knowledge Capture

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-001 | Capture free-form notes with natural language | P0 |
| FR-002 | Save bookmarks/URLs with context | P0 |
| FR-003 | Record people/contacts with metadata | P1 |
| FR-004 | Log meetings with participants and notes | P1 |
| FR-005 | Track projects and their status | P2 |

### 5.2 Research Capabilities

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-010 | Web search for general queries | P0 |
| FR-011 | Company research (funding, team, products) | P1 |
| FR-012 | People search (LinkedIn, social profiles) | P1 |
| FR-013 | Code/documentation lookup | P1 |
| FR-014 | URL crawling for content extraction | P1 |

### 5.3 Learning & Memory

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-020 | Remember table schemas after creation | P0 |
| FR-021 | Save research findings when asked | P0 |
| FR-022 | Learn from errors and remember fixes | P0 |
| FR-023 | Discover and save user patterns/preferences | P1 |
| FR-024 | Maintain user profile across sessions | P1 |

### 5.4 Retrieval

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-030 | Natural language queries for stored data | P0 |
| FR-031 | Semantic search across all knowledge | P0 |
| FR-032 | Context-aware responses using history | P0 |

---

## 6. User Stories

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER STORIES                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CAPTURE:                                                           │
│  • As a user, I want to say "Note: decided to use Postgres"         │
│    and have Pal save it automatically                               │
│                                                                     │
│  • As a user, I want to say "Bookmark https://example.com"          │
│    and have Pal save it with context                                │
│                                                                     │
│  • As a user, I want to say "Met Sarah from Anthropic today"        │
│    and have Pal create a contact record                             │
│                                                                     │
│  RESEARCH:                                                          │
│  • As a user, I want to ask "Research event sourcing best           │
│    practices and save the findings" and have Pal do both            │
│                                                                     │
│  • As a user, I want to ask "What do you know about Company X?"     │
│    and get comprehensive company information                        │
│                                                                     │
│  LEARNING:                                                          │
│  • As a user, I want Pal to remember the database schema            │
│    it creates so I don't have to re-explain it                      │
│                                                                     │
│  • As a user, I want Pal to learn from errors so it doesn't         │
│    make the same mistake twice                                      │
│                                                                     │
│  RETRIEVAL:                                                         │
│  • As a user, I want to ask "What notes did I take about            │
│    databases?" and get relevant results                             │
│                                                                     │
│  • As a user, I want Pal to remember our conversation history       │
│    and maintain context across sessions                             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 7. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Knowledge Capture Rate | 95% of explicit saves succeed | Log analysis |
| Retrieval Accuracy | 85% relevant results on first query | User feedback |
| Learning Retention | 100% schema recall after creation | Automated tests |
| User Satisfaction | NPS > 50 | Surveys |
| Session Continuity | Context maintained across 5+ sessions | System logs |

---

## 8. Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| Availability | 99.9% uptime |
| Response Time | < 3 seconds for queries |
| Data Persistence | All data persists across restarts |
| Scalability | Support 1000+ concurrent users |
| Security | User data isolation, encrypted storage |

---

## 9. Personality & Brand

```
┌─────────────────────────────────────────────────────────────────────┐
│                       PAL'S PERSONALITY                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  TONE:                                                              │
│  ├── Warm but efficient                                            │
│  ├── Quick to capture (doesn't ask unnecessary questions)          │
│  ├── Confirms what was saved and where                             │
│  └── Learns from mistakes and doesn't repeat them                  │
│                                                                     │
│  BEHAVIOR:                                                          │
│  ├── Proactive about organizing                                    │
│  ├── Transparent about storage locations                           │
│  ├── Helpful but not verbose                                       │
│  └── Reliable and consistent                                       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 10. Scope & Constraints

### In Scope

- Personal knowledge management
- Web research integration
- Structured data storage (DuckDB)
- Semantic search (PostgreSQL + pgvector)
- Chat history persistence
- Learning from interactions

### Out of Scope

- Multi-user collaboration
- Real-time sync across devices
- Mobile application
- Voice input/output
- File attachments (images, PDFs)

---

## 11. Dependencies

| Dependency | Type | Purpose |
|------------|------|---------|
| OpenAI API | External | LLM (GPT-5.2) and embeddings |
| Exa API | External (Optional) | Research tools |
| PostgreSQL | Infrastructure | Vector storage, chat history |
| DuckDB | Infrastructure | User data storage |

---

## 12. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| API rate limits | High | Medium | Implement caching, retry logic |
| Data loss | Critical | Low | Regular backups, persistent volumes |
| Learning noise | Medium | Medium | Clear instructions, AGENTIC mode |
| Cost overruns | Medium | Medium | Token monitoring, usage limits |

---

## 13. Glossary

| Term | Definition |
|------|------------|
| Second Brain | External system that stores and organizes personal knowledge |
| Learning System | Component that stores system knowledge (schemas, fixes) |
| DuckDB | Embedded SQL database for user content |
| pgvector | PostgreSQL extension for vector similarity search |
| MCP | Model Context Protocol - standard for tool integration |
| AGENTIC mode | Learning mode where LLM decides when to save |

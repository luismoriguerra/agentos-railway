# Pal Agent - Product Requirements & Design Documentation

> **Pal** - Personal Agent that Learns  
> Your AI-powered second brain that researches, captures, organizes, connects, and retrieves personal knowledge.

---

## Documentation Overview

This folder contains the complete specification documentation for the Pal Agent, reverse-engineered from the implementation at `agents/pal.py`.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DOCUMENTATION MAP                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│                    ┌───────────────────┐                           │
│                    │  BUSINESS_SPEC    │                           │
│                    │  (What & Why)     │                           │
│                    └─────────┬─────────┘                           │
│                              │                                      │
│            ┌─────────────────┼─────────────────┐                   │
│            │                 │                 │                   │
│            ▼                 ▼                 ▼                   │
│   ┌────────────────┐ ┌────────────────┐ ┌────────────────┐        │
│   │ AGENT_DESIGN   │ │ TECHNICAL_SPEC │ │DATA_ARCHITECTURE│        │
│   │ (Behavior)     │ │ (System)       │ │ (Storage)      │        │
│   └────────────────┘ └────────────────┘ └────────────────┘        │
│            │                 │                 │                   │
│            │                 │                 │                   │
│            ▼                 ▼                 ▼                   │
│   ┌────────────────┐ ┌────────────────┐ ┌────────────────┐        │
│   │PROMPT_ENGINEER │ │TOOL_INTEGRATION│ │EVALUATION_TEST │        │
│   │ (Instructions) │ │ (Tools)        │ │ (Quality)      │        │
│   └────────────────┘ └────────────────┘ └────────────────┘        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Quick Links

| Document | Description | Key Sections |
|----------|-------------|--------------|
| [BUSINESS_SPEC.md](./BUSINESS_SPEC.md) | Business requirements and product vision | Problem statement, user stories, success metrics |
| [TECHNICAL_SPEC.md](./TECHNICAL_SPEC.md) | System architecture and deployment | Architecture diagram, deployment config, API reference |
| [AGENT_DESIGN.md](./AGENT_DESIGN.md) | Agent personality and behavior | Decision trees, workflows, capability matrix |
| [TOOL_INTEGRATION_SPEC.md](./TOOL_INTEGRATION_SPEC.md) | Tools and external integrations | Exa tools, DuckDB, Learning tools |
| [PROMPT_ENGINEERING_SPEC.md](./PROMPT_ENGINEERING_SPEC.md) | System prompt design | Annotated prompt, token budget, patterns |
| [DATA_ARCHITECTURE.md](./DATA_ARCHITECTURE.md) | Data storage and flows | Schemas, ER diagram, backup strategy |
| [EVALUATION_TESTING_SPEC.md](./EVALUATION_TESTING_SPEC.md) | Testing and quality assurance | Test cases, metrics, CI/CD config |

---

## Document Purposes

### For Product Managers
Start with **[BUSINESS_SPEC.md](./BUSINESS_SPEC.md)**
- Understand the problem being solved
- Review user stories and personas
- Check success metrics and KPIs

### For Developers
Start with **[TECHNICAL_SPEC.md](./TECHNICAL_SPEC.md)** and **[AGENT_DESIGN.md](./AGENT_DESIGN.md)**
- Understand system architecture
- Learn agent decision-making logic
- Review workflows and patterns

### For AI/ML Engineers
Start with **[PROMPT_ENGINEERING_SPEC.md](./PROMPT_ENGINEERING_SPEC.md)** and **[TOOL_INTEGRATION_SPEC.md](./TOOL_INTEGRATION_SPEC.md)**
- Analyze system prompt structure
- Understand tool configurations
- Review learning machine setup

### For Data Engineers
Start with **[DATA_ARCHITECTURE.md](./DATA_ARCHITECTURE.md)**
- Review database schemas
- Understand data flows
- Plan backup and recovery

### For QA Engineers
Start with **[EVALUATION_TESTING_SPEC.md](./EVALUATION_TESTING_SPEC.md)**
- Review test categories
- Check coverage requirements
- Set up CI/CD pipelines

---

## Agent Summary

### What Pal Does

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  RESEARCH   │  │   CAPTURE   │  │  ORGANIZE   │  │   CONNECT   │  │  RETRIEVE   │
│             │  │             │  │             │  │             │  │             │
│ Web search  │  │ Notes       │  │ Tables      │  │ Semantic    │  │ Natural     │
│ Company info│  │ Bookmarks   │  │ Categories  │  │ search      │  │ language    │
│ People info │  │ People      │  │ Tags        │  │ Links       │  │ queries     │
└─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘
```

### Key Architecture

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | GPT-5.2 (OpenAI) | Reasoning and responses |
| User Data | DuckDB | Notes, bookmarks, people |
| Knowledge | PostgreSQL + PgVector | Semantic search, learnings |
| Research | Exa API (MCP) | Web search, company info |
| Framework | Agno | Agent orchestration |

### Two Storage Systems

| DuckDB (User Content) | Learning System (System Knowledge) |
|-----------------------|-----------------------------------|
| Notes, bookmarks, people | Table schemas |
| Meetings, projects | Research findings |
| User's actual data | Error patterns and fixes |
| Queryable by user | Used by agent for context |

---

## Implementation Reference

The Pal agent is implemented in:

```
agents/pal.py (198 lines)
├── Imports (lines 1-32)
├── Setup & Configuration (lines 34-64)
│   ├── Database connection
│   ├── DuckDB path
│   ├── Exa MCP URL
│   └── Knowledge base
├── Instructions (lines 66-165)
│   └── System prompt (~1500 tokens)
└── Agent Creation (lines 167-198)
    └── Agent with learning, tools, context
```

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-30 | - | Initial documentation created |

---

## Contributing

When updating the Pal agent, please:

1. **Update relevant specs** - If changing behavior, update AGENT_DESIGN.md
2. **Update prompt spec** - If changing instructions, update PROMPT_ENGINEERING_SPEC.md
3. **Add tests** - Document new tests in EVALUATION_TESTING_SPEC.md
4. **Update this README** - If adding new documents or major changes

---

## Related Files

| File | Location | Description |
|------|----------|-------------|
| Implementation | `agents/pal.py` | The actual agent code |
| Project README | `README.md` | Overall project documentation |
| Claude Context | `CLAUDE.md` | AI assistant context file |
| Docker Config | `compose.yaml` | Local development setup |
| Railway Config | `railway.json` | Production deployment |

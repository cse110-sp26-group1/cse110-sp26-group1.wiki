# Architecture

## System Overview

AIT uses a dual-interface architecture: a web UI for humans and a CLI tool for AI agents, both backed by a single Cloudflare Workers API and D1 database.

```
┌──────────────┐     ┌──────────────┐
│   Web UI     │     │   AI Agent   │
│  (Browser)   │     │   (CLI)      │
└──────┬───────┘     └──────┬───────┘
       │                    │
       └────────┬───────────┘
                │
       ┌────────▼────────┐
       │  Cloudflare      │
       │  Workers API     │
       │  (Backend)       │
       └────────┬─────────┘
                │
       ┌────────▼─────────┐
       │  Cloudflare D1    │
       │  (SQLite DB)      │
       └───────────────────┘
```

## Key Architectural Decisions

### 1. Dual-Interface API with Unified Database

**Status:** Accepted

The backend acts as a central coordinator with a single database as the source of truth. Humans access the system through a visual interface, while AI agents use a CLI tool that calls the backend API.

**Why not direct agent endpoints?** The CLI approach provides a more structured, standardized entry point for agents and avoids added complexity on the user's side.

### 2. LLM-Driven Data Structuring

**Status:** Accepted

Raw user input from forms is routed through an LLM layer to parse unstructured text into structured fields (priority levels, summaries, etc.) before storage. This reduces friction for human users while ensuring AI agents receive clean, consistent data.

### 3. Cloudflare Workers + D1

**Status:** Accepted

The backend runs on Cloudflare Workers with Cloudflare D1 as the database. D1 is SQLite-backed and natively integrates with the Workers environment.

**Trade-off:** No easy local execution during development — the team relies on Wrangler's dev server for local testing.

---

For the full ADR document, see [`ADR/adr.md`](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/ADR/adr.md) in the repository.

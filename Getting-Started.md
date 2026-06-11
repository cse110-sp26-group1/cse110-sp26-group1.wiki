# Getting Started

This path is for **developers maintaining the codebase**. For end-user onboarding and CLI agent setup, look at the README.md in [Allegro-CLT repo](https://github.com/cse110-sp26-group1/Allegro-CLT/tree/main).

---

## Checklist

1. [[Prerequisites]] — Git, Node 18+, Python 3 (if running the UI locally)
2. [[Backend Setup]] — Worker API + local D1 at `http://localhost:8787`
3. [[Frontend Setup]] — optional; static UI against local or production API
4. [[Command-line tool Setup]] - look at Allegro-CLT repo's README.md file for more details
5. [[Running Tests]] — Vitest, lint, and format

---

## Clone the repository

**SSH:**

```bash
git clone git@github.com:cse110-sp26-group1/cse110-sp26-group1.git
cd cse110-sp26-group1
```

**HTTPS:**

```bash
git clone https://github.com/cse110-sp26-group1/cse110-sp26-group1.git
cd cse110-sp26-group1
```

---

## Install dependencies

### Repo root

```bash
npm install
```

Used for `npm run lint`, `npm run format`, etc.

### Backend API (`issue-tracker-api/`)

```bash
cd issue-tracker-api
npm install
```

Then follow [[Backend Setup]] to apply the D1 schema and start the dev server.

### CLI Tool

Only if you are testing the `allegro` CLI tool — see the repo User Guide. Not required for web UI or Worker development.

---

## Quick start (backend only)

If prerequisites are done:

```bash
cd issue-tracker-api
npm install
npx wrangler d1 execute issue-tracker-db --local --file=./schema.sql
npm run dev
```

API: **http://localhost:8787**

Full steps, secrets, and troubleshooting: [[Backend Setup]].

---

## Repository layout

```
cse110-sp26-group1/
├── issue-tracker-api/     # Cloudflare Worker + D1 (backend)
│   ├── src/               # Worker entry (index.js)
│   ├── routes/            # HTTP route handlers
│   ├── schema.sql         # D1 schema (source of truth)
│   └── test/              # Vitest tests
├── frontend/              # Static HTML / CSS / JS
├── cli/                   # allegro CLI
├── docs/                  # In-repo docs (migrating to this wiki)
├── ADR/                   # Architecture decision records
├── .github/workflows/     # CI and deploy
└── package.json           # Root lint/format scripts
```

---

## What to read next

| Goal | Wiki page |
|------|-----------|
| Local API + D1 | [[Backend Setup]] |
| Local UI + API | [[Frontend Setup]] |
| Tests and lint | [[Running Tests]] |
| Product design | [[Product Overview]] |
| Tables and relationships | [[Database]] |
| HTTP endpoints | [[API Reference]] |
| Deploy and CI | [[CI/CD]] |

---

← [[Home]]
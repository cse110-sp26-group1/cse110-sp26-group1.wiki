# Running Tests

Quick commands to verify the repo **after** [[Backend Setup]] and before opening a PR. This page is a hub; deeper detail lives on [[Backend Testing]], [[Frontend Testing]], and [[CI/CD Pipeline]].

**Prerequisites:** [[Prerequisites]], dependencies installed per [[Getting Started]]

---

## Before you push (checklist)

1. API tests pass in `issue-tracker-api/`
2. Lint and format checks pass at repo root (same checks as GitHub Actions on PRs)

Optional: manual API smoke tests with curl — see [[Backend Setup]] Test with curl.

---

## Backend API tests (Vitest)

From the backend package:

    cd issue-tracker-api
    npm test

CI runs the same suite in one shot:

    cd issue-tracker-api
    npm test -- --run

**What this covers:** Vitest tests under `issue-tracker-api/test/` (e.g. auth, teams, issues) using the Workers test pool and an isolated local D1 database loaded from `schema.sql`.

---

## Lint and format (repo root)

Install once at the repository root if you have not already:

    npm install

**Lint (ESLint + Stylelint + HTMLHint):**

    npm run lint

**Auto-fix what you can:**

    npm run lint:fix

**Format all files:**

    npm run format

**Check formatting without writing (CI-style):**

    npm run format:check

| Script | Scope |
|--------|--------|
| `lint:js` | JavaScript across the repo |
| `lint:css` | CSS files |
| `lint:html` | `frontend/**/*.html` |
| `format` / `format:check` | Prettier |

These match the **Lint** workflow on push and pull requests.

---

## What runs in CI (summary)

| Workflow | Triggers (simplified) | Command |
|----------|------------------------|---------|
| API Tests | Changes under `issue-tracker-api/` | `npm test -- --run` in `issue-tracker-api/` |
| Lint | Push / PR | `npm run lint:js`, `lint:css`, `lint:html`, `format:check` at repo root |

Full pipeline notes: [[CI/CD Pipeline]].

---

## Frontend and manual testing

| Kind of test | Where |
|--------------|--------|
| Run UI + local API together | [[Frontend Setup]] |
| Browser / stack notes | [[Frontend Testing]] |
| curl register → team → issue | [[Backend Setup]] |
| HTTP contract per resource | [[API Reference]] |

There is no separate current `npm test` in `frontend/`; frontend verification is manual locally and soon via e2e tests.

---

## Related pages

| Page | Purpose |
|------|---------|
| [[Backend Testing]] | Vitest, Workers pool, test DB setup (maintainer deep dive) |
| [[Frontend Testing]] | Local UI testing notes |
| [[CI/CD Pipeline]] | GitHub Actions, deploy, release |
| [[Contributing](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/CONTRIBUTING.md)] | Branches, commits, PR expectations |

---

← [[Getting Started]] · [[Home]]
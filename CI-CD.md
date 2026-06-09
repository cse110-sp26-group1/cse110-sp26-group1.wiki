# CI/CD and Linting

## Overview

The project uses GitHub Actions for continuous integration. Every push and pull request triggers automated linting and formatting checks.

## Tools

| Tool | Purpose | Config File |
|------|---------|-------------|
| ESLint | Catches JavaScript code issues | `eslint.config.js` |
| Prettier | Enforces consistent formatting | `.prettierrc` |
| eslint-config-prettier | Disables ESLint rules that conflict with Prettier | (integrated in ESLint config) |

## ESLint Rules

| Rule | Level | Description |
|------|-------|-------------|
| `no-unused-vars` | warn | Flags unused variables (ignores `_`-prefixed args) |
| `no-undef` | error | Flags undeclared variables |
| `no-console` | warn | Flags `console.log` statements |
| `eqeqeq` | error | Requires `===` / `!==` |
| `curly` | error | Requires curly braces for control flow |
| `no-var` | error | Disallows `var` — use `let` or `const` |
| `prefer-const` | warn | Suggests `const` when a variable is never reassigned |

## Prettier Settings

| Setting | Value |
|---------|-------|
| Print width | 140 |
| Quotes | Single |
| Semicolons | Yes |
| Indentation | Tabs |

## NPM Scripts

Run from the **repo root**:

```bash
npm run lint           # Check for lint errors
npm run lint:fix       # Auto-fix lint errors
npm run format         # Format all files
npm run format:check   # Check formatting (pass/fail)
```

## GitHub Actions Workflow

File: `.github/workflows/lint.yml`

**Triggers:** Every push and pull request (all branches).

**Steps:**

1. Checkout code
2. Set up Node.js 20
3. Install dependencies (`npm install`)
4. Run ESLint (`npm run lint`)
5. Check formatting (`npm run format:check`)

If either step fails, the workflow fails and the PR is blocked from merging.

## Developer Workflow

1. Write your code
2. Run `npm run format` to auto-format
3. Run `npm run lint:fix` to auto-fix lint issues
4. Fix any remaining errors manually
5. Commit and push — CI verifies everything

---

## API unit tests

File: `.github/workflows/api-tests.yml`

**Triggers:** Push or pull request when files under `issue-tracker-api/` change (or when the workflow file itself changes).

**Steps:**

1. Checkout code
2. Set up Node.js 22
3. Install dependencies in `issue-tracker-api/` (`npm ci`)
4. Run Vitest (`npm test -- --run`)

**Local equivalent:**

```bash
cd issue-tracker-api
npm install
npm test -- --run
```

If tests fail, the workflow fails and the PR is blocked from merging (when backend files changed).

**Note:** D1 schema is not applied in CI.

---

## Deploy Worker (production API)

File: `.github/workflows/deploy-worker.yml`

**Triggers:** Push to **`main`** when files under `issue-tracker-api/` change (or when the workflow file itself changes).

**Steps:**

1. Checkout code
2. Set up Node.js 22
3. Install dependencies in `issue-tracker-api/` (`npm ci`)
4. Deploy with Wrangler (`wrangler deploy`)

**Secrets (GitHub Actions):**

| Secret | Purpose |
|--------|---------|
| `CLOUDFLARE_API_TOKEN` | Deploy Worker |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account |
| `DEEPSEEK_API` | LLM at runtime on the deployed Worker |

**Important:**

- Pushes to feature branches do **not** deploy production.
- Deploy updates **Worker code + secrets**, not remote D1 schema — apply `schema.sql` to remote D1 separately when needed.
- See [[Backend Setup]] for local vs remote D1.

**Manual deploy:**

```bash
cd issue-tracker-api
npm run deploy
```

---

## Pipeline summary

| Workflow | When it runs | What it does |
|----------|--------------|--------------|
| **Lint** | Every push and PR | ESLint, Stylelint, HTMLHint, Prettier check |
| **API Tests** | Push/PR if `issue-tracker-api/**` changed | Vitest unit tests |
| **Deploy Worker** | Push to `main` if `issue-tracker-api/**` changed | Cloudflare Worker deploy |
| **Deploy frontend to GitHub Pages** | Push to `main` | Static frontend from `frontend/` |
| **Release** | Push to `main` | semantic-release (version + changelog) |

**Not in CI:** Playwright E2E (`npm run test:e2e`) due to time length of tests — run locally before merging frontend/backend changes. See repo `E2E_test/README.md`. 

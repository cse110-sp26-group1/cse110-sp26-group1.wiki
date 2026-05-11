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

# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) v20+
- npm (included with Node.js)
- A [Cloudflare](https://dash.cloudflare.com/) account (for deployment)

## Clone the Repository

```bash
git clone git@github.com:cse110-sp26-group1/cse110-sp26-group1.git
cd cse110-sp26-group1
```

## Install Dependencies

### Root (linting & formatting tools)

```bash
npm install
```

### Backend API

```bash
cd issue-tracker-api
npm install
```

## Run the Dev Server

```bash
cd issue-tracker-api
npm run dev
```

The API will be available at `http://localhost:8787/`.

## Run Tests

```bash
cd issue-tracker-api
npm test
```

## Run Linting & Formatting

From the repo root:

```bash
# Check for lint errors
npm run lint

# Auto-fix lint errors
npm run lint:fix

# Auto-format all files
npm run format

# Check formatting (pass/fail)
npm run format:check
```

## Project Structure

```
cse110-sp26-group1/
├── .github/workflows/     # GitHub Actions CI pipelines
├── ADR/                   # Architectural Decision Records
├── admin/                 # Meeting notes, branding, team info
├── design-doc/            # Design documents and guides
├── issue-tracker-api/     # Backend API (Cloudflare Workers)
│   ├── src/               # Source code
│   ├── routes/            # Route handlers
│   └── test/              # Unit tests (Vitest)
├── research/              # Research documents
├── source/                # Frontend (TBD)
├── eslint.config.js       # ESLint configuration
├── .prettierrc            # Prettier configuration
└── package.json           # Root package.json (lint/format scripts)
```

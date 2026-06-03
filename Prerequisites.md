# Prerequisites

Install and verify these **before** [[Getting Started]].

---

## Required (all contributors)

| Tool | Notes |
|------|--------|
| [Git](https://git-scm.com/) | Clone, branch, and PR workflow |
| [Node.js](https://nodejs.org/) | **18 or newer** (LTS recommended; matches CLI tooling) |
| npm | Included with Node.js |

Verify:

```bash
node -v    # v18.x or newer
npm -v
git --version
```

---

## Required for backend local development

| Tool | Notes |
|------|--------|
| **Wrangler** | Installed when you run `npm install` inside `issue-tracker-api/` (use `npx wrangler`) |

You do **not** need a Cloudflare account for basic local API development with **local D1**.

---

## Required for frontend local development

| Tool | Notes |
|------|--------|
| [Python 3](https://www.python.org/) | Serves static files (`python3 -m http.server`) — no `npm install` in `frontend/` today |

Verify:

```bash
python3 --version
```

---

## Optional

| Tool | When you need it |
|------|------------------|
| [Cloudflare](https://dash.cloudflare.com/) account | `npm run deploy`, remote D1 (`--remote`), production operations |
| `DEEPSEEK_API` | Local LLM-supported issue creation — add to `issue-tracker-api/.dev.vars` (gitignored; not committed) |
| **allegro CLI** | `cd cli && npm link` — see repo [User Guide](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/USER_GUIDE.md), not required for API/UI dev |

---

## Not in this wiki

| Topic | Where |
|-------|--------|
| Using the product (workflows, CLI Tool for agents) | Repo [User Guide](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/USER_GUIDE.md) |
| Branches, commits, pull requests | Repo [Contributing](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/CONTRIBUTING.md) |

---

**Next:** [[Getting Started]]
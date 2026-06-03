# Backend Setup

Run the Allegro API locally with **Cloudflare Workers + local D1**. All commands below are from `issue-tracker-api/` unless noted.

**Before this page:** [[Prerequisites]] and [[Getting Started]]

**Related:** [[Database]], [[Authentication]], [[Routing]], [[Backend Testing]], [[Setup and Wrangler]]

---

## 1. Mental model

    Frontend or curl  →  HTTP  →  Worker (localhost:8787)  →  D1 (--local)  →  JSON response

- **Local D1** lives on your machine under `.wrangler/` — not shared with teammates.
- **Remote D1** is Cloudflare-hosted — use `--remote` only with team agreement.
- While developing, always use **`--local`** for `wrangler d1 execute`.

---

## 2. Install dependencies

    cd issue-tracker-api
    npm install

Installs **wrangler**, **vitest**, and Worker dependencies.

---

## 3. Initialize local D1 (required)

Apply the schema once per fresh clone (and again after `schema.sql` changes):

    npx wrangler d1 execute issue-tracker-db --local --file=./schema.sql

**Wrangler config** (`wrangler.jsonc`):

| Setting | Value |
|---------|--------|
| Worker name | `issue-tracker-api` |
| D1 binding | `DB` |
| D1 database name | `issue-tracker-db` |

---

## 4. Verify tables exist

    npx wrangler d1 execute issue-tracker-db --local --command="SELECT name FROM sqlite_master WHERE type='table';"

You should see tables such as `users`, `teams`, `team_members`, `issues`, `invites`, `sessions`.

---

## 5. Start the dev server

    npm run dev

Equivalent:

    npx wrangler dev

API base URL: **http://localhost:8787**

Leave this terminal running while you test with curl or the frontend.

---

## 6. Optional: LLM secret (issue create)

Issue creation may call the LLM layer. For local dev, create `issue-tracker-api/.dev.vars` (gitignored):

    DEEPSEEK_API=your_key_here

Restart `npm run dev` after adding or changing `.dev.vars`.

You do **not** need Cloudflare deploy tokens for local API + local D1.

---

## 7. Test with curl (recommended flow)

Most routes require a session token. Use **register** or **login**, save `token`, then send:

    Authorization: Bearer <token>

Replace `<token>` in every example below.

### 7.1 Register

    curl -s -X POST http://localhost:8787/auth/register \
      -H "Content-Type: application/json" \
      -d '{"username":"devuser","email":"dev@example.com","password":"password123","first_name":"Dev","last_name":"User"}'

Response includes `token` and `expires_at` (status 201).

### 7.2 Login (if you already registered)

    curl -s -X POST http://localhost:8787/auth/login \
      -H "Content-Type: application/json" \
      -d '{"email":"dev@example.com","password":"password123"}'

### 7.3 Create a team

    curl -s -X POST http://localhost:8787/teams \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer <token>" \
      -d '{"team_name":"Backend Team"}'

Note the `team_id` in the response (often `1` on a fresh DB).

### 7.4 List teams

    curl -s http://localhost:8787/teams \
      -H "Authorization: Bearer <token>"

### 7.5 Create an issue

`created_by` comes from your session.

    curl -s -X POST http://localhost:8787/issues \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer <token>" \
      -d '{"team_id":1,"title":"First bug","description":"Login button does nothing on Safari"}'

Requires `title`, `team_id`, and `description`. LLM enrichment may run if `DEEPSEEK_API` is set.

### 7.6 List issues for a team

    curl -s "http://localhost:8787/issues?team_id=1" \
      -H "Authorization: Bearer <token>"

### 7.7 Get one issue

    curl -s http://localhost:8787/issues/1 \
      -H "Authorization: Bearer <token>"

### 7.8 Delete an issue

    curl -s -X DELETE http://localhost:8787/issues/1 \
      -H "Authorization: Bearer <token>"

### 7.9 Logout

    curl -s -X POST http://localhost:8787/auth/logout \
      -H "Authorization: Bearer <token>"

More endpoints: [[API Reference]] and repo `issue-tracker-api/ROUTES.md`.

---

## 8. Inspect D1 with SQL (optional)

Prefer the **API** for realistic data (password hashing, sessions, team membership). For learning D1 directly:

**SELECT example:**

    npx wrangler d1 execute issue-tracker-db --local --command="SELECT id, team_name FROM teams;"

**DELETE example (destructive):**

    npx wrangler d1 execute issue-tracker-db --local --command="DELETE FROM issues WHERE id = 1;"

**Manual INSERT caveats:**

- `users.password_hash` must be a real hash if you want login to work — use `/auth/register` instead.
- Inserts must respect foreign keys (`team_members` before listing issues for a user, etc.).

---

## 9. npm scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Local Worker at http://localhost:8787 |
| `npm test` | Vitest — see [[Running Tests]] / [[Backend Testing]] |
| `npm run deploy` | Deploy Worker to Cloudflare (credentials required) |

---

## 10. Local vs remote D1

| When | Command |
|------|---------|
| First clone / reset local | `npx wrangler d1 execute issue-tracker-db --local --file=./schema.sql` |
| After `schema.sql` edits | Re-run local command; delete `.wrangler/` if schema conflicts, then re-apply |
| Shared production D1 | `npx wrangler d1 execute issue-tracker-db --remote --file=./schema.sql` — **team only** |

**CI note:** Pushes to `main` deploy the **Worker** via GitHub Actions; they do **not** apply D1 schema. Remote schema is manual.

---

## 11. Frontend + local API

- Worker CORS allows `http://localhost:3000` and the GitHub Pages origin.
- For full-stack local testing, see [[Frontend Setup]].
- Point `frontend/js/api.js` `API_BASE` at `http://localhost:8787` while testing, then restore production URL.

---

## 12. Important rules

- Local DB ≠ remote DB ≠ your teammate's local DB.
- Always use `--local` while developing.
- Re-apply `schema.sql` after schema changes (`CREATE TABLE IF NOT EXISTS` does not alter existing columns).
- Protected routes need `Authorization: Bearer <token>`.
- Use `auth.userId` on the server — never trust client-sent `created_by` for authorization.

---

## 13. Troubleshooting

| Symptom | Fix |
|---------|-----|
| `wrangler: command not found` | Run `npm install` in `issue-tracker-api/`; use `npx wrangler` |
| `no such table` / D1 errors | `npx wrangler d1 execute issue-tracker-db --local --file=./schema.sql` |
| Stale local data after schema change | Delete `issue-tracker-api/.wrangler/`, re-apply `schema.sql` (wipes local data) |
| `401` on `/teams`, `/issues`, etc. | Register/login again; send `Authorization: Bearer <token>` |
| LLM / issue create fails | Add `DEEPSEEK_API` to `.dev.vars` and restart dev server |
| CORS error from browser | Serve frontend on port **3000** or add origin in `src/index.js` |
| Wrong DB (prod vs local) | Confirm `--local` on all `d1 execute` commands during dev |

---

## 14. When local works

The same Wrangler patterns apply to production by switching `--local` → `--remote` for D1 — coordinate with the team before touching remote data.

Deploy details: [[Setup and Wrangler]] or [[CI/CD Pipeline]].

---

## 15. Repo references

- [schema.sql](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/issue-tracker-api/schema.sql)
- [AUTH.md](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/issue-tracker-api/AUTH.md)
- [ROUTES.md](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/issue-tracker-api/ROUTES.md)

← [[Getting Started]]
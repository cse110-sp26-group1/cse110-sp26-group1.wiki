# Backend Routing

How the Allegro Worker routes HTTP requests. Entry point: repo [`issue-tracker-api/src/index.js`](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/issue-tracker-api/src/index.js).

---

## Overview

1. **`index.js`** handles `OPTIONS` (CORS preflight), matches URL prefix, delegates to a handler in `routes/`.
2. **Handler** branches on method + path (+ query params where needed).
3. Response is wrapped with **`withCors(...)`** so allowed browser origins can call the API.

Unmatched paths → **404**. There is **no global auth middleware** — each protected route calls **`requireAuth`** itself.

---


| Prefix | Handler | File |
|--------|---------|------|
| `/health` | Health check | `index.js` |
| `/auth` | Auth | `routes/auth.js` |
| `/teams` | Teams, members, invites (team-scoped) | `routes/teams.js` |
| `/invites` | Invites list, accept/reject, cancel | `routes/invites.js` |
| `/issues` | Human issue CRUD + LLM on create | `routes/issues.js` |
| `/agents` | Agent issue read/create/update | `routes/agent.js` |

---

## Auth summary

### Public (no `Authorization` header)

| Method | Path | Notes |
|--------|------|--------|
| GET | `/health` | Worker + D1 schema check |
| POST | `/auth/register` | Creates user **and session**; returns `token`, `expires_at`, `user` |
| POST | `/auth/login` | Returns `token`, `expires_at`, `user` |

### Protected (Bearer token)

| Method | Path | Notes |
|--------|------|--------|
| GET | `/auth/validate` | Session still valid → `{ valid: true }` |
| POST | `/auth/logout` | Deletes session row; requires Bearer token |
| *all other routes* | *below* | `Authorization: Bearer <token>` |

**Flow:** Login or register → token stored in `sessions` → client sends `Authorization: Bearer <token>` → `requireAuth` resolves `auth.userId`. Team-scoped routes also check **`team_members`** (admin vs member).

Use **`auth.userId`** for who is acting — not user IDs from the request body.

---

## Route inventory

### Auth — `routes/auth.js`

| Method | Path | Auth | Role |
|--------|------|------|------|
| POST | `/auth/register` | Public | Register; returns token |
| POST | `/auth/login` | Public | Login; returns token |
| POST | `/auth/logout` | Bearer | End session |
| GET | `/auth/validate` | Bearer | Validate session |

### Teams — `routes/teams.js`

| Method | Path | Auth | Role |
|--------|------|------|------|
| GET | `/teams` | Bearer | List teams for current user |
| POST | `/teams` | Bearer | Create team (creator → admin) |
| GET | `/teams/:teamId` | Bearer | Team detail (member) |
| PATCH | `/teams/:teamId` | Bearer | Update `team_name` and/or `bio` (admin) |
| DELETE | `/teams/:teamId` | Bearer | Delete team (admin) |
| GET | `/teams/:teamId/members` | Bearer | List members (member) |
| PATCH | `/teams/:teamId/members/:userId` | Bearer | Change member role (admin) |
| DELETE | `/teams/:teamId/members/:userId` | Bearer | Remove member (admin) |
| DELETE | `/teams/:teamId/leave` | Bearer | Leave team (admin rules apply) |
| POST | `/teams/:teamId/invite` | Bearer | Create invite (admin); **used by UI** |

### Invites — `routes/invites.js`

| Method | Path | Auth | Role |
|--------|------|------|------|
| GET | `/invites` | Bearer | Pending invites for current user |
| GET | `/invites/:id` | Bearer | Single invite (invitee or team admin) |
| POST | `/invites` | Bearer | Create invite via body (`team_id`); **generic; UI uses team invite route** |
| PATCH | `/invites/:id/accept` | Bearer | Accept (invitee only) |
| PATCH | `/invites/:id/reject` | Bearer | Decline (invitee only) |
| DELETE | `/invites/:id` | Bearer | Cancel invite (admin) |

### Issues — `routes/issues.js`

| Method | Path | Auth | Role |
|--------|------|------|------|
| GET | `/issues?team_id=` | Bearer | List/filter issues (member); query filters optional |
| GET | `/issues/:id` | Bearer | Single issue (member) |
| POST | `/issues` | Bearer | Create issue; **LLM enrichment** on create (member) |
| PATCH | `/issues/:id` | Bearer | Update issue (member) |
| DELETE | `/issues/:id` | Bearer | Delete issue (member) |

### Agents — `routes/agent.js`

| Method | Path | Auth | Role |
|--------|------|------|------|
| GET | `/agents/:id` | Bearer | Full issue JSON for agents (member) |
| POST | `/agents` | Bearer | Create issue from CLI Tool (**no LLM**; agent fills fields) |
| PATCH | `/agents/:id` | Bearer | Update agent-allowed fields (member) |

---

## CORS

Allowed origins (in `index.js`): `localhost:3000`, `127.0.0.1:3000`, `localhost:4173`, `127.0.0.1:4173`, GitHub Pages origin.

Methods: `GET, POST, PATCH, DELETE, OPTIONS`.  
Headers: `Content-Type`, `Authorization`.

---

## Adding a new route

### 1. Create handler — `routes/your-resource.js`

```js
import { requireAuth } from '../src/lib/auth.js';

export async function handleYourResource(request, env) {
    const url = new URL(request.url);
    const method = request.method;

    if (method === 'GET') {
        const auth = await requireAuth(request, env);
        if (auth.error) return auth.error;

        // use env.DB and auth.userId
        return Response.json({ ok: true });
    }

    return Response.json({ error: 'Not Found' }, { status: 404 });
}
```

### 2. Register in `src/index.js`

```js
import { handleYourResource } from '../routes/your-resource.js';

// inside fetch(), before the final 404:
if (path.startsWith('/your-prefix')) {
    return withCors(await handleYourResource(request, env), request);
}
```
---

## Related

- [[Authentication]]
- [[Backend Setup]]
- [[API Reference]]

← [[Backend]]
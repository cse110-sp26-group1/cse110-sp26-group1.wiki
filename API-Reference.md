# API Reference

Base URL: `http://localhost:8787` (local dev) or your deployed Cloudflare Workers URL.

---

## Health Check

### `GET /`

Returns the API status.

**Response:**

```json
{
  "message": "AIT API prototype is running"
}
```

---

## Invites

### `GET /invites`

List all pending invites.

**Response:** `200 OK`

```json
[
  {
    "id": "1",
    "team_id": "team_1",
    "email": "test@example.com",
    "role": "member",
    "status": "pending",
    "invited_by": "user_1",
    "created_at": "2026-05-10T00:00:00.000Z"
  }
]
```

---

### `POST /invites`

Create a new invite.

**Request body:**

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `email` | string | yes | — |
| `team_id` | string | yes | — |
| `role` | string | no | `"member"` |
| `invited_by` | string | no | `null` |

**Response:** `201 Created`

```json
{
  "success": true,
  "invite": {
    "id": "uuid",
    "team_id": "team_1",
    "email": "user@example.com",
    "role": "member",
    "status": "pending",
    "invited_by": null,
    "created_at": "2026-05-10T00:00:00.000Z"
  }
}
```

**Error:** `400 Bad Request` if `email` or `team_id` is missing.

---

### `DELETE /invites/:id`

Delete an invite by ID.

**Response:** `200 OK`

```json
{
  "success": true,
  "deleted": "invite-id"
}
```

**Error:** `400 Bad Request` if no ID is provided.

---

### `POST /teams/:teamId/invite`

Invite a user to a specific team.

**Request body:**

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `email` | string | yes | — |
| `role` | string | no | `"member"` |
| `invited_by` | string | no | `null` |

**Response:** `201 Created`

```json
{
  "success": true,
  "teamId": "team_1",
  "invite": {
    "id": "uuid",
    "team_id": "team_1",
    "email": "user@example.com",
    "role": "member",
    "status": "pending",
    "invited_by": null,
    "created_at": "2026-05-10T00:00:00.000Z"
  }
}
```

**Error:** `400 Bad Request` if `teamId` or `email` is missing.

---

## Issues

### `GET /issues`

List all issues (requires D1 database binding).

**Response:** `200 OK` — array of issue objects.

---

### `POST /issues`

Create a new issue.

**Request body:**

| Field | Type | Required |
|-------|------|----------|
| `team_id` | string | yes |
| `title` | string | yes |
| `description` | string | yes |

**Response:** `200 OK` — `"Issue created"`

---

## Error Handling

All unmatched routes return:

```json
{
  "error": "Route not found",
  "path": "/unknown",
  "method": "GET"
}
```

Status: `404 Not Found`

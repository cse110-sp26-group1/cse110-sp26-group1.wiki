# Invites API Documentation

This document describes the invitation management endpoints used by the Agent Issue Tracker application.

---

## GET /invites

Returns all pending invites for the authenticated user.

### Parameters

None. Uses the authenticated user's token.

### Example Request

```http
GET /invites HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
[
  {
    "id": 1,
    "team_id": 5,
    "team_name": "Backend Team",
    "inviter_user_id": 10,
    "inviter_username": "alex",
    "invited_user_id": 12,
    "status": "pending",
    "created_at": "2026-01-15T10:30:00Z"
  }
]
```

### Purpose

Displays notification badges and pending invitation lists in the UI. Only pending invites are returned.

---

## GET /invites/{id}

Returns details for a specific invite.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| id | Path | Yes | Invite identifier |

### Example Request

```http
GET /invites/1 HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "id": 1,
  "team_id": 5,
  "team_name": "Backend Team",
  "inviter_user_id": 10,
  "inviter_username": "alex",
  "invited_user_id": 12,
  "status": "pending",
  "created_at": "2026-01-15T10:30:00Z"
}
```

### Purpose

Used when a user opens an invitation to view details before accepting or declining it.

---

## POST /invites

Creates a new team invitation.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| team_id | integer | Yes | Team identifier |
| invited_user_id | integer | Conditional | User ID to invite |
| username | string | Conditional | Username to invite |
| email | string | Conditional | Email address to invite |

**Note:** Provide one of `invited_user_id`, `username`, or `email`.

### Example Request

```http
POST /invites HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "team_id": 5,
  "username": "jamie"
}
```

### Example Response (201 Created)

```json
{
  "success": true,
  "invite_id": 1
}
```

### Purpose

Allows team administrators to invite new members by user ID, username, or email address.

---

## PATCH /invites/{id}/accept

Accepts a pending invitation and adds the user to the team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| id | Path | Yes | Invite identifier |

### Example Request

```http
PATCH /invites/1/accept HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Invite accepted"
}
```

### Purpose

Allows the invited user to join the team.

---

## PATCH /invites/{id}/reject

Declines a pending invitation.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| id | Path | Yes | Invite identifier |

### Example Request

```http
PATCH /invites/1/reject HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Invite declined"
}
```

### Purpose

Allows users to reject team invitations.

---

## DELETE /invites/{id}

Cancels or deletes a pending invitation.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| id | Path | Yes | Invite identifier |

### Example Request

```http
DELETE /invites/1 HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true
}
```

### Purpose

Allows invite senders or team administrators to cancel pending invitations.

---

## POST /teams/{teamId}/invite

Creates an invitation from within a team workspace.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |
| invited_user_id | Body | Conditional | User ID to invite |
| username | Body | Conditional | Username to invite |
| email | Body | Conditional | Email address to invite |

**Note:** Provide one of `invited_user_id`, `username`, or `email`.

### Example Request

```http
POST /teams/5/invite HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "jamie"
}
```

### Example Response (201 Created)

```json
{
  "success": true,
  "invite_id": 1
}
```

### Purpose

Convenience endpoint that allows team administrators to send invitations directly from a team page.
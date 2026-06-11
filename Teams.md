# Teams API Documentation

This document describes the Team Management API endpoints used by the Agent Issue Tracker application.

---

## POST /teams

Creates a new team workspace.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| team_name | string | Yes | Name of the team |
| bio | string | No | Team description |

### Example Request

```http
POST /teams HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "team_name": "Backend Team",
  "bio": "Building the core API"
}
```

### Example Response (201 Created)

```json
{
  "success": true,
  "team_id": 1
}
```

### Purpose

Allows authenticated users to create new team workspaces. The creator automatically becomes a team administrator.

---

## GET /teams

Returns all teams the authenticated user belongs to.

### Example Request

```http
GET /teams HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
[
  {
    "id": 1,
    "team_name": "Backend Team",
    "bio": "Building the core API",
    "role": "admin",
    "created_at": "2026-01-15T10:30:00Z"
  }
]
```

### Purpose

Populates the user's team dashboard with all associated teams.

---

## GET /teams/{teamId}

Returns details for a specific team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |

### Example Request

```http
GET /teams/1 HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "id": 1,
  "team_name": "Backend Team",
  "bio": "Building the core API",
  "role": "admin",
  "created_at": "2026-01-15T10:30:00Z"
}
```

### Purpose

Used when opening a team workspace to display team information and metadata.

---

## PATCH /teams/{teamId}

Updates team information.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |
| team_name | Body | Yes | Updated team name |

### Example Request

```http
PATCH /teams/1 HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "team_name": "New Team Name"
}
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Team renamed"
}
```

### Purpose

Allows team administrators to update team information.

---

## DELETE /teams/{teamId}

Deletes a team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |

### Example Request

```http
DELETE /teams/1 HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Team deleted"
}
```

### Purpose

Allows team administrators to permanently remove a team and associated data.

---

## GET /teams/{teamId}/members

Returns all members of a team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |

### Example Request

```http
GET /teams/1/members HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
[
  {
    "id": 1,
    "username": "alex",
    "email": "alex@example.com",
    "first_name": "Alex",
    "last_name": "Smith",
    "role": "admin"
  }
]
```

### Purpose

Displays the team roster and member information.

---

## DELETE /teams/{teamId}/members/{userId}

Removes a member from a team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |
| userId | Path | Yes | User identifier |

### Example Request

```http
DELETE /teams/1/members/12 HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Member removed"
}
```

### Purpose

Allows team administrators to remove members from the team.

---

## DELETE /teams/{teamId}/leave

Allows a user to leave a team.

### Parameters

| Name | Location | Required | Description |
|------|----------|----------|-------------|
| teamId | Path | Yes | Team identifier |

### Example Request

```http
DELETE /teams/1/leave HTTP/1.1
Authorization: Bearer <token>
```

### Example Response (200 OK)

```json
{
  "success": true,
  "message": "Left team"
}
```

### Purpose

Allows users to leave teams they no longer wish to participate in.

---

## POST /teams/{teamId}/invite

Creates an invitation for a user to join a team.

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
POST /teams/1/invite HTTP/1.1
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

Allows team administrators to invite users to join a team directly from the team workspace.
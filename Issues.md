# Issues API Endpoints Reference

This is the comprehensive request and response reference documentation for the `/issues` route prefix. All routes require bearer token validation via an `Authorization: Bearer <token>` header, implement strict multi-tenant tenancy guarantees, and automatically format storage parameters back into proper JavaScript arrays and objects.

---

## Allowed Field Specifications

Before calling data-writing or modifying operations, ensure that field parameters remain strictly bounded within the established application configuration matrices:

- **Statuses (`status`):** `Open`, `In Progress`, `Resolved`, `Closed`
- **Priorities (`priority`):** `Low`, `Medium`, `High`, `Critical`
- **Categories (`category`):** `Bug`, `Feature`, `Task`
- **Difficulties (`difficulty`):** `Easy`, `Medium`, `Hard`, `Unknown`
- **Permitted Tags (`tags`):** `ui`, `backend`, `database`, `authentication`, `performance`, `security`, `testing`, `documentation`, `integration`, `enhancement`, `research`

---

## 1. List Team Issues Endpoint

### Endpoint Description
This is the List Team Issues endpoint. It fetches a filtered and ordered collection of all tracked issue records linked to an explicit team workspace identifier.

### Method and URL Path
`GET /issues`

### Parameter Matrix
- `team_id` *(Query Param, Required, Positive Integer)*: Targets the specific team workspace. Missing or invalid formats short-circuit early with a `400 Bad Request`.
- `status` *(Query Param, Optional, Enum String)*: Filters rows to matching issue statuses.
- `priority` *(Query Param, Optional, Enum String)*: Filters rows to matching priority levels.
- `category` *(Query Param, Optional, Enum String)*: Filters rows by category.
- `difficulty` *(Query Param, Optional, Enum String)*: Filters rows by technical difficulty.
- `assigned_to` *(Query Param, Optional, Positive Integer)*: Filters rows assigned to an explicit user ID.
- `sort_by` *(Query Param, Optional, String)*: Sorts delivery dynamically on valid columns (`id`, `title`, `status`, `priority`, `category`, `difficulty`, `created_at`, `updated_at`, `assigned_to`).
- `order` *(Query Param, Optional, String)*: Sorting direction; accepts `asc` or `desc` (case-insensitive). Defaults to `asc`.

### Example Request Line
```http
GET /issues?team_id=1&status=In+Progress&priority=High&sort_by=title&order=desc HTTP/1.1
Host: localhost
Authorization: Bearer perfect-session-token

Example Response (200 OK)
[
  {
    "id": 12,
    "team_id": 1,
    "created_by": 4,
    "title": "Database Connection Timeout",
    "description": "The connection pool is exhausted under heavy load.",
    "summary": "AI-generated or manual summary context.",
    "status": "In Progress",
    "priority": "High",
    "category": "Bug",
    "tags": ["database", "performance"],
    "difficulty": "Hard",
    "entry_point": "src/db/pool.js",
    "error_type": "TimeoutError",
    "error_message": "Pool connections exhausted",
    "stack_trace": ["TimeoutError: pool exhausted at Connection.acquire..."],
    "affected_files": ["src/db/pool.js"],
    "expected_behavior": "Connections should be released properly back to the pool.",
    "actual_behavior": "Connections leak and exceed maximum limit under concurrency.",
    "missing_information": null,
    "steps_to_reproduce": ["1. Fire 100 concurrent requests", "2. Monitor pool usage"],
    "hypothesis": "Leaking connection handles in async route blocks.",
    "assigned_to": 5,
    "created_at": "2026-06-10T12:00:00.000Z",
    "updated_at": "2026-06-10T14:30:00.000Z"
  }
]
```

## Purpose / Why We Need This Path
Populates active task lists, sprint boards, and logging summaries inside client user interfaces. Dynamic parameter checking appends placeholder criteria safely on a baseline query, providing expansive filtering combinations without exposing the router to text manipulation injection hazards.

## 2. Get a Single Issue Endpoint
### Endpoint Description
This is the Get a Single Issue endpoint. It targets and returns detailed column contents for an individual tracking row based on its unique integer key.

### Method and URL Path
GET /issues/:id

### Parameter Matrix
id (Path Param, Required, Positive Integer): Primary auto-incrementing key of the targeted tracking row. Non-integer, zero, or negative formats immediately short-circuit with a 400 Bad Request validation error.

### Example Request Line
```http
GET /issues/12 HTTP/1.1
Host: localhost
Authorization: Bearer perfect-session-token
```

Example Response (200 OK)
```json
{
  "id": 12,
  "team_id": 1,
  "created_by": 4,
  "title": "Database Connection Timeout",
  "description": "The connection pool is exhausted under heavy load.",
  "summary": "AI-generated or manual summary context.",
  "status": "In Progress",
  "priority": "High",
  "category": "Bug",
  "tags": ["database", "performance"],
  "difficulty": "Hard",
  "entry_point": "src/db/pool.js",
  "error_type": "TimeoutError",
  "error_message": "Pool connections exhausted",
  "stack_trace": ["TimeoutError: pool exhausted at Connection.acquire..."],
  "affected_files": ["src/db/pool.js"],
  "expected_behavior": "Connections should be released properly back to the pool.",
  "actual_behavior": "Connections leak and exceed maximum limit under concurrency.",
  "missing_information": null,
  "steps_to_reproduce": ["1. Fire 100 concurrent requests", "2. Monitor pool usage"],
  "hypothesis": "Leaking connection handles in async route blocks.",
  "assigned_to": 5,
  "created_at": "2026-06-10T12:00:00.000Z",
  "updated_at": "2026-06-10T14:30:00.000Z"
}
```

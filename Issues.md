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
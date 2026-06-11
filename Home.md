# Allegro — Maintainer Wiki

Technical documentation for **[Allegro](https://cse110-sp26-group1.github.io/cse110-sp26-group1/html/login.html)**, a team-based issue tracker where humans manage issues in the web UI and optional CLI Tool connects coding agents to the same backend (Cloudflare Worker + D1).

Note: The Allegro UI hosted GitHub page is currently being flagged as dangerous for users. For testing purposes, turn off safe browsing.

This wiki is for **project maintainers**: architecture, implementation, API reference, and operations. It does not replace the repo’s user or contributor guides.

---

## Repository (start here)

| Resource | Description |
| -------- | ----------- |
| [README](https://github.com/cse110-sp26-group1/cse110-sp26-group1) | Project intro and links into this wiki |
| [User Guide](https://github.com/cse110-sp26-group1/Allegro-CLT/blob/main/README.md) | End-user onboarding, workflows, CLI Tool usage |
| [Contributing](https://github.com/cse110-sp26-group1/cse110-sp26-group1/blob/main/CONTRIBUTING.md) | Branches, commits, PRs, contribution workflow |
| [Live app](https://cse110-sp26-group1.github.io/cse110-sp26-group1/html/login.html) | Deployed UI |

---

## Wiki sections

Use the **sidebar** for full navigation. Quick entry points:

### Getting Started
New to the codebase? Start with [[Getting Started]], then [[Prerequisites]] and [[Backend Setup]].

### Architecture
How the product is designed: [[Architecture]] → [[Product Overview]], [[Database]], [[Request Flow]], [[ADR and Decisions]].

### Implementation
- **Backend:** [[Backend Setup]] — Worker, D1, auth, [[Routing]], [[Backend Testing]]
- **Frontend:** [[Frontend]] — structure, API integration, styling, [[Frontend Testing]]

### API Reference
HTTP endpoints by resource: [[Issues]], [[Teams]], [[Invites]], [[Agents]], [[LLM]].

### Operations
[[CI/CD]] → [[Semantic Versioning/Changelog]].

---

## What belongs in the wiki vs the repo

| Wiki | Repository |
| ---- | ---------- |
| Architecture, backend/frontend deep dives, API docs, CI/CD | `USER-GUIDE.md`, `CONTRIBUTING.md`, ADRs |

When you change behavior, update the relevant **wiki page** and, if needed, **code or ADR in the same PR cycle** so docs do not drift. This practice would have certainly helped us if we employed it, so we suggest it for future maintainers.

---

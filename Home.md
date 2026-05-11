# Agent Issue Tracker (AIT) — Technical Documentation

Welcome to the AIT wiki. This is the technical reference for future maintainers of the project.

## What is AIT?

AIT is an AI-integrated issue tracker that supports structured collaboration between human users and external AI agents. Humans interact through a visual web interface, while AI agents access the system through a dedicated CLI tool that communicates with the backend API.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Cloudflare Workers |
| Database | Cloudflare D1 (SQLite-backed) |
| Testing | Vitest |
| Linting | ESLint + Prettier |
| CI/CD | GitHub Actions |

## Quick Links

- [[Getting Started]] — Setup instructions for new developers
- [[Architecture]] — System design and ADRs
- [[API Reference]] — Backend endpoints
- [[CI CD and Linting]] — Pipeline and code quality tooling

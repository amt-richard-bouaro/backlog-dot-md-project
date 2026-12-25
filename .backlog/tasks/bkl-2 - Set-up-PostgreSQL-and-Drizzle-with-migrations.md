---
id: BKL-2
title: Set up PostgreSQL and Drizzle with migrations
status: To Do
assignee: []
created_date: '2026-12-25T05:08:53Z'
labels:
  - auth
  - infra
  - database
milestone: m-0
dependencies:
  - BKL-1
references:
  - src/app.module.ts
documentation:
  - doc-1
decisions:
  - decision-4
priority: high
type: chore
ordinal: 2000
workflow_history:
  - at: '2026-12-25T05:08:53Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Auth needs persistent storage for users and sessions, and `@nestjs/authentication` will not start in production with its in-memory store. The project has no database yet, so this task lays down the shared database layer that later features will use too.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A `docker-compose.yml` starts PostgreSQL locally, and the README says how to run it
- [ ] #2 `@nestjs/drizzle` is registered with the connection URL from config
- [ ] #3 Drizzle migrations live in the repo, with npm scripts to generate and apply them
- [ ] #4 The app fails to start with a clear error when the database is unreachable
- [ ] #5 E2E tests run against a disposable test database
<!-- AC:END -->

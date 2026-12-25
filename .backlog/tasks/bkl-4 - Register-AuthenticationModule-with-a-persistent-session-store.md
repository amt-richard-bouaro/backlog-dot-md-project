---
id: BKL-4
title: Register AuthenticationModule with a persistent session store
status: To Do
assignee: []
created_date: '2026-12-25T05:08:53Z'
labels:
  - auth
milestone: m-0
dependencies:
  - BKL-3
references:
  - src/app.module.ts
  - src/app.controller.ts
documentation:
  - doc-1
decisions:
  - decision-1
  - decision-2
  - decision-3
priority: high
type: feature
ordinal: 4000
workflow_history:
  - at: '2026-12-25T05:08:53Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
This turns on authentication for the whole app: a global guard that requires a signed-in user on every route, backed by sessions stored in Postgres. Until this lands, no route is protected. The sample routes must be marked public explicitly so nothing breaks silently.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `AuthenticationModule.forRootAsync()` is registered in the root module with session TTLs from config (14 days absolute, 2 days idle by default)
- [ ] #2 Sessions are stored in Postgres through the Drizzle authentication store, with its tables added by a migration
- [ ] #3 A route with no decorator returns 401 to a request without a session
- [ ] #4 The sample `GET /` route is marked `@Public()` and still returns 200
- [ ] #5 The app starts with `NODE_ENV=production` (no in-memory store warning or refusal)
<!-- AC:END -->

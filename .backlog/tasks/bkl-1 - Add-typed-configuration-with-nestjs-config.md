---
id: BKL-1
title: Add typed configuration with @nestjs/config
status: To Do
assignee: []
created_date: '2026-12-25T05:08:19Z'
updated_date: '2026-12-25T05:08:59Z'
field_updated_at:
  content: '2026-12-25T05:08:59.232Z'
labels:
  - auth
  - infra
milestone: m-0
dependencies: []
references:
  - src/main.ts
  - src/app.module.ts
documentation:
  - doc-1
priority: high
type: chore
ordinal: 1000
workflow_history:
  - at: '2026-12-25T05:08:19Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Auth needs settings that differ per environment: the database URL, session TTLs, mail transport, and the public app URL used in emailed links. The app reads no configuration yet. Validating it at startup turns a missing or wrong value into a clear boot error rather than a failure on the first request.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `@nestjs/config` is registered globally and loads `.env` in development
- [ ] #2 Environment variables are validated with a Standard Schema library (e.g. Zod) at startup, and a missing required value stops the app with a message naming it
- [ ] #3 `.env.example` lists every variable with a safe placeholder and a one-line comment
- [ ] #4 `PORT` comes from config and still defaults to 3000
- [ ] #5 A unit test covers valid and invalid configuration
<!-- AC:END -->

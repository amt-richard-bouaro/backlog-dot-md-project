---
id: BKL-10
title: Set up outgoing email with @nestjs/mail
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - infra
  - email
milestone: m-0
dependencies:
  - BKL-1
documentation:
  - doc-1
priority: medium
type: chore
ordinal: 10000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Email verification and password reset both send links by email. The app cannot send email yet. Development and tests must not send real mail.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `@nestjs/mail` is registered with SMTP settings from config
- [ ] #2 Local development sends to a catcher (e.g. Mailpit in Docker Compose) where messages can be read in a browser
- [ ] #3 Tests use an in-memory transport and can assert on sent messages
- [ ] #4 A plain-text and HTML template layout exists for auth emails
<!-- AC:END -->

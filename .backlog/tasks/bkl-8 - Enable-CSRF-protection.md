---
id: BKL-8
title: Enable CSRF protection
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - security
milestone: m-0
dependencies:
  - BKL-6
references:
  - src/main.ts
documentation:
  - doc-1
decisions:
  - decision-2
priority: high
type: feature
ordinal: 8000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Session cookies are sent automatically by the browser, so a malicious site could make a signed-in user submit requests. The package blocks cross-origin unsafe requests from using the cookie, and Nest 12.1+ adds `app.enableCsrfProtection()` on top.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `app.enableCsrfProtection()` is enabled in `main.ts`
- [ ] #2 A cross-origin POST with a valid session cookie is rejected
- [ ] #3 A same-origin POST with a valid session cookie is accepted
- [ ] #4 The README notes what a frontend must do (same-site hosting, any required header) to pass the check
<!-- AC:END -->

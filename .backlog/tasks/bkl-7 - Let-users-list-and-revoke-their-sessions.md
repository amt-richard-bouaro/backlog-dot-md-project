---
id: BKL-7
title: Let users list and revoke their sessions
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - api
milestone: m-0
dependencies:
  - BKL-6
documentation:
  - doc-1
decisions:
  - decision-2
priority: medium
type: feature
ordinal: 7000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
If a laptop is lost or a password leaks, a user needs to end sessions on other devices without waiting for them to expire. This is also what password reset relies on to cut off an attacker.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `GET /auth/sessions` lists the current user sessions with created and last-used times, marking the current one
- [ ] #2 `DELETE /auth/sessions/:id` revokes one of your own sessions, and returns 404 for a session that is not yours
- [ ] #3 `POST /auth/sign-out-everywhere` revokes all of your sessions, including the current one
- [ ] #4 E2E tests cover listing, revoking one and revoking all
<!-- AC:END -->

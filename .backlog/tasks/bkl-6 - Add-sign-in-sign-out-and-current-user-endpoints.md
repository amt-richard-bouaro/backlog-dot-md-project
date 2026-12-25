---
id: BKL-6
title: Add sign-in, sign-out and current-user endpoints
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - api
milestone: m-0
dependencies:
  - BKL-4
documentation:
  - doc-1
decisions:
  - decision-1
  - decision-2
priority: high
type: feature
ordinal: 6000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Existing users need to sign back in, sign out, and let the client ask who is signed in. Failed sign-ins must look the same whether the email exists or not, so attackers cannot use them to discover accounts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `POST /auth/sign-in` is public, checks email and password through `SignInService`, and sets the session cookie on success
- [ ] #2 A wrong password and an unknown email both return the same 401 response
- [ ] #3 `POST /auth/sign-out` ends the current session, and the old cookie no longer authenticates
- [ ] #4 `GET /auth/me` returns the current user (no password hash) and 401 without a session
- [ ] #5 E2E tests cover sign-in success and failure, sign-out and me
<!-- AC:END -->

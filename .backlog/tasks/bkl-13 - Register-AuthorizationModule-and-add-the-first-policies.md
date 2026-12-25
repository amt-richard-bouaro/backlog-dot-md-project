---
id: BKL-13
title: Register AuthorizationModule and add the first policies
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - authorization
milestone: m-0
dependencies:
  - BKL-6
references:
  - src/app.module.ts
documentation:
  - doc-1
decisions:
  - decision-1
  - decision-3
priority: medium
type: feature
ordinal: 13000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Being signed in is not the same as being allowed. With the global authorization guard on, every route must declare who may call it, so new routes fail closed. Roles are checked inside policies, per decision-3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `AuthorizationModule` is imported after `AuthenticationModule` in the root module
- [ ] #2 Every existing route declares `@Can(...)`, `@Can.Anyone()` or `@Public()`, and the startup log lists no unexpectedly denied handlers
- [ ] #3 A `UserPolicy` lets a user read their own profile and lets an admin read any user
- [ ] #4 An unauthenticated request to a protected route gets 401 and a forbidden one gets 403
- [ ] #5 Unit tests cover the policy and an E2E test covers a 403
<!-- AC:END -->

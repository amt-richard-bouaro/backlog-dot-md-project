---
id: BKL-3
title: Add users table and UsersService
status: To Do
assignee: []
created_date: '2026-12-25T05:08:53Z'
labels:
  - auth
  - database
milestone: m-0
dependencies:
  - BKL-2
documentation:
  - doc-1
decisions:
  - decision-4
priority: high
type: feature
ordinal: 3000
workflow_history:
  - at: '2026-12-25T05:08:53Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Authentication needs somewhere to keep accounts: email, password hash, whether the email is verified, and a role for later authorization. Other features will look users up through one service instead of querying the table directly.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A `users` table has id (UUID), email (unique, case-insensitive), password hash, email verified timestamp (nullable), role (`user` or `admin`, default `user`), and created/updated timestamps, added by a migration
- [ ] #2 `UsersService` can create a user, find by id and find by email, with email matched case-insensitively
- [ ] #3 Password hashes are never returned by any public method or serializer
- [ ] #4 Unit tests cover create, lookups and the duplicate email error
<!-- AC:END -->

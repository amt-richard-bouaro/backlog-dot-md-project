---
id: BKL-5
title: Add sign-up endpoint
status: To Do
assignee: []
created_date: '2026-12-25T05:08:53Z'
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
priority: high
type: feature
ordinal: 5000
workflow_history:
  - at: '2026-12-25T05:08:53Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
People need a way to create an account. Sign-up is where bad input, weak passwords and duplicate emails arrive first, and its error responses must not reveal more than they need to.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `POST /auth/sign-up` is public and accepts email and password, validated with a Standard Schema pipe
- [ ] #2 Passwords shorter than 12 characters or longer than 128 are rejected with 400
- [ ] #3 The password is stored hashed with the package `PasswordHasher`
- [ ] #4 A successful sign-up creates the user, starts a session (sets the session cookie) and returns the user without the password hash
- [ ] #5 Signing up with an email that already exists returns 409 and creates nothing
- [ ] #6 E2E tests cover success, invalid input and duplicate email
<!-- AC:END -->

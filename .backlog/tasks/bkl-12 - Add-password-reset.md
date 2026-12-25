---
id: BKL-12
title: Add password reset
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - api
  - email
milestone: m-0
dependencies:
  - BKL-6
  - BKL-10
documentation:
  - doc-1
decisions:
  - decision-1
priority: medium
type: feature
ordinal: 12000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Users who forget their password are locked out today. The reset flow must not reveal which emails have accounts, and a successful reset must cut off anyone else who had the old password.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `POST /auth/password-reset` is public and always returns 202, sending a reset link only when the email belongs to an account
- [ ] #2 `POST /auth/password-reset/confirm` accepts the token and a new password that meets the sign-up rules
- [ ] #3 A successful reset revokes all of the user existing sessions and earlier reset links
- [ ] #4 An expired, used or unknown token returns 400
- [ ] #5 E2E tests cover request for known and unknown emails, confirm, and old sessions being revoked
<!-- AC:END -->

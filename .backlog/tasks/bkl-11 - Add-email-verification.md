---
id: BKL-11
title: Add email verification
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - api
  - email
milestone: m-0
dependencies:
  - BKL-5
  - BKL-10
documentation:
  - doc-1
decisions:
  - decision-1
priority: medium
type: feature
ordinal: 11000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Without verification anyone can sign up with someone else address, and password reset emails would go to whoever typed it. Verified email also lets later features restrict sensitive routes with `@Authenticate({ verifiedEmail: true })`.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Sign-up sends a verification email with a link that is valid for 24 hours
- [ ] #2 `POST /auth/verify-email` is public, accepts the token from the link and sets the user email verified timestamp
- [ ] #3 An expired, used or unknown token returns 400 and changes nothing
- [ ] #4 `POST /auth/verify-email/resend` sends a new link to a signed-in unverified user
- [ ] #5 E2E tests cover verifying, a bad token and resend
<!-- AC:END -->

---
id: BKL-9
title: Rate-limit authentication endpoints
status: To Do
assignee: []
created_date: '2026-12-25T05:08:54Z'
labels:
  - auth
  - security
milestone: m-0
dependencies:
  - BKL-5
  - BKL-6
documentation:
  - doc-1
priority: medium
type: feature
ordinal: 9000
workflow_history:
  - at: '2026-12-25T05:08:54Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sign-in, sign-up and password reset can be hammered to guess passwords, enumerate accounts or flood inboxes. A per-IP limit on those routes makes that slow and noisy without affecting normal use.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `@nestjs/throttler` is registered, with limits from config
- [ ] #2 Sign-in, sign-up, password reset and verification resend allow at most 5 requests per minute per IP by default
- [ ] #3 Requests over the limit get 429 with a `Retry-After` header
- [ ] #4 Other routes are not throttled by this change
- [ ] #5 An E2E test shows the sixth sign-in attempt in a minute gets 429
<!-- AC:END -->

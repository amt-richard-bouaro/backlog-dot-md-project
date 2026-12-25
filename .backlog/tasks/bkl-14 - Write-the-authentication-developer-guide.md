---
id: BKL-14
title: Write the authentication developer guide
status: To Do
assignee: []
created_date: '2026-12-25T05:08:55Z'
labels:
  - auth
  - docs
milestone: m-0
dependencies:
  - BKL-7
  - BKL-8
  - BKL-9
  - BKL-11
  - BKL-12
  - BKL-13
documentation:
  - doc-1
decisions:
  - decision-1
  - decision-2
  - decision-3
priority: low
type: docs
ordinal: 14000
workflow_history:
  - at: '2026-12-25T05:08:55Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Once the core flows work, other developers need to add routes without weakening auth. The overview (doc-1) describes the plan; this guide describes how to work with what was actually built.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 A Backlog doc explains how to make a route public, require a verified email, read the current user, and add a policy and ability
- [ ] #2 The guide shows how to run the database and mail catcher locally and how auth works in E2E tests
- [ ] #3 doc-1 is updated to match what was built and links to the guide
<!-- AC:END -->

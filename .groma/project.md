---
type: Groma Project
title: backlog-dot-md
groma:
  profile: architecture
description: NestJS backend service, currently the stock starter app
---

This repository holds one NestJS HTTP API. Today it is the scaffold Nest generates: the app starts, listens on `PORT` (3000 by default) and serves one sample route, `GET /`, which returns "Hello World!". It has no database, configuration loading, authentication or external integrations yet.

Planned work is tracked in Backlog.md: milestone **Authentication** (m-0) adds configuration, PostgreSQL through Drizzle, users, session-based sign-in and policy-based authorization. Those parts are not on this map because they do not exist in the code yet.

Development tooling is left off the map: Vitest unit tests (`src/**/*.spec.ts`), e2e tests (`test/`) and their `vitest.config*.ts` files.

---
id: decision-4
title: Store users and auth state in PostgreSQL through Drizzle
date: '2026-12-25T05:08:01Z'
status: proposed
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
The project has no database yet. `@nestjs/authentication` keeps sessions, refresh tokens and MFA state in memory until a store is registered, and refuses to start with in-memory sessions when NODE_ENV=production. Users need a table too. The docs show stores for Drizzle (`DrizzleAuthenticationStore`) and TypeORM.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Use PostgreSQL with `@nestjs/drizzle` and Drizzle migrations for the users table and the authentication store. Run Postgres locally with Docker Compose.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- This is the first database in the project, so this choice also governs later features.
- Drizzle schemas are plain TypeScript and fit the ESM-only setup; migrations are checked into the repo.
- Contributors need Docker (or a local Postgres) to run the app and the e2e tests.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- TypeORM: also documented, more familiar to many Nest users, decorator-heavy entity classes.
- Redis for sessions plus Postgres for users: faster session reads, but two stores to run before we need the speed.
- SQLite: simplest locally, but not what we would run in production.
<!-- SECTION:ALTERNATIVES:END -->


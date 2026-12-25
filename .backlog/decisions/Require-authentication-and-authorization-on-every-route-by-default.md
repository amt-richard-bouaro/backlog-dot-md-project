---
id: decision-3
title: Require authentication and authorization on every route by default
date: '2026-12-25T05:08:01Z'
status: proposed
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
A route that forgets a guard is open to everyone, and the mistake is silent. Both Nest auth packages register global guards that deny by default.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Keep both global guards. Every route is authenticated unless marked `@Public()`, and every authenticated route needs `@Can(Policy, ability)` or `@Can.Anyone()`. Review each `@Public()` and `@Can.Anyone()` in code review. Put role checks inside policies, not in a separate roles guard. Put checks on individual records in services, using `AuthorizationService`.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- New routes fail closed until someone decides who may call them.
- The startup log lists denied handlers; treat new entries there as review items.
- Health checks and other public endpoints need an explicit `@Public()`.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- Allow by default and add guards per route: less ceremony, but one missing decorator exposes data.
<!-- SECTION:ALTERNATIVES:END -->


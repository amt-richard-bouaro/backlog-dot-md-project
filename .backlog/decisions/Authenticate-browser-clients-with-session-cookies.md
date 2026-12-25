---
id: decision-2
title: Authenticate browser clients with session cookies
date: '2026-12-25T05:08:01Z'
status: proposed
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
Auth state has to travel with every request. The two options in `@nestjs/authentication` are cookie sessions (its default) and JWT bearer tokens. Tokens kept in browser storage can be stolen by XSS, and short-lived JWTs need refresh logic to revoke access.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Use the default cookie sessions (`__Host-sid`, HttpOnly, Secure, SameSite=Lax, stored hashed server-side) with an absolute TTL of 14 days and an idle TTL of 2 days. Enable CSRF protection. Add JWT bearer tokens only when a non-browser client (mobile app, third-party API) needs them, as a separate decision.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- Sign-out and "sign out everywhere" revoke access immediately.
- Each request reads the session store, so the store must be persistent and fast.
- The `__Host-` cookie needs HTTPS; local development must run behind HTTPS or use the package dev settings.
- The frontend must be same-site with the API, or cross-origin requests will ignore the cookie.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- JWT access + refresh tokens: stateless reads, suited to mobile or third-party clients; revocation waits for expiry or needs a denylist.
<!-- SECTION:ALTERNATIVES:END -->


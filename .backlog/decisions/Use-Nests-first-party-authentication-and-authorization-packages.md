---
id: decision-1
title: Use Nest's first-party authentication and authorization packages
date: '2026-12-25T05:08:00Z'
status: proposed
---
## Context

<!-- SECTION:CONTEXT:BEGIN -->
The app needs sign-up, sign-in, protected routes and permission checks. Nest 12 ships `@nestjs/authentication` (sessions, JWT, OIDC, passkeys, MFA, password reset, email verification, scrypt hashing) and `@nestjs/authorization` (policy classes). Building on Passport or hand-rolled guards would mean writing and securing those pieces ourselves.
<!-- SECTION:CONTEXT:END -->

## Decision

<!-- SECTION:DECISION:BEGIN -->
Use `@nestjs/authentication` for identity and `@nestjs/authorization` for permissions. Use its built-in `PasswordHasher` (scrypt at OWASP parameters, rehash on sign-in) for passwords. Do not add Passport, `@nestjs/jwt`, bcrypt or argon2.
<!-- SECTION:DECISION:END -->

## Consequences

<!-- SECTION:CONSEQUENCES:BEGIN -->
- Less security-sensitive code of our own; upgrades follow Nest releases.
- `AuthenticationModule` must be imported before `AuthorizationModule` in the root module, or every check sees a guest.
- The packages are new; check the docs at https://docs.nestjs.com/security/authentication.md and https://docs.nestjs.com/security/authorization.md rather than older Passport-based tutorials.
<!-- SECTION:CONSEQUENCES:END -->

## Alternatives

<!-- SECTION:ALTERNATIVES:BEGIN -->
- Passport strategies with `@nestjs/passport` and `@nestjs/jwt`: widely known, but we would own session storage, refresh rotation, reset and verification flows.
- An external identity provider (Auth0, Cognito, Keycloak): less code, but adds a vendor and cost; can still be added later through the package OIDC support.
<!-- SECTION:ALTERNATIVES:END -->


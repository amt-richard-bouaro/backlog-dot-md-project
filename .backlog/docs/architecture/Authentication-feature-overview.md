---
id: doc-1
title: Authentication feature overview
created_date: '2026-12-25T05:08:13Z'
labels:
  - auth
  - architecture
---
# Authentication feature overview

What the auth feature covers, how its parts fit together, and the order they are built in. Implementation details live on the tasks in milestone **Authentication** (m-0); the how-to guide for developers is written when the core flows are done.

## Governing decisions

- decision-1: use `@nestjs/authentication` and `@nestjs/authorization`, with the built-in scrypt `PasswordHasher`.
- decision-2: browser clients use session cookies (14-day absolute TTL, 2-day idle TTL) with CSRF protection.
- decision-3: every route is authenticated and authorized unless it opts out with `@Public()` or `@Can.Anyone()`.
- decision-4: users and auth state are stored in PostgreSQL through Drizzle.

All four are **proposed**. Accept them before implementation starts; if one is rejected, update the affected tasks.

## Scope

In scope:

- Email and password sign-up, sign-in, sign-out and current-user lookup.
- Listing and revoking your own sessions, and signing out everywhere.
- Email verification and password reset, sent by email.
- Rate limiting and CSRF protection on auth endpoints.
- Policy-based authorization with a user role (`user` or `admin`).

Out of scope for now (each would need its own task or decision):

- Social sign-in (Google, GitHub, Microsoft) through OIDC.
- Passkeys, magic links and TOTP two-factor authentication.
- JWT bearer tokens for non-browser clients.
- An admin UI for managing users.

## Planned HTTP endpoints

| Method and path | Access | Purpose |
| --- | --- | --- |
| `POST /auth/sign-up` | Public | Create an account and start a session |
| `POST /auth/sign-in` | Public | Check email and password, start a session |
| `POST /auth/sign-out` | Signed in | End the current session |
| `GET /auth/me` | Signed in | Return the current user |
| `GET /auth/sessions` | Signed in | List your sessions |
| `DELETE /auth/sessions/:id` | Signed in | Revoke one of your sessions |
| `POST /auth/sign-out-everywhere` | Signed in | Revoke all your sessions |
| `POST /auth/verify-email` | Public | Confirm an email address from the emailed link |
| `POST /auth/verify-email/resend` | Signed in | Send a new verification link |
| `POST /auth/password-reset` | Public | Request a reset link (always answers 202) |
| `POST /auth/password-reset/confirm` | Public | Set a new password from the reset link |

The packages provide services (`SignInService`, `SessionService`, `EmailVerificationService`, `PasswordResetService`); the controllers above are ours.

## Build order

1. Foundation: configuration, then the database, then the users module.
2. Wire `AuthenticationModule` with a persistent store, deny by default.
3. Core flows: sign-up, sign-in/sign-out/me, session management.
4. Hardening: CSRF and rate limiting.
5. Email flows: mail transport, then verification and password reset.
6. Authorization: `AuthorizationModule`, roles and the first policies.
7. Developer guide.

Run `backlog task list -m m-0` for the current tasks and `backlog task flow -m m-0` for what is ready.

---
type: C4 Actor
title: API client
status: stable
groma:
  id: api-client
---

Any program that sends HTTP requests to the API: a frontend, a script or a test such as the e2e suite. The repository does not yet say who the real clients are; today a client can only call the sample greeting route, without signing in.

## Relationships

| Source | Target | Description | Technology |
| --- | --- | --- | --- |
| [API client](api-client.md "api-client") | [src/app.controller.ts](../../src/app.controller.ts) | Requests the greeting | HTTP GET / |

---
type: C4 Component
title: App bootstrap
status: stable
groma:
  id: app-bootstrap
  parent: http-api
  code:
    - scanner: typescript
      file: src/app.module.ts
      symbol: AppModule
    - scanner: typescript
      file: src/main.ts
  technology: NestFactory, @Module
description: Starts the server and wires the root module
---

Where the application comes together. `main.ts` creates the Nest app from `AppModule` and listens on the `PORT` environment variable, defaulting to 3000. `AppModule` is the root module: it lists every controller and provider the app runs, and new feature modules are added to its `imports`.

Today it registers only the greeting endpoint. It imports no other modules and sets no global configuration, guards or app-wide options.

## Relationships

| Source | Target | Description | Technology |
| --- | --- | --- | --- |
| [src/app.module.ts](../../../../../../src/app.module.ts) | [src/app.controller.ts](../../../../../../src/app.controller.ts) | Registers the route | Nest module registration and DI |

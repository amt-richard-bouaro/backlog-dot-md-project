---
type: C4 Container
title: HTTP API
status: stable
groma:
  id: http-api
  parent: backlog-dot-md
  technology: NestJS 12, Express, Node.js 24, TypeScript (ESM)
description: NestJS application serving HTTP on PORT
---

The one deployable application in the repository. `nest build` compiles `src/` to `dist/`, and `node dist/main` (or `npm run start`) runs it as a single Node.js process.

It uses the Express HTTP adapter (`@nestjs/platform-express`) and is an ES module project: relative imports end in `.js`. Requests enter through Nest controllers registered by the root module. There is no global guard, pipe or middleware, so every route is currently open to any caller.

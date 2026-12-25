---
type: C4 Component
title: Greeting endpoint
status: stable
groma:
  id: greeting-endpoint
  parent: http-api
  code:
    - scanner: typescript
      file: src/app.controller.ts
      symbol: AppController
    - scanner: typescript
      file: src/app.service.ts
      symbol: AppService
  technology: Nest controller and injectable service
description: Sample GET / route returning "Hello World!"
---

The sample route the Nest scaffold generates. `AppController` handles `GET /` and returns the string from `AppService.getHello()`, which is the constant "Hello World!".

It has no input, state or dependencies beyond the injected service. It is the only route in the app and is covered by the unit test `src/app.controller.spec.ts` and the e2e test `test/app.e2e-spec.ts`.

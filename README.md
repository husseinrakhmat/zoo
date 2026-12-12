# Zoo API — NestJS Fundamentals

A small REST API I built while learning how NestJS is organized: modules, controllers, services and dependency injection.

**Stack:** NestJS 11 · TypeScript · Jest

## Endpoints
| Method | Route | Module |
|---|---|---|
| GET | `/cat` | CatModule |
| GET | `/cat/greet` | CatModule |
| GET | `/dog` | DogModule |
| GET | `/dog/greet/:id` | DogModule (route parameter) |
| POST | `/dog/edit` | DogModule (request body) |

## Project structure
```
src/
  cat/            # CatModule: controller + service + unit tests
  dog/            # DogModule: controller + service + unit tests
  app.module.ts   # root module that imports both
test/             # end-to-end test setup
```

## Run
```bash
npm install
npm run start:dev   # http://localhost:3000
npm test            # unit tests
npm run test:e2e    # end-to-end tests
```

## What I learned
How NestJS splits an app into feature modules, how services are injected into controllers, how to read route parameters and request bodies, and how to unit test controllers and services with Jest.

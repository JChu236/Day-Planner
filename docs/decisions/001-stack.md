# 001: Technology stack

Date: 2026-12-02
Status: Accepted

## Context

I'm building Day Planner as a solo project to learn full-stack development
and to be able to explain the concepts (authentication, SQL, testing, CI,
deployment) in job interviews. It also needs to be a real product I use
myself, so it has to support user logins, cloud-synced data, automated tests
on every push, and use from both a phone and a laptop. The stack needs to be
common in industry, teach concepts rather than hide them, and be realistic
for one person to build.

## Decision

- Frontend: React + TypeScript, built with Vite
- Backend: C# with ASP.NET Core Web API
- Database: PostgreSQL, run locally with Docker Compose
- Data access: Dapper (hand-written SQL)
- Auth: hand-rolled registration and login with BCrypt and cookie sessions
- Tests: xUnit (backend), Vitest (frontend)
- CI: GitHub Actions
- Editor: VS Code

## Alternatives considered

| Choice | Alternative | Why not |
|---|---|---|
| C# / ASP.NET Core | Node + NestJS | One language would be simpler, but I want enterprise-style architecture practice |
| Dapper | EF Core | An ORM hides the SQL I'm trying to learn |
| Cookie sessions | JWT, Auth0 | A service hides how auth works; JWT adds complexity I don't need yet |
| PostgreSQL | SQLite, MongoDB | Postgres is the industry standard and teaches real SQL |
| Web app | Native mobile app | One codebase, no app store, and mobile work doesn't serve my goals |

## Why

- **C# and ASP.NET Core:** It gives me a structured, strongly typed backend
  (controllers, services, dependency injection) that matches what many
  enterprise and consultancy employers use, and the patterns transfer to Java.
- **Dapper:** One of my goals is to learn SQL properly. Writing the queries
  myself means I see exactly what runs and can check it with EXPLAIN.
- **Hand-rolled cookie auth:** Building registration, password hashing and
  sessions once teaches how they work, which a hosted service would hide. Cookies
  are simple and httpOnly cookies can't be read by JavaScript.
- **PostgreSQL:** It is the industry standard, and it supports the concepts I
  want to practise: constraints, indexes, timestamptz and window functions.
- **Web app:** One codebase works on my phone and laptop, and there is no app
  store to deal with, so I can use it myself quickly.
- **React + TypeScript:** Very common in job listings, and TypeScript catches
  mistakes early.

## Trade-offs

- **Two languages (C# and TypeScript):** More context switching than a
  TypeScript-only stack, and I can't share types between frontend and backend
  automatically.
- **Dapper:** More boilerplate than an ORM, and I have to write and maintain
  every query and mapping by hand.
- **Hand-rolled auth:** More work and easier to get wrong than a tested library
  or service, so I need good tests around it and careful handling of passwords
  and cookies.
- **Cookie sessions:** Less suited to a future mobile app or other clients than
  JWT would be.
- **Web app only:** No native notifications or device features, and push
  notifications will be limited until I add PWA support.

## Revisit when

- I add a mobile app (reconsider JWT, and possibly React Native).
- The Dapper code becomes very repetitive (consider EF Core for simple CRUD).
- I need features that are risky to hand-roll, such as password reset or
  social login (consider a library or auth service).
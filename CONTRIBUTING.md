# Contributing

These are the rules I follow on this project, even though I'm the only developer.

## Git workflow

- `main` is always working. Nothing is pushed straight to it.
- One branch per piece of work, named by type and topic: `feat/register-endpoint`, `fix/login-error`, `docs/spec-update`, `test/task-privacy`.
- Open a pull request into `main` for every branch, even when working alone.
- A pull request can only be merged when CI is green.
- Keep branches small and short-lived (ideally one user story or less).
- Delete the branch after merging.

## Issues and pull requests

- Each GitHub Issue is one user story, titled like `US-5: Create a task`.
- Each branch and pull request links to its Issue (`Closes #12` in the PR description).
- I read my own diff on GitHub before merging.

## Commit messages

Format: `type: short description in the present tense`

| Type | Use for |
|---|---|
| feat | A new feature |
| fix | A bug fix |
| test | Adding or changing tests |
| docs | Documentation only |
| refactor | Code change that doesn't alter behaviour |
| chore | Tooling, config, dependencies |

Examples:

- `feat: add task creation endpoint`
- `fix: reject duplicate emails on register`
- `test: cover cross-user task access`

Commit small and often. Each commit should do one thing.

## Definition of done

A user story is done when:

- Its acceptance criteria in `docs/spec.md` are met
- Each criterion has a passing automated test (or a noted manual check)
- CI is green
- The pull request is merged into `main`

## Testing

- Every new endpoint gets at least one test for success and one for failure.
- Every acceptance criterion in `docs/spec.md` should map to at least one test.
- Bug fixes start with a test that reproduces the bug.
- Run all tests locally before pushing.

## Code style

- C#: follow the default .NET conventions (PascalCase for types and methods, camelCase for locals). Use `dotnet format`.
- TypeScript: ESLint and Prettier, with settings committed to the repo.
- SQL: lowercase `snake_case` for tables and columns, keywords in UPPERCASE.
- No commented-out code, no unused variables.

## Database

- Schema changes are always a new numbered migration file. Never edit a migration that has already run.
- Every query that touches tasks filters by the logged-in user's id.

## Secrets and configuration

- No secrets in the repo. Connection strings and keys go in environment variables.
- A `.env.example` file lists the variable names (without values). *(Add in Phase 2.)*

## Documentation

- When a significant choice is made, add a short note in `docs/decisions/`.
- Update `docs/spec.md` when scope changes, and note why.

## Folder structure

- `frontend/`: React + TypeScript app
- `backend/`: ASP.NET Core API and tests
- `docs/`: spec, schema notes, decision records
- `.github/workflows/`: CI

## Getting started

*(Add in Phase 2, once the project runs. It will cover: starting Postgres with Docker Compose, running the API, running the frontend, and running the tests.)*
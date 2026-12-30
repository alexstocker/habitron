# ADR 0002: Docker-first frontend development baseline

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

The HABITRON host environment does not provide a Node.js runtime. The inherited
3Dash project uses npm, a committed `package-lock.json`, Vite and a Node 20 CI
baseline.

Development and build tooling must be reproducible without requiring maintainers
to install Node globally.

## Decision

- Use Docker for frontend development and build commands.
- Use Node.js 20 with the active package manager conventions from the inherited
  project.
- Preserve `package-lock.json`; do not migrate to pnpm or yarn.
- Use `npm ci` for reproducible dependency installation.
- Run development, build and future test/lint commands inside the container.
- Keep host Node.js installation optional rather than a repository requirement.
- Define the containerized baseline when the inherited source and manifest are
  present; this ADR does not require copying Node tooling into the empty
  current source baseline.

## Alternatives considered

- Installing Node.js on the development host.
- Migrating to pnpm or yarn.
- Introducing a separate frontend toolchain or runtime.

These alternatives are not selected.

## Consequences

- Reproducible frontend commands depend on Docker availability.
- Existing npm scripts and the upstream lockfile remain authoritative.
- A repository Dockerfile and Compose service can be added as source
  implementation, without changing application dependencies.
- Host-specific Node version differences are avoided.

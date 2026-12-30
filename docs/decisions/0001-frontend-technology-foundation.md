# ADR 0001: Preserve the frontend technology foundation

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

HABITRON is based on the existing 3Dash application. Replacing its frontend framework or 3D engine would create avoidable migration work and risk losing existing visualization functionality.

## Decision

Retain the existing technology foundation:

- React
- TypeScript
- Vite
- Babylon.js

Use the versions already present in the inherited project until a separately justified upgrade is approved.

## Alternatives considered

- Migrating the 3D engine to Three.js.
- Replacing React with another frontend framework.
- Rebuilding the application from scratch.

These alternatives are not selected.

## Consequences

- Existing 3Dash functionality can be evaluated and retained incrementally.
- New development must fit the approved foundation.
- Any future proposal to replace one of these technologies requires explicit maintainer approval and a separate decision.

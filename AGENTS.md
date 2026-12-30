# HABITRON — Agent Instructions

## 1. Project identity

**Product:** HABITRON  
**Category:** Interactive 3D Smart Building Digital Twin  
**Tagline:** Enter Your Habitat.

HABITRON is intended to provide an interactive spatial representation of buildings, floors, rooms, devices, sensors and automation actors. The 3D environment is a primary user interface for understanding, monitoring and controlling the building.

The repository is based on the 3Dash project:

- Upstream repository: https://github.com/Kdcius/3Dash_webapp
- Preserve upstream history, attribution, copyright notices and license obligations where applicable.
- Verify the actual license files and notices in the imported source before redistribution. Do not assume or change licensing.

## 2. Fixed technology decisions

The following choices are approved and must not be replaced without explicit maintainer approval:

- React
- TypeScript
- Vite
- Babylon.js

Do not migrate to another frontend framework, language, build system or 3D engine. In particular, do not introduce Three.js as an alternative rendering engine.

Use the versions and conventions already present in the repository unless a task explicitly authorizes an upgrade.

## 3. Current state and target direction

The inherited application contains Home Assistant-specific functionality. Preserve existing behavior while the codebase is being understood.

The intended direction is to make HABITRON independent of any single home-automation or IoT platform. Potential integrations include Home Assistant, OpenRemote, MQTT, KNX and Modbus.

**OpenRemote is a candidate, not an approved dependency or final backend decision.**

The long-term architecture should separate:

1. 3D presentation and interaction.
2. Building and spatial information.
3. Device/asset models and application logic.
4. Backend and IoT integrations.
5. Persistence, configuration and identity/access management.

The rendering layer must not depend directly on a particular IoT platform's API or entity model.

## 4. Working rules

- Inspect the existing implementation before changing it.
- Prefer small, reviewable, incremental changes.
- Preserve working functionality unless the task explicitly requires a change.
- Work only within the assigned scope.
- Do not perform opportunistic or broad refactoring.
- Do not add dependencies without a concrete need; explain material additions.
- Follow existing project conventions before introducing new ones.
- Use TypeScript types appropriately; avoid `any` unless justified and contained.
- Keep UI components, domain logic and integration code appropriately separated.
- Do not introduce speculative features or abstractions for hypothetical requirements.
- Do not silently change approved architectural decisions.
- Do not modify licensing, copyright notices or upstream attribution.

## 5. Before substantial implementation

For work beyond a small localized fix:

1. Inspect relevant files, dependencies and data flows.
2. Identify the affected modules and likely side effects.
3. State the proposed approach and scope.
4. Identify assumptions, risks and unresolved decisions.
5. Implement the smallest coherent change.

If the task is ambiguous or conflicts with these instructions, ask the maintainer rather than inventing requirements.

Architectural changes must be proposed explicitly. Record approved decisions as Architecture Decision Records (ADRs) in `docs/decisions/`.

## 6. Code quality and security

- Keep code readable, maintainable and consistent with the existing codebase.
- Handle errors deliberately; do not silently swallow failures.
- Avoid unnecessary global state and duplicated logic.
- Consider performance with large 3D scenes and frequent telemetry updates.
- Treat imported 3D assets, configuration and external data as untrusted input.
- Validate data at trust boundaries.
- Never commit credentials, tokens, private keys or production secrets.
- Do not weaken authentication, authorization or security controls to simplify development.
- Do not log secrets or sensitive user data.

## 7. Testing and validation

After a change, run the relevant checks that are available in the repository, such as:

- Existing tests.
- TypeScript/type checks.
- Linting and formatting checks.
- Production build.
- Relevant manual browser checks.

First inspect `package.json` and project documentation to determine the actual commands. Do not invent commands or add testing frameworks without approval.

Report checks accurately. Distinguish tests that passed, failed, were not run, or could not be run. Never claim a build or test succeeded unless it was executed.

Do not change or weaken tests merely to make an implementation pass.

## 8. Documentation

Keep documentation aligned with the actual implementation.

Document:
- Module responsibilities and important data flows.
- Public interfaces and domain models.
- Configuration and environment variables.
- Integration behavior.
- Setup, development and deployment procedures.
- Significant architectural decisions.

Clearly label proposed or planned functionality. Do not describe unimplemented features as existing capabilities.

## 9. Agent completion report

At the end of each task, report:

- Summary of the work.
- Files created, changed or removed.
- Important implementation or architectural choices.
- Dependencies added, removed or updated.
- Checks executed and their results.
- Known limitations and follow-up work.

## 10. Scope discipline

Unless explicitly assigned, do not:

- Replace React, TypeScript, Vite or Babylon.js.
- Rewrite the 3D rendering implementation.
- Remove Home Assistant integration.
- Implement or select a new backend.
- Introduce a database, message broker or deployment platform.
- Reorganize the entire repository.
- Change licensing or remove upstream notices.
- Add unrelated features.

If you discover a larger issue, document it and propose a separate task.

**Primary objective:** Evolve the inherited 3Dash codebase into HABITRON through controlled, verifiable steps while preserving its useful functionality and approved technology foundation.

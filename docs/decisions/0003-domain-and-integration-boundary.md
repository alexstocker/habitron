# ADR 0003: HABITRON-owned domain and integration boundary

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

The inherited 3Dash application directly uses Home Assistant entity IDs, state
objects, domains and service names across React, Babylon.js and configuration
code. HABITRON must remain able to support additional IoT platforms.

OpenRemote and other platforms remain candidates and are not selected backend
dependencies.

## Decision

- Define and depend on HABITRON-owned application interfaces for:
  - devices and assets;
  - measurements and telemetry;
  - reported state;
  - requested or desired state;
  - command requests and outcomes;
  - connection status;
  - history queries.
- Keep platform-specific types, authentication, transport and service vocabulary
  behind integration adapters.
- Preserve Home Assistant as the first adapter implementation.
- Implement demo and simulation behavior against the same integration interface.
- Keep Babylon.js and React presentation code platform-neutral.
- Introduce the boundary incrementally rather than rewriting the rendering
  implementation.

## Minimal domain concepts

The first implementation may use small, concrete interfaces rather than a large
building model:

- `Device`
- `Measurement`
- `ReportedState`
- `Command`
- `CommandResult`
- `ConnectionStatus`

Building, floor and room models may remain configuration concepts until the first
end-to-end mapping is proven.

## Alternatives considered

- Continuing to pass Home Assistant `entity_id` and state objects through UI and
  scene modules.
- Selecting OpenRemote as the first backend.
- Creating a complete backend-independent schema before validating a vertical
  slice.

These alternatives are not selected.

## Consequences

- A platform adapter must translate between Home Assistant and HABITRON concepts.
- 3Dash behavior can be preserved while direct platform coupling is reduced.
- Babylon.js code can consume telemetry and visual-state values without importing
  Home Assistant state types.
- A later backend adapter can be added without changing rendering code.

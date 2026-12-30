# HABITRON

**Interactive 3D Smart Building Digital Twin**  
*Enter Your Habitat.*

HABITRON aims to make a building's spatial model the primary interface for understanding, monitoring and controlling its spaces, devices and environmental data.

## Project status

**Early development / codebase evaluation.**

HABITRON is based on the [3Dash](https://github.com/Kdcius/3Dash_webapp) project. The initial objective is to establish a reproducible baseline, understand the inherited implementation and progressively evolve it into an extensible application.

The following technology choices are fixed:

- React
- TypeScript
- Vite
- Babylon.js

The backend and IoT integration architecture have not yet been selected. OpenRemote and other platforms are candidates for evaluation, not established dependencies.

## Intended capabilities

The longer-term product vision includes:

- Interactive 3D building, floor and room visualization.
- Navigation, rotation, zoom and selection.
- Spatially located sensors, actors and equipment.
- Live device status and telemetry.
- Device control and automation integration.
- Energy consumption and historical data.
- Support for multiple buildings and IoT backends.

These are product objectives, not a claim that all capabilities are currently implemented.

## Repository guide

- `AGENTS.md` — instructions and constraints for coding agents.
- `docs/VISION.md` — product purpose, goals and scope.
- `docs/ARCHITECTURE.md` — current-state investigation and target architectural principles.
- `docs/ROADMAP.md` — staged development plan.
- `docs/DEVELOPMENT.md` — baseline and local development procedure.
- `docs/decisions/` — approved Architecture Decision Records.

The inherited source tree is intentionally left in place until it has been inspected and documented.

## Getting started

Setup and run instructions will be finalized after the initial repository audit. Start with `docs/DEVELOPMENT.md` and inspect the existing `package.json` scripts before running commands.

## Upstream and licensing

HABITRON is based on the 3Dash project. See the upstream repository and preserve all applicable upstream notices and license obligations. Check the license files and dependency notices in this repository before redistributing modified binaries or source.

## Contributions and automated agents

Read [`AGENTS.md`](AGENTS.md) before making changes. Keep changes incremental, scoped and verifiable.

# HABITRON — Roadmap

This roadmap is deliberately staged. Each phase should produce a verifiable result before the next phase expands the scope.

## Phase 0 — Repository and baseline audit

**Status:** Read-only upstream analysis complete; inherited source import remains open.

- Establish the HABITRON repository from the 3Dash source.
- Preserve upstream history, license and notices.
- Add project instructions and documentation.
- Inspect source structure and dependencies.
- Identify current features and Home Assistant coupling.
- Install dependencies using the repository's existing package manager and lockfile.
- Run the existing checks and production build.
- Record baseline commands, results and known issues.

**Exit criteria:** A reproducible baseline and a source-code architecture report.

**Current result:** The upstream 3Dash commit was inspected and the architecture,
dependency and Home Assistant coupling findings were recorded in a technical
report. The HABITRON repository has not yet imported the inherited source, so
source-level baseline commands and the Docker implementation remain pending.

## Phase 1 — Understand and stabilize the inherited application

- Document the React application structure.
- Document Babylon.js scene lifecycle and model-loading pipeline.
- Document configuration and persistence.
- Document current Home Assistant communication and entity mapping.
- Identify fragile or tightly coupled areas.
- Fix only verified baseline blockers necessary for continued development.

**Exit criteria:** The team can explain the principal data flows and safely make small changes.

## Phase 2 — Define HABITRON domain and integration boundaries

**Status:** Initial boundary decisions accepted; implementation pending source import.

- Define building, floor, room and spatial-object concepts.
- Define device identity, capabilities and telemetry semantics.
- Define reported state, desired state and command outcomes.
- Design an integration interface independent of Home Assistant.
- Decide how existing Home Assistant functionality will be preserved during transition.

**Exit criteria:** Reviewed domain concepts and interface proposal; no backend migration assumed.

## Phase 3 — Backend evaluation and proof of concept

Evaluate OpenRemote and relevant alternatives against documented requirements.

If OpenRemote is selected:
- Prove asset/device mapping.
- Prove telemetry delivery.
- Prove command execution and confirmation.
- Prove authentication and authorization.
- Prove the required deployment and persistence model.

**Exit criteria:** A documented backend decision supported by a working, limited proof of concept.

## Phase 4 — First HABITRON vertical slice

Deliver one end-to-end use case:

- Load one building model.
- Map one spatial object to one device.
- Display live device status and a measurement.
- Issue one supported command.
- Display the confirmed result or a clear failure/pending state.

**Exit criteria:** A working end-to-end demonstration with tests and documented limitations.

## Phase 5 — Core product capabilities

Potential scope:
- Multiple floors and rooms.
- More device types and capabilities.
- Device details and telemetry panels.
- Historical measurements.
- Energy monitoring.
- Alarms and notifications.
- Building/model configuration.

Prioritize based on validated user requirements.

## Phase 6 — Productization

Potential scope:
- User and role management.
- Multiple buildings and installations.
- Model import and mapping workflows.
- Responsive desktop/tablet/mobile experience.
- PWA evaluation.
- Deployment, backup, upgrades and observability.
- Security and performance hardening.

## Visual identity

The HABITRON visual identity can evolve alongside the technical work, but should not destabilize the baseline or distract from the first end-to-end vertical slice.

## Roadmap governance

- Keep tasks small and testable.
- Do not start a later phase while its prerequisites remain unresolved.
- Reassess priorities when audits or prototypes reveal new information.
- Record material architectural decisions as ADRs.

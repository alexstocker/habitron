# HABITRON — Architecture

## 1. Purpose

This document records the approved technology foundation, the architectural direction and the questions that must be answered by inspecting the inherited 3Dash codebase.

It intentionally distinguishes known decisions from proposed architecture.

## 2. Approved technology foundation

| Area | Decision |
|---|---|
| UI framework | React |
| Language | TypeScript |
| Build tooling | Vite |
| 3D engine | Babylon.js |

These are fixed unless the maintainer explicitly approves a change.

The exact versions, state-management approach, routing, styling system, testing tools and package manager must be established from the existing repository before changes are proposed.

Approved decisions:

- Dockerized Node 20 is the frontend development and build baseline (ADR 0002).
- HABITRON-owned device, state, measurement and command concepts form the
  integration boundary (ADR 0003).
- Home Assistant remains the initial adapter; OpenRemote remains a candidate.
- Browser-only credential storage is a transitional limitation, not a production
  credential architecture (ADR 0004).

## 3. Starting point

HABITRON is based on 3Dash. The inherited application includes Home Assistant-specific integration.

The first engineering task is to map the actual implementation:
- Application entry points and component hierarchy.
- Babylon.js scene creation, lifecycle and disposal.
- Model loading, asset formats and model configuration.
- Picking, object metadata and interaction events.
- Home Assistant authentication, API and entity handling.
- State management and persistence.
- Build, test and deployment processes.

Do not infer the current architecture from the product description alone. Record findings from source code.

## 4. Target logical architecture

The intended separation is:

```text
HABITRON
│
├── Presentation
│   ├── React application shell
│   ├── Building and floor navigation
│   ├── Device details and controls
│   └── Monitoring and analytics views
│
├── Spatial experience
│   ├── Babylon.js scene lifecycle
│   ├── Model and asset loading
│   ├── Picking and selection
│   ├── Spatial object metadata
│   └── Visual state representation
│
├── Application/domain layer
│   ├── Buildings, floors and rooms
│   ├── Devices and capabilities
│   ├── Telemetry and measurements
│   ├── Commands and reported state
│   └── Permissions and configuration
│
├── Integration boundary
│   ├── Backend API client
│   ├── Real-time event client
│   └── Backend-specific adapters
│
└── External systems
    ├── Candidate IoT platform(s)
    ├── MQTT and field protocols
    └── Device and building systems
```

This is a logical target, not a mandate to create all these packages or modules immediately. The implementation should follow the existing codebase and evolve incrementally.

## 5. Critical separation: geometry and device data

Building geometry and IoT/device information must be independently managed.

- The 3D model describes geometry and visual structure.
- The spatial/domain model describes buildings, floors, rooms, locations and relationships.
- The device model describes identity, capabilities, state and measurements.
- A mapping associates a spatial object with a domain object or device.

Do not make Babylon.js mesh names the sole source of truth for device identity or business logic. Mesh identifiers may be used as mapping keys, but mappings should be explicit and maintainable.

## 6. Device and telemetry semantics

The domain model should eventually distinguish:

- Device identity and type.
- Capabilities and supported commands.
- Reported state from the physical system.
- Desired state or requested command.
- Command outcome and confirmation.
- Telemetry values, units and timestamps.
- Availability and data freshness.
- Physical/spatial location.

A command being sent must not be represented as proof that the physical device changed state. The UI should show pending, confirmed, failed or unknown outcomes as appropriate.

Telemetry should preserve units, timestamps and source information. Historical storage and retention strategy remain open decisions.

## 7. Backend and integration strategy

The frontend should depend on HABITRON-owned interfaces rather than directly on one IoT platform's data model.

Potential backend candidates:
- OpenRemote.
- Home Assistant.
- MQTT-based services.
- Other building automation systems such as KNX or Modbus through suitable gateways or adapters.

OpenRemote is a candidate for evaluation, not a selected backend.

Before selecting a backend, compare:
- Device and asset modelling.
- Protocol and integration support.
- Command and state semantics.
- Real-time event delivery.
- Historical telemetry.
- Authentication and authorization.
- API stability and documentation.
- Deployment and operational requirements.
- Licensing and community health.

Do not introduce a database, message broker or backend framework until the requirements and candidate platform evaluation justify it.

## 8. Real-time communication

The target application needs a reliable way to receive state and telemetry updates and to issue commands.

The transport is not yet selected. Evaluate existing APIs and event mechanisms before introducing a new WebSocket or MQTT client.

The design must account for:
- Reconnection and resubscription.
- Duplicate or out-of-order events.
- Stale data.
- Unit and timestamp consistency.
- Command acknowledgement and timeout.
- Authorization failures.
- Connection status visibility.

## 9. 3D performance and lifecycle

Babylon.js scene and resource lifecycle must be managed deliberately.

Pay particular attention to:
- Engine and scene creation/disposal.
- React component mounting and unmounting.
- Model loading and failure handling.
- Texture, material and mesh resource disposal.
- Large scenes and model complexity.
- Efficient updates when telemetry changes.
- Avoiding unnecessary React renders or full scene rebuilds.
- Camera and interaction behavior on touch devices.

Do not rebuild the entire 3D scene for routine sensor updates.

## 10. Security and permissions

Device control is security-sensitive. The eventual design must enforce authorization at the backend, not merely hide controls in the frontend.

Imported models and configuration must be treated as untrusted input. Credentials must not be stored in source control or exposed through client-side configuration.

Authentication, roles, permissions and deployment security are open design topics pending requirements.

## 11. Open architectural questions

These questions require investigation or an explicit decision:

1. Which parts of 3Dash can be retained without major modification?
2. How is Home Assistant coupled to the rendering and UI layers?
3. What is the existing model configuration and object-mapping format?
4. Is OpenRemote a suitable backend foundation?
5. Should HABITRON expose its own backend/API or initially use a thin adapter over an existing platform?
6. Where should building models and configuration be stored?
7. What are the required user, role and multi-building models?
8. Which telemetry history and retention requirements apply?
9. Which model formats are required initially?
10. What deployment environments must be supported?

Record decisions in `docs/decisions/` once they are approved.

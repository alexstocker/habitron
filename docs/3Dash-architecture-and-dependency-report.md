# 3Dash Technical Architecture and Dependency Report

## Snapshot

- Upstream: https://github.com/Kdcius/3Dash_webapp
- Commit: `6c5e405b2117bd30fb5627786a2038353bc7790c`
- Commit date: 2026-08-24
- Commit subject: `chore: bump addon version to 1.2.9`
- License: Apache-2.0 in the upstream `LICENSE`
- No upstream `NOTICE` file was present in the snapshot.
- Analysis was read-only. The HABITRON working tree was not modified.

## Executive summary

3Dash is a browser-only React application built with TypeScript, Vite and Babylon.js. It is deployable as a GitHub Pages PWA or as a Home Assistant add-on containing a static build behind Nginx.

The application has a useful demo/simulation mode and a functioning Babylon.js scene, but Home Assistant is coupled into both the application domain and rendering flow. The safest first implementation step is to introduce HABITRON-owned domain types and an integration adapter while retaining the existing 3Dash UI and scene behavior unchanged.

## Application architecture

### Entry and routing

- `src/main.tsx` creates the React root, uses `HashRouter`, and registers the PWA service worker.
- `src/App.tsx` owns theme, demo, simulation and camera providers.
- Routes:
  - `/` renders the dashboard.
  - `/editor` lazily renders the configuration editor.
  - `/onboarding` lazily renders setup/import/onboarding.
- Onboarding is required when persisted configuration is incomplete unless demo or simulation mode is active.

### Main composition

`src/pages/Dashboard/Dashboard.tsx` is the central application controller. It combines:

- Babylon.js scene and engine lifecycle
- model loading and camera state
- Home Assistant connection and entity state
- light, display, tube and shadow resource maps
- side-panel and modal state
- weather, sun and render settings
- command handling
- persistence coordination

The dashboard is currently too large to be treated as a thin presentation shell. It is the most important refactoring target because it bridges spatial, domain and integration concerns.

### Babylon.js subsystem

Key modules:

- `src/babylon/SceneManager.ts`: engine, scene, camera, lights, glow/highlight layers and disposal.
- `src/babylon/ModelLoader.ts`: GLB loading, millimeter scaling, bounding boxes, cartoon materials and shadow casters.
- `src/babylon/LightMeshFactory.ts`: mapped light meshes, point lights and hitboxes.
- `src/babylon/DisplayMeshFactory.ts`: dynamic wall display textures and conditional rendering.
- `src/babylon/TubeMeshFactory.ts`: network/measurement tube geometry and particle animation.
- `src/babylon/EdgeOutline.ts`: enhanced edge post-processing.
- `src/babylon/GroundGrid.ts`, `SunController.ts`, `WeatherEffects.ts`: environment rendering.

Scene disposal is explicit in `SceneManager.dispose()`. The dashboard also disposes generated meshes and resources during model/configuration changes. Routine telemetry should not rebuild the whole scene; it currently updates resource maps and textures incrementally.

### Spatial-to-device mapping

The current mapping is configuration-based rather than based on a formal building model:

- lights use `entityId` plus position, shape and hitbox configuration
- displays use entity sources plus a wall position and normal
- tubes use sensor entity IDs
- side-panel cards use entity IDs
- remote and mode features use additional entity IDs

This is practical for 3Dash but fragile as a HABITRON building model. Mesh names and GLB structure are not the identity source. The explicit configuration entity IDs are the de facto spatial mapping keys.

## Persistence and configuration

- `config` is stored in `localStorage`.
- Render, connection and appearance settings are sectioned under `settings` in `localStorage`.
- The GLB model is stored in IndexedDB under database `appart3d`.
- A short-lived entity cache is stored in `sessionStorage`.
- Pending simulation/demo state is stored in `localStorage`.
- ZIP backup/restore combines configuration, settings and model data.
- Legacy settings keys are migrated into the sectioned settings format.

There is no server-side persistence or identity system. This is appropriate for an initial browser application but must be separated from the long-term integration boundary.

## Home Assistant coupling

### Direct WebSocket transport

`src/services/haWebSocket.ts` implements Home Assistant-specific:

- WebSocket URL construction
- `auth_required` / `auth` / `auth_ok` / `auth_invalid`
- `subscribe_events`
- `get_states`
- `call_service`
- `history/history_during_period`
- ping/pong reconnect detection
- pending-request and timeout handling

The class exposes a generic-looking `HALike` interface, and demo mode implements that interface. This is already a useful adapter seam, but the interface still reflects transport and command concepts without a separate domain model.

### Entity state model

`HAState` in `src/types/index.ts` contains:

- `entity_id`
- `state`
- `attributes`

The dashboard stores these objects directly in a central state map and passes them through Babylon.js display and React modal code. This leaks Home Assistant state shape into the spatial and UI layers.

### Command coupling

Command calls are distributed through the dashboard and components:

- toggle, brightness, color temperature and RGB
- fan percentage
- climate temperature and HVAC mode
- script press
- remote button calls

Many calls include Home Assistant domain names and service names directly. The UI therefore knows the transport-specific vocabulary for control operations.

### Initial state and realtime flow

The live connection:

1. creates a WebSocket
2. authenticates with a long-lived access token
3. subscribes to `state_changed`
4. requests all initial states
5. forwards state changes to dashboard callbacks
6. updates the entity cache and all mapped spatial/UI resources

The dashboard is responsible for applying entity changes to lights, displays, tubes, cards and modal state. It also keeps pending command feedback and stops that feedback when a matching state event arrives.

### Demo/simulation coupling

`DemoHAConnection` implements `HALike`, so it is an existing substitute-adapter pattern. However, it also recreates Home Assistant state and service behavior internally, including HA entity IDs and service semantics.

### History

`haHistoryApi.ts` uses a Home Assistant history RPC and caches results for 60 seconds. `DisplayModal.tsx` consumes the resulting `HAHistoryPoint` values. This is the clearest history-adapter separation opportunity.

### Configuration/editor coupling

- `EntityPicker` and entity cache names are HA-specific.
- `ConfigEditor` creates a second `HAConnection` to populate entities.
- The onboarding setup stores HA URL, port and token.
- Types and labels describe HA entities and domains throughout the app.

### Security observations

- The long-lived access token is sent to the browser and stored in `localStorage`.
- This is the inherited browser-only architecture, not a server credential-proxy design.
- `exportBackup()` serializes the complete settings object, including the token, even though import comments claim the export strips it.
- The add-on is a static Nginx service; no backend authorization boundary exists.
- Model and configuration JSON are unvalidated local input.

## Dependency report

### Runtime dependencies

| Dependency | Purpose |
|---|---|
| React 18.3.1 | UI framework |
| React DOM 18.3.1 | Browser rendering |
| React Router DOM 6.28.1 | Hash routing |
| Babylon.js core 7.37.2 | 3D engine and scene |
| Babylon.js loaders 7.37.2 | GLB/glTF loading |
| Babylon.js materials 7.54.3 | Engine materials |
| JSZip 3.10.1 | Backup ZIP handling |
| Lucide React 0.577.0 | Icons |
| react-grid-layout 2.2.2 | Side-panel grid |
| dnd-kit 6.3.1 family | Drag-and-drop primitives |

### Build and deployment dependencies

- Vite 6.4.1
- Vite React plugin 4.3.4
- vite-plugin-pwa 1.2.0
- TypeScript 5.7.2
- npm lockfile
- Node 20 in both GitHub Actions workflows
- Home Assistant add-on base image and Nginx
- GitHub Pages deployment

### Available checks

The package manifest defines only:

- `npm run dev`
- `npm run build`
- `npm run preview`

There are no package scripts for linting or tests. The TypeScript configuration is strict, but no test framework or test script is present.

The CI workflows build the SPA and either deploy it to GitHub Pages or package it into a Home Assistant add-on. The environment has no host Node/npm, and Docker was specified as the intended development route, so no host-level build was executed during this read-only audit.

## Decoupling opportunities

### 1. Add a HABITRON integration interface

Replace direct Home Assistant imports in UI/scene code with an adapter interface modeled around HABITRON concepts:

- connection status
- asset or entity identity
- latest reported state
- attributes and measurements
- supported capabilities
- command requests
- history queries
- subscriptions

Keep `HALike` only as an internal or compatibility interface initially.

### 2. Separate reported state from configuration

Introduce domain values such as `DeviceState`, `Measurement`, `CommandOutcome`, `Availability` and `TimestampedValue`. Preserve:

- reported state
- requested state
- pending/confirmed/failed outcome
- unit and timestamp
- availability/freshness

Do not represent the entity ID alone as the complete device identity.

### 3. Rename or isolate HA-specific types

Move `HAState`, `HASettings`, `HAStateAttributes`, `HAHistoryPoint` and entity-picker models behind an integration or adapter module. Presentation components should receive platform-neutral types.

### 4. Split the dashboard controller

Create smaller application boundaries for:

- scene lifecycle
- spatial model loading
- device state application
- command dispatch
- configuration persistence
- connection setup

The dashboard can remain the composition root, but should not continue to own every subsystem.

### 5. Formalize building and mapping models

Define explicit building, floor, room and spatial-object records. Add explicit mappings from model objects or configured coordinates to HABITRON devices. A future multiple-device/multi-building implementation will otherwise remain tied to flat entity-ID lists.

### 6. Centralize command semantics

Replace direct `domain + service + entityId` calls with typed operations such as:

- toggle
- set brightness
- set color
- set climate temperature
- set HVAC mode
- execute action

The Home Assistant adapter can translate these operations into `call_service` messages.

### 7. Add credential separation

For the first browser-only vertical slice, at minimum:

- fix backup export to exclude or explicitly encrypt credentials
- document local credential exposure
- add backup import/export tests

Before a production backend is selected, evaluate a backend-for-frontend or integration service so long-lived platform credentials are not distributed to every browser.

### 8. Introduce tests before broad refactoring

There is no existing test suite. Start with adapter and domain tests that use fake implementations, plus scene lifecycle tests if a suitable browser test environment is approved. Do not add a framework merely to satisfy test existence.

## First development decisions to make

The following decisions are recommended as the next approved ADR sequence.

1. **Inheritance/import strategy**
   - Decide whether HABITRON will preserve 3Dash history during import or start from an imported source snapshot.
   - This is a repository operation, not an application architecture decision.

2. **Docker development baseline**
   - Standardize Node 20 development/build containers because host Node is not part of the chosen environment.
   - Preserve npm and `package-lock.json`.
   - Define whether Docker Compose is needed for frontend-only development or only for build automation.

3. **Domain/integration boundary**
   - Approve a minimal `Device`, `Measurement`, `ReportedState`, `Command`, `CommandResult` and `ConnectionStatus` model.
   - Keep backend names out of spatial rendering and UI components.

4. **Integration interface**
   - Approve an initial adapter contract and retain a Home Assistant implementation.
   - The demo implementation should also implement the adapter contract rather than maintaining separate HA-shaped logic.

5. **State semantics**
   - Decide whether the UI uses separate reported/desired/pending states immediately or only in the first vertical slice.
   - The documentation already requires this distinction; 3Dash does not fully implement it.

6. **Building and mapping model**
   - Decide whether to introduce explicit building/floor/room objects now or keep a configuration-only mapping for the first controlled slice.
   - Avoid a large schema migration before the first end-to-end device mapping is proven.

7. **Credential and backup policy**
   - Treat the backup token export mismatch as a blocker for credential safety.
   - Decide whether browser-only credential storage remains an intentional inherited limitation or is removed in the next phase.

8. **Backend selection**
   - Keep OpenRemote and all backend alternatives unselected.
   - Preserve Home Assistant as the first adapter implementation.

## Recommended next implementation slice

Implement the smallest read-only decoupling proof:

1. Add platform-neutral state types.
2. Add an integration adapter interface.
3. Wrap the existing Home Assistant WebSocket client.
4. Map initial states and live state changes into the neutral types.
5. Keep Babylon.js and React behavior unchanged.
6. Add one fake adapter test or existing tool equivalent only after the Docker baseline is agreed.

Do not migrate the backend, add a database, move the source tree, or reorganize the whole repository during this step.

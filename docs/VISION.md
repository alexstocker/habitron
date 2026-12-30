# HABITRON — Product Vision

## 1. Product statement

HABITRON is an **Interactive 3D Smart Building Digital Twin**.

It presents a building as an explorable, interactive spatial environment. Users should be able to navigate the building, select rooms and physical devices, understand their current state, inspect measurements and issue permitted control commands.

**Tagline:** Enter Your Habitat.

## 2. Core idea

The 3D model is not decorative content placed beside a conventional dashboard. It is the primary spatial interface.

A user should be able to select a device in its physical context and understand, at a glance:

- What the object is.
- Where it is located.
- Its current operational state.
- Which measurements it provides.
- Which actions are available.
- Relevant history, alerts and energy information.

## 3. Product principles

1. **Spatial first:** Information is presented in the context of buildings, floors, rooms and locations.
2. **Interactive:** Relevant model objects can be selected and acted upon.
3. **Live:** Device state and telemetry should update without requiring a page reload.
4. **Platform independent:** The product should not be permanently tied to one automation vendor.
5. **Understandable:** Status, warnings and measurements must remain legible; visual effects must not obscure information.
6. **Extensible:** New device types, integrations and visualization modes should be addable without rewriting the core.
7. **Trustworthy:** The UI must distinguish reported state, desired state, stale data and unavailable devices.

## 4. Intended capabilities

### Spatial environment
- Buildings, floors, rooms and zones.
- Interactive 3D models.
- Camera navigation, selection and contextual views.
- Visibility controls, floor isolation and cutaway views.
- Model-to-building element mapping.

### Devices and assets
- Sensors, switches, lights, covers, meters and other equipment.
- Device metadata and physical location.
- State, availability and supported actions.
- Mapping between spatial objects and logical devices.

### Monitoring and analytics
- Live sensor values.
- Temperature, humidity, presence and environmental data.
- Power and energy measurements.
- Historical charts, trends and summaries.
- Alarms and notifications.

### Control and automation
- Device commands and feedback.
- Clear indication of command progress and confirmed state.
- Integration with external automation systems.
- Authorization-aware controls.

### Administration
- Building and floor management.
- Model import and asset mapping.
- Device and integration configuration.
- User, role and permission management.

## 5. Intended users and environments

The initial product direction is a browser-based application suitable for desktop, tablet and mobile use. The precise deployment model, user roles and multi-building requirements remain to be validated.

HABITRON should avoid assuming that every installation is a private home. The underlying concepts should also accommodate other small and medium-sized buildings.

## 6. Visual identity

The desired visual direction is inspired by futuristic digital environments: dark surfaces, precise geometry, restrained luminous accents and a distinctive wireframe aesthetic.

The interface must prioritize usability and accessibility:
- Use glow and colour to convey meaning, not as decoration everywhere.
- Do not communicate status through colour alone.
- Keep labels, values and controls readable.
- Provide usable non-3D navigation and accessible alternatives where practical.

The visual direction must be original and must not copy protected logos, assets or distinctive artwork from existing entertainment franchises.

## 7. Non-goals for the initial phase

- Replacing the inherited 3D engine.
- Building a complete building-design or BIM authoring suite.
- Implementing every industrial protocol immediately.
- Creating a microservice architecture before there is a demonstrated need.
- Reimplementing an existing IoT platform without first evaluating it.
- Adding speculative features before the core user experience is validated.

## 8. Product success criteria

The initial product should demonstrate that a user can:

1. Load a building model.
2. Navigate and inspect its spaces.
3. Select a mapped device in the 3D scene.
4. View its metadata, status and sensor values.
5. Issue a supported command through an integration.
6. See the resulting reported state or a clear indication that confirmation is pending or unavailable.

These criteria describe a target milestone, not necessarily the current state.

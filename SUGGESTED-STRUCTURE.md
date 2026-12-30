# Suggested repository structure

The structure below is a target for documentation and future organization, not an instruction to move the inherited source immediately.

```text
habitron/
├── AGENTS.md
├── README.md
├── LICENSE                 # Preserve/verify upstream licensing; do not replace blindly
├── NOTICE                  # Preserve applicable upstream and third-party notices
├── CHANGELOG.md            # Add when release/change tracking begins
├── package.json            # Existing project manifest
├── <existing lockfile>     # Keep the upstream package manager and lockfile
├── src/                    # Preserve inherited 3Dash layout initially
├── public/                 # Existing public assets, if present
├── docs/
│   ├── VISION.md
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   ├── DEVELOPMENT.md
│   └── decisions/
│       ├── README.md
│       └── 0001-frontend-technology-foundation.md
└── ...
```

Possible later source organization, only after the code audit:

```text
src/
├── app/                    # Application shell, routing, providers
├── features/               # User-facing feature modules
├── components/             # Shared React UI components
├── spatial/                # Babylon.js scene, models, picking, selection
├── domain/                 # Building, room, device and telemetry concepts
├── integrations/           # Backend-specific adapters
├── services/               # Application services and API clients
├── state/                  # Shared application state
├── types/                  # Shared TypeScript types
└── assets/                 # Application-owned assets
```

Do not create empty folders or move files simply to match this proposal. Adopt the structure only when there is a concrete implementation need.

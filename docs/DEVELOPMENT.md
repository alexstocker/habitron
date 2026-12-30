# HABITRON — Development Guide

## 1. Initial setup

HABITRON inherits its development setup from 3Dash. Do not assume package-manager commands, runtime versions or scripts without inspecting the repository.

The current approved baseline is Docker-first. Node.js 20 and npm run inside the
development/build container; Node.js should not be required on the host. Preserve
the inherited npm lockfile. ADR 0002 records this decision.

Before installing dependencies, inspect:

- `package.json`
- The committed lockfile (`pnpm-lock.yaml`, `package-lock.json` or `yarn.lock`, if present)
- `.nvmrc`, `.node-version` or `engines` declarations, if present
- Existing README and contribution instructions
- Existing environment example files

Use the package manager corresponding to the committed lockfile. Do not regenerate or replace the lockfile with a different package manager.

After the inherited source is present, add a repository Dockerfile and Compose
service that perform the following against the source manifest:

```text
node:20
npm ci
npm run dev / npm run build / future lint or test script
```

Do not add host Node.js installation instructions or regenerate a lockfile as
part of the Docker baseline. Use the existing npm lockfile exactly.

## 2. Establish the baseline

Record the following in the initial audit report:

- Operating system and Node.js version.
- Package manager and version.
- Dependency installation command.
- Development-server command.
- Type-check and lint commands, if defined.
- Test command, if defined.
- Production-build command.
- Result and relevant output for each command.
- Any required environment variables or external services.

Do not commit local secrets or real credentials.

## 3. Local configuration

If environment variables are required, document their names and safe example values in an example file such as `.env.example`.

Never put real credentials, access tokens, private keys or production endpoints in committed files.

## 4. Development workflow

1. Start from a clean working tree.
2. Read `AGENTS.md` and the relevant documentation.
3. Inspect the affected implementation.
4. Make a focused change.
5. Run relevant checks.
6. Review the final diff for unrelated changes and accidental secrets.
7. Report what changed and what was verified.

## 5. 3D development

When modifying Babylon.js functionality, consider:
- Scene and engine lifecycle.
- Model loading and error handling.
- Mesh/material/texture disposal.
- Interaction and picking behavior.
- Performance with larger models.
- Touch and pointer input.
- Effects of frequent telemetry updates.

Avoid full scene reconstruction for ordinary state changes.

## 6. Baseline audit output

The initial audit should create or update a report covering:
- Repository and dependency structure.
- Application entry points.
- Rendering and model-loading pipeline.
- Home Assistant integration points.
- Configuration and persistence.
- Existing tests and build checks.
- Known blockers and risks.
- Recommended small next steps.

Do not make broad source changes as part of the audit.

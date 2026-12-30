# ADR 0004: Transitional browser credential policy

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

The inherited 3Dash browser application stores a Home Assistant long-lived
access token in localStorage and sends it directly from the browser. It also
exports settings in backup archives.

This is a browser-only inherited limitation and is not an approved production
credential architecture.

## Decision

- Preserve the current browser-only Home Assistant behavior during the initial
  transition.
- Do not add or reproduce long-lived credentials in source control or sample
  configuration.
- Remove platform credentials from exported backup archives or require an explicit
  credential-redaction policy before backup export is considered safe.
- Ensure backup import cannot silently replace existing credentials from an
  untrusted archive.
- Document browser credential exposure and obtain a separate approved decision
  before introducing a production backend or credential proxy.
- Prefer a backend-for-frontend, integration service or platform-native session
  mechanism for future credential handling.

## Alternatives considered

- Encrypting a stored browser token with local-only browser secrets.
- Storing the token in an environment variable that is exposed to static frontend
  bundles.
- Continuing to export settings and credentials unchanged.

These alternatives are not selected.

## Consequences

- The initial adapter may continue to require local browser credential setup.
- Backup behavior needs a focused implementation and tests before broad
  redistribution.
- Authorization and credential enforcement cannot be considered production-ready
  until a backend boundary is selected.

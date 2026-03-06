# Security and Compliance

Last updated: 2026-03-06  
Version reference: **1.9.16**

## Security Posture Summary

- Local-first architecture
- No backend upload pipeline
- No tracking/telemetry export for roadmap features
- Required and optional permissions are policy-checked

## Automated Security Controls

Blocking security checks in CI:
- `scripts/check-security-policies.mjs`
  - denies obvious external network patterns in `src/`
- `scripts/check-network-sinks.mjs`
  - AST-based sink checks for `fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`
  - strict allowlist for approved callsites
- `scripts/check-manifest-permissions.mjs`
  - enforces required/optional permission baseline
- `npm audit --omit=dev --audit-level=high`

## Static and Runtime Validation

- CodeQL enabled for JavaScript
- Manifest security assertions tested (`tests/manifest-security.test.mjs`)
- Accessibility/isolation HTML contract tested (`tests/accessibility-contract.test.mjs`)

## Permission Governance

Required permissions:
- `activeTab`
- `scripting`
- `storage`
- `tabs`
- `offscreen`
- `unlimitedStorage`
- `contextMenus`

Optional permissions:
- `downloads`

Permission rationale source:
- `docs/chrome-web-store-permissions.md`

## Compliance and Legal

- License: MIT
- Security baseline includes:
  - Dependabot alerts and update automation
  - Code scanning (CodeQL)
  - Protected-branch merge gates

## Hardening Backlog

- Expand sink checks with stricter call-context classification.
- Add richer accessibility/keyboard behavior assertions beyond static HTML contract.
- Add long-session memory regression checks for capture and history-heavy workloads.

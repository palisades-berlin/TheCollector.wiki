# Governance and Quality Gates

Last updated: 2026-03-06  
Version reference: **1.9.16**

## Repository Governance

- License: MIT (`LICENSE`)
- Contribution policy: `CONTRIBUTING.md`
- Code ownership: `.github/CODEOWNERS`
- Architecture decisions: `docs/adr/0001..0003`

## Branch Protection (main)

Enforced settings:
- Required status checks:
  - `Analyze (javascript) (javascript)`
  - `quality`
  - `integration`
  - `stability`
  - `performance`
  - `e2e_smoke`
  - `visual_parity`
- 1 required approving review
- Required code owner review
- Require approval of latest push
- Dismiss stale reviews
- Enforce admins
- Require conversation resolution

## CI Gates (Release Blocking)

Quality job:
- `npm run lint`
- `npm run test:unit`
- `npm run test:coverage`
- `npm run test:coverage:runtime`
- `npm run test:coverage:preview-export`
- `npm run test:security-policy`
- `npm run format:check`

Additional blocking jobs:
- `integration`
- `stability`
- `performance`
- `e2e_smoke`
- `visual_parity`
- `CodeQL`

Packaging:
- Runs only after all quality gates pass.
- Verifies release zip excludes dev artifacts.

## Operational Runbooks

- Developer and release workflow: `docs/dev-workflow.md`
- Rollback procedure: `docs/release-rollback.md`

## Policy Notes

- Figma is the UX/UI source of truth.
- Roadmap feature policy is local-only and no-tracking.
- Tier gating is hierarchical and hide-only.

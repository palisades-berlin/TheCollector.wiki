# THE Collector — Product + Engineering Wiki

Last updated: 2026-03-19
Version synced with `manifest.json`: **1.9.97.21**

## 1) Product Overview

THE Collector is a Manifest V3 Chrome/Edge extension for two core workflows in one UX:
- **Capture** full-page screenshots with local history, preview, edit, and export.
- **URLs** collect/clean links, organize, and export.

Core product principles:
- Local-first storage and processing
- No external tracking
- Fast, reliable workflow for frequent web collectors

Primary repo: [TheCollector](https://github.com/palisades-berlin/TheCollector)
Install: [Install THE Collector (Chrome Web Store)](https://chromewebstore.google.com/detail/the-collector/dkpenkhnggcmkeegcboiagcicanonmpp)

## Top Changes (Latest Push)

- Housekeeping remediation cycle completed across docs/config governance surfaces (docs-only).
- Figma-first UX/UI authority restored via ADR 0016; ADR 0015 remains historical only.
- DS 2.0 design-phase current state reset to restart/pending under Figma in roadmap, master plan, handoff, and Codex memory.
- Added `.github/PULL_REQUEST_TEMPLATE.md` and a marker-block sync helper to reduce documentation drift risk.
- Contributor guidance and repo handoff docs now point to the active Figma source of truth.

### Capture
- Trigger from popup or shortcut (`Alt+Shift+P`)
- Background orchestrates capture tiles and retries
- Offscreen context stitches image
- Preview supports edit + export (PNG/JPG/PDF)
- Pro queue mode supports current/window batch capture; completion opens History with summary.

### URLs
- Add current tab / all tabs
- Clean tracking params (UTM/gclid/fbclid)
- Deduplicate normalized URLs
- Copy/export/email and restore from history snapshots

### History
- Local capture records and thumbnail browsing
- Compare mode, filters (domain/date/type), delete/clear flows

### Preview
- Inspect capture, annotate, diff, export
- PDF options and export presets

### Options
- Defaults, permissions, capability tier selection
- Save status + permission rationale UX
- Help & FAQ mirrors `docs/help-user-guide.md` as the canonical user-facing documentation source

## 3) Architecture Deep Dive

Runtime components:
- **Service Worker**: command routing, capture orchestration, context menu/omnibox integration
- **Content Script**: page metrics, scroll and capture coordination
- **Offscreen Document**: image stitching/composition
- **Popup**: user entry for capture/URLs
- **History / Preview / Options**: management, editing, configuration

Data and protocol:
- Shared message constants and payload validators in `src/shared/*`
- Settings normalization and compatibility handling in shared layer
- Local repositories for URL and screenshot persistence

Architecture reference: `docs/architecture.md`

## 4) UX/UI Source of Truth

Figma is the single source of truth for UX/UI (ADR 0016 — supersedes ADR 0015):
- File: **THECollector - UI Kit & Screens**
- URL: [Figma Source](https://www.figma.com/design/sECUN6qSqUygWoG7PhC548/THECollector---UI-Kit---Screens?t=UVQ55HTnnPvLrqyo-0)
- File key: `sECUN6qSqUygWoG7PhC548`
- Historical Penpot import IDs remain in repo docs as historical reference only

Implementation contract:
- Shared tokens/primitives in `src/shared/ui.css`
- Surface aliases in popup/history/options/preview CSS
- Components and visual parity aligned to Penpot mapping in `docs/ui-handoff.md`

## 5) Quality & Release Gates

CI quality model (blocking):
- Lint + unit tests
- Docs policy checks (README Top Changes contract + help-doc freshness gate)
- Coverage thresholds
- Security policy checks + manifest permission checks + `npm audit`
- Integration tests (cross-context message flow)
- Stability tests (concurrency/soak)
- Performance gate (popup readiness budget)
- UX/UI calibration gate (Penpot contract + visual parity snapshots)
- Release packaging gate + release ZIP artifact upload automation

Key scripts (repo):
- `npm run test:unit`
- `npm run test:docs-policy`
- `npm run check:types`
- `npm run test:coverage`
- `npm run test:integration`
- `npm run test:security-policy`
- `npm run test:stability`
- `npm run test:performance`
- `npm run test:ui-calibration`
- `./scripts/package-release.sh`
- `./scripts/publish-release-with-asset.sh`

Workflow reference: `docs/dev-workflow.md`

Deep dive:
- [Governance and Quality Gates](./Governance-and-Quality-Gates)
- [Security and Compliance](./Security-and-Compliance)

## 6) Capability Tiers and Gating Rules

Tier model is hierarchical and visibility-based:
- **Basic**: Basic features only
- **Pro**: Basic + Pro features
- **Ultra**: Basic + Pro + Ultra features

Gating contract:
- Feature visibility is **hide-only** (non-entitled UI is not rendered)
- Tier resolution is migration-safe from legacy flags
- Capability logic lives in shared gating helpers

## 7) Local-Only + No-Tracking Guardrails

Policy:
- No external connections for roadmap features
- No tracking payloads
- Local processing and storage by default

Enforcement:
- Shared guardrail helpers validate local-only URLs and reject tracking-like payloads
- Security policy script blocks disallowed external patterns in source

## 8) 2.0 Roadmap Summary

Roadmap authority:
- `docs/thecollector-2.0-90-day-roadmap.md`

Strategic intent:
- 30-day quick wins for workflow speed and retention
- 90-day moonshots for differentiation and long-term growth

Constraints locked:
- Local-only, no-tracking
- Pro/Ultra capability gating for roadmap tracks
- Not all roadmap items are guaranteed to ship on original timing

Persisted progress baseline:
- Smart Save Profiles v1 completed (`1.9.18` through `1.9.38`)
- Smart Revisit Nudges v1 delivered (`1.9.20`)
- Bulk Actions v1 slice delivered (`1.9.23`)
- Weekly Value Report v1 slice delivered (`1.9.24`)
- Capture Queue v1 slice + hardening delivered (`1.9.28` through `1.9.33`)

## 9) Contribution and Release Workflow

Developer onboarding and release packaging:
- Install, local checks, smoke/visual runs: `docs/dev-workflow.md`
- Architecture context: `docs/architecture.md`
- Codex opening prompt includes `CODEX.md` alongside `AGENTS.md` and `SESSION.md`
- UI handoff contract: `docs/ui-handoff.md`
- Permissions/store copy: `docs/chrome-web-store-permissions.md`
- Changelog discipline: `CHANGELOG.md`
- Contribution standards: `CONTRIBUTING.md`

## 10) Glossary / FAQ

- **Visual parity**: Playwright snapshot checks against approved baselines.
- **Handoff node**: Penpot board/page used as active delivery authority (formerly Figma node; see ADR 0015).
- **Hide-only gating**: gated features are not shown at all for lower tiers.
- **Local-only**: feature paths must not call external hosts.

## 11) Wiki Subpages

- [Governance and Quality Gates](./Governance-and-Quality-Gates)
- [Security and Compliance](./Security-and-Compliance)

---

## Source-of-Truth Mapping

| Wiki section | Canonical source |
|---|---|
| Product overview + top changes | `README.md` |
| Architecture deep dive | `docs/architecture.md` |
| UX/UI source of truth + historical mapping | `docs/ui-handoff.md` |
| QA findings + calibration context | `docs/ui-qa-audit.md` |
| Quality/release workflow and CI policy | `docs/dev-workflow.md` |
| Governance standards and contribution policy | `CONTRIBUTING.md`, `.github/CODEOWNERS`, `docs/adr/*` |
| Security and compliance controls | `scripts/check-security-policies.mjs`, `scripts/check-network-sinks.mjs`, `scripts/check-manifest-permissions.mjs` |
| 2.0 strategy and execution roadmap | `docs/thecollector-2.0-90-day-roadmap.md` |
| Permission rationale for store submission | `docs/chrome-web-store-permissions.md` |

## Update on Every Release

- [ ] Version line matches `manifest.json`
- [ ] Top changes section reflects latest release highlights
- [ ] Roadmap summary reflects latest approved roadmap state
- [ ] CI and quality gates reflect current `.github/workflows/ci.yml`
- [ ] Penpot URL/key references remain unchanged or are updated consistently

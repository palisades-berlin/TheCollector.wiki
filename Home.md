# THE Collector — Product + Engineering Wiki

Last updated: 2026-03-06  
Version synced with `manifest.json`: **1.9.11**

## 1) Product Overview

THE Collector is a Manifest V3 Chrome/Edge extension for two core workflows in one UX:
- **Capture** full-page screenshots with local history, preview, edit, and export.
- **URLs** collect/clean links, organize, and export.

Core product principles:
- Local-first storage and processing
- No external tracking
- Fast, reliable workflow for frequent web collectors

Primary repo: [TheCollector](https://github.com/palisades-berlin/TheCollector)

## Top Changes (Latest Push)

- Stabilized protected-branch gate compatibility for dependency PRs.
- Added `eslint.config.js` (flat config) so ESLint 10 can run without migration failure.
- Increased branch coverage to pass the 85% threshold by expanding history-utils branch tests.
- Made history visual parity state deterministic to remove CI snapshot flake.
- Refreshed affected history visual baselines and synced release version to 1.9.11.

- [ ] Version line matches `manifest.json`
- [ ] Top changes section reflects latest release highlights
- [ ] Roadmap summary reflects latest approved roadmap state
- [ ] CI and quality gates reflect current `.github/workflows/ci.yml`
- [ ] Figma URL/key/node references remain unchanged or are updated consistently

# Changelog

All notable changes to `angeo/agentic-commerce-suite` are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.0.0] - 2026-11-20

One release for all changes since 1.1.0. Version 2.1.0 was never
published; its changes are here.

### Changed

- `angeo/module-llms-txt` ^5.1 (was ^4.3.3). Security release: generated
  files move from `pub/media` to `var/`; B2B and restricted catalogs are not
  published by default. Breaking changes, see its upgrade notes. 5.1 adds the
  AI Catalog at `/.well-known/ai-catalog.json`.
- `module-aeo-audit` ^4.5 (was ^4.3.2): robots.txt fixes, result page with
  charts and plain explanations, signal history on Score Trend, and the
  informational `agent_discovery` signal that checks the AI Catalog.
- Minimum versions raised:
  `module-ucp-checkout` ^1.1.1 (continue_url tokens no longer stored in plain
  text), `module-mcp-server` ^2.4.1 (call log off by default and capped),
  `module-robots-txt-aeo` ^4.1, `module-aeo-brand-visibility` ^4.2 (run
  charts and "How to read"), `module-agent-activity` ^1.3 (a "how to read"
  line under each report section).

### Added

- `angeo/module-ai-bots` ^1.0: one list of AI crawlers and agents for all
  modules, with IP list and Web Bot Auth checks.

### Fixed

- README listed `module-aeo-brand-visibility` as not installed by default,
  but the suite has always required it. It now appears in the table, with
  `module-ai-description-updater` and `module-mcp-reorder`.

### Not included

- `angeo/module-ai-assist` stays a separate, opt-in install. It calls a paid
  AI provider API with your own key, so it is not part of the default suite.
  Install it with `composer require angeo/module-ai-assist`.

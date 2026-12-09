# Changelog

All notable changes to the superfan plugin. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are `plugin.json` versions.

## [0.1.2] - 2026-12-09

### Fixed

- A pass that runs out of `max_budget_usd` is now logged as `capped: hit max_budget_usd after N turns ($X spent)` instead of `claude reported an error: None`. Capped passes still count toward `failure_alert_after`, and when the pass that trips the alert was capped, the alert says it ran out of budget and to raise `max_budget_usd`, instead of showing "error: None".
- Other error envelopes log their subtype instead of `None`.

## [0.1.1] - 2026-11-12

### Added

- CHANGELOG.md, with a section per released version backfilled from git history.

## [0.1.0] - 2026-10-17

### Added

- Initial release.

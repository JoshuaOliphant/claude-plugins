# Changelog

All notable changes to the hexagonal-agents plugin. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are `plugin.json` versions.

## [1.7.0] - 2026-12-09

### Security

- Generated agents no longer get Claude Code's built-in tools. The template, the init script, SKILL.md and the reference examples now pass `tools=[]` and drop `permission_mode="acceptEdits"`. Before, text typed into the web UI could make the agent read `.env`, write files and run shell commands, because `allowed_tools` only auto-approves and never restricted anything (OLI-313).
- sdk_reference.md now describes `tools`, `allowed_tools` and `permission_mode` correctly.
- Apps scaffolded before 1.7.0 should make the same change in `app/agent.py`.

## [1.6.3] - 2026-11-12

### Added

- CHANGELOG.md, with a section per released version backfilled from git history.

## [1.6.2] - 2026-10-17

### Changed

- Name the eval datasets

## [1.6.1] - 2026-10-17

### Changed

- Carry eval seed state in case inputs

## [1.6.0] - 2026-10-17

### Removed

- Retire the feedback skill in favour of auto memory

## [1.5.1] - 2026-10-17

### Changed

- Hexagonal-agents: build the eval task function on the real Agent SDK API
- Hexagonal-agents: serialize eval runs over the shared DATA_FILE and count cached tokens

## [1.5.0] - 2026-10-17

### Added

- Initial release.

# Changelog

All notable changes to the compound-knowledge plugin. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are `plugin.json` versions.

## [0.11.0] - 2026-12-09

### Changed

- The search procedure lives in one place, `compound-retrieve`. The `knowledge-researcher` agent now loads that skill and keeps only its report format; the two copies had drifted (top 3-5 vs 2-5, principles step missing from the skill).
- Candidates are ranked by how directly they bear on the task, preferring the same project and component, instead of a point score (+3 project, +2 component, ...).
- `compound-retrieve` opens with one line of purpose instead of an identity block, and reads `critical-patterns.md` without the MUST.

### Removed

- The "With other skills" section, which named skills that no longer exist (tdd-workflow, verification-stack, beads-workflow, superpowers:systematic-debugging).
- Unmeasured "<30s" targets from the skill body and the agent.

## [0.10.3] - 2026-11-12

### Added

- CHANGELOG.md, with a section per released version backfilled from git history.

## [0.10.2] - 2026-10-17

### Changed

- Maintenance release.

## [0.10.1] - 2026-10-17

### Changed

- Maintenance release.

## [0.10.0] - 2026-10-17

### Added

- Add the garden face to compound-graduate (#60)

### Changed

- Move directory normalization into the shared config loader (#106)
- Keep archived solutions out of every reader (#60)
- Leave archived solutions out of the registry's component list (#60)

## [0.9.0] - 2026-10-17

### Removed

- Retire the feedback skill in favour of auto memory

## [0.8.8] - 2026-10-17

### Changed

- Compound-knowledge: make the solution schema and the captured corpus agree (#73)
- Compound-retrieve: ship fixture KBs with the evals so they measure the skill (#116)

## [0.8.7] - 2026-10-17

### Added

- Initial release.

# Changelog

All notable changes to the ambition-check plugin (named `ambition` before 0.1.1). Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are `plugin.json` versions.

## [0.2.0] - 2026-12-14

### Changed

- Better-ask tags show the picks and the target. Each pick's paragraph is tagged with the principle it applies, not the kind it sits under; the paragraph that sets the target is tagged [Ambitious targets] (plus [Believe the goal is possible] or [Permission to fail] where it frames the target that way). Paragraphs shaped only by the other always-on principles take no tag (#219).
- The better ask says unnamed things in plain words instead of bracketed fill-ins, since brackets mark tags, and itself says to prepare the person's one-time steps and stop (#219).

### Added

- A "What it changes" line of 25 words or fewer before the better ask (#219).
- Step 1 looks for known context that bears on dates, scope or who can act, such as a change freeze, and the better ask says whether it blocks the work (#219).
- Round 3 of the eval, with a fourth ask from the first real run, made generic (#219).

## [0.1.1] - 2026-12-14

### Added

- LICENSE file, listing icon, display name and an install line, ready for the Claude plugin directory.
- README sections on what the plugin runs and what data it touches.

### Changed

- Renamed the plugin from `ambition` to `ambition-check`, matching its one skill and keeping it apart from other ambition plugins in the directory. Reinstall it as `ambition-check@oliphant-plugins`.
- README credit links to Felix Rieseberg's post itself, and the eval link points at the repo so it works from an installed copy.

## [0.1.0] - 2026-12-13

### Added

- Initial release: the `ambition-check` skill, its sixteen principles and its cross-ask defaults.

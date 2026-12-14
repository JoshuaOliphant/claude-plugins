# Results

Control: a fresh subagent asked to "improve this prompt", no skill. Treatment: a fresh subagent
following the skill now at `plugins/ambition-check/skills/ambition-check/SKILL.md` (then under `plugins/ambition/`). Judge: a third fresh subagent per
round, given only `rubric.md` (written before any output), `asks.md` and the two rewrites per ask
under shuffled X/Y labels (`key-v1.txt`, `key-v2.txt`). Neither arm saw the person's files.

## Round 1 (first draft of the skill)

| Ask | Skill | Control | Control verdict | Winner |
|---|---|---|---|---|
| 1: webhook retry | 15 | 8 | better | skill |
| 2: resume | 15 | 6 | same | skill |
| 3: Facebook post | 15 | 6 | bigger, not better | skill |

Weak spot: Range scored 1 on every ask. The treatment agent reported why: all three rewrites spent
picks on Outside judge, which step 5 already covers, so no slot was left for another field.

## Round 2 (after the fix)

The fix: principles that every rewrite already gets (7, 10, 11, 12) stopped counting as picks, and
step 2 checks for a Range pick on every ask.

| Ask | Skill | Control | Control verdict | Winner |
|---|---|---|---|---|
| 1: webhook retry | 15 | 9 | better | skill |
| 2: resume | 15 | 6 | same | skill |
| 3: Facebook post | 15 | 5 | same | skill |

Range rose from 1, 1, 1 to 2, 1, 2 (the resume's reader screens stayed inside hiring). Focus fell
from 2, 2, 2 to 1, 2, 1: each borrowed practice brought extra work with it. The skill was never
scored "bigger, not better" in either round; the control was once.

## Limits

- After grading, the role named in ask 2 was made more generic in the ask, outputs and grades.
  Nothing else in them changed.

- Three asks, one judge per round, all the same model family. A direction, not a benchmark.
- Blinding is partial: the skill's output has a recognizable layout. The judge was told to score
  substance, not layout or length.
- The controls are generic because the control arm had no context either; with the person's real
  files both arms would do better.

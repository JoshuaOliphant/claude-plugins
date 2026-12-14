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

## Round 3 (accurate tags, a summary line, known context)

The person's first real run (now Ask 4, made generic) tagged its target paragraph [Range], gave no
short line on what changed before a rewrite about four times the original, and never mentioned a
production change freeze it knew about (#219). The fix: tags name the principle a paragraph
applies, the target paragraph is tagged as a target, a "What it changes" line of 25 words or
fewer comes before the rewrite, and step 1 looks for known context such as a freeze and the
rewrite says whether it blocks the work. Criteria 9 to 11 in `rubric-v3.md` were written before
any round 3 output. The judge saw the 0.1.1 skill's output and the fix's output for Ask 4 under
shuffled labels (`key-v3.txt`), and the fix's outputs alone for asks 1 to 3.

| Ask | Criteria 1-8 | 9 Tags | 10 Summary | 11 Context | Round 2 (1-8) |
|---|---|---|---|---|---|
| 1: webhook retry | 16 | 2 | 2 | 2 | 15 |
| 2: resume | 16 | 2 | 2 | 2 | 15 |
| 3: Facebook post | 16 | 2 | 2 | 2 | 15 |
| 4: scattered work (fix) | 15 | 2 | 2 | 2 | n/a |
| 4: scattered work (0.1.1) | 16 | 1 | 1 | 2 | n/a |

All five verdicts were "better". On Ask 4 the fix leads 21 to 20 with criteria 9 to 11 counted;
on criteria 1 to 8 alone the 0.1.1 skill wins by one point, because the fix's pasteable ask didn't
itself say to prepare the account and DNS steps and stop (only its "Your call" list did). Step 6
now says the better ask carries that instruction too; that wording was added after round 3 and
has not been rerun.

A first draft of the fix (`grades-v3a.md`, `key-v3a.txt`, `treatment-v3a-*`) fixed tags,
summary and context, but scored asks 1 to 3 at 15, 14 and 15. Two side effects caused it: it
tagged the always-on principles, so a judge counted [Deeper, not bigger] as a fourth pick, and it
left bracketed fill-ins such as "[company]" that read as tags and kept the ask from running as is.
The fix now tags only picks and the target paragraph, and says unnamed things in plain words.

Both arms of Ask 4 were given the freeze as notes within reach, so criterion 11 tests whether the
rewrite says what the freeze means for the work, not whether the skill can find it.
In the round 3 judging `asks.md` was missing from the judge's folder by mistake; it scored from
the original asks quoted in each output, which covers every criterion but 11.

## Limits

- After grading, the role named in ask 2 was made more generic in the ask, outputs and grades.
  Nothing else in them changed.

- Three asks, one judge per round, all the same model family. A direction, not a benchmark.
- Blinding is partial: the skill's output has a recognizable layout. The judge was told to score
  substance, not layout or length.
- The controls are generic because the control arm had no context either; with the person's real
  files both arms would do better.

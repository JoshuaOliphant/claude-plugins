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
production change freeze it knew about (#219). The fix: tags show the picks and the target, a
"What it changes" line of 25 words or fewer comes before the rewrite, and step 1 looks for known
context such as a freeze so the rewrite can say whether it blocks the work. Criteria 9 to 11 in
`rubric-v3.md` were written before any round 3 output. Each pass, the judge saw the 0.1.1 skill's
output and the fix's output for Ask 4 under shuffled labels, and the fix's outputs alone for asks
1 to 3. Both arms of Ask 4 had the freeze as notes within reach, so criterion 11 tests whether the
rewrite says what the freeze means for the work, not whether the skill can find it.

Final pass, on the text that ships (`grades-v3.md`, `key-v3.txt`, `treatment-v3-*`):

| Ask | Criteria 1-8 | 9 Tags | 10 Summary | 11 Context | Round 2 (1-8) |
|---|---|---|---|---|---|
| 1: webhook retry | 16 | 2 | 2 | 2 | 15 |
| 2: resume | 15 | 2 | 2 | 2 | 15 |
| 3: Facebook post | 15 | 2 | 2 | 2 | 15 |
| 4: scattered work (fix) | 14 | 2 | 2 | 2 | n/a |
| 4: scattered work (0.1.1) | 14 | 1 | 1 | 2 | n/a |

All verdicts were "better". The fix wins Ask 4, 20 to 18 with criteria 9 to 11, and the judge also
preferred its target (a real authenticated test send) over the 0.1.1 skill's (95% inventory
coverage). Both lost a Focus point for a fourth change. The 0.1.1 output was tagged off in the same
way every pass: its raw-data paragraph also set the target and carried no target tag.

Two drafts came first:
- **First draft** (`grades-v3a.md`, `key-v3a.txt`, `treatment-v3a-*`) fixed tags, summary and
  context but scored asks 1 to 3 at 15, 14 and 15. It tagged the always-on principles, so a judge
  counted [Deeper, not bigger] as a fourth pick, and it left fill-ins such as "[company]" that had
  to be filled in before the ask could run. Tags now show only picks and the target, and unnamed
  things are said in plain words.
- **Second draft** (`grades-v3b.md`, `key-v3b.txt`, `treatment-v3b-*`) scored 16, 16, 16 but lost
  Ask 4 on criteria 1 to 8 by a point, because its pasteable ask didn't itself say to prepare the
  account and DNS steps and stop. Step 6 now says the better ask carries that instruction. A review
  then found the tag rule said tags "show the picks" while tagging the target, which step 2 says
  is never a pick; the final text names the target as the one exception. In this pass `asks.md`
  was missing from the judge's folder by mistake; it scored from the asks quoted in each output.

The same 0.1.1 output for Ask 4 scored 16, 16 and 14 on criteria 1 to 8 across the three judges,
so a one or two point gap between passes is within one judge's noise.

## Limits

- After grading, the role named in ask 2 was made more generic in the ask, outputs and grades.
  Nothing else in them changed.

- Three asks, one judge per round, all the same model family. A direction, not a benchmark.
- Blinding is partial: the skill's output has a recognizable layout. The judge was told to score
  substance, not layout or length.
- The controls are generic because the control arm had no context either; with the person's real
  files both arms would do better.

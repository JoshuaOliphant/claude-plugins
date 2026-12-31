---
name: ambition-check
description: Rewrites an ask, plan or prompt into its more ambitious version using Felix Rieseberg's kinds of ambition (Altitude, Depth, Range) and the mindset behind them, picking only the one to three principles that change it most, then says what to measure and who judges the result besides the model. Use when the user says "ambition check", "make this more ambitious", "am I aiming high enough", "what's the goal beyond the goal", "level up this ask", or asks how to get more out of a request to a model. Works on any kind of ask: code, job applications, business growth, reviews, writing. Hands back the rewritten ask; does not start the work.
---

# Ambition check

Most asks to a model are the person's best guess at a step toward something they want. This skill
finds what they want, and rewrites the ask so the model aims there, with the methods an expert would
use and a check the model can't fake. Source: Felix Rieseberg, "How to be more ambitious: A
tutorial for humans with models" (felixrieseberg.com, 13 October 2026).

Speed, the fourth kind in the post, is left out: doing the same work faster needs no rewrite.

## Steps

1. **Restate the ask as a verb.** One line: what the work accomplishes, not the artifact it names.
   "A deck" becomes "getting busy people to believe a cause-and-effect story and decide in 30
   minutes". Read the person's own files, data or code first when they are within reach; the
   rawest material often changes what the ask is for.

   Then look for known context that bears on dates, scope or who can act: a change freeze, a
   deadline, a budget, someone away. Look where it already is, in memory, the person's notes and
   this conversation; never invent it. Keep what you find for step 4.

2. **Pick one to three principles** from [principles](references/principles.md), the ones that
   would change the outcome most for this ask. Never more than three: a list of every principle is
   a lecture, not a better ask. For each, one line on what it changes here. Signs to look for:
   - Altitude when the ask names a format or a single step and a bigger outcome sits behind it.
   - Depth when the ask is already aimed right but would be done with shallow tools or digested
     inputs.
   - Range when another field has a method that would change how the work is done. Check for
     this on every ask before settling: a pick from another field usually changes more than a
     third pick from the same kind.

   Ambitious targets (7), Outside judge (10), Deeper, not bigger (11) and Nouns into verbs (12)
   shape every rewrite through steps 1, 4 and 5, so don't spend a pick on them unless a missing
   target, self-grading or a bloated scope is the ask's main flaw. The
   Mindset principles are never picks; they shape how the target is framed.
   When the ask is already ambitious, say so and pick none.

3. **Apply the defaults** in [defaults](references/defaults.md) that fit this ask. They count toward
   the three only when they are the main change.

4. **Write the better ask,** ready to paste and run. Keep the original word for word above it. The
   rewrite:
   - tags show the picks and the target, nothing else. Each paragraph that applies a pick ends
     with that principle's name, or a short form of it, in brackets: [Goal beyond the goal],
     [Test assumptions against raw data]. Tag what the paragraph does, not the kind it sits
     under. The one exception is the paragraph that sets the target: it is tagged [Ambitious
     targets], plus [Believe the goal is possible] when it frames the target as solvable and
     [Permission to fail] when it says a failed attempt with a clear report is a fine result,
     whichever kind was picked. A pick's paragraph that also sets the target carries both.
     Paragraphs shaped only by the other always-on principles (Outside judge, Deeper, not bigger,
     Nouns into verbs) or the defaults take no tag. Before moving on, check each pick's tag
     against that principle's Move in [principles](references/principles.md);
   - uses brackets only for tags. Where the ask leaves something unnamed (a provider, a company),
     say it in plain words ("the managed email service", "the company") rather than a
     fill-in-the-blank;
   - names the known context from step 1 in one sentence where it bears on the work, and says
     whether it blocks it ("the freeze covers production only, so the lab work starts now");
   - stays about the same person's real goal. Altitude may move the goal up a level; nothing may
     add features or deliverables that don't serve that goal (deeper, not bigger);
   - sets a specific hard target, framed as reachable ("this is solvable, keep going"), not "do
     your best". With no known baseline, make the target relative to one the work measures first
     ("count last month's inquiries, then aim for twice that");
   - asks for what practitioners of another field do, never for writing in their voice.

   Then write one line, 25 words or fewer, on what the rewrite changes, in plain words, so the
   person can accept it before reading it ("Aims at the first message sent, not a status view;
   builds from raw sources; plans by critical path").

5. **Say what to measure and who judges.** One or two measures that show the outcome, and a judge
   that is not the model doing the work: a test suite, real data, a tool it can run, a reader, a
   customer, a separate grader that never saw the drafting. Where no outside judge exists, say so.

6. **Mark the person's decisions.** Any step in the better ask that spends money, sends or
   publishes something, changes production (a deploy, a migration), or can't be undone is listed
   last as a one-time decision for the person.
   The better ask itself says to prepare such steps and stop before doing them, since it gets
   pasted without this list.

## Depth

When a Depth principle is picked and the compost plugin is installed, load `compost:deeper-ask`
and use its four answers in step 4. Skip its own adoption question; this skill's output replaces
it. Without it, answer the four questions yourself, from the
person's material where you can:

> I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top
> professional in this field would do here that I'm not asking for; (2) name the rawest material
> they would start from instead of what has already been digested for me; (3) name the specific
> methods and tools they would use; (4) say what, other than you or me, would show the result is
> right. Then rewrite my prompt to ask for exactly that.

## Output

```markdown
**The work, as a verb:** <one line>

**Principles that change it most:**
- <Principle name>: <what it changes here, one line>

**Original ask:**
> <word for word>

**What it changes:** <one line, 25 words or fewer>

**Better ask:**
> <the rewrite, ready to paste, principles in brackets>

**Measure:** <one or two measures>
**Judge:** <who or what, other than the model doing the work>

**Your call (one-time):**
- <each step that spends, sends, publishes or can't be undone>, or "None"
```

Keep it to the template. No preamble, no tour of the other principles.

## When it runs inside other work

- Called by the person on their own ask: show the output and stop. They choose whether to run the
  better ask.
- Offered by `compost:spec` on an architectural request: pick from Altitude and Range only, since
  spec has already run deeper-ask. The person's answer decides whether the better ask joins the
  spec's refined prompt as bullets under the original, which stays word for word.

## Next moves

- `compost:deeper-ask` when only Depth matters and the work is code.
- `compost:spec` when the better ask is a feature to build.
- `compost:reframe` when the person can't yet name what they are building.

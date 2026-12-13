# ambition (v0.1.0)

Rewrite an ask so it aims higher and goes deeper before any work starts. The principles come from
Felix Rieseberg's post [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com)
(October 2026): Altitude (aim at the outcome, not the step), Depth (work the way the best in the
field work) and Range (bring in other fields), with a Mindset layer that shapes how targets are
framed. The wording, structure and examples here are this plugin's own.

## Skill

**ambition-check**: say "ambition check" on an ask or a plan. It hands back:

- the work restated as a verb,
- the one to three principles that change it most, and why,
- the original ask word for word and the better ask, ready to run,
- what to measure, and who judges the result besides the model,
- any one-time decisions (spending, sending, publishing) marked as prepared, not done.

It rewrites the ask and stops; it never starts the work. When an ask is already ambitious, it says
so and changes nothing.

## Works with compost

- Depth leans on `compost:deeper-ask` when it is installed; without it, the skill asks the same
  four questions itself.
- `compost:spec` offers an ambition check in its first round for architectural requests, and
  recommends it when the request names a format (a deck, a report, a dashboard) instead of an
  outcome.

Nothing here requires compost. The skill runs anywhere skills run.

## Evals

`ai_docs/experiments/ambition-check/` in this repo holds the rubric, three test asks, the
before-and-after outputs and a blind judge's grades.

# ambition-check (v0.2.0)

Rewrite an ask so it aims higher and goes deeper before any work starts. Say "ambition check" on a
request or a plan, and the skill hands back a better version of it, ready to run, with what to
measure and who judges the result besides the model.

## Credit

The principles come from Felix Rieseberg's post
[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
(13 October 2026): Altitude (aim at the outcome, not the step), Depth (work the way the best in the
field work) and Range (bring in other fields), with a Mindset layer that shapes how targets are
framed. The post also names Speed, which this plugin leaves out. The skill's wording, structure,
defaults and examples are this plugin's own; read the post for the ideas in his words.

## Install

```
/plugin marketplace add JoshuaOliphant/claude-plugins
/plugin install ambition-check@oliphant-plugins
```

## Skill

**ambition-check**: say "ambition check" on an ask or a plan. It hands back:

- the work restated as a verb,
- the one to three principles that change it most, and why,
- the original ask word for word, a one-line summary of what changed, and the better ask, ready
  to run, with context it knows about (a change freeze, a deadline) and whether it blocks the work,
- what to measure, and who judges the result besides the model,
- any one-time decisions (spending, sending, publishing) marked as prepared, not done.

It rewrites the ask and stops; it never starts the work. When an ask is already ambitious, it says
so and changes nothing.

## What this plugin runs

- **One skill:** Markdown instructions (`SKILL.md`) and two Markdown reference files. No code.
- **Nothing else:** no hooks, MCP servers, scripts, network calls, telemetry or data collection.
- **Data:** it reads the ask you give it and context already in the session (the conversation,
  your notes or memory where Claude can see them), and stores and sends nothing.

## Works with compost

- Depth leans on `compost:deeper-ask` when it is installed; without it, the skill asks the same
  four questions itself.
- `compost:spec` offers an ambition check in its first round for architectural requests, and
  recommends it when the request names a format (a deck, a report, a dashboard) instead of an
  outcome.

Nothing here requires compost. The skill runs anywhere skills run.

## Evals

The [eval folder](https://github.com/JoshuaOliphant/claude-plugins/tree/main/ai_docs/experiments/ambition-check)
in this plugin's repo holds the rubrics, four test asks, the before-and-after outputs and a blind
judge's grades. The skill's rewrite won all three asks in the first two rounds, and the third
round added a fourth ask and checked the tags, summary line and context.

## License

MIT. See [LICENSE](LICENSE).

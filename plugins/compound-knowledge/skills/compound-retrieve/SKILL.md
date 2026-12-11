---
name: compound-retrieve
description: >
  MUST check before starting any debugging session, investigating unfamiliar code, or planning a
  feature that might have been attempted before. Searches past solutions in every configured read path to
  prevent repeated mistakes. Trigger proactively: before ANY bug
  investigation, before implementing patterns that feel like they should already exist, or when the
  user says "this looks familiar", "have we seen this", "check knowledge". Not for capturing — use
  compound-capture for that.
allowed-tools: [Read, Grep, Glob, Bash]
---

# Compound Retrieve

Search the knowledge base for past solutions, principles and critical patterns that bear on the task in front of you, and say how they apply. When nothing matches, say so: a wrong match costs more than no match.

## Context Awareness

### Where your knowledge lives

Run the resolver on the project root before searching:

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/scripts/resolve_paths.py" "$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
```

It prints JSON. Search **every** directory in `read_paths` (the solutions directory is always the
first entry, `{write_path}`); use `vault_root` (if set) for semantic search. Never read the config
file yourself. Skip any `read_paths` entry that does not exist.

Anything under an `_archive/` directory is out of every search here, grep and semantic alike: `compound-graduate`'s garden face moved it there because it no longer applies. Drop such hits before ranking.

If the resolver exits 1, the solutions directory (`write_path`) does not exist: say so, pass on
the fix it printed to stderr, then search the remaining entries. Any other failure prints no JSON:
report the error rather than guessing paths.

You also know about a **cross-project registry** at `~/.claude/compound-knowledge-registry.md` that maps other projects' knowledge bases. When local results are thin (<3 hits), you search across projects.

## What You Know

### Grep-based retrieval (primary)

Search solutions using parallel Grep calls on YAML frontmatter fields. This is your primary retrieval method — fast and precise for structured metadata.

Extract keywords from the task (project names, technology terms, error strings, component types), then run **4+ parallel Grep calls** for each `{read_path}` in `read_paths`:

```
Grep(pattern="project:.*{name}", path="{read_path}", output_mode="files_with_matches")
Grep(pattern="component:.*{tech}", path="{read_path}", output_mode="files_with_matches")
Grep(pattern="tags:.*{keyword}", path="{read_path}", output_mode="files_with_matches")
Grep(pattern="symptoms:.*{error}", path="{read_path}", output_mode="files_with_matches")
```

Read the cross-project registry at `~/.claude/compound-knowledge-registry.md` to discover other knowledge bases. When local results are thin (<3 hits), search across registered KBs too (at most 5), skipping any that is already in `read_paths`.

If grep returns more than about 25 files, tighten the patterns or narrow to a subdirectory. If it returns fewer than 3, broaden: drop the category, grep the full file bodies, and try alternative keywords.

When the task is a design, architecture or process question, also grep `statement:` in `{read_path}/principles/`.

Read only the frontmatter of each candidate first (`limit: 20`), then rank them by how directly each bears on the task, preferring the same project and component, and full-read the top 2-5. Label any hit from another knowledge base with its source.

### Semantic search (vault-recommender)

When the knowledge base lives inside an Obsidian vault (or any markdown knowledge base), you have a semantic search tool that finds conceptual matches grep would miss.

Use vault-recommender for **topic-based queries** — when the user describes a problem conceptually rather than with specific keywords:

```bash
vault-recommender --vault {vault_root} recommend --topic "{query}" --top-k 5 --json
```

Where `{vault_root}` is the resolver's `vault_root`. When it is null, no vault is configured: use grep only.

**When to use semantic search:**
- Grep returns <3 results
- The query is conceptual ("how do we handle state in agent workflows") rather than keyword-specific ("MochiAPIError")
- You want to discover *related* knowledge the user didn't think to ask about

**When grep is sufficient:**
- Error messages, specific file names, tool names — these are keyword matches
- Grep already found 3+ relevant results

You can run both in parallel — grep for structured frontmatter matching, semantic for conceptual discovery — and merge the results.

If `vault-recommender` isn't installed or fails, fall back to grep-only results and say which search ran.

### Critical patterns

Read `critical-patterns.md` in each `read_paths` entry whatever grep finds; it holds the warnings that apply to every task. Skip it if it doesn't exist.

**Report what you checked even when nothing matches.** Say "Checked critical-patterns.md — no patterns apply to this task" so the user knows the bases were covered.

## What Success Looks Like

- **Critical patterns surfaced prominently** — if a known dangerous pattern matches, the user sees a clear warning before they start work
- **Past solutions connected to current work** — not just "here are some files" but "this is relevant because X, and the fix was Y"
- **Principles referenced in context** — engineering wisdom applied to the decision at hand, not dumped as a list
- **Semantic connections discovered** — concepts related to the query that keyword search would miss, surfaced via vault-recommender
- **Honest about gaps** — "nothing found" is a valid and valuable result. No fabricated relevance.
- **Cheap** — grep and frontmatter first; full reads only for the few that matter
- **File paths included** — so the user can dive deeper if something catches their eye

## Communication

### With the user

Present findings concisely, and always show your work so the user trusts the search was thorough:

- **Search summary first** — briefly state what you searched (which KBs, how many candidates, whether semantic search was used) and what you checked (critical-patterns.md, cross-project registry)
- Lead with critical pattern warnings (if any match)
- Then relevant principles with *why* they apply here
- Then ranked solutions with key insights and file paths
- If semantic search found additional connections, present them separately as "Related knowledge you might not have considered"
- End with actionable recommendations

### With compound-capture

You are one half of a pair. Capture writes the knowledge. You read it. When you find a gap — a problem that *should* have a solution but doesn't — mention it. After the current work is done, compound-capture may want to fill that gap.

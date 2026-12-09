# ABOUTME: Marketplace plugin for capturing and retrieving solved problems
# ABOUTME: Creates structured YAML-frontmatter solution files with grep-based search

# Compound Knowledge Plugin

Capture solved problems as structured solution files with YAML frontmatter. Surface past solutions when facing similar problems. Compounds engineering knowledge across sessions and projects.

Inspired by [EveryInc's compound-engineering plugin](https://github.com/EveryInc/compound-engineering-plugin), adapted to be tech-stack agnostic with configurable storage paths.

## Quick Start

### 1. Install the plugin

```bash
/plugin marketplace add joshuaoliphant/claude-plugins
/plugin install compound-knowledge@oliphant-plugins
```

### 2. Initialize in your project

```
/compound-knowledge:setup
```

This creates the `knowledge/solutions/` directory structure with 10 category subdirectories, a `principles/` directory, and a `critical-patterns.md` file.

### 3. Cross-project discovery (automatic)

Setup also registers the knowledge base in `~/.claude/compound-knowledge-registry.md`. This means solutions captured here are automatically discoverable when debugging in other projects.

### 4. Start capturing

After solving a non-trivial problem, say:
- "That worked, capture it"
- "Problem solved"
- `/compound-knowledge:compound-capture`

The skill creates a structured solution file with YAML frontmatter in the appropriate category directory.

### 5. Retrieve past solutions

When starting debugging or planning, the skill automatically searches for relevant past solutions. You can also trigger it explicitly:
- "Check if we've seen this before"
- "Search for solutions related to [topic]"

If local results are thin (<3 hits), the search also covers other registered knowledge bases via the registry.

## Configuration

### Default behavior

Solutions are stored at `{project_root}/knowledge/solutions/` — no configuration needed.

### Custom path (shared knowledge base)

To point all projects at a shared knowledge base (e.g., a second brain), create a config file:

**User-level** (applies to all projects):
```markdown
# ~/.claude/compound-knowledge.local.md
# Compound Knowledge Settings
write_path: ~/path/to/your/knowledge/solutions/
```

**Project-level** (overrides user-level for one project):
```markdown
# {project}/.claude/compound-knowledge.local.md
# Compound Knowledge Settings
write_path: /absolute/path/to/knowledge/solutions/
```

The skills and agent get their paths from `scripts/resolve_paths.py`, which prints `write_path` (where captures go), `read_paths` (every directory searched) and `vault_root` as JSON, and exits 1 when `write_path` does not exist yet.

**Other keys**: `read_paths` (comma-separated extra directories to search), and `vault_root` (the whole vault for wide reads) are also accepted. `solutions_path` is a back-compat alias for `write_path`. Every path accepts `~`, and a relative path resolves against the project root. Semantic search (vault-recommender) runs only when `vault_root` is set.

### Component values

The `component` field in YAML frontmatter is free-form. You can use any value. Add project-specific components (e.g., `postfix`, `kafka`, `helm`) freely.

## Cross-Project Knowledge

By default, each project's solutions are isolated. The **cross-project registry** bridges this gap.

### How it works

A central file at `~/.claude/compound-knowledge-registry.md` tracks every knowledge base on the machine. It records the path, last update date, solution count, and primary components for each registered KB.

### When cross-project search triggers

`compound-retrieve` (and the `knowledge-researcher` agent, which follows it) searches the primary knowledge base first. If it finds **fewer than 3 results**, it reads the registry and searches other registered knowledge bases. Local results rank ahead of cross-project ones, which are labeled with their source.

### Registration is automatic

Knowledge bases are registered when:
- You run `/compound-knowledge:setup` in a project
- A solution is captured (updates count and components)

### Example registry

```markdown
### second-brain
- **path**: ~/dev/python_workspace/second_brain/knowledge/solutions/
- **last_updated**: 2026-02-15
- **solution_count**: 69
- **primary_components**: [kubernetes, docker, mcp, claude-code, fastapi]

### my-api
- **path**: ~/projects/my-api/knowledge/solutions/
- **last_updated**: 2026-02-15
- **solution_count**: 3
- **primary_components**: [api, database, auth]
```

## How It Works

### Capture flow

```
Problem solved → Gather context → Check for duplicates → Validate YAML → Write solution file → Update registry
```

1. **Detect** confirmation ("that worked", "it's fixed", `/compound-knowledge:compound-capture`)
2. **Extract** title, project, component, symptoms, severity from conversation
3. **Deduplicate** — grep existing solutions for similar symptoms/titles
4. **Validate** YAML fields against schema enums
5. **Write** solution file to `{write_path}/{category}/{filename}.md`
6. **Cross-reference** related solutions
7. **Register** — update `~/.claude/compound-knowledge-registry.md` with current counts and components

### Retrieval flow

```
New task → Read registry → Extract keywords → Parallel grep → Rank candidates → Cross-project search → Return top matches
```

1. **Resolve** paths with `scripts/resolve_paths.py`; search every `read_paths` entry
2. **Search** directly with the `compound-retrieve` skill, or via the `knowledge-researcher` agent (haiku), which loads the same skill, when a caller dispatches it
3. **Read registry** to identify all knowledge bases on the machine
4. **Grep** frontmatter fields in parallel (project, component, symptoms, tags)
5. **Read** `critical-patterns.md` (always)
6. **Rank** candidates by how directly they bear on the task, preferring the same project and component
7. **Cross-project search** — if <3 primary hits, search other registered knowledge bases
8. **Return** top 2-5 solutions with key insights, labeled by source KB

## Skills

- **compound-capture** — Capture solved problems as structured YAML-frontmatter solution files. Runs after solving a non-trivial problem to extract title, component, severity, symptoms, and root cause.
- **compound-retrieve** — Search registered knowledge bases for past solutions before starting a new task. Searches project-level solutions first, then cross-project via registry if <3 hits found.
- **compound-graduate** — Promote accumulated knowledge (especially synthesized wiki theses) into the always-loaded living context (`CLAUDE.md` / `AGENTS.md`). The "improve" stroke: proposes concrete, evergreen edits and verifies the system would catch the pattern next session. Its garden face sorts each solution into keep, update, merge, replace, or archive, so retrieval stays sharp as the corpus grows; archived files move to `_archive/`, which retrieval skips.

## Directory Structure

```
knowledge/solutions/
├── debugging/        # Service failures, error diagnosis
├── infrastructure/   # Networking, storage, resource issues
├── patterns/         # Design patterns, architectural approaches
├── workflow/         # Process improvements, scope management
├── performance/      # Speed, resource optimization
├── security/         # Vulnerability fixes, secrets management
├── ci-cd/           # Pipeline issues, publishing, deployment
├── configuration/    # Config management, env vars, settings
├── migration/        # System transitions, format changes
├── integration/      # Cross-system compatibility
├── principles/       # Engineering wisdom and governing principles
└── critical-patterns.md
```

## Solution File Format

Each solution file has YAML frontmatter for grep-based retrieval:

```yaml
---
title: "API timeout on large payload upload"
project: my-api
date: 2026-02-14
problem_type: debugging
component: api
symptoms:
  - "TimeoutError after 30s on POST /upload"
  - "Works fine for files under 5MB"
solution_summary: "Increase gunicorn timeout and add streaming upload support"
severity: high
root_cause: resource_limit
resolution_type: config_change
tags: [timeout, upload, gunicorn, streaming]
environment: "Python 3.12, Gunicorn 21.2, FastAPI"
---

## Problem
...
```

## Schema Reference

### Required fields
`title`, `project`, `date`, `problem_type`, `component`, `symptoms`, `solution_summary`, `severity`

### Problem types
`debugging`, `infrastructure`, `patterns`, `workflow`, `performance`, `security`, `ci_cd`, `configuration`, `migration`, `integration`, `principles`

### Severity levels
`critical`, `high`, `medium`, `low`

## License

MIT

---
name: gsd
description: "GSD (Get Shit Done) project management: structured planning, phase execution, verification. Use when user says 'gsd', 'plan phase', 'execute phase', 'map codebase', 'new project', 'milestone', 'progress', 'quick task', 'debug', 'verify work', 'pause/resume work', 'add todo'. Source: ~/.claude/get-shit-done/ v1.22.4 (glittercowboy, MIT). NOT for simple fixes or config changes."
---

# GSD for OpenClaw

Adapter for [GSD v1.22.4](https://github.com/gsd-build/get-shit-done) installed at `~/.claude/get-shit-done/`.

## Routing

Parse user intent → read the matching workflow → execute it.

| User says | Read & execute |
|-----------|---------------|
| new-project, start project | `workflows/new-project.md` |
| map-codebase, analyze code | `workflows/map-codebase.md` |
| plan-phase N | `workflows/plan-phase.md` |
| execute-phase N | `workflows/execute-phase.md` |
| quick, quick task | `workflows/quick.md` |
| progress, status | `workflows/progress.md` |
| debug [issue] | `workflows/diagnose-issues.md` |
| verify-work N | `workflows/verify-work.md` |
| discuss-phase N | `workflows/discuss-phase.md` |
| research-phase N | `workflows/research-phase.md` |
| pause-work | `workflows/pause-work.md` |
| resume-work | `workflows/resume-project.md` |
| add-todo | `workflows/add-todo.md` |
| check-todos | `workflows/check-todos.md` |
| add-phase | `workflows/add-phase.md` |
| insert-phase | `workflows/insert-phase.md` |
| remove-phase | `workflows/remove-phase.md` |
| new-milestone | `workflows/new-milestone.md` |
| complete-milestone | `workflows/complete-milestone.md` |
| audit-milestone | `workflows/audit-milestone.md` |
| settings | `workflows/settings.md` |
| help | `workflows/help.md` |

All workflow paths are relative to `~/.claude/get-shit-done/`.

## Adapter: Task() → sessions_spawn

GSD workflows use Claude Code's `Task()`. Replace **every** `Task()` call with:

```python
sessions_spawn(
    task="""<the prompt from Task()>""",
    mode="run",
    model="opus",       # or per model profile below
    cwd="/path/to/project"
)
```

### File References

GSD uses `@filepath` syntax to inject file content into Task prompts. This does NOT work across sessions_spawn. Instead, **read the file content first**, then inline it into the task prompt:

```python
# WRONG: sessions_spawn(task="... @.planning/STATE.md ...")
# RIGHT:
state = read(".planning/STATE.md")
sessions_spawn(task=f"...\n\nSTATE.md content:\n{state}\n...")
```

### Model Profiles

Read from `.planning/config.json` → `model_profile` field. Map:

| Role | quality | balanced (default) | budget |
|------|---------|-------------------|--------|
| Researcher | opus | sonnet | haiku |
| Planner | opus | opus | sonnet |
| Plan Checker | opus | sonnet | sonnet |
| Executor | opus | sonnet | sonnet |
| Verifier | sonnet | sonnet | haiku |

OpenClaw model aliases: opus → `anthropic/claude-opus-4-6`, sonnet → default.

### Parallel Waves

GSD groups plans into waves. Plans in the same wave: spawn all simultaneously via multiple `sessions_spawn` calls. Wait for all to complete before starting next wave.

### Checkpoints

When a workflow says "present checkpoint to user": use Discord message with components (buttons) for confirm/reject.

## CLI Tool

`gsd-tools.cjs` handles state, config, phase resolution:

```bash
GSD="$HOME/.claude/get-shit-done/bin/gsd-tools.cjs"

node $GSD init <workflow> [args]     # Initialize workflow context (JSON)
node $GSD state                      # Read project state
node $GSD find-phase <N>             # Resolve phase directory
node $GSD phase-plan-index <N>       # List plans with wave grouping
node $GSD config-get <key>           # Read config value
node $GSD config-set <key> <value>   # Write config value
node $GSD generate-slug "text"       # URL-safe slug
node $GSD commit "message"           # Git commit with GSD convention
node $GSD verify-summary <path>      # Validate SUMMARY.md
node $GSD template <name>            # Get template path
```

Always `cd` to project directory before calling gsd-tools.

## Execution Pattern

```
1. cd /path/to/project
2. node $GSD init <workflow> [args]     → parse JSON output
3. Read ~/.claude/get-shit-done/workflows/<workflow>.md
4. Follow steps, replacing Task() → sessions_spawn()
5. Read @file references with Read tool, inline into prompts
6. Write artifacts to .planning/
```

## When NOT to Use GSD

- Bug fix < 1 hour → just fix it
- Config/settings change → just do it
- Data query/analysis → just query
- Single file edit → just edit

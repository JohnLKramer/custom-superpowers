# Eval cases

A skill leaves behind a case file, so a later change to its description or
body, or a model change, can be checked for regressions. The cases are plain
data: no vendor, model or tool names, so any runner can use them.

## Where the file goes

- The repo holding the skill has a top-level `tests/` directory:
  `tests/<skill>/evals/cases.yaml`
- Otherwise: `<skill-dir>/evals/cases.yaml`

If the file exists, update its cases in place. Keep exactly one `smoke: true`;
move it if you remove that case.

## Format

2-3 `triggers` cases and 1-2 `not-triggers` near-misses.

```yaml
cases:
  - id: add-column                 # kebab-case, stable across edits
    smoke: true                    # exactly one, on a triggers case
    prompt: Add a last_login column to the users table in production.
    expect: triggers               # or not-triggers
  - id: slow-query
    prompt: The users page takes ten seconds to load. Find out why.
    expect: not-triggers
    instead: profiling-queries     # optional: the sibling that should load
    checks:                        # optional, only objective results
      - file_exists: findings.md
      - file_absent: "*.bak"
      - tool_called: read a file   # capability in words, not a tool name
      - tool_not_called: web search
      - output_not_contains: TODO
```

A `prompt` is what a user would type in that situation: no skill name, no
hint that a skill exists. Start from your RED scenarios. A near-miss shares
words or setting with a real trigger but calls for something else.

## Smoke check (while authoring)

1. Give one fresh subagent the names and descriptions of the new skill and its
   sibling skills, plus the smoke case's prompt. Ask which one it would load,
   or none. Do not tell it which answer you expect.
2. Apply `checks` to the GREEN runs that used the same prompts.
3. Report the result. Picking a sibling or no skill is a failure: fix the
   description and rerun, keeping the prompt as written. With no subagent tool,
   report the smoke as **skipped**. With no sibling skill, report a pass as
   **weak**: nothing competed for the prompt.

The smoke shows the description reads as a match. It does not show that a real
session will load the skill, so say that in the report.

## Full verification (separate from authoring)

Due when a skill's description or body changes, and before a model change.
Tell your human partner it is due and has not been run. Start it only when
they ask.

Any runner will do if it:

- runs every case in real, fresh sessions with the skill installed
- repeats each case (at least 3 times) and reports pass rates
- compares with a baseline: the previous version of the skill, or no skill for
  a new one
- counts runs it could not judge separately from passes

On request, translate `cases.yaml` into the format of whatever eval tool your
human partner uses.

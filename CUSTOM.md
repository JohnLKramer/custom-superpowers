## Summary

The branch `custom/main` carries customizations of the Superpowers framework.

This fork's `main` will continue to periodically sync with the main [Superpowers](https://github.com/obra/superpowers) repository. Then we'll merge changes from `main` to `custom/main`.

### Install from this `custom/main`

Run from any directory. The repo already includes a dev marketplace manifest (`.claude-plugin/marketplace.json`, marketplace name `superpowers-dev`).

```bash
# 1. Register this checkout as a local marketplace
claude plugin marketplace add ${PWD}

# 2. Disable the official superpowers so the two don't conflict
claude plugin disable superpowers@claude-plugins-official

# 3. Install the branch version
claude plugin install superpowers@superpowers-dev
```

Restart Claude Code afterwards.

**Notes:**

- The install snapshots whatever is checked out at the time. Uncommitted changes are included. If the repo is on a different branch, you get that branch.
- The install is a copy, like the official one in `~/.claude/plugins/cache/claude-plugins-official/superpowers/6.4.2`. After editing the repo, refresh it:
  ```bash
  claude plugin marketplace update superpowers-dev
  claude plugin update superpowers@superpowers-dev
  ```

### Try it for one session without installing

This reads the repo directly, so edits take effect on the next launch:

```bash
claude --plugin-dir /Users/john.kramer/source/personal/custom-superpowers \
  --settings '{"enabledPlugins":{"superpowers@claude-plugins-official":false}}'
```

### Revert to the official plugin

```bash
claude plugin uninstall superpowers@superpowers-dev
claude plugin enable superpowers@claude-plugins-official
```

## Customizations

Each entry is dated with the day it landed on `custom/main` (see
`customizing-superpowers` skill).

### 2026-09-30 — Milestone review in subagent-driven development

The `subagent-driven-development` skill now reviews code once per milestone instead of after every task. A milestone is a group of 2-5 tasks from a plan. Each task still gets its own fresh implementer and self-review, and the plan still ends with the strong final review over the whole branch. Only the per-task review step moves to the milestone boundary.

This cuts reviewer seats on plans with many small tasks. A 6-task plan split into 2 milestones now needs 1 review before the final review; the upstream skill needs 6.

The change reaches four files: `subagent-driven-development/SKILL.md`, `task-reviewer-prompt.md`, and `re-review-prompt.md` carry the review-loop rewrite, and `writing-plans/SKILL.md` adds the `## Milestone N: <name>` heading plans use to mark milestone boundaries.

`docs/overlay/milestone-review.md` has the file-by-file change mapping, the test scenarios used to verify it, and the evidence from running those tests against both the overlay and the unmodified skill.

### 2026-09-30 — customizing-superpowers skill

Adds `skills/customizing-superpowers/SKILL.md`, documenting this fork's
two-track process for landing a customization: a `custom/feature/*` branch
off `custom/main` carries the real change plus a dated `CUSTOM.md` entry, and
a later `feature/*` branch off `main` carries only the matching `CUSTOM.md`
entry so `main` stays a clean upstream mirror. Also fixes this file: entries
under `## Customizations` are now dated.

This is a purely additive new file, so no `docs/overlay/` rebase-reapply doc
is needed.

### 2026-10-03 — Audit logging

An opt-in audit log for tuning token use and model selection. Say "audit superpowers" to turn it on and "stop auditing superpowers" to turn it off; it is off by default and stays on until turned off. While on, brainstorming and writing-plans log a short plan summary and the model, and subagent-driven development logs one record per dispatch (role, model, round, brief size, outcome), review finding counts, and a copy of the ledger before the plan workspace is deleted. A harvest script joins per-model and per-subagent token totals from the Claude Code transcript. Data lives in `<repo>/.superpowers/audit/<session-id>/`, is never committed, and is never deleted by a skill; every question a hooked skill asks you carries a reminder that audit is on.

The change reaches `skills/auditing-superpowers/` (new), the `## Audit` section of `brainstorming`, `writing-plans`, `subagent-driven-development` and `executing-plans`, and two tests under `tests/claude-code/`. See `docs/overlay/audit-logging.md` for how to reapply the edits to upstream files after an update.
### 2026-12-09 — Bound test, install and diff output

Skills that tell the model to run a full test suite, an installer, or an unbounded `git diff`/`git log` now redirect the output to a `/tmp` file and read only the tail, or add a bound to the command. `writing-skills` no longer sends the model to the whole 1,150-line `anthropic-best-practices.md`; it says to grep the headings and read one section.

This adds about 240 words to the nine edited skill files (about 2%), so it does not shrink what loads on trigger. The savings come at run time: test, install and diff output stays out of context, and a `writing-skills` session avoids reading about 7,000 words (roughly 9,000 tokens) it does not need.

The change reaches `writing-skills`, `finishing-a-development-branch`, `using-git-worktrees`, `test-driven-development`, `verification-before-completion`, `dispatching-parallel-agents`, `systematic-debugging`, `receiving-code-review` and `subagent-driven-development/implementer-prompt.md`. `docs/overlay/token-output-bounds.md` has the file-by-file mapping.

### 2026-12-09 — Brainstorming offers "something else" with named choices

When `brainstorming` sketches named choices for a decision, it now also tells the agent to include a "something else" option, so your human partner can answer outside the choices it listed. This replaces the 2026-10-17 version of this change, which added a bullet about multiple choice questions that the upstream 7.0 rewrite of brainstorming removed.

The change is one added clause in the "Get them describing" paragraph of `skills/brainstorming/SKILL.md`. It leaves the open-questions-first rule alone. See `docs/overlay/brainstorming-something-else.md` for how to reapply it after an upstream update.

### 2026-12-09 — Token-waste audit before deploying a skill

`writing-skills` now has a token-waste audit group in its Skill Creation Checklist, between Quality Checks and Deployment, so the audit runs before the skill is committed. If `auditing-skill-token-waste` (or a similar skill) is in the skill list, the agent invokes it on the skill it just wrote or edited, judges the findings itself, and fixes the ones that hold up. If no such skill exists, the agent skips the step and says so.

The change is one added checklist group in `skills/writing-skills/SKILL.md`, about 90 words. A 10-agent micro-test (5 no-guidance control, 5 with the step) ran against it; see the PR description for the results and what they do and do not show.

### 2026-12-19 — lean-worker agent for subagent-driven-development

Adds `agents/lean-worker.md`, a Claude Code agent limited to `Bash, Read, Edit, Write, Grep, Glob`. The plugin loads it as `superpowers:lean-worker`, so it works out of the box. Because it carries no MCP or other tool schemas, a dispatched subagent's first turn costs about 6.5K tokens instead of about 45K for `general-purpose` (two reps each, same task, Sonnet subagents). A subagent-driven run dispatches at least two subagents per task, so the saving repeats on every dispatch.

No skill text changed. A 10-run micro-test (5 original text, 5 with an edited dispatch line) picked `superpowers:lean-worker` 10 out of 10 times, so the agent's description alone steers the controller and the edit was dropped. Other harnesses ignore `agents/`. Do not add MCP tools to its `tools:` list: in a headless test, mixing `--tools` with MCP servers loaded every MCP schema eagerly (833K tokens).

### 2026-12-19 — Fork version suffix so plugin updates refresh

`claude plugin update` refreshes an installed plugin only when its version string changes. Several customizations landed on `custom/main` without a version change, so sessions kept the cached 7.0.2 copy and never loaded `superpowers:lean-worker`. The fork now keeps the upstream `X.Y.Z` and adds a revision count after it: `7.0.2-1`, `7.0.2-2`.

`scripts/bump-version.sh --custom` adds one revision to all 12 declared manifests, and `customizing-superpowers` Track 1 now runs it. After a merge from upstream the manifests conflict; take upstream's `X.Y.Z` and run `--custom` again, which restarts at `-1`. Claude Code did not require a newer version: it updated from `7.0.2` to `7.0.2-1` although semver sorts the suffix lower. `main` stays an upstream mirror, so Track 2 never carries the bump.

### 2026-12-26 — Eval cases in writing-skills

`writing-skills` now finishes a new or edited skill by writing `cases.yaml`: 2-3 prompts that should load the skill, 1-2 near-misses, and optional objective checks. It then asks one fresh subagent which skill it would load for the marked prompt. Full verification (repeats and a baseline, on any eval tool) stays outside authoring; the agent says it is due and does not start it. The file goes in `tests/<skill>/evals/` when the repo has `tests/`, otherwise `<skill>/evals/`. It names no vendor, model or tool, and adds no scripts or dependencies.

The change is a short section and a checklist group in `skills/writing-skills/SKILL.md` plus `references/evals.md`. A micro-test with Sonnet subagents: without the change, 0 of 5 wrote a case file; with it, 5 of 5 did and met the six criteria, a further 3 reps did after the format example was changed, and five edge cases behaved as planned. The smoke check shows that a description reads as a match, not that a real session will load the skill. No full verification has been run.

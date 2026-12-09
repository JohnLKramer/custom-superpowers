# Overlay: bound test, install and diff output

Local overlay on upstream Superpowers. Branch: `CLAUDE/skill-token-savings`.

## Why

An audit of the skills for token waste found commands that print unbounded
output into context (full test suites, installers, `git diff`, `git log`) and
a pointer that sends the model to a 1,150-line file. Red Flags and
Rationalization tables were left alone.

## How to reapply after an upstream update

First try `git rebase <new-upstream> CLAUDE/skill-token-savings`. If hunks
conflict, reapply each intent below by hand. Search for the quoted text, not
line numbers.

- `writing-skills/SKILL.md`: after "see references/anthropic-best-practices.md", add that it is about 1,150 lines, must not be read whole, and give a `grep -n '^##\{1,2\} '` command to find a section, then `sed -n` to read it.
- `finishing-a-development-branch/SKILL.md`: Step 1 test run, merged-result test run: `> /tmp/<name>.log 2>&1; echo "exit=$?"; tail -n 40`. `git merge --no-stat`. `status --porcelain -uall | head -n 50`.
- `using-git-worktrees/SKILL.md`: setup commands and baseline test run redirect to `/tmp/worktree-*.log`, then `tail`.
- `test-driven-development/SKILL.md`: the two single-file `npm test` runs and the whole-suite run redirect to `/tmp/tdd-*.log` and read the tail.
- `verification-before-completion/SKILL.md`: Gate step 3 reads a log's tail; "VCS diff" becomes `git diff --stat`.
- `dispatching-parallel-agents/SKILL.md`: "Run full suite" redirects and tails.
- `subagent-driven-development/implementer-prompt.md`: the pre-commit full-suite run redirects and tails.
- `systematic-debugging/SKILL.md`: stack trace reading redirects to `/tmp/repro.log`; git diff/log use `--stat` and `-n 10`.
- `receiving-code-review/SKILL.md`: usage grep becomes `rg -l -m1 <symbol> | head -n 20`.

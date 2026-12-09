# Overlay: brainstorming "something else" option

Branch: `custom/feature/brainstorming-something-else-option`.

## Why

When brainstorming sketches named choices for a decision, the list can leave no room for an answer the agent did not think of. This adds a "something else" option to those choices. The upstream 7.0 rewrite asks open questions first and only sketches choices once the reason is known, so the rule is attached to that sketching step and does not change the open-questions-first behavior.

## How to reapply after an upstream update

First try `git rebase <new-upstream> custom/main`. If the hunk conflicts, reapply by hand.

### `skills/brainstorming/SKILL.md`

In the "Get them describing" paragraph, in the sentence that begins "Once you know why, when a decision has choices you can name", end the "sketch each concretely" clause with a request for a "something else" option:

```markdown
sketch each concretely, with what it trades off
and which you'd pick, and add a "something else" option so they can
answer outside your list.
```

If upstream drops the sketch-named-choices sentence, drop this change too.

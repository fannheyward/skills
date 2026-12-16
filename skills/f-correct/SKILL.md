---
name: f-correct
description: "Find recurring agent mistakes in a repository and prevent them with structural changes or checks proven against past failures."
license: MIT
disable-model-invocation: true
---

# f-correct

## Find recurring mistakes

Read recent commits, reverts, review comments, agent instructions, and comments explaining workarounds. Group mistakes by cause. Count each incident once across all sources.

Require at least two distinct incidents per cause. The only exception is a user correction that exposes a violation of an existing rule with no enforcement. Treat that as a repeat. If no cause qualifies, report what you found and stop before editing.

## Prevent each repeat

Start with the most frequent cause. Use the first approach that works within the requested scope. For an audit, report the proposed changes and stop before editing.

1. Eliminate the wrong path. Give shared state one owner, derive synchronized lists from one source, or make internal code inaccessible to callers that should never use it.
2. Use types to make the invalid state impossible to express.
3. Add a lint or CI check whose error names the file, type, or function to use instead. If violations are widespread, block new ones first. Keep exceptions on the offending line with a reason, an expiry date, and human approval.
4. Test the observable behavior. The test should catch the mistake and survive a refactor that preserves behavior.
5. Reserve written instructions for decisions that require judgment.

## Prove the fix

Replay a real past mistake in isolation. Show that the new constraint rejects it for the intended reason and that the corrected case passes. Use the same command locally and in CI. Report any check you could not run.

In the repository's agent instructions, pair each remaining rule with its enforcement in a table. Remove a rule once the mistake is impossible. If the user requested commits, make one per cause.

Report the evidence for each cause, what you chose, why earlier options fell short, and the verification results.

Adapted from [correct](https://github.com/cursor/plugins/blob/ddb8f8d2a0ba1b73f23431b5f03c80a3dfc6a108/pstack/skills/correct/SKILL.md).

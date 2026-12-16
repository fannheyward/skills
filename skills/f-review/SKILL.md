---
name: f-review
description: Review selected changes, reproduce failures through adversarial review, and verify code cleanup and simplifications through ablation.
disable-model-invocation: true
argument-hint: "[commit | range | staged | unstaged]"
---

# f-review

Review one pinned change set with the `codebase-design` and `code-review` skills. Run adversarial review before testing cleanup and simplification candidates through ablation.

Invocation arguments, if any: $ARGUMENTS

An explicit review-only request limits this workflow to findings. If the user asks to confirm a plan, present the candidates before editing. Otherwise, complete the supported ablations within the selected scope.

## Pin the change set

1. Capture `git status --short`, then select one scope:
   - A user-supplied commit or range takes priority. Resolve every revision first. Compare a single commit with its parent, compare a contiguous range at its boundaries, and inspect non-contiguous commits as separate patches. Do not widen the selection to `HEAD`.
   - An explicit staged request uses `git diff --cached` and excludes unstaged and untracked changes.
   - An explicit unstaged request uses `git diff` and treats untracked files as complete additions while excluding index-only changes.
   - Otherwise, review all uncommitted changes with `git diff HEAD` and treat each untracked file as a complete addition.
2. Stop when the selected change set is empty. Record the exact commands, resolved revisions, paths, and selected file contents so every pass uses the same snapshot. Preserve the initial index and worktree state for detecting later edits.
3. Pin the surrounding repository context for caller, module, and test inspection. Use the resolved before/after revision trees for historical reviews, keeping non-contiguous patches in their respective contexts. For staged reviews, capture the HEAD and index context; for unstaged reviews, the index and worktree context; otherwise, the HEAD and worktree context. Record additional files consulted and share their pinned contents across passes. If matching context is unavailable, mark the affected findings as unverified.

## Review before editing

1. Use `code-review` for Standards and Spec, `codebase-design` for Design, and the Cleanup checks below. Pass the recorded commands, revisions, paths, and file contents to every pass. These override each skill's default diff selection, including the `<fixed-point>...HEAD` command in `code-review`.
2. For Design, read the installed `codebase-design` skill and use its vocabulary and principles to assess interface complexity, depth, locality, seam placement, adapter variation, and testability. Each finding must identify the affected module, concrete caller or test evidence, and whether the problem was introduced by the selected changes or already existed.
   - Inspect the pinned repository context for shallow modules and deletion candidates, starting with the changed modules and their callers. Look for interfaces nearly as complex as their implementations and pass-through modules that hide little complexity.
   - Apply the deletion test to each candidate before proposing removal. Explain whether deleting it makes complexity vanish or makes that complexity reappear across callers. Record candidates whose removal reduces total complexity and the evidence for retaining modules that earn their keep.
   - Read that skill's `DEEPENING.md` when assessing a candidate that combines modules or moves a seam, to determine its dependency and testing strategy.
   - Read its `DESIGN-IT-TWICE.md` only when the user requests alternative interfaces. Any delegation remains subject to the active agent policy.
3. Use the user's request as the spec when it states the required behavior. Otherwise, search issue references and relevant repository specs with available tools. A missing issue-tracker setup file does not block review. If no source is available, mark Spec as unavailable and continue the supported axes.
4. Keep the original worktree, Git index, and pinned snapshot read-only during review. Use parallel Standards and Spec reviews when the active agent policy permits, respecting its role and concurrency limits. If a referenced skill or independent agent is unavailable, disclose the missing stage and perform the supported review in the primary agent; do not claim an independent pass or install tooling to obtain one.
5. For Cleanup, compare the changed code with nearby code and trace its callers.
   - Flag unused code and unnecessary abstractions, wrappers, or options. Identify duplicate implementations of the same rule.
   - Prefer an existing repository helper, standard library function, or native API when it preserves required behavior. Name the replacement and show where it fits.
   - Flag comments that repeat the code or conflict with local conventions. Preserve rationale and tool directives.
   - Flag redundant checks and exception handlers where the caller or type already guarantees the condition.
   - Flag casts to `any` that bypass type errors and can be replaced with the correct type or narrowing.
   - Flag nesting that an early return would make easier to follow.
6. Support each finding with a concrete example from the pinned snapshot and explain its impact. Use only cleanup and simplification candidates introduced by the selected change set for ablation. Exclude explicit requirements and behavior needed for correctness, security, compatibility, accessibility, or data-loss prevention. Report design changes beyond this scope as recommendations.

## Run adversarial review

1. State what the pinned change is supposed to do using the spec or an existing behavior contract. Choose concrete inputs or states that could expose a failure in the changed code, such as a boundary input or a retry after partial failure. If independent reviewers are available and permitted, give each the pinned scope and expected behavior and assign different failure scenarios. Otherwise, run the pass yourself.
2. Probe the real code in the pinned after snapshot with a focused test, a repro script, or a command that exposes the behavior. Use a separate temporary copy of the pinned context per reviewer for repro files and any command that may write files. This applies to both the initial reproduction and the primary reviewer's verification. Record the exact command, any setup needed to rerun it, the observed output, and the expected result.
3. The primary reviewer reruns findings submitted by others against the pinned snapshot. For their own findings, they reuse results from the same snapshot and test configuration when those results establish the failure and its cause. They rerun when further evidence is needed. Keep a finding only if the run shows a failure that violates the expected behavior and the selected change explains the failure. Compare with the pinned before snapshot when needed to establish attribution. Merge findings with the same root cause.

## Run ablations

1. Choose an experiment tree. Use the current working tree when it matches the pinned snapshot and repository context; otherwise, copy the pinned content and required repository context, including build and test files, to a temporary location and remove it after the experiments.
2. Establish a baseline with the smallest repository-native checks that cover the changed behavior. Reuse existing results for identical content and check configuration. Record pre-existing failures. Trace the callers and requirements affected by each candidate because unchanged tests prove only the behavior they cover. If required validation cannot run, report the candidate as unverified and leave it unapplied.
3. Test one candidate at a time:
   - State the hypothesis: what can be removed, what replaces it, and which behavior must remain.
   - Apply the smallest removal or replacement in the experiment tree, then run the baseline and focused checks and inspect affected callers. Include adversarial repros that cover behavior touched by the candidate and compare their results with the baseline.
   - Keep the ablation only when it preserves required behavior, validation, and readability, introduces no new failure, and yields a concrete reduction in redundant code, dependencies, design concepts, control-flow nesting, or unsafe casts without shifting complexity into callers. If the result fails or remains uncertain, reverse only that experiment's hunks.
4. Treat each accepted ablation as the next baseline. Before transferring accepted hunks from a temporary copy, recheck the recorded index and worktree state. Apply them only when they still match and preserve intervening edits; otherwise report the unapplied candidate.
5. Inspect the complete task-owned diff. Reuse passing checks that cover the final content and rerun only when later changes, failures, or unresolved concerns invalidate them. Leave the index and Git history unchanged unless the user asks otherwise.

## Report

Report the pinned scope and keep `Design`, `Standards`, `Spec`, `Cleanup`, and `Adversarial` separate. For each verified adversarial finding, give the repro command and setup, actual and expected results, and how the change caused the failure. If none survive, report zero verified adversarial findings and any limits on verification. For each ablation, list its result, evidence, and net reduction. Include final checks and Git state. If no candidate passes, leave the code unchanged.

The guidance on comments, redundant checks, unsafe casts, and nesting is adapted from Cursor's deslop skill. [Upstream source](https://github.com/cursor/plugins/blob/41e400932eca14f289e7db717a70455256b6d388/cursor-team-kit/skills/deslop/SKILL.md) and [MIT license](LICENSE.deslop).

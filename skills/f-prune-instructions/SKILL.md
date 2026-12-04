---
name: f-prune-instructions
description: Audit repository instructions, replace enforceable prose with checks, and prune the rest through blinded task trials.
disable-model-invocation: true
---

# f-prune-instructions

## Inventory and enforce

Pin the starting tree. Enumerate every doc, rule and skill file, including nested instructions, hidden Cursor rules, architecture and spec Markdown, linked references and skill assets. Record path, byte size and role. Mark human-only content and executable assets so they survive prose edits. For mixed-use files, audit the agent-facing passages.

Give every agent-facing claim a path and line range. Split compound claims. Assign one disposition and record the evidence:

- **Restates code or types.** Cite the implementation that establishes the claim and remove the duplicate.
- **Mechanically enforceable.** Put the constraint in the narrowest typed API, compiler check, lint or behavioral test that covers its callers. Show a violating case fails and a valid case passes through the normal build or CI entry point before deleting the prose.
- **Requires judgment.** Write the shortest candidate that preserves the decision and its scope. Limit root candidates to decisions that apply repository-wide.

Prepare edits in isolation. Save original text for condition A. Keep the inventory, experiment plan, probes and transcripts outside all worker checkouts.

## Pre-register the comparison

Before launching workers, freeze the following in a dated, hashed plan:

1. Pick one or two real tasks from the repository. Give each an identical starting problem across conditions, a reproducible build, hidden stress cases and a ten-point rubric with explicit weights for probe results and observable artifact quality.
2. Freeze three clean commits per task on the same code, including new enforcement. **A** restores all original instructions, skills and docs. **B** carries concise domain judgment only. **C** carries minimal root instructions only, with zero skills or extra agent-facing docs. Allowlist individual text files under test. Keep every executable, fixture and optional tool available at identical paths and modes across arms, moving shared assets outside skill discovery in the common base if needed. Compare all other blob IDs and modes across the three trees. If removing a document would break the task itself, redesign the task or narrow the claim before running.
3. Fix the worker and judge model versions, prompts, tool access, time and token budgets, run order randomization, and invalid-run criteria. Schedule three fresh runs per task per condition (9 or 18 total). Record the private mapping from random run IDs to conditions.
4. Fix the decision rule. Default: take the median of three scores for each task and average the task medians with equal weight. Start with C. Compare B, then A, to the current winner. Keep a larger set only when it gains at least 2 points out of 10. Ties favor less text. Register any different scale, threshold or veto before seeing outputs.

## Run and blind

Start each run in a fresh session and isolated checkout with the same task prompt and a neutral path. Give workers only their assigned tree and common tools. Isolate user skills, memories, history, Git objects from other conditions, previous outputs and judge material. Preserve immutable run inputs and capture the effective startup context, tool reads, command output, build outputs and the worker's diff against its own starting tree.

For each file and run, record whether its content was injected, opened, both, merely listed, or unavailable. Record partial reads and indirect exposure through search and command output. Mark missing evidence unknown. Reject and replace contaminated or unverifiable exposures under the registered rule. Score ordinary task failures as registered. If comparable isolation, transcripts, or a separate judge model are unavailable, report the missing evidence and leave judgment candidates pending.

Build each submission and run frozen probes in an independent copy. Give a separate judge model only the common task, rubric, anonymized worker diff and built artifacts. Strip condition labels, branch names, SHAs, paths identifying runs, commit metadata and worker notes, including embedded build metadata. Keep legitimate task changes visible. Check packets for leaks, shuffle them, freeze judge scores and probe results, then reveal the mapping.

## Decide and verify

Report individual probe and judge scores, task medians, aggregate scores, byte counts, invalid runs and the winning comparison. List never-opened files and identify which were injected anyway. Tie observed improvements or regressions to specific rubric items and artifacts. A bundle result supports a bundle decision. To credit an individual file or keep an untested subset, register and repeat the comparison varying only that text.

Apply the registered pruning decisions to agent-facing text. Keep verified enforcement even if A wins. If removing redundant prose from A changes the winning bundle, test the cleaned candidate before claiming its score. Preserve human-facing contracts and update broken references. Turn reproducible recurring failures into regression tests or lints. Run the final build, enforcement checks and probes, and report the surviving judgment text, removed bytes, reproduction commands and limits of the sampled tasks.

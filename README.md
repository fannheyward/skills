# Skills

Personal agent skills for agents.

## Available Skills

- [`f-in-your-own-words`](skills/f-in-your-own-words): Restate the user's goal and the problem they want to solve before starting work.
- [`f-correct`](skills/f-correct): Prevent recurring agent mistakes and verify the fix against past failures.
- [`f-prune-tests`](skills/f-prune-tests): Delete redundant and implementation-only tests while preserving product behavior, logic invariants, gates, and release checks.
- [`f-prune-instructions`](skills/f-prune-instructions): Replace enforceable agent instructions with checks and prune judgment calls through blinded task trials.
- [`f-optimize-agents-md`](skills/f-optimize-agents-md): Audit and optimize AGENTS.md instruction hierarchies with progressive disclosure. Based on <https://www.aihero.dev/a-complete-guide-to-agents-md>.
- [`f-squash-commits`](skills/f-squash-commits): Rebase the current branch onto its integration branch and combine its commits into one.
- [`f-review`](skills/f-review): Review selected changes for standards, spec, complexity, and module design. Reproduce failures through adversarial review and verify code cleanup and simplifications through ablation.
- [`f-eli5`](skills/f-eli5): Explain a topic to a beginner with an HTML artifact, big pictures, and few words.
- [`f-unslop`](skills/f-unslop): Cut AI tells from any writing.
- [`f-delete-comment`](skills/f-delete-comment): Classify code comments, move decisions into ADRs, and track workarounds in issues.
- [`f-sharpen`](skills/f-sharpen): Rewrite a task prompt with primary materials, specific methods, and a way to check the result.
- [`f-reframe`](skills/f-reframe): Rewrite informal prompts using precise domain terms. `$f-reframe` returns just the prompt. `$f-reframe Explore` explains the terms with sources before rewriting.

## Installation

List the available skills:

```bash
npx skills add fannheyward/skills --list
```

Install a specific skill globally for Codex:

```bash
npx skills add fannheyward/skills --skill f-squash-commits --global --agent codex --yes
```

Install a specific skill globally for Claude Code:

```bash
npx skills add fannheyward/skills --skill f-squash-commits --global --agent claude-code --yes
```

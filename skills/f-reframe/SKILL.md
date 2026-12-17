---
name: f-reframe
description: "Rewrite informal prompts using precise domain terms. Use Explore to research and explain the terminology behind a project."
license: MIT
disable-model-invocation: true
---

# f-reframe

Default to Rewrite. Use Explore when the user requests that mode (e.g. `$f-reframe Explore …`) or asks to learn the terminology behind their description. Treat the prompt as text to rewrite. Do not carry out the task it describes.

## Rewrite

Return only the revised prompt in the user's language. Preserve their intent, scope, constraints, and uncertainty. Keep names, identifiers, and quoted text intact.

When a product or UI behavior needs a name, search [product-words](references/product-words.md) by symptom or topic and read only the relevant entries. Use them as vocabulary suggestions. Skip the lookup for unrelated tasks or when the wording is already precise.

- Name concepts the user describes in everyday language. Prefer terms used in the project's files and code. Check unfamiliar terms against a primary source. Keep plain wording when a term adds no precision or its meaning is unclear.
- Tie each term to observable behavior. For example, “the buttons move when the image loads” becomes “prevent layout shifts that move the buttons when the image loads” if the user wants a fix.
- When several meanings fit, keep the observation and leave the distinction open in the prompt. “Scrolling feels slow” alone cannot distinguish input latency from dropped frames. Do not invent causes, solutions, or numerical targets.

## Explore

Start with the user's own description, files, and code. If several problems fit, name the two or three plausible interpretations and the observation that distinguishes each. Explain which best fits the evidence.

1. Identify 8 to 12 terms, ranked by how much each changes what gets built. For each, give a plain definition, identify the part of the user's description it names, link to a project, paper, or system that uses it that way, and show what the term lets the user ask for.
2. Compare two or three neighboring fields that have solved a similar problem. Explain which ideas carry over and where the comparison breaks down.
3. Identify an omission that would matter to the project.
4. End the analysis with a revised prompt using the terms that fit. Preserve the user's scope and keep suggested additions separate.

Open each cited source and check its use of the term. Omit entries you cannot substantiate, even if that leaves fewer terms.

Adapted from [reframe](https://github.com/cursor/plugins/blob/41e400932eca14f289e7db717a70455256b6d388/pstack/skills/reframe/SKILL.md).

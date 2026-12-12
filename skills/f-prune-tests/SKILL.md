---
name: f-prune-tests
description: Delete redundant and implementation-only tests while preserving product behavior, logic invariants, gates, and release checks.
disable-model-invocation: true
---

# f-prune-tests

Review every existing test in the repository unless the user narrows the scope. Work in batches until every case has a decision. Delete rejected tests unless the user requests a review only.

## Protect gates first

Build an inventory from test discovery, source files, scripts, and CI workflows. Include skipped cases and individual parameter rows. Trace required checks through their commands and selectors.

Keep every gate test and every check that helps build, package, or release the product correctly, even if it duplicates another test or inspects implementation details. Preserve their assertions, fixtures, and execution paths. A required suite protects every case it selects. Running in an advisory CI job alone does not make a test a gate. If evidence points to a gate but its scope is unclear, retain the affected cases and flag the uncertainty.

## Judge each remaining case

Ask **what could go wrong if this expectation stopped holding?** State the input or condition, the required outcome, and the concrete product defect or logic error the assertion would catch. Ground the rule in requirements, caller expectations, domain constraints, or a past failure. A description of what the code does today is insufficient.

For example, retrying a timed-out payment with the same key must leave exactly one charge. Keep a test that would catch a second charge. Delete one that only counts calls to a private retry helper.

- Keep the clearest test for each distinct failure. Preserve cases that expose different boundaries or failure paths even when they expect the same result.
- Delete duplicates and tests that only mirror implementation choices. In mixed tests, remove incidental assertions while preserving the behavioral check.
- When the evidence for a distinct product or logic assumption remains weak, delete the case. Favor deletion over speculative coverage.

## Verify the result

Remove only test support left unused by these deletions. Leave production behavior and gate configuration intact. Compare discovery before and after, account for every removal, and confirm all protected checks still run as configured. Run the surviving tests and available non-publishing gate checks.

Report counts kept and deleted, the assumptions and gates preserved, reasons for deletions, and any failures or verification gaps. Identify any unreviewed cases as unfinished work.

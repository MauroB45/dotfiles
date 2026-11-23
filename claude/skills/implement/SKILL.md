---
name: implement
description: Implement the approved plan with focused changes and relevant validation.
disable-model-invocation: true
---

# Implement

Read the requirements, `plan.md` from the notes directory, and relevant code. Take the requirements from the same source `/plan` uses: a filled-in `spec.md` in the notes directory, otherwise the Jira ticket keyed from the branch name. If neither is available, stop and say which source failed.

If `session.md` exists in the notes directory, read it and continue from its next action.

Know the goal and success criteria from the requirements before writing code;
work to them as described under **Goal alignment** in `CLAUDE.md`.

Implement the approved plan. Keep changes focused and follow existing project patterns.

If `plan.md` is absent or empty, the work came straight from `/investigate`. Agree a short ordered set of steps with the user first, then implement those. Do not create `plan.md`.

Before writing code, identify sensible commit boundaries (see **Commits**) and confirm them with the user.

For each step:

- make the smallest coherent change
- preserve type safety
- update/add tests when behaviour changes
- run focused validation where useful
- tick items and milestones in `plan.md`, when it exists, only once verified

When a milestone completes, give the checkpoint from `CLAUDE.md`.

If the plan is materially wrong, conflicts with the requirements, or requires a significant change of direction, stop and explain its impact on the goal rather than silently deviating.

When the user confirms a decision that changes behaviour, scope or acceptance criteria, use the `requirements` skill before implementing it.

Avoid unrelated refactors, speculative abstractions, and new dependencies unless explicitly approved.

## Tests

Use the test seams confirmed during `/plan`, or agree them with the steps when there is no plan.

Prefer observable behaviour over implementation details, existing project test patterns, the highest practical seam, regression tests for bug fixes, and focused assertions over broad snapshots.

Avoid unnecessary mocking and tests that only increase coverage.

For Vue, test through the component's or composable's public behaviour where practical. For Vitest, follow existing mocking and setup conventions. Vue router should use `vue-router-mock`.

## Validate

Prefer the smallest relevant checks first:

1. affected tests
2. typecheck
3. lint
4. broader suites when warranted

Do not hide failures; distinguish introduced failures from existing ones.

## Complete

Once the steps are implemented and validated, and before preparing the last
commit, run the `review-change` skill on the whole change. Do not wait to be
asked.

Its summary is the completion report. Add, when they apply:

- what changed, in a few lines
- deviations from `plan.md`
- requirement edits declined or deferred, and confirmation they were not
  implemented

For a small task, a few lines covering the same points are enough.

Prepare the last commit only once the review reports ready, or the user
accepts the open items it lists.

If `session.md` exists in the notes directory, set its `status` to `done`
and `updated` to today once the last commit is in. Do not create one.

Never run `git commit`; give me the command instead. Do not push unless explicitly requested.

## Commits

Implement in small, coherent commits.

Prefer **vertical commits** that deliver one complete behavioural increment across the necessary layers, including its tests.

A good commit should:

- represent one logical user/system behaviour
- include all layers needed for that behaviour
- include relevant tests
- leave the repository valid and reviewable
- avoid mixing unrelated cleanup or refactors

Avoid horizontal commits such as "update API", "update UI", then "add tests" when those changes only make sense together.

A preparatory refactor may be its own commit when it preserves behaviour and genuinely enables subsequent vertical changes.

At each boundary:

1. run focused validation
2. review the diff
3. prepare the commit message following the procedure in `CLAUDE.md`, and present it with a review brief (see **Review brief**) before waiting for approval
4. give me the commit command and wait until I say it is committed, then continue

At the last boundary, complete the review (see **Complete**) before step 3.

Do not force one commit per checklist item.

## Review brief

Make the commit easy to review before approval. Above the draft message, give:

- **Change**: the behaviour this commit adds or fixes, in a sentence or two
- **Strategy**: how it was done and why, including any alternative considered and rejected
- **Where to look**: files in the order to read them, one line each on what changed and what to check
- **Validation**: what was run and the result
- **Risks**: anything uncertain, deferred or worth a closer look

Point to `file_path:line_number` for the parts that need judgement.

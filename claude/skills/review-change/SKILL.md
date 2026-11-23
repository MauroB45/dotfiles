---
name: review-change
description: Independent, read-only review of the whole current change, and a check against its authoritative requirements, before the final commit. Run by /implement at completion.
user-invocable: false
---

# Review change

Review the whole change with fresh-context reviewer agents, check it against
the authoritative requirements, and report whether it is ready to commit.
You coordinate and fix; the reviewers only read.

## Collect the change

1. **Base:** the branch `new-task --base` stacked the work on, when the
   conversation or `session.md` says so; otherwise `origin/HEAD`. Say which
   base you used.
2. Write everything since the base, committed and uncommitted, to a file the
   reviewers can read, and list new files:

   ```sh
   mkdir -p .review && git diff "$(git merge-base <base> HEAD)" > .review/review.diff
   git diff --name-only "$(git merge-base <base> HEAD)"
   git ls-files --others --exclude-standard
   ```

   The untracked files are new work the diff does not show; the reviewers
   read them whole. Together the two lists are the changed files the review
   must cover.

## Choose reviewers

`review-correctness` always, plus at most two specialists, by risk:

| Agent | Add when |
| ----- | -------- |
| `review-vue-ts` | `.vue` or `.ts` changes touch logic, reactivity or types, not only copy or styles |
| `review-tests` | behaviour changed, or tests were added or changed |
| `review-design` | new modules or abstractions, changes to shared code, or a diff over about 300 lines |

When three specialists qualify, keep the two closest to the change's main
risk. A small, contained change gets correctness alone. Run no reviewers
only when no executable behaviour changed (docs, comments, copy, formatting),
and say so.

State the choice and why in one line. Do not ask for approval.

## Run

Run the chosen agents in parallel. Give each only:

- the absolute path to `.review/review.diff`, and the untracked files
- the changed-file list
- the requirements text: ticket description and acceptance criteria, or
  `spec.md`
- the review lessons, when present: `Work/repos/<repo>/Reviews/review-lessons.md`
  in the vault, read by you and pasted in

Nothing else from this conversation, so the review is not anchored on how the
work was done.

Compare each reviewer's **Files reviewed** with the changed files. If
`review-correctness` missed any, run it again on those files. Report any gap
that remains.

## Confirm and resolve

Open the cited code for every finding and check the evidence. Drop what you
cannot confirm, and say how many. Merge findings about the same problem.

Fix confirmed Bugs, and Risks that affect the requirements, without asking,
through the normal `/implement` steps: test, then validate. Rerun only a
reviewer whose finding needed a non-trivial fix. Raise Questions, and any fix
that would expand scope, for a decision. List Suggestions as optional; do not
act on them.

## Check the requirements

Use the source `/implement` uses. For a Jira ticket, fetch it again now,
with its comments. For local work, read `spec.md`, or the ticket in its
`promoted-to`.

Separate confirmed requirements (the description, acceptance criteria, and
decisions the ticket or a comment records as agreed) from suggestions and
unresolved discussion. Only confirmed requirements count.

Then:

- each acceptance criterion: met, partially met or not met, with evidence:
  a test, `file:line`, or a check you ran
- behaviour the change adds that no requirement asks for
- decisions confirmed during this work (in the conversation, `plan.md` or
  `session.md`) that the requirements do not reflect

Classify each discrepancy:

- **Implementation issue:** the code does not meet a confirmed requirement.
  Fix it, as above.
- **Ticket clarification:** a confirmed decision is missing from the
  requirements. Propose the edit through the `requirements` skill, which
  shows the current and proposed text with the supporting decision, waits
  for approval, rechecks the ticket before writing and verifies after.
- **Unresolved scope:** code and requirements disagree and no confirmed
  decision settles it. Ask the user; change neither the code nor the ticket
  until they decide.
- **Aligned:** nothing to do.

Never edit the requirements to make the code look correct.

If the ticket cannot be fetched, say so and report Requirements as
unverified, not met.

## Report

```markdown
**Requirements:** Met / Partially met / Unresolved
- <criterion>: met / partially met / not met · <evidence>

**Code review:** <reviewers run, and why>
- F<n> · <Type> · <one-line summary> · <file:line>: <effect and the fix or question>
Fixed: F<n> <one line each>. Dropped as unconfirmed: <count>.

**Jira updates:** None needed / Proposed / Approved and applied / Deferred

**Validation:** <checks run and results; what was not verified>

**Alignment:** <whether the change still serves the original goal, and any deviation>

**Next:** <fix findings / decide <question> / prepare the commit>
```

Write "None" for a section with nothing in it. Put optional Suggestions in a
collapsed `<details>` block under **Code review**. Add no other commentary.

The change is ready only when no confirmed Bug or significant Risk is open,
no scope is unresolved, and no approved requirement edit is unapplied. If
anything remains, say "Not ready" and list it.

Remove `.review/review.diff` once the report is written.

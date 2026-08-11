---
name: pr-lifecycle
description: >
  Run a GitHub pull request through its full lifecycle from the terminal with the `gh` CLI:
  deciding where to cut the work, sizing, title and description, draft vs ready, reviewers,
  the protocol when CI goes red, responding to review feedback, merging into `dev`, and
  post-merge cleanup.
  Trigger: When starting a feature, module, refactor or any multi-file change that will become
  one or more pull requests — the cut is decided before code is written, not at PR time; and
  when opening, sizing, splitting, describing, un-drafting, merging, or cleaning up a GitHub
  pull request, or when a PR's checks fail or a reviewer leaves comments.
  NOT for creating issues or issue-first approval gates, project-specific label taxonomies,
  branch naming rules, commit message conventions, or stacked/chained PR mechanics (tracker
  branches, rebase chains) — every PR here merges independently into `dev`.
allowed-tools: Bash(gh:*), Bash(git:*)
license: Apache-2.0
metadata:
  author: KritiusOne
  version: "1.0"
---

## When to Use

- **Starting** a feature, module, refactor or any multi-file change — decide the cut here,
  before writing code. See `references/partition.md`.
- Opening a PR, writing its title and description, or moving it out of draft.
- A PR's checks went red, or a reviewer left comments.
- Merging into `dev` and cleaning up afterwards.

## Delivery Model

Three rules the whole skill rests on:

1. **Everything targets `dev`.** Every PR branches from `dev` and merges to `dev`. No stacked
   or chained PRs, no tracker branches, no rebase chains.
2. **Cut by logical unit, never by line count.** The criteria live in `references/partition.md`.
3. **~2000 changed lines is a smell, not a gate.** Crossing it means re-check whether this is
   one idea — not mechanically split it.

## Critical Patterns

**1. Decide the cut BEFORE writing code.** Retrofitting a split onto a finished branch is
where the wasted days come from. Read `references/partition.md` at the start of the work.

**2. A PR that only compiles once the NEXT PR lands is not a PR.** It is half of one. Either
merge them, or declare the foundation explicitly (see test 3 in `references/partition.md`).

**3. The bigger the PR, the more the description does the work.** At 200 lines the description
is a courtesy. At 2000 it is the difference between a review and a rubber stamp. Review
defect-detection drops sharply past a few hundred lines *per sitting* — a large PR stays
reviewable only when it tells the reviewer where to start and what to read closely.

**4. Never push to a PR while it is under active review** without saying so in a comment.
Silent force-pushes destroy the reviewer's place in the diff.

## PR Title

One line, imperative, states the single idea. If the title needs "and", the PR is two PRs.

```
add invoice cancellation to Billing
migrate orders table to UUID primary keys
fix N+1 in the customer list query
```

## PR Description

Required sections. Anything else is optional; these are not.

```markdown
## What
One paragraph. What this PR does, in behaviour terms — not a file list.

## Why
The motivation. Link the issue or design doc. If this is foundation with no consumer
yet, say so HERE and name the PR that will consume it.

## Reading order
Where to start and what depends on what. Required above ~500 changed lines.
1. `domain/invoice.ts` — the model, everything else follows from it
2. `use-cases/cancel-invoice.ts` — the actual logic, read closely
3. the rest is wiring and DTOs, skim

## How to test
Exact commands, and what a reviewer should see. Not "run the tests".

## Risk & rollback
Blast radius, migrations, feature flags, and how to undo this if it goes wrong.

## Out of scope
What a reviewer might expect to find here and deliberately will not.
```

`Reading order` is what makes a large PR reviewable. Skip it on small PRs; never skip it
on large ones.

## Draft vs Ready

| State | Means | Use when |
|-------|-------|----------|
| Draft | Not asking for review time | Work in progress, or CI still red |
| Ready | Reviewers may start now | Green CI, description complete, self-review done |

Open as draft by default. Self-review your own diff before marking ready — read it as a
stranger would. **Never mark ready with red CI**; it burns a reviewer on a known failure.

## Reviewers

Assign deliberately: someone who knows the domain, plus anyone owning code you touched
(`CODEOWNERS` handles the second automatically). One or two reviewers — a crowd diffuses
responsibility and nobody reads it.

## When CI Goes Red

Fix order matters. Never re-run and hope.

1. **Read the failure.** `gh pr checks`, then the actual log. Not the summary.
2. **Reproduce locally.** If it fails only in CI, that is the bug — environment drift is a
   real finding, not an inconvenience.
3. **Fix forward in the same PR.** A red PR does not get a follow-up PR to make it green.
4. **Flaky?** Say so in a comment and link the flake. Never re-run silently until green —
   that trains everyone to ignore CI.
5. **Move back to draft** if the fix will take more than a moment and reviewers are waiting.

## Responding to Review Feedback

- Answer **every** comment — with a change, or with a reason. Silence reads as dismissal.
- Push fixes as new commits while the review is open, so the reviewer can diff incrementally.
  Squash happens at merge; you lose nothing.
- Disagreeing is fine. Disagree with a technical reason, then let the reviewer decide.
- Resolve a thread only after the reviewer's point is addressed — not to clean up the view.
- Big scope change from feedback? Split it out and link the follow-up rather than growing
  the PR past its one idea.

## Merge

**Squash by default.** One PR is one logical unit, so it becomes one commit on `dev` with the
PR title as its subject and the PR number in the body. Merge commits belong to release
branches, not feature work; rebase-merge only when individual commits genuinely need to
survive in `dev` history.

Before merging: CI green, every thread resolved, description still accurate — people forget
to update it after review changes.

## Post-Merge Cleanup

Delete the remote branch on merge, then clean up locally. Stale branches multiply fast.

## Commands

```bash
# Size signal before opening — see references/partition.md for exclusions
git diff --shortstat dev...HEAD

# Open as draft against dev
gh pr create --base dev --draft --title "..." --body-file pr-body.md

# Checks and logs
gh pr checks
gh run view --log-failed

# Size after opening
gh pr view --json additions,deletions,changedFiles

# Review threads
gh pr view --json reviews,comments

# Ready, then merge
gh pr ready
gh pr merge --squash --delete-branch

# Local cleanup
git checkout dev && git pull --prune && git branch -d <branch>
```

## Resources

| Resource | Type | Scope |
|----------|------|-------|
| `gh` binary | Shell | `Bash(gh:*)` — GitHub API via the user's authenticated CLI |
| `git` binary | Shell | `Bash(git:*)` — local diff/branch inspection and post-merge cleanup |
| GitHub REST/GraphQL API | Network | Outbound HTTPS to the remote `gh` is authenticated against |
| `gh` stored credentials | Secrets | Read-only, managed by `gh auth`; this skill never reads or writes tokens |
| Repository working tree | File | Read-only diff inspection; writes only the PR body file it is told to |

## Checklist Before Marking Ready

- [ ] One idea — the title needs no "and".
- [ ] `dev` stays green with this PR alone.
- [ ] New public surface is consumed here, or declared as foundation with its consumer named.
- [ ] Under ~2000 changed lines, or re-checked and genuinely one idea.
- [ ] Description complete; `Reading order` present if the diff is large.
- [ ] Self-reviewed the full diff.
- [ ] CI green.

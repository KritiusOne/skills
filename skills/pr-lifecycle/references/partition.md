# Where to cut a change into PRs

> This file owns ONE question: **where does a change stop being one PR and become two?**
> Everything else about the PR lifecycle lives in `SKILL.md`.

## The rule

**Cut along the smallest logical unit that leaves `dev` green and reads as one complete idea.**

Not by line count. Line count is a *symptom*, never a criterion — cutting by number splits
where nothing hurts and breaks where everything does. A 400-line generated CRUD layer and
80 lines of domain logic are not the same review, and no counter can tell them apart.

## The three tests

A slice is a valid PR when all three hold:

| # | Test | Fails when |
|---|------|-----------|
| 1 | **One idea** — the title states a single thing, with no "and" joining unrelated work | The title needs "and", or the description has two "Why" paragraphs |
| 2 | **`dev` stays green alone** — merged by itself, the branch builds and the suite passes | It only compiles once the *next* PR lands |
| 3 | **Declared consumers** — every new public surface is either used in this PR, or explicitly declared as foundation | Dead code slips in unannounced |

Test 3 is the escape hatch, and it is deliberate. Foundation-only PRs are legitimate —
a schema migration, a shared kernel, a scaffolding pass. They are *not* legitimate by
accident. If nothing in this PR consumes what it adds, the description must say so and
name the PR that will.

## The ceiling

**~2000 changed lines**, excluding lockfiles, generated output, vendored code and snapshots.

This is a **smell threshold, not a gate**. Nothing blocks at 2001. Crossing it means one
thing: *your "one idea" is probably two — go back to test 1.* If you re-check and it is
genuinely one idea, ship it and use the description to carry the reviewer.

There is no size exception label, because there is no size gate to except.

```bash
# Before opening — signal only, excluding noise
git diff --numstat dev...HEAD -- . \
  ':(exclude)*.lock' ':(exclude)package-lock.json' ':(exclude)pnpm-lock.yaml' \
  ':(exclude)*.generated.*' ':(exclude)**/__snapshots__/**' \
  | awk '{a+=$1; d+=$2} END {print a+d" changed lines (excl. generated)"}'
```

## Choosing the axis

The tests above do not pick an axis for you — different work cuts differently. Match the
shape of the change:

### Vertical — one use case, all layers

```
PR 1  "create invoice"   entity . repo . use case . controller . dto . openapi . UI . tests
PR 2  "list invoices"    entity . repo . use case . controller . dto . openapi . UI . tests
```

Each PR is independently shippable, revertable, and **parallelisable** — two people can
work two use cases without touching each other. Default for feature work.

### Horizontal — one layer, all use cases

```
PR 1  entities + repositories
PR 2  use cases
PR 3  controllers + router + dto + openapi
PR 4  UI
```

Legitimate for migrations, schema-first work already agreed in a design doc, and greenfield
bootstrap where the first vertical slice would drag the whole foundation in anyway.

Two costs to accept with open eyes:

- **PRs 1 and 2 fail test 3 by construction.** Nothing consumes them yet, so each must
  declare itself as foundation and name its consumer.
- **It serialises.** Layers are chain-dependent and this workflow has no stacked PRs, so
  PR 2 cannot open until PR 1 is in `dev`. One PR at a time, per chain.

### By domain — one bounded context, all layers

```
PR 1  Billing     entity -> UI
PR 2  Inventory   entity -> UI
```

Large but self-contained and parallelisable. Watch what is shared *between* domains —
shared kernel usually wants its own foundation PR first.

## Deciding, in order

1. Is this a migration or schema-first work already designed? → **horizontal**, declare foundation.
2. Does the change span whole bounded contexts? → **by domain**.
3. Anything else, and by default → **vertical**, one use case per PR.
4. Run the three tests. Then check the ceiling.
5. Over ~2000 lines → back to test 1. Under, and all three tests pass → open it.

## What this replaces

This supersedes the 400-line cognitive budget, `size:exception`, tracker branches and
stacked-PR chains. Every PR here branches from `dev`, merges to `dev`, and stands alone.

---
name: tidying
description: Spots tidying opportunities (structural cleanup with no behavior change) during a task or code review and suggests keeping them separate from behavior changes before committing. Use when a larger task reveals bad names, duplication, confusing conditionals or dead code that aren't part of the feature or fix itself, or when the user mentions tidying or "tidy first".
---

# Tidying

*Tidying* (a concept from Kent Beck's "tidy first") is a small structural cleanup that doesn't change observable behavior: renaming a badly named variable, extracting a function, reordering code, removing dead code, simplifying a conditional. It differs from a behavior change (feature or fix), which alters what the system does.

Read these when a case isn't obvious or the user asks for the reasoning:

- `references/concepts.md`: tidying, behavior change and tidy first (why to separate the two and when to tidy)
- `references/guard-clauses.md`: how to flatten nested conditionals, with an example
- `references/dead-code.md`: code that never runs, and why to just remove it
- `references/normalize-symmetries.md`: the same thing done in different ways, and why to pick one
- `references/pass-through-wrapper.md`: wrapping an awkward function in the call you wish you had
- `references/reading-order.md`: arranging a file in the order a reader would want to find things
- `references/cohesion-order.md`: moving the pieces that change together next to each other
- `references/declarations-together.md`: keeping a variable's declaration and initial value in the same place
- `references/explaining-variables.md`: pulling part of a long expression into a well-named variable
- `references/explaining-constants.md`: replacing unexplained or repeated literals with named constants
- `references/explicit-parameters.md`: making the data a function uses visible in its signature
- `references/chunk-statements.md`: separating the steps of a long block with blank lines
- `references/extract-helper.md`: moving a block with a clear purpose into its own function
- `references/one-pile.md`: inlining code split into too many tiny pieces, then tidying again
- `references/explaining-comments.md`: writing down what the code doesn't make clear
- `references/redundant-comments.md`: removing comments that only repeat the code
- `references/chaining.md`: how one tidying makes the next one visible, and when to stop

## This skill warns, it doesn't act

In any context, its job is to **point out** the opportunity. Don't tidy code without first telling the user and asking whether it should be done. Apply it only after explicit confirmation, and separately from the behavior change.

If the user has already asked for the cleanup, that is the confirmation: do it, within the scope they asked for.

## How to identify it

If the change can be described without a business verb ("adds", "fixes", "allows", "enables"), it's probably tidying. Common signs in the code you're already touching:

- A variable, parameter or function with a vague name (`data`, `temp`, `res`, `cb`).
- Duplicated logic.
- A confusing or deeply nested conditional that can be simplified without changing the result, for example with guard clauses (see `references/guard-clauses.md`).
- Dead code: something exported or declared but never used, an unreachable branch (see `references/dead-code.md`).
- The same thing done in different, interchangeable ways in nearby code (see `references/normalize-symmetries.md`).
- A function that's awkward to call, with confusing parameters or a name that doesn't fit how it's used (see `references/pass-through-wrapper.md`).
- A file whose elements are in an order that's hard to follow, such as helpers before the main function (see `references/reading-order.md`).
- Pieces that always change together but are far apart, so a change means jumping around the file (see `references/cohesion-order.md`).
- A variable declared in one place and given its value somewhere else (see `references/declarations-together.md`).
- A long expression that takes effort to understand (see `references/explaining-variables.md`).
- A number with no explanation, or the same string repeated across the code (see `references/explaining-constants.md`).
- A function that reads from a large options object or from `process.env` instead of receiving what it needs as parameters (see `references/explicit-parameters.md`).
- A long block where distinct steps run together with no separation (see `references/chunk-statements.md`).
- A block inside a function with an obvious purpose of its own, or calls that must always happen in a certain order (see `references/extract-helper.md`).
- A single flow split into so many tiny functions that following it means jumping around (see `references/one-pile.md`).
- Code that took effort to understand and has nothing explaining why it works that way (see `references/explaining-comments.md`).
- A comment that says exactly what the code below it already says (see `references/redundant-comments.md`).

Before calling it tidying, make sure behavior really stays the same. Check for usages outside the obvious places (public APIs, dynamic references, configuration, other repositories). If you can't be sure, say so. If behavior would change, it's not tidying.

## During a feature or fix

**Don't mix tidying with the behavior change.** When you notice an opportunity:

1. Tell the user what would be cleaned up and where, in a sentence or two.
2. Ask whether they want to do it, in its own commit (see "Where tidyings go"), or leave it.
3. Carry on with the original task if they'd rather leave it. Don't insist.

Group small findings into one message instead of interrupting for each one. Mention only what's relevant to the code being touched: this isn't a hunt across the whole codebase.

Being able to tidy something isn't, by itself, a reason to do it. Suggest it when it helps the work at hand or the next person reading that code.

## Where tidyings go

A tidying needs a place to land; without one, it just doesn't get done.

**By default, it goes in the same pull request as the behavior change, in a commit of its own.** The tidying stays next to the code it helps, without the overhead of a separate PR, and the commits still keep structure and behavior apart for whoever reviews or reverts them.

- If the tidying is large and doesn't help the current change, suggest leaving it for later as a separate task instead of adding it to this PR.
- Keep it to a few tidyings per PR, limited to the code the PR already touches and to what the next behavior change needs (see "Batch size" in `references/concepts.md`).
- Choose the order case by case:
  - **Tidying first** when it makes the behavior change easier to make or to understand.
  - **Behavior change first** when the tidying touches the same file but not the same lines, or when it only became clear along the way.
- If the project prefers tidyings in separate PRs (check its contribution docs, or ask), follow that instead: one PR for a run of tidyings, another for the behavior change, and a new PR each time the work switches between the two.
- If tidying and behavior change end up mixed in the same uncommitted work, don't commit them together. Split them into separate commits; if they can't be separated cleanly, suggest starting over with the tidying first (see "Untangling" in `references/concepts.md`).

## During a code review

- Report tidying as a **non-blocking** note, with the file, the location and what would be cleaned up. It shouldn't be treated as a defect or prevent a merge.
- Suggest doing the cleanup in a commit of its own, in the same PR or a separate one (see "Where tidyings go").
- **Never** apply the cleanup as part of the review.

## Commit message

Follow the convention the project already uses: check its contribution docs and recent history. The message format is the user's choice, so suggest it, don't impose it.

If there's no clear convention, a good suggestion is the `refactor` type from Conventional Commits:

```
refactor(scope): short description of the cleanup
```

It already covers this case, so there's no need to create a "tidying" type. When the cleanup is related to a feature or fix, reusing the same scope makes the connection easier to see.

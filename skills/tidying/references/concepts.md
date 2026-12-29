# Concepts

The ideas behind this skill. They help decide whether something is tidying and how to explain it to the user.

## Tidying

A small structural cleanup that doesn't change observable behavior: renaming, extracting, reordering, removing dead code, simplifying a conditional. Each one is small enough that it's easy to review and hard to disagree with.

**In practice:** if it needs a long explanation or touches many files, it's probably no longer a tidying but a larger refactoring, and deserves its own task.

## Behavior change

A feature or a fix: it alters what the system does. It can usually be described with a business verb ("adds", "fixes", "allows", "enables").

**In practice:** when a cleanup also changes a result, an error, an order or a side effect that someone may depend on, treat it as a behavior change, however small.

## Tidy first

Kent Beck's idea of treating structural changes and behavior changes as separate things, and deciding when to do the tidying: before the behavior change, after it, or not at all.

**Why separate them:**

- **Easier to review.** The reviewer knows whether to look for "does it still do the same?" or "does it do the right thing?".
- **Easier to revert.** Undoing a feature doesn't undo the cleanup, and vice versa.
- **Easier to investigate.** When something breaks, the commit that changed behavior stands out.

**When to do it:**

- **First**, when it pays off right away, either in understanding the code or in making the behavior change cheaper, and it's clear what to tidy and how.
- **After**, when leaving it for the next time this code changes would cost more than doing it now, or when the work wouldn't feel finished without it. It also fits when the better structure only became clear along the way.
- **Later**, when there's a large batch of tidyings with no immediate payoff, but finishing them will pay off eventually. That batch can be worked through in small pieces, as separate tasks.
- **Never**, when this code won't change again and there's nothing to learn from improving its design.

## Batch size

If a tidying is a structural change that makes the next behavior change easier, how many of them should come before that change? It's a Goldilocks problem: not too many, not too few.

- **Too many at once:** more chance of conflicts with other people working on the same files, more chance that one of them changes behavior by accident (and the harder it is to find which), and more tidying done just in case, beyond what the next change needs.
- **Too few:** each batch has a fixed cost to open, review and merge. With batches that are too small, that cost outweighs what they save. Making review cheaper (see below) lowers that cost and makes small batches worth it.

**In practice:** tidy what the next behavior change needs, and stop there.

## Reviewing tidyings

A tidying is small and doesn't change behavior, so it's quick to review: the only question is whether the code still does the same thing.

- **Same PR, separate commits:** the reviewer can go commit by commit, skim the `refactor` ones and spend their attention on the behavior change.
- **Separate PRs:** Kent Beck goes further. Once a team is used to small, safe tidyings, he suggests not requiring review before merging tidying-only PRs. They wait less, and that encourages making them even smaller.

Whether tidyings skip review is a team decision. Never skip a project's review process, or suggest skipping it, on your own.

## Rhythm

Tidying for more than an hour before getting to the behavior change is a warning sign. Most of the time it means the work has gone beyond the minimum structure the change needed. Sometimes, though, the code really is in such a state that hours of tidying first are worth it.

Even then, it doesn't stay that way for long. Changes tend to happen again and again in the same areas of the code, so the next ones will mostly land on code that has already been tidied. After a while, running into untidy code becomes the exception, even if most of the system has never been touched.

## Untangling

Sometimes tidyings and behavior changes end up mixed in the same work in progress. One way out is to throw that work away and start again, doing the tidying first. It's more work, but the result is a sequence of commits that makes sense when read in order.

That matters because code doesn't only tell the computer what to do. It also explains to other people what you meant, and the history of commits is part of that explanation.

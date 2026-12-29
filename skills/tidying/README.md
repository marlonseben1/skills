# tidying

A skill that makes Claude **notice small structural cleanups** while working on something else, and suggest keeping them separate from the behavior change.

## What it does

- **During a feature or fix:** points out bad names, duplication, confusing conditionals or dead code in the code being touched, and asks whether to clean it up separately.
- **During a code review:** reports those opportunities as non-blocking notes.
- **When committing:** suggests a separate commit, following the project's own message convention. If there isn't one, it suggests `refactor(scope): description`.

It only warns: no code is tidied without confirmation.

## Concepts it keeps in mind

- [Tidying, behavior change and tidy first](references/concepts.md)
- [Guard clauses](references/guard-clauses.md)
- [Dead code](references/dead-code.md)
- [Normalize symmetries](references/normalize-symmetries.md)
- [Pass-through wrapper](references/pass-through-wrapper.md)
- [Reading order](references/reading-order.md)
- [Cohesion order](references/cohesion-order.md)
- [Declaration and initialization together](references/declarations-together.md)
- [Explaining variables](references/explaining-variables.md)
- [Explaining constants](references/explaining-constants.md)
- [Explicit parameters](references/explicit-parameters.md)
- [Chunk statements](references/chunk-statements.md)
- [Extract helper](references/extract-helper.md)
- [One pile](references/one-pile.md)
- [Explaining comments](references/explaining-comments.md)
- [Redundant comments](references/redundant-comments.md)
- [Chaining](references/chaining.md)

## Structure

```
tidying/
├── SKILL.md                      # instructions loaded by Claude
├── README.md                     # this file (for humans)
└── references/                   # details, read on demand
    ├── concepts.md               # tidying, behavior change, tidy first
    ├── guard-clauses.md          # flattening nested conditionals
    ├── dead-code.md              # removing code that never runs
    ├── normalize-symmetries.md   # one way to do each kind of thing
    ├── pass-through-wrapper.md   # the call you wish you had, over the old one
    ├── reading-order.md          # arranging a file for its readers
    ├── cohesion-order.md         # keeping what changes together, together
    ├── declarations-together.md  # declaring a variable where it gets its value
    ├── explaining-variables.md   # naming parts of a long expression
    ├── explaining-constants.md   # naming unexplained or repeated literals
    ├── explicit-parameters.md    # showing in the signature what a function uses
    ├── chunk-statements.md       # blank lines between steps
    ├── extract-helper.md         # a block with a clear purpose becomes a function
    ├── one-pile.md               # inlining over-split code, then tidying again
    ├── explaining-comments.md    # writing down what the code doesn't show
    ├── redundant-comments.md     # removing comments that repeat the code
    └── chaining.md               # one tidying leading to the next
```

## Source

Based on my own work experience and on my reading of _Tidy First?_ (Kent Beck, O'Reilly).

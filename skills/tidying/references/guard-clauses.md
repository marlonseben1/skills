# Guard clauses

Checks at the start of a function that handle special or invalid cases and return early. They leave the main logic without nesting, and are a common way to tidy a confusing conditional.

## Example

```javascript
// Nested
function getDisplayName(user) {
  if (user) {
    if (user.nickname) {
      return user.nickname;
    } else {
      return user.name;
    }
  } else {
    return "Guest";
  }
}

// With guard clauses
function getDisplayName(user) {
  if (!user) {
    return "Guest";
  }

  if (user.nickname) {
    return user.nickname;
  }

  return user.name;
}
```

## In practice

- Use them when the main logic is buried inside nested conditionals that only validate input or rule out special cases.
- Invert the condition carefully: `if (user)` becomes `if (!user)`. With comparisons, `a > b` becomes `a <= b`, not `a < b`, and in JavaScript even that isn't an exact inverse if `NaN` can show up.
- Check that every path still returns the same result, including the edge cases. If one changes, it's a behavior change (see `concepts.md`).
- Don't force it: when both branches are equally important, a plain `if`/`else` communicates that better.

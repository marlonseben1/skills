# Cohesion order

Move code so that the pieces you'd have to change together sit next to each other. Where `reading-order.md` arranges a file for someone reading it, this arranges it for someone about to change it.

## Example

```javascript
// Before: adding a column means hunting for two functions far apart
export function toCsvRow(user) {
  return [user.name, user.email].join(",");
}

export function sendInvite(user) {
  // ...
}

export function deactivate(user) {
  // ...
}

export function fromCsvRow(row) {
  const [name, email] = row.split(",");
  return { name, email };
}

// After: the two halves of the CSV format are neighbors
export function toCsvRow(user) {
  return [user.name, user.email].join(",");
}

export function fromCsvRow(row) {
  const [name, email] = row.split(",");
  return { name, email };
}

export function sendInvite(user) {
  // ...
}

export function deactivate(user) {
  // ...
}
```

## In practice

- A small gain in cohesion can be enough to make the next behavior change easier. That makes it a good tidying to do right before one.
- Code that's easier to read because related pieces sit together sometimes reveals how to remove the coupling between them.
- When removing the coupling isn't worth it, having the coupled pieces side by side at least makes it cheaper to keep living with it.
- Same rules as `reading-order.md`: only move code, and watch out for `const` and `class` declarations that are used when the module loads.

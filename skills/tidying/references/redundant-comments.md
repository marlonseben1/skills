# Redundant comments

A comment that only repeats what the code already says adds reading without adding information. Remove it.

## Example

```javascript
// Before
// Returns the user with the given id
function getUserById(id) {
  // Find the user in the list
  return users.find((user) => user.id === id);
}

// After
function getUserById(id) {
  return users.find((user) => user.id === id);
}
```

## In practice

- Code is written for other people as much as for the computer. When it already says clearly what it does, a comment saying the same thing is noise.
- Comments become redundant as the code improves. After an explaining variable, a constant or a helper gives a name to something, the comment that used to explain it may now just repeat that name.
- Remove only comments that repeat *what* the code does. A comment that explains *why*, or warns about something the code can't show, stays (see `explaining-comments.md`).

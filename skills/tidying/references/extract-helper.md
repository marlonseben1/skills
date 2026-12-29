# Extract helper

When a block inside a function has an obvious purpose and depends little on the code around it, move it into a function of its own. Name the new function after what it's for, not how it does it. This is the same move refactoring calls "extract method" or "extract function".

## Example

```javascript
// Before
function registerUser(form) {
  const email = form.email.trim().toLowerCase();
  return saveUser({ name: form.name, email });
}

// After
function registerUser(form) {
  const email = normalizeEmail(form.email);
  return saveUser({ name: form.name, email });
}

function normalizeEmail(email) {
  return email.trim().toLowerCase();
}
```

`normalizeEmail` says what the block is for. A name like `trimAndLowercase` would only repeat what the code already shows.

Don't overdo it: code split into too many tiny helpers becomes hard to follow (see `one-pile.md`).

## In practice

- Prefer the editor's automated refactoring (in VS Code, select the block and use "Extract to function") over doing it by hand. It works out the parameters and the return value and avoids mistakes.
- **To change a few lines in a long function:** first extract those lines into a helper, as a tidying. Then make the behavior change inside the helper only. The helper's signature shows exactly what those lines receive and return, and the behavior change becomes small and easy to review. If the helper doesn't earn its place afterward, move the code back into the function.
- **To make an order explicit:** when one call must always come before another, a helper that makes both calls in the right order keeps callers from getting it wrong:

  ```javascript
  // Every caller has to remember the order
  await db.connect();
  await db.migrate();

  // The helper keeps them together
  async function openDatabase(db) {
    await db.connect();
    await db.migrate();
  }
  ```

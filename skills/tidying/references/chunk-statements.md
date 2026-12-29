# Chunk statements

The simplest tidying of all. While reading a long stretch of code, you notice that one part does one thing and the next part does something else. Put a blank line between them.

## Example

```javascript
// Before
function registerUser(form) {
  const name = form.name.trim();
  const email = form.email.trim().toLowerCase();
  if (!email.includes("@")) {
    throw new Error("Invalid email");
  }
  const user = { name, email, createdAt: new Date() };
  saveUser(user);
  sendWelcomeEmail(user);
  return user;
}

// After
function registerUser(form) {
  const name = form.name.trim();
  const email = form.email.trim().toLowerCase();

  if (!email.includes("@")) {
    throw new Error("Invalid email");
  }

  const user = { name, email, createdAt: new Date() };
  saveUser(user);
  sendWelcomeEmail(user);

  return user;
}
```

## In practice

- A blank line costs nothing and shows the reader where one step ends and the next begins.
- A chunk with a clear purpose may later become a helper of its own (see `extract-helper.md`).

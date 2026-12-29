# Normalize symmetries

Code grows organically. With many people working in the same repository, the same thing ends up being done in different ways: each person brings their own habits, and nobody stops to compare. Each version works, but together they make the code harder to read.

The reader expects a difference in the code to mean something: a different intent or a different behavior. When two forms are interchangeable, that expectation is wrong. The difference only says that someone stopped following a pattern, but the reader can't know that without stopping to check.

## Example

```javascript
// Two ways of doing the same thing
async function loadUser(id) {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
}

function loadOrder(id) {
  return fetch(`/api/orders/${id}`).then((response) => response.json());
}

// Normalized: one way
async function loadUser(id) {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
}

async function loadOrder(id) {
  const response = await fetch(`/api/orders/${id}`);
  return response.json();
}
```

## In practice

- Aim for one consistent way of doing each kind of thing. Once it's consistent, a difference that remains stands out as a real one.
- Tidy one unnecessary variation at a time. Normalizing everything at once turns a small tidying into a large change that is hard to review.
- Make sure the forms really are interchangeable before unifying them. If one of them behaves differently, even in an edge case, unifying it is a behavior change (see `concepts.md`).

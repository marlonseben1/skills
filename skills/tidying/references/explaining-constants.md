# Explaining constants

A number in the middle of the code that says nothing about where it came from, or the same string typed again and again across files, makes the reader guess. Give the value a name: create a constant and replace the literal with it.

## Example

```javascript
// Before
if (session.idleMinutes > 30) {
  logout(session);
}

if (order.status === "awaiting_payment") {
  sendReminder(order);
}

// After
const SESSION_TIMEOUT_MINUTES = 30;
const ORDER_STATUS_AWAITING_PAYMENT = "awaiting_payment";

if (session.idleMinutes > SESSION_TIMEOUT_MINUTES) {
  logout(session);
}

if (order.status === ORDER_STATUS_AWAITING_PAYMENT) {
  sendReminder(order);
}
```

## In practice

- The same literal can show up in two places and mean different things. Give each meaning its own constant, even if the value is the same:

  ```javascript
  const SESSION_TIMEOUT_MINUTES = 30;
  const PAGE_SIZE = 30; // same value, unrelated meaning
  ```

  If both used one constant, changing the page size would also change the session timeout.
- Before replacing every occurrence, check what each one means where it's used. Replace only the ones that mean the same thing.
- When a value belongs to a set of related values, like the possible statuses of an order, group them in one object instead of creating loose constants:

  ```javascript
  export const ORDER_STATUS = {
    AWAITING_PAYMENT: "awaiting_payment",
    PAID: "paid",
    CANCELLED: "cancelled",
  };

  if (order.status === ORDER_STATUS.AWAITING_PAYMENT) {
    sendReminder(order);
  }
  ```

  In TypeScript, the same object with `as const` or an `enum` also gives the set a type. Use whichever the project already uses (see `normalize-symmetries.md`).

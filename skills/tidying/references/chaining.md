# Chaining

One tidying often makes the next one visible. Once a piece of code is a little clearer, another small improvement that was hidden before becomes obvious.

## Guard clause, then an explaining variable or helper

After a guard clause, the condition sits alone at the top of the function. That makes it easier to see that it deserves a name.

```javascript
// Before
function sendReminder(order) {
  if (!order.paidAt && !order.cancelledAt) {
    notify(order.customer);
  }
}

// After the guard clause: the condition stands out
function sendReminder(order) {
  if (order.paidAt || order.cancelledAt) {
    return;
  }

  notify(order.customer);
}

// After the explaining variable: the condition says what it means
function sendReminder(order) {
  const isClosed = order.paidAt || order.cancelledAt;
  if (isClosed) {
    return;
  }

  notify(order.customer);
}
```

If other places check the same thing, a helper (`isClosed(order)`) fits better than a variable (see `explaining-variables.md` and `extract-helper.md`).

## Dead code, then reading order or cohesion order

Dead code takes up space and hides how the rest of the file is organized. Once it's gone, a better order becomes easier to see.

```javascript
// Before
function formatLegacyPrice(value) { // no longer called
  return `R$ ${value}`;
}

function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}

function buildReceiptV1(items) { // no longer called
  return items.map((item) => item.price).join("\n");
}

export function buildReceipt(items) {
  return `Total: ${formatPrice(sumPrices(items))}`;
}

// After removing the dead code: the main function is at the bottom
function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}

export function buildReceipt(items) {
  return `Total: ${formatPrice(sumPrices(items))}`;
}

// After reordering: the main function comes first
export function buildReceipt(items) {
  return `Total: ${formatPrice(sumPrices(items))}`;
}

function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}
```

In another file, the same cleanup might reveal pieces that change together and could sit side by side (see `reading-order.md` and `cohesion-order.md`).

## Tidyings, then fewer comments

A comment is one way to explain code, but not the only one. Names, variables, helpers and the order of the code can carry much of the same message. Tidy with that goal: make the code say what the comment used to say, until the comment is redundant and can go (see `redundant-comments.md`).

```javascript
// Before
function sendReminder(order) {
  // Skip orders that were already paid or cancelled
  if (order.paidAt || order.cancelledAt) {
    return;
  }

  notify(order.customer);
}

// After the explaining variable: the comment repeats the code
function sendReminder(order) {
  // Skip orders that were already paid or cancelled
  const isClosed = order.paidAt || order.cancelledAt;
  if (isClosed) {
    return;
  }

  notify(order.customer);
}

// After removing it
function sendReminder(order) {
  const isClosed = order.paidAt || order.cancelledAt;
  if (isClosed) {
    return;
  }

  notify(order.customer);
}
```

What the code can't express, such as a reason or a warning, stays as a comment (see `explaining-comments.md`).

## In practice

- Don't change too much, too fast. One tidying that breaks something costs more than a whole series of small ones that work. Take one small step, check that behavior is still the same, and only then take the next.
- Each link in the chain is a tidying of its own. Suggest the next one instead of going straight into it, and keep each in its own commit, or group a few small ones (see "Where tidyings go" in `SKILL.md`).
- Know when to stop. A chain can go on for a long time; follow it while it helps the work at hand, not just because there's one more step available.

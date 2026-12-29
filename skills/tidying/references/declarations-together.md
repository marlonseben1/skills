# Declaration and initialization together

Keep each variable's declaration and its initial value in the same place, instead of declaring it in one spot and giving it a value somewhere else. The reader then sees what a variable is and what it holds at once.

## Example

```javascript
// Before: declared at the top, given a value only further down
function summarize(orders) {
  let count;
  let total;

  if (orders.length === 0) {
    return "No orders";
  }

  count = orders.length;
  total = orders.reduce((sum, order) => sum + order.amount, 0);
  return `${count} orders, ${total} in total`;
}

// After: each one declared with its value, right before it's used
function summarize(orders) {
  if (orders.length === 0) {
    return "No orders";
  }

  const count = orders.length;
  const total = orders.reduce((sum, order) => sum + order.amount, 0);
  return `${count} orders, ${total} in total`;
}
```

## In practice

- Try different orders and keep the one that reads best. Is the function easier to follow with each variable declared and initialized just before it's used, or with all of them together at the top? It depends on the function.
- A variable can only move to a point after everything its value depends on, and before its first use. Respect that order and the behavior stays the same.
- Only move code, as in `reading-order.md`. Other cleanups you notice along the way go in a separate change.

# Reading order

Rearrange the elements of a file so they appear in the order someone reading it would want to come across them. Code is written once and read many times, by many people, so it's worth arranging it for them rather than for the order in which it happened to be written.

## Example

```javascript
// Before: details first, the reason the file exists at the bottom
function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}

function sumItems(items) {
  return items.reduce((total, item) => total + item.price, 0);
}

export function buildReceipt(items) {
  return `Total: ${formatPrice(sumItems(items))}`;
}

// After: the main function first, the details it relies on below
export function buildReceipt(items) {
  return `Total: ${formatPrice(sumItems(items))}`;
}

function sumItems(items) {
  return items.reduce((total, item) => total + item.price, 0);
}

function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}
```

This is one possible order, not the only right one. To arrange code for the next change instead of the next reader, see `cohesion-order.md`.

## In practice

- Only move code. Renaming, extracting or simplifying while reordering mixes several tidyings in one change, and the reviewer can no longer tell what just moved from what changed. Do those separately.
- There's no perfect order for every file. Instead of looking for one, ask: in what order would the next person who opens this file like to find things?
- In JavaScript, moving function declarations around is safe. Moving a `const` or a `class` below code that uses it when the module loads is not: that changes behavior (see `concepts.md`).

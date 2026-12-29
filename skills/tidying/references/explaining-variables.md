# Explaining variables

Expressions tend to start small and grow a little with each change, until reading one means stopping to work out what each part does. Once you've figured out a piece of it, save that understanding: pull the piece into a variable whose name says what it means.

## Example

```javascript
// Before
const price =
  item.basePrice * item.quantity -
  Math.min(item.basePrice * item.quantity * 0.1, 50) +
  item.quantity * 2;

// After
const subtotal = item.basePrice * item.quantity;
const discount = Math.min(subtotal * 0.1, 50);
const shipping = item.quantity * 2;
const price = subtotal - discount + shipping;
```

## In practice

- Name the variable after what the piece means (`discount`), not how it's calculated (`tenPercentCapped`).
- Extract one piece at a time, as you understand it. You don't need to break the whole expression apart at once.
- Watch for pieces that don't always run or that have side effects: the right side of `&&`, `||` and `??`, a branch of `? :`, a function call. Moving them into a variable before the expression makes them run every time, which can change behavior (see `concepts.md`).
- The numbers left in the expression (`0.1`, `50`, `2`) are candidates for `explaining-constants.md`.

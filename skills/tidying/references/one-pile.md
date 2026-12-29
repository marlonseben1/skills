# One pile

Sometimes code has been split into so many tiny pieces that following it means jumping from function to function, and the split hides more than it explains. Inline those pieces back into one place, even if it becomes one big block, and tidy again from there.

Code is written once but read and understood many times. That reading is where most of its cost lies, so a split that makes reading harder isn't paying for itself.

## Example

```javascript
// Before: to understand the total, you jump through four functions
function getTotal(cart) {
  return applyTax(applyDiscount(sumItems(cart.items), cart.coupon));
}

function sumItems(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function applyDiscount(value, coupon) {
  return coupon ? value - coupon.amount : value;
}

function applyTax(value) {
  return value * 1.1;
}

// One pile: everything in one place, ready to be tidied again
function getTotal(cart) {
  const subtotal = cart.items.reduce((sum, item) => sum + item.price, 0);
  const discounted = cart.coupon ? subtotal - cart.coupon.amount : subtotal;
  return discounted * 1.1;
}
```

## In practice

- Signs: tiny functions called from a single place, names that don't add anything to the code they wrap, a single flow spread across many functions or files.
- The pile is a starting point, not the goal. From there, apply the other tidyings: chunk statements, explaining variables and constants, and extract only the helpers that really help (see `extract-helper.md`).
- More functions don't automatically mean clearer code. Keep that in mind before suggesting yet another extraction.
- If a function you're inlining is also called elsewhere, inlining it here doesn't remove it there. Leave the other callers alone, or treat them as a separate change.

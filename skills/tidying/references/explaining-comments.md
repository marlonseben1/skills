# Explaining comments

When reading code, there's often a moment when something finally makes sense: "so that's why it does this". That understanding took effort to reach, so don't let it disappear: write it down as a comment, right where it's needed.

## Example

```javascript
// Before: why multiply by 1000?
function getPaymentDate(payment) {
  return new Date(payment.paidAt * 1000);
}

// After
function getPaymentDate(payment) {
  // The payment provider sends paidAt in seconds; Date expects milliseconds
  return new Date(payment.paidAt * 1000);
}
```

## In practice

- Write only what the code doesn't already make clear. If the comment just repeats the code, it doesn't belong (see `redundant-comments.md`).
- Imagine the next person to open this file, or yourself a little later having forgotten the details. What would they ask? Answer it before they need to.
- When you find a problem, such as two pieces that must change together, comment on it even if you can't fix it now. Fixing it is a separate task; meanwhile, a warning is better than leaving it silent:

  ```javascript
  // Keep in sync with the columns in exportUsers (reports/export.js)
  const USER_FIELDS = ["name", "email", "createdAt"];
  ```

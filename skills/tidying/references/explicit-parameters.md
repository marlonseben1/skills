# Explicit parameters

When a function works with data that isn't visible in its signature, the reader has to go through the whole body to find out what it really needs. Make the inputs explicit: split the function so that a first part picks out the data and passes it, as parameters, to a second part that does the work.

## Example

```javascript
// Before: to know what it uses, you have to read the whole body
function sendInvoice(order) {
  const total = order.items.reduce((sum, item) => sum + item.price, 0);
  sendEmail(order.customer.email, `Your total is ${total}`);
}

// After: the second function says exactly what it needs
function sendInvoice(order) {
  sendInvoiceTo(order.customer.email, order.items);
}

function sendInvoiceTo(email, items) {
  const total = items.reduce((sum, item) => sum + item.price, 0);
  sendEmail(email, `Your total is ${total}`);
}
```

## Environment variables

The same applies to `process.env` read deep inside the code. Turn the value into a parameter, and read the environment variable closer to the top of the call chain:

```javascript
// Before
function buildPaymentUrl(orderId) {
  return `${process.env.PAYMENT_API_URL}/orders/${orderId}`;
}

// After
function buildPaymentUrl(baseUrl, orderId) {
  return `${baseUrl}/orders/${orderId}`;
}

buildPaymentUrl(process.env.PAYMENT_API_URL, order.id);
```

The function becomes easier to read and to test: any URL can be passed in, without setting up the environment.

## In practice

- Watch for a large `params` or `options` object (or a whole `req`) passed from function to function, where each one reads only a few fields.
- Be especially wary when a function changes that object so another function can read the value later. The data then travels hidden, and no signature shows it. Making it explicit is often the first step to undoing that.
- The reading of a value can keep moving up the call chain, one function at a time. You don't need to take it all the way to the top in one go.

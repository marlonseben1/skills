# Pass-through wrapper

When the function you need to call is awkward to use, write the function you wish existed and have it simply call the old one. The new function is the interface you want; the old one is still the implementation.

Here, "interface" means how code is called (its name, parameters and return value), not the TypeScript `interface` keyword.

## Example

```javascript
// What exists today: every caller has to remember what the booleans mean
function createUser(name, email, isAdmin, sendWelcome) {
  // ...
}

createUser("Ana", "ana@example.com", false, true);

// The call you wish you had, passing straight through to the old one
function createMember(name, email) {
  return createUser(name, email, false, true);
}

createMember("Ana", "ana@example.com");
```

## In practice

- The new function only passes the call through: no new logic. That's what keeps it a tidying.
- Callers can move to the new function gradually. Moving the logic into it, or removing the old function once nobody calls it, are separate steps.
- It's design at its smallest scale: deciding how code should be used before worrying about how it works. Writing a test first, or writing the call before the implementation, comes from the same impulse.

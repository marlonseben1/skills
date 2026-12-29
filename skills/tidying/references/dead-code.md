# Dead code

Code that never runs, or whose result is never used: an unused function, variable, import or parameter, a branch that can't be reached, a feature flag that is always on. The fix is simple: remove it.

## Example

```javascript
// With dead code
function getTotal(items) {
  const tax = 0.1; // never used
  return items.reduce((sum, item) => sum + item.price, 0);
}

// Without it
function getTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

## In practice

- Remove it instead of commenting it out. Version control keeps the old version if anyone needs it back.
- Don't keep code around "just in case". If it's needed later, it can be recovered from history or written again.
- Before removing, make sure it's really unused: look for dynamic references (string lookups, `obj[name]`, templates), public exports consumed by other packages, configuration and other repositories. If you can't be sure, say so instead of removing it (see `concepts.md`).

## Let tooling catch it

The most common cases can be detected automatically, so nobody has to spot them in review:

- **TypeScript:** `noUnusedLocals` and `noUnusedParameters` in `tsconfig.json` turn unused variables and parameters into compile errors. `allowUnreachableCode: false` does the same for unreachable code.
- **Linters:** Biome (`noUnusedVariables`, `noUnusedImports`, `noUnreachable`) and ESLint (`no-unused-vars`, `no-unreachable`) report the same cases, and some can fix them automatically, such as removing unused imports.

If the project already has these checks, follow them. If it doesn't, suggest enabling them to the user as a separate change, without turning them on yourself.

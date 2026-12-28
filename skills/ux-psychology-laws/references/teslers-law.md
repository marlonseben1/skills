# Tesler's Law

**In one sentence:** every system has a certain amount of complexity that cannot be reduced, only handled by the system or by the user.

## Origin

Formulated in the mid-1980s by Larry Tesler, a computer scientist who worked at Xerox PARC and Apple. It's also known as the **Law of Conservation of Complexity**.

## Why it matters

- **Complexity doesn't disappear, it changes hands.** However much a process is simplified, a necessary core remains. What the system doesn't handle is left to the user.
- **It applies to everything**, from a simple email to a highly sophisticated payment process.
- **Passing it on has a cost:** confusion, frustration and an unsatisfying experience.
- **It's a core design challenge.** Whenever possible, designers and developers should deal with the complexity, not users.

## Guidelines

1. **Recognize the essential complexity.** Every process has a core that design can't eliminate. It must be managed by the system or by the user.
2. **Take the load off users** by dealing with that complexity during design and development.
3. **Don't simplify to the point of abstraction.** Complexity shouldn't vanish entirely from view: it should be abstracted to reduce the effort required. **Progressive disclosure** helps (see `techniques.md`).

Before accepting complexity as inherent, make sure it isn't a product of **complexity bias** (see `biases.md`).

## In practice

- Separate the two kinds: *essential* complexity (required by the problem) is handled by the system; *accidental* complexity (created by the solution or the organization) is removed.
- Infer instead of asking: address from the postal code, card brand from the number, time zone and language from the device (always editable).
- Offer sensible defaults and remember previous choices.
- Don't expose internal structure: technical IDs, database terms, error codes on their own or steps that exist only because of the backend.
- Do calculations, conversions and formatting for the user.
- Automate without taking away control: show what was decided on the user's behalf and let them change it.
- When a decision truly belongs to the user, give context where they decide instead of hiding it.
- When estimating, consider that saving development time may mean repeating that effort for every user, every time.

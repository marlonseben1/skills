# Jakob's Law

**In one sentence:** people spend most of their time using *other* products, so they expect yours to work the same way as the ones they already know.

## Origin

Put forward in the early 2000s by usability expert Jakob Nielsen. He observed that users form expectations about how an interface should behave based on everything they've used before, that is, from their **mental models** (see `concepts.md`).

## Why it matters

- **Familiarity frees attention.** When people recognize a pattern, they know how to use it without thinking. With less cognitive load spent understanding the interface, more energy is left for what they came to do: the content, the message, the product.
- **The unexpected is expensive.** Unusual patterns contradict what users believe they know, causing frustration and confusion and raising the chance they abandon the task and leave.
- **Conventions are inevitable.** A world where every site or app worked in a completely different way would be unusable. Patterns emerge precisely out of necessity.

## Guidelines

1. **User and constraints before originality.** Before chasing something novel, consider the needs of the people using it and the technical limitations.
2. **Prefer the familiar.** Prioritize known patterns and conventions. Use the project's design system when there is one. Drop a convention only when there's a clear reason.
3. **Change with a transition.** When redesigning, reduce the clash with the current mental model. One way is to let users keep using the old version for a limited time.
4. **Speak the user's language.** Good experiences come from designing products that match the mental model of the people using them.

## In practice

- Before building a component, check the project (design system, component library, existing screens) for an equivalent.
- Native controls and well-known patterns (select, checkbox, menu, tabs, modal) beat custom versions that behave differently.
- Internal consistency matters too: the same action should look the same and sit in the same place across every screen of the product.
- Warning sign: users would need an explanation or tutorial to understand an element that is self-explanatory in other products.

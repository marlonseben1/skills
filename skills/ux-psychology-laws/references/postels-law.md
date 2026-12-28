# Postel's Law

**In one sentence:** be careful and strict in what you deliver, and tolerant in what you accept from others.

## Origin

Attributed to Jon Postel, an American computer scientist who played a major role in the early internet, including the initial implementation of the TCP protocol. It was originally a network engineering guideline about how systems should exchange data.

A good example of the principle is declarative languages like HTML and CSS: the browser handles authoring errors or unsupported features gracefully. Whatever it doesn't understand, it simply ignores and moves on, without breaking the page.

## Applied to design

Designing good experiences means designing for humans, and humans aren't machines: we're unpredictable, we get distracted, we make mistakes and we act on emotion. We expect products to understand us and forgive us. The law asks us to anticipate virtually any kind of input, access and capability, while still delivering a reliable and accessible interface.

### First half: "strict in what you deliver"

The result of our work, whether a simple screen or a complex system, must be **reliable and accessible**. Anyone should be able to use it, regardless of:

- device size;
- browser/device support for specific features;
- input method (touch, mouse, keyboard, voice);
- assistive technology (e.g., screen readers);
- connection speed.

### Second half: "tolerant in what you accept"

Accept user input **through any mechanism** and in a **wide variety of formats**, instead of requiring users to adapt to the system.

## Forms: where the law shows up most

1. **Ask for little.** Every required field demands cognitive energy and effort. The more fields, the worse the quality of decisions (decision fatigue) and the lower the chance the form gets completed.
2. **Restrict little.** Think about how much you limit what users can type.
3. **Handle errors with care.** Telling someone their name "is wrong" or "is not accepted" significantly harms their experience and satisfaction with the product.

## In practice

- Accept phone numbers, tax IDs, postal codes and card numbers with or without masks, dots, dashes and spaces. Normalize in the system, not in the user.
- Ignore extra whitespace and case differences where they don't matter (email, codes).
- Validate names with minimal restrictions: real names have accents, apostrophes, hyphens and varied lengths.
- Error messages: say what happened and how to fix it, without a blaming tone ("Enter an email in the format name@example.com" instead of "Invalid email").
- Question every field: is it really needed now? Can it be asked later or inferred?
- Make sure the screen works with keyboard only, with a screen reader, on small screens and on slow connections (loading states, fallbacks when something fails).

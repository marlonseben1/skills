# Aesthetic-Usability Effect

**In one sentence:** users often perceive aesthetically pleasing designs as easier to use.

## Origin

First studied in 1995 by researchers Masaaki Kurosu and Kaori Kashimura at the Hitachi Design Center. They tested variations of an ATM interface and found that how easy it *looked* to use correlated more strongly with its visual appeal than with how easy it actually was to use.

## Why it matters

- **Looks influence usability, not just emotion.** Beyond a positive emotional response, a pleasing design supports cognitive performance, improves perceived usability and increases credibility.
- **First impressions form almost instantly.** People form an opinion of a website within about 50 milliseconds, driven mainly by visual appeal, and that opinion rarely changes as they keep browsing. This is **automatic cognitive processing** at work (see `concepts.md`).
- **Beauty buys tolerance.** People are more forgiving of minor usability problems when the design is pleasing.

## The other side: beauty masks problems

That tolerance has a cost. An attractive design can **hide usability problems** and keep them from being identified during usability testing. Good looks are never evidence that something works.

## Guidelines

1. **Treat visual quality as part of usability**, not as decoration added if time allows.
2. **Take care of the first impression.** What appears first sets the judgment of everything after it.
3. **Never use aesthetics to compensate for poor usability.** Solve the problem, then polish.
4. **In usability tests, watch what people do, not only what they say.** Someone may praise a screen on which they just failed the task.

## In practice

- Be consistent: use the project's design tokens for spacing, type, color, radius and elevation instead of one-off values.
- Get the basics right before adding effects: alignment, visual hierarchy, whitespace, legible type and a restrained palette.
- Don't trade function for looks: keep sufficient contrast, visible focus states, readable text sizes and recognizable controls.
- Protect the first render: avoid layout shifts, flashes of unstyled content and broken images. Heavy visuals that slow loading defeat the purpose.
- Finish the less visible states too (loading, empty, error, disabled): an unfinished one undermines credibility.
- When testing, measure task completion, errors and time alongside satisfaction. High satisfaction with low completion suggests that aesthetics are masking a problem.
- When reviewing a polished interface, go through the checklists for the other laws with extra rigor.

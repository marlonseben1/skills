# Fitts's Law

**In one sentence:** the time to reach a target depends on its distance and size: the farther and smaller it is, the slower (and more error-prone) it is to hit.

## Origin

Formulated in 1954 by American psychologist Paul Fitts, who showed that the time to move quickly to a target area is a function of the ratio between the distance to the target and its width.

Fitts proposed an **index of difficulty** for selection tasks, treating the distance to the target's center (D) as signal and the target's width/tolerance (W) as noise:

```
ID = log2(2D / W)
```

Put simply: larger targets are selected faster, and so are closer ones.

## Guidelines for interfaces

1. **Size:** touch/click targets should be large enough to be easily seen and accurately selected. Reference: Google recommends at least **48×48 px**.
2. **Spacing:** targets need adequate distance between them.
3. **Position:** targets should sit in areas of the interface that are easy to reach.

## Beyond mouse and touch

The law applies to any way of pointing, including **gaze**, in interfaces that use where the eyes focus to signal intent and select elements. Apple, for instance, recommends rounded shapes for interactive elements in that context: sharp corners tend to pull the eye toward the edges, which reduces precision.

## In practice

- Make the whole area the user expects to click actually clickable: the label next to a checkbox/radio, an entire list row, an entire card.
- Place the action button near where the task ends (e.g., "Save" right below the last field, not at the top of the page).
- Frequent actions go in comfortable areas (on mobile, the thumb-reachable zone). Rare or dangerous actions can be less accessible.
- Keep destructive actions (delete, cancel) well apart from frequent ones to avoid accidental taps.
- Small icons can look small but still have a large touch area (padding).

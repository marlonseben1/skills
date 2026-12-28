# Doherty Threshold

**In one sentence:** productivity soars when a computer and its users interact at a pace (< 400 ms) that ensures neither has to wait on the other.

## Origin

Comes from a 1982 paper by Walter J. Doherty and Ahrvind J. Thadani, published in the *IBM Systems Journal*. At the time, 2 seconds was considered an acceptable response time. They showed that productivity rises more than proportionally as response time falls below 400 ms.

## Why it matters

- **Performance is a design attribute**, not just a technical concern of the development team. It covers initial load, feedback to interactions and the loading of subsequent pages.
- **Waiting frustrates.** The longer it takes, the more likely people are to get frustrated or abandon the task, and the less productive they are.
- **Slowness increases cognitive load.** When attention drifts, information needed for the task is lost and has to be recovered.
- **It breaks flow** (see `concepts.md`).

| Delay | How it's perceived |
|---|---|
| Up to 100 ms | Feels immediate |
| 100–300 ms | Noticeable; people start to feel less in control |
| Up to 400 ms | The threshold: the pace is still kept |
| Over 1,000 ms | Attention wanders and performance drops |

## Guidelines

1. **Provide feedback within 400 ms**, even if the work isn't finished.
2. **Improve perceived performance** when real time can't be reduced: optimistic UI and blur-up (see `techniques.md`).
3. **Use progress bars** to reduce the sense of waiting while processing happens in the background.
4. **Watch for responses that are too fast.** Changes can go unnoticed, be hard to understand or raise distrust. Consider **intentional friction** (see `techniques.md`), without harming flow.

## In practice

- Acknowledge every interaction immediately (pressed, selected or loading state) and prevent duplicate submissions.
- Choose the indicator by expected duration: under ~400 ms, usually none, to avoid flicker; around a second, a skeleton or a localized spinner; longer, progress with steps or an estimate.
- Load what matters first, and don't block the whole screen because of one slow part.
- Keep the interface usable during long processing, and allow cancelling or leaving when possible.
- Keep animations short: a transition also counts as waiting.
- Fix the real slowness first (images, requests, bundle size, queries). Perceived performance complements it, but doesn't replace it.
- Measure on modest devices and slow networks, not just on the development machine.

For the emotional side of waiting (idleness aversion, operational transparency, goal gradient), see `peak-end-rule.md`.

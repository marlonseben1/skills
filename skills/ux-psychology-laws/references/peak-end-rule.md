# Peak-End Rule

**In one sentence:** people judge an experience by how they felt at its most intense moment and at its end, not by the sum or average of every moment.

## Origin

Comes from research by psychologist Daniel Kahneman and colleagues in the 1990s. In the best-known study (1993), participants preferred to repeat a longer unpleasant experience that ended slightly better over a shorter one that ended at its worst.

It is a cognitive bias, specifically a **memory bias**: emotionally intense events are easier to recall, which distorts how we remember the whole. It is related to the **recency effect** and made worse by the **negativity bias** (see `biases.md`).

## Why it matters

- **Memory drives the verdict.** What users remember, not everything they went through, shapes how they judge the product afterwards.
- **Peaks can be positive or negative.** Both stick.
- **Negative weighs more.** People recall bad experiences more vividly than good ones, so one serious frustration can outweigh many correct details.

## Guidelines

1. **Pay close attention to the most intense points and the final moments** of the user journey.
2. **Find where the product is most useful, valuable or enjoyable**, and design that moment to positively surprise the user.
3. **Mitigate negative peaks first.** Guide users along the journey so they don't run into errors or confusing situations, especially early on.
4. **Map the emotions instead of guessing.** Use **journey mapping** (see `techniques.md`) to locate the peaks.

## Waiting time

Waiting easily becomes a negative peak. For response times and perceived performance, see `doherty-threshold.md`. Three concepts help with the emotional side:

- **Idleness aversion:** people dislike having nothing to do. Give them something useful or interesting to see or do while they wait.
- **Operational transparency:** showing the work happening behind the scenes makes the wait more understandable and increases perceived value. Show real steps ("Checking availability…"), never invented ones.
- **Goal-gradient effect:** motivation grows as people get closer to the goal. Show progress and how much is left.

## In practice

- Design the end of each flow on purpose: a success screen should confirm what happened, say what comes next and, where it fits, acknowledge the achievement.
- Treat errors, empty states, failed payments, 404s and cancellation as candidate negative peaks: explain, preserve the user's data and offer a way out.
- Don't leave bad surprises for the end (extra costs, mandatory sign-up at the last step).
- For long waits, prefer steps or a progress indicator to an indefinite spinner, and let users leave and be notified when possible.
- Keep delight proportional: celebrate meaningful moments, not every click, and never let an animation delay the task.
- Don't use a pleasant ending to disguise a bad journey or manipulate the user. Fix the problem.

# ux-psychology-laws

A skill that makes Claude **design and review screens and flows** based on laws of psychology applied to user experience.

## What it does

- **When creating** a screen, flow, form or component: follows a step-by-step path through each law (understand the goal → start from conventions → reduce choices → absorb complexity → group → size targets → direct attention → tolerate input → respond quickly → design the peaks and the ending → polish the visuals) and explains the less obvious decisions in plain words, with the law's name only as a reference.
- **When reviewing** an existing interface (code, screenshot, Figma): runs a per-law checklist and returns a report with the issue, why it matters to the user, severity and a suggestion.

It activates automatically when the topic is UI/UX, screens, forms, navigation or usability, even if the laws aren't mentioned by name.

## What it keeps in mind

### Laws

| Law                        | Summary                                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| Jakob's Law                | Users expect your product to work like the ones they already know. Prefer conventions.         |
| Fitts's Law                | Larger, closer targets are faster to hit. Mind size, spacing and position.                     |
| Miller's Law               | Working memory is limited. Group information into chunks.                                      |
| Hick's Law                 | More options = slower decisions. Reduce, highlight the recommended one, split into steps.      |
| Postel's Law               | Strict in what you deliver, tolerant in what you accept. Accessibility and flexible forms.     |
| Peak-End Rule              | Experiences are judged by their peak and their end. Fix bad peaks, design the ending.          |
| Aesthetic-Usability Effect | Pleasing designs feel easier to use. Polish the visuals, but don't let them mask problems.     |
| Von Restorff Effect        | What stands out is remembered. Emphasize the essential, sparingly and accessibly.              |
| Tesler's Law               | Some complexity can't be removed. Let the system carry it, not the user.                       |
| Doherty Threshold          | Respond in under 400 ms. When that's impossible, give feedback and shorten the perceived wait. |

### Concepts

| Concept                        | Summary                                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------------------- |
| Mental models                  | What users believe they know about how a system works.                                    |
| Cognitive load                 | The mental effort the interface demands, competing with the user's goal.                  |
| Paradox of choice              | More options don't bring more satisfaction.                                               |
| Automatic cognitive processing | Fast, effortless thinking (System 1) forms first impressions before conscious attention.  |
| Selective attention            | People filter out what seems irrelevant, including banner blindness and change blindness. |
| Accessibility                  | Sufficient contrast, cues beyond color, careful motion and moderation.                    |
| Flow                           | Total absorption in a task, when difficulty and skill are balanced.                       |

### Biases

| Bias              | Summary                                                       |
| ----------------- | ------------------------------------------------------------- |
| Confirmation bias | We look for what confirms what we already believe.            |
| Memory bias       | Intense moments are recalled more than ordinary ones.         |
| Recency effect    | The last items in a sequence are the easiest to remember.     |
| Negativity bias   | Bad events weigh more than good ones.                         |
| Complexity bias   | We favor complex solutions, even when a simpler one would do. |

### Techniques

| Technique              | Summary                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Card sorting           | A technique to discover how users would group information.                           |
| Journey mapping        | A technique to visualize the user's steps, thoughts and emotions over time.          |
| Eye tracking           | A technique to measure where people look and how they interact.                      |
| Progressive disclosure | A technique to show the essentials and keep the rest easily accessible.              |
| Optimistic UI          | A technique to show success right away while processing in the background.           |
| Blur-up                | A technique to show a blurred preview while the full image loads.                    |
| Intentional friction   | A technique to slow down on purpose when a change needs to be noticed or considered. |

## Structure

```
ux-psychology-laws/
├── SKILL.md              # instructions loaded by Claude (summary + workflows)
├── README.md             # this file (for humans)
└── references/           # per-law details, read on demand
    ├── jakobs-law.md
    ├── fitts-law.md
    ├── millers-law.md
    ├── hicks-law.md
    ├── postels-law.md
    ├── peak-end-rule.md
    ├── aesthetic-usability-effect.md
    ├── von-restorff-effect.md
    ├── teslers-law.md
    ├── doherty-threshold.md
    ├── checklist.md      # per-law questions for reviewing an interface
    ├── concepts.md       # mental models, cognitive load, paradox of choice, automatic
    │                     # processing, selective attention, accessibility, flow
    ├── biases.md         # confirmation, memory, recency, negativity, complexity
    └── techniques.md     # card sorting, journey mapping, eye tracking, progressive disclosure,
                          # optimistic UI, blur-up, intentional friction
```

`SKILL.md` is intentionally lean. The details live in `references/` and Claude only reads them when needed, saving context.

## Source

Based on my reading notes from _Laws of UX_ (Jon Yablonski, O'Reilly).

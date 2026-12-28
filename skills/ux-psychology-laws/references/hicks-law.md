# Hick's Law

**In one sentence:** the more options there are, and the more complex they are, the longer it takes to decide.

## Origin

Formulated in 1952 by psychologists William Edmund Hick and Ray Hyman, who studied the relationship between the number of stimuli and reaction time. They showed that decision time grows **logarithmically** with the number of options.

## Why it matters

- **Too many options is a symptom.** An interface crammed with choices is neither efficient nor elegant, and usually signals that whoever designed it didn't fully understand what users need.
- **Clutter hides what matters.** Interaction time tracks the number of available options. On busy screens, actions become confusing, relevant information gets lost and the mental effort to find anything goes up.
- **More choice isn't always better.** Contrary to intuition, too many options lead to choice overload, known as the **paradox of choice** (see `concepts.md`).
- **Everyday examples:** old TV remotes covered in buttons; streaming catalogs when picking something to watch.

## The other extreme

Simplifying requires balance. An interface reduced too far becomes **abstract**: users lose clarity about which actions exist, what the next step is or where to find a specific piece of information.

## Guidelines

1. **Fewer options where response time is critical.** If deciding quickly matters, cut choices.
2. **Break complex tasks into smaller steps** to reduce the mental effort of each one.
3. **Highlight the recommended option** so users aren't overwhelmed by equivalent choices.
4. **Don't simplify to the point of abstraction.** Hiding everything is confusing too.

To figure out how to organize options according to users' expectations, a useful tool is **card sorting** (see `techniques.md`).

## In practice

- Each screen should have **one** visually dominant primary action. Everything else is secondary or tertiary.
- Use **progressive disclosure** (see `techniques.md`): show the essentials and leave advanced options in "More options", menus or later steps.
- For pricing plans or settings, mark one option as "recommended" or preselect a sensible default.
- Long onboarding and sign-up flows work better as a wizard/stepper than as one giant page.
- Unlabeled icons used to save space can be too abstract: when in doubt, keep the text.

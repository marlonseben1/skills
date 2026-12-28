# Foundational concepts

Ideas that sit behind several of the laws. Understanding them helps decide what to do when the laws seem to conflict. Cognitive biases have their own file: `biases.md`.

## Mental models

A mental model is a person's internal representation of how a system works, whether digital or physical. It's what they *believe* they know about it.

We build these models through experience and then use them to make sense of new systems that look similar: we draw on what we've already lived through to deal with what's new.

**Link to the laws:** this is the basis of **Jakob's Law**. Interfaces that match the user's mental model are understood immediately; those that contradict it create friction.

## Cognitive Load Theory

When using a digital product, people first have to learn how it works and then figure out how to get to what they're looking for. During that learning, they still have to keep in mind what they came to do, which can be quite hard depending on the interface's usability.

**Cognitive load** is the amount of mental resources needed to understand and interact with an interface. When ongoing tasks demand more than working memory can hold, we start discarding information to make room for new information, and that's when we forget the goal, make mistakes or give up.

**Link to the laws:** Miller explains the limit; Hick, Jakob and Postel are ways to avoid wasting that scarce resource.

## Paradox of choice

Today we have far more options for almost everything than we used to, and yet people aren't more satisfied. More choices don't mean more contentment.

**Link to the laws:** this is the emotional side of **Hick's Law**. Besides taking longer to decide, users facing too many options tend to be less satisfied with the choice they make.

## Automatic cognitive processing

People do judge books by their covers, and that isn't a flaw: it's necessary, because it lets us react quickly. We start processing information and forming an opinion based on past experience **before** directing conscious attention to what we're perceiving.

A helpful way to understand it is to think of two systems:

- **System 1 (fast):** operates impulsively, with little or no effort and no sense of voluntary control. It recognizes objects, spots danger, directs attention, avoids losses and reacts based on experience or long practice.
- **System 2 (slow):** requires mental effort. It steps in when System 1 runs into difficulty, bringing more detailed and specific processing. It handles focus, research, memory search, math and situational awareness.

The two interact to minimize effort and optimize performance.

**In interfaces:** let familiar, routine tasks run on System 1 through conventions, clear hierarchy and recognizable controls. Bring in System 2 on purpose only when care is needed, such as reviewing a payment or confirming an irreversible action.

**Link to the laws:** this is the basis of the **Aesthetic-Usability Effect**, since first impressions are formed in System 1. It also helps explain **Jakob's Law**: familiar patterns can be used without deliberate thought.

## Selective attention

Things can be within our field of vision without us seeing them. To stay focused on what matters for the task at hand, we filter out irrelevant information. In cognitive psychology this survival instinct is called **selective attention**.

Like short-term memory, attention is a limited resource. Interfaces should guide it, avoid overwhelming or distracting people, and help them find the relevant information or action.

Two common examples in digital interfaces:

- **Banner blindness:** the tendency to ignore elements perceived as ads, a robust phenomenon documented for three decades. Even legitimate content can be ignored if it slightly resembles an ad or sits close to one. When making content visually distinctive, take care that it doesn't end up looking like an ad.
- **Change blindness:** the tendency to miss substantial changes when there are no strong visual cues or when attention is elsewhere. If users need to notice a change, deliberately direct their attention to it: show feedback close to where they acted, and don't rely on a silent update in a distant corner.

**Link to the laws:** this is the basis of the **Von Restorff Effect**, since contrast is what gets an element past the filter. It also complements **Miller's Law**: both deal with limited mental resources.

## Accessibility

The visual properties used to create contrast affect different audiences in different ways. Be aware of them whenever you emphasize something.

- **Color contrast:** ensure enough contrast between foreground and background, for people who have low vision or difficulty seeing certain colors. It also makes reading better for everyone. WCAG (level AA) asks for at least **4.5:1** for text, and **3:1** for large text (at least 18 pt, or 14 pt bold). Interactive component boundaries and meaningful icons also need 3:1.
- **Visual cues beyond color:** relying only on color to show contrast, interactivity or feedback is a problem for people with color vision deficiency or low vision. Add lines, patterns, shapes, icons or text.
- **Motion:** consider carefully when and how to use it, so that people with motion sensitivity aren't harmed. On the web, respect `prefers-reduced-motion`.
- **Moderation:** use contrast with intention. A lack of it is bad, but an excess is worse: it weakens what should stand out and overwhelms people visually.

**Link to the laws:** it sets the limits for applying the **Von Restorff Effect** and the **Aesthetic-Usability Effect**, and it's part of the "strict in what you deliver" half of **Postel's Law**.

## Flow

A mental state in which a person is fully absorbed in an activity, with energized focus, complete involvement and satisfaction in the process. It occurs when there's **balance between the difficulty of the task and the person's skill**, and it's characterized by intense concentration on the present and a sense of total control.

**In interfaces:**

- Provide feedback so users know which action was performed and what was achieved.
- Optimize efficiency and system responsiveness, and remove unnecessary obstacles.
- Make content and features easy to discover, so people don't disengage.
- Match difficulty to skill: guidance for beginners, shortcuts for experts.
- Avoid interruptions (modals, notifications, surveys) in the middle of a task.

**Link to the laws:** the **Doherty Threshold** protects flow, since waiting breaks concentration and the sense of control. Any intentional friction has to be weighed against it (see `techniques.md`).

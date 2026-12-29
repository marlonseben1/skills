---
name: ux-psychology-laws
description: Applies laws of psychology to UX (Jakob, Fitts, Miller, Hick, Postel, Tesler, Peak-End Rule, Aesthetic-Usability Effect, Von Restorff Effect, Doherty Threshold), plus cognitive biases, accessibility and techniques such as card sorting, journey mapping and progressive disclosure, when creating or reviewing screens, flows, forms, menus, navigation and UI components. Use when designing UI/UX, sketching wireframes, implementing frontend screens, organizing information architecture, or reviewing the usability of an existing interface, even if the user doesn't name the laws. Also use when the user mentions UX laws or any of the laws above by name.
---

# Laws of psychology applied to UX

Interfaces are used by people, and people have predictable limits: of attention, memory, motor precision and patience. This skill turns those limits into concrete design decisions. Use it both to **create** and to **review** screens and flows.

## The laws at a glance

| Law | Core idea | The question it asks of the interface | Details |
|---|---|---|---|
| **Jakob** | Users expect your product to work like the others they already use. | Am I following known conventions, or forcing people to relearn? | `jakobs-law.md` |
| **Fitts** | Small, distant targets take longer to hit. | Are interactive elements large, well spaced and easy to reach? | `fitts-law.md` |
| **Miller** | Working memory holds only a few items; grouped information is easier to retain. | Is information organized into clear chunks, or is it one uniform mass? | `millers-law.md` |
| **Hick** | The more (and more complex) the options, the slower the decision. | Are too many options competing for attention? Is the main action obvious? | `hicks-law.md` |
| **Postel** | Be strict in what you deliver and tolerant in what you accept. | Does the interface work for everyone and accept user input without punishing them? | `postels-law.md` |
| **Peak-End** | People judge an experience by its most intense moment and its end, not by the average. | What are the emotional peaks, and how does this flow end? | `peak-end-rule.md` |
| **Aesthetic-Usability** | Pleasing designs are perceived as easier to use, which can also mask real problems. | Does it look polished and trustworthy at first glance, and does it still work without the charm? | `aesthetic-usability-effect.md` |
| **Von Restorff** | Among similar elements, the one that stands out is the most remembered. | Does what stands out deserve to, or are several elements competing for attention? | `von-restorff-effect.md` |
| **Tesler** | Every system has complexity that can't be removed, only handled by the system or the user. | Is the system absorbing the complexity, or passing it on to the user? | `teslers-law.md` |
| **Doherty** | Productivity soars when system and user respond to each other in under 400 ms. | Does every action get immediate feedback, and do waits feel short and under control? | `doherty-threshold.md` |

All files are in `references/`. Read a law's file when you need to justify a decision or when the case isn't obvious. The supporting files are:

- `references/concepts.md`: mental models, cognitive load, paradox of choice, automatic cognitive processing, selective attention (banner and change blindness), accessibility and flow (the foundation that connects the laws)
- `references/biases.md`: confirmation bias, memory bias, recency effect, negativity bias and complexity bias (what each one is and how to respond to it)
- `references/techniques.md`: card sorting, journey mapping and eye tracking (finding answers with real users), and progressive disclosure, optimistic UI, blur-up and intentional friction (applied directly to the interface)

## Explaining decisions

Don't assume the user knows the laws by heart. Whenever you justify a decision or point out an issue, in a proposal, a review or any other reply:

- **Lead with the reason**, in plain words and tied to this screen: what the user gains or loses.
- **The law's name is optional** and comes after the reason, in parentheses. Never use a bare law name as the justification.
- **Keep it to one short sentence**, in the user's language, without a separate glossary.

The test: the justification must still make sense with the law's name removed.

- **Avoid:** "Confirm button right below the last field (Fitts)."
- **Prefer:** "Confirm button right below the last field: the closer the target, the faster it is to reach (Fitts's Law)."

## Mode 1: creating a screen or flow

Follow this order. Each step maps to a law, and the order matters: understand first, then reduce, then organize, then refine.

1. **Understand the user's goal.** What task does the person want to complete on this screen? What are the technical constraints? Without this, no law can be applied well, because option overload and confusion come from not understanding who uses the product.
2. **Start from the familiar (Jakob).** Before building any component, look in the project for its design system, component library and similar existing screens. Reuse patterns. Only invent something new when there's a real gain for the user, and say what it is.
3. **Reduce and prioritize choices (Hick).** Define the screen's primary action and make it stand out. Cut, hide or demote secondary options. If the task is long or complex, split it into steps. Don't simplify so far that users no longer know what they can do.
4. **Absorb the complexity (Tesler).** Remove what the problem doesn't require, and have the system handle what remains: infer data, offer sensible defaults, automate. Use progressive disclosure for what is secondary, keeping it easy to find.
5. **Group into chunks (Miller).** Put related content and actions together and separate groups visually with spacing, dividers, color or size. Give long text a hierarchy (headings, short paragraphs, lists). Format long data in segments (phone numbers, IDs, card numbers).
6. **Size and place targets (Fitts).** Interactive elements need generous touch areas (reference: at least 48×48 px, as recommended by Google), enough spacing between them, and frequent actions in easy-to-reach areas, close to where the user's attention already is.
7. **Direct attention with contrast (Von Restorff).** Make the key action or information visually distinct and keep everything else quieter. Use emphasis sparingly, never through color alone, and be careful with motion.
8. **Be tolerant and robust (Postel).** Ask only for the fields that are truly needed. Accept varied input formats and normalize them yourself. Write error messages that guide without blaming. Make sure the screen works on any device size, input method, assistive technology and connection speed.
9. **Respond quickly (Doherty).** Give feedback within 400 ms for every action. Design the loading states along with the screen, and use optimistic UI, blur-up or progress indicators when the work takes longer. Make sure important changes aren't so fast that they go unnoticed.
10. **Design the peaks and the ending (Peak-End).** Identify the moment of greatest value and make it stand out. Mitigate likely negative peaks (errors, waits, bad surprises) with guidance and feedback. Give the flow a deliberate ending: confirm the result and show what comes next.
11. **Polish the visuals (Aesthetic-Usability).** Once the flow works, refine alignment, hierarchy, spacing, typography and color using the project's design tokens, and take care of the first impression. Never trade contrast, legibility or clarity for looks.
12. **Explain the less obvious decisions.** When presenting the proposal, say why each one helps the user, following "Explaining decisions" above.

## Mode 2: reviewing an existing interface

When given a screen (code, screenshot, Figma, description):

1. Identify the user's goal and the screen's main task.
2. Read `references/checklist.md` and go through the items for each relevant law.
3. Report only what you actually find, in the format below. If something can't be verified from the material (e.g., response time in a screenshot), say so instead of assuming.

### Review report format

Group by severity and, for each issue, provide:

| Issue | Why it matters | Severity | Suggestion |
|---|---|---|---|
| What's wrong and where (file/line or screen region) | The effect on the user, then the law in parentheses (see "Explaining decisions") | High / Medium / Low | Concrete change |

High: blocks or seriously hinders the main task, or excludes users (accessibility). Medium: causes avoidable effort or errors. Low: polish.

## Trade-offs and pitfalls

- **Simplifying ≠ hiding.** Hick asks for fewer options, but an over-reduced interface becomes abstract: users don't know what they can do or where information is.
- **Convention ≠ ban on innovation.** Jakob asks you to prioritize the familiar, not to have zero originality. Break convention when it makes sense and explain why.
- **"7±2" is not a layout rule.** Miller's number is about working memory, and later research suggests the limit is even lower (around 4) and varies by person and content. Don't use it to cap menu items: what matters is **grouping** well.
- **The laws reinforce each other.** Conventions (Jakob) reduce cognitive load, which is also what Miller and Hick protect. Lean forms (Postel) also mean fewer choices (Hick). When two laws seem to conflict, decide based on the user's goal.
- **Delight doesn't make up for friction.** Peak-End is not a license for confetti: negative experiences are remembered more intensely, so fix the bad peaks before embellishing the good ones.
- **Beautiful ≠ usable.** Pleasing visuals make people forgive and overlook minor problems, even in usability tests. Judge by whether users complete the task, not by praise for the look.
- **If everything stands out, nothing does.** Before adding emphasis, try removing it from something else.
- **Watch your own biases.** When reviewing, look for evidence that the design fails, not only that it works (confirmation bias). When proposing, compare with the simplest version that would do (complexity bias). See `references/biases.md`.
- **Complexity doesn't vanish, it moves.** A cleaner screen isn't simpler if the user now has to do the work elsewhere. Ask who ends up carrying it (Tesler).
- **Fast ≠ rushed.** Doherty asks for quick feedback, not for removing every pause. Critical or automatic changes may need a moment to be understood, but friction must serve the user and not break their flow.
- **When unsure, suggest research instead of guessing** (see `references/techniques.md`): card sorting for menus and categories, journey mapping for emotional peaks, usability tests or eye tracking for whether people notice what matters.

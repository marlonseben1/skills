# Research and design techniques

Two kinds of techniques: **research** (card sorting, journey mapping, eye tracking), for finding answers with real users instead of guessing, and **interaction design** (progressive disclosure, optimistic UI, blur-up, intentional friction), for applying directly to the interface. The concepts behind them are in `concepts.md`.

## Card sorting

A research technique for discovering how users expect information to be organized (information architecture).

**The problem it solves:** too many options overwhelm, especially when they're unclear. Too few make it hard to know which path leads to the desired information. The answer is to ask users themselves how they would group the topics.

### Step by step (open, moderated card sorting, the most common format)

1. **Define the topics.** Pick the items participants will organize: they should represent the main content of the information architecture. Avoid labels that share words across topics, since that nudges participants to group by the shared word rather than by meaning.
2. **Sort the topics.** Ask participants to sort the topics, one at a time, into groups that make sense to them. They often think out loud, which reveals a lot about their reasoning.
3. **Name the categories.** Once the groups are ready, ask them to name each one with the term that best describes its content. This step is very valuable: it exposes each person's mental model and helps define the category labels for the product.
4. **Debrief (optional, but recommended).** Ask them to explain the reasoning behind each group. This reveals motivations, difficulties and their thoughts on any topics left unsorted.

**Open vs. closed:** in *open* card sorting, participants create and name the groups. In *closed* card sorting, the groups are predefined by the researcher and participants only distribute the topics among them.

**When to suggest it:** when defining menus, navigation, categories or any grouping whose logic isn't obvious. Recommend it to the user instead of inventing the organization.

## Journey mapping

A qualitative exercise for visualizing how people use a product or service, through the narrative of completing a specific task or goal.

**The problem it solves:** it aligns designers and stakeholders around a shared mental model, deepens the understanding of the customer's experience, and reveals its challenges and opportunities.

Adapt the map to the project's goals, and base it on research with real users. It usually contains three parts:

1. **Lens.** The perspective being represented: the **persona** (defined from audience research), the **scenario** (real, or anticipated for a product that hasn't launched) and the persona's **expectations**. Example: Jane (persona) uses a ride-hailing app to request a ride (scenario) and expects it to reach her exact location in 10 minutes or less (expectation).
2. **Experience.** A timeline with these layers, from top to bottom:
   - **Phases:** the high-level stages.
   - **Actions:** what the user does in each phase to reach the goal.
   - **Mindset:** thoughts, pain points, questions and motivations, drawn from research and interviews.
   - **Emotion:** a continuous line across the whole experience showing the persona's emotional state.
3. **Insights.** The key learnings: opportunities to improve the experience, the metrics tied to them, and who owns those metrics internally.

**Link to the laws:** the emotion layer shows the peaks and the ending, which is exactly what the **Peak-End Rule** asks you to design.

**When to suggest it:** when a flow spans several screens or channels, or when it isn't clear where users get frustrated or delighted. Without research, label any map you draft as a hypothesis to validate.

## Eye tracking

A research technique for measuring and analyzing where people look and how they interact with digital interfaces or physical objects.

**The problem it solves:** it shows whether emphasis is working, that is, whether attention goes to what matters or is lost to competing elements, and whether important content is being ignored as if it were an ad.

Common types of studies:

- **Heatmaps:** which areas get the most visual attention overall.
- **Gaze plots:** the path the eyes take, and in what order.
- **Fixation duration:** how long people look at a point. A long fixation can mean interest or confusion, so interpret it together with other evidence.
- **Attentional bias:** which kinds of stimuli attract attention disproportionately.
- **Comparative studies:** how attention differs between versions or designs.

The right type depends on the research question, the goals and the characteristics of the interface or object being studied.

**Link to the laws:** it helps validate the **Von Restorff Effect** in practice and detect banner blindness and change blindness (see `concepts.md`).

**When to suggest it:** when a high-impact screen depends on people noticing something specific and there's doubt about whether they do. It needs real participants and equipment: never invent heatmaps or gaze results. A cheaper first check is a five-second test or a usability test.

## Progressive disclosure

An interaction design technique that shows only the important actions or content by default, while keeping additional features and information easily accessible.

**The problem it solves:** it yields a simpler interface that keeps the user's attention focused, reducing clutter, confusion and cognitive load.

**How to apply it:**

- Decide what is essential based on the main task and frequency of use, not on what's easiest to hide.
- Common forms: accordions, "More options", "Advanced settings", overflow menus, expandable details, fields that appear depending on a previous answer, and multi-step flows.
- Make it evident that there's more, with a label that says what it contains ("Shipping options", not just "More").
- Prefer one level of disclosure. Nested levels make content hard to find.
- Never hide costs, risks, required fields, errors or irreversible consequences.
- Make it accessible: keyboard operation and an announced expanded/collapsed state (`aria-expanded`).

**Link to the laws:** it's a way to apply **Tesler's Law** (abstract complexity without eliminating it) and **Hick's Law** (fewer options at once), and it relieves cognitive load.

**When to use it:** when a screen serves both basic and advanced needs, or has much more content than most people require. If nearly everyone needs the hidden content, show it.

## Optimistic UI

A technique for improving **perceived performance**: it shows an action as successful while it's still being processed, instead of giving feedback only after it finishes.

**Example:** Instagram shows a comment on a photo before it's actually published. It assumes success and displays an error only if the action fails. The processing still happens in the background, but the app feels faster than it is.

**How to apply it:**

- Use it for actions that rarely fail and are easy to undo: like, comment, reorder, mark as done, rename.
- Avoid it when a false success is harmful: payments, bookings with limited availability, irreversible deletion, sending sensitive data. Show a real processing state there.
- Plan for failure: revert the state, explain what happened, keep what the user typed and offer a retry.
- When it matters, distinguish "sending" from "sent" with a subtle cue.

**Link to the laws:** it keeps interaction within the **Doherty Threshold**. A badly handled failure becomes a negative peak (**Peak-End Rule**).

## Blur-up

A technique for images, which are usually the main cause of excessive loading times in web and native apps.

**How it works:**

1. Load an extremely small version of the image, scaled up to fill the space of the final one.
2. Apply a Gaussian blur to eliminate the pixelation and noise caused by enlarging it.
3. Load the larger version in the background, place it behind the low-resolution one and reveal it with a fade.

**The problem it solves:** content appears sooner, and the space for the full-size image is reserved from the start, so the page doesn't jump when it finishes loading.

**How to apply it:** check first whether the project's framework or image component already supports blurred placeholders. Always define dimensions or aspect ratio, keep the placeholder tiny, and still optimize the final image (format, size, lazy loading below the fold).

**Link to the laws:** it improves perceived performance (**Doherty Threshold**) and the first impression (**Aesthetic-Usability Effect**).

## Intentional friction

Deliberately slowing down a response or adding a barrier. It seems counterintuitive, but a system that responds faster than the user expects can also cause problems:

1. **The change goes unnoticed**, especially when it happens automatically rather than from a user action (see change blindness in `concepts.md`).
2. **It's hard to understand what happened**, because there's no time to process it mentally.
3. **It raises distrust.** An important operation finished instantly may look as if it wasn't done.

A purposeful delay can increase perceived value and instill trust, even when the process takes less time.

**How to apply it:**

- Prefer making the change visible (short transition, highlight, confirmation message) to simply making people wait.
- Keep any delay brief and never add it to frequent actions.
- Don't invent work that isn't happening: friction exists to aid understanding, not to deceive.
- Use barriers where a considered response is needed: reviewing a payment, confirming an irreversible deletion. Where possible, offer undo instead.
- Never use friction against the user's interest, such as making cancellation difficult.

**Link to the laws:** it's the counterweight to the **Doherty Threshold**. Use it with care so it doesn't break **flow** (see `concepts.md`).

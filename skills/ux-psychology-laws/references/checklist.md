# Review checklist

For reviewing an existing interface. Go through the laws relevant to the screen and report only what you actually find: an unchecked item is a question to investigate, not automatically an issue. For the reasoning behind an item, read that law's file.

## Jakob

- [ ] Do components and patterns follow platform conventions and the project's design system?
- [ ] Is there a custom component where a known pattern would do?
- [ ] For a large redesign, is there a transition for people used to the previous version?

## Fitts

- [ ] Are touch/click targets adequately sized (≥ 48×48 px as a reference)?
- [ ] Is there enough space between targets to avoid mis-taps, especially near destructive actions?
- [ ] Are primary actions easy to reach and close to the context where they're used?

## Miller

- [ ] Is related content grouped, and are the groups visually distinct?
- [ ] Are there "walls of text" without hierarchy?
- [ ] Is long data (numbers, codes) segmented for reading?
- [ ] Does the screen require the user to remember something seen on another screen/step?

## Hick

- [ ] Is the primary action clear? Is a recommended option highlighted?
- [ ] Are too many options visible at once? Can any be removed, grouped or moved?
- [ ] Are complex tasks split into steps?
- [ ] The opposite: was something oversimplified, hiding actions or making the next step ambiguous?

## Postel

- [ ] Does the form ask only for what's needed?
- [ ] Do fields accept varied formats (with/without masks, spaces, capitalization)?
- [ ] Are error messages respectful, and do they explain how to fix the problem?
- [ ] Does it work on small screens, with a keyboard, with a screen reader and on slow connections?

## Peak-End

- [ ] Does the flow end clearly and positively (confirmation, next step), rather than just stopping?
- [ ] Are likely negative peaks (errors, failures, empty states, late surprises) mitigated?
- [ ] Do waits show real progress or what is happening, instead of an indefinite spinner?
- [ ] Does the moment of greatest value get the attention it deserves?

## Aesthetic-Usability

- [ ] Is the visual design consistent and polished (alignment, spacing, typography, color), including loading, empty and error states?
- [ ] Does the first impression convey credibility and what the screen is for?
- [ ] Is anything sacrificed for looks (contrast, legibility, recognizable controls, loading speed)?
- [ ] Is visual appeal masking a usability problem that the other checklists reveal?

## Von Restorff

- [ ] Is the most important element the one that stands out most?
- [ ] Are there too many emphasized elements (buttons, badges, colors, animations) competing?
- [ ] Is emphasis conveyed by more than color, with sufficient contrast (4.5:1 for text, 3:1 for large text)?
- [ ] Could important content be mistaken for an ad and ignored?
- [ ] Are important changes on the screen signaled where the user is looking?
- [ ] Is motion purposeful, and does it respect reduced-motion preferences?

## Tesler

- [ ] Is the user doing work the system could do (inferring, calculating, converting, remembering)?
- [ ] Is there complexity the problem doesn't require (extra steps, options, internal terms)?
- [ ] Are there sensible defaults, and can the user change them?
- [ ] Are advanced options kept out of the way but easy to find, with nothing critical hidden?

## Doherty

- [ ] Does every action get visible feedback within 400 ms?
- [ ] Do longer operations show a suitable loading or progress state, without blocking the rest of the screen?
- [ ] Is space reserved for images and late content, so the layout doesn't jump?
- [ ] If the UI is optimistic, is failure handled (revert, explain, retry), and is it avoided for critical actions?
- [ ] Is any change so fast that users could miss it or distrust it?

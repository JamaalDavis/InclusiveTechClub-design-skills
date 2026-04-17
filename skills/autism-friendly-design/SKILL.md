---
name: autism-friendly-design
description: "Design interfaces that are predictable, literal, and sensory-safe for autistic users. Use when reviewing flows for unexpected changes, ambiguous language, social pressure patterns, sensory elements, or unpredictable behavior. Triggers on: autism, autistic, neurodivergent, predictability, literal language, sensory overload, unexpected changes, dark patterns, social pressure, anxiety in UI."
---

# Autism-Friendly Design

Design for autistic users — and for anyone who benefits from predictability,
clarity, and sensory control. The same patterns reduce anxiety and cognitive
load for neurotypical users under stress.

Autism is a spectrum. These patterns address common design friction points;
they don't represent every autistic person's needs.

## Predictability and Consistency

### Layout
- Navigation must appear in the same position on every page, in the same
  order, with the same labels
- Primary actions must always occupy the same position within their context
  (e.g., confirm button always on the right)
- Page structure should be immediately recognisable as "the same kind of
  page" within a product — don't redesign the layout for different sections
- Never rearrange the UI based on inferred preferences without explicit
  user control

### Behaviour
- Interactions must behave identically every time — no "smart" variation
  that makes the same action produce different results
- Avoid animations that alter layout or reposition elements
- Never move content the user is focusing on
- Modal dialogs and overlays should open and close the same way throughout
- Loading states must be consistent and clearly indicate that the system
  is working, not broken

### Communication
- Tell users explicitly what will happen before they act:
  "Clicking Continue will send your application. You won't be able to edit
  it after this."
- Not: "Ready to submit?" — this is ambiguous
- Tell users what just happened after they act: a clear, specific confirmation
- Never leave users uncertain about whether an action completed

## Literal Language

### What to Avoid
- Idioms and figures of speech: "jump right in", "at a glance", "it's a breeze"
- Metaphors used as instructions: "explore", "discover", "journey"
- Sarcasm, irony, humour that inverts literal meaning
- Rhetorical questions in instructions ("Why not try...?")
- Implied instructions — state the action explicitly
- Vague time language: "soon", "in a moment" — use specifics: "within 2 minutes"
- Social filler that means nothing: "Great! You're all set."

### What to Use Instead
- Direct, literal verbs: Start, Save, Delete, Submit, Cancel
- Explicit cause-and-effect: "Deleting this removes it permanently"
- Concrete specifics: "We'll email you at name@example.com within 24 hours"
- Unambiguous confirmation: "Your application was submitted at 14:32. Reference: APP-8821."

### Tone
- Neutral and consistent — not "chirpy", not stern
- Avoid exclamation marks in functional copy (they create false urgency)
- Do not change the emotional register of the interface mid-flow
- Treat the user as a capable adult making informed decisions

## Sensory Considerations

### Visual
- No flashing or strobing content — WCAG prohibits > 3 flashes/second,
  but avoid all unnecessary flashing
- Animations only for functional feedback; always respect `prefers-reduced-motion`
- Avoid high-saturation colour combinations that create visual vibration
  (e.g., red text on blue background)
- Dense, highly patterned backgrounds increase visual stress — use plain surfaces
- Allow users to reduce visual complexity if possible

### Audio
- No autoplay audio or video, ever
- Sound effects and notification tones must be optional and off by default
- Never play unexpected sounds in response to user actions
- Provide captions for all audio/video content

### Motion and Layout Shift
- Avoid content that shifts position after page load (CLS)
- Carousels and auto-advancing content must be pausable
- Sticky elements should not obscure primary content unexpectedly

## Social Pressure and Dark Patterns

These patterns cause disproportionate distress to autistic users who may
interpret social framing literally or feel unable to resist implied social
obligations:

### Anti-Patterns to Remove
- "What will your colleagues think?" or any peer-comparison framing
- False urgency: countdown timers, "Only 2 left!"
- Shame-based declines: "No thanks, I don't want to save money"
- Pre-selected opt-ins that rely on inertia to achieve consent
- Cookie banners that make "Reject All" harder to find than "Accept All"
- Multiple confirmation hoops before users can cancel or delete

### Replace With
- Neutral opt-in/opt-out language of equal prominence
- Accurate stock/availability information without urgency framing
- Simple, symmetrical accept/decline choices

## Explicit State and Transitions

- All state changes must be announced visually and via `aria-live` regions
- Progress in multi-step flows must be explicit: "Step 2 of 5"
- If the user leaves a page, tell them what will happen to their progress
- Loading states: show a spinner or progress indicator immediately;
  if loading takes > 4 seconds, give a time estimate
- Error states: be precise — never just "something went wrong"
- Empty states: explain why the space is empty and what the user can do

## Assessment Questions

1. If a user takes the same action twice, does it produce the same result?
2. Is every piece of copy literally true with no implied or social meaning?
3. Does the user always know exactly what will happen before they act?
4. Are there any countdown timers, urgency cues, or social pressure elements?
5. Can the user reduce or disable motion, sound, and visual complexity?
6. Does the UI change position or structure unexpectedly?

## WCAG Mapping

| Pattern | WCAG 2.2 SC |
|---------|------------|
| No flashing content | 2.3.1 Three Flashes (A) |
| Respect prefers-reduced-motion | 2.3.3 Animation from Interactions (AAA — aim for it) |
| Consistent navigation | 3.2.3 Consistent Navigation (AA) |
| Consistent identification of components | 3.2.4 Consistent Identification (AA) |
| Error messages identify the specific error | 3.3.1 Error Identification (A) |
| Clear labels and instructions | 3.3.2 Labels or Instructions (A) |
| Status changes announced | 4.1.3 Status Messages (AA) |

## Output Format

When reviewing: list each pattern violation with the specific UI element,
the category (predictability / language / sensory / social pressure / state),
severity, and a concrete rewrite or redesign recommendation.
When designing: annotate the design with explicit behaviour descriptions
("on click: X happens, confirmation Y appears").

---
name: figma-audit
description: "Run a cognitive accessibility audit directly against a Figma file or frame. Extracts text, typography, colours, and structure from Figma via MCP, then audits against dyslexia, autism-friendly, cognitive load, plain language, and wayfinding standards. Triggers on: Figma URL, figma link, audit this design, check this frame, review this screen, accessibility review Figma."
---

# Figma Cognitive Accessibility Audit

Run a full cognitive accessibility audit against a live Figma file or frame.
No copy-pasting required — the audit pulls the design data directly.

## Step 1: Extract the Figma URL

Ask the user for the Figma URL if not already provided. The URL contains:
- **fileKey**: the alphanumeric segment after `/design/` or `/file/`
  e.g. `figma.com/design/ABC123xyz/My-File` → fileKey is `ABC123xyz`
- **nodeId**: the `node-id` query parameter
  e.g. `?node-id=12-345` → nodeId is `12:345` (replace `-` with `:`)

If the user provides a node URL, always include the nodeId to scope the
audit to that specific frame or component. Without it, the whole file is
returned which may be very large.

## Step 2: Fetch the Figma Data

Call `mcp__figma__get_figma_data` with the extracted fileKey and nodeId.

From the response, extract and record:

### Text Content
All text nodes with their:
- Raw string content
- `fontFamily`, `fontSize`, `fontWeight`
- `lineHeightPx` (or `lineHeightPercent`)
- `letterSpacing`
- `textAlignHorizontal` (LEFT / CENTER / RIGHT / JUSTIFIED)
- `textCase` (UPPER / LOWER / TITLE / ORIGINAL)
- Containing component or frame name (for context)

### Colour and Contrast
For each text node:
- Text fill colour (RGBA)
- Background fill colour of its parent frame/rectangle
- Compute the contrast ratio using the WCAG formula:
  relative luminance = 0.2126R + 0.7152G + 0.0722B (linearised)
  contrast = (L1 + 0.05) / (L2 + 0.05) where L1 > L2
- Flag: < 4.5:1 for normal text, < 3:1 for large text (≥ 18px regular or ≥ 14px bold)

### Layout and Structure
- Frame/component hierarchy (names and nesting)
- Headings (text nodes whose style name includes "Heading" or "H1/H2/H3")
- Whether heading levels are in order (H1 → H2 → H3, no skipping)
- Navigation components (look for frame names: Nav, Navigation, Header, Sidebar)
- Step indicators (look for text like "Step X of Y" or progress components)
- Error states (look for frames named: Error, Validation, Alert)

### Interactive Elements
- Buttons (components named Button, CTA, Primary, Secondary)
  - Label text — flag if it is: "Click here", "Read more", "Learn more",
    "Submit", "OK", "Yes", "No" with no further context
- Form fields (Input, TextField, Select, Checkbox, Radio, Dropdown)
  - Check whether a visible label text node is spatially near each field
  - Check whether placeholder text is the only label visible
- Links — flag generic link text same as buttons above

### Motion and Media
- GIF fills (gifRef present) — flag all: note that autoplay GIFs require
  a pause control
- Video embeds or animated components — flag for review

## Step 3: Run the Audit Checks

Work through each category below against the extracted data.

### A. Dyslexia and Readability
Using the **dyslexia-design** skill criteria:

| Check | Pass / Fail / Review |
|-------|---------------------|
| Body font is sans-serif | |
| Body font size ≥ 16px | |
| Line height ≥ 1.5× font size | |
| No justified text (`textAlignHorizontal: JUSTIFIED`) | |
| No all-caps body text (`textCase: UPPER` on body nodes) | |
| Paragraphs visually short (flag text nodes > 300 characters) | |
| No decorative or cursive fonts in body | |

### B. Cognitive Load
Using the **cognitive-load-assessment** skill criteria:

Count per screen/frame:
- Number of distinct interactive elements (buttons + links + inputs)
- Number of distinct text sections with different visual treatment
- Number of decisions visible simultaneously

Flag if:
- Interactive elements > 7 on a single frame
- More than one primary CTA (same visual weight as the main action)
- Body text Flesch-Kincaid grade estimate > 8 (check sentence length and
  vocabulary in extracted strings)

### C. Plain Language
Using the **plain-language-design** skill criteria:

Scan all extracted text strings for:
- Sentences > 25 words — flag with word count
- Jargon (domain-specific terms a general user may not know)
- Passive voice patterns (e.g. "has been", "was", "were" + past participle)
- Vague action words: "Explore", "Discover", "Learn more", "Get started"
  without specific context
- Instructions that don't have a clear single action

### D. Autism-Friendly Design
Using the **autism-friendly-design** skill criteria:

- Idioms and figurative language in copy (flag specific strings)
- Urgency/scarcity language: "Limited time", "Only X left", "Act now",
  "Don't miss out", "Last chance"
- Countdown timers in the design (component names or text patterns)
- Social proof pressure: "X people are viewing this", "Your colleagues use..."
- Shame-based decline copy (look for dismiss/skip labels)
- Inconsistency: same component with different labels in different frames
  (compare button labels for the same action across frames)

### E. Wayfinding and Structure
Using the **wayfinding-navigation** skill criteria:

- Is there a visible page title or heading in the frame?
- Is there a breadcrumb or back navigation visible?
- For multi-step flows: is current step and total steps visible?
- Are navigation labels descriptive (not just icons with no text)?
- Are link/button labels unique — or are there multiple "View" or "Edit"
  labels without context to distinguish them?

### F. Colour as the Only Indicator
- Identify any text that is coloured red/green/amber without an
  accompanying icon or text label indicating status
- Flag form fields that use border colour alone to indicate error state
  (no error icon, no error message text visible in the design)

## Step 4: Optionally Capture Screenshots

If the user wants visual output, call `mcp__figma__download_figma_images`
for the audited frame(s) and save to `figma-audit/` in the project directory.
Use PNG at scale 2 for clarity.

Include the images in the report for visual reference alongside findings.

## Step 5: Produce the Report

### Output Structure

**Header**
- File name and URL
- Node(s) audited
- Date of audit
- Overall rating: Pass / Needs Work / Critical Issues

**Summary Table**
One row per check category with Pass / Warning / Fail and issue count.

**Findings**
Grouped by category. For each finding:

| Frame / Component | Element | Issue | Severity | Recommendation |
|-------------------|---------|-------|----------|----------------|

Severity:
- **Critical** — prevents or significantly harms usability for users with
  cognitive disabilities
- **Major** — causes confusion or friction
- **Minor** — suboptimal but low impact

**Quick Wins**
Top 3 highest-impact, lowest-effort fixes.

**Copy Rewrites**
A table of flagged text strings with plain language rewrites.

---

## Tips

- For large files, always request a specific nodeId (a single page or frame)
  to keep the data manageable.
- If contrast ratios cannot be computed (gradient fills, image fills),
  note them as "Requires manual check — complex background."
- Figma data reflects design intent, not implemented code. Flag where the
  design itself has issues; note separately where implementation may diverge
  (e.g., placeholder-only labels that a developer might handle with proper
  HTML `<label>` elements).

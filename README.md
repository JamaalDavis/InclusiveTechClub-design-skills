# Cognitive Accessibility Skills

A Claude Code plugin with skills for designing and reviewing interfaces that
work for people with cognitive disabilities, learning differences, and
neurodivergent users.

These patterns benefit everyone — under stress, distraction, fatigue, or
unfamiliar contexts, all users rely on the same cognitive accessibility
foundations.

---

## Who this is for

- **UX/product designers** assessing flows for cognitive load, clarity, and
  sensory safety
- **Frontend developers** reviewing code for accessibility anti-patterns
- **Content designers** evaluating copy for plain language and readability
- **Accessibility auditors** running structured cognitive accessibility reviews

---

## Skills

### Assessment and Review

| Skill | What it does |
|-------|-------------|
| `cognitive-load-assessment` | Rates each screen across 6 load dimensions; produces a prioritised fix list |
| `review` | Full chained review — runs all six assessment skills in sequence |
| `assess-load` | Multi-step load map across an entire flow |
| `cognitive-code-review` | Reviews HTML/CSS/JS/React code for cognitive accessibility anti-patterns |
| `figma-audit` | Full cognitive accessibility audit directly from a Figma URL — no copy-paste required |

### Disability-Specific Design

| Skill | What it does |
|-------|-------------|
| `dyslexia-design` | Typography, layout, and reading support for people with dyslexia |
| `autism-friendly-design` | Predictability, literal language, sensory safety, and dark pattern removal |
| `focus-attention-design` | Distraction reduction and interruption control; ADHD focus patterns |
| `memory-load-reduction` | Minimises working memory demands across multi-step flows |

### Content and Language

| Skill | What it does |
|-------|-------------|
| `plain-language-design` | Reviews and rewrites content to grade 6–8 reading level |
| `simplify` | Chains load assessment + plain language + focus design into a before/after simplification |

### Interaction Design

| Skill | What it does |
|-------|-------------|
| `error-prevention-recovery` | Forgiving input design, humane error messages, recovery patterns |
| `wayfinding-navigation` | Information architecture and navigation for users who get lost |
| `contextual-help-design` | Help systems and support patterns that work at the point of need |
| `adaptive-personalisation` | Designing help and support for users with varying cognitive needs |

---

## Usage

Invoke any skill by name in Claude Code. Examples:

```
/cognitive-accessibility:dyslexia-design
/cognitive-accessibility:cognitive-code-review
/cognitive-accessibility:review
/cognitive-accessibility:figma-audit
```

Or describe your task and the relevant skill will be suggested automatically
based on your description.

## Figma Workflow

The `figma-audit` skill uses the Figma MCP to pull live design data and run
a full cognitive accessibility audit without any manual copy-paste.

**Requirements:** The Figma MCP must be connected in your Claude Code session.

**How to use:**
1. Open a Figma file and copy the URL of the frame you want to audit
2. Invoke `/cognitive-accessibility:figma-audit`
3. Paste the Figma URL when prompted
4. Receive a full structured report covering: readability, cognitive load,
   plain language, autism-friendly patterns, wayfinding, and colour issues

**What it checks from the Figma data:**
- Typography: font family, size, weight, line height, alignment, text case
- Contrast: text colour vs background colour (WCAG formula)
- Layout: heading hierarchy, step indicators, navigation structure
- Copy: sentence length, jargon, passive voice, urgency language, idioms
- Interactions: button/link label quality, form field label presence
- Media: GIF and animated content requiring pause controls

**Tip:** Always include the `node-id` from the URL to scope the audit to a
specific frame. Auditing an entire file without a node ID can return very
large datasets.

---

## Coverage

These skills target cognitive and neurodevelopmental accessibility:

- **Cognitive load** (all users under stress or complexity)
- **Dyslexia** (~10–15% of the population)
- **ADHD** (~5–10% of adults)
- **Autism** (~2–3% of the population, with significant overlap with other conditions)
- **Low literacy and ESL readers** (significant global proportion)
- **Anxiety** (addressed across focus, predictability, and error recovery skills)

They complement, but do not replace, motor and sensory accessibility work
(WCAG contrast, keyboard navigation, screen reader support).

---

## WCAG Alignment

Every skill maps its patterns to relevant WCAG 2.2 success criteria.
The cognitive accessibility standards are addressed across:

- **1.3.x** — Adaptable (reading order, structure)
- **1.4.x** — Distinguishable (contrast, text sizing, spacing)
- **2.2.x** — Enough Time (timeouts, motion)
- **2.3.x** — Seizures and Physical Reactions (flashing, animation)
- **3.1.x** — Readable (language)
- **3.2.x** — Predictable (consistency, no unexpected changes)
- **3.3.x** — Input Assistance (errors, labels, instructions)
- **4.1.x** — Robust (status messages, programmatic associations)

---

## Contributing

Skills are plain Markdown files in `skills/<skill-name>/SKILL.md`.
Each skill has a YAML frontmatter block with `name` and `description`,
followed by the skill content.

To add a skill: create the folder and SKILL.md, following the structure
of an existing skill. Skills should include an Assessment Checklist,
WCAG Mapping table, and Output Format section.

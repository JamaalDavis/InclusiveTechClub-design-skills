---
name: dyslexia-design
description: "Design interfaces that are readable for people with dyslexia and reading difficulties. Use when choosing typography, laying out text-heavy content, designing reading interfaces, or reviewing any screen with significant body copy. Triggers on: dyslexia, reading difficulty, hard to read, font choice, typography, text layout, readability, reading support, line length, line spacing."
---

# Dyslexia-Friendly Design

Design for the 10–15% of people with dyslexia. These patterns improve
readability for everyone — people with dyslexia, low literacy, cognitive
fatigue, and ESL readers all benefit.

## Typography

### Font Selection
- Use sans-serif fonts: Arial, Verdana, Tahoma, Trebuchet MS, Helvetica
- Avoid decorative, condensed, or serif fonts for body text
- Dyslexia-specific fonts (OpenDyslexic, Lexie Readable) can help some
  readers — consider offering them as a preference option
- Never use cursive or handwriting-style fonts in interfaces

### Size and Weight
- Minimum 16px for body text
- 18–20px preferred for long-form reading
- Use weight (bold) for emphasis — not italics (italics blur letterforms)
- Avoid light weights (300 or below) for body text at any size

### Spacing
- Line height: 1.5–1.8 times the font size (not 1.0–1.2)
- Letter spacing (tracking): slightly wider than default is beneficial
- Word spacing: slightly wider than default if the platform allows
- Paragraph spacing: at least 1.5× the line height between paragraphs
- Never compress spacing to fit more on screen

### Line Length
- Maximum 65–70 characters per line (roughly 35em)
- Narrow columns are not the problem — unpredictable wrapping is
- Consistent margins so the eye always returns to the same starting x position

## Layout and Formatting

### Text Alignment
- Left-aligned only — never justified
- Justified text creates "rivers" of whitespace that disrupt tracking
- Centred text is acceptable for short labels, never for multi-line body

### Column Layout
- Single column for primary reading content
- Avoid text that wraps around images in reading flows
- If multi-column is needed, make columns at least 320px wide

### Avoid
- All-caps text (removes letter shape differentiation)
- Italic text for more than 3–4 words
- Underline for non-link emphasis
- Text over busy, patterned, or low-contrast backgrounds
- Hyphenation at line breaks (breaks phonetic reading)
- Dense paragraphs longer than 5–6 lines

## Reading Support Patterns

### Chunking
- Break paragraphs into 3–5 sentences maximum
- Use subheadings every 200–300 words
- Bullet lists for 3+ sequential items
- White space between every logical block

### Visual Anchors
- Use icons alongside text labels — reinforces meaning through a second channel
- Consistent visual landmarks so readers know where they are in a page
- Colour-coded sections (with non-colour backup) for long or complex content

### User Control
- Allow font size adjustment without breaking layouts
- Provide a high-contrast mode
- Consider a reading mode that strips non-essential UI
- Do not disable zoom in mobile viewports (never `user-scalable=no`)

### Screen Reader and Text-to-Speech
- Logical reading order in DOM matches visual order
- All abbreviations and acronyms spelled out on first use with `<abbr>`
- All images have meaningful `alt` text describing the content purpose

## WCAG Mapping

| Pattern | WCAG 2.2 SC |
|---------|------------|
| Text resize to 200% without loss of content | 1.4.4 Resize Text (AA) |
| Text spacing adjustable without loss | 1.4.12 Text Spacing (AA) |
| Contrast ratio 4.5:1 for normal text | 1.4.3 Contrast Minimum (AA) |
| Zoom not disabled on mobile | 1.4.4 (AA) |
| Logical DOM reading order | 1.3.2 Meaningful Sequence (A) |

## Assessment Checklist

- [ ] Body font is sans-serif, minimum 16px
- [ ] Line height is at least 1.5
- [ ] Maximum line length is ~65 characters
- [ ] Text is left-aligned (not justified)
- [ ] No all-caps body text
- [ ] Paragraphs are 5 lines or fewer
- [ ] User can increase font size without horizontal scrolling
- [ ] Zoom is not disabled in viewport meta
- [ ] Icons used alongside text labels on key actions
- [ ] No text over patterned or low-contrast backgrounds

## Output Format

When reviewing: produce a table of typography and layout issues with
the specific element, the pattern violated, and the fix. When designing:
produce a typography specification with the rationale for each choice.

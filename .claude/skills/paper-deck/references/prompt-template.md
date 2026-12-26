# Prompt Template

Save each page's prompt as `prompts/NN-slide-{slug}.md` before calling the image model.

## Template

```markdown
---
slide: NN
title: "Slide title"
role: "cover | problem | method-overview | mechanism-detail | evidence | takeaway"
style_preset: "journal-minimal"
language: "en | de"
aspect_ratio: "16:9"
output: "images/NN-slide-slug.png"
---

Create one complete 16:9 presentation slide image.

Purpose:
[This slide's single message.]

Style:
[Use the selected preset phrase from style-system.md.]

Composition:
[Describe the layout spatially: left/right/top/bottom/center, main visual size, hierarchy.]

Content:
- [Short label or title text that may appear on the slide]
- [Diagram elements and their relationships]
- [Data/evidence if needed]

Visual Details:
- [Color, line, texture, typography, background]
- [How to render diagrams, arrows, cards, figure callouts]

Constraints:
- All visible text must be in [English | German], spelled exactly as listed under Content. No text in any other language.
- The output must be a polished 16:9 slide, not a poster mockup.
- Keep all text short and readable.
- Do not generate page numbers, logos, watermarks, signatures, browser chrome, app chrome, or decorative borders.
- Do not use fake brand logos, fake UI details, meaningless microtext, plastic 3D, generic AI robot imagery, neon cyberpunk effects, gradient blobs, or stock-template decorations.
- Keep enough whitespace for hierarchy, but do not leave the slide feeling empty; the main visual/evidence area should usually occupy 60-80% of the slide.
```

## With Source Visuals

When using real screenshots, paper figures, tables, plots, or user-provided images, add this block:

```markdown
Source Visual:
- Use source image: [path or figure/table/page number]
- Crop/focus: [exact region or semantic target]
- Placement: [left/right/center/full-width panel]
- Treatment: [clean frame / glass panel / figure callout / side annotation / zoom inset]
- Fidelity: preserve the real visual content; do not invent new labels, fake UI, fake plots, or fake numbers
```

## Slide Text (English and German)

Keep the text inside the image short:

- Titles: up to 8 words.
- Labels: up to 4 words. German compounds are long, so prefer the shorter word ("Übersicht" rather than "Gesamtübersichtsdarstellung").
- Write the exact text into the prompt, umlauts and ß included, and check them in the finished image.
- No long sentences, paragraphs or formula derivations from the model.
- Complex text goes in the notes or a later editable text layer.

## Paper Figure Remix

When redrawing a paper figure:

- Do not copy the original layout.
- Keep the facts: module names, inputs and outputs, key formulas, experimental findings.
- Improve the hierarchy: the audience should get the main flow first, then the details.
- Credit the source: put the figure or table number under Evidence in the outline; do not squeeze long citations into the image.

## Repair Prompt Pattern

To revise page N, append this to its original prompt:

```text
Revision request:
[User's requested change.]

Keep:
[Elements that must stay the same.]

Change:
[Elements that should change.]

Avoid:
[Problems observed in previous image.]
```

Do not just write "make it classier". Translate the wish into concrete visual changes: less decoration, controlled white space, a white background, a real crop from the paper, shorter labels, a larger main flow and so on.

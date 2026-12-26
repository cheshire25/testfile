---
name: paper-comic
description: |
  Explains a paper's method visually, with figures labelled in English or German. Analyses the core method, recommends a set of cover, overview and mechanism figures, and generates them only after the user confirms scope, count, language and style. Styles: warm sketchnote and publication-style paper figure. Use for "illustrate this paper", "Paper visualisieren", "Methode als Grafik", "Paper-Comic".
---

# Paper Method Illustrated

Explain a paper's core method completely, in pictures.

## Output language (mandatory, overrides everything below)

**All output is in English or German. Never in any other language**, no matter what language the paper, the user's source material or a referenced file is in.

1. If the user names English or German, use that.
2. Otherwise use the language the user is writing in, if it is English or German.
3. Otherwise use English.

- This covers everything the user sees: chat replies, questions, headings, body text, tables, captions, diagram labels, text inside images, alt text, and saved working files.
- Sources in other languages are translated. Quotations from them appear in translation, marked as translated ("translated from Chinese" / "aus dem Chinesischen übersetzt").
- Do not mix the two languages. Established technical terms (Transformer, Attention, Embedding), names, paper titles, code and formulas stay in their original form; give a translation next to a non-English, non-German title.
- German output uses correct umlauts and idiomatic German, not word-for-word translation. The sample phrases in this skill are in English; render their sense in German.
- A bilingual version means English plus German, and only when the user asks for it.
- Every image prompt must name the language and list the exact label text in it, and must say "no text in any other language".

## How this differs from other skills

| | Conventional paper comic | baoyu-article-illustrator | **This skill** |
|---|---|---|---|
| Covers | A bit of everything | Decorative images for an article | **Only how the method works** |
| Depth | A lot per page, so shallow | One image per passage, medium | **One mechanism per image, explained fully** |
| Pages | Fixed at 10 | 5-20 by density | **Recommends a mix of cover, overview and detail figures, then makes 1-10 once confirmed** |
| Focus | Background and story | Nicer article layout | **Showing how it is done** |

## Quick start

```bash
/paper-comic /path/to/paper.pdf
/paper-comic https://arxiv.org/abs/2512.xxxxx
/paper-comic /path/to/paper.pdf --style sketchnote --language German
/paper-comic /path/to/paper.pdf --style paper-figure --language English --pages 1
```

---

## Image generation: detected automatically

No API is hard-coded. Detect what is available at run time:

| Environment | Use |
|------|---------|
| **Codex** | The built-in `imagegen` skill |
| **Claude Code** | An installed image generation skill (such as baoyu-image-gen) or a connected image generation tool |
| **Cursor / other** | Detect; if nothing is available, tell the user what to install |

**Never write an API key, token or endpoint into SKILL.md.**

---

## Core philosophy

### We draw only three things

1. **The method flow**: input → processing → output, how the method really runs
2. **The core mechanism**: the most innovative part, opened up to show its inside
3. **The key result**: only the most important one, no filler data

### We do not draw

- Related work or background (that belongs in paper-analyzer's text)
- Abstract "sources of inspiration" (an image without information is wasted)
- Anything one sentence can explain
- The bar chart of the nth ablation study

### The standard for every image

> Could someone who has never read the paper understand this mechanism from this image and its labels alone?

If yes, it passes. If no, split it in two or add labels.

---

## Confirm before generating

By default, **do not generate images straight away**. Read the paper, recommend a plan, then ask the user to confirm.

Skip the confirmation only when the user has already stated a complete intent, for example:
- "Generate one German sketchnote overview of the method"
- "Generate 4: cover, overview, two mechanism details, English, paper-figure"
- "Generate everything you recommend, in German, sketchnote"

If the user gave only a link, only a style ("sketchnote") or only "make illustrations", still confirm: **a style is not permission for a scope or a count**.

The confirmation must cover:

1. **Language**: English or German (both only if the user asks for it). If the language rule already settles it, state it instead of asking.
2. **Scope**: cover only, overview only, or overview plus mechanism details plus results
3. **Recommended count**: based on the paper's complexity, with the reason, such as "I suggest 6, because the paper has an overall architecture, two core attention mechanisms, an encoder/decoder structure and key results"
4. **Style**: `sketchnote` or `paper-figure`
5. **Purpose**: README, article cover, social media, presentation or reading notes (this decides format and text density)

Sample wording:

> I've read the paper and suggest 6 figures: 1 cover, 1 method overview, 3 mechanism details and 1 key result. A single overview would also work, or 8 figures with more detail on each mechanism. Which scope would you like? In English or German? Style: sketchnote or paper-figure?

> Ich habe das Paper gelesen und schlage 6 Grafiken vor: 1 Titelbild, 1 Methodenübersicht, 3 Detailgrafiken zu den Mechanismen und 1 zum wichtigsten Ergebnis. Es geht auch mit einer einzigen Übersicht oder mit 8 Grafiken, die jeden Mechanismus genauer zeigen. Welchen Umfang möchtest du? Deutsch oder Englisch? Stil: sketchnote oder paper-figure?

If the user does not answer, do not go on to generate.

---

## The two visual styles

| Style | Look | Good for | Character |
|------|---------|----------|------|
| **sketchnote** (default) | Warm research notes | Explaining what a paper does, videos, knowledge sharing | Neat but human; small symbols, metaphors and visual anchors that make it click |
| **paper-figure** | Framework figure from a paper | README hero, articles, method overviews, technical showcases | Like the overview figure in a top conference paper, but more complete, better looking and easier to share |

Recommend **sketchnote** by default. Recommend **paper-figure** when the user wants something "as professional as a paper figure", a framework or architecture diagram, or a striking README opener.

### sketchnote in detail

- Bright, warm off-white background (near #FFF8EA / #FAF4E6), like a clean hand-made poster or lecture handout
- No kraft paper, parchment, vignette, stains, yellowed edges or obvious ageing
- Mainly black hand-drawn lines and text, with varying ink weight
- Key concepts highlighted as if with fresh coloured pencil or marker (deep blue, coral red, olive green, soft yellow), light and not oversaturated
- Arrows and connectors with hand-drawn imperfections
- Handwritten-style lettering, always legible, with correct umlauts in German
- Overall a bright, warm, informative research poster; not retro notes, not a childish cartoon
- A few playful symbols that help understanding: magnifier, star, sticky note, circled notes, small light bulb, simple icons
- They must serve understanding and never upstage the method
- The main diagram fills 75%-85% of the image; if there is visible empty space, add zoomed-in details, small examples, dimension labels or comparisons
- "Handwritten" page number at the bottom right of every page

### paper-figure in detail

- White or very light grey background, like a high-quality overview figure in NeurIPS, Nature or Science
- Clean vector-like modules: rounded rectangles, matrix grids, flow arrows, group frames, numbered steps
- Restrained, modern colours: mostly black and dark grey, plus 1-2 accents from blue, cyan, orange and purple
- Clearer than the original figure: keep the core mechanism but reorganise the layout, never copy the original
- Small result sketches, matrix heatmaps, token sequences, stacked modules and comparison paths are fine
- Labels as short, precise and professional as in a paper figure
- Landscape 16:9 or 4:3, or portrait 2:3; prefer landscape for a README hero

---

## Workflow

### Step 1: analyse the paper and find what can be illustrated

List all of the paper's content, then **keep only what needs a picture**.

**Always illustrate (1-2 pages each):**
- The overall flow or architecture (input → modules → output)
- Each core innovation (opened up)
- The single most convincing result

**Optional (only for complex methods):**
- Variants or extensions
- Key data processing steps
- A visual comparison with the baseline

**Do not illustrate:**
- Related work (one sentence of text is enough)
- Several similar ablations
- Background knowledge

### Step 2: recommend and confirm

Give a short recommendation first; do not generate yet:

```markdown
I suggest 6 figures:
1. Cover: the contribution in one sentence plus a visual anchor
2. Method overview: input, core modules, output
3. Core mechanism A: the most important innovation, opened up
4. Core mechanism B: a key step in training, inference or data flow
5. Core mechanism C: internal details that are easily misunderstood
6. Key result: one picture of why it works

Alternatives:
- 1 overview only
- 3: overview plus 2 core mechanisms
- 8-10, with more detail on each mechanism

Please confirm:
- Language: English / German
- Style: sketchnote / paper-figure
- Scope: cover or overview only, or everything recommended?
```

If the user does not answer, do not go on to generate.

### Step 3: settle the number of pages

You only **recommend**; the user decides:

| Complexity | Pages | Content |
|-----------|---------|---------|
| Cover / sharing image | 1 | A cover or high-level overview of what the paper does |
| Quick understanding | 2-3 | Overview + core mechanism + result |
| Medium (2 core methods) | 4-6 | Cover/overview + 2-3 mechanisms + key result |
| Complex (3+ core methods) | 6-10 | Cover/overview + 1 page per mechanism + comparison/result |

**Rule**: at least 1 page, at most 10. Fewer is better: one clear overview beats ten confusing pages.

### Step 4: describe each page in detail

This is not the prompt yet. First describe in plain language **what this page has to convey**:

```
Page 3: inside multi-head attention

This page must explain how Q, K and V are computed and how they interact.

Layout (left to right):
- Left: input x, one vector representation
- Centre top: three lines to three boxes (Linear_Q, Linear_K, Linear_V)
- The boxes produce the matrices Q, K and V
- Centre: dot product of Q and K → divide by √dk → softmax → attention weights
- Weights times V → output
- Right: several such heads in parallel, concatenated at the end

Key labels:
- Operation and dimensions next to each box (such as "Linear_Q: x→Q (d×dk)")
- Q×K^T shown as a matrix multiplication with small grids
- Softmax weights shown by colour depth (darker = more attention)
```

**Requirement**: be specific enough to say where each arrow starts and ends and what each box says. Write the labels in the output language already.

Also check each page's information density:
- Only a big title and a few modules means the page is too empty; add a small example, a zoomed-in detail, input/output dimensions or a key comparison
- If there is more than one page can hold legibly, split it; do not cram everything into one image
- A cover may be more conceptual; mechanism pages must first of all explain how it works

### Step 5: generate the images

Pick the image backend for the current environment. Write one prompt file per page, then generate from the structured prompt.

**Prompt structure**:
```
[Type] exploded process diagram
[Style] sketchnote
[Language] German (all visible text in German, no text in any other language)
[Topic] inside multi-head attention
[Visual structure]
- horizontal layout, 5 areas from left to right
- each area separated by a dashed frame
- key path connected by bold arrows

[Exact label text]
1. "Eingabe: x ∈ R^(n×d)"
2. "Q = xW_Q" ... (complete labels)
...

[Colour limits]
- background: bright off-white, no yellowed paper
- main colour: black hand-drawn lines
- accents: deep blue / coral red / olive green / soft yellow, used sparingly
- otherwise: keep a fresh hand-made poster feel, no dark retro tones

[Forbidden]
- no code blocks
- no photorealism
- no 3D rendering
- no extra pages the user has not confirmed
- no parchment, vignette, stains, heavy paper texture or sepia
- no large empty areas; the main diagram fills 75%-85% of the image
```

After generating, check the visible text of each image: right language, correct spelling, no garbled characters. Regenerate if not.

### Step 6: output

Write `[topic]-illustrated.md` in the output language:

```markdown
# [Paper title]: illustrated

## Paper details
- Paper: [link]
- Style: sketchnote
- Pages: 6

## Cover
![Cover](00-cover.png)
**In one sentence**: [what the paper does and why it matters]

## Page 1: method overview
![Method flow](01-method-overview.png)
**Explanation**: the complete flow from input to output. Watch step X, which is this paper's innovation.

## Page 2: core mechanism A, [name]
![Core mechanism A](02-mechanism-a.png)
**Explanation**: this mechanism solves problem XX. It works by ... The key design choice is ...

[repeat ...]

## Summary: 3 key points
1. [point 1]
2. [point 2]
3. [point 3]
```

---

## Quality standard

### A good figure
- One look shows what it is about
- Labels are precise and brief
- Arrows are clear, with an obvious "from here to there"
- Key parts stand out through colour or size
- It makes sense without the paper

### A bad figure
- Information piled up, everything squeezed in
- So much text that the picture is decoration
- Unclear flow, no idea where to look first
- Drawn but not explained: an architecture without its key points labelled
- Identical to the paper's Figure 1, in which case there was no point drawing it

---

## Reference files

- `references/base-prompt.md`: basic rules for structure, text and colour
- `references/styles/sketchnote.md`: warm research notes
- `references/styles/paper-figure.md`: paper framework figure

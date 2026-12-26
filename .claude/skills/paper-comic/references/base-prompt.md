# Method illustration: basic rules

## Image specification

- Portrait 2:3, unless the style or purpose calls for another format
- High resolution, all label text clearly legible
- Background colour as the style requires
- The user must have confirmed scope and count before you generate; never generate unconfirmed extra pages

## Composition

### Information hierarchy
1. **Title**: at the top, naming the page's topic briefly (such as "Method overview" or "Core mechanism: computing attention")
2. **Main part**: the visual explanation fills 75%-85% of the page
3. **Labels**: brief, precise text next to key nodes

### Visual flow
- One clear direction (left → right, top → bottom, or outward from the centre)
- Guide the reading order with arrows, lines and numbers
- No confusing layout that leaves the viewer wondering where to look

### Emphasis
- Mark the page's core innovation with the **accent colour** (bold border, fill, highlighted area)
- Keep secondary information in light tones so it does not compete

### Information density
- A mechanism figure cannot be a big title and a few isolated modules; it needs enough internal steps, zoomed-in details or small examples
- If more than about 25% of the image is empty, first add: short key-formula labels, input/output dimensions, matrix grids, token examples, before/after comparisons, attention heatmaps
- If one page cannot hold everything clearly, split it; do not sacrifice legibility
- A cover may be more conceptual; detail figures must first of all explain how it works

---

## Label text

### Content
- A name next to every box or node (such as "Embedding", "Self-Attention", "FFN")
- Key dimensions (such as "d=512", "12 heads")
- Important mathematical relations as short text (such as "Q×K^T", "÷√dk"), not full LaTeX formulas

### Position
- Right next to the object it labels
- Never covering key visual elements
- No overlapping labels

### Language
- All visible text in English or in German, as set by "Output language" in SKILL.md; never any other language
- Established technical terms stay as they are ("Transformer", "Attention", "Embedding")
- Explanatory text in the chosen language, with correct umlauts in German
- Keep it short: never use ten words where three will do

---

## Colour

### Limits
- Main colour plus accents, no more than 3 colours (the sketchnote style may use its own accent palette sparingly)
- No gradients, no oversaturated colours
- Colour distinguishes, it does not decorate
- sketchnote uses a bright off-white or cream background; no old paper, vignette, stains or sepia

### Meaning
- Dark / thick lines = core path, key structure
- Light / thin lines = supporting information, context
- Accent colour = the one point to remember from this page

---

## Every page has

- [ ] A title at the top
- [ ] A clear core visual that dominates the page (flow, structure or comparison)
- [ ] Labels on the key nodes
- [ ] Direction (arrows, numbers, lines)
- [ ] One single core emphasis (by colour or size)
- [ ] On mechanism pages, at least one zoomed-in detail, small example, dimension note or short key-formula label

## Every page avoids

- [ ] Code blocks
- [ ] Photorealistic rendering
- [ ] 3D effects
- [ ] Labels that run together into a paragraph (each stands alone and is short)
- [ ] Decorative elements unrelated to the content
- [ ] Large empty areas
- [ ] In sketchnote: parchment, yellowed archive or vintage diary looks
- [ ] Text in any language other than the chosen one

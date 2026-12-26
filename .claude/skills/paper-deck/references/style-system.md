# Style System

A Paper Deck style is not a colour swap but a complete set of directing rules: typography, density, realism, chart language, white space and page rhythm must all agree.

The prompt phrases below describe the look only. The slide text itself is in English or German, as set by "Output language" in SKILL.md.

## Presets

| Preset | Good for | Visual anchor |
|---|---|---|
| `journal-minimal` | Internal discussions, group meetings, defences, public academic talks | Nature/IEEE-inspired figure style, simple and clear, submission-grade colours |
| `business-research` | Business research, industry reports, investor and client briefings | Premium research briefing, structured titles, data evidence, business magazine feel |
| `warm-notes` | Courses, popular science, study notes, educational content | Warm notebook, bright paper, hand-drawn notes, soft highlights |
| `liquid-glass` | AI products, engineering systems, visual section pages, launch-style content | Apple-inspired clear glass, rich soft colours, translucent layers, refined light |

## Default Recommendation

- Group meeting, defence, public tech talk: `journal-minimal`
- Business research, industry trends, investors or clients: `business-research`
- Tutorials, popular science, study notes: `warm-notes`
- AI products, engineering systems, visual section pages: `liquid-glass`

## Preset Details

### journal-minimal

Goal: simple but not bare, a cross between Nature/IEEE figures and a formal academic talk. Works for internal discussion as well as for a defence or public talk.

- Background: white / near-white / very light cool gray, with subtle panel separation only when needed
- Color: black, cool gray, one clear scientific accent (Nature blue, teal, muted red, or IEEE blue)
- Typography: clean sans-serif, compact labels, figure-caption discipline
- Visuals: publication-style method figure, pipeline, matrix blocks, equation callouts, small data inset, real paper figure crop when useful
- Layout: dense enough to feel useful; main diagram should occupy 65-80% of the slide, not float in excessive whitespace
- Feel: submission-quality clarity, credible, direct, no decoration for decoration's sake
- Avoid: cartoon, heavy texture, fake 3D, glossy SaaS illustration, decorative stickers, giant empty hero whitespace
- Text density: medium; title + 3-8 short labels

Prompt phrase:

```text
Nature / IEEE-inspired minimal academic presentation slide, publication-quality scientific figure aesthetic, clean white or light gray background, precise method diagram, clear restrained scientific color palette, compact readable labels, credible paper submission visual style
```

### business-research

Goal: ready for business research briefings, with strong structure, data evidence and a premium editorial feel.

- Background: white / pale gray / subtle grid
- Color: charcoal + navy/teal/gold single accent, occasional full-bleed editorial photo if needed
- Typography: executive briefing, compact but clean; large section titles and small source notes
- Visuals: 2x2, timeline, evidence wall, market map, metric callout, before/after, strategic thesis
- Feel: premium consulting research + serious magazine feature
- Avoid: colorful startup gradients, decorative blobs, fake dashboards, random business stock photos
- Text density: medium

Prompt phrase:

```text
premium business research presentation slide, structured evidence layout, consulting-grade clarity, restrained color, elegant editorial data visualization, credible strategic briefing aesthetic
```

### warm-notes

Goal: approachable and hand-made, but not childish.

- Background: warm cream paper, clean and bright
- Color: ink black + soft blue/coral/olive/yellow
- Typography: clear handwritten-style labels, readable
- Visuals: sketchnote, flow, analogy, small helpful icons
- Avoid: old parchment, dirty texture, childish cartoon
- Text density: medium

Prompt phrase:

```text
warm research notebook slide, clean cream paper, hand-drawn but precise, soft highlighter colors, readable handwritten-style labels, thoughtful educational design, polished human study notes
```

### liquid-glass

Goal: replace the usual tech look with a more distinctive glass material. Draw on Apple's Liquid Glass and translucent materials: not fully transparent, not cheap cyber, but glass layouts with refraction, soft colour and depth.

- Background: soft luminous gradient field or deep blurred color field; no flat empty black screen
- Color: richer but controlled palette: icy blue, violet, cyan, soft magenta, pearl white, translucent charcoal
- Typography: Apple-like clean sans-serif, large calm title, minimal body
- Visuals: frosted glass panels, translucent cards, subtle refraction, soft highlights, layered depth, precise figure fragments under glass
- Layout: 2-4 meaningful glass layers; avoid one giant empty glass rectangle
- Feel: premium Apple keynote material study, colorful but elegant, tactile, high-end visual chapter page
- Avoid: cheap neon cyberpunk, excessive glow, random 3D objects, plastic buttons, SaaS dashboard pile, fake robot cliches, unreadable low contrast
- Text density: low-medium; best for cover, section divider, conceptual overview, not dense method proof

Prompt phrase:

```text
Apple-inspired liquid glass presentation slide, premium translucent frosted glass material, soft colorful refraction, layered depth, pearl white and icy blue violet highlights, clean Apple keynote typography, elegant high-end visual design, not cyberpunk
```

## Consistency Rules

- One preset per deck.
- 1-2 accent colours per preset (`liquid-glass` and `warm-notes` may use the palette listed for them).
- The cover may have more impact; mechanism pages must be clearer.
- `journal-minimal` aims for the clarity of a paper figure, not for flash.
- `liquid-glass` aims for real glass and refined colour, not a tech template.
- If the user supplies a reference image, extract its reusable design language; do not copy the work itself.

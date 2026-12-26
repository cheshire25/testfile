# Source Visuals

Real material makes a deck look far less like AI. If the user provides a PDF, paper figures, screenshots, an old PPT, product screens or experiment results, first plan whether they can be used directly instead of generating everything from scratch.

## Initial Question

Ask clearly at the confirmation stage, in the output language:

```text
May I crop real figures from the PDF, or use screenshots or images you provide? If so, the outline will say which page uses which material, and whether it is embedded as is, cropped, rearranged, or used as a reference for redrawing.
```

## Priority

Prefer:

1. Original paper figures: method, architecture, flow, main results.
2. Experiment curves and tables: key benchmarks, ablations, comparisons.
3. The user's real screenshots: product screens, code, dashboards, experiment logs.
4. Screenshots from the code repository: README images, model structure, run results.

Avoid:

- Images with low resolution, heavy compression or blurred text.
- Large dense tables that do not make a main point.
- Screenshots with sensitive information, unless the user explicitly allows it and it is redacted first.

## Labels in Other Languages

Never alter the text inside a real figure. If its labels are neither English nor German, add callouts or a caption in the output language, or redraw it as a `figure-remix` with translated labels and credit the source.

## Placement Patterns

| Pattern | Use |
|---|---|
| `hero-crop` | Cover or section page, with a zoomed-in real image as visual anchor |
| `figure-remix` | Keep the core structure of the real figure, add explanations and zoomed-in details |
| `evidence-panel` | Conclusion on the left, real table or curve on the right |
| `zoom-inset` | Original image + zoom box on the key area |
| `glass-mounted` | In the `liquid-glass` style, a real screenshot on a glass panel |
| `paper-strip` | A row of small real crops forming a wall of evidence |

## Outline Requirement

Every page with real material must say so in the outline:

```markdown
- Source visual: Figure 2 from PDF page 5, crop center architecture, place as 70% width main panel, add three callouts
```

## Prompt Requirement

Each page prompt must state:

- Which source file or figure number is used.
- That the real content is preserved, with no invented numbers, labels or UI.
- That only cropping, frames, glass panels, side notes, zooms and background matching are applied.

## When To Ask User For Files

If the PDF has no good enough figure but the page needs a real screenshot, tell the user directly:

```text
Page 6 would work best with a real product or experiment screenshot, which is more credible than a generated image. Can you provide one? If not, I'll make it an abstract mechanism diagram.
```

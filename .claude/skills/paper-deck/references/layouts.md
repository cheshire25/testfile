# Layouts

These are not fixed templates but composition roles for generating each page. Choose the role first, then write the prompt.

## Slide Roles

| Role | Purpose | Composition |
|---|---|---|
| `cover` | Cover; topic and mood at a glance | Large title + visual anchor + a little metadata |
| `problem` | Why this problem matters | Problem on the left, real scene or evidence on the right |
| `context` | Background and existing methods | Timeline / method map / hierarchy |
| `method-overview` | Overview of the method | Input → core modules → output |
| `mechanism-detail` | One core mechanism taken apart | Zoomed-in detail, numbered steps, short labels |
| `comparison` | Old vs new method, or ablation | Side by side, differences highlighted |
| `evidence` | Experimental or data evidence | Big number + small chart + explanatory labels |
| `paper-figure-remix` | Redrawn paper figure | Keep the facts, reorganise the visual hierarchy |
| `code-link` | How method and code correspond | Diagram of files, functions and flow |
| `takeaway` | Conclusion and next steps | 1 concluding sentence + 3 points |

## Rhythm

Suggested for 8-12 pages:

```text
cover → problem → context → method-overview → mechanism-detail → mechanism-detail → evidence → comparison → limitation → takeaway
```

Suggested for 12-18 pages:

```text
cover
problem / context
method-overview
3-5 pages mechanism-detail
2-4 pages evidence / comparison
limitation
takeaway / discussion
```

## Composition Rules

- Cover: little text, strong main visual.
- Method overview: the central figure must fill 65%-80% of the page.
- Mechanism detail: one mechanism per page; do not cram the whole paper into one.
- Evidence: big numbers, short explanations, no dense tables.
- Comparison: symmetrical left and right, with obvious differences.
- Takeaway: introduce no new concepts.
- Not too much white space. It serves hierarchy and breathing room; the page must not look unfinished.
- If the user allows real material, plan clear placements for paper figures, tables, curves and PDF crops first.

## Text Limits

| Page type | Text inside the image |
|---|---|
| cover | Title 1 line, subtitle 1 line, metadata 1 line |
| method-overview | 5-9 short labels |
| mechanism-detail | 6-12 short labels |
| evidence | 1 big number + 2-4 short explanations |
| takeaway | 1 main conclusion + 3 short points |

If there is more text than this, split the page or use an editable text layer; do not force the image model to write long passages.

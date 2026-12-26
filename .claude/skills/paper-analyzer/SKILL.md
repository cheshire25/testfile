---
name: paper-analyzer
description: |
  Turns an academic paper into an in-depth, shareable HTML article in English or German. Six-round workflow with code repository search, formula rendering and Mermaid diagrams, in three writing styles (storytelling, academic, concise). Use when the user wants a paper explained, analysed or written up ("analyse this paper", "Paper erklären", "Paper analysieren", "Artikel aus Paper").
---

# Paper Analyzer: in-depth paper analysis

**Your one task: produce an in-depth HTML article that leaves the reader thinking "this is clearer than reading the paper myself".**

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

## Quick start

```
/paper-analyzer https://arxiv.org/abs/2605.07363
/paper-analyzer /path/to/paper.pdf --language German
/paper-analyzer  (paste text)
```

---

## Mandatory workflow (run every round, skip none)

### Round 1: get the full paper

| Input | Action |
|------|------|
| arXiv URL | Read **both** arxiv.org/abs/ (abstract) and arxiv.org/html/ (full HTML text) |
| PDF path | Read the full text with the PDF reader, in several passes until you have all of it |
| Text | Use all of it |

**Self-check**: do you have the complete content? If not, try another way before going on.

### Round 2: look for open-source code

1. Extract the repository link from the paper (usually in a footnote or at the end of the introduction).
2. If there is none, search GitHub by paper title and author names.
3. Clone it: `git clone --depth 1 <url> /tmp/paper_code`
4. Read the README, then the core source files, then the config files.

**Branch on the state of the code**:

| State | Action | In the article |
|------|------|---------|
| Released | Read the core files, find at least 2 matches between method and source | Show code excerpts (up to 30 lines) labelled `file path:line` |
| Announced | Check the README and release notes | State the status and link the repository |
| No code | Search for alternative implementations or related projects | Say that the paper provides no public code |

### Round 3: deep analysis (internal, do not show the process)

1. Core innovation: what does this paper do that nobody did before? (1-3 items, one sentence each)
2. Method: input → processing → output → why it is better (draw this line clearly for each innovation)
3. Key experiments: which result is most convincing, and why?
4. Weaknesses: those the authors state, plus your own judgement
5. Code mapping: which file or function implements each component?

### Round 4: ask the user

Always ask for the writing style, and for the language (English or German) if the rule above does not settle it. If the user does not answer, use academic.

### Round 5: write the HTML

Follow the requirements of the chosen style and output complete HTML using the template below.

### Round 6: self-review

Go through the checklist item by item and revise until everything passes.

---

## Requirements for the three styles

Lengths are in words of the output language.

### storytelling: like a widely shared blog post

**Hard requirements**:
- At least 2,000 words and 15 paragraphs
- At least 3 references to the paper's own text
- At least 2 vivid analogies or metaphors
- 1 memorable closing line

**Structure (in this order, nothing missing)**:

```
1. Hook (2-3 paragraphs)
   - a counterintuitive question, a relatable scene, or a fact that makes people say "wait, what?"
   - no technology yet; make the reader curious first

2. "Why is it like this?" (3-4 paragraphs)
   - the logic of existing methods and where they hit a wall
   - explained with a simple example
   - the reader should feel that a new method really is needed

3. Core insight (1-2 paragraphs)
   - the paper's single most important finding
   - stated in one sentence, reinforced by one analogy

4. The method (5-8 paragraphs, the heart of the article)
   - step by step: how it works, why it was designed so, how it differs from the old way
   - one analogy per step
   - at least 3 references to the paper's own text (formulas, algorithm descriptions)
   - a table comparing old and new

5. Results (3-4 paragraphs)
   - the most important results and what they mean
   - do not just report numbers, explain them
   - key comparisons in a table

6. The bigger picture (2-3 paragraphs)
   - what this means for the field
   - more than one angle: technical, commercial, methodological

7. Limitations (1-2 paragraphs)
   - those the authors state, plus your judgement

8. Wrap-up (1 paragraph)
   - return to the opening scene or question and close the loop
   - the reader leaves feeling "now I get it"

9. Closing line
   - one sentence people will remember and repeat
```

**Writing**:
- Talk to the reader directly ("Have you ever wondered...", "Guess what happens next"); in German use "du" unless the user prefers "Sie"
- Short paragraphs, at most 4 sentences each
- Explain every technical term in plain words the moment it appears
- Turn numbers into something tangible ("about as heavy as a full suitcase", not just "20 kg")

### academic: in depth, and clearer than the paper

**Hard requirements**:
- At least 2,600 words (always longer than storytelling) and 20 paragraphs
- At least 5 formulas from the paper, rendered with KaTeX
- At least 3 references to the paper's figures or tables, with their numbers
- At least 2 tables of experimental data
- At least 2 code excerpts, if code exists
- At least 2 limitations

If the paper does not contain that much (few formulas or figures, for example), use what it has and say so. Never invent material to reach a count.

**Structure**:

```
1. Paper details: title · authors · link · code status

2. Summary in one sentence (up to 60 words)

3. Background and motivation (4-5 paragraphs)
   - the problem this field is solving
   - existing methods and their limits (by timeline or by approach)
   - where this paper starts from

4. Preliminaries (2-3 paragraphs, if needed)
   - concepts needed to follow the paper
   - short introduction to the methods it builds on

5. The method (8-10 paragraphs, the heart of the article)
   - one section per innovation
   - each covers: (1) the problem (2) how it works, with formulas (3) why it works (4) how it differs from existing methods
   - formulas in $$...$$, rendered with KaTeX
   - cite the paper's figure and table numbers
   - weave in source code analysis where code exists

6. Experiments (4-6 paragraphs)
   - overview of the setup
   - main results (tables plus real interpretation)
   - comparison along different dimensions
   - what the ablations show
   - interpret the data, do not just report it

7. Discussion (2-3 paragraphs)
   - where the method applies and where it stops
   - open problems
   - implications for future work

8. Limitations (2-3 paragraphs)
   - at least 1 stated by the authors
   - at least 1 from your own judgement

9. Conclusion (1-2 paragraphs)
   - the contribution in condensed form
   - outlook
```

**Writing**:
- Rigorous but not stiff; it should read more easily than the paper
- Follow every formula with one plain sentence saying what it means
- Cite figure, table and section numbers
- Interpret tables, do not just paste them
- Explain each mathematical symbol when it first appears

### concise: the fastest way to the core

**Concise does not mean careless. It means very dense, with nothing essential missing.**

**Hard requirements**:
- At least 800 words
- Must contain: summary box, table, visual diagram, closing line
- **At least 1 Mermaid diagram** (architecture or comparison)

**Structure**:

```
1. Lead diagram (Mermaid): the one picture of the core architecture or comparison
   - flowchart, graph or timeline

2. Summary box
   - 5 lines at most
   - what it does / how / how well / where it applies

3. Key innovations (3-5, numbered)
   - 2-4 sentences each
   - what is new → how it is done → why it matters

4. Core data table
   - 5 rows at most
   - highlight the comparison with the baseline

5. Closing line
```

**Mermaid example** (put node text in double quotes so brackets and umlauts are safe; break lines with `<br/>`):
```mermaid
flowchart TB
    subgraph DSA["DSA: 64 heads scan all L tokens"]
        Q1["Query"] --> H1["Head 1..64"]
        H1 --> TK1["Score: O(64L)"]
    end
    subgraph MISA["MISA: route to h=8 heads"]
        Q2["Query"] --> RTR["Router: O(64M)"]
        RTR -->|top-8| H2["8 active heads"]
        H2 --> TK2["Score: O(8L)"]
    end
    DSA -->|8x fewer heads| MISA
```

---

## HTML output template

Use this template so that KaTeX formulas and Mermaid diagrams work. Set `lang` to `en` or `de` to match the output language, and translate the title suffix ("In-depth analysis" / "Ausführliche Analyse").

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Paper title: In-depth analysis</title>
<style>
:root{--text:#1a1a1a;--bg:#fafaf8;--accent:#2563eb;--muted:#6b7280;--border:#e5e7eb;--code-bg:#f3f4f6}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;color:var(--text);background:var(--bg);line-height:1.85;padding:2.5rem 1.5rem;max-width:720px;margin:0 auto;font-size:17px}
h1{font-size:2rem;margin:0 0 .3rem;line-height:1.3}
h2{font-size:1.35rem;margin:2.8rem 0 .8rem;color:var(--accent);padding-bottom:.4rem;border-bottom:1px solid var(--border)}
h3{font-size:1.1rem;margin:1.5rem 0 .5rem;color:#333}
.meta{color:var(--muted);font-size:.9rem;margin-bottom:2.5rem;line-height:1.8}
.meta a{color:var(--accent);text-decoration:none}
blockquote{border-left:3px solid var(--accent);padding:.6rem 1.2rem;margin:1.5rem 0;background:#f0f4ff;border-radius:0 8px 8px 0}
pre{background:var(--code-bg);padding:1rem 1.2rem;border-radius:8px;overflow-x:auto;font-size:.85rem;line-height:1.5;margin:1.5rem 0;border:1px solid var(--border)}
code{font-family:"SF Mono","Fira Code",monospace;font-size:.9em}
p{margin:1rem 0}
strong{color:#111}
table{width:100%;border-collapse:collapse;margin:1.5rem 0;font-size:.93rem}
td,th{border:1px solid var(--border);padding:.6rem .9rem;text-align:left}
th{background:#f9fafb;font-weight:600}
.summary-box{background:linear-gradient(135deg,#f0f4ff,#faf5ff);padding:1.5rem;border-radius:12px;margin:1.5rem 0}
.summary-box h3{margin:0 0 .5rem;color:var(--accent)}
.golden{font-size:1.25rem;font-weight:600;color:var(--accent);text-align:center;padding:2rem 1rem;border-top:2px solid var(--accent);border-bottom:2px solid var(--accent);margin:2.5rem 0;line-height:1.5}
svg foreignObject{line-height:normal}
@media(max-width:600px){body{font-size:16px;padding:1.2rem 1rem}h1{font-size:1.5rem}}
</style>
<!-- KaTeX -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body,{delimiters:[{left:'$$',right:'$$',display:true},{left:'$',right:'$',display:false}]})"></script>
<!-- Mermaid -->
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true,theme:'default',securityLevel:'loose'});</script>
</head>
<body>
<!-- content -->
</body>
</html>
```

**Write formulas as `$$...$$` or `$...$`; KaTeX renders them automatically.**
- Correct: `$H^I$`, `$H^{I}$`, `$\mathbf{q}_{t,j}^I$`
- Wrong: `$H^\I$` (`\I` is undefined), or `$H^I$` inside a `<pre>` tag

**Wrap Mermaid diagrams in `<pre class="mermaid">...</pre>`, with node text in double quotes.**

If the article must work without internet access or in a viewer that blocks external scripts, render the diagram beforehand and embed the finished SVG instead. Keep the `svg foreignObject` rule from the template; without it the page's line height cuts off label text.

---

## Self-review checklist (Round 6)

### All styles
- [ ] Everything in English or in German, with no text left in another language, and `lang` set to match?
- [ ] Length reached? (storytelling 2,000 / academic 2,600 / concise 800 words)
- [ ] At least 3 references to the paper's own text?
- [ ] Every core innovation explained in depth in its own right?
- [ ] At least 1 experimental result interpreted in depth?
- [ ] Code status mentioned?
- [ ] If code exists: at least 2 excerpts with file paths?
- [ ] At least 2 limitations, at least 1 of them stated by the authors?
- [ ] HTML complete and opens in a browser?
- [ ] No AI clichés ("delve into", "crucial", "it is worth noting" / "eintauchen in", "von entscheidender Bedeutung", "es ist wichtig zu beachten")?

### storytelling only
- [ ] Opens with a hook?
- [ ] At least 2 analogies or metaphors?
- [ ] Speaks to the reader directly?
- [ ] Wrap-up closes the loop?
- [ ] Closing line?

### academic only
- [ ] Meets the longer academic word count?
- [ ] At least 5 formulas, rendered with KaTeX?
- [ ] At least 3 numbered figure or table references?
- [ ] At least 2 tables of experimental data?
- [ ] At least 8 paragraphs on the method?

### concise only
- [ ] Mermaid diagram?
- [ ] Summary box?
- [ ] Comparison table?
- [ ] Closing line?

---

## Reference files

- `styles/storytelling.md`: more on the storytelling style
- `styles/academic.md`: more on the academic style
- `styles/concise.md`: more on the concise style
- `styles/with-formulas.md`: explaining formulas
- `styles/with-code.md`: analysing code
- `scripts/generate_html.py`: helper that builds the HTML (`--lang en` or `--lang de`)

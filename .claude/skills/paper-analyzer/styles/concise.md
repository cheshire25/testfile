# concise

Direct and focused; quick to read.

Output is in English or German only (see "Output language" in SKILL.md).

## Characteristics

- Go straight to the core, skip the build-up
- One point per paragraph, no digressions
- Raise information density with tables and lists
- For readers who already know the field

## Language

- Short sentences, no nested clauses
- State the conclusion first, then the evidence
- Signposts such as "the core is", "what matters is" / "der Kern ist", "entscheidend ist"
- No metaphors, no stories

## Structure

- One-sentence summary → core innovation → key results → limitations
- Plenty of comparison tables
- 2-3 paragraphs per section

## Sample opening

```
**Core innovation**: Engram adds an O(1) lookup mechanism to the Transformer
and so separates static knowledge from computation.

**Key design choices**:
- N-gram hash retrieval: multi-head hashing into an embedding table
- Context gating: the hidden state decides whether to use the memory
- Deterministic indices: allow prefetching, inference overhead below 3%

**Main results**: MMLU +3.4 and BBH +5.0 at equal parameter count
```

## Use for

Quick orientation, paper overviews, technical research

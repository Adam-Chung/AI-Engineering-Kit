# Detailed Knowledge File Template

Use this as a shape, not a mandatory form. Omit optional blocks that add no
explanatory value.

```markdown
---
tags: [<category>, <technology>, interview]
updated: YYYY-MM-DD
---

# <Technology or Problem Family>

> Optional one-line statement describing this file's scope.

## <Knowledge Point>

#technology #concept #interview/core

> **重點：** Use one or two sentences to state the section's core meaning,
> decision, or relationship without merely repeating the heading.

Then explain the relevant
purpose, mechanism, flow, decision criteria, trade-offs, limitations, and
failure modes. Use paragraphs and bullets according to the relationship between
ideas; no fixed bullet count applies.

When the source is an interview question, begin with its direct, plain-language
answer and keep every distinct source point explicit. Add broader terminology
and exceptions afterward; do not replace the original answer with abstractions
that only imply it.

```markdown
**面試快速回答**

Answer the original question directly in a short paragraph.
```

### <Mechanism or Subtopic>

> **重點：** Summarize what this mechanism does and why it matters in one or
> two sentences.

Explain how the concept works. Add a minimal example, comparison table, code,
Mermaid diagram, or image when it makes the knowledge materially easier to
understand.

**易錯點**

- Add consequential misunderstandings, operational traps, or misleading
  simplifications.

When a useful interview rule is intentionally simplified, retain it and place
the correction immediately after it:

```markdown
**面試常見說法**

State the useful simplified rule.

**更精確的說明**

Explain its boundary or exception in plain Traditional Chinese.
```

**關聯**

- [[File#Related heading]]

## References

- [Official source](https://example.com)
```

## Required Elements

Each knowledge point needs:

1. a descriptive heading;
2. 2–5 useful inline tags;
3. a one- or two-sentence `> **重點：**` summary directly below the heading
   and any tag line;
4. a clear definition or conclusion; and
5. enough explanation to understand how and when the concept applies.

For source-derived interview notes, also require direct traceability from every
source question or identifier to an explicit answer.

`易錯點`, `關聯`, code, tables, diagrams, references, and status markers are
conditional. Add them only when they improve accuracy or retrieval.

## Depth and Structure Rules

- For related concepts, complete one explanation before starting the next:
  definition -> operation -> implementation/example -> applicable situations ->
  costs/limitations. Use the same meaningful dimensions and order for each.
- Put the comparison and selection guidance after those explanations. Keep
  shared caveats together and product-specific caveats beside the relevant
  concept. A short concept can use a labeled paragraph instead of another heading.

- Use one H1 for the file topic, H2 for major knowledge points, H3 for mechanisms
  or subtopics, and H4 only when necessary. Do not skip heading levels.
- Add a `重點` summary below every H2/H3 heading and any tag line. It should
  explain the key concept or judgment, not restate the title.
- Explain specialized terms and named solutions on first meaningful use; do not
  leave them as unexplained keyword lists.
- Keep derivations, examples, and case context when they clarify the mechanism
  or a decision, but remove conversation residue and unrelated history.
- Prefer Mermaid for flows, sequences, states, and relationships; use tables for
  exact comparisons and images for visual structures that prose cannot explain
  efficiently.
- Split a page when size or mixed subject boundaries make navigation difficult,
  not merely because the note is detailed.
- Notion content may be migrated into this vault. Merge it into the appropriate
  section rather than creating a separate `深入閱讀` area by default.
- Mark unverified reasoning inline with #status/hypothesis and one sentence
  explaining the uncertainty.

## Readability and study priority

- Use the shortened Optimistic Lock / Pessimistic Lock section in `Backend/Database.md` as the example. Start with a plain explanation and a familiar problem. Use one concrete example to show how each approach works, then compare when to use them.
- Write ordinary prose in natural Traditional Chinese. Explain essential English terms with their Chinese equivalents on first use. Combine repeated explanations, retain useful examples and code, and use a short, easy English summary where helpful. Put optional implementation details and exceptions in collapsed Obsidian callouts. Preserve source coverage and heading links.
- Under each main knowledge section's (H2) summary, add `> **學習優先度** ⭐` with one to five stars. Nested sections inherit the rating. Skip references, source indexes, and navigation-only sections.
- Rate for the user's current work and interview preparation. For the current Java/Spring Boot backend focus, use 5 for learn now, 4 for learn next, 3 for understand the basics, 2 for consult when needed, and 1 for optional extension. Reassess when the learning focus changes.
- Resume readability edits with five-star sections, followed by four-star sections. Check whether a reader can explain the problem, how the solution works, and when to use it after reading the main text.

## Tag Example

```markdown
## HashMap

#java #collections #hashmap #interview/core
```

Use consistent lowercase tags. Do not tag every noun.

## Precise Link Example

```markdown
**關聯**

- [[Java#Red-Black Tree]] — HashMap bucket treeification uses this structure.
```

Tags group related knowledge; heading links explain a specific relationship.

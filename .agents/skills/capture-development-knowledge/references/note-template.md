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

- Under each main knowledge section's (H2) summary, add `> **學習優先度** ⭐` with one to five stars. Nested sections inherit the rating. Skip references, source indexes, and navigation-only sections.
- Rate for the user's current work and interview preparation. For the current Java/Spring Boot backend focus, use 5 for learn now, 4 for learn next, 3 for understand the basics, 2 for consult when needed, and 1 for optional extension. Reassess when the learning focus changes.

### Rewrite sequence

1. Before editing, read the whole section, its examples, and any source answers it covers. Identify the question the section answers, the reasoning the reader needs, and the details that can wait. Use the shortened Optimistic Lock / Pessimistic Lock section in `Backend/Database.md` as the reference for pacing and depth.
2. Lead with a one- or two-sentence Chinese summary. Tell the reader what problem the concept solves or what decision it helps make. In the body, introduce a familiar situation such as an API call, order, or inventory change when it makes the problem easier to see. Use a direct definition for simple topics that need no example.
3. Explain the mechanism in order. For a flow, name who acts, what changes, and what happens when an operation fails. When comparing approaches, keep each explanation together and reuse the same example where it fits. For example, show two orders competing for the last item, then show the losing request failing the version check with optimistic locking and waiting with pessimistic locking. Explain both before summarizing when to choose each.
4. Close the main explanation with the practical decision or failure case that matters. Use a small table for comparisons that need more than one dimension. Keep rules that can change the reader's choice or affect correctness in the main text. Place optional implementation details, internal algorithms, and version-specific exceptions in a collapsed Obsidian callout or link to an existing explanation.

For branching flows, distinguish what happens from what each participant can observe. Introduce unfamiliar terms at the step where they matter. In the CORS example, a browser may send a request and the API may process it even when the page cannot read the response. Explain both the direct and preflight paths. Check diagram actors, arrows, branch conditions and outcomes against the prose: the browser sends the preflight on behalf of page JavaScript. Use the same concrete example throughout when it helps.

### Language, length, and preservation

- Use natural Traditional Chinese for ordinary prose. On first meaningful use, give each essential term in English and Chinese and explain in plain words what it does. Keep API names, code identifiers, and commands intact. Put a short English summary in simple words where it helps review. The Chinese explanation must stand on its own.
- Explain the concrete action or rule before naming it when the term is unfamiliar. Show what receives what, under which condition, and with what observable result. A bilingual label or a second unexplained term does not count as a definition. For example, show the backend assigning PAID to the first placeholder in a query, then call this Parameter Binding. Use the same example for nearby terms and check that each term can be understood from the local explanation.
- Remove repeated definitions and conclusions. Use one example for the main mechanism unless another example explains a different behavior. Keep the cause, observable result, and practical decision even when shortening. Use the locking sample as a guide to depth, with no fixed length or reduction target.
- Preserve existing heading targets, star ratings, source IDs and answer coverage, and useful examples and code. If two passages overlap, merge their distinct points or link to the fuller explanation. Check the surrounding section and source before dropping an apparent repetition or changing a technical claim.

### Order, verification, and handoff

- Work through five-star sections first, then four-star sections. Within a batch, read prerequisites before dependent topics and group closely related sections. Use lower-star material when a high-priority explanation would otherwise lack a prerequisite. Continue with lower-priority sections according to the requested scope.
- For each rewritten section, check whether a reader can explain what problem it solves, how it works, when to choose it, and what happens in the main failure case. In a comparison, check that both approaches are understandable before the table. Verify that useful source answers, heading links, and code examples still work in context. A clear existing section can pass review without a rewrite.
- A request to review all notes covers the entire body of every in-scope section, including nested sections, tables, examples and diagrams. Track sections read and sections changed separately. A terminology scan can locate candidates but does not count as a section read. Report any remaining unread sections explicitly.
- For an ongoing multi-batch rewrite, record the reviewed section links, sections rewritten, unresolved technical questions, and the next section or batch in the existing task status or handoff. The locking section is the approved writing sample. A star rating marks priority and does not record rewrite completion.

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

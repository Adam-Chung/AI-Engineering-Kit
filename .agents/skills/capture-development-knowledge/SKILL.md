---
name: capture-development-knowledge
description: "Write or consolidate reusable engineering notes in engineering-knowledge, or execute the explicit Map調整 workflow. Use for requested knowledge recording/organization; if recording was not requested, ask before writing."
---

# Capture Development Knowledge

## Scope and authorization

- Resolve engineering-knowledge/ beside ai-engineering-kit/ at runtime; never hardcode a user directory.
- Write only when knowledge recording/organization is requested; ask before unsolicited recording. Markdown holds detail; Maps holds summaries/navigation, not duplicate full notes.
- Follow shared/AI_COLLABORATION.md Canvas protection. The exact request `Map調整` authorizes formatting existing Maps/*.canvas only, not content, links, staging or commits. Only for that mode, read [Map adjustment](references/map-adjustment.md) and the target Maps/README.md. Exclude Canvas from ordinary Markdown work.

## Workflow

1. Extract durable principles, distinctions, decision conditions and pitfalls. Generalize incidental project identifiers; do not copy a conversation.
2. Read [Category taxonomy](references/category-taxonomy.md), choose one of its five categories and search existing headings/tags/keywords before adding content.
3. Verify against official docs, specifications, source or tests. GPT output is not established fact. Bound experiential claims; mark uncertainty with #status/hypothesis and a short reason.
4. Follow [Note template](references/note-template.md). Update the smallest cohesive topic: one stable technology/problem family per file, one concept per section. Avoid tiny concept files, empty folders, placeholders, MOCs and forced reciprocal links.
5. Verify source coverage, term definitions, conditional examples, heading links and deduplication. Report changed files/sections.

## Content quality

- Answer the original question directly, then explain relevant definitions, mechanisms, purpose, conditions, trade-offs and limits. Do not force every dimension onto every point or expand into unrelated material.
- Preserve distinct causes, conditions, solutions and useful examples. Remove incident chronology, repetition, low-value details and false claims. When merging equivalent questions, retain original questions/source IDs in a coverage index with explicit answers.
- If a useful interview rule is simplified, preserve its direct answer and label the common version and precise correction. Do not replace it with terminology that only implies the answer.
- Write notes primarily in Traditional Chinese. Introduce important terms as English plus a Chinese equivalent and immediately explain them; keep APIs, identifiers, commands, keys and code exact. Explain essential terms where the reader first needs them. A translation alone is insufficient.
- Add a minimal concrete example when field order, timing, state or request flow matters. Use tables, code, Mermaid or images only when they improve comprehension.
- Treat Notion as input. Requested migration preserves useful derivations while removing conversation residue, duplication and unsupported claims.

## Concept grouping and comparisons

- Keep each concept's definition, mechanism, implementation/example, uses and limits together; do not alternate concepts across disconnected bullets.
- Explain concepts before comparing them. Use parallel meaningful dimensions and ordering, then consolidate differences, selection criteria and shared caveats. Tables summarize rather than replace explanations.
- Separate general rules from product-specific behavior. Keep implementation-specific caveats beside the relevant concept or link to a dedicated section.
- For a full readability review, read every in-scope section, including its prose, tables, examples and diagrams. Rewrite unclear single topics as well as fragmented comparisons; preserve clear explanations, heading targets and source coverage.

- For readability edits and 1–5 star ratings, follow [Readability and study priority](references/note-template.md#readability-and-study-priority).

## Format and links

- Use H1 for the file, H2 for concepts, H3 for mechanisms and H4 only when necessary; do not skip levels.
- Under every H2/H3 and any tag line, place one or two sentences beginning `> **重點：**` that explain the core meaning rather than repeat the title.
- Add 2–5 useful inline Obsidian tags below relevant headings: technology, domain, #interview/core or #interview/follow-up. Do not wrap tags in backticks.
- Link to real file headings, e.g. [[Java#HashMap]]. Add relationship blocks only when useful; do not alter protected Canvas to add a link.
- Usually collect references at file end, prioritizing official specs/source/framework docs, then clearly bounded experience.
- Handle CODEX inline requests through shared rules without duplicating their authorization/cleanup instructions.

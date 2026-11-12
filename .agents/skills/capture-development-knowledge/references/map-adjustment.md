# Map Adjustment

Follow Canvas authorization boundaries in shared/AI_COLLABORATION.md. This workflow does not authorize commits.

### `Map調整` Mode

When the user says `Map調整`, perform all three parts below and keep their
outputs distinct:

1. **Organize every Canvas diagram.** Read the target repository's
   `Maps/README.md`, enumerate every existing `Maps/*.canvas` file, and apply
   its diagram-organization rules to all of them. This phrase authorizes those
   formatting changes for the current task. Preserve card text, links, card
   positions, connection endpoints, and uncertain relationships unless the
   README's organization rules explicitly require a corresponding formatting
   change. Validate the serialized Canvas structure and links after editing.
2. **Recommend note links without editing them.** Compare the map text with the
   current Markdown notes and propose precise links to matching headings, but
   do not add those links to the Canvas. Follow the link syntax and placement
   already used in the current map. Prefer turning the existing explanatory
   wording into a link, for example
   `[併發事務問題](<Database#Transaction Isolation（交易隔離）>)`.
   Never put a link directly on an L1 title. When an L1 card needs a link, put
   `[🔍](<Observability#Metrics（指標）、Logs（日誌）與 Traces（追蹤）>)`
   in its body; use the same search-icon form when no natural existing phrase
   is suitable.
3. **Review content and architecture without editing them.** Report suggested
   additions, deletions, corrections, deduplication, and structural changes,
   but do not apply any of those content or architecture suggestions to the
   Canvas.

In the completion report, separate the Canvas formatting changes that were
actually applied from the link and content/architecture suggestions that were
not applied. Stop and ask when a level, relationship, or README rule cannot be
determined without reconnecting or reinterpreting the diagram.

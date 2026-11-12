# Instruction History

Historical collaboration-rule changes. This is maintenance history, not session preload.

## Change Log

Record material changes to this file: what changed, and why. Do not log routine typo or formatting fixes.

| Date | Change | Reason |
|---|---|---|
| 2026-07-28 | Added this Change Log section and the self-logging rule above | Track how canonical collaboration rules evolve over time; the file had no history mechanism, unlike `DECISIONS.md` for product state |
| 2026-07-29 | Added `shared/rules/CONTEXT_MANAGEMENT.md` | Existing context-handling practices (selective loading, `docs/agent/` state, Git as authoritative source, memory) were scattered across `CLAUDE.md` and `DYNAMIC_WORKFLOW.md` with no consolidated rule; formalized as its own document |
| 2026-07-30 | Required English Git commit messages and clarified the Traditional Chinese scope | Keep repository history consistent and prevent documentation-language guidance from changing commit-message language |
| 2026-07-30 | Added the Git Upload Safety section | User asked to always treat Git-tracked data as potentially public and check for secrets/private data before every upload, not only during formal release prep |
| 2026-10-22 | Added the Codex desktop and Computer Use authorization boundary | Keep implementation and verification inside the desktop application and require explicit, informed authorization before any Computer Use session |

| 2026-10-26 | Added inline CODEX comment handling and linked the technical-writing Skill | Apply user-authored editing requests embedded in task-scoped files while respecting analysis-only requests |
| 2026-10-27 | Changed completed CODEX comments to be removed by default | The user wants resolved inline editing markers cleaned up unless explicitly preserved |
| 2026-10-27 | Added separate Canvas modification and commit authorization gates | The user requires explicit approval before any Canvas change and another explicit approval before committing it |

| 2026-11-12 | Consolidated collaboration and context rules; made profiles and workflow conditional; shortened role templates and skill entry points | Reduce repeated context without dropping authorization, Git safety, or verification requirements |

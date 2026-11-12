# Dynamic Development Workflow

## Workflow level and state

Use the lightest process that controls risk; do not create ceremonial documents.

| Level | Use when | docs/agent/ state |
|---|---|---|
| Lightweight | Single-session, bounded, low-risk work | No mandatory files; define acceptance checks in the task |
| Standard | Related files, moderate ambiguity or cross-session continuity | CURRENT_STATUS.md, TASKS.md |
| Full | Cross-system/high-risk work, coordination or handoff | Add relevant DECISIONS.md and HANDOFF.md |

Initialize only needed files from templates/project-agent-state/, using confirmed facts. Git, code and verification output remain authoritative over status documents.

## Execution loop

1. Observe relevant context, Git state and evidence.
2. Plan the smallest next step, write scope, acceptance check, required authority and stop conditions.
3. Act directly or delegate a worthwhile independent task.
4. Verify actual results; an attempt is not success.
5. Record durable progress and adapt: finish, revise, retry or stop based on evidence.

Before autonomous repetition, set a bounded objective, retry limit, recovery and escalation conditions. Retry only with new evidence or a changed hypothesis. Stop when accepted; re-observe invalid assumptions; complete independent work before reporting specific missing requirements/authority. Do not invent approval gates from process rules.

## Cost and delegation

- Default to one agent. Delegate only for independent parallel work, focused investigation, risk-justified isolated review or useful work while blocked. Benefits must exceed context duplication/coordination/integration costs and comply with active tool restrictions.
- When model selection exists, use the cheapest reliable tier: low-cost for mechanical/verifiable work, standard for ordinary multi-file reasoning, stronger reasoning for architecture, ambiguity, high risk or weak verifiability. Length alone does not justify escalation.
- For repeated failure, unresolved contradictions, expanded scope or weak checks, improve decomposition/evidence before escalating.
- Specify objective, allowed files/tools, one owner, output and acceptance before delegation. Delegate at most one layer; subagents must not delegate again.
- Read the relevant .claude/agents/{planner,architect,implementer,reviewer,writer}.md template. Cross-repository native registration is not guaranteed; pass its constraints through an available agent tool without inventing agent types.
- Avoid overlapping edits; isolate parallel implementation in separate worktrees when files may overlap. Background independent work and wait for notifications rather than polling.
- Report requirement/authority/risk blockers. The primary agent owns integration and independent verification; a subagent report is evidence, not proof of success.
- Return conclusions, necessary evidence and blockers, not raw scans, full diffs or large logs.

## Completion and handoff

Claim verified completion only after acceptance and required checks actually pass; state unavailable verification explicitly. Persist confirmed progress, decisions, blockers and next steps without copying reproducible Git data. Before pausing Standard work, update status/tasks; for Full work or owner handoff, also update HANDOFF.md.

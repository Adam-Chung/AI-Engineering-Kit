# Framework Architecture

## Ownership

| Area | Owner | Purpose |
|---|---|---|
| `shared/` | Cross-tool | Canonical governance, profiles, workflow, and task rules |
| `.agents/skills/` | Codex-native, reusable | Discoverable Skills with references and evals |
| `.claude/` | Claude-native | Only Claude-specific behavior that cannot be shared |
| `templates/` | Cross-tool | Files copied into a product repository when needed |
| `.claude/agents/` | Claude-native | Role-based delegation templates (preload list, model-tier hint, output contract); see Skill Trigger Types and `shared/workflow/DYNAMIC_WORKFLOW.md` for how they are consumed |
| `validators/` and `evals/` | Framework | Deterministic structure checks (Node canonical, PowerShell wrapper) and routing cases |
| `.github/workflows/` and `.githooks/` | Framework | CI and optional local pre-commit invocation of the validator |
| `VERSION` | Framework | Current framework version |

## Context Routing

Workspace entry points load collaboration rules first. Profiles are conditional on user context affecting the task; workflow is conditional on multi-file, cross-session or high-risk work. Load task rules and skill bodies only for the current phase, then references only for the active branch. Reuse unchanged context within a session.

Skill descriptions define scope. Honor explicit invocation and native tool metadata such as `disable-model-invocation`; do not add a separate confirmation gate based on an invented Rule/Suggest/Command taxonomy. A matching authorized task can proceed directly.

## Adapter Model

Canonical entry files live in `workspace/AGENTS.md` and `workspace/CLAUDE.md`, tracked by this repository. The workspace-root copies are symbolic links to these sources. They govern framework work and products when the consuming tool actually loads them; discovery across a Git boundary is tool-dependent and must be verified rather than assumed.

Skills have one source under `.agents/skills/`. User-level installations may share these files or be independent copies; verify actual contents after updates rather than deleting apparently duplicate folders. Plugin/OpenAI-managed skills are outside this framework's edit scope.

## Role Templates

Five roles remain under `.claude/agents/`; their files carry only role-specific trigger, constraints, necessary rules and output. Shared ownership, isolation, cost and stopping rules live in DYNAMIC_WORKFLOW. Native discovery outside this repository is not guaranteed. Delegation remains optional and subject to active tool instructions.

## Git Boundary Rule

The framework repository must never track a product repository. A product
repository must never track framework Git metadata, shared credentials, or
another product repository. Verify `git rev-parse --show-toplevel` before any
stage, commit, or push.

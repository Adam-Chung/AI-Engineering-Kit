---
name: explain-codebase
description: "Read-only orientation to an unfamiliar repository/module: architecture, call relationships and substantive methods. Use when explicitly asked for a code walkthrough or explanation."
disable-model-invocation: true
---

# Explain Codebase

- Establish the module and learning purpose from available context; ask only when needed to scope useful work.
- Read relevant PROJECT_CONTEXT, README and docs/agent status/decisions, then trace entry points, DI, routes, events and configuration.
- Explain the actual layer, patterns, callers, dependencies and boundary data. Compare neighboring modules and flag evidence-backed deviations.
- Focus on substantive methods/flows, skipping getters and boilerplate. Add Mermaid only when relationships/order are hard to convey briefly; do not automatically create a large interactive diagram.
- Remain read-only. Cite file:line for important claims; distinguish framework generalities from project facts and state uncertainty.
- Narrow searches before broad exploration. Delegate only under workflow conditions and active tool restrictions.
- Return architectural position, relationships, core logic, relevant recorded decisions and cautions before modification, not the full scan.

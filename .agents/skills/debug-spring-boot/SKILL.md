---
name: debug-spring-boot
description: "Diagnose Spring startup, DI, configuration, JPA/Hibernate, transaction or test failures. Use for reported Spring failures; not feature work or non-Spring systems."
---

# Debug Spring Boot

Follow shared/rules/DEBUG_RULES.md for evidence, hypotheses, minimal checks and reporting. Diagnosis-only requests do not authorize edits.

1. Establish reproducible input, Boot version, build wrapper, active profiles, recent changes and effective configuration.
2. Read the full exception chain; trace application-owned frames and the deepest relevant Caused by, not merely the last log line.
3. Read only references matching the symptoms:
   - Startup, bean wiring, properties or auto-configuration: [Startup](references/startup-and-configuration.md).
   - JPA, Hibernate, SQL, lazy loading or transactions: [Persistence](references/persistence-and-transactions.md).
   - Test-only failures: compare slices, profiles, mocks, databases and transaction boundaries with production.
4. Prefer wrapper-based targeted tests/requests that distinguish hypotheses. When a fix is authorized, verify the original failure and affected paths.

Do not hide symptoms by swallowing exceptions, weakening validation or expanding transactions. Report cause, evidence, actual fix/checks and uncertainty without dumping full logs.

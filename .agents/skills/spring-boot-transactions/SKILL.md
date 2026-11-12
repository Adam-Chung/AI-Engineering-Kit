---
name: spring-boot-transactions
description: "Verify Spring @Transactional proxy boundaries, rollback rules and propagation. Use for transactional writes/reads, swallowed exceptions or unexpected commit/rollback."
---

# Spring Boot Transactions

- Check the actual Spring version, transaction manager, proxy/AspectJ mode and global rollback settings.
- In default proxy mode, self-invocation bypasses the inner annotation; an existing outer transaction can still continue. Use another Spring bean's proxy when a separate annotated boundary is required.
- Spring normally rolls back RuntimeException and Error by default, not checked exceptions, unless method/global settings override this. Distinguish workspace preferences from framework defaults.
- Workspace writes use @Transactional(rollbackFor = Throwable.class); reads explicitly use readOnly = true. Read-only is a hint, not guaranteed write prevention. Never treat noRollbackFor = Throwable.class as a read-performance setting.
- A proxy applies rollback rules to exceptions crossing the method boundary. Catching inside does not guarantee commit: a persistence provider or other participant may already have marked rollback-only.
- Inner REQUIRED shares the outer transaction. Once its proxy marks rollback-only, an outer catch cannot restore it; commit may throw UnexpectedRollbackException.
- Use REQUIRES_NEW only when the business permits independent commits. It can consume another connection and breaks whole-operation atomicity; do not hide failures by swallowing exceptions or changing propagation.
- Verify actual DB commit/rollback outcomes, including checked exceptions, cross-bean calls and catch boundaries; annotation presence alone is not verification.

Sources: [Rollback](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html), [Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html).

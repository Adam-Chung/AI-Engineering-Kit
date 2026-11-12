---
name: spring-boot-error-handling
description: "Design or review Spring API Problem Details, stable error codes and global exception handlers. Use when adding error cases or standardizing API error responses."
---

# Spring Boot Error Handling

- Preserve the established error contract. For new designs, consider RFC 9457 with @ControllerAdvice/ProblemDetail after checking Boot/Spring support.
- Workspace layering: ProblemType = classification/status/type URI/title; ProblemCode = stable code/message template; ProblemDetail = response; CommonExceptionHandler = conversion. Do not introduce the whole abstraction stack for a trivial need.
- Throw domain exceptions from controllers/services and assemble error responses centrally, rather than duplicating them in each controller.
- Standard members are type, title, status, detail and instance; not all are mandatory. An omitted type means about:blank. If supplied, status must match the actual HTTP status. A stricter project contract is not an RFC requirement.
- code, trackingId, validation errors and context are extensions. Reuse stable types/codes; match template parameters to context keys.
- Establish/propagate tracking IDs at request entry and verify log correlation across services/async boundaries; merely setting MDC is insufficient.
- Return only safe, actionable information, never raw exception messages, stack traces, SQL, credentials or internal paths.
- Verify HTTP status, content type, standard members, extensions and validation mapping, including unexpected failures.

Source: [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).

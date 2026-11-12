---
name: spring-boot-code-conventions
description: "Java/Spring conventions for naming, injection, null safety, member ordering, collections and logging. Use when writing or reviewing Java code; load specialized Spring skills only for the fields or behavior involved."
---

# Spring Boot Code Conventions

- Follow surrounding module patterns; do not transplant proprietary frameworks or add team-scale ceremony without need.
- Names: UpperCamelCase types, lowerCamelCase methods/variables, CONSTANT_CASE constants, lowercase packages. Treat acronyms as words: httpClient, xmlParser.
- Use constructor injection with final required dependencies. Name binding parameters explicitly where relevant, e.g. @Param("facility"), @PathVariable("userId"), rather than depending on compiler-retained names.
- Use null-safe comparisons such as "ACTIVE".equals(status). Use Optional appropriately without double wrapping; return empty collections rather than null.
- Member order: constants → static fields/init → dependencies → constructor → nested types → static factories/helpers → lifecycle → feature-grouped methods → toXxx/toString. Skip empty groups, keep overloads adjacent and helpers near their callers.
- Parameterize collections; consider initial capacity when known. Prefer map/collect/toList over mutating external containers in streams. Stream.toList returns an unmodifiable list; choose explicitly when mutability is needed.
- Log with placeholders, without string concatenation, secrets or sensitive personal data.
- Load specialized spring-boot-* skills only for relevant entity/DTO naming, time, transactions or calculation comments; do not preload the whole family.

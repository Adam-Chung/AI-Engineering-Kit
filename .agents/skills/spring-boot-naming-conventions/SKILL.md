---
name: spring-boot-naming-conventions
description: "Name or rename JPA entities and external API payload types. Use for @Entity classes or raw third-party request/response DTOs; not internal computed value objects."
---

# Spring Boot Naming Conventions

- End @Entity class names with Entity and raw external API request/response payload names with Dto, not DTO.
- Infer role from semantics, not package. Do not suffix @MappedSuperclass, @Embeddable, enums or internal computed values under this rule; preserve established project conventions.
- Apply to new classes immediately. Ask before renaming unrelated existing classes as a drive-by cleanup.
- For an authorized rename: git mv the file; update main/test references with one word-boundary-safe mapping pass to avoid substring and cascading replacements. Check JPQL/@Query entity names plus reflection/configuration references; preserve an explicit @Entity(name=...) when appropriate.
- Inspect remaining old names for legitimate uses. Compile main/test code and run relevant tests using the project's Maven/Gradle wrapper.

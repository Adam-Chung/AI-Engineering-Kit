---
name: spring-boot-comment-conventions
description: "Document Java record components and multi-step business or financial calculations. Use when creating/reviewing records or non-obvious formulas; not for routine delegation methods."
---

# Spring Boot Comment Conventions

- Inherit language and method-documentation rules from shared governance.
- Document every record component, including nested records, with a trailing comment in the project's output language. If existing record Javadoc already covers every field using @param, preserve that form without duplicate comments.
- For multi-step business/financial calculations, explain meaningful intermediate values, formulas and non-obvious branches. Preserve terms such as EPS and PER so maintainers can check the formula without deriving the whole method again.
- Do not repeat a fully documented single-formula helper. Avoid comments on simple delegation, ordinary injected fields or self-evident implementation.

```java
public record PriceInput(
        BigDecimal eps, // Earnings per share; localize in generated project code
        BigDecimal per // Price-to-earnings ratio
) {}
// Estimated price = earnings per share × price-to-earnings ratio
BigDecimal estimatedPrice = input.eps().multiply(input.per());
```

Examples illustrate placement; generated source comments still follow the project's language convention.

---
name: rest-api-design
description: "Design/review REST routes, HTTP semantics, response contracts and PATCH absent/null/value handling. Use for endpoint design; not general Java coding."
---

# REST API Design

- Check existing resources/endpoints first. Add filters, sorting and pagination through query parameters instead of one endpoint per screen/button.
- Prefer resource operations; explicit domain actions may use POST /resource/{id}/action. Add cross-resource projections, batches or orchestration endpoints for a demonstrated need; do not force expensive frontend composition.
- Express resources as nouns; GET must not mutate business state. Follow the existing singular/plural convention. This workspace may use /stock and /stock/{id}; that preference is not a REST requirement.
- Path sub-resources must reflect domain ownership; place other inputs in query/body. Return DTOs rather than persistence Entities.

| Method | Common success | Meaning |
|---|---|---|
| GET | 200 | Read |
| POST create | 201 + Location | Create |
| PUT | 200/204; 201 on creation | Replace; idempotent |
| PATCH | 200/204 | Partial update; idempotence depends on operation |
| DELETE | 204 or contract-defined result | Idempotent effect, not necessarily identical status |

Use 400 for malformed/invalid requests, 404 for missing resources, 409 for state conflicts and 422 for semantically unprocessable content, consistently with the contract.

For PATCH, decide three states: absent = unchanged; null = clear; value = set. A plain DTO with null meaning unchanged is enough when no field needs clearing. Otherwise preserve field presence, e.g. with JsonNullable; never collapse absent and explicit null.

Keep collection envelopes/pagination consistent. Load time/error skills only when their contracts are involved.

---
name: spring-boot-time-handling
description: "Choose and verify Java time types for persisted/API fields and timezone-sensitive calculations. Use for timestamps, calendar dates or timezone bugs."
---

# Spring Boot Time Handling

| Meaning | Workspace default |
|---|---|
| Resolved event, audit or expiry timestamp | Instant, UTC |
| Calendar date without time | LocalDate |

- Avoid LocalDateTime, ZonedDateTime, Date and Calendar on Entity/DTO fields by default. This is a workspace convention, not a universal Java restriction.
- LocalDateTime has no timezone and cannot alone identify an instant. JDBC/DB conversion depends on column, driver and configuration; do not claim it always uses the JVM timezone.
- Store an IANA zone ID separately when zone identity matters. Future local or recurring schedules must retain local date/time, zone and recurrence semantics; one precomputed Instant is insufficient.
- ZonedDateTime, LocalTime and LocalDateTime are allowed during calculations. Convert to the persisted/API contract type at the boundary; pass ZoneId explicitly for timezone-sensitive calculations.
- Use ISO-8601 JSON, e.g. 2024-02-02T08:07:23Z for Instant and 2024-02-02 for LocalDate. Verify actual Jackson configuration/output rather than assuming every Boot version shares defaults.
- Check DB columns, ORM mappings, JSON and cross-zone round trips; include DST boundaries where relevant.

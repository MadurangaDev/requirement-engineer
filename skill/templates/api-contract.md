# Model Spec and API Contract — {Entity / Endpoint}

*Make the data contract explicit as tables and examples, not prose.*

## Model spec — {Entity}

| Property | Type | Required? | Constraints / notes |
|----------|------|-----------|----------------------|
| `id` | UUID | Yes | Unique, immutable |
| `name` | String | Yes | 1–100 characters |
| `description` | String | No | |
| `createdAt` | Date (ISO 8601) | Yes | UTC |
| `author` | → {Author} | Yes | See nested model below |

Rules: one table per domain entity; use domain types (UUID, URL, Date, Money), not "String" for everything; nested objects get their own table with a cross-reference; mark optional fields explicitly. "The item has an id, maybe a description, and a URL" is prose — rewrite it as a table.

## Payload contract — {operation}

```
GET {path}      ← or "TBD": agree the shape before the URL exists
Status: 200     ← exact code required; use "2xx" when any success code is acceptable

{
  "items": [
    { "id": "a UUID", "name": "a name", "description": "a description" },
    { "id": "another UUID", "name": "another name" }
  ]
}
```

**Show optional fields by omission:** include `description` in some example items and leave it out of others. Don't write "(optional)" in prose only, and don't use `null` to mean "absent" unless null is a real, distinct state.

## Status and failure behavior

| Case | Status | Meaning | Where specified |
|------|--------|---------|-----------------|
| Success | 200 / 2xx | | Primary course |
| Not found | 404 | A *single keyed resource* that doesn't exist is an **error** | Error course |
| Empty collection | 200 + empty list | An empty *collection* is a **successful** empty result | Empty-state criterion |
| Invalid / unauthorized / server error | 400 / 401 / 403 / 5xx | | Error courses |

Collection-empty is not the same as single-resource-missing — decide both explicitly.

## Open questions
- {Endpoint, auth, pagination, versioning, rate limits, field limits}

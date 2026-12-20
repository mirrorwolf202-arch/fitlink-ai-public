# REST API

Base URL: `https://fitlink-ai.onrender.com`. See [interactive docs](https://fitlink-ai.onrender.com/docs) and [OpenAPI](https://fitlink-ai.onrender.com/openapi.json). The current OpenAPI description does not fully declare authentication or response fields; use this guide as a supplement.

| Method and path | Authentication | Inputs |
| --- | --- | --- |
| GET /health | Public | None |
| POST /verify | Bearer | JSON: model, part, region |
| GET /match | Bearer | Query: model, region |
| GET /catalog | Bearer | None |
| GET /stats | Bearer | None; pilot aggregate counts |

Example (Bash, set FITLINK_API_KEY securely beforehand):

```bash
curl -sS https://fitlink-ai.onrender.com/verify \
  -H "Authorization: Bearer $FITLINK_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"Roborock S8 Pro Ultra","part":"F01","region":"US"}'
```

`region` is a two-letter country code. `part` is a supported exact official listing URL, internal group ID or verified identifier. A successful HTTP response may still contain an unknown or conflicting verdict.

Important response fields: `status`, `canonical_model`, `part_id`, `part_id_type`, `region`, `source_url`, `checked_date`, `evidence_grade`, `evidence`, `stale_evidence`, `review_status`, `verification_scope`, `sku_verified`, `purchase_authorized`, `recheck_after_days`.

HTTP 401 indicates missing/invalid credentials; 422 indicates request validation failure; 429 indicates rate limiting (honor Retry-After). The pilot currently uses a shared process-level limit of 60 authenticated requests per minute. Statistics are temporary SQLite aggregates, not billing records, and may reset on deployment. Do not assume production availability or an SLA.

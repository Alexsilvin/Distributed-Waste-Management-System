# Reporter API contracts and examples

> **Feature 43 deep dive — API boundary**
>
> This page defines the data crossing the reporter frontend's module
> boundaries: what it receives, what it sends, and how to interpret responses.
> It consolidates the current evidence from [implementation PR #204](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/204)
> and [draft test PR #137](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/137).

[Back to the Feature 43 overview](01-report-form-offline.md).

!!! warning "Verify against Feature 18 before shipping"
    PR #204 provides TypeScript interfaces and an in-memory mock; it does not
    contain the production HTTP client. The route and payload below reflect the
    contract used by PR #137 and the API contract files cited by PR #204. Verify
    them against the canonical Feature 18 OpenAPI spec before enabling real
    traffic.

## 1. Module boundary map

```mermaid
flowchart LR
    AUTH[Authentication/session module] -->|authenticated principal| APP[Reporter feature]
    GEO[Browser geolocation or manual location control] -->|coordinates + source| APP
    APP -->|ReportCreate JSON + idempotency header| API[Feature 18 report API]
    API -->|Report or normalized error| APP
    APP -. photo metadata/blob after report creation .-> PHOTO[Feature 19 attachment API]
    PHOTO -. attachment acknowledgement .-> APP
    APP -->|QueuedReport payload| DB[(IndexedDB outbox)]
```

| Producer/module | Reporter consumes | Direction | Contract rules |
|---|---|---|---|
| Existing authentication/session provider | Authenticated state and current principal; the API client obtains the session credential through the existing auth integration. | Into reporter | Do not put credentials in the report body, URL, IndexedDB, logs, or examples. The API derives reporter/tenant identity from the authenticated session. |
| Browser geolocation or location controls | Latitude, longitude, optional accuracy, and source (`gps` or `manual_pin`). | Into report form | Convert to numeric WGS 84 values; validate ranges before persistence. `sensor` is not a user-selectable source. |
| Report form/domain layer | A validated `ReportCreate` object. | Internal frontend boundary | Keep UI labels and component state separate from the API's snake_case payload. Do not send unrecognized fields. |
| Feature 18 Location Reporting API | Created `Report`, list/detail results, or errors. | Into reporter | Runtime-validate responses; TypeScript types do not validate network data. |
| Feature 19 photo attachment capability | Upload result/attachment acknowledgement after a report exists. | Into reporter | Photo upload is separate from `ReportCreate`; exact route and schema are not yet established here. |
| Feature 43 outbox | `QueuedReport` with a stable ULID and immutable payload. | Internal frontend boundary | The same `local_id` is sent as `X-Idempotency-Key` on every retry. See [IndexedDB lifecycle](03-indexeddb-lifecycle.md). |

## 2. Report creation request

### HTTP shape currently used by the E2E contract

```http
POST /v1/api/locations/reports
Authorization: Bearer <session-managed-token>
X-Idempotency-Key: 01JDEXAMPLE0000000000000A1
Content-Type: application/json
Accept: application/json
```

The bearer value is a placeholder, not a value to hard-code. The auth/session
provider supplies credentials to the HTTP adapter. The idempotency value is a
ULID `QueuedReport.local_id`; create it once and reuse it for every replay.

### Allowed JSON request

The `ReportCreate` type in PR #204 allows these fields. The server rejects
unknown keys.

```ts
interface ReportCreate {
  latitude: number; // finite, -90..90
  longitude: number; // finite, -180..180
  accuracy_m?: number; // 0..10_000
  location_source?: "gps" | "manual_pin"; // API default: "gps"
  amount_bucket: "empty" | "low" | "moderate" | "high" | "overflow";
  waste_type:
    | "household"
    | "plastic"
    | "organic"
    | "construction"
    | "electronic"
    | "hazardous"
    | "mixed"
    | "other";
  description?: string; // up to 500 characters
  observed_at?: string; // ISO 8601 observation time; cannot be in the future
}
```

`observed_at` is optional in the current API type but should be supplied by the
reporter so delayed offline synchronization preserves when the waste was seen.
It is not the same as the server's `created_at`.

### Example: GPS report

All values are synthetic. Do not use real reporter data in fixtures.

```json
{
  "latitude": 3.848,
  "longitude": 11.5021,
  "accuracy_m": 8,
  "location_source": "gps",
  "amount_bucket": "high",
  "waste_type": "household",
  "description": "Synthetic example: waste beside the market entrance",
  "observed_at": "2026-12-13T10:00:00Z"
}
```

### Example: manually selected location

```json
{
  "latitude": 3.849,
  "longitude": 11.503,
  "location_source": "manual_pin",
  "amount_bucket": "moderate",
  "waste_type": "plastic",
  "observed_at": "2026-12-13T10:05:00Z"
}
```

Do **not** add `reporter`, `reporter_id`, `tenant_id`, server `id`, local queue
state, photo blobs, or UI-only fields to either request. `unknown` is not in the
current create enum; if the product requires it, update the API spec, mock, and
tests together before sending it.

## 3. Successful response

PR #204's `Report` type and mock return the server-side report model. This
example is synthetic and illustrates that target shape, not a production
response captured from a deployed server:

```json
{
  "id": "7f3c2a6e-1b4d-4f7a-9e2a-5c8d1e0b9a11",
  "tenant_id": "test-district",
  "latitude": 3.848,
  "longitude": 11.5021,
  "accuracy_m": 8,
  "location_source": "gps",
  "amount_bucket": "high",
  "waste_type": "household",
  "description": "Synthetic example: waste beside the market entrance",
  "status": "open",
  "reporter": {
    "id": "synthetic-reporter",
    "role": "field_agent"
  },
  "observed_at": "2026-12-13T10:00:00Z",
  "created_at": "2026-12-13T10:06:00Z",
  "updated_at": "2026-12-13T10:06:00Z",
  "version": 1
}
```

| Response field | Meaning |
|---|---|
| `id` | Server-assigned report identifier. |
| `tenant_id`, `reporter` | Server-derived ownership and reporter context; never client-authored. |
| `observed_at` | When the waste was observed. |
| `created_at`, `updated_at` | Server timestamps. |
| `version` | Version used for optimistic concurrency on updates. |
| `status` | API report status: `open`, `collection_requested`, `collected`, or `invalid`. This is not the local sync state. |

The mock defaults `location_source` to `gps`, status to `open`, and version to
1. Verify the actual response envelope and status code against Feature 18's
OpenAPI spec. The current E2E helper in PR #137 returns only
`{ "id": "..." }`, while `ReportApi.createReport` is typed to return a full
`Report`. Resolve this mismatch and update the test mock before using it as an
integration gate. Do not weaken runtime validation to conceal it.

## 4. Errors and client normalization

PR #204 defines a normalized client-side `ApiError`:

```ts
interface FieldError {
  field: string;
  message: string;
}

class ApiError extends Error {
  status: number; // 0 means no HTTP response/network failure
  errors: FieldError[];
}
```

This is the frontend adapter's normalized shape. It is **not** a confirmed raw
HTTP error schema. PR #137's test helper currently returns a mock
`application/problem+json` body with `status` and `title`; Feature 18 must
specify the actual wire format.

| Condition | Frontend behavior |
|---|---|
| `0` / network failure | Keep the stable `local_id`; retain in the outbox and retry with bounded backoff. |
| `401` | Keep the report, pause synchronization, and resume after authentication recovery. |
| `404` | Show not found for a detail request; do not treat as create success. |
| `412` | Update conflict: reload the latest version before offering a new update. |
| `422` on a new online create | Show field errors, preserve form values, and remove the rejected temporary outbox item. |
| `422` while syncing a queued item | Mark it `failed`, retain the payload, and stop automatic retries until corrected/retried. |
| `5xx`, timeout, rate limit | Retain and retry; honor `Retry-After` when supplied. |

Do not show raw server messages, stack traces, or response bodies without
sanitization. Do not log request payloads, coordinates, photos, or credentials.

## 5. Other API operations and photos

The `ReportApi` interface in PR #204 also declares:

| Method | Contract-level behavior |
|---|---|
| `listReports(query?)` | Lists reports, with optional amount, waste-type, status, and limit filters; returns `items` and `next_cursor`. |
| `getReport(id)` | Returns one server report or a normalized not-found error. |
| `updateReport(id, patch, expectedVersion)` | Sends a partial update with the expected version; a real adapter is intended to send that version as `If-Match`. |

The exact HTTP paths and pagination/error envelopes for these methods must come
from Feature 18's OpenAPI definition; do not infer them from method names.

Photos are **not** part of `ReportCreate` and must not be sent as multipart data
to the report-create endpoint. Feature 19 owns the separate upload contract.
Retain local photo blobs until that service confirms upload. The current E2E
PR marks photo synchronization `test.fixme`.

## 6. Contract acceptance checklist

- [ ] Confirm the create route, auth mechanism, success status, and response
      envelope with Feature 18.
- [ ] Resolve the full-`Report` versus `{id}` E2E response fixture mismatch.
- [ ] Confirm whether the five-value amount enum is final; `unknown` is
      currently excluded.
- [ ] Confirm idempotency header spelling, ULID format, replay semantics, and
      server key-retention behavior with Feature 20.
- [ ] Agree Feature 19 upload sequencing, size/type limits, errors, and
      attachment response before enabling photo sync.
- [ ] Keep test-only `data-testid` names and IndexedDB names in the E2E
      contract file; agree them with the implementer rather than treating them
      as wire-contract requirements.

## Related guides

- [Feature 43 overview](01-report-form-offline.md)
- [IndexedDB lifecycle](03-indexeddb-lifecycle.md)
- [Developer quickstart](../guides/02-developer-quickstart.md)

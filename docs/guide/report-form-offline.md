# Reporter frontend: report form and offline sync

> **Feature 43 — implementation handoff**
>
> This guide is the product, architecture, interaction, and verification
> specification for the DWMS reporter frontend. It is intended to be
> sufficiently precise for an engineer or coding assistant to implement the
> feature without inventing core behavior.

| Property | Specification |
|---|---|
| Objective | 1 — collect waste-location information |
| Feature | 43 — Report form + offline |
| Catalogue implementation branch | `feat/obj1/fr-form` |
| Catalogue test branch | `test/obj1/fr-offline-e2e` |
| Deployment target | Static web app delivered by a CDN |
| Catalogue dependency | Feature 18 — Waste report API |
| Required API capabilities | Feature 19 photo attachment and Feature 20 idempotency, when those capabilities are enabled by the API |
| Follow-on feature | Feature 44 — PWA, internationalization, and accessibility |
| Frontend stack | See the evidence-based stack snapshot below |
| Primary users | Authenticated field agents and citizens |

## Stack and current PR status

| Layer | Stack | Evidence and status |
|---|---|---|
| Reporter implementation scaffold | TypeScript `^7.0.2`, Vite `^8.4.1`, Vitest `^5.1.2`, pnpm `12.26.0` | [PR #204](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/204) adds report types, a `ReportApi` interface, an in-memory mock, fixtures, and unit tests. It does **not** yet add the React form, real HTTP client, or offline outbox. |
| Repository UI conventions | React 18, Vite, TanStack Query, `react-hook-form`; TypeScript 5.x | Required by `CONTRIBUTING.md`; React/data-form dependencies are not present in the package manifest described by PR #204. |
| Reporter end-to-end tests | Playwright Test `1.49.1`, TypeScript `5.6.3` | [Draft PR #137](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/137) adds Playwright specs in `tests/e2e/reporter/`, with a separate `tests/e2e` package. The author reports the tests compile/list but have not been run against the real reporter implementation. |
| This documentation site | MkDocs `1.6.1`, Material for MkDocs `9.7.0`, `pymdownx.superfences`, Mermaid `11.4.1` | Defined in `docs/requirements.txt` and `mkdocs.yml`; Mermaid diagrams render in the published site. |

!!! warning "Resolve the TypeScript version mismatch"
    The implementation scaffold requests TypeScript `^7.0.2`, while
    `CONTRIBUTING.md` specifies TypeScript 5.x and the E2E package pins 5.6.3.
    Agree one supported version across the reporter package, test package, and
    project conventions before treating the toolchain as finalized. Do not
    imply that the React form stack is already installed just because it is
    specified by the repository conventions.

The PRs are open as of 2026-12-13. Their work is useful integration evidence,
but a proposed interface, mock, or test assumption is not proof that the
production API or reporter behavior is implemented. This guide separates
current PR evidence from required behavior and unresolved integration points.

This feature is a **frontend application**, not a new backend microservice. It
must build and deploy independently as static assets, communicate with the
Location Reporting API over HTTPS, and continue to accept reports when that
API or the network is unavailable. The API owns authoritative persistence;
the browser owns the durable outbox of reports not yet confirmed by the API.

## 1. Goals, scope, and boundaries

### Goals

- Capture a complete, validated waste report on a phone, tablet, or desktop.
- Let a user set a location using the device's geolocation or a manual
  coordinate/pin workflow. A map must not be the only way to set location.
- Save valid reports locally before attempting network transmission.
- Keep pending reports and evidence across reloads and browser restarts.
- Synchronize safely and in creation order, with stable idempotency identifiers.
- Make every state and recovery action understandable, keyboard-operable, and
  available to assistive technology.
- Ship an independently buildable static application with documented
  configuration and health/deployment checks.

### In scope for Feature 43

- Report composition and client-side validation.
- Device timestamp and reporter identity from the authenticated session.
- Optional multiple photo attachments, subject to API/server limits.
- Durable local report queue, sync lifecycle, bounded retry, and manual retry.
- Visible queue, report status, and non-destructive recovery actions.
- API client boundary, runtime configuration, CDN deployment, and tests.

### Explicitly out of scope

- User registration, password reset, and authentication-provider implementation.
  The application consumes the project's established authenticated session.
- Server-side report validation, authoritative report storage, photo storage,
  deduplication implementation, and map/GeoJSON rendering.
- Editing or deleting a report after it has been accepted by the server.
- A service worker, install prompt, offline app-shell caching, push
  notifications, and translation catalogues. These belong to Feature 44. The
  IndexedDB outbox and offline form behavior in this feature are still required.
- Any claim that a queued report is visible on the shared map before the API
  confirms synchronization.

## 2. Product behavior

### Report fields

| Field | Required | Source and behavior |
|---|---:|---|
| Location | Yes | Latitude/longitude captured with browser geolocation or entered/selected manually. Show coordinates and accuracy when known. |
| Estimated amount | Yes | One of `empty`, `low`, `moderate`, `high`, or `overflow`, matching the current `ReportCreate` contract. No implicit default. |
| Waste type | Yes | One of `household`, `plastic`, `organic`, `construction`, `electronic`, `hazardous`, `mixed`, or `other`, matching the current `ReportCreate` contract. |
| Description | No | Optional plain text, at most 500 characters. Render as text, never HTML. |
| Photo evidence | No | Optional evidence handled through Feature 19's attachment capability, not embedded in the Feature 18 report-create JSON. The offline photo-upload flow is not yet verified by PR #137. |
| Reporter | Yes | Read-only identity from the authenticated session; never ask for or persist credentials in a report record. |
| Observation time | Yes for offline replay | Capture when the waste was observed as `observed_at` (ISO 8601 UTC) and preserve it across retries. The API currently makes this field optional and defaults it when omitted; the offline client should send it so a later sync does not substitute sync time. |

Coordinates must be finite and in WGS 84 ranges: latitude `[-90, 90]`,
longitude `[-180, 180]`. If the location provider supplies accuracy, display it
in metres and retain it with the location; the current contract permits
`accuracy_m` from 0 to 10,000. A poor-accuracy fix must be
communicated so the user can retry GPS or switch to manual entry; do not silently
present it as exact.

The project README mentions an `unknown`/stale map bucket, but the
`ReportCreate` type in PR #204 and the tests in PR #137 allow only the five
values above. Do not submit `unknown` as a report amount unless the API
contract owner explicitly adds it to the report-create schema and the tests are
updated. No real citizen or field-agent identity may be embedded in fixtures,
screenshots, examples, or automated tests.

### Primary user journey

1. The user opens the reporter app and sees authentication state and network
   status without being blocked from reviewing already queued reports.
2. The user starts a new report. The app captures the timestamp and associates
   the signed-in reporter identity.
3. The user sets a location using GPS or the accessible manual location
   controls, chooses waste type and amount, and optionally attaches photos.
4. The user reviews the report and submits it.
5. The app validates it and durably writes the report snapshot and any local
   photo references/blobs to the local outbox **before** starting a network
   request.
6. If the API confirms receipt, the app displays `Synchronized` and removes the
   item from the unsynced outbox. If the API is unreachable, it keeps the item
   and presents `Pending sync` or `Failed` with an explanation and recovery
   action. Optional photo upload follows the separate Feature 19 contract.
7. When connectivity or authentication returns, eligible reports synchronize
   in creation order. The user can leave the page; the next app session resumes
   from IndexedDB.

### Route model

Use simple client-side routes, or the equivalent navigation pattern already
used by the app scaffold:

| Route | Purpose |
|---|---|
| `/reports/new` | Compose and submit a report. |
| `/reports` | Review local pending, syncing, and failed reports; confirmed reports are available from the server-backed report view, not retained in the unsynced outbox. |
| `/reports/:localId` | Review a queued report and its synchronization details. |

Routes must be safe to reload directly through the CDN's SPA fallback. Do not
put coordinates, reporter identity, photo data, or access tokens in the URL.

### Screen and layout requirements

The application should feel like a production field tool, not a generic admin
form. Use clear hierarchy, calm surfaces, strong typography, deliberate
spacing, and a restrained accent color. Use the project's map palette only
where semantically appropriate; do not encode status or validation by color
alone.

| View | Required content |
|---|---|
| App shell | Product/section name, signed-in reporter, connection state, and an always-reachable pending-report count/list entry. |
| New report | Short step/section headings; location controls; waste type and amount; optional evidence; timestamp/reporter context; clear save/submit action. |
| Location panel | Current coordinates, accuracy or unavailable state, `Use my location`, retry, and accessible manual coordinates/pin alternative. |
| Evidence panel | File chooser, selected image previews, remove controls, and constraints/help text sourced from configured/API limits where available. |
| Review and submit | Human-readable summary, validation feedback, and explicit action indicating that the report will be saved locally and synchronized when possible. |
| Queue | Each report's creation time, location summary, amount/type, status text, and only the actions valid for that state. |
| Report detail | Full report summary and sync outcome. Failed entries expose a retry action and non-sensitive explanation. |

Use a responsive single-column layout on narrow screens and an intentional
two-column form/summary layout on wide screens. Touch targets must be
comfortable, the primary action must remain easy to find, and no workflow may
depend on hover. Avoid a full-screen map as the default: map interaction is an
optional location aid, not a prerequisite for submission.

## 3. Architecture

### System context

```mermaid
flowchart LR
    U[Field agent or citizen] -->|HTTPS| CDN[CDN / static hosting]
    CDN --> APP[Reporter web application]
    APP --> AUTH[Existing authentication/session provider]
    APP --> IDB[(Browser IndexedDB\nreports + photo blobs)]
    APP -->|HTTPS JSON: ReportCreate| API[Feature 18\nLocation Reporting API]
    APP -. optional attachment upload .-> PHOTO[Feature 19\nPhoto attachment API]
    API --> DB[(Authoritative report store)]
    PHOTO --> OBJ[(Photo storage)]
    API --> MAP[Map/report consumers]
    NET[Browser network and online events] -. status hint .-> APP
```

The static application has no server-side runtime of its own. CDN hosting serves
the compiled app shell and assets; API requests go to the separately deployed
Location Reporting API. IndexedDB is the durable local outbox and is not a
replacement for server storage.

### Frontend component architecture

```mermaid
flowchart TD
    APP[App shell / route composition] --> SESSION[Session provider]
    APP --> NETWORK[Network and sync status]
    APP --> FORM[Report form route]
    APP --> QUEUE[Outbox route]
    FORM --> LOCATION[Location controls]
    FORM --> ATTR[Waste attributes]
    FORM --> PHOTOS[Photo evidence picker]
    FORM --> REVIEW[Review and submit]
    FORM --> VALIDATION[Form validation]
    REVIEW --> REPO[Report repository]
    QUEUE --> REPO
    QUEUE --> SYNC[Sync coordinator]
    NETWORK --> SYNC
    SESSION --> REPO
    REPO --> DB[(IndexedDB adapter)]
    SYNC --> API[Reporting API client]
    API --> SERVER[Feature 18 API]
```

Keep UI, durable storage, and transport separate. React components must not
write IndexedDB records directly or make ad-hoc `fetch` calls. The repository
owns persistence and state transitions; the API client owns serialization,
authentication headers, response validation, and error normalization.

### Report lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingSync: validate and persist locally
    PendingSync --> Syncing: sync worker claims report
    Syncing --> Synced: API confirms report
    Syncing --> PendingSync: transient/network failure
    Syncing --> Failed: permanent rejection or retry limit reached
    Failed --> PendingSync: user retries or corrective action
    Synced --> [*]: remove from unsynced outbox
```

`Draft` is an in-memory form and is not a committed report. The outbox uses
`pending`, `syncing`, and `failed`; `Synced` is a short-lived UI confirmation,
not a retained outbox record. PR #137 expects a successful no-photo report to
leave the queue empty and the IndexedDB outbox cleared. Persist each state
transition before reporting it in the UI. A report in `Syncing` on startup is
recoverable: return it to `PendingSync` after validating that no active request
can still own it. When Feature 19 photo uploads are integrated, retain local
evidence until that API confirms receipt; the current E2E PR marks this case
`test.fixme`.

### Submit and synchronization sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as Reporter UI
    participant Repo as Report repository
    participant IDB as IndexedDB
    participant Sync as Sync coordinator
    participant API as Feature 18 API

    User->>UI: Submit valid report
    UI->>Repo: create(report, optional photos)
    Repo->>IDB: Save payload + local_id + queued_at
    IDB-->>Repo: Durable write complete
    Repo-->>UI: Pending sync
    UI-->>User: Report saved locally
    Sync->>Repo: Claim oldest eligible report
    Repo->>IDB: Set Syncing with lease
    Sync->>API: Send payload + same X-Idempotency-Key
    alt API confirms creation or prior idempotent result
        API-->>Sync: Server report ID + accepted result
        Sync->>IDB: Remove confirmed no-photo outbox item
        IDB-->>UI: Queue is empty for this report
        UI-->>User: Synchronized
    else Network/transient service failure
        API--xSync: Timeout, offline, or retryable response
        Sync->>IDB: Return to PendingSync with retry metadata
        IDB-->>UI: Updated queue state
        UI-->>User: Pending sync with next retry/status
    else Authentication required
        API-->>Sync: 401 unauthorized
        Sync->>IDB: Retain pending item and pause sync
        IDB-->>UI: Queue remains
        UI-->>User: Ask user to sign in again
    else Permanent rejection for queued report
        API-->>Sync: Non-retryable response
        Sync->>IDB: Save Failed state and safe error details
        IDB-->>UI: Updated queue state
        UI-->>User: Failed with recovery guidance
    else Validation rejection for a new online submission
        API-->>Sync: 422 validation details
        Sync->>IDB: Remove rejected outbox item
        IDB-->>UI: No queued item
        UI-->>User: Keep form values and show field errors
    end
```

## 4. Architecture decisions

These are the implementation decisions for Feature 43. They do not replace
system-level decisions owned by the API, authentication, or Feature 44.

### ADR 43-1 — Static independently deployed frontend

- **Decision:** Build a TypeScript/React/Vite single-page application and deploy
  its versioned static output to CDN/object storage. Keep the API base URL and
  non-secret public settings in runtime configuration.
- **Reason:** The catalogue assigns this feature to the edge/CDN deployment
  class; a static app can be released independently of backend containers.
- **Consequences:** No server-side secrets or privileged API credentials may
  be shipped to the browser. The host must provide SPA route fallback and
  correct cache headers. API CORS and authentication must allow the deployed
  origin.

### ADR 43-2 — IndexedDB durable outbox

- **Decision:** Use IndexedDB for report metadata and binary photo blobs. Wrap
  it behind a typed repository; use a small maintained IndexedDB helper or the
  native API consistently.
- **Reason:** Browser storage must survive reloads and restarts and support
  structured records plus files. `localStorage` is synchronous, string-only,
  and unsuitable for evidence.
- **Consequences:** Storage quota and eviction remain browser-controlled.
  Surface storage failures before claiming a report was saved; do not silently
  fall back to memory-only success. Provide queue/storage guidance if quota is
  exhausted. Do not persist credentials or unrelated personal data.

### ADR 43-3 — Stable ULID outbox identity

- **Decision:** Create one ULID `local_id` when a report first becomes a
  durable outbox item. Reuse it unchanged as the `X-Idempotency-Key` header
  for every retry.
- **Reason:** A timeout can occur after server commit but before the browser
  receives the response. The API must be able to return the original result
  instead of creating duplicates.
- **Consequences:** The client interface and test contract in PRs #204 and #137
  agree on passing the key separately to `createReport` and sending it as
  `X-Idempotency-Key`; the value is the outbox `local_id`. PR #137 marks the
  server-side replay/no-duplicate E2E case `test.fixme` pending Feature 20. A
  new ID must not be generated for retries. Client-side locking alone is not
  sufficient deduplication.

### ADR 43-4 — Persist-before-send and explicit state machine

- **Decision:** Commit the complete report and evidence locally before
  transmission. Model synchronization using the persisted states in this
  guide.
- **Reason:** The user must not lose a report when connectivity fails during
  submission, and UI status must survive restarts.
- **Consequences:** A local save can succeed while server submission is
  pending. The UI must say `Pending sync`, not claim server receipt. If durable
  persistence fails, block submit and explain the failure.

### ADR 43-5 — Foreground synchronization with bounded retry

- **Decision:** Start sync after local save and on app startup, on browser
  `online` events, and when the user explicitly retries. Process one report at
  a time, oldest first. Use bounded exponential backoff with jitter while the
  app is open. Do not require Background Sync support.
- **Reason:** Browser support and execution guarantees for background sync vary;
  foreground retries are portable and testable.
- **Consequences:** A closed browser cannot be promised to synchronize
  immediately when connectivity returns. The next open or online session
  resumes the outbox. State this plainly in the UI and documentation.

### ADR 43-6 — API contract adapter

- **Decision:** Route all remote calls through a versioned API adapter. The
  adapter follows the report API shape encoded in PR #204 and its source
  contract, `docs/api/locations.yaml`; PR #204 currently supplies only an
  interface and mock, not a production HTTP adapter.
- **Reason:** The reporter UI should not depend on transport naming or server
  response details spread across components.
- **Consequences:** Keep the transport adapter isolated. Verify the actual
  gateway route, auth handling, and response/error envelope against the
  Feature 18 OpenAPI contract when the HTTP client is implemented.

## 5. Data and API contracts

### Local outbox record

The test contract in PR #137 and the reporter PWA contract cited by PR #204
currently define the outbox shape below. Keep the report body in `payload`;
store optional photo blobs separately in IndexedDB, keyed to `local_id`, until
Feature 19's upload contract is available. Do not encode images as base64
strings.

```ts
type QueueState = "pending" | "syncing" | "failed" | "synced";

interface QueuedReport {
  local_id: string; // ULID; also sent as X-Idempotency-Key.
  payload: ReportCreate;
  queued_at: string; // ISO 8601 UTC; local queue time.
  state: QueueState;
  attempts: number;
}
```

`payload.observed_at` records when the waste was observed; `queued_at` records
when the browser saved it. Do not replace `observed_at` with the later sync
time. `synced` may be a transient state during UI confirmation, but the
unsynced outbox is cleared after successful no-photo synchronization, matching
PR #137. If implementation metadata such as a sanitized error or lease
expiration is needed, keep it in a documented extension or companion store
without changing the agreed `ReportCreate` payload.

### Frontend API adapter

The current PR contract snapshot is:

```http
POST /v1/api/locations/reports
Authorization: Bearer <session-access-token>
X-Idempotency-Key: <QueuedReport.local_id>
Content-Type: application/json
```

The `ReportCreate` JSON body allows only these fields:

```ts
interface ReportCreate {
  latitude: number; // -90..90
  longitude: number; // -180..180
  accuracy_m?: number; // 0..10_000
  location_source?: "gps" | "manual_pin";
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
  description?: string; // at most 500 characters
  observed_at?: string; // ISO 8601; not in the future
}
```

The API rejects unknown fields. Reporter and tenant identity come from the
authenticated session; never send reporter IDs or server-managed fields in the
create body. The API response model in PR #204 includes `id`, `tenant_id`,
coordinates, `location_source`, `amount_bucket`, `waste_type`, `description`,
server `status`, reporter identity/role, `observed_at`, `created_at`,
`updated_at`, and `version`. The mock defaults `location_source` to `gps`,
`status` to `open`, and `version` to 1. Treat those mock defaults as contract
evidence to verify against the Feature 18 OpenAPI definition, not as proof of
deployed endpoint behavior. The API report-status values are `open`,
`collection_requested`, `collected`, and `invalid`; these are distinct from the
local outbox states `pending`, `syncing`, and `failed`.

The `ReportApi` interface in PR #204 also has `listReports`, `getReport`, and
`updateReport`; update passes the expected report `version`, sent by a future
HTTP adapter as `If-Match`. Its mock models stale-version failure as HTTP 412
and invalid create/update data as HTTP 422. Feature 43's create/offline flow
must use the same interface rather than call the mock directly.

There is a response-fixture mismatch to resolve: `ReportApi.createReport`
returns the full `Report` type and the implementation mock does so, while the
E2E helper in PR #137 currently mocks a create response containing only
`{ "id": "..." }`. Agree the minimum accepted create response with the Feature
18 owner, then update the E2E mock to match it before using the tests as an
integration gate. Do not weaken runtime response validation to hide this
mismatch.

Photos are **not** fields on `ReportCreate` and must not be sent as multipart
data to this endpoint. Integrate them through Feature 19's separate photo
attachment API after its contract is available. PR #137 marks offline photo
sync as `test.fixme`; retain the local blob until the attachment service
confirms upload.

The adapter must validate response shape at runtime; malformed success
responses are not success. Confirm the exact base URL, auth integration,
response/error envelope, and accepted status codes against the Feature 18
OpenAPI contract before shipping the real HTTP adapter.

### Error classification and retry policy

| Outcome | Local state/action |
|---|---|
| Offline, DNS/connection failure, timeout, rate limit, or server 5xx | Keep report. Return to `Pending sync`. Retry with bounded exponential delay and jitter while app is active. Honor `Retry-After` when supplied. |
| Authentication expired/unauthorized | Keep report. Pause automatic attempts, show sign-in/re-authentication guidance, and retry after session renewal. Never discard the queue. |
| API 422 for a new online submission | Remove the temporary outbox item so the invalid report is not shown as queued; keep the entered values in the form and show safe field-level errors. This matches the online 422 case in PR #137. |
| API 422 while syncing an already queued report | Keep the report and evidence as `Failed`, show the safe field-level explanation, and offer correction/retry. Do not retry unchanged invalid data indefinitely. |
| Forbidden/not permitted | Keep report as `Failed` or paused according to the agreed auth contract; show a safe permissions message and a support/re-authentication route. |
| Idempotent replay | Treat a valid existing-report response as success, show confirmation, and clear the confirmed item from the unsynced outbox. |
| Unknown/malformed response | Keep the stable ID and report. Treat as uncertain/retryable only when safe under server idempotency; log diagnostics without payload, photos, or tokens. |
| Local storage quota/write failure | Do not show queued/saved success and do not send a request before durable save. Preserve form contents in memory while the page remains open and explain how to free space or remove evidence. |

Retry policy must be bounded per active session (maximum attempts and maximum
delay configurable in code with safe defaults), avoid tight loops, and reset
only through an explicit retry or a successful attempt. The outbox remains
available after automatic retries stop. Do not implement deletion of failed
reports as a hidden cleanup behavior.

## 6. Synchronization and concurrency rules

1. Create the stable ID once, atomically persist report and evidence, then
   acknowledge local save to the UI.
2. Select eligible reports in ascending `queued_at` order; break ties by
   `local_id`. Do not let a newer report overtake an older eligible report.
3. Claim one report in a short IndexedDB transaction. Store a lease/claim token
   and expiration so multiple tabs do not submit simultaneously.
4. Never hold an IndexedDB transaction open across a network request.
5. Before sending, persist `syncing`, attempt metadata, and the lease. Send the
   immutable `payload` and stable `X-Idempotency-Key`.
6. On successful response, validate the server report and remove a no-photo
   item from the unsynced outbox before releasing the lease. Show an
   `Synchronized` confirmation; use the server-backed report view for later
   history. Do not retain a confirmed item in the unsynced queue.
7. On transient failure, persist retry metadata, return to `PendingSync`, and
   release the lease. On permanent failure, persist `Failed` and a sanitized
   error.
8. On startup, recover expired claims and stale `Syncing` entries to
   `PendingSync`; safe recovery relies on server idempotency.
9. A manual retry uses the same `local_id` and does not create another
   local item.
10. Use `online` as a hint only; a successful API request is the actual proof
    that the service is reachable.

## 7. Security, privacy, and data handling

- Require the established authenticated session for API submission. Never
  store access tokens, refresh tokens, passwords, or authorization headers in
  the outbox.
- Bind each queued report to the reporter identity that created it. On account
  change, do not submit one user's queued report as another user. Present a
  clear account-mismatch recovery flow without exposing the report to the
  second account.
- Serve the app and API over HTTPS in production. Keep secrets out of
  `VITE_*` variables and all other client bundles; runtime frontend config is
  public.
- Validate file type, size, count, and image decoding on the client for user
  feedback; the server must independently enforce all constraints. Do not trust
  MIME type or file extension alone.
- Render user-supplied text as text, never as HTML. Avoid logging coordinates,
  reporter identifiers, photos, tokens, or complete report payloads.
- Keep failed-error text sanitized and safe for display. Do not expose stack
  traces or server internals to the user.
- Provide an explicit, understandable way to remove a local unsent report and
  its photos, with confirmation. Do not remove a record while it is syncing.
- Document that clearing browser site data, private browsing, storage eviction,
  or switching browsers/devices can remove local-only reports. Do not claim
  IndexedDB is a backup.
- Define retention and account-switch behavior with the project privacy owner;
  avoid collecting extra personal data.

## 8. Accessibility and content requirements

Feature 43 must satisfy the accessibility behaviors below. Feature 44 carries
the catalogue's formal WCAG AA audit, PWA, and internationalization scope; that
does not excuse inaccessible controls in this feature.

- Use semantic headings, landmarks, buttons, form controls, and lists.
- Associate every control with a visible label. Group related radio/checkbox
  controls with `fieldset` and `legend`.
- Provide keyboard access to all location, photo, queue, retry, and removal
  actions. Include a non-map way to choose location.
- Keep a visible focus indicator and sensible tab order. Do not trap focus in
  the form or map.
- Explain errors in text and associate field errors with their controls using
  `aria-describedby`; set `aria-invalid` where appropriate. Focus the error
  summary or first invalid field after failed submission.
- Announce queue state changes and sync results using a polite live region.
  Reserve assertive announcements for blocking failures that require immediate
  attention.
- Pair status colors with text and/or iconography. Do not use color, map pin,
  or visual position as the only status cue.
- Respect reduced-motion settings. Avoid animation as the only feedback.
- Give images meaningful alternative text where relevant; decorative previews
  should not create repeated screen-reader noise. Make remove-photo actions
  uniquely named.
- Make text zoom and reflow work on mobile and desktop. Ensure error and status
  content is not clipped or hidden behind sticky controls.
- Write concise, non-blaming messages. Distinguish “saved on this device” from
  “received by the server.”

### Example status copy

| State | Suggested message |
|---|---|
| Local save, awaiting network | “Saved on this device. It will sync when a connection is available.” |
| Sending | “Syncing report…” |
| Confirmed | “Report synchronized.” |
| Needs attention | “This report could not be sent. Your report is still saved on this device. Review the issue or try again.” |
| Authentication expired | “Sign in again to sync this report. Your saved report will remain on this device.” |
| Storage failure | “This report could not be saved on this device. Free storage or remove a photo, then try again.” |

## 9. Visual design and interaction quality

The reporter interface should be polished enough for public-facing use while
remaining fast and legible in the field.

- Establish a compact design system: spacing scale, type scale, radii, surface
  elevation, focus ring, field states, buttons, status chips, and icon sizing.
- Use a warm-neutral/light canvas with high-contrast content and one consistent
  primary action color. Reserve semantic colors for success, warning, and
  failure, always paired with labels.
- Keep page title, connection state, and queued-report access immediately
  scannable. Do not let decorative branding compete with data entry.
- Make form sections visually distinct and ordered by field workflow:
  location, waste details, evidence, review/submit.
- Give the location picker useful feedback: GPS acquisition/loading, permission
  denied, timeout, unavailable, inaccurate fix, and manual-entry states.
- Give photo selection a clear empty state, progress/processing state, preview,
  per-file removal, and accessible rejection message.
- Prevent accidental double-submit with a disabled/busy state, but do not use
  that as the only duplicate prevention mechanism.
- Distinguish local-save confirmation from server confirmation with both text
  and visual hierarchy.
- Provide skeletons only for remote-loaded content. Prefer intentional empty
  states and inline loading indicators for short actions.
- Use responsive CSS and resilient layouts; never rely on fixed viewport
  dimensions or hover-only affordances.

## 10. Suggested frontend structure

Names may follow existing repository conventions, but preserve these
responsibility boundaries:

```text
frontend/reporter/
├── src/
│   ├── app/                 # App shell, routes, providers, runtime config
│   ├── features/reports/    # Form, review, queue, detail, status UI
│   ├── features/location/   # Geolocation and manual location controls
│   ├── features/evidence/   # File selection, previews, validation
│   ├── domain/              # Report types, validation, lifecycle rules
│   ├── data/
│   │   ├── api/             # Feature 18 adapter and error normalization
│   │   ├── storage/         # IndexedDB schema, migrations, repository
│   │   └── sync/            # Coordinator, lease, retry scheduling
│   └── styles/              # Tokens, global styles, accessible primitives
├── public/                  # Static assets and hosting metadata
├── tests/                   # Unit, component, and browser tests
├── index.html
├── package.json
└── vite.config.ts
```

Keep a single source of truth for report state transitions and validation. Do
not duplicate sync rules in UI components. If the repository already has a
reporter scaffold, adapt its structure instead of creating parallel app
packages.

## 11. Runtime configuration and deployment

### Configuration

Use explicit runtime configuration for public settings such as:

- Reporting API base URL.
- API timeout.
- Supported deployment environment label for diagnostics.
- Optional map/location-provider settings, if the application includes a map.

Use a public runtime JSON file (for example `/runtime-config.json`) so the same
static build can be promoted between environments. Its initial schema should
contain `apiBaseUrl` and any intentionally public optional settings. Validate
the schema and URL at startup before mounting report routes. For local
development, provide an explicit local config and Vite proxy/mock API; do not
silently point local development to production. Show a clear configuration
error screen and fail the deployment smoke check rather than silently using an
empty API base URL. Never embed credentials or private API keys.

### CDN/static hosting requirements

- Build to a deterministic static directory and deploy atomically by version.
- Configure SPA route fallback to `index.html` for app routes.
- Serve hashed JS/CSS assets with long-lived immutable cache headers; keep the
  HTML entry point and runtime config revalidatable so deployments take effect.
- Apply appropriate security headers (including a restrictive Content Security
  Policy compatible with the selected auth flow), MIME types, and HTTPS.
- Configure API CORS for explicit deployed origins, not a wildcard with
  credentials.
- Include source maps only according to the project's privacy/operations
  policy; do not expose secrets in maps.
- Provide a deployment smoke check for app-shell load, runtime config validity,
  and API reachability without requiring a real report or real citizen data.
- Roll back by restoring the previous static asset manifest/runtime config.

Feature 43 does not require the service worker or installability checks in
Feature 44.

### Standalone development interface

The reporter should have its own package and lifecycle under
`frontend/reporter/`; it must not require the dashboard or a backend container
to install, type-check, test, or build. Provide the repository-standard package
scripts for development, production build/preview, lint, type-check, unit
tests, and browser tests. Local development may use a Vite API proxy or an
explicit fake API fixture, but fake behavior must be clearly separated from
production configuration and must never be treated as evidence of API
integration.

## 12. Verification plan

Use the project's prescribed React/Vite, TypeScript, Vitest, and Playwright
tooling where present. Keep tests deterministic and use a fake API, fake clock,
and synthetic photo blobs.

### Unit and component tests

- Reject missing/invalid coordinates, out-of-range values, missing waste type,
  missing amount selection, and unreadable timestamps.
- Accept only the five `amount_bucket` values in the current API contract;
  verify the project-level `unknown` bucket is not sent by the form.
- Generate and preserve a stable client ID and timestamp across retries.
- Verify repository behavior: `QueuedReport` is durable before sync, and local
  write failure is not reported as success.
- Verify state transitions, ULID `local_id`, immutable payload and
  `observed_at`, and unknown IndexedDB schema handling.
- Verify API error mapping, bounded backoff, `Retry-After`, and permanent vs
  transient failure classification.
- Verify location permission denied, timeout, unavailable, and manual-entry
  flows.
- Verify photo preview/removal and validation errors are accessible.
- Verify status announcements, labels, keyboard order, visible focus, and
  text-based validation.

### Browser and end-to-end scenarios

| Scenario | Expected result |
|---|---|
| Submit while offline | Report payload persists in IndexedDB as `QueuedReport` (`local_id`, `payload`, `queued_at`, `state: pending`, `attempts: 0`); no API request occurs. |
| Reload/reopen while offline | Queued item remains in IndexedDB and is shown after the app loads. Cold start with no cached app shell is Feature 44, not this feature. |
| Network returns | Oldest item syncs FIFO; confirmed no-photo item leaves the outbox; UI confirms `Synchronized`. |
| API accepts but response is lost | Retry sends the same `X-Idempotency-Key` value (`local_id`); server-side no-duplicate behavior is owned by Feature 20. |
| Two tabs/open-online flapping | A report is sent once by the client; concurrent tabs do not claim the same item. |
| API 5xx or connection drops | Item remains queued and retries; unsent items remain in FIFO order. |
| API 422 on online submit | Field errors are shown, form values remain editable, and the rejected report is not left in the outbox. |
| API 422 during sync | Item is marked `failed`; unchanged payload is not retried indefinitely. |
| API 401 during sync | Item is retained and waits for authentication recovery; no credential is persisted. |
| IndexedDB quota/write fails | UI does not claim saved or send first; user sees recovery guidance. |
| Account changes | A report from the previous identity is not silently uploaded under the new identity. |
| Keyboard-only use | Complete report workflow and recovery actions are operable without pointer input. |
| Narrow viewport and zoom | Form, errors, status, and actions remain visible and usable without horizontal clipping. |

Tests must not use real identities, production services, real photographs, or
secret credentials. For offline tests, control browser network state rather
than relying on flaky external connectivity.

### Existing PR verification baseline

- **Implementation PR #204:** adds the TypeScript report types, `ReportApi`,
  `ApiError`, and `MockReportApi`, with validation and idempotent replay in the
  mock. Its author reports `pnpm typecheck` passing and 13 Vitest tests passing.
  It does not yet include the form, real HTTP transport, or offline queue.
- **Draft E2E PR #137:** uses Playwright with `page.route` API mocks and
  `context.setOffline`. Its test plan covers form validation, GPS/manual
  location, payload allow-list, 422 errors, double-submit, XSS, IndexedDB
  persistence, FIFO sync, network drops, 401/422/5xx handling, reconnect
  flapping, two tabs, and idempotency-header reuse. The author reports the
  tests compile/list but have not been run against the actual implementation.
- PR #137's test contract keeps selectors and IndexedDB database/store names
  in `tests/e2e/reporter/contract.ts`; those names are explicitly provisional
  until the implementer and tester agree them. Do not treat them as API
  contract fields.
- The PR marks offline photo sync (Feature 19), server-side idempotent replay
  (Feature 20), and cold start with no network (Feature 44) as `test.fixme` or
  out of scope. Remove those blocks only after the dependency is implemented
  and the corresponding test passes.

The test package in PR #137 exposes `test`, `test:reporter`, and `list` scripts
under `tests/e2e/`. The implementation package in PR #204 exposes `test`
(Vitest) and `typecheck`; use those packages at their own roots rather than
assuming a single root package manager/workspace has been established.

### Definition of done

- [ ] A user can submit a valid report with GPS or manual coordinates.
- [ ] Required fields and image constraints are explained and validated.
- [ ] A report and its evidence are durably saved before network submission.
- [ ] Every report has one stable ULID `local_id`, reused as
      `X-Idempotency-Key` for every retry.
- [ ] Queue ordering, concurrency claim, stale-claim recovery, and retry limits
      are implemented.
- [ ] Pending, syncing, and failed queue states persist and are visible as
      text; successful sync gives a visible confirmation and clears the
      unsynced outbox entry.
- [ ] Authentication/account changes cannot cross-submit queued user data.
- [ ] API contract details are reconciled with Feature 18 and covered by adapter
      tests.
- [ ] The Feature 19 photo-upload path is separate from the Feature 18
      `ReportCreate` JSON path; unsynced photo blobs are retained until upload
      confirmation.
- [ ] Toolchain versions are reconciled with `CONTRIBUTING.md` and the E2E
      package before the UI and integration build are finalized.
- [ ] Keyboard and assistive-technology requirements in this guide are tested.
- [ ] The standalone static build, runtime configuration, CDN fallback, and
      documented deployment checks work.
- [ ] Unit/component/E2E checks pass; build and type-check pass; no credentials
      or real personal data are present.
- [ ] Documentation links and Mermaid diagrams render in the published
      Read the Docs site.

## 13. Dependencies, risks, and open integration decisions

### Required coordination

Before the API adapter is finalized, the Feature 43 implementer and Feature 18
owner must agree on:

1. Create endpoint, authentication mechanism, request/response schema, and
   accepted status codes.
2. Confirm `X-Idempotency-Key` and ULID `local_id` with Feature 20; the PR
   interface and test agree on the client header, but the server replay E2E is
   still `test.fixme`.
3. Keep the report-create amount enum at the five values in `ReportCreate`, or
   update the API, mock, and tests together if `unknown` is intended.
4. Confirm the eight waste-type values and `manual_pin` source against the
   Feature 18 contract.
5. Confirm Feature 19's separate photo upload convention, limits, and
   retention/error semantics; PR #204 explicitly has no photo in `ReportCreate`.
6. Retryable error schema, rate-limit response, and `Retry-After` behavior.
7. CORS origins, local-development proxy, and deployed API base URL.
8. Authenticated reporter identity and behavior for reports queued before
   logout, token expiry, or account switch.

Feature 43 is catalogued as depending directly on Feature 18. The backend
capabilities for optional photo upload and duplicate-safe retry are tracked as
Features 19 and 20 respectively; confirm their delivered contract rather than
assuming that a report-create endpoint already accepts multipart photos or an
idempotency key.

### Risks and mitigations

| Risk | Mitigation |
|---|---|
| Browser eviction or user-cleared site data | Explain local-only status; keep local report count visible; never imply local storage is a backup. |
| Server accepted report but client timed out | Stable idempotency identity and server-side deduplication are mandatory. |
| API contract diverges from the PR interface/mock | Keep a single adapter and confirm its route, auth, and response contract against Feature 18/OpenAPI before integration. |
| Reporter and E2E TypeScript versions differ | Resolve the TypeScript 7 vs TypeScript 5.x policy mismatch before combining packages. |
| Large photos exhaust browser quota or upload bandwidth | Enforce agreed limits, show size/progress, preserve report on failure, and avoid base64 expansion. Do not silently discard evidence. |
| Stale `Syncing` record after crash | Expiring lease plus startup recovery and idempotent retry. |
| Account changes with queued reports | Bind queue entry to creator identity; pause and guide recovery instead of cross-account upload. |
| Location permission denied or inaccurate | Manual location input remains fully supported and accessible. |

## 14. Related project references

- [Documentation home](../index.md)

Repository references: `README.md` (objectives and system architecture),
`SUB_MODULES.md` (feature ownership and dependencies), and
`CONTRIBUTING.md` (frontend stack and quality gates). Feature 18's canonical
API guide or OpenAPI document should be linked here when it is available. Until
then, treat the API details in this guide as the frontend integration contract
to negotiate, not as evidence of a shipped endpoint.

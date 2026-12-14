# Reporter IndexedDB lifecycle

> **Feature 43 deep dive — durable local outbox**
>
> This page specifies how a report moves through browser storage, synchronization,
> recovery, and cleanup. The outbox survives reloads; it is not a server backup
> and browser storage can still be cleared or evicted.

[Back to the Feature 43 overview](01-report-form-offline.md).

!!! warning "Database names in the E2E PR are provisional"
    Draft PR #137 currently assumes database `dwms-reporter` and object store
    `outbox`. Its author explicitly says these names must be agreed with the
    implementer. Keep the tests' names in
    `tests/e2e/reporter/contract.ts`; if the implementation chooses different
    names, update that single test contract file with the implementer.

## 1. Storage boundary

Use IndexedDB for structured report records and binary photo data. Do not use
`localStorage` for the outbox, and do not serialize image files as base64.

The current queue contract cited by PRs #204 and #137 is:

```ts
interface QueuedReport {
  local_id: string; // ULID; stable across every retry
  payload: ReportCreate; // immutable API request snapshot
  queued_at: string; // ISO 8601 UTC
  state: "pending" | "syncing" | "failed" | "synced";
  attempts: number;
}
```

`payload.observed_at` means when the waste was observed; `queued_at` means when
the browser persisted the report. Never replace the observation time with the
sync time. The outbox holds reports not yet fully synchronized. For a
no-photo report, successful server confirmation clears the outbox entry and
shows a confirmation in the UI. With photos, retain the report and blobs until
Feature 19 confirms every attachment.

## 2. Database and object-store proposal

The exact database name and stores are not part of the API contract. The
following layout is a recommended implementation proposal; agree it with the
Feature 43 implementer and the E2E author before making tests depend on it.

| Store | Key and indexes | Data |
|---|---|---|
| `outbox` | Key: `local_id`; indexes: `queued_at`, `state` | `QueuedReport` plus documented internal retry/lease metadata if needed. |
| `attachments` | Key: `attachment_id`; index: `local_id` | Original `Blob`, safe filename/type/size metadata, and attachment upload state. Keep blobs separate from JSON payloads. |
| `meta` | Key: a stable metadata key | Database migration marker and cross-tab coordination/account-binding metadata. Never store credentials. |

If implementation starts with only an `outbox` store, add stores through a
versioned migration rather than changing the test contract silently. Keep the
canonical API `payload` identical to `ReportCreate`; local-only metadata must
not leak into request JSON.

### Suggested local attachment record

This is a storage-only proposal, not a Feature 19 API schema:

```ts
interface LocalAttachment {
  attachment_id: string;
  local_id: string;
  blob: Blob;
  filename: string;
  media_type: string;
  size_bytes: number;
  state: "pending" | "uploading" | "failed" | "uploaded";
}
```

Validate files before persistence for user feedback, then let the server
independently enforce its limits. Keep upload-specific fields out of
`ReportCreate`.

## 3. Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending: valid report saved to IndexedDB
    Pending --> Syncing: one tab claims item
    Syncing --> Pending: transient failure or authentication pause
    Syncing --> Failed: permanent rejection of queued item
    Failed --> Pending: user retries or corrects report
    Syncing --> Confirmed: API accepts report and required attachments
    Confirmed --> [*]: remove outbox record and local blobs
```

For a new online submission, an in-flight local record may be created before
the request so a timeout can be recovered safely. If the API returns `422` for
that new submission, remove the rejected temporary outbox entry, keep the form
values editable, and show field errors. If an already queued offline report
gets `422` during retry, keep it as `failed` so the user can review/correct it.

### Create and sync sequence

1. Validate the form and create one ULID `local_id`.
2. Capture `observed_at` once; preserve it unchanged across retries.
3. In one IndexedDB write transaction, store the immutable API `payload` and
   `QueuedReport`. If photo blobs are selected, store them in the same
   transaction in the attachment store.
4. Commit the transaction before showing “Saved on this device” or sending the
   request. If the transaction fails, do not claim success or send the report.
5. Claim the oldest eligible record, persist `syncing` and an expiring claim,
   then commit. Perform HTTP outside any IndexedDB transaction.
6. Send `payload` with `X-Idempotency-Key: <local_id>`.
7. On transient/network error, persist `pending`, increment `attempts`, and
   retain the payload and blobs.
8. On a permanent rejection of an already queued item, persist `failed` and
   safe, user-displayable error details. Do not spin-retry an unchanged `422`.
9. On successful report response, upload any attachments through Feature 19.
   Keep local blobs until each required upload is confirmed. Once the report
   and attachments are accepted, remove the outbox item and local blobs.
10. If the API accepted the report but the response was lost, retry with the
    exact same `local_id`; server idempotency is required to avoid duplicates.

No IndexedDB transaction may remain open across `fetch`, a file upload, or any
other network wait.

## 4. Cross-tab coordination and startup recovery

- Claim only one eligible item at a time and process items FIFO by
  `queued_at`, using `local_id` as a deterministic tie-breaker.
- Store an expiring claim/lease before making a request so two tabs do not
  submit the same item concurrently. Never rely on the browser's `online`
  event as proof that the API is reachable.
- On startup, inspect stale `syncing` entries. If their claim expired, return
  them to `pending` and retry using the same idempotency key.
- Use a transaction for claim acquisition and state change; release the claim
  in a transaction after the outcome is persisted.
- If an account changes, pause reports bound to the previous principal. Never
  silently submit them under the new account. Store only the minimum
  non-secret principal identifier needed for this check, outside the API
  payload.

## 5. Schema versioning and migration

1. Open the database with an explicit integer version. Treat the IndexedDB
   database version as the schema version; do not add a different
   `schemaVersion` to `ReportCreate`.
2. Create new object stores and indexes only in `onupgradeneeded`.
3. Make migrations transactional and preserve every pending/failed record and
   attachment. Never clear the outbox as a migration shortcut.
4. Test upgrades from an empty database and every supported previous version,
   including records in `pending`, `syncing`, and `failed`.
5. Close connections on `versionchange` so another tab can upgrade. Tell the
   user to refresh if an old tab blocks the upgrade.
6. If a database was created by a newer application version, do not delete or
   reinterpret it. Show an update-required state and retain the data.
7. If a record is malformed or has an unsupported payload version, quarantine
   it for recovery/diagnostics rather than silently dropping it.

## 6. Quota, retention, and user-directed deletion

- Browser quota and eviction are not guaranteed. Use storage estimates as
  advisory information only; an estimate does not guarantee a later write.
- Handle `QuotaExceededError` explicitly. Do not send before the durable write
  succeeds and do not show a success-shaped fallback.
- Do not automatically delete `pending` or `failed` reports by age or attempt
  count. Ask for user confirmation before deleting an unsent report and its
  evidence.
- Delete a confirmed report's local outbox record and attachment blobs only
  after API confirmation. A user-facing `Synchronized` message may remain
  temporarily; long-term history comes from the server.
- Clearing site data, private browsing, browser/device changes, or storage
  eviction can remove local-only reports. State this plainly in the UI; do not
  present IndexedDB as backup storage.
- Do not store access tokens, passwords, full authorization headers, or
  unnecessary personal information in IndexedDB. Browser storage is not
  equivalent to encrypted server storage.

If the app uses `navigator.storage.persist()`, treat it as a best-effort
request, not a guarantee or replacement for quota handling.

## 7. Verification checklist

- [ ] A queued report survives reload and reopening a tab.
- [ ] A failed local write does not create a network request or success message.
- [ ] A retry preserves `local_id`, `payload`, and `observed_at`.
- [ ] Successful no-photo synchronization empties the outbox.
- [ ] Photo blobs remain until Feature 19 confirms upload.
- [ ] An API `401` retains the report and pauses until authentication recovers.
- [ ] A queued report rejected with `422` is retained as `failed`; an online
      new submission rejected with `422` is removed from the outbox while the
      form remains editable.
- [ ] Retryable `5xx` and network failures do not cause a tight loop.
- [ ] FIFO order is maintained, and two tabs do not send one item concurrently.
- [ ] Expired claims recover after reload/crash without changing the idempotency
      key.
- [ ] Migrations preserve pending reports and evidence; unsupported versions
      are not silently erased.
- [ ] Explicit deletion removes both the report and its linked local evidence.
- [ ] Tests agree with the database/store names in
      `tests/e2e/reporter/contract.ts`.

## Related guides

- [Feature 43 overview](01-report-form-offline.md)
- [API contracts and examples](02-api-contracts.md)
- [Developer quickstart](../guides/02-developer-quickstart.md)

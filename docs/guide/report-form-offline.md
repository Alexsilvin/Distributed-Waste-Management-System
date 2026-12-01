# Report form and offline reporting

Feature 43 documents the citizen and field-agent report form, including how
reports are retained and synchronized when network connectivity is unavailable.

## Purpose

The report form lets an authorized user submit the information needed to
create or update a waste-location report.

## Report fields

| Field | Required | Description |
|---|---:|---|
| Location | Yes | GPS coordinates or a manually dropped map pin |
| Estimated amount | Yes | Empty, low, moderate, high, overflow, or unknown |
| Waste type | Yes | Type or category of waste |
| Photo evidence | No | One or more photographs |
| Reporter | Yes | Authenticated reporter identity |
| Timestamp | Yes | Time captured by the device |

## User flow

1. Open the reporter application.
2. Capture the current GPS location or manually select a location on the map.
3. Select the waste type and estimated amount.
4. Optionally attach photo evidence.
5. Submit the report.
6. When connectivity is available, the application sends the report to the
   location-reporting API.

## Offline behavior

The application must queue a valid report locally when the network or API is
unavailable.

- Keep the report, selected location, timestamp, and photo data in local storage.
- Mark the queued report as `Pending sync`.
- Do not send duplicate reports while synchronization is in progress.
- Automatically retry synchronization when connectivity returns.
- Assign a stable client identifier to every report.
- Show whether each report is pending, syncing, synchronized, or failed.
- Preserve queued reports across page refreshes and application restarts.

When synchronization succeeds, the application must replace or update the
queued copy using the server-assigned report identifier and display a
confirmed state.

## Retry and conflict rules

Synchronization should use short, bounded retries. The application must retain
failed reports locally and allow the user to retry manually.

If the server receives the same report more than once, it should recognize the
stable client identifier and return the existing report rather than create a
duplicate.

## Offline reporting scenarios

### Field agent loses connectivity

The field agent submits a complete report without service. The application
stores it in the local queue and continues to allow additional reports.

### Connectivity returns

The application synchronizes queued reports in creation order, updates their
status, and shows the reports on the map after successful API confirmation.

### Synchronization fails

The application preserves the report and its evidence, records a visible error
state, and offers a manual retry.

## Validation requirements

The implementation must prevent submission when:

- Coordinates are missing or invalid.
- The waste type is missing.
- The estimated amount is missing.
- The timestamp cannot be read.

The implementation must not require real citizen data in tests or
documentation examples.

## Accessibility requirements

The form should support keyboard navigation and assistive technology:

- Associate labels explicitly with form controls.
- Display validation errors in text, not by colour alone.
- Keep focus visible.
- Use status text for pending, failed, and synchronized reports.
- Do not rely only on map interaction for location selection.

## Related specifications

- Project objectives: `README.md`
- Contributing guide: `CONTRIBUTING.md`
- Sub-module catalogue: `SUB_MODULES.md`

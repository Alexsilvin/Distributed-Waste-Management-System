# Report form and offline reporting

> **Feature 43 — user guide draft**
>
> This guide describes the planned reporter workflow. Check the implemented
> form before treating field labels or screen controls as final; the current
> implementation and E2E PRs are still in progress.

## Before you start

- Sign in with an authorized citizen or field-agent account.
- Allow location access if you want to use GPS. Manual coordinate entry or
  another accessible location-selection method must remain available.
- The app can queue reports while it is open and the network is unavailable.
  Opening the app for the first time without a connection requires the later
  Feature 44 service-worker work.

## Create a report

1. Open **New report**.
2. Set the waste location using GPS or the manual location control. Check the
   displayed coordinates and accuracy before continuing.
3. Choose an estimated amount: **Empty**, **Low**, **Moderate**, **High**, or
   **Overflow**. The current report API contract does not accept the map's
   `unknown` bucket.
4. Choose a waste type: **Household**, **Plastic**, **Organic**,
   **Construction**, **Electronic**, **Hazardous**, **Mixed**, or **Other**.
5. Optionally add a short description (up to 500 characters).
6. Review the report and submit it. The observation time is captured by the
   app; reporter identity comes from the signed-in session.

Photo evidence is planned through Feature 19's separate attachment API. It is
not part of the current Feature 18 report-create request, so do not assume that
photo upload is available until the implemented app and API confirm it.

## When the network is unavailable

- The app should save the report on this device and show **Pending sync**.
- Leave the app open or return when connectivity is available. The app retries
  pending reports in the order they were captured.
- A successful no-photo report is removed from the unsynced queue and shown as
  synchronized. The server-backed report view is the source for later history.
- A report rejected during queued sync remains visible as **Failed**. Review
  the displayed field error, correct the report if the app allows it, and retry.
- If sign-in expires, sign in again. The app should retain the report and
  resume syncing afterward.

Do not clear browser site data, use private browsing, or switch devices before
pending reports have synchronized; browser-local reports are not a backup.

## If something goes wrong

| What you see | What to do |
|---|---|
| Location cannot be read | Retry GPS or use the manual location control. Confirm latitude/longitude and accuracy. |
| A field error appears | Follow the text beside the field; form values should remain available for correction. |
| `Pending sync` remains visible | Keep the report on this device and retry when connectivity returns. |
| Sign-in is required | Re-authenticate with the account that created the report. |
| Local storage error | Do not close the page until you have followed the app's recovery message; the report may not have been saved. |

## More detail

- [Feature 43 technical reference](../reference/01-report-form-offline.md)
- [API request and response examples](../reference/02-api-contracts.md)
- [Local queue and storage behavior](../reference/03-indexeddb-lifecycle.md)
- [Developer quickstart](02-developer-quickstart.md)

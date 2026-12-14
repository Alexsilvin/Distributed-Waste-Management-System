# Reporter frontend (Feature 43)

The reporter frontend lets authenticated citizens and field agents create
waste-location reports, retain submissions during network interruptions, and
sync them with the Location Reporting API.

> **Documentation status:** These pages describe the agreed design and PR
> contracts. The reporter UI and production HTTP/offline integration are not
> yet verified end to end. Follow the status notes on each page and update
> user-facing instructions when the implemented interface is available.

## Documentation by role

### Guides

- [Report form and offline reporting](guides/01-report-form-offline.md) —
  user-facing workflow and recovery steps.
- [Developer quickstart](guides/02-developer-quickstart.md) — prerequisites,
  local checks, and Playwright workflow.

### Technical reference

- [Report form implementation reference](reference/01-report-form-offline.md) —
  scope, architecture, decisions, accessibility, deployment, and acceptance
  criteria.
- [API contracts and examples](reference/02-api-contracts.md) — module
  boundaries, request/response types, and API examples.
- [IndexedDB lifecycle](reference/03-indexeddb-lifecycle.md) — outbox schema,
  migrations, retries, recovery, storage limits, and cleanup.

## Related project documentation

- [Project documentation home](../index.md)
- [Documentation contribution policy](../CONTRIBUTING-docs.md)
- [Version française](fr/index.md)

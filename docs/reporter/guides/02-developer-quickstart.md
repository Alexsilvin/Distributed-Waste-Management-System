# Reporter frontend developer quickstart

> **Feature 43 deep dive — local development and verification**
>
> This page gives copyable commands for the reporter package and its Playwright
> tests. It also distinguishes commands that exist in the current PRs from
> commands that require the unfinished React/Vite application.

[Back to the Feature 43 overview](../reference/01-report-form-offline.md).

!!! warning "The app is not runnable from the documentation branch yet"
    The current docs branch does not contain `frontend/reporter/package.json`
    or `tests/e2e/package.json`. Implementation PR #204 and draft test PR #137
    were reported open during the source review. PR #204 adds a TypeScript
    API model/mock package, but no page entry point or `dev` script. The steps
    below become executable after those package files are integrated; the
    browser suite also requires the form implementation.

## 1. Prerequisites

| Tool | Requirement |
|---|---|
| Node.js | 20+ per project conventions. |
| Corepack | Use it to activate the reporter package's pinned pnpm version. |
| pnpm | Reporter package declares `pnpm@12.26.0`; use pnpm consistently rather than mixing package managers. |
| Chromium | Install through Playwright before running reporter browser tests. |
| Backend | Not required for the PR #204 mock/unit tests or PR #137 mocked E2E tests. Real API verification requires Feature 18. |

Confirm the available runtime:

```bash
node --version
corepack --version
```

Resolve the TypeScript policy mismatch before integrating the packages:
PR #204 requests TypeScript `^7.0.2`, while `CONTRIBUTING.md` specifies 5.x and
PR #137 pins TypeScript `5.6.3`.

## 2. Reporter API scaffold checks

Run these commands from the reporter package root after PR #204 is merged or
otherwise present in your working tree:

```bash
cd frontend/reporter
corepack enable
corepack prepare pnpm@12.26.0 --activate
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
```

The package scripts currently provided by PR #204 are:

| Command | What it verifies |
|---|---|
| `pnpm typecheck` | TypeScript API types and mock compile without emitting files. |
| `pnpm test` | Vitest unit tests for the in-memory `MockReportApi`. |

The author reports these checks passing for PR #204: typecheck clean and 13
Vitest tests passing. They do **not** prove that the reporter UI, real HTTP
transport, IndexedDB queue, or photo upload works.

### Starting the web app

The current PR #204 package does not provide `dev`, `build`, or `preview`
scripts and does not add the app entry point. Do not expect this command to
work until the implementation PR adds the React/Vite app and package scripts:

```bash
cd frontend/reporter
pnpm run dev -- --host 127.0.0.1
```

When available, the development server should print its local URL (the E2E
default is `http://localhost:5173`). Keep the server running in one terminal.
Use the runtime/API configuration described in the
[Feature 43 overview](../reference/01-report-form-offline.md); never point
local development at production or put secrets in Vite-exposed variables.

## 3. Playwright reporter tests

Run from the E2E package root after draft PR #137 is integrated:

```bash
cd tests/e2e
pnpm install
pnpm exec playwright install chromium
pnpm run list
```

`pnpm run list` invokes the package's `playwright test --list` script. It
confirms test discovery only; it does not run the browser tests.

With the reporter app running in another terminal:

```bash
cd tests/e2e
REPORTER_URL=http://localhost:5173 pnpm run test:reporter
```

The test package defaults `REPORTER_URL` to `http://localhost:5173`. Set it to
the app's actual local URL when the port differs. The specs mock the report
API with Playwright routing and simulate connectivity using
`context.setOffline`; the mocked E2E suite does not require the backend.

The current draft reports that the tests compile/list but have not been run
against the real reporter UI. Some cases are intentionally blocked:

- Offline photo synchronization waits for Feature 19.
- Server-side idempotent replay waits for Feature 20.
- Cold-start offline app-shell behavior belongs to Feature 44.

Do not treat a successful test listing as a passing end-to-end run. Remove
`test.fixme` only when the dependency is implemented and the test passes.

## 4. Recommended two-terminal workflow

After the implementation adds the app server command:

**Terminal 1 — reporter UI**

```bash
cd frontend/reporter
pnpm install --frozen-lockfile
pnpm run dev -- --host 127.0.0.1
```

**Terminal 2 — browser suite**

```bash
cd tests/e2e
pnpm install
REPORTER_URL=http://localhost:5173 pnpm run test:reporter
```

Use the package lockfile when available. The reporter package has a pnpm
lockfile in PR #204; the E2E PR currently documents installation but does not
establish a shared workspace or package-manager lockfile contract. Avoid
installing dependencies from the repository root unless a workspace is added.

## 5. Real API verification

The API unit/mock checks and mocked E2E tests validate client behavior without
the backend. To verify actual persistence and idempotency:

1. Start the Feature 18 API and its required services using their documented
   local setup.
2. Configure the reporter's API base URL for that local environment.
3. Use a synthetic report and a test identity.
4. Confirm the API's response against
   [the API contract guide](../reference/02-api-contracts.md).
5. Retry with the same ULID and verify that Feature 20 returns the existing
   report rather than creating a duplicate.
6. Verify photos only after Feature 19 is available; upload and retry behavior
   is separate from report creation.

Never use production credentials or real citizen data for local verification.

## 6. Troubleshooting

| Symptom | Check |
|---|---|
| `frontend/reporter` or `tests/e2e` does not exist | The associated PR is not merged into this branch; switch to an integrated implementation branch or wait for the merge. |
| `pnpm run dev` is missing | The current API scaffold has no app entry point/dev script. This is expected until the reporter UI is implemented. |
| Typecheck fails on TypeScript version | Check the package's pinned version and resolve the documented TypeScript 7 vs. 5.x project policy mismatch. |
| `pnpm run test:reporter` cannot connect | Start the reporter dev server and verify `REPORTER_URL` and port. |
| Playwright reports missing browser | Run `pnpm exec playwright install chromium` from `tests/e2e`. |
| Tests fail before UI implementation | PR #137 is a WIP contract suite; the author expects failures until the implementation exists. Distinguish expected missing-feature failures from test harness failures. |
| API returns 401/422/5xx | Check session setup and follow the status-specific recovery behavior in the [API guide](../reference/02-api-contracts.md). |

## 7. Documentation preview

To preview the MkDocs documentation site from the repository root:

```bash
python -m pip install -r docs/requirements.txt
python -m mkdocs serve
```

Open the local URL printed by MkDocs. For a strict production-style check, run:

```bash
python -m mkdocs build --strict
```

## Related guides

- [Feature 43 overview](../reference/01-report-form-offline.md)
- [API contracts and examples](../reference/02-api-contracts.md)
- [IndexedDB lifecycle](../reference/03-indexeddb-lifecycle.md)

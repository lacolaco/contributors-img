# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## What this is

contrib.rocks — a service that renders a repository's GitHub contributors as a single SVG image, served at
`GET /image?repo=<owner>/<repo>`. The image is embedded in READMEs, so it is fetched by GitHub's camo proxy far
more often than by browsers. Caching and cheap responses matter more than request-time freshness.

## Commands

Package manager is **pnpm** (`pnpm@10.8.1`); Node version is pinned in `.node-version`. Nx targets are declared
in each `apps/*/project.json`.

```bash
pnpm install                      # required before any nx command

pnpm nx serve api                 # Go API on :3333 (needs GitHub auth config, see below)
pnpm nx serve webapp              # Angular dev server, proxies /image and /api to :3333
pnpm nx serve worker              # worker via tsx — also defaults to :3333, so set PORT to run it
                                  # alongside the API; its one route needs ADC + BigQuery access

pnpm nx test api                  # go test ./... in apps/api
pnpm nx test golib                # go test ./... from the repo root — covers every Go package
pnpm nx test webapp               # Karma + ChromeHeadless, single run
pnpm test:ci                      # all projects

pnpm lint                         # go vet + eslint across projects
pnpm format                       # gofmt -w + prettier -w
pnpm build:all:production         # despite the name, builds only webapp
```

Running a single Go test: `cd apps/api && go test ./internal/service/image/ -run TestName`.

Regenerating the `cupaloy` snapshots under `go/renderer/.snapshots` and `go/dataurl/.snapshots`:

```bash
UPDATE_SNAPSHOTS=true go test -count=1 ./apps/api/go/...
```

Do **not** use the `test:u` package script. It expands to a bare `nx test` with no project and exits 1; supplying
a project makes it worse, because `nx.json` caches the `test` target and `UPDATE_SNAPSHOTS` is not part of the
hash — Nx replays a cached success without ever starting `go test`, so the snapshots are silently not rewritten.
`-count=1` defeats Go's own test cache for the same reason.

The `worker` project's `test` and `lint` targets are `echo` stubs — it has no tests and is not linted.

## Local setup for the API

The API authenticates to the GitHub API either as a GitHub App installation or with a static personal access
token. `config.Load` returns an error and the server exits unless one of the two is fully configured.

- GitHub App: set `GITHUB_APP_ID`, `GITHUB_APP_INSTALLATION_ID` (both integers), and `GITHUB_APP_PRIVATE_KEY` (the
  PEM-encoded private key, verbatim). All three must be set together — a partial set is treated as a
  misconfiguration and `Load` errors rather than silently falling back. When all three are set, the App takes
  priority even if `GITHUB_AUTH_TOKEN` is also set.
- Static token fallback: if none of the three App variables are set, `GITHUB_AUTH_TOKEN` is used instead. This is
  the normal path for local development, since registering a GitHub App is unnecessary friction for that.

`main.go` calls `godotenv.Load()` and the `serve` target runs `go run .` with `cwd` = `apps/api`, so put whichever
variables you use in `apps/api/.env`. Verify `git check-ignore apps/api/.env` exits 0 before writing a real token
or private key into it — both are GitHub credentials, and a leaked one has to be revoked, not un-pushed.

Without Google credentials **and** `CACHE_STORAGE_BUCKET`, `NewServicePack` falls back to an in-memory cache
instead of GCS. That is the normal local configuration.

## Architecture

Three deployables, one Nx workspace:

| Project  | Path           | Stack                        | Deploy target                        |
| -------- | -------------- | ---------------------------- | ------------------------------------ |
| `api`    | `apps/api`     | Go 1.25, Gin, OpenTelemetry  | Cloud Run (image built by `ko`)      |
| `webapp` | `apps/webapp`  | Angular 22 standalone + Material | Firebase Hosting                 |
| `worker` | `apps/worker`  | Node, Hono, BigQuery→Firestore | Cloud Run (`--source`, buildpacks) |

`@nx/angular` has no imports anywhere in this repo and generates nothing here — but it must stay a devDependency
regardless. `nx migrate` reads a package's `packageJsonUpdates` ladder only from a package that is already in
`package.json`; if `@nx/angular` is missing, none of its Angular-version-lockstep entries run, and `@angular/material`,
`@angular/cdk`, `zone.js`, and `angular-eslint` silently stop tracking `@angular/core`. Re-adding it after the fact
with `nx add` does not backfill the skipped ladder — it must already be declared, at the version the workspace is
actually on, before `nx migrate` runs. Its weight depends on the Nx version, so measure it rather than quoting an
old number. At Nx 23.1.1 it depended on `@nx/rspack`, which dragged in `@rspack/binding-*` for every published
target; at 23.2.1 `@nx/rspack`, `@nx/webpack` and `@nx/module-federation` are only optional peer dependencies of
`@nx/angular`, and `pnpm-lock.yaml` holds no `@rspack/binding-*` entry. Count out of `pnpm-lock.yaml`, not out of
`node_modules/.pnpm`, which keeps entries from earlier installs. A `du` total is the *logical* size — pnpm clones from
the global store, so it overstates what a removal would reclaim. Before quoting any number in a decision about dropping
the package, measure the **difference** between installs with and without the `package.json` line.

`istanbul-lib-instrument` is the same shape for a different reason. Nothing here imports it and no target sets
`codeCoverage`, but `@angular/build` demoted it from a plain dependency in v21 — where it was installed
transitively — to an **optional** peer in v22, so it now vanishes unless the workspace declares it. The Karma
builder loads it only when `--code-coverage` is passed, and throws `The 'istanbul-lib-instrument' package is
required for code coverage but was not found` if it is missing. An optional peer produces no install-time
warning, so nothing else signals the loss. `karma-coverage` is declared for the same capability; drop one and you
must drop both.

TypeScript's version is a separate trap: it looks unmanaged, but `@nx/workspace`'s own `packageJsonUpdates` owns
it — until it doesn't. Read the chain out of `node_modules/@nx/workspace/migrations.json` (`packageJsonUpdates`,
package `typescript`) first. At Nx 23.2.1 it is still two rungs — `21.2.0` → `~5.8.2` and `21.5.0` → `~5.9.2` —
and two independent filters decide whether either fires.

- **The migration window**, applied first: `filterPackageJsonUpdates` (`migrate.js:313`) drops any rung whose own
  version is below the *installed* version of the migrating package, or above the target. Both rungs sit at 21.x,
  so migrating `@nx/workspace` 22 → 23 never reaches them. A rung is reachable only during the migration that
  crosses it — the same mechanism that requires `@nx/angular` to be declared at the version the workspace is on.
- **The `requires` gate**, checked second: `>=5.7.0 <5.8.0` and `>=5.8.0 <5.9.0` against the workspace's *current*
  TypeScript — now `6.0.3`, outside both.

**So, after every `nx migrate`: read the `typescript` rungs out of the freshly installed
`node_modules/@nx/workspace/migrations.json`. If a reachable rung names a version, set `package.json`'s
`typescript` by hand to it — nothing sets it for you, and a skipped window is not a reason to assume the current
value is right. If no rung reaches, the ladder is exhausted and the peer range of `@angular/compiler-cli` and
`@angular/build` becomes the only remaining constraint; take the newest version inside it.** That is how this
workspace reached `6.0.3`: Angular 22 requires `>=6.0 <6.1`, and no rung for TypeScript 6 exists anywhere in
`@nx/*` or in Angular's own `ng-update` `packageGroup`. Confirm the ladder is exhausted before falling back — while
a rung is still reachable the peer range is only a lower bound it happens to satisfy, not the ladder's
destination. Do not reach for `--interactive` to collect the rungs: it is force-disabled whenever `isCI()` is true,
hangs waiting on a real TTY otherwise, and forcing input through a pseudo-terminal produced actively wrong results
(stopped mid-chain at an intermediate version, and answered an unrelated Nx Cloud telemetry consent prompt it
happened to also raise). Nx 23 deprecates it outright — removal in v24 — in favour of `--include` (`required` /
`optional` / `all`, also `migrate.include` in `nx.json`), which falls through to `all` without a TTY. The
`x-prompt` these rungs carry is not a filter: `migrate.js:192` reads it only under `--interactive`.

The app is not zoneless — but from Angular 21 on, that is no longer the default. v21 flipped the `ZONELESS_ENABLED`
token's default factory to `true`, so `app.config.ts` has to call `provideZoneChangeDetection()` to stay
zone-based; that call is what supplies `ZONELESS_ENABLED: false`. It is not leftover boilerplate from the
migration — deleting it silently makes the app zoneless.

**No test covers that decision.** The Karma builder synthesizes its own `provideZoneChangeDetection()` into a
generated test module whenever `zone.js` appears in the target's `polyfills`
(`@angular/build/src/builders/karma/application_builder.js`), so a bootstrap that lost the provider still passes
the suite. Only loading the deployed page exercises it.

`apps/api/go/` is a separate Nx project named **`golib`** (tag `lib`), holding `apiclient`, `compress`, `dataurl`,
`env`, `httptrace`, `model`, `renderer`, `util`. The boundary is Gin and app config — **not** cloud SDKs:
`go/apiclient` constructs the BigQuery / Firestore / Logging / Storage clients and `go/httptrace` wraps
OpenTelemetry. A new GCP client belongs in `go/apiclient`, not in `internal/`. `apps/api/internal/` holds what
knows about Gin, config, and service wiring — `internal/service/services.go` is where GCS-vs-in-memory cache is
decided. `api` declares `implicitDependencies: ["golib"]`.

One Go module, `contrib.rocks`, rooted at the repo root — not at `apps/api`. Import paths are
`contrib.rocks/apps/api/...`.

### Request flow for `GET /image`

`internal/api/image` (bind + validate params) → `image.Service.GetImage` (cache lookup; on hit, return) →
`contributors.Service.GetContributors` (its own cache, then GitHub API) → `image.Service.RenderImage`
(fetch every avatar, inline as base64 data URL, render SVG, write to cache) → `usage.Service.CollectUsage`.

Every avatar is inlined as a base64 data URL rather than referenced by URL, so the SVG is self-contained. That
makes rendering expensive — one HTTP request per contributor, parallelised with `errgroup` — which is why the
cache is load-bearing rather than an optimisation. Keep this in mind before adding work to the render path.

Handlers depend on service *interfaces* declared in the consuming package (`api/image/api.go`), not on the
concrete service structs. Wiring happens in `internal/service/services.go`.

GitHub API rate limit errors (`*github.RateLimitError` / `*github.AbuseRateLimitError`) are never retried and
never awaited — `internal/github/api.IsRetryableError` excludes them so queued requests don't all fire again the
instant the limit resets. They surface to the handler as `*model.RateLimitedError` and the response is 503 with
`Retry-After` and a matching `Cache-Control: public, max-age=<seconds>`, so that any cache in front of the API
which honours it stops re-requesting the same repository while the limit is exhausted. Whether camo caches a 503
has not been verified. `contributors.fetchAllContributors` also caps
pagination at `maxContributorPages` (10 pages / 1000 contributors) for the same quota-conservation reason.

### Caching

Both layers share one `AppCache` (GCS bucket in deployed environments, in-memory locally). Keys are built only in
`internal/service/internal/cachekey`:

- contributors JSON — `contributors/v1.2/{owner}--{repo}.json`
- rendered image — `image/{owner}--{repo}--{anon|noanon}_{max}_{columns}.svg`

**The image key carries no renderer version.** Changing SVG output does not invalidate cached images; the
contributors key has an explicit `v1.2` for exactly that reason. If you change `go/renderer` output, plan for
stale entries — responses also carry `cache-control: max-age=259200` (3 days) plus an ETag.

Renderer defaults live in `internal/service/image/options.go` (max 100, 12 columns, 64px items) and are applied by
`normalizeRendererOptions` before the cache key is computed, so `?max=0` and no `max` hit the same entry.

### webapp ↔ worker coupling

The worker has a single route, `/update-featured-repositories`. It queries the BigQuery table
`contributors-img.repository_usage.weekly_repository_usage` and writes `featured_repositories` and `usage_stats`
documents into the Firestore collection named after `APP_ENV`. That table is not defined in this repo; the API
emits the matching per-request records as structured logs under the `repository-usage` log group
(`internal/service/usage`), and the pipeline between the two lives in GCP config, not here.

The webapp reads only one of those two documents: `{collection}/featured_repositories`, from the single Firestore
call site in `app/shared/featured-repository/firestore.ts`. **`usage_stats` has no reader in this repo** — the
worker writes it and nothing here consumes it, so changing its shape does not break the webapp.

The collection comes from `environment.firestoreRootCollectionName`. All three `src/environments/environment*.ts`
import the same `firebaseConfig.prod` (`firebase-config.ts` defines no other key), so every environment points at
the one `contributors-img` Firebase project; they differ in `firestoreRootCollectionName`
(`development` / `staging` / `production`) and in `production`, which is `false` only in `environment.ts`.
Environment separation here is by collection, not by project. `firebase/firestore.rules` makes all three
collections world-readable and client-write-denied.

### Usage log dataset

The `repository-usage` sink in the `contributors-img` project exports the `repository-usage` log group to the
`repository_usage` dataset in `asia-northeast1`. It writes date-sharded tables
(`run_googleapis_com_stderr_YYYYMMDD`, no partitioned tables) with this filter:

```
logName="projects/contributors-img/logs/repository-usage"
OR labels.groupId="repository-usage"
```

The same dataset holds the legacy shards `repository_usage_YYYYMMDD` and the worker's `weekly_repository_usage` view.
Legacy rows run from 2021-10-17 to 2022-08-13 10:43 UTC; the `20220814` shard exists but is empty. The current format
starts at 2022-08-13 05:23 UTC, so the two overlap for about five hours on 2022-08-13. The worker's BigQuery client sets
no job location; BigQuery infers `asia-northeast1` from the referenced dataset. The sink's writer identity
(`service-484218711641@gcp-sa-logging.iam.gserviceaccount.com`) holds `WRITER` on the dataset. The `request_log` dataset
and `req2bq` sink are unrelated.

Until 2026-10-03 `repository_usage` was a `US` dataset. BigQuery cannot change a dataset's location, so the move
went through a temporary second export, `repository_usage_tokyo`: the US dataset and its sink were deleted,
`repository_usage` was recreated in `asia-northeast1` under the same name, every shard was copied in from
`repository_usage_tokyo` with matching row counts, the view was recreated with the same SQL, and then
`repository_usage_tokyo` and its sink were deleted.

To copy shards between datasets, run `bq cp -n` once per shard. A BigQuery Data Transfer `cross_region_copy`
config does not work here: `bq mk --transfer_config` stops at an interactive OAuth consent (`version_info`). Compare
shards by row count from `__TABLES__` with `--maximum_bytes_billed`. Views are not tables and are not copied.

## Deployment

- Push to `main` → `deploy-staging.yml` deploys all three to staging.
- `release-please.yml` maintains a release PR; merging it triggers `deploy-production.yml` at the release SHA.
- `deploy-production.yml` also accepts `workflow_dispatch` with an arbitrary `ref`.
- Firebase Hosting rewrites `/image` and `/api/**` to the Cloud Run API service, so the webapp and API share an
  origin in production. Locally, `proxy.conf.json` reproduces this.

Conventional commits are required — release-please derives versions and CHANGELOG from them.

## Dependency updates

Renovate (`.github/renovate.json`) is the only bot that opens dependency update PRs. Dependabot security updates
are turned off in the repository settings. A PR authored by `app/dependabot` means that setting was turned back on
— it happened once between August and October 2026 — so turn it off again
(`gh api -X DELETE repos/lacolaco/contributors-img/automated-security-fixes`) before closing those PRs, or
Dependabot reopens them.

- **Keep Dependabot alerts and the dependency graph enabled.** Renovate's `vulnerabilityAlerts` reads GitHub's
  alerts; turning them off does not move security PRs to another path, it silently stops them.
- Dependabot raises a package only to the lowest version that fixes a single advisory, so merging its PR can leave
  the alert open (#1663 did, for `golang.org/x/crypto`).
- A Renovate security PR is injected with `force:` and overrides every `packageRules` entry; its defaults
  `schedule: []` and `minimumReleaseAge: null` also bypass the weekly schedule and the 5-day release age. It is
  opened even for Angular, which the `ng-update` preset otherwise disables (#1670 did).

## Conventions

`.github/copilot-instructions.md` also exists, but do not adopt it wholesale. Its coding rules hold (English
comments, "why" over "what", conventional commits, strict TS). Three things in it do not:

- its Commands section says `npx nx …` — this repo is pnpm, use `pnpm nx`;
- it offers `nx format:write`, which runs Prettier only and skips the `gofmt -w` in the `api` and `golib` `format`
  targets. Use `pnpm format`. No CI job checks Go formatting, so unformatted Go can reach `main` uncaught;
- "write unit tests for all new functionality" does not apply to `worker`, which has no test runner.

Ignore its opening instruction to edit itself when it disagrees with the implementation. Commands are canonical
here, in this file.

Additionally:

- Comments and identifiers in English. Some existing Go comments are in Japanese; do not add more.
- Angular: standalone components, `OnPush` (Nx generator default), SCSS. There is no `NgModule` and no
  `angular.json` — project config lives in `apps/webapp/project.json`. `workspace.json` is **not** the project
  list: it names only `api`, `webapp`, and `worker`, while `golib` is discovered by Nx from
  `apps/api/go/project.json`.
- **Two Angular 22 defaults were deferred, not decided.** v22 flipped them, and its migrations wrote the previous
  behaviour out explicitly rather than adopting the new one; adopting either is a change in behaviour that does
  not trace back to a dependency bump, so both were left as the migration produced them. (a) `app`, `preview`, and
  `recent-usage` carry `ChangeDetectionStrategy.Eager` — the other eight components are already `OnPush`, and
  `@angular-eslint/prefer-on-push-component-change-detection` stays enabled so new components are still checked;
  the three exceptions are suppressed per line. (b) `app.config.ts` calls `provideHttpClient(withXhr())` because
  v22 made `FetchBackend` the default. Neither can be validated by the 18 specs — switching the root component's
  strategy changes traversal for the whole tree, so it needs a loaded page, not a unit test.
- Tests: Go uses table tests plus `cupaloy` snapshots under `.snapshots/`; webapp uses Karma with
  `@testing-library/angular`.
- `.npmrc` sets `shared-workspace-lockfile=false`, so `apps/worker/pnpm-lock.yaml` exists separately. It must stay
  self-contained — production deploys `--source ./apps/worker` and resolves dependencies there.

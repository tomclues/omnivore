# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## OpenWolf session protocol

@.wolf/OPENWOLF.md

Every session must follow `.wolf/OPENWOLF.md`:
- Read `.wolf/anatomy.md` (file index with token estimates) **before** reading any file. If a file is missing, search then update `anatomy.md`.
- Check `.wolf/cerebrum.md` (`Do-Not-Repeat`, `User Preferences`, `Key Learnings`) **before** generating code.
- Check `.wolf/buglog.json` **before** fixing a bug; append a new entry **after** fixing one.
- Append a one-line action log to `.wolf/memory.md` after each significant action.
- When you learn a convention, preference, or gotcha → update `.wolf/cerebrum.md`.

## Repository shape

Lerna + Yarn workspaces monorepo (Node 18.16, Yarn 1.22 via Volta). Top-level dirs:

- `packages/*` — TypeScript backend, frontend, and supporting microservices. The only path Lerna treats as a workspace.
- `apple/` — Native iOS / macOS app (Swift, SwiftUI, OmnivoreKit Swift package). GraphQL queries generated via Swift GraphQL.
- `android/Omnivore/` — Native Android app (Kotlin, Jetpack Compose, Hilt, Room). GraphQL via Apollo.
- `pkg/extension*` — Browser extension (Manifest v2 in `extension/`, v3 in `extension-v3/`).
- `self-hosting/` — Compose/Helm/Nginx/Podman configs for self-hosted deployment. The shipping path for end users — `docker-compose.yml` at repo root is for **dev**.
- `imageproxy/` — Fly.io image-proxy service (separate deploy).
- `ml/`, `docs/`, `pkg/admin`, `pkg/bull-queue-admin`, `pkg/discord` — ancillary tooling.

## Architecture

Three-tier system with the API as the single source of truth.

### Backend (`packages/api`)
- Apollo Server on Express. Three entry points share the same datasources:
  - `src/server.ts` — HTTP/GraphQL gateway (port 4000).
  - `src/queue-processor.ts` — BullMQ worker pulling from Redis queues (`yarn dev_qp` / `make qp`).
  - `src/export-processor.ts` — long-running export jobs.
- GraphQL schema defined in `src/schema.ts`; SDL + TS types are **generated** to `src/generated/` via `yarn gql-typegen` (root) using `codegen.yml`. **Do not edit `generated/` by hand.**
- Layers: `resolvers/` (GraphQL surface) → `services/` (business logic) → `repository/` (TypeORM) → `entity/` (DB models).
- `routers/` holds REST endpoints (auth, content callbacks, integrations, internal `svc/*` endpoints used by other microservices).
- `jobs/` holds BullMQ job handlers consumed by the queue-processor.
- Datasources: Postgres (TypeORM, with read-replica via `docker-compose`), Redis (BullMQ + cache), Google PubSub (events), S3-compatible object storage.

### Frontend (`packages/web`)
- Next.js 14 (pages router), React 18, SWR + TanStack Query for data, Stitches + Radix + Ant Design for UI. Pspdfkit for PDFs.
- Talks to API via GraphQL (`graphql-request`) and a few REST endpoints.
- Two Dockerfiles: `Dockerfile` (cloud build) and `Dockerfile-self` (self-host) with separate `next.config.self.js`.

### Supporting microservices (each its own `packages/*` workspace)
- `content-fetch`, `puppeteer-parse`, `content-handler` — URL → HTML → readable content pipeline (uses Chromium + Mozilla Readability).
- `readabilityjs` — local fork of Mozilla Readability.
- `appreader` — embedded reader bundle copied into iOS/Android via `make webview_gen`.
- `inbound-email-handler`, `imap-mail-watcher`, `local-mail-watcher` — newsletter ingestion.
- `import-handler`, `export-handler`, `integration-handler`, `rule-handler`, `rss-handler`, `thumbnail-handler`, `text-to-speech`, `pdf-handler`, `discover` — single-responsibility workers triggered by API events/queues.
- `liqe` — search-query parser fork used by API.
- `queue-manager` — shared BullMQ helpers.
- `utils` — shared TS utilities.
- `cypress` — E2E tests.

### Database (`packages/db`)
- Postgres 11 (compose uses pgvector-flavoured image), **postgrator** migrations in `packages/db/migrations/`.
- Row-Level Security enforced via `omnivore.set_claims`. App connects as `app_user` which assumes `omnivore_user`.
- Migrations are **append-only and locked once run** — never edit a migration file that already ran in another environment; generate a new one with `yarn workspace @omnivore/db generate`. CI lint enforces this (`.github/workflows/lint-migrations.yml`).

### Mobile clients
- iOS — Xcode workspace at `apple/Omnivore.xcworkspace`, OmnivoreKit at `apple/OmnivoreKit`. `make open_ios` opens it. Regenerate GraphQL via `make apple_graphql_gen` (pulls from `packages/api/src/generated/schema.graphql`).
- Android — Gradle project at `android/Omnivore`. `make droid` opens Android Studio. Regenerate schema via `make android_graphql_gen`.

## Common commands

Dev orchestration (run from repo root):

```bash
docker compose up                  # full stack: postgres + migrate + api + web + content-fetch + redis
docker compose up api content-fetch  # backend only; run web locally for frontend dev

make web       # yarn workspace @omnivore/web dev (Next.js on :3000)
make api       # yarn workspace @omnivore/api dev (GraphQL on :4000)
make qp        # API queue-processor in watch mode
make content_fetch  # build+start content-fetch on :9090

make webview_gen   # rebuild appreader bundle, copy into iOS + Android
make apple_graphql_gen
make android_graphql_gen
```

Workspace-scoped commands (always prefer `yarn workspace @omnivore/<pkg>` over `cd` + `yarn`):

```bash
yarn workspace @omnivore/api dev
yarn workspace @omnivore/api test                  # nyc + mocha
yarn workspace @omnivore/api test:typecheck        # tsc --noEmit
yarn workspace @omnivore/api lint                  # eslint src
yarn workspace @omnivore/api lint:fix
yarn workspace @omnivore/web dev                   # Next.js with NEXT_PUBLIC_APP_ENV=local
yarn workspace @omnivore/web lint                  # next lint (Storybook on :6006 via yarn storybook)
yarn workspace @omnivore/db migrate                # postgrator migrate to latest
yarn workspace @omnivore/db migrate <version>      # migrate to specific 4-digit version (0000 = empty)
yarn workspace @omnivore/db generate               # scaffold new migration via plop
```

Single test (API uses Mocha):

```bash
yarn workspace @omnivore/api mocha -r ts-node/register --config mocha-config.json <path-to-test>
yarn workspace @omnivore/api mocha -r ts-node/register --config mocha-config.json --grep "<name>"
```

Repo-wide:

```bash
yarn lint                          # lerna run --parallel lint
yarn test                          # lerna run --stream test
yarn build                         # lerna run build
yarn gql-typegen                   # regen API GraphQL schema + TS types
```

## Conventions and pitfalls

- **Generated files are checked in:** `packages/api/src/generated/{schema.graphql,graphql.ts}`. Edit `schema.ts` (and resolver types), then run `yarn gql-typegen`. iOS/Android schema copies are stale until `make apple_graphql_gen` / `make android_graphql_gen` runs.
- **Add new resolver code via the service layer** (`resolvers/X/*` thin, business logic in `services/X.ts`, persistence in `repository/`). Resolvers receive `ResolverContext` (see `codegen.yml`).
- **Queue work goes in `packages/api/src/jobs/<name>.ts`** and is dispatched through `queue-manager`. It runs in the `queue-processor` entry, not the web server.
- **Row-Level Security is mandatory:** every TypeORM transaction must run inside the context that calls `omnivore.set_claims`. Bypassing it is a known footgun — see existing repository helpers.
- **Self-host vs cloud:** the cloud product was shut down (Nov 2024); the canonical deployment is `self-hosting/docker-compose`. Some env-var names differ — never assume cloud env names work in self-host.
- **Demo creds (compose-only):** `demo@omnivore.work` / `demo_password` seeded by `packages/db/setup.sh`.
- **Filenames:** new `*.{html,css,ts,tsx,js,jsx,md,mdx}` use `kebab-case`; new `*.py` use `snake_case` (user-global rule).

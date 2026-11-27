# Onetab AI

Workspace and channel collaboration platform with an AI Agent Studio, autonomous AI coworkers, Knowledge Graph context engine, and 40+ integration connectors. Nx 24 monorepo with React 19 web clients, a NestJS 11 API, an Electron 45 desktop shell, an Expo SDK 58 mobile app, and a shared Tailwind v4 design system.

See [docs/README.md](docs/README.md) for the full documentation index.

---

## Platform capabilities

- **Core collaboration**: Workspaces, channels, DMs, threads, presence, receipts, reactions, voice/media notes, search (Postgres FTS + federated cross-workspace search), notifications, tasks/projects/sprints, block docs, whiteboards, meetings, and huddles built on Matrix (`@org/matrix-client`).
- **Authentication & enterprise governance**: Email/password, Magic Link, Google OAuth 2.0 + PKCE, Sign in with Apple, TOTP 2FA, WebAuthn passkeys, desktop/device pairing, SAML/OIDC SSO, SCIM v2 provisioning, compliance reviews, and Stripe billing (`@org/api-enterprise`, `@org/api-compliance`, `@org/api-workspace`).
- **AI Agent Studio & coworkers**: Standalone visual agent/workflow builder (`apps/ai-agent-studio`), prompt-to-agent architect & Copilot, multi-agent team runtime, scheduled/webhook/connector triggers, HITL approvals, default AI coworkers (Ledger, Tracker, Shipper, Ada, Relay, Scheduler), and Marketplace custom agent installs.
- **Knowledge & context engine**: RAG ingestion (Qdrant + embeddings + keyword fallback) and a Graphify-style Knowledge Graph & Context Engine (`KnowledgeGraphService`, `ContextEngineService`) with workspace visualization and Studio/Admin inspectors.
- **Integrations & migration**: 40+ provider adapters (Google Workspace, Slack, Microsoft Teams, GitHub, GitLab, Linear, Jira, Notion, Shopify, WhatsApp, QuickBooks, Xero, DocuSign, HubSpot, Salesforce, Custom API, and more), connector groups, webhooks, and Slack workspace migration.
- **Desktop & mobile clients**: Cross-platform Electron shell (`apps/desktop`) with safeStorage PKCE auth, tray, find bar, screen share picker, and `electron-updater`; native iOS/Android app (`apps/mobile`) built on Expo Router sharing `@org/api-client` and `@org/types`.

---

## Quick start

```sh
npm install --legacy-peer-deps
cp .env.example .env          # then fill in the values

npx prisma dev                # local Postgres (or point DATABASE_URL elsewhere)
npm run db:migrate            # apply migrations
npm run db:generate           # generate the Prisma client

npm run dev                   # API on :3000, web on :4200
```

For chat, add a homeserver — `npm run start:chat` does all three:

```sh
npm run matrix:start          # throwaway Synapse on :8008
npm run matrix:setup          # grant the appservice sender admin rights
npm run dev
```

`matrix:setup` is required, not a convenience: minting the browser's Matrix session goes through Synapse's admin API, which checks _server admin_ rights rather than appservice rights, so without it `POST /matrix/session` returns 502. See [docker/matrix/README.md](docker/matrix/README.md).

To point at an external homeserver (such as a shared Synapse on the LAN), skip both scripts and configure `MATRIX_USERNAME` / `MATRIX_PASSWORD` so the bridge drives the admin API directly. See [libs/api/matrix/README.md](libs/api/matrix/README.md).

Set `MATRIX_ENABLED="false"` to run without a homeserver — the app remains functional and reports chat as unavailable.

| App | URL / Target | Run alone |
| --- | --- | --- |
| web | `http://localhost:4200` | `npm run dev:web` |
| admin | `http://localhost:4201` | `npm run dev:admin` |
| studio | `http://localhost:4202` | `npm run dev:studio` |
| API | `http://localhost:3000/api/v1` | `npm run dev:api` |
| desktop | Electron window | `npm run dev:desktop` |
| mobile | Expo dev client / web | `npm run mobile` |

`GET /api/v1/health` reports process and database health.

### Use it from another computer or phone

```sh
npm run share
```

Runs on Windows, macOS, and Linux: ensures dependencies and `.env`, fetches `cloudflared` if absent, starts API, web, and Studio, and prints public `https://….trycloudflare.com` links. Postgres/Redis must already be running (`npm run infra:start`). `npm run share -- web` shares only the web app, and `--public-links` points emailed/magic links at the tunnel. See [scripts/share.mjs](scripts/share.mjs).

---

## Layout

```text
apps/
  web/               React 19 + Vite 8 workspace app
  admin/             Internal platform operations & compliance console
  ai-agent-studio/   Canonical visual AI Agent Studio & Workflow Builder
  desktop/           Electron 45 desktop shell around the web app
  mobile/            Expo SDK 58 / React Native 0.88 native app (iOS & Android)
  api/               NestJS 11 API (webpack + SWC)
  api-e2e/           API end-to-end tests (Vitest)
libs/
  shared/            types, validation, utils, config, constants, common, i18n,
                     design-system, ui, icons, hooks, api-client, media-preview,
                     platform, realtime, sync, chat-ui, analytics-ui
  web/               auth, layout, workspace, channels, chat, members,
                     invitations, profile, settings, dashboard, search, upload,
                     notifications, work-tools, agents, coworkers, automations,
                     integrations, ai, analytics, desktop
  admin/             layout, analytics, compliance, enterprise, marketplace
  api/               database, common, infrastructure, cache, mail, auth, user,
                     workspace, channel, member, matrix, storage, search,
                     notifications, realtime, sync, media-processing, work-tools,
                     ai, agents, coworkers, automations, integrations,
                     marketplace, analytics, enterprise, compliance, admin, gifs
packages/
  matrix-client/     Single entry point to Matrix (wraps matrix-js-sdk)
prisma/              schema.prisma (183 models) and migrations (111)
docker/              Postgres/Redis/MinIO/Meilisearch/Ollama/Qdrant + Synapse + nginx
prompts/             AI agent system prompt templates
docs/                Technical documentation, architecture, audits & release guides
```

Most workspace libraries carry a `README.md` describing their design decisions and surface.

### Module boundaries

Projects are tagged in `package.json` and enforced by `@nx/enforce-module-boundaries` in [eslint.config.mjs](eslint.config.mjs).

| Tag | May depend on |
| --- | --- |
| `scope:shared` | `scope:shared` |
| `scope:web` | `scope:web`, `scope:shared` |
| `scope:admin` | `scope:admin`, `scope:shared` |
| `scope:api` | `scope:api`, `scope:shared` |
| `type:feature` | feature, ui, data-access, util, types |
| `type:ui` | ui, util, types |
| `type:data-access` | data-access, util, types |
| `type:util` | util, types |
| `type:types` | types |

---

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | API + web in watch mode |
| `npm run dev:all` | API + web + admin + studio |
| `npm run dev:all:desktop` | All of the above plus the Electron shell |
| `npm run dev:desktop` | API + web + Electron |
| `npm run dev -- <apps>` | Any mix, e.g. `npm run dev -- api admin` |
| `npm run mobile` | Expo dev runner (`mobile:web`, `mobile:android`, `mobile:ios`) |
| `npm run desktop:package` | Build Electron installers (`:win`, `:mac`, `:linux`) |
| `npm run validate` | Lint, typecheck, test, and build everything |
| `npm run affected` | Lint, typecheck, test, and build affected projects |
| `npm test` | Unit tests (Vitest 5) |
| `npm run e2e` | API end-to-end tests |
| `npm run analyze:bundles` | Bundle size & lazy-chunk budget check |
| `npm run graph` | Interactive Nx project graph |
| `npm run db:migrate` / `db:deploy` | Create/apply Prisma migrations |
| `npm run db:generate` / `db:studio` | Generate Prisma client / open Prisma Studio |
| `npm run infra:*` | Start, stop, restart, logs, or clean Docker stack |
| `npm run start:chat` / `matrix:*` | Manage local Synapse + API + web |

Every `dev*` script goes through [scripts/dev.mjs](scripts/dev.mjs) (`npm run dev -- --help` lists options). Ports already in use are reused rather than started twice, and Nx flags pass straight through (`npm run dev -- all --tui=false`).

---

## Architecture notes

- **Authentication**: Short-lived JWT access tokens in memory (or encrypted secure storage on desktop/mobile); opaque rotating refresh token stored as a SHA-256 digest in an httpOnly cookie scoped to `/api/v1/auth` (or returned for native mobile/desktop exchange). Supports Email/Password, Magic Link, Google OAuth2 + PKCE, Apple Sign-In, TOTP 2FA, WebAuthn Passkeys, and Enterprise SAML/OIDC SSO. See [docs/AUTHENTICATION.md](docs/AUTHENTICATION.md).
- **Authorization**: `JwtAuthGuard` is global (`@Public()` opts out). `WorkspaceRoleGuard` resolves workspace membership from the route on every request and returns **404, not 403**, to non-members and suspended members. `SystemRoleGuard` gates platform operator routes.
- **Admin console**: Non-workspace platform operations (health, analytics, compliance, app releases, safety moderation, enterprise SSO/SCIM, marketplace administration) live in `apps/admin` (`scope:admin`), isolated from `scope:web`.
- **Validation**: Zod v4 schemas in `@org/validation` are shared across browsers, mobile, and NestJS (`ZodValidationPipe` / `zodBody`).
- **State**: Server state uses TanStack Query with workspace-scoped hierarchical keys; session identity uses Zustand.
- **Styling**: Tailwind CSS v4 with CSS custom properties in `@org/design-system` (`theme.css`) exposed via `@theme inline` and four theming axes (mode, accent, radius, density). See [docs/DESIGN.md](docs/DESIGN.md).
- **Performance**: Route-level lazy loading and Rolldown manual/code-split chunks (`vendor-react`, `vendor-data`, `vendor-forms`, `vendor-ui`, `vendor-matrix`, plus lazy `vendor-syntax`, `vendor-pdf`, `vendor-charts`, `vendor-editor`, `vendor-flow`) with precompressed `.br`/`.gz` static assets. See [docs/PERFORMANCE_REPORT.md](docs/PERFORMANCE_REPORT.md) and [docs/static-hosting.md](docs/static-hosting.md).
- **Messaging**: Matrix is the conversation engine while Postgres holds workspace metadata, channels, preferences, pins, search vectors, and scheduled/anonymous metadata. All `matrix-js-sdk` calls live inside `@org/matrix-client`.

---

## Platform build notes

- **The API compiles with SWC, not `ts-loader`.** `ts-loader` compiles the app and workspace libraries as one flat program and trips `TS6059`. Type checking runs via the `typecheck` target using TypeScript project references. A webpack plugin raises SWC's target to ES2022 so `PrismaService extends PrismaClient` boots cleanly.
- **The Prisma client is generated as CommonJS** (`moduleFormat = "cjs"`) to match the API's CJS bundle target.
- **Vitest specs rely on `globals: true`** and invoke via `scripts/run-vitest.mjs` (using `realpathSync.native()`) so Windows drive-letter casing stays consistent across Nx and Node.

---

## Documentation

Full guides, architecture notes, and audits live in [docs/README.md](docs/README.md):

- [Platform Architecture](docs/PLATFORM_ARCHITECTURE.md) · [Platform Audit (2026-09-28)](docs/PLATFORM_AUDIT_2026-09-28.md) · [Security Audit (2026-10-22)](docs/SECURITY_AUDIT_2026-10-22.md)
- [AI Agent Studio Decisions](docs/decisions.md) · [Agentic Runtime](docs/AI_AGENT_STUDIO_AGENTIC.md) · [Prompt-to-Agent](docs/AI_AGENT_STUDIO_PROMPT_TO_AGENT.md) · [Modules](docs/AI_AGENT_STUDIO_MODULES.md) · [Connectors](docs/AI_AGENT_STUDIO_CONNECTORS.md) · [AI Coworkers](docs/AI_COWORKERS_AUDIT.md) · [Agent Installs](docs/AGENT_INSTALL.md)
- [Authentication](docs/AUTHENTICATION.md) · [Integration System](docs/INTEGRATION_SYSTEM.md) · [Image Processing](docs/IMAGE_PROCESSING.md) · [Realtime Delivery](docs/REALTIME_DELIVERY_AUDIT.md)
- [Design System](docs/DESIGN.md) · [Performance Report](docs/PERFORMANCE_REPORT.md) · [Local Infrastructure](docs/infrastructure.md) · [Static Hosting](docs/static-hosting.md)
- [Desktop App](docs/desktop-app.md) · [Mobile App](apps/mobile/README.md) · [App Store Compliance Audit](docs/release/app-store-compliance-audit.md)

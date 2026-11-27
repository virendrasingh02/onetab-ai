# Platform Architecture

> Derived directly from the codebase in `d:\Onetab-AI\onetab-ai` (updated November 2026).

---

## 1. Repository Shape

Nx 24 monorepo (`npm` workspaces, TypeScript throughout, ESM `.js` specifiers on workspace relative paths):

```text
apps/
  api/               NestJS 11 API (webpack + SWC)
  web/               React 19 + Vite 8 workspace web app
  admin/             Internal admin, analytics, compliance & enterprise console
  ai-agent-studio/   Canonical visual AI Agent Studio & Workflow Builder
  desktop/           Electron 45 shell around apps/web
  mobile/            Expo SDK 58 / React Native 0.88 native app (iOS & Android)
  api-e2e/           Vitest API end-to-end suite
libs/
  api/               29 NestJS feature & core libraries
  web/               21 React feature libraries
  shared/            18 cross-cutting libraries (types, validation, UI, design system, sync, realtime)
  admin/             5 admin console libraries
packages/
  matrix-client/     Single entry point wrapping matrix-js-sdk
prisma/
  schema.prisma      183 models, 111 migrations (Prisma 7 + @prisma/adapter-pg)
docker/
  matrix/            Local throwaway Synapse homeserver
  nginx/             API reverse proxy config
  docker-compose*    Postgres 16, Redis 7, MinIO, Meilisearch, Ollama, Qdrant
```

Across `apps/`, `libs/`, and `packages/`, the repo holds ~2,527 source/test files including 469 `.spec`/`.test` files.

---

## 2. Runtime Topology

```text
  Web (Vite :4200) · Studio (Vite :4202) · Admin (Vite :4201) · Desktop (Electron) · Mobile (Expo)
         │                                     │
         │ HTTP / REST + SSE (/api/v1)         │ matrix-js-sdk / Matrix REST (:8008)
         ▼                                     ▼
  ┌──────────────────────────────────┐   ┌───────────────────────────────┐
  │ apps/api (NestJS 11 :3000)       │   │ Matrix Synapse (:8008)        │
  │  • JwtAuthGuard (global)         │◀──│  appservice txns / admin API  │
  │  • ThrottlerGuard (default+acct) │──▶└───────────────────────────────┘
  │  • HttpExceptionFilter           │
  │  • EventEmitter2 (AppEvent bus)  │
  │  • @nestjs/schedule (crons)      │
  └──────┬───────────────────────────┘
         │
         ├──▶ PostgreSQL 16 (Prisma 7 / pg) — primary tenant data, FTS, graph, billing, compliance
         ├──▶ Redis 7 (ioredis)             — cache, distributed throttles, SSE pub/sub & pending acks
         ├──▶ Object Storage                — local disk (.storage) or S3-compatible (MinIO / R2 / S3)
         ├──▶ Qdrant (:6333)                — vector embeddings for knowledge bases (keyword fallback)
         ├──▶ Multi-Provider AI Gateway     — NVIDIA, OpenAI, Anthropic, Gemini, DeepSeek, Groq,
         │                                    Mistral, xAI, Together, OpenRouter, Cohere, Ollama, Custom
         └──▶ External Services             — Stripe Checkout/Portal, Resend Email, 40+ Connectors
```

---

## 3. Backend Layering & Security Model

`apps/api/src/app/app.module.ts` mounts global `ConfigModule` (validated via `validateApiEnv`), `ThrottlerModule` (both default IP limiter and `account` login limiter backed by `DistributedThrottlerStorageService`), `EventEmitterModule.forRoot({ global: true })`, `ScheduleModule.forRoot()`, `PrismaModule`, `InfrastructureModule`, `MailModule`, and 25+ feature modules.

### Authorization Guards

- **`JwtAuthGuard`** (`APP_GUARD`) — fail-closed on every route unless opted out with `@Public()`. Rejects deleted user accounts.
- **`WorkspaceRoleGuard`** (`libs/api/auth/src/lib/guards.ts`) — resolves `:workspaceId` or `:workspaceSlug` from route params, re-reads `WorkspaceMember` on every request, rejects non-members and `SUSPENDED` members with **404 (not 403)**, blocks mutations on `ARCHIVED` workspaces unless `@AllowArchivedWorkspace()`, and enforces `@WorkspaceRoles(...)` + `@RequireWorkspacePermissions(...)`.
- **`SystemRoleGuard`** — platform-operator gate (`SUPERADMIN` / `SUPPORT` / etc.) returning 404 when denied.
- **`CanManageAIEntity` / `CanManageWorkflow`** — creator-or-admin ownership checks on AI agents, coworkers, and workflows.
- **`CaptchaGuard`** — optional Turnstile/hCaptcha/reCAPTCHA check on public auth endpoints (active when `CAPTCHA_SECRET_KEY` is configured).
- **`ScimBearerGuard`** — bearer token authentication for `/api/v1/scim/v2/*`.
- **SSRF & Secret Protection** — outbound URLs pass through shared DNS-pinned SSRF protection (`libs/api/common/src/lib/ssrf.ts` and `SSRFGuardService`), while secrets use AES-256-GCM encryption (`IntegrationEncryptionService`, `AISecretsService`).

---

## 4. Major Platform Subsystems

### 4.1 Event Bus, Realtime & Sync

- **Event bus** (`libs/api/common/src/lib/events.ts`): typed `AppEvent` payloads dispatched via `EventEmitter2` across channels, tasks/projects, docs, meetings, storage, AI coworkers, connector triggers, and Matrix sync.
- **Realtime SSE & reliable delivery** (`@org/api-realtime`, `@org/realtime`): ticket-authenticated SSE stream (`GET /realtime/stream`), per-event `WorkspaceMember ACTIVE` check, Redis cross-node fan-out, node/user connection caps, and deliver-then-delete reliable ack pipeline (`POST /realtime/ack`) for user-targeted notifications and mentions. See [REALTIME_DELIVERY_AUDIT.md](REALTIME_DELIVERY_AUDIT.md).
- **Offline & background sync** (`@org/api-sync`, `@org/sync`): catch-up digest (`/sync/changes`), tab leader election, and durable `OfflineActionQueue` used by web and mobile.

### 4.2 Messaging & Collaboration

- **Matrix bridge** (`@org/api-matrix` + `packages/matrix-client`): provisions Matrix users, mints browser/mobile sessions via `POST /matrix/session`, links channels (`Channel.matrixRoomId`), reconciles drift (`MatrixReconcilerService`), publishes structured system events, and supports anonymous channel posting (`anonymous.controller.ts`), inbound email-to-channel (`email.controller.ts`), scheduled messages (`scheduled-messages.controller.ts`), and huddles (`huddle.controller.ts`).
- **Work management** (`@org/api-work-tools`, `@org/web-work-tools`): initiatives, projects, epics, modules, cycles, milestones, sprints, Kanban tasks (gap-ordered, transactional sequence IDs), comments, saved views, custom fields, Notion-style block documents (`WorkDocument`), ReactFlow whiteboards, calendar events, and scheduled meetings/calls.
- **Search** (`@org/api-search`): single-workspace Postgres FTS (`websearch_to_tsquery` + generated `tsvector` GIN indexes) and cross-workspace federated search (`FederatedSearchService`) across channels, docs, files, tasks, projects, meetings, workflows/agents, knowledge graph entities, and people.

### 4.3 AI Agent Studio, Coworkers & Knowledge Graph

- **Canonical Studio (`apps/ai-agent-studio`)**: visual React Flow canvas (`workflow-schema.ts` v1.0.0), Prompt-to-Agent (`AgentArchitectService`), Copilot (`GraphEditOp`s + diff/undo), module configuration (`Prompt`, `LLM`, `Knowledge`, `Tools`, `Sub-agents`), multi-agent team delegation (`router`, `sequential`, `parallel`), deployments & public widgets (`WidgetStudioController`, `AgentDeploymentController`, `AgentApiKey`), and analytics dashboards.
- **Execution Engine (`@org/api-automations`, `@org/api-agents`)**: `WorkflowEngineService` + `AIRuntimeService` share `AIExecution` / `AIExecutionStep` / `AgentTask` / `AgentMessage` persistence, model failover, HITL `ApprovalRequest` pause/resume, cron & event/webhook/connector triggers, and PII guardrails.
- **AI Coworkers (`@org/api-coworkers`)**: `AIAgent` (`type: 'coworker'`) defaults (`Ledger`, `Tracker`, `Shipper`, `Ada`, `Relay`, `Scheduler`), per-coworker tool grants, collaborator handoffs, tracker monitor sweeps, and roster endpoints (`/workspaces/:id/coworkers/roster`).
- **Knowledge Bases & Graphify-Style Knowledge Graph (`@org/api-ai`)**:
  - Vector RAG (`KnowledgeService`) backed by Qdrant (`kb.vectorCollection`) with keyword fallback.
  - **Knowledge Graph & Intelligent Context Engine** (`KnowledgeGraphService`, `DeterministicCodeParser`, `ContextEngineService` under `/workspaces/:workspaceId/knowledge-graph`): indexes workspace docs, tasks, projects, channels, and code into `KnowledgeGraphNode`, `KnowledgeGraphEdge`, and `KnowledgeGraphSource` tables with an in-memory per-workspace graph cache (5-minute TTL), multi-hop traversal, hybrid retrieval, token-budgeted context assembly, shared `@org/ui` explorer/inspector widgets, Studio knowledge graph views, and Admin graph monitoring.

### 4.4 Integrations, Connectors & Marketplace

- **Connectors (`@org/api-integrations`)**: 40+ `ProviderAdapter` implementations (Google Workspace suite, Slack, Teams, GitHub, GitLab, Bitbucket, CircleCI, Linear, Jira, Notion, ClickUp, Asana, Trello, Airtable, Shopify, WooCommerce, Stripe, Razorpay, QuickBooks, Xero, DocuSign, SendGrid, BambooHR, Zoho People, Vercel, WhatsApp, Telegram, WordPress, YouTube, LinkedIn, Instagram, Custom API, Custom Connector, Attendance, OneTabApp), unified via `ConnectorRegistryService` manifests, `ConnectorGroupsService`, polled & webhook triggers (`ConnectorTriggerPollerService`, `ConnectorWebhookService`), and Slack workspace migration (`MigrationEngineService`). See [INTEGRATION_SYSTEM.md](INTEGRATION_SYSTEM.md) and [AI_AGENT_STUDIO_CONNECTORS.md](AI_AGENT_STUDIO_CONNECTORS.md).
- **Marketplace (`@org/api-marketplace`)**: listings, storefronts, reviews, generic app installs, and hardened custom agent installation lifecycle (`AgentInstallService` with manifest Zod validation, DB leases, encrypted secret vaulting, approval gates, and rollback). See [AGENT_INSTALL.md](AGENT_INSTALL.md).

### 4.5 Media, Storage, Billing, Enterprise & Compliance

- **Media & storage** (`@org/api-media-processing`, `@org/api-storage`): Sharp pipeline (magic-byte sniffing, bomb limits, SVG sanitization, WebP/AVIF presets, `<PlatformImage />`), signed file tokens, content moderation (`ContentModerationService` + shared `@org/types` `checkContent`), and `local` or `s3` storage drivers (`STORAGE_DRIVER`).
- **Billing** (`libs/api/workspace/src/lib/billing`): Stripe Checkout & Billing Portal, quotes, promotions, invoices, credit ledger (`CreditAccount` / `CreditTransaction`), and webhook idempotency (`BillingWebhookEvent`).
- **Enterprise & compliance** (`@org/api-enterprise`, `@org/api-compliance`, `@org/api-admin`): SAML 2.0 (`xml-crypto`) and OIDC SSO, SCIM v2 user/group provisioning, organization audit logs, regional compliance checklists/issues/evidence, app version management (`AppRelease`), and operator safety report queue (`SafetyController`).

---

## 5. Frontend & Native Clients

- **Web (`apps/web`)**: React Router route table with lazy-loaded workspace modules (`libs/web/*`), `AppShell`, `@org/shared` UI/design-system (`theme.css`, `tokens.ts`, unified Linear-style `menu-styles.ts`), workspace-scoped appearance & realtime providers.
- **Admin (`apps/admin`)**: Isolated `scope:admin` console for platform analytics, health, error tracking, safety reports, enterprise orgs, compliance, marketplace review, and knowledge graph oversight.
- **Studio (`apps/ai-agent-studio`)**: Dedicated React Flow visual builder, prompt-to-agent `/create`, connector hub, skill builder, deployment widgets, and agent observability analytics.
- **Desktop (`apps/desktop`)**: Electron 45 shell with context-isolated sandboxed preload (`window.onetabDesktop`), local static bundle server (`localhost:4200–4209`), PKCE browser auth + `safeStorage`, deep links (`onetab://`, `mie://`), tray background policy, screen share picker, native find bar, fuses, and `electron-updater`, backed by `@org/platform` feature policy evaluation. See [desktop-app.md](desktop-app.md).
- **Mobile (`apps/mobile`)**: Expo SDK 58 / React Native 0.88 app (iOS, Android, Expo Web) with native tabs, Keychain/Keystore auth, biometric lock, offline action queue, Expo push notifications, and Store-compliant read-only billing. See [apps/mobile/README.md](../apps/mobile/README.md).

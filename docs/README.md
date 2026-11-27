# Onetab AI Documentation Index

Central index for active technical documentation in `docs/`. Point-in-time historical audits and superseded follow-up logs have been pruned; each topic points to its latest reference.

## Platform & Architecture

| Document | Scope |
| --- | --- |
| [PLATFORM_ARCHITECTURE.md](PLATFORM_ARCHITECTURE.md) | Monorepo layout, runtime topology, guards/tenancy, Prisma schema domains, Event Bus, Realtime, AI, Knowledge Graph, Integrations, Billing, Enterprise |
| [PLATFORM_AUDIT_2026-09-28.md](PLATFORM_AUDIT_2026-09-28.md) | Platform unification, workflow/agent runtime fixes, and security hardening pass (plus post-Sept 2026 summary) |
| [SECURITY_AUDIT_2026-10-22.md](SECURITY_AUDIT_2026-10-22.md) | Security audit across API, SAML/SSO, SCIM, SSRF, uploads, CSP, CAPTCHA, and remaining risks |
| [REALTIME_DELIVERY_AUDIT.md](REALTIME_DELIVERY_AUDIT.md) | SSE gateway (`@org/api-realtime`), Redis fan-out, and deliver-then-delete reliable notifications |

## AI Agent Studio, Coworkers & Knowledge

| Document | Scope |
| --- | --- |
| [decisions.md](decisions.md) | Phase 0 Architecture Decisions (Workflow Graph JSON v1.0.0, Node Registry, Execution state machine, RBAC/secrets, events, error codes) |
| [AI_AGENT_STUDIO_AGENTIC.md](AI_AGENT_STUDIO_AGENTIC.md) | Standalone Studio (`apps/ai-agent-studio`), multi-agent teams, canvas runtime, budget limits, webhook/event triggers |
| [AI_AGENT_STUDIO_PROMPT_TO_AGENT.md](AI_AGENT_STUDIO_PROMPT_TO_AGENT.md) | Prompt-to-agent (`/create`), `AgentArchitectService`, Agent Copilot (`GraphEditOp`s), scheduled canvas runs |
| [AI_AGENT_STUDIO_MODULES.md](AI_AGENT_STUDIO_MODULES.md) | Agent capability modules (Prompt, LLM, Knowledge, Tools, Sub-agents), drawer testing, canvas cards |
| [AI_AGENT_STUDIO_CONNECTORS.md](AI_AGENT_STUDIO_CONNECTORS.md) | Connector manifest architecture, triggers, output schemas, connector groups, workspace tool access |
| [AI_COWORKERS_AUDIT.md](AI_COWORKERS_AUDIT.md) | Default coworkers (Ledger, Tracker, Shipper, Ada, Relay, Scheduler), coworker connectors, roster UI |
| [AGENT_INSTALL.md](AGENT_INSTALL.md) | Marketplace custom agent install lifecycle, manifest validation, approvals, runtime access gating |

## Authentication, Integrations & Media

| Document | Scope |
| --- | --- |
| [AUTHENTICATION.md](AUTHENTICATION.md) | Email/password, Magic Link, Google OAuth2 + PKCE, Apple Sign-In, TOTP 2FA, WebAuthn Passkeys, Desktop/Device flows, Enterprise SSO/SCIM |
| [INTEGRATION_SYSTEM.md](INTEGRATION_SYSTEM.md) | Multi-app integration core, AES-256-GCM credential vault, SSRF guard, OAuth, webhooks, 40+ provider adapters, Slack migration |
| [IMAGE_PROCESSING.md](IMAGE_PROCESSING.md) | Sharp media pipeline, magic-byte/SVG security controls, presets, `<PlatformImage />`, avatar generation |

## Design, Performance & Infrastructure

| Document | Scope |
| --- | --- |
| [DESIGN.md](DESIGN.md) | Design system tokens, theming axes (mode, accent, radius, density), small-type ramp, Linear-style menu recipe, component contracts |
| [PERFORMANCE_REPORT.md](PERFORMANCE_REPORT.md) | Production bundle splitting, Rolldown chunks, lazy-loaded libraries, Shiki core, sourcemap gating, precompression |
| [infrastructure.md](infrastructure.md) | Local Docker infrastructure (PostgreSQL 16, Redis 7, Synapse, MinIO, Meilisearch, Ollama, Qdrant) and operations |
| [static-hosting.md](static-hosting.md) | Production static hosting requirements (`Cache-Control`, `.br`/`.gz`, CSP frame headers, nginx config) |

## Clients & Release Readiness

| Document | Scope |
| --- | --- |
| [desktop-app.md](desktop-app.md) | Electron 45 desktop shell (`@org/desktop`), PKCE browser auth, IPC bridge, `@org/platform` feature policy engine, packaging & updates |
| [release/app-store-compliance-audit.md](release/app-store-compliance-audit.md) | Cross-platform release audit (iOS, Android, Windows, macOS, Linux), moderation, account deletion, Electron hardening, release checklists |

## Companion Documentation Outside `docs/`

- [README.md](../README.md) — Monorepo quick start, scripts, layout, and architecture overview
- [AGENTS.md](../AGENTS.md) & [CLAUDE.md](../CLAUDE.md) — Workspace Nx and coding-agent guidelines
- [apps/mobile/README.md](../apps/mobile/README.md) — Expo SDK 58 / React Native 0.88 mobile app architecture and release guide
- [apps/desktop/README.md](../apps/desktop/README.md) — Desktop shell entry pointer
- [docker/matrix/README.md](../docker/matrix/README.md) & [packages/matrix-client/README.md](../packages/matrix-client/README.md) — Local Matrix Synapse setup and client isolation layer
- `libs/**/README.md` — Per-library surface and design notes

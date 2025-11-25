# RFC: Adopting i18n-center as LapakGaming's Translation Backbone

- **Status:** Draft
- **Authors:** TBD
- **Reviewers:** TBD
- **Created:** 2025-11-25
- **Target Release:** Q1 2026
- **Tags:** localization, platform, performance

## TL;DR

LapakGaming needs a centralized translation platform to stop shipping every locale inside the frontend bundle, eliminate redeploys for copy changes, and give backend services the same source of truth. We recommend adopting the internal `i18n-center` service—backed by the existing Go backend, React admin UI, and the official Go/JS SDKs—to serve translations over a low-latency API with CDN caching. A small short-term tweak (dynamic imports + caching) buys us time, but the long-term win comes from consolidating content, automating sync from a Translation Management System (TMS), and integrating the SDKs across services.

## Background

- FE currently downloads ~2.9 MB of language JSON on every visit (8 locales bundled) and spends ~600 ms parsing them.
- 21k+ translation entries are duplicated across services (frontend, config-domain, other backends) with no authoritative data store.
- Adding a locale requires Git updates, touching `useLanguage`, redeploying all consumers, and navigating risk during promotional events.

## Problem Statement

| Pain | Impact | Frequency |
| --- | --- | --- |
| All locales bundled by default | +1.4 MB unused JS, +35 % TTI | Every page load |
| Translation edits need deployment | Translators blocked by engineering queues | Weekly |
| JSON scattered across repos | Divergent wording, higher QA time | Continuous |
| No runtime API | Backends cannot reuse FE copy; no feature flags | Continuous |
| Scale pressure | 360 RPS baseline today → 3,600 RPS target | Events |

## Goals

1. Serve translations on-demand (locale + namespace) with <50 ms P99 latency from cache.
2. Centralize translation authoring, versioning, and deployment stages.
3. Allow copy refresh without redeploying consuming applications.
4. Support 10× growth in locales (90) and entries (~212k) with <1 GB storage.
5. Provide consumable SDKs for Go and Next.js/React clients, plus raw REST API access.

## Non-goals

- Replacing existing TMS vendors (Crowdin/Lokalise/Phrase). We remain TMS-agnostic and sync via worker/webhook.
- Building a public SaaS—scope is LapakGaming internal use (RBAC, private infra).
- Solving translation quality assurance (linguistic review, scoring) in this iteration.

## Requirements & Constraints

- **Throughput:** Sustain 360 RPS today, burstable to 1 k RPS without cache misses; scale path to 3.6 k RPS.
- **Latency:** <5 ms intra-region for cache hits, <50 ms cross-region with CDN.
- **Availability:** 99.9 % for API tier; translators can tolerate 99 % for admin UI.
- **Fallback:** automatic fallback to Stage Staging/Production and default locale when a path is missing.
- **Security:** JWT-protected API, role-based access in admin, audit logs per change.
- **Compatibility:** Simple migration path for legacy JSON consumers (export snapshots).

## Option Analysis

| Option | Pros | Cons | Verdict |
| --- | --- | --- | --- |
| **A. Patch existing FE (dynamic imports + cache)** | Fast, reduces bundle 1.4 MB, no new infra | Still requires deployments, no backend access, complexity grows with locales | Short-term mitigation only |
| **B. Internal `i18n-center` service (recommended)** | Central API, stage/version workflow, Go/JS SDKs, self-hosted privacy | Needs infra + operational readiness | ✅ Adopt |
| **C. SaaS TMS proxy (Phrase/Lokalise runtime)** | Fed by hosted infra, instant updates | Vendor lock-in, data residency, per-request cost, limited customization | Keep as contingency |

### Why Option B

- Backend + admin UI already exist in this repo with OpenAPI docs and a robust translation workflow (`TRANSLATION_SYSTEM.md`).
- SDKs provide cache-aware translators (`i18ncenter-go`, `i18ncenter-js`) reducing bespoke code in services.
- We can run inside our Kubernetes clusters, apply LG RBAC, and integrate with Cloudflare for global cache edges.

## Proposed Architecture

### Components

1. **Admin UI & API (`backend/`, `frontend/`)**
   - Authoring, versioning, deployment stages (Draft → Staging → Production) with JSON diffing and auto-translate support.
   - REST API documented via Swagger for consistent client generation.
2. **Data Plane**
   - PostgreSQL (JSONB) for authoritative storage, keyed by `project_id.locale.namespace`.
   - Redis/memcache for hot translation documents (TTL 1h, LRU eviction).
   - Cloudflare CDN in front of `/api/translations` for FE requests.
3. **Sync Worker**
   - Pulls exports from chosen TMS or ingests webhooks, writes into Draft stage, triggers notifications.
4. **SDKs**
   - Go services use `i18n-center-go` client/translator with auto-caching and stage-aware fetches.
   - Next.js FE uses `i18ncenter-js` helpers (`withTranslations`, `TranslationProvider`, `useTranslation`) for SSR + client hydration with guaranteed string fallbacks.
5. **Fallback Logic**
   - API consults Stage Production first; if missing key, fallback to Stage Staging, then default locale before returning path placeholder.

### Data Flow

1. Translator edits copy in admin (Draft) → auto-versioning retains previous revision → deploy to Staging/Production with audit log.
2. Sync worker mirrors TMS exports to Draft and triggers review.
3. Services request translations:
   - Go backend: `GetMultipleTranslations("lg_fe", ["checkout","pdp"], locale, stage)` with built-in cache.
   - Next.js FE: `withTranslations` preloads namespaces during SSR; client uses `useTranslation` with safe fallbacks.
4. Cloudflare caches serialized namespace responses; cache key includes `applicationCode`, `componentCode`, `locale`, `stage`.

### Library Usage Highlights

- **Go SDK:** Provides cache-enabled client, translator helpers, template-variable interpolation, and synchronous translators for preloaded data.
  ```210:225:/workspace/i18ncenter-go/README.md
  ## Caching
  ...
  - **Default TTL**: 1 hour
  - **Cache Key**: `i18n:{componentCode}:{locale}:{stage}`
  - **Automatic**: Cache is checked before API calls
  ```
- **JS SDK:** Supplies `TranslationProvider`, `useTranslation`, safe `t()` that never throws, and automatic locale detection for Next.js.
  ```95:114:/workspace/i18ncenter-js/README.md
  **Path Format:** ...
  **Safety Guarantees:** The `t()` function is **always safe** and **never throws errors**
  ```
- **API Surface:** Swagger-documented endpoints cover applications, components, translations, deployments, auto-translate, import/export for easy integration and governance.
  ```53:85:/workspace/API_DOCUMENTATION.md
  ### Applications
  - `GET /api/applications`
  ...
  ### Translations
  - `GET /api/components/:id/translations`
  - `POST /api/components/:id/translations/deploy`
  ```
- **Stage & Version Workflow:** Draft → Staging → Production promotion path already implemented with JSONB storage and version rollback.
  ```90:123:/workspace/contexts/TRANSLATION_SYSTEM.md
  ### Deployment Stages
  Draft → (Deploy) → Staging → (Deploy) → Production
  ```

## Capacity & Sizing

| Metric | Current | 10× Target | Notes |
| --- | --- | --- | --- |
| Languages | 9 | 90 | Configured per application |
| Namespaces/lang | 12 | 12 | Keep per-component breakdown |
| Documents | 108 | 1,080 | `languages × namespaces` |
| Storage/doc | 32 KB | 32 KB | JSON payload + metadata |
| Total storage | ~35 MB | ~350 MB | ×10 languages |
| Indexed storage | ~70 MB | ~700 MB | 2× index factor |
| Provisioned DB | 1 GB | 5 GB | Allows 300+ locales buffer |
| Target RPS | 360 | 3,600 | Multiply by 10 for events |
| Bandwidth | 92 Mbps | 920 Mbps | `RPS × 32 KB` |

Cache sizing: 3 hottest locales × 5 namespaces × 32 KB ≈ 0.5 MB per app; Redis 2 GB cluster is sufficient with plenty of headroom.

## Implementation Plan

1. **Phase 0 (Dec 2025)** – Ship dynamic imports + in-memory cache in FE (already spec'd) to reduce bundle by ~1.4 MB and unblock the RFC discussions.
2. **Phase 1 (Jan 2026)** – Stand up `i18n-center` service in staging cluster:
   - Deploy backend + frontend pods, Redis/Memcache, Postgres schema.
   - Configure auth (JWT) and LG RBAC roles.
   - Validate API via Swagger/Postman; integrate Observability (metrics/traces).
3. **Phase 2 (Feb 2026)** – Integrate FE with JS SDK:
   - Replace local JSON imports with `withTranslations` SSR loader.
   - Add fallback logic + feature flag for gradual rollout per route.
4. **Phase 3 (Mar 2026)** – Integrate backends via Go SDK:
   - Start with go-payment-be critical flows.
   - Preload high-traffic namespaces at service startup.
5. **Phase 4 (Apr 2026)** – Enable TMS sync & CDN caching:
   - Implement sync worker (webhook + scheduled delta pulls).
   - Front translations API with Cloudflare for FE traffic.
6. **Phase 5 (May 2026)** – Sunset legacy JSON files:
   - Remove `assets/lang/*.json`, delete `useLanguage` legacy logic.
   - Create migration scripts for downstream consumers.

## Testing & Validation

- **Unit Tests:** Extend backend/service tests for caching, fallback, version rollbacks.
- **Load Testing:** k6/Vegeta hitting `/api/components/:id/translations` at 3.6 k RPS with staged data sets; include cache-hit/miss ratios and latency percentiles.
- **Failover Drills:** Redis eviction, DB failover, CDN purge scenarios with automated runbooks.
- **SDK Contract Tests:** Use contract fixtures shared between Go/JS clients to guarantee consistent interpolation behavior.
- **Canary:** Feature flag route-level adoption (e.g., `/pdp`, `/checkout`) with metrics on response time and error budgets.

## Risks & Mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Cache stampede on cache miss | Latency spikes | Request coalescing / single-flight wraps; warm caches per deploy |
| Sync worker drift from TMS | Outdated copy | Bi-directional checksum validation + alerts |
| CDN stale data | Wrong language served | Short TTL (5 min) + manual purge hook in admin |
| SDK misuse (wrong applicationCode) | Mixed translations across apps | Lint rule & runtime guardrails (config validation) |
| Not battle-tested | Production outage | Progressive rollout, chaos drills, load tests before go-live |

## Rollout & Adoption Plan

| Milestone | Entry Criteria | Exit Criteria |
| --- | --- | --- |
| Staging infra live | Helm chart deployed, health checks green | 100% admin workflows verified |
| FE beta | Feature flag `i18nCenterEnabled=true` on PDP staging | ≤1% error delta vs legacy, latency within budget |
| Backend beta | go-payment-be reads from API | 0 translation cache misses >100 ms |
| Production GA | Translators trained, runbooks published | Legacy JSON removed, audit/compliance sign-off |

## Open Questions

1. Which TMS will feed the sync worker in 2026 (Crowdin vs Lokalise)?
2. Do we need multi-region read replicas on day one, or is single-region + CDN sufficient?
3. Should translation edits trigger Slack/email notifications for reviewers automatically?
4. What SLAs do internal stakeholders require for translation propagation (minutes vs hours)?

## Next Steps

- Approve this RFC and assign owners for each phase.
- Spin up PoC environment, measure latency with 360 RPS synthetic load.
- Finalize CDN + caching strategy (cache key, invalidation hooks).
- Draft migration playbooks for FE and go-payment-be teams.


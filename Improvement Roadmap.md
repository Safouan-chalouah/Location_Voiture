# Improvement Roadmap — Car Rental Platform

**Source of truth:** `Master ToDo list.md`  
**Target quality:** Backend 8.5–9/10 | Frontend 8–9/10 | Security 8–9/10 | Production readiness 8–9/10

---

## 1. Executive Summary

### Current project state
The car rental platform is **functional** for admin and public catalog: Next.js 16 frontend, NestJS 10 backend, Prisma + PostgreSQL, Docker Compose. Admin login uses the real API; client area and registration use **mock auth** (localStorage). TypeScript is used throughout application source, but Next.js is configured to ignore build errors. Backend has solid module structure and validation for main routes; uploads are written to disk but **not served** by the app.

### Strengths
- Clear backend module boundaries and DTOs for auth, vehicles, agencies, reservations.
- Admin flows (dashboard, CRUD) integrated with backend APIs.
- Public catalog and `/vehicules` work; Docker runs postgres, backend (with migrations), and frontend.
- Prisma schema with enums, indexes, and French status strings aligned with PRD.

### Weaknesses
- **Security:** Default JWT secret in docker/env; mock auth stores plain passwords in localStorage; hardcoded admin fallback in frontend.
- **Data consistency:** Client registration never calls the backend; “registered” users are not in the database.
- **Production readiness:** No DB health check, TypeScript errors ignored in build, default secrets in compose.
- **Code quality:** Backend services use `any` for DTOs and mappers; frontend loading states are empty; no automated tests.

### Improvement strategy
1. **Security first** — Remove default secrets exposure, eliminate plain-password storage and backdoor fallbacks, then serve uploads safely.
2. **Auth and data** — Align client auth and registration with the backend API so all users live in the DB.
3. **Code quality** — Enable TypeScript strictness, type backend DTOs/mappers, improve loading/error UX.
4. **Production readiness** — Add health/DB check, tests for critical flows, and clear deployment documentation.

---

## 2. Domain-by-Domain Improvement Plan

### Backend

| Item | Detail |
|------|--------|
| **Current score** | 7 / 10 |
| **Target score** | 8.5–9 / 10 |
| **Main blockers** | Uploads not served (URLs 404); DTOs/mappers typed as `any` in several services; no DB check in `/health`. |
| **Required improvements** | Serve `UPLOAD_PATH` under `/uploads` (or document reverse-proxy) with safe headers; replace `dto: any` and mapper `any` with proper DTOs and Prisma/typed interfaces in agencies, vehicles, pricing, documents, vouchers, me.service; add DB ping to `/health` and return 503 when DB is down; use `UserRole.CLIENT` in ClientGuard. |
| **Expected impact** | Reliable image/document URLs, stronger typing and validation, orchestrators can detect DB failure, consistency with AdminGuard. |

### Frontend

| Item | Detail |
|------|--------|
| **Current score** | 6 / 10 |
| **Target score** | 8–9 / 10 |
| **Main blockers** | Mock and API auth mixed; register not calling backend; TypeScript build errors ignored; empty loading states; hardcoded admin fallback. |
| **Required improvements** | Use POST `/auth/register` for registration and backend `/auth/login` and `/auth/me` for client auth; remove or strictly gate mock (no plain passwords in localStorage); remove hardcoded admin fallback from `auth.login()`; set `typescript.ignoreBuildErrors: false` and fix type errors; add skeleton or spinner in admin `loading.tsx`; document API base URL and upload URL usage. |
| **Expected impact** | All users in DB, no credential storage in browser, single auth model, build fails on type errors, better perceived performance and consistency. |

### Security

| Item | Detail |
|------|--------|
| **Current score** | 4 / 10 |
| **Target score** | 8–9 / 10 |
| **Main blockers** | Default JWT secret in production/docker; mock client passwords in localStorage; hardcoded admin fallback; uploads not served (safe headers). |
| **Required improvements** | Enforce strong JWT_SECRET in production (document and fail or refuse to start if default); eliminate plain-password storage and use backend auth for clients; remove admin fallback; serve uploads with safe headers (e.g. no execution); document Docker/env secrets for production. |
| **Expected impact** | No default secrets in prod, no credentials in localStorage, no backdoor, safe static file serving. |

### Production readiness

| Item | Detail |
|------|--------|
| **Current score** | 4 / 10 |
| **Target score** | 8–9 / 10 |
| **Main blockers** | Default secrets in docker-compose; no DB health check; no automated tests; TypeScript errors ignored. |
| **Required improvements** | Document and enforce production env (JWT_SECRET, POSTGRES_*); add DB check to `/health`; add unit tests for auth/DTOs/mappers, integration tests for critical API routes, e2e for login and one admin flow; enable TypeScript build errors; document deployment and upload URL usage. |
| **Expected impact** | Deployments use explicit secrets, health reflects DB state, regressions caught by tests, build enforces types. |

---

## 3. Task Prioritization

Tasks below are taken directly from **Master ToDo list.md** (§2 Critical, §3 High, §4 Medium, §7 Audit by domain). No new tasks were invented.

### Critical
| # | Task | Source |
|---|------|--------|
| C1 | Client registration must call POST `/auth/register`; remove or isolate mock registration so new users are in DB. | §2 Critical #1, §3 High, §7 API Contract |
| C2 | Eliminate plain password storage in frontend (mock auth); use backend auth for client or document mock as dev-only and disable in production. | §2 Critical #2, §3 High, §7 Security |
| C3 | Enforce JWT_SECRET in production: deployment must set strong secret; document; avoid default in production. | §2 Critical #3, §3 High, §7 Security / DevOps |
| C4 | Remove JWT dev fallback risk: ensure production never uses default secret (strategy already enforces 16+ chars in prod). | §2 Critical #4 |
| C5 | Serve uploaded files: serve UPLOAD_PATH under `/uploads` in Nest (e.g. ServeStaticModule) with safe headers, or document reverse-proxy. | §2 Critical #5, §3 High |

### High
| # | Task | Source |
|---|------|--------|
| H1 | Remove hardcoded admin fallback in `auth.login()`; use only `loginAdmin()` for admin. | §3 High, §7 Security, §8 Quick Wins |
| H2 | Enable TypeScript build errors in Next.js: set `typescript.ignoreBuildErrors: false` and fix resulting errors. | §3 High, §7 Frontend Code Quality |
| H3 | Add DB health check: extend `/health` with DB ping (e.g. `prisma.$queryRaw('SELECT 1')`), return 503 if down. | §3 High, §7 DevOps, §8 Quick Wins |
| H4 | Resolve mock and API auth coexistence: use API for register and client auth; remove or gate mock. | §7 Architecture |
| H5 | Document required env vars and use secrets in production for docker-compose (JWT_SECRET, POSTGRES_*). | §7 DevOps |
| H6 | Add automated tests: unit (auth, DTOs, mappers), integration (critical API routes), e2e (login + one admin flow). | §7 Testing |

### Medium
| # | Task | Source |
|---|------|--------|
| M1 | Replace `any` in backend services: type DTOs and mappers in vehicles, agencies, pricing, documents, vouchers, me.service. | §4 Medium, §7 Backend Code Quality |
| M2 | Standardize ClientGuard: use `UserRole.CLIENT` instead of string `'CLIENT'`. | §4 Medium, §8 Quick Wins |
| M3 | Improve loading states: replace empty `loading.tsx` (return `null`) with skeleton or spinner for admin sections. | §4 Medium, §7 UI/UX |
| M4 | Centralize and document API base URL and upload URL usage for frontend. | §4 Medium, §7 Frontend |
| M5 | Type exception filter response (replace `(res as any).error` with type guard or interface). | §7 Backend Code Quality |
| M6 | Consider server-side filters or lower default for large list fetches (limit=500) where acceptable. | §7 Performance |

### Low
| # | Task | Source |
|---|------|--------|
| L1 | Document public vehicle routes (/vehicles and /vehicules) in API docs. | §5 Low, §7 Architecture |
| L2 | Frontend `any` cleanup: `seasonJson?: any`, `(v: any)` in csv-export. | §5 Low, §7 Frontend |
| L3 | Seed admin password: document; optional env-based seed for non-dev. | §5 Low, §7 Database |
| L4 | Optional: migrate next.config.mjs to next.config.ts. | §4 Medium |
| L5 | Standardize error display (alert/banner) for data-fetch pages. | §7 UI/UX |

---

## 4. Implementation Phases

### Phase 1 — Security Hardening

| Item | Detail |
|------|--------|
| **Objectives** | Remove default JWT exposure in production; eliminate plain-password storage and admin backdoor; ensure uploads are served safely. |
| **Exact tasks** | C3, C4 — Enforce and document JWT_SECRET for production; ensure app does not start with default in prod. C2, H1 — Remove hardcoded admin fallback; remove or isolate mock client auth and plain password storage. C5 — Serve UPLOAD_PATH under `/uploads` with safe headers or document reverse-proxy. H5 — Document required env vars and production secrets. |
| **Expected score improvement** | Security 4 → 6.5–7; Production readiness 4 → 5. |
| **Risk level** | Medium (auth and static serving changes; no API contract change). |
| **Dependencies** | None; can start immediately. |

### Phase 2 — Auth & Data Consistency

| Item | Detail |
|------|--------|
| **Objectives** | All client registration and login go through backend; no mock registration; single source of truth for users in DB. |
| **Exact tasks** | C1 — Point frontend register to POST `/auth/register`; remove mock registration path. H4 — Use backend `/auth/login` and `/auth/me` for client auth; remove or gate mock. |
| **Expected score improvement** | Frontend 6 → 7.5; Security 6.5–7 → 7.5–8; Production readiness 5 → 6. |
| **Risk level** | Medium–High (client flows change; preserve API contract). |
| **Dependencies** | Phase 1 (no default secrets, no backdoor). Backend register/login/me already exist. |

### Phase 3 — Code Quality & Maintainability

| Item | Detail |
|------|--------|
| **Objectives** | TypeScript strictness in build; typed backend DTOs and mappers; better loading/error UX. |
| **Exact tasks** | H2 — Set `typescript.ignoreBuildErrors: false` and fix type errors. M1 — Replace `any` in backend DTOs and mappers. M2 — Use `UserRole.CLIENT` in ClientGuard. M3 — Add skeleton/spinner in admin loading.tsx. M4, L2 — Document API/upload URL; optional frontend `any` cleanup. M5 — Type exception filter response. |
| **Expected score improvement** | Backend 7 → 8–8.5; Frontend 7.5 → 8–8.5. |
| **Risk level** | Low–Medium (typing and UI only; no behavior change if done carefully). |
| **Dependencies** | Phases 1–2 recommended so auth is stable before refactors. |

### Phase 4 — Testing & Production Readiness

| Item | Detail |
|------|--------|
| **Objectives** | Health reflects DB; automated tests for critical flows; deployment documented. |
| **Exact tasks** | H3 — Add DB check to `/health`, return 503 if DB down. H6 — Add unit tests (auth, DTOs, mappers), integration tests (critical API routes), e2e (login + one admin flow). Document deployment (env, secrets, upload URL). L1, L3 — Document API routes and seed credentials. |
| **Expected score improvement** | Production readiness 6 → 8–9; Backend 8–8.5 → 8.5–9; Frontend 8–8.5 → 8.5–9; Security 7.5–8 → 8–9. |
| **Risk level** | Low (additive; tests and docs). |
| **Dependencies** | Phase 2 done (auth flows stable); Phase 3 improves maintainability for writing tests. |

---

## 5. Score Improvement Projection

| After phase | Backend | Frontend | Security | Production readiness |
|-------------|---------|----------|----------|----------------------|
| **Current** | 7 | 6 | 4 | 4 |
| **After Phase 1** (Security Hardening) | 7 | 6 | **6.5–7** | **5** |
| **After Phase 2** (Auth & Data) | 7 | **7.5** | **7.5–8** | **6** |
| **After Phase 3** (Code Quality) | **8–8.5** | **8–8.5** | 7.5–8 | 6.5 |
| **After Phase 4** (Testing & Readiness) | **8.5–9** | **8.5–9** | **8–9** | **8–9** |

Rationale:
- **Phase 1** addresses default secrets, backdoor, and uploads → direct security and ops gain.
- **Phase 2** fixes data consistency and client auth → frontend and security scores up.
- **Phase 3** improves typing and UX → backend and frontend quality scores up.
- **Phase 4** adds health and tests → production readiness and confidence across all domains.

---

## 6. Quick Wins

From **Master ToDo list.md** §8, these require little work and give strong quality impact:

| # | Task | Domain | Effort | Impact |
|---|------|--------|--------|--------|
| 1 | Remove hardcoded admin fallback in `lib/auth.ts` (ADMIN_EMAIL / ADMIN_PASSWORD block in `auth.login()`). | Security / Frontend | Low | High — removes backdoor. |
| 2 | Add DB check to `/health` (e.g. `prisma.$queryRaw('SELECT 1')`, return 503 on failure). | Backend / DevOps | Low | High — orchestrator can detect DB failure. |
| 3 | Use `UserRole.CLIENT` in `client.guard.ts` instead of `'CLIENT'`. | Backend | Low | Medium — consistency, type safety. |
| 4 | Add one sentence to README or docs: “In production, set JWT_SECRET and do not use default.” | Security / DevOps | Low | Medium — reduces misconfiguration risk. |
| 5 | Set `typescript.ignoreBuildErrors: false` and fix any resulting errors (or revert if too many in one go). | Frontend | Medium | High — build enforces types. |

---

## 7. Recommended Execution Order

Execute in this order for **safest and most impactful** progress:

1. **Phase 1 — Security Hardening**  
   - First: document JWT_SECRET and production secrets (H5, C3, C4).  
   - Then: remove admin fallback (H1), then mock password storage and serve uploads (C2, C5).  
   - Rationale: Fixes critical security without changing API or client flows.

2. **Phase 2 — Auth & Data Consistency**  
   - Wire register to POST `/auth/register` (C1), then migrate client auth to backend (H4).  
   - Rationale: Puts all users in DB and removes frontend credential storage.

3. **Phase 3 — Code Quality & Maintainability**  
   - Enable TypeScript errors (H2), then backend typing (M1, M2, M5), then loading states (M3) and docs (M4).  
   - Rationale: Improves maintainability and prepares for Phase 4 tests.

4. **Phase 4 — Testing & Production Readiness**  
   - Add DB health (H3), then tests (H6), then deployment docs.  
   - Rationale: Validates and documents production deployment.

**Within Phase 1**, recommended order: H5 (docs) → C3/C4 (JWT) → H1 (admin fallback) → C2 (mock auth) → C5 (uploads). This minimizes risk and delivers visible security gains early.

---

*End of Improvement Roadmap*

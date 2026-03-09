# Master ToDo List — Car Rental Platform

**Generated:** Cleanup and audit phase (JS→TS migration + full project audit)  
**Root:** `Location_Voiture`  
**Frontend:** `car-rental-platform_Front` | **Backend:** `car-rental-platform_Back`

---

## 1. Project Overview

### Current state
- **Stack:** Next.js 16 (Front) + NestJS 10 (Back) + Prisma + PostgreSQL. Docker Compose at root for postgres, backend, frontend.
- **Auth:** JWT for admin and `/me`; frontend uses `auth.loginAdmin()` (real API) and legacy mock for client (localStorage + optional hardcoded admin fallback).
- **APIs:** Admin CRUD for agencies, vehicles, reservations, documents, pricing, vouchers, users; dashboard stats; upload (vehicle image, document); public `/vehicles` and `/vehicules`; `/health`.

### What is already working
- Backend and frontend build and run; TypeScript used in all application source.
- Admin login against backend; admin dashboard, reservations, vehicles, agencies, pricing, vouchers, users, documents, reports, settings use backend APIs.
- Public catalog uses GET `/vehicules`; client area uses mock auth (localStorage) for profile, documents, reservations, history.
- Docker Compose: postgres healthcheck, backend entrypoint runs migrations, frontend standalone build.
- Prisma schema with enums (UserRole, VoucherType, VoucherStatus), indexes, and French status strings aligned with PRD.

### Main risks
- **Security:** Default JWT secret in dev/docker; mock client auth stores plain password in localStorage; hardcoded admin fallback in frontend; uploads directory not served by backend (image URLs may 404).
- **Data integrity:** Client registration is mock-only — frontend does not call POST `/auth/register`, so “registered” users are not in the database.
- **Production readiness:** `typescript.ignoreBuildErrors: true` and default secrets in docker-compose; no DB health check in `/health`.

---

## 2. Critical Issues

| # | Issue | Area | Impact |
|---|--------|------|--------|
| 1 | **Client registration is mock-only** — Frontend register page uses `auth.register()` (localStorage). Backend POST `/auth/register` exists but is never called. | API contract / Frontend | New “registered” users are not in DB; cannot login via backend or use /me. |
| 2 | **Plain password stored in frontend** — Mock auth stores `User` with `password` in localStorage (see `lib/auth.ts` comment and `setUsers`). | Security | Credentials exposed in browser storage; unacceptable for production. |
| 3 | **Default JWT secret in production** — docker-compose uses `JWT_SECRET: ${JWT_SECRET:-your-super-secret-jwt-key-change-in-production}`. If env not set, production runs with known default. | Security | Token forgery and full auth bypass if secret is default. |
| 4 | **JWT dev fallback** — `jwt.strategy.ts` uses `'default-secret-change-me'` when `JWT_SECRET` is unset in non-production. | Security | Weak secret in dev; must never be used in production (strategy already enforces 16+ chars in prod). |
| 5 | **Uploaded files not served** — Backend returns URLs like `/uploads/vehicle-xxx.jpg` but `main.ts` does not register static serving for `/uploads`. | Backend / UX | Vehicle/document images referenced by backend URL will 404 unless reverse proxy serves uploads. |

---

## 3. High Priority Improvements

- **Use backend for client registration:** Point frontend register flow to POST `/auth/register`; remove or isolate mock registration so new users are created in DB.
- **Remove or strictly isolate mock client auth:** Eliminate localStorage storage of plain passwords; use backend `/auth/login` and `/auth/me` for client too, or clearly document mock as dev-only and disable in production build.
- **Remove hardcoded admin fallback in frontend:** `auth.login()` contains fallback for fixed admin email/password; remove it and rely only on `loginAdmin()` for admin.
- **Enforce JWT_SECRET in production:** Ensure deployment always sets strong `JWT_SECRET` (e.g. in CI/CD or secrets); document in deployment guide.
- **Serve uploads or document proxy:** Either serve `UPLOAD_PATH` under `/uploads` in Nest (e.g. `ServeStaticModule`) with safe headers, or document that a reverse proxy must serve the uploads directory.
- **Enable TypeScript build errors in Next.js:** Set `typescript.ignoreBuildErrors: false` in `next.config.mjs` and fix any resulting errors so builds fail on type errors.
- **Add DB health check:** Extend `/health` to verify DB (e.g. `prisma.$queryRaw('SELECT 1')`) and return 503 if DB is down.

---

## 4. Medium Priority Improvements

- **Replace `any` in backend services:** Type DTOs and mappers in vehicles, agencies, pricing, documents, vouchers, me.service (see Audit § Backend Code Quality).
- **Standardize ClientGuard role check:** Use `UserRole.CLIENT` instead of string `'CLIENT'` in `client.guard.ts` for consistency with AdminGuard.
- **Improve loading states:** Replace empty `loading.tsx` (return `null`) with skeleton or spinner for admin sections.
- **Centralize API base URL:** Frontend uses `auth.getApiBase()` / `NEXT_PUBLIC_API_URL` in several places; ensure single source and fallback documented.
- **Document upload URL usage:** Clarify how frontend should build image URLs (e.g. `NEXT_PUBLIC_API_URL + url` when backend serves uploads).
- **Optional: next.config as TypeScript:** Migrate `next.config.mjs` to `next.config.ts` if desired (tooling supports it).

---

## 5. Low Priority Improvements

- **Consolidate public vehicle routes:** Both `/vehicles` and `/vehicules` exist intentionally (French alias); keep both but document in API docs.
- **Reduce limit=500 where not needed:** Admin lists use high limit (e.g. 500); consider smaller default and true server-side filtering/pagination for very large lists.
- **Frontend `any` cleanup:** Replace `seasonJson?: any` and `(v: any)` in csv-export with proper types where easy.
- **Seed admin password:** Prisma seed uses fixed password; document and consider env-based seed credentials for non-dev.

---

## 6. JS → TS Migration Summary

### Files migrated
- **None** — No application source `.js` or `.jsx` files were found in `car-rental-platform_Back` or `car-rental-platform_Front`.

### Remaining files (intentionally not migrated)
- **Backend `dist/**/*.js`** — Build output; do not edit. Regenerated by `nest build`.
- **Frontend `.next/**/*.js`** — Next.js build output; do not edit.
- **Frontend `node_modules/**`** — Third-party; do not migrate.
- **Config:** `next.config.mjs`, `postcss.config.mjs` — ES modules; can stay `.mjs` or be migrated to `next.config.ts` later if desired.

### Special notes
- Backend source is 100% TypeScript (`src/**/*.ts`); Prisma seed is `prisma/seed.ts`.
- Frontend app, components, lib, hooks are TypeScript/TSX. No JS→TS migration was required; the codebase is already TS.

---

## 7. Audit By Domain

### Architecture

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Duplicate public vehicle controllers | Low | Backend | `VehiclesPublicController` (/vehicles) and `VehiculesPublicController` (/vehicules) both expose same logic; French alias is intentional. | None | Keep both; document in API docs. |
| Mock and API auth coexist | High | Frontend | `lib/auth.ts` mixes real API (loginAdmin) with mock (login, register, profile, documents, reservations). | Confusion; register not persisting to DB. | Use API for register and client auth; remove or gate mock. |
| Folder structure | — | — | Backend modules by feature; frontend app/, components/, lib/ — clear. | — | No change. |

### UI/UX

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Empty loading UI | Medium | Frontend | Many `loading.tsx` return `null`. | No visual feedback during fetch. | Add skeleton or spinner in loading.tsx. |
| Error states | Low | Frontend | Dashboard and admin login show error state; other pages may not consistently show errors. | Inconsistent UX. | Standardize error display (e.g. alert/banner) for data-fetch pages. |
| Disabled/readonly fields | Low | — | Not fully audited; no change recommended without specific UX rules. | — | Review forms for clarity. |

### Frontend Code Quality

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| TypeScript build errors ignored | High | Config | `next.config.mjs`: `typescript.ignoreBuildErrors: true`. | Type errors do not fail build. | Set to `false` and fix errors. |
| `any` usage | Low | lib | `admin-data.ts`: `seasonJson?: any`; `csv-export.ts`: `(v: any)`. | Weaker type safety. | Replace with proper types where trivial. |
| API base URL | Low | lib | Multiple places use `NEXT_PUBLIC_API_URL` or `auth.getApiBase()`. | Single source already via auth.getApiBase(); document. | Document and keep. |

### Backend Code Quality

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| DTOs typed as `any` | Medium | Services | create/update methods use `dto: any` in agencies, vehicles, pricing, documents, vouchers; me.service uses `as any` for profile. | Validation bypass; harder refactors. | Introduce proper DTO classes and use in controllers/services. |
| Mapper/prisma `any` | Medium | Services | `toPricingDto(p: any)`, `toVehicleDto(v: any)`, `toKycDto(d: any)`, `toVoucherDto(v: any)`, `toAgencyDto(a: any)`, `resolvePricing(prisma: any, ...)`. | Weak typing. | Type parameters from Prisma types or explicit interfaces. |
| Exception filter cast | Low | Filter | `(res as any).error` in http-exception.filter. | Minor. | Use type guard or typed response interface. |

### Security

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| JWT secret default in prod | Critical | Backend / DevOps | docker-compose and .env.example use default secret. | Production auth compromise if env not set. | Require JWT_SECRET in production; document. |
| Mock client passwords in localStorage | Critical | Frontend | Mock register and login store plain password in User in localStorage. | Credential exposure. | Remove mock password storage; use API. |
| Hardcoded admin fallback | High | Frontend | auth.login() accepts fixed admin email/password and issues mock token. | Backdoor if left in production. | Remove; use only loginAdmin() for admin. |
| Upload path / extension | Low | Backend | Upload controller allowlists MIME and extension; upload.service uses path.extname (allowlisted in controller). BACKEND_INTEGRATION_AUDIT already notes extension risk; controller restricts. | Mitigated by controller. | Ensure uploads are served with safe headers (no execution). |

### Database / Prisma

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Schema quality | — | Prisma | Enums and indexes present; French status strings consistent. | — | No change. |
| Seed credentials | Low | Prisma | seed.ts uses fixed admin password; same as frontend fallback. | Document only. | Document; optional env-based seed for non-dev. |

### API Contract

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Register not called | Critical | Frontend | POST `/auth/register` exists; frontend register uses mock only. | New users not in DB. | Call backend register from frontend. |
| Admin reservation DTO | Low | Both | Backend mapper returns client.prenom/nom, pickup/dropoff; front AdminReservation matches. | — | OK. |
| Public vehicle mapping | Low | Frontend | public-vehicules-api maps backend fields; seats/bags/doors etc. defaulted (backend has no such fields). | Document. | Document defaults. |

### Testing

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| No automated tests found | High | Project | No test files (e.g. *.test.ts, *.spec.ts) found in application source. | Regressions; harder refactors. | Add unit tests for auth, DTOs, mappers; integration for critical API routes; e2e for login and one admin flow. |
| Critical untested flows | High | — | Auth (login/register), reservation create/update, vehicle CRUD, upload. | High risk. | Prioritize auth and reservation flows. |

### Performance

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Large list fetches | Medium | Frontend | Admin reservations and public vehicules use limit=500. | Heavy payloads. | Keep for now; add server-side filters or lower default where acceptable. |
| Repeated fetches | Low | Frontend | Dashboard fetches stats + reservations in parallel; acceptable. | — | No change. |

### DevOps / Deployment

| Title | Severity | Area | Description | Impact | Recommended fix |
|-------|----------|------|-------------|--------|------------------|
| Health check | Medium | Backend | `/health` returns only `{ status: 'ok' }`; no DB check. | Orchestrator may not detect DB failure. | Add DB ping; return 503 if DB down. |
| Docker secrets | High | Root | docker-compose uses default JWT_SECRET and POSTGRES_* defaults. | Production risk. | Document required env vars; use secrets in prod. |
| Frontend Dockerfile | Low | Frontend | Uses pnpm; project has pnpm-lock.yaml. | OK. | No change. |
| Backend entrypoint | — | Backend | docker-entrypoint.sh runs `prisma migrate deploy` when DATABASE_URL set. | OK. | No change. |

---

## 8. Quick Wins

1. **Set `typescript.ignoreBuildErrors: false`** in next.config.mjs and fix any type errors (or revert if too many in one go).
2. **Remove hardcoded admin fallback** in `lib/auth.ts` (the block that checks `ADMIN_EMAIL` / `ADMIN_PASSWORD` in `auth.login()`).
3. **Use `UserRole.CLIENT`** in `client.guard.ts` instead of `'CLIENT'`.
4. **Add a single sentence to README or docs:** “In production, set JWT_SECRET and do not use default.”
5. **Add DB check to `/health`** (e.g. Prisma `$queryRaw('SELECT 1')`, return 503 on failure).

---

## 9. Recommended Execution Plan

### Phase 1 — Critical (security and data integrity)
- Require and document JWT_SECRET for production; remove or isolate mock client auth and plain password storage.
- Point frontend register to POST `/auth/register` and remove mock registration path.
- Remove hardcoded admin fallback from frontend auth.

### Phase 2 — High (production readiness)
- Serve uploads from backend (or document reverse-proxy) so vehicle/document URLs work.
- Enable TypeScript build errors in Next.js and fix.
- Add DB health check to `/health`.

### Phase 3 — Medium (quality and consistency)
- Replace backend `any` DTOs and mappers with proper types.
- Improve loading states (skeleton/spinner) for admin.
- Add minimal test suite (auth + one admin flow).

### Phase 4 — Low (polish and docs)
- Consolidate docs (env vars, upload URL usage, API aliases).
- Reduce `any` in frontend where easy; optional next.config.ts.

---

## 10. Final Readiness Assessment

| Area | Score | Notes |
|------|-------|-------|
| **Global** | **5.5 / 10** | Works end-to-end for admin and public catalog; client path and security gaps block production. |
| **Frontend** | **6 / 10** | TypeScript throughout; build errors ignored; mock and API mixed; register not using API. |
| **Backend** | **7 / 10** | Clear structure; validation and DTOs in place for main routes; some `any`; uploads not served. |
| **Security** | **4 / 10** | JWT prod default; mock passwords in localStorage; hardcoded admin fallback; uploads need safe serving. |
| **Production readiness** | **4 / 10** | Docker and migrations OK; secrets and auth must be fixed; health and tests missing. |

---

*End of Master ToDo List*

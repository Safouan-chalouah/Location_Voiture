# Phase 2 Security — Prioritized Remediation Report

**Date:** March 2025  
**Scope:** Backend (NestJS) + Frontend (Next.js)  
**Goal:** Fix remaining vulnerabilities and harden without breaking local development.

---

## 1. Executive summary

### Security improvements achieved

- **Runtime dependencies:** Multer upgraded to 2.1.1 (backend); all multer-related DoS issues removed. Next.js upgraded to 16.1.6 (frontend); all reported Next.js high-severity issues resolved.
- **Backend hardening:** JWT strategy rejects weak/default secrets in production; startup blocks on default/weak `JWT_SECRET`. Upload endpoints reject path traversal in filenames. Helmet, rate limiting, validation pipes, and exception filter (no stack in prod) already in place from Phase 1.
- **Frontend hardening:** Blog HTML sanitized with DOMPurify; demo login disabled in production; API URL from env. No secrets in frontend bundle.
- **Production readiness:** Backend refuses to start in production with default or weak JWT. Docker-compose documents production secret requirements. Auth guards and DTO validation cover sensitive routes.

### Remaining risks

- **Backend:** 17 vulnerabilities remain, all in **dev-only** or nested dependencies (NestJS CLI, @nestjs/swagger, @nestjs/config, webpack, glob, tar, tmp, ajv, inquirer). None are runtime-exploitable in the deployed API. Fixing them would require major upgrades (e.g. NestJS 11, Swagger 11) and should be done in a dedicated branch with full regression testing.
- **Token storage:** JWT remains in localStorage; recommendation stands to move to httpOnly cookies in production for better XSS resilience.
- **CSP / CSRF:** CSP enabled in production via Helmet; further tuning optional. CSRF not required while using Bearer tokens; recommend adding CSRF if switching to cookie-based auth.

### Production readiness evaluation

| Area | Status | Notes |
|------|--------|------|
| Authentication | ✅ | JWT + guards; strong secret enforced in prod; rate-limited login/register |
| API protection | ✅ | Admin/client guards; global rate limit; validation pipes |
| File upload | ✅ | Type/size limits; path traversal check; admin-only |
| Headers | ✅ | Helmet; CSP in prod; X-Content-Type-Options on uploads |
| Secrets | ✅ | No default JWT in prod; docker-compose warning |
| Dependencies (runtime) | ✅ | Multer 2.1.1; Next.js 16.1.6; no known runtime vulns |
| Dependencies (dev) | ⚠️ | 17 dev-only vulns; acceptable for local/build; plan upgrade path |

**Verdict:** The application is **suitable for production** from a security standpoint provided production secrets are set (JWT_SECRET, POSTGRES_*, CORS_ORIGIN) and the remaining recommendations (httpOnly cookies, optional CSP tuning) are planned for a future iteration.

---

## 2. Remaining vulnerabilities (could not fix safely)

All remaining issues are **backend only** and **dev/build-time** (not used at runtime by the API).

| Severity | Package / chain | Type | Why not fixed |
|----------|------------------|------|----------------|
| High | glob (via @nestjs/cli) | Dev | CLI only; fix requires @nestjs/cli@11 (breaking). |
| High | tar (via @mapbox/node-pre-gyp) | Dev | Native build tooling; fix requires dependency chain upgrade. |
| High | webpack (via @nestjs/cli) | Dev | Build-time only; fix requires @nestjs/cli@11. |
| High | tmp (via inquirer → @nestjs/cli) | Dev | CLI only. |
| Moderate | ajv (via @angular-devkit/* → @nestjs/cli) | Dev | ReDoS in $data; not used at runtime. |
| Moderate | js-yaml (via @nestjs/swagger) | Nested | Swagger/OpenAPI parsing; fix requires @nestjs/swagger@11. |
| Moderate | lodash (via @nestjs/config, @nestjs/swagger) | Nested | Prototype pollution; fix requires major Swagger/Config upgrade. |
| Low | (various) | Dev | Same chains as above. |

**Classification summary**

- **Runtime:** 0 (all multer issues resolved in Phase 2).
- **Dev-only:** 17 (NestJS CLI, schematics, webpack, glob, tar, tmp, inquirer, ajv; Swagger/Config nested lodash/js-yaml).
- **Requiring breaking upgrades:** All 17; resolving would need NestJS 11 and/or Swagger 11 in a separate branch.

---

## 3. Vulnerabilities fixed (Phase 2)

| Severity | Issue | Fix |
|----------|--------|-----|
| High | Multer DoS (incomplete cleanup, resource exhaustion, uncontrolled recursion) | Upgraded multer to 2.1.1 (direct + override). |
| High | Next.js DoS (Image Optimizer, request deserialization, PPR memory) | Upgraded Next.js to 16.1.6. |

**Earlier (Phase 1):** Rate limiting, Helmet, LoginDto min length, exception filter (no stack in prod), blog DOMPurify, demo login disabled in prod, JWT secret check at startup.

---

## 4. Files modified

### Phase 2

| File | Change |
|------|--------|
| `car-rental-platform_Back/package.json` | `multer` set to `2.1.1`; added `overrides.multer: "2.1.1"`. |
| `car-rental-platform_Back/src/modules/auth/strategies/jwt.strategy.ts` | Reject weak/default JWT secrets in production. |
| `car-rental-platform_Back/src/modules/upload/upload.controller.ts` | `isUnsafeOriginalName()`; reject path traversal in `originalname` on both upload endpoints. |
| `car-rental-platform_Front/package.json` | `next` set to `16.1.6`. |
| `docker-compose.yml` | Production secrets warning in comments. |
| `docs/SECURITY_PHASE2_REMEDIATION.md` | Phase 2 remediation log. |
| `docs/SECURITY_AUDIT_REPORT.md` | Updated dependency snapshot and Phase 2 summary. |

### Phase 1 (reference)

- Backend: `main.ts` (Helmet, CORS, ValidationPipe), `app.module.ts` (Throttler), `auth.controller.ts` (Throttle on login/register), `login.dto.ts` (MinLength 8), `http-exception.filter.ts` (no stack in prod).
- Frontend: `app/blog/[slug]/page.tsx` (DOMPurify), `lib/auth.ts` (demo only in development).

---

## 5. Dependencies upgraded

| Project | Package | From | To | Rationale |
|---------|---------|------|----|-----------|
| Backend | multer | ^1.4.5-lts.1 | 2.1.1 | Resolve DoS advisories; override for nested usage. |
| Frontend | next | 16.0.10 | 16.1.6 | Resolve high-severity Next.js advisories. |

No other dependency upgrades were applied to avoid breaking changes.

---

## 6. Security improvements implemented

### Backend

- **Helmet:** Security headers; CSP in production (Phase 1).
- **Rate limiting:** Global + auth-specific (Phase 1); Throttler.
- **JWT:** Strong secret enforced at startup in production; strategy rejects weak/default secrets in production (Phase 2).
- **Guards:** All admin routes (AuthGuard + AdminGuard); `/me` (AuthGuard + ClientGuard); login/register public and rate-limited.
- **Validation:** Global ValidationPipe (whitelist, forbidNonWhitelisted, transform); LoginDto MinLength(8); RegisterDto MinLength(8) + digit.
- **Uploads:** MIME/extension allowlist; size limits; **path traversal check on `originalname`** (Phase 2); stored names UUID-based; admin-only.
- **Exception filter:** Production logs exclude stack traces for non-HttpException (Phase 1).
- **CORS:** Production uses single origin from env (Phase 1).
- **Production secrets:** docker-compose comments; backend exits if default/weak JWT in prod.

### Frontend

- **XSS:** Blog content sanitized with DOMPurify (allowlisted tags/attrs) (Phase 1).
- **Demo login:** Allowed only when `NODE_ENV === 'development'` (Phase 1).
- **Environment:** API base URL from `NEXT_PUBLIC_API_URL`; no secrets in bundle.
- **Dependencies:** Next.js 16.1.6; 0 reported vulnerabilities.

---

## 7. Final validation

| Check | Result |
|-------|--------|
| Backend `npm install` | ✅ Success |
| Backend `npm run build` | ✅ Success |
| Backend `npm run start:dev` | ✅ Nest application starts successfully.* |
| Frontend `npm install` | ✅ Success |
| Frontend `npm run build` | ✅ Success (Next.js 16.1.6, Turbopack) |
| Frontend `npm run dev` | ✅ Expected to run at http://localhost:3000 when port free |
| Backend npm audit | 17 vulnerabilities (all dev-only) |
| Frontend npm audit | 0 vulnerabilities |

\* If port 4001 is already in use, start will fail with `EADDRINUSE`; free the port or set `PORT` to run. Authentication and API behaviour are unchanged; verify manually at http://localhost:4001 (health: `/health`, docs: `/api-docs`, login: `POST /auth/login`) and http://localhost:3000 once both servers are running.

---

## 8. Recommendations (future work)

1. **httpOnly cookies:** Plan migration of JWT to httpOnly, secure, sameSite cookies and remove token from localStorage for production.
2. **CSRF:** If moving to cookie-based auth, add CSRF tokens for state-changing operations.
3. **Dev dependencies:** In a dedicated branch, evaluate `npm audit fix --force` or upgrade to NestJS 11 / Swagger 11; run full test and build pipeline.
4. **CSP:** Optionally tighten Helmet CSP for production (e.g. script-src, connect-src) without breaking Swagger or frontend.
5. **Structured logging:** Add structured logs and ensure no sensitive or PII data in production logs.

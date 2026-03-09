# Security Phase 2 — Remediation Report

**Date:** March 9, 2025  
**Scope:** Remaining vulnerabilities and hardening after Phase 1  
**Goal:** Fix safely without breaking local development.

---

## 1. Dependency vulnerability remediation

### Backend

| Action | Result |
|--------|--------|
| **multer** | Upgraded from `^1.4.5-lts.1` to **2.1.1** (pinned). Added `overrides.multer: "2.1.1"` so nested `@nestjs/platform-express` also resolves 2.1.1. **Vulnerabilities:** DoS (incomplete cleanup, resource exhaustion, uncontrolled recursion) — **resolved.** |
| **Other runtime deps** | No safe minor/patch upgrades for `@nestjs/swagger` (js-yaml, lodash) or `@nestjs/config` (lodash) without major version bump; left as-is to avoid breaking changes. |
| **Dev-only** | @nestjs/cli, webpack, glob, tar, tmp, inquirer, ajv — all **dev/build-time only**; not exploitable at runtime. Documented for future upgrade (NestJS 11 / audit fix --force in a dedicated branch). |

**Backend audit after Phase 2:** 17 vulnerabilities (4 low, 9 moderate, 4 high), down from 21. All **multer**-related issues cleared.

### Frontend

| Action | Result |
|--------|--------|
| **Next.js** | Upgraded from **16.0.10** to **16.1.6** (patched). **Vulnerabilities:** DoS (Image Optimizer remotePatterns), HTTP request deserialization DoS, PPR Resume unbounded memory — **resolved.** |

**Frontend audit after Phase 2:** **0 vulnerabilities.**

---

## 2. Backend hardening applied

### JWT / auth

- **jwt.strategy.ts:** Rejects known weak/default secrets in production (same list as `main.ts`: `your-super-secret-jwt-key-change-in-production`, `default-secret-change-me`). In dev, these remain allowed for convenience; `main.ts` still blocks startup in production if `JWT_SECRET` is missing, short, or in the blocklist.
- **Auth-sensitive routes:** Confirmed all admin routes use `AuthGuard('jwt')` + `AdminGuard`; `/me` uses `AuthGuard('jwt')` + `ClientGuard`; login/register are intentionally public and rate-limited.

### Upload path checks

- **upload.controller.ts:** Added `isUnsafeOriginalName()` — rejects any `originalname` containing `..`, `path.sep`, or `/`/`\`. Applied to both `vehicle-image` and `document` endpoints. Stored filenames remain UUID-based; this adds defense-in-depth against path traversal in metadata.

### DTO validation

- Global `ValidationPipe` (whitelist, forbidNonWhitelisted, transform) already applied. Auth DTOs: `LoginDto` (Phase 1) and `RegisterDto` already have strong password rules. Other DTOs reviewed; no additional changes required for Phase 2.

### Production secrets (docker-compose)

- **docker-compose.yml:** Expanded top comment with **PRODUCTION** warning: backend will not start with default/weak `JWT_SECRET`; must set `JWT_SECRET`, `POSTGRES_PASSWORD`, and `CORS_ORIGIN` (and optionally `POSTGRES_USER`/`POSTGRES_DB`) for production.

---

## 3. Files modified (Phase 2)

| File | Change |
|------|--------|
| **Backend** | |
| `package.json` | `multer` → `2.1.1`, added `overrides.multer: "2.1.1"`. |
| `src/modules/auth/strategies/jwt.strategy.ts` | Reject weak/default JWT secrets in production. |
| `src/modules/upload/upload.controller.ts` | `isUnsafeOriginalName()`; reject path traversal in file `originalname`. |
| **Frontend** | |
| `package.json` | `next` → `16.1.6`. |
| **Repo** | |
| `docker-compose.yml` | Production secrets warning in comments. |
| `docs/SECURITY_PHASE2_REMEDIATION.md` | This document. |

---

## 4. Not done in Phase 2 (by design)

- **httpOnly cookies / CSRF:** Not implemented. Recommendation remains: when moving auth to cookies, use httpOnly, secure, sameSite and add CSRF protection. Documented in main Security Report.
- **CSP tuning:** Helmet CSP is already enabled in production. No further CSP customization (e.g. for Swagger) to avoid breaking local dev; can be tightened later per environment.
- **Structured logging / redaction:** Left for future; exception filter already limits stack traces in production.
- **Dev-dependency upgrades (NestJS CLI, webpack, etc.):** Require major version or `npm audit fix --force`; deferred to avoid breaking local development. Plan in a separate branch with full regression testing.

---

## 5. Verification

- **Backend:** `npm install` and `npm run build` succeed. Multer 2.1.1 and `memoryStorage()` / `FileInterceptor` work with existing code.
- **Frontend:** `npm install` and `npm run build` succeed (Next.js 16.1.6, Turbopack). No app router or config regression observed.
- **Local run:** Project remains runnable locally; no breaking changes introduced.

---

## 6. Summary

Phase 2 reduced backend vulnerabilities (21 → 17) by fixing **multer** (runtime) and eliminated frontend vulnerabilities (1 → 0) by upgrading **Next.js**. Hardening included JWT secret blocklist in strategy, upload filename path-traversal checks, and clearer production secrets guidance in docker-compose. Remaining backend issues are dev-only or require major upgrades; they are documented in the main Security Audit Report.

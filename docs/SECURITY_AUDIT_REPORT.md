# Security Audit Report — Car Rental Platform

**Date:** March 8, 2025  
**Scope:** Backend (NestJS API) + Frontend (Next.js)  
**Auditor role:** Senior Application Security Engineer

---

## 1. Executive Summary

A full security scan was performed across authentication, API security, data security, frontend security, configuration, and dependencies. Vulnerabilities were classified by severity, fixes were applied where possible, and hardening measures (Helmet, rate limiting, validation, sanitization) were implemented. Some findings require dependency upgrades or architectural changes and are documented as remaining recommendations.

---

## 2. Vulnerabilities Found (by category)

### 2.1 Authentication

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| A1 | JWT secret weak/default in non-production | **Medium** | `jwt.strategy.ts` used fallback `'default-secret-change-me'` when `JWT_SECRET` unset; production already enforced in `main.ts`. |
| A2 | No rate limiting on login/register | **High** | Enables brute-force and credential stuffing. |
| A3 | LoginDto password only MinLength(1) | **Medium** | Weak validation; RegisterDto already had MinLength(8). |
| A4 | Token and profile in localStorage | **Medium** | Tokens in localStorage are exposed to XSS; httpOnly cookies are preferred for production. |
| A5 | Mock demo credentials (client) | **High** | Hardcoded demo@client.com/demo1234 allowed login in any environment. |

### 2.2 API Security

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| B1 | No global rate limiting | **High** | API could be abused for DoS or scraping. |
| B2 | No security headers (Helmet) | **Medium** | Missing X-DNS-Prefetch-Control, X-Content-Type-Options, etc. |
| B3 | Admin/client routes | **Low** | Guards (AuthGuard + AdminGuard/ClientGuard) were correctly applied. |

### 2.3 Data Security

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| D1 | Health check uses parameterized raw query | **Low** | `prisma.$queryRaw\`SELECT 1\`` — no SQL injection. |
| D2 | Upload: MIME/extension allowlist, size limits | **Low** | Admin-only upload with restrictions; path traversal only partially mitigated. |

### 2.4 Frontend Security

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| F1 | Unsanitized HTML in blog (`dangerouslySetInnerHTML`) | **High** | If `post.content` ever comes from API/CMS, XSS is possible. |
| F2 | Token/profile in localStorage | **Medium** | Same as A4. |

### 2.5 Configuration

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| C1 | docker-compose default secrets | **Medium** | Default JWT and DB credentials; comment already states production must override. |
| C2 | Full stack trace logged for non-HttpException | **Medium** | Internal paths could leak if logs are exposed. |
| C3 | CORS | **Low** | Production uses single `CORS_ORIGIN`; dev allows localhost. |

### 2.6 Dependencies

| ID | Finding | Severity | Explanation |
|----|---------|----------|-------------|
| N1 | Backend: 21 vulnerabilities (4 low, 8 moderate, 9 high) | **High** | multer (DoS), glob (cli), tar, webpack, ajv, lodash, js-yaml, tmp, etc. |
| N2 | Frontend: 1 high (Next.js) | **High** | DoS / memory issues in Next.js Image Optimizer and PPR. |

---

## 3. Fixes Applied

### Critical

- **JWT / admin routes:** Production already refused startup if `JWT_SECRET` was missing, short, or default; no auth bypass found; admin routes protected with AuthGuard + AdminGuard. No additional code change.

### High

- **Rate limiting:**  
  - Installed `@nestjs/throttler`.  
  - Global: 100 requests/minute per IP.  
  - Auth: 10 requests/minute per IP for `POST /auth/login` and `POST /auth/register` via `@Throttle({ auth: { limit: 10, ttl: 60000 } })`.
- **XSS (blog):**  
  - Installed `isomorphic-dompurify`.  
  - Replaced raw `dangerouslySetInnerHTML={{ __html: post.content }}` with `DOMPurify.sanitize(post.content, { ALLOWED_TAGS: ["p", "h2", "h3", "ul", "ol", "li", "strong", "a", "br"], ALLOWED_ATTR: ["href", "target", "rel"] })`.
- **Mock credentials:**  
  - Demo client login (`demo@client.com` / `demo1234`) only allowed when `process.env.NODE_ENV === "development"` (gated via `isDemoAllowed()`). Production builds no longer accept this backdoor.

### Medium

- **Helmet:** Installed `helmet` and applied in `main.ts` with `contentSecurityPolicy` enabled in production only to avoid breaking Swagger/dev.
- **LoginDto:** Password validation strengthened to `@MinLength(8)` with message (aligned with RegisterDto).
- **Exception filter:** In production, only `exception.message` is logged for non-HttpException errors; stack traces are logged only in non-production.

### Low

- **Validation:** Global `ValidationPipe` already had `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`.  
- **Uploads:** Static `/uploads` already served with `X-Content-Type-Options: nosniff`.  
- **Logs:** Reduced sensitive detail in production (see exception filter above).

---

## 4. Files Modified

### Backend (`car-rental-platform_Back/`)

| File | Change |
|------|--------|
| `package.json` | Added `helmet`, `@nestjs/throttler`. |
| `src/main.ts` | Applied `helmet({ contentSecurityPolicy: process.env.NODE_ENV === 'production' })`. |
| `src/app.module.ts` | Imported `ThrottlerModule`, `ThrottlerGuard`; registered `ThrottlerModule.forRoot([...])` and `APP_GUARD` with `ThrottlerGuard`. |
| `src/modules/auth/auth.controller.ts` | Added `@Throttle({ auth: { limit: 10, ttl: 60000 } })` on `login` and `register`. |
| `src/modules/auth/dto/login.dto.ts` | Password: `@MinLength(8, { message: '...' })`. |
| `src/common/filters/http-exception.filter.ts` | In production, log only `exception.message` for non-HttpException; stack only in non-production. |

### Frontend (`car-rental-platform_Front/`)

| File | Change |
|------|--------|
| `package.json` | Added `isomorphic-dompurify`. |
| `app/blog/[slug]/page.tsx` | Import DOMPurify; sanitize `post.content` before `dangerouslySetInnerHTML` with allowlisted tags/attrs. |
| `lib/auth.ts` | Introduced `isDemoAllowed()` (development only); mock client login only when `isDemoAllowed()` is true. |

---

## 5. Hardening Summary

### Backend

- **Helmet:** Security headers (CSP in production, X-DNS-Prefetch-Control, X-Content-Type-Options, etc.).
- **Rate limiting:** Global 100 req/min; auth 10 req/min for login/register.
- **CORS:** Already restricted in production to `CORS_ORIGIN`.
- **DTO validation:** Global ValidationPipe + strict LoginDto password length.
- **JWT:** Production startup check for strong, non-default `JWT_SECRET` (pre-existing).

### Frontend

- **Token handling:** Still in localStorage (see recommendations); mock credentials disabled in production.
- **XSS:** Blog HTML sanitized with DOMPurify and allowlisted tags/attributes.
- **Environment:** `NEXT_PUBLIC_API_URL` used for API base; demo gated by NODE_ENV.

---

## 6. Remaining Recommendations

### High priority

1. **Dependencies (backend):** Run `npm audit` and plan upgrades:  
   - **multer:** Upgrade to 2.x (breaking; may require NestJS/platform-express compatibility check).  
   - **Next.js (frontend):** Apply `npm audit fix` or upgrade to a patched Next.js version when feasible (e.g. 16.1.6 or as advised by advisory).  
   - **@nestjs/cli / webpack / glob / tar / etc.:** Prefer upgrading within major versions or scheduling `npm audit fix --force` in a dedicated branch with full regression testing.

2. **Token storage:** For production, consider moving JWT to httpOnly, secure, sameSite cookies and removing tokens from localStorage to reduce XSS impact.

### Medium priority

3. **CSP:** Tune Helmet’s Content-Security-Policy for your APIs and Swagger if needed.  
4. **Upload:** Add explicit path traversal checks and optional virus scanning for uploaded files.  
5. **Secrets:** Ensure production deployments never use default `docker-compose` secrets; use secrets management (e.g. env files or orchestration secrets).

### Low priority

6. **Logging:** Consider structured logging and redaction of any user/session data in production.  
7. **CSRF:** If you later add cookie-based auth, implement CSRF tokens for state-changing operations.

---

## 7. Dependency Audit Snapshot

### Backend (`npm audit`) — updated after Phase 2

- **Counts:** 17 vulnerabilities (4 low, 9 moderate, 4 high), down from 21 after Phase 2.  
- **Fixed in Phase 2:** multer upgraded to 2.1.1; all multer-related DoS issues resolved.  
- **Remaining:** Dev-only or nested (glob, tar, webpack, ajv, lodash, js-yaml, tmp); see **docs/SECURITY_PHASE2_REMEDIATION.md**.  

### Frontend (`npm audit`) — updated after Phase 2

- **Counts:** 0 vulnerabilities after Phase 2 (Next.js upgraded to 16.1.6).  

---

## 8. Phase 2 remediation (March 2025)

See **docs/SECURITY_PHASE2_REMEDIATION.md**. Summary: multer → 2.1.1, Next.js → 16.1.6; JWT strategy rejects weak secrets in prod; upload path-traversal check; docker-compose production warning. Backend and frontend build and run locally without regression.

---

## 9. Conclusion

Critical and high-risk issues addressed in this audit include: rate limiting (global and auth), XSS mitigation on the blog page, removal of production mock login, Helmet security headers, stronger login password validation, and reduced error detail in production logs. **Phase 2** addressed multer and Next.js dependency vulnerabilities and added upload path checks plus JWT/docker-compose hardening. Remaining work: dev-only dependency upgrades (NestJS CLI / webpack etc.) when upgrading to NestJS 11 or via a dedicated branch; for production, consider httpOnly cookies and further CSP/upload tuning (see Phase 2 doc).

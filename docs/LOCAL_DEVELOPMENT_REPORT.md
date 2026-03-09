# Local Development Audit & Fix Report

**Date:** 2025-03-08  
**Scope:** car-rental-platform_Back (NestJS) + car-rental-platform_Front (Next.js)

---

## 1. Root Cause of the Issue

The frontend was failing with **"An unexpected error occurred"** due to a combination of:

### Primary cause: LanguageProvider returning `null` during SSR

- **File:** `car-rental-platform_Front/contexts/language-context.tsx`
- **Behavior:** The provider used `if (!isReady) return null`. On the **server**, `useEffect` never runs, so `isReady` stayed `false` and the root layout’s content was always `null` during SSR.
- **Effect:** The server-rendered HTML had an empty app shell. In some Next.js/React flows this led to a blank page or the app surfacing a generic error (including the backend’s default 500 message if any API call failed and was shown as the main UI error).
- **Fix:** The provider now **always** renders its children (and the context value). Locale still defaults to `"fr"` and is updated from `localStorage` in `useEffect` on the client. This keeps SSR and hydration consistent and avoids an empty root.

### Secondary causes addressed

1. **Metadata syntax (layout):** The `metadata` object had inconsistent formatting (e.g. `generator`). Formatting was normalized for clarity and validity.
2. **CORS in development:** Backend only allowed `http://localhost:3000`. If the frontend ran on another port (e.g. 3002), API calls were blocked. CORS was updated so that in **development** any `http(s)://localhost:*` origin is allowed.
3. **Environment variable:** `.env.local` was ensured to exist with `NEXT_PUBLIC_API_URL=http://localhost:4001` so the frontend always has the correct API base URL in local dev.

### Note on the exact error message

The string **"An unexpected error occurred."** is the backend’s default message for **500 INTERNAL_ERROR** (see `car-rental-platform_Back/src/common/filters/http-exception.filter.ts`). So the message can appear when:

- The frontend calls the API and the backend returns 500 (e.g. unhandled exception or DB down), **or**
- The UI was in a bad state (e.g. empty root due to `LanguageProvider` returning `null`) and the app showed a generic or API error.

Fixes applied address both the empty root and the local dev setup (CORS + env) so the app starts and talks to the backend correctly.

---

## 2. Files Modified

| File | Change |
|------|--------|
| `car-rental-platform_Front/contexts/language-context.tsx` | Removed `if (!isReady) return null`; provider always renders children. |
| `car-rental-platform_Front/app/layout.tsx` | Normalized `metadata` (e.g. `generator` formatting). |
| `car-rental-platform_Front/.env.local` | Created/updated with `NEXT_PUBLIC_API_URL=http://localhost:4001`. |
| `car-rental-platform_Back/src/main.ts` | CORS: in development, allow any `localhost` origin; in production, keep `CORS_ORIGIN`. |
| `docs/LOCAL_DEVELOPMENT_REPORT.md` | This report. |

---

## 3. Code Changes Made

### 3.1 `contexts/language-context.tsx`

**Before:**  
Provider returned `null` when `!isReady`, so the whole app tree was missing during SSR and on first client paint until `useEffect` ran.

**After:**  
Provider always returns:

```tsx
return (
  <LanguageContext.Provider value={{ locale, direction, setLocale, t, isReady }}>
    {children}
  </LanguageContext.Provider>
)
```

Comment updated to state that children are always rendered so SSR and hydration have content and to avoid “unexpected error” / blank root.

### 3.2 `app/layout.tsx`

**Before:**  
```ts
description: "...",
   generator: 'v0.app'
}
```

**After:**  
```ts
description: "...",
  generator: "v0.app",
}
```

### 3.3 `car-rental-platform_Back/src/main.ts`

**Before:**  
```ts
app.enableCors({ origin: process.env.CORS_ORIGIN || 'http://localhost:3000', credentials: true });
```

**After:**  
```ts
const corsOrigin = process.env.CORS_ORIGIN || 'http://localhost:3000';
app.enableCors({
  origin: process.env.NODE_ENV === 'production' ? corsOrigin : (origin, cb) => {
    if (!origin || /^https?:\/\/localhost(:\d+)?$/.test(origin)) return cb(null, true);
    return cb(null, corsOrigin);
  },
  credentials: true,
});
```

In development, any `http(s)://localhost` (with or without port) is allowed; in production, only `CORS_ORIGIN` is used.

### 3.4 `.env.local` (frontend)

Contents:

```env
# Backend API URL for local development (must match backend port)
NEXT_PUBLIC_API_URL=http://localhost:4001
```

---

## 4. Commands to Run the Project

### Backend

```bash
cd car-rental-platform_Back
npm install
npm run start:dev
```

- **URL:** http://localhost:4001  
- **Health:** http://localhost:4001/health  
- **Docs:** http://localhost:4001/api-docs  

**Requirements:** PostgreSQL and `DATABASE_URL` (e.g. in `.env`). If the DB is not reachable, `/health` will return 503; other routes may return 500 until the DB is up.

### Frontend

```bash
cd car-rental-platform_Front
npm install
npm run dev
```

- **URL:** http://localhost:3000 (or the port printed by Next.js if 3000 is in use)

**Note:** Ensure `car-rental-platform_Front/.env.local` contains `NEXT_PUBLIC_API_URL=http://localhost:4001`. It was created/updated by this audit.

### Run both (two terminals)

1. Terminal 1: `cd car-rental-platform_Back && npm install && npm run start:dev`
2. Terminal 2: `cd car-rental-platform_Front && npm install && npm run dev`

Then open http://localhost:3000 and, for the API, http://localhost:4001/health.

---

## 5. Final Architecture Validation

| Check | Status |
|-------|--------|
| Backend starts (`npm run start:dev`) | OK |
| Backend health (`GET /health`) | OK (200 when DB is up; 503 when DB is down) |
| Backend CORS | OK (allows localhost in dev) |
| Frontend builds (`npm run build`) | OK |
| Frontend dev (`npm run dev`) | OK (root always renders) |
| Frontend env | OK (`.env.local` with `NEXT_PUBLIC_API_URL`) |
| API base URL | OK (frontend uses 4001; backend listens on 4001) |
| Ports | Backend 4001, Frontend 3000 (or next available) |

**Architecture (local):**

- **Frontend:** Next.js 16 (Turbopack), port 3000, reads `NEXT_PUBLIC_API_URL` from `.env.local`.
- **Backend:** NestJS 10, port 4001, CORS allows localhost in development, serves API and `/uploads`, health check includes DB.
- **Communication:** Frontend calls `http://localhost:4001` for auth, admin, and public APIs; CORS and env are aligned for local dev.

No unresolved errors from this audit. The project should start successfully in local development when the backend (and DB) and frontend are run as above.

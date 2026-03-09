# Frontend — Admin auth integration

Admin authentication is wired to the backend; client login and register still use the existing mock/localStorage flow.

## Modified frontend files

| File | Changes |
|------|--------|
| `car-rental-platform_Front/lib/auth.ts` | Added `getApiBase()` (reads `NEXT_PUBLIC_API_URL`). Added async `loginAdmin(email, password)` that calls `POST {API}/auth/login`, stores JWT in `auth_token`, role in `auth_role`, admin profile in `admin_profile` (same keys as before). Returns `{ success, role?, errorMessage? }`. Left existing `login()` unchanged for client/mock. |
| `car-rental-platform_Front/app/admin/login/page.tsx` | Replaced `auth.login(...)` with `await auth.loginAdmin(...)`. Error message uses `result.errorMessage` when present (e.g. "Compte suspendu." from backend), otherwise "Email ou mot de passe incorrect." |
| `car-rental-platform_Front/.env.example` | Added `NEXT_PUBLIC_API_URL` for the backend base URL. |

## Env variables

- **`NEXT_PUBLIC_API_URL`** (optional): Backend base URL. Default if unset: `http://localhost:4001`.

Create `.env.local` in the frontend root if you need to override:

```bash
NEXT_PUBLIC_API_URL=http://localhost:4001
```

## Behaviour

- **Admin login:** Form submits → `auth.loginAdmin(email, password)` → `POST /auth/login` → on 200 with `role: "ADMIN"` the frontend stores `token`, `auth_role`, and admin profile in localStorage (same keys as before: `auth_token`, `auth_role`, `admin_profile`).
- **Protected admin pages:** `app/admin/layout.tsx` still uses `auth.isAuthenticated()` and `auth.isAdmin()` (localStorage). No change; they now read the session created by the real login.
- **Logout:** `auth.logout()` still only clears localStorage; no backend call.
- **Client login / register:** Unchanged; still use `auth.login()` and `auth.register()` with mock/localStorage.

## Manual test steps

1. **Backend running**
   - In `backend/`: set `DATABASE_URL` and run `npx prisma migrate dev` + `npx prisma db seed`.
   - Start API: `npm run start:dev` (e.g. http://localhost:4001).

2. **Frontend**
   - From `car-rental-platform_Front/`: `npm run dev`.
   - Optional: copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_API_URL` if not using default.

3. **Admin login (success)**
   - Open http://localhost:3000/admin/login (or your frontend URL).
   - Email: `admin@sokescar.com`, Password: `admin1234`.
   - Submit → should redirect to `/admin/dashboard`.
   - Sidebar should show admin name (from backend user).
   - Navigate to other admin pages (réservations, véhicules, etc.) → no redirect to login.

4. **Admin login (wrong password)**
   - Email: `admin@sokescar.com`, Password: `wrong`.
   - Submit → error "Email ou mot de passe incorrect." (or backend message if returned), no redirect.

5. **Admin login (client account)**
   - Use a client email/password that exists in the backend (e.g. from register).
   - Submit → "Accès refusé. Vous n'avez pas les droits administrateur." and logout.

6. **Logout**
   - From any admin page, click Déconnexion → redirect to `/admin/login`. Reopen `/admin/dashboard` → redirect to login (session cleared).

7. **Client flow unchanged**
   - Public login page: use demo or registered client → should still work with mock (no backend call for client login).

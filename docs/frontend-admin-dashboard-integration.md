# Frontend — Admin Dashboard integration

The admin dashboard now loads stats and reservations from the backend. Same UI, state shape, and field names; only the data source changed.

## Modified frontend files

| File | Changes |
|------|--------|
| `car-rental-platform_Front/lib/auth.ts` | Added `getToken(): string \| null` and `getApiBase(): string` for API calls. |
| `car-rental-platform_Front/app/admin/dashboard/page.tsx` | Replaced `adminData.initSeedData()` / `getReservations()` / `getVehicles()` with `GET /admin/dashboard/stats` and `GET /admin/dashboard/reservations?limit=100` (Bearer token). State: `stats`, `reservations`, `loading`, `error`. KPI cards use `stats`; occupancy card uses `stats.rentedOrReservedVehicles` / `stats.totalVehicles`. Charts and "Réservations récentes" table use `reservations` (client-side filtering by view/month/year/agency unchanged). Loading: "Chargement du dashboard..."; error: inline message; empty: table/charts empty. Removed `vehicles` state and `calculateKPIs()` (KPIs come from API). |

## Modified backend files

| File | Changes |
|------|--------|
| `backend/src/modules/dashboard/dashboard.service.ts` | `getStats()`: added `totalVehicles` and `rentedOrReservedVehicles`. `getReservations()`: returns full AdminReservation shape (client: { prenom, nom, email, tel }, pickup/dropoff, immat, etc.) and uses `limit=100` by default. |

## Required env variables

Same as admin auth:

- **`NEXT_PUBLIC_API_URL`** (optional): backend base URL. Default: `http://localhost:4001`.

No new env variables.

## Manual test steps

1. **Backend** running (e.g. `npm run start:dev` in `backend/`), **frontend** running (e.g. `npm run dev` in `car-rental-platform_Front/`).
2. Log in as admin: `/admin/login` → `admin@sokescar.com` / `admin1234` → redirect to `/admin/dashboard`.
3. **Loading:** On first load, "Chargement du dashboard..." appears; then the 6 KPI cards, charts, and "Réservations récentes" table appear with API data.
4. **Stats:** Cards show: Réservations, Chiffre d'affaires, Taux d'occupation (with "X / Y véhicules"), Annulations, Alertes / Maintenance, Ticket moyen. Values come from `GET /admin/dashboard/stats`.
5. **Reservations:** Table and charts use `GET /admin/dashboard/reservations?limit=100`. Filters (Mois, Année, Agence) still filter this list client-side; charts and table update accordingly.
6. **Empty:** With no reservations in DB, table and charts are empty; KPI cards show 0 (or backend aggregates).
7. **Error:** Stop the backend and reload dashboard → error message "Impossible de charger le dashboard." (or "Non authentifié." if token missing). No layout change.

## Mismatches found and handled

| Topic | Frontend expectation | Backend (before) | Resolution |
|-------|----------------------|-------------------|------------|
| Dashboard reservations shape | Full `AdminReservation` (client.prenom/nom, pickup/dropoff, immat, etc.) for table and charts | Dashboard returned simplified `{ id, client (string), vehicleLabel, status, pickupDate, total }` | Backend `getReservations()` now returns full AdminReservation shape (same as admin reservations list). |
| Occupancy card "X / Y véhicules" | Needs vehicle counts | Stats had only `occupancyRate` and `inMaintenance` | Backend stats now include `totalVehicles` and `rentedOrReservedVehicles`; frontend uses them in the occupancy card. |
| KPI deltas (vs période précédente) | Frontend used to compute from filtered reservations | Backend returns global stats with `reservationsDelta: 0`, `revenueDelta: 0` | Kept backend as-is; frontend displays API values. Deltas may be 0 until backend implements period comparison. |

No change to auth flow, other admin pages, or UI design/layout.

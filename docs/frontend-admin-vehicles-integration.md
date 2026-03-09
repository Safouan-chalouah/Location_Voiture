# Frontend — Admin Vehicles integration

The admin vehicles module (list + CRUD + maintenance) now uses the backend API. Same field names, state shape, filters, pagination, and UI.

## Modified frontend files

| File | Changes |
|------|--------|
| **`car-rental-platform_Front/lib/admin-vehicles-api.ts`** | New module. `vehiclesApi.getVehicles()` (GET /admin/vehicles?page=1&limit=500), `getVehicle(id)`, `createVehicle(body)`, `updateVehicle(id, body)`, `setMaintenance(id, inMaintenance)`. Uses `auth.getToken()` and `auth.getApiBase()`. Maps API response to frontend `Vehicle` via `toVehicle()` (same shape; optional fields normalized). |
| **`car-rental-platform_Front/app/admin/vehicles/page.tsx`** | Replaced `adminData.initSeedData()` / `getVehicles()` / `saveVehicles()` with `vehiclesApi.getVehicles()` in a `fetchVehicles()` called on mount. Added `loading` and `error` state; error banner and "Chargement des véhicules..." when loading. Edit: `vehiclesApi.updateVehicle(id, editForm)` then update local state with returned vehicle. Maintenance: `vehiclesApi.setMaintenance(id, inMaintenance)` then update local state. Add: `vehiclesApi.createVehicle(body)` then prepend returned vehicle to state. Filters, search, pagination (client-side) unchanged. Empty state: existing "Aucun véhicule trouvé" in table. |

## Exact changes (concise)

### `lib/admin-vehicles-api.ts` (new)
- `getHeaders()`: Bearer token from `auth.getToken()`; throws if no token.
- `getBase()`: `auth.getApiBase()`.
- `toVehicle(raw)`: maps API object to `Vehicle` (id, marque, modele, annee, anneeArret, immat, type, statut, km, prixJour, agence, image, description, previousStatus).
- `vehiclesApi.getVehicles()`: GET `.../admin/vehicles?page=1&limit=500`, returns `data.map(toVehicle)`.
- `vehiclesApi.getVehicle(id)`: GET `.../admin/vehicles/:id`, returns `toVehicle(json)`.
- `vehiclesApi.createVehicle(body)`: POST with body (no id); returns created `Vehicle`.
- `vehiclesApi.updateVehicle(id, body)`: PATCH with partial body; returns updated `Vehicle`.
- `vehiclesApi.setMaintenance(id, inMaintenance)`: PATCH `.../maintenance` with `{ inMaintenance }`; returns updated `Vehicle`.

### `app/admin/vehicles/page.tsx`
- Imports: `Vehicle` from admin-data, `vehiclesApi` from admin-vehicles-api; removed `adminData`.
- State: added `loading`, `error`.
- `fetchVehicles()`: sets loading/error, calls `vehiclesApi.getVehicles()`, then `setVehicles(data)`; filter effect derives `filteredVehicles`.
- `useEffect` on mount: only `fetchVehicles()` (no initSeedData).
- `handleSaveEdit`: `vehiclesApi.updateVehicle(selectedVehicle.id, editForm)` → on success replace item in state and close dialog; on failure toast.
- `handleMaintenanceToggle`: `vehiclesApi.setMaintenance(vehicle.id, vehicle.statut !== "Maintenance")` → on success replace item in state; on failure toast.
- `handleSaveAdd`: build body (no id), `vehiclesApi.createVehicle(body)` → on success prepend to state and close dialog; on failure toast.
- UI: above content, `{error && <div>...</div>}` and `{loading && <p>Chargement des véhicules...</p>}`.

## Manual test steps

1. Backend and frontend running; log in as admin.
2. Open **Admin → Parc véhicules** (`/admin/vehicles`).
3. **Loading:** "Chargement des véhicules..." then table with API data (or empty).
4. **List:** Columns Véhicule, Immatriculation, Type, Année d'arrêt, Statut, Km, Prix/jour, Actions. Data matches backend (or "Aucun véhicule trouvé" if DB empty).
5. **Filters:** Afficher filtres → Type, Agence, Immatriculation, Année min/max, Prix min/max, Statut (multi-select). Apply filters → list updates (client-side). Réinitialiser → filters clear.
6. **Search:** Type in search box → list filters by marque, modele, immat, type, statut.
7. **Pagination:** If > 15 items, pagination appears; Précédent/Suivant and page numbers work.
8. **Edit:** Click Edit on a row → dialog opens with current values. Change fields, Enregistrer → PATCH sent, row updates from response; toast "Véhicule modifié".
9. **Maintenance:** Click wrench → PATCH .../maintenance with `inMaintenance: true/false`; row statut/previousStatus updates; toast.
10. **Add:** Ajouter un véhicule → fill Marque, Modèle, Immatriculation, Prix/jour (and optional fields). Créer → POST sent; new row appears at top with backend-generated id; toast "Véhicule ajouté".
11. **Error:** Stop backend, reload page → error banner "Impossible de charger les véhicules." Save/edit with backend down → toast error.

## Mismatches between API and frontend

| Topic | Frontend | API | Resolution |
|-------|----------|-----|------------|
| Vehicle shape | `Vehicle` (id, marque, modele, annee, anneeArret, immat, type, statut, km, prixJour, agence, image?, description?, previousStatus?) | Same field names in PRD/backend | No mapping needed; `toVehicle()` only normalizes types (e.g. number/string). |
| Multiple status filter | Filters by `statuses: string[]` (e.g. several statuts) | GET /admin/vehicles accepts single `status` | Frontend fetches up to 500 vehicles then filters client-side (statuses, type, agency, etc.), so multi-status and all other filters behave as before. |
| Pagination | Client-side, 15 per page | Backend returns `{ data, page, limit, total }` with server pagination | Frontend requests `limit=500`, uses `data` as full list and keeps client-side pagination and filters unchanged. |

No change to design, layout, or component hierarchy.

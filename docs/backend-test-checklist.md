# Backend test checklist — manual validation before frontend connection

Use **Swagger** (`http://localhost:4001/api-docs`) or **Postman** to run through this list. Contract reference: `docs/PRD-Backend-Implementation.md`.

---

## 1. Environment

- [ ] `.env` has `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `PORT` (e.g. 4001)
- [ ] `npm run prisma:migrate` and `npm run prisma:seed` executed
- [ ] `npm run start:dev` — server runs without errors

---

## 2. Auth (no token)

| # | Method | URL | Check |
|---|--------|-----|--------|
| 1 | POST | `/auth/login` | Body: `{ "email": "admin@sokescar.com", "password": "admin1234" }` → 200, response has `success`, `role`, `token`, `user` (id, firstName, lastName, email, phone?, role) |
| 2 | POST | `/auth/login` | Wrong password → 401, body `{ "error": "UNAUTHORIZED", "message": "..." }` |
| 3 | POST | `/auth/register` | Valid body (firstName, lastName, email, password; phone optional) → 200, `token`, `user` with role CLIENT |
| 4 | POST | `/auth/register` | Same email again → 409, body `error`, `message` |

---

## 3. Auth (with Bearer token)

Use token from login in header: `Authorization: Bearer <token>`.

| # | Method | URL | Check |
|---|--------|-----|--------|
| 5 | GET | `/auth/me` | 200, body `{ "user": { id, firstName, lastName, email, phone, role } }`; optional `profile` for CLIENT |
| 6 | POST | `/auth/logout` | 200 or 204 |

---

## 4. Pagination shape (all list endpoints)

For every **paginated** list below, response must be **exactly**:

```json
{ "data": [ ... ], "page": 1, "limit": 15, "total": N }
```

- [ ] GET `/admin/vehicles` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/reservations` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/documents` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/pricing` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/vouchers` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/users` → `data`, `page`, `limit`, `total`
- [ ] GET `/admin/dashboard/reservations` → `data`, `page`, `limit`, `total`

---

## 5. Admin — Agencies (non‑paginated)

| # | Method | URL | Check |
|---|--------|-----|--------|
| 7 | GET | `/admin/agencies` | 200, body `{ "data": [ { id, name, address, city, type, hours, phone, email, mapsLink, status, services } ] }` (no page/limit/total) |
| 8 | GET | `/admin/agencies/:id` | 200, single agency same shape |
| 9 | POST | `/admin/agencies` | 201, body with all agency fields (type: Aéroport | Centre-ville | Partenaire; status: Active | Fermée temporairement) |
| 10 | PATCH | `/admin/agencies/:id` | 200, updated agency |

---

## 6. Admin — Vehicles

| # | Method | URL | Check |
|---|--------|-----|--------|
| 11 | GET | `/admin/vehicles` | Paginated; each item: id, marque, modele, annee, anneeArret, immat, type, statut, km, prixJour, agence, image, description, previousStatus? |
| 12 | GET | `/admin/vehicles/:id` | 200, same shape |
| 13 | POST | `/admin/vehicles` | 201, body with statut in (Disponible, Réservé, Loué, Prolongée, Maintenance) |
| 14 | PATCH | `/admin/vehicles/:id` | 200, updated vehicle |
| 15 | PATCH | `/admin/vehicles/:id/maintenance` | Body `{ "inMaintenance": true }` → 200, statut "Maintenance", previousStatus set; false → statut restored |

---

## 7. Admin — Reservations

| # | Method | URL | Check |
|---|--------|-----|--------|
| 16 | GET | `/admin/reservations` | Paginated; each item: id, client: { prenom, nom, email, tel }, vehicleId, vehicleLabel, immat, type, pickup: { lieu, date }, dropoff: { lieu, date }, status, pricePerDay, days, total (number), options: { kmIllimites }, documents: [], notes? |
| 17 | GET | `/admin/reservations/:id` | 200, same shape |
| 18 | PATCH | `/admin/reservations/:id` | Body partial (vehicleLabel, pickup, dropoff, status, notes) → 200 |
| 19 | POST | `/admin/reservations/:id/cancel` | Body `{ "reason": "..." }` → 200, status "Annulée" |

---

## 8. Admin — Documents (KYC)

| # | Method | URL | Check |
|---|--------|-----|--------|
| 20 | GET | `/admin/documents` | Paginated; each item: id, client, email, phone, type, file, fileSize, status (Missing|Pending|Received|Verified|Rejected|Expired), updated, source, agency, comment, rejectionReason, history |
| 21 | POST | `/admin/documents` | Body (client, email, type, source, agency, status?) → 201 |
| 22 | PATCH | `/admin/documents/:id` | Partial → 200 |
| 23 | POST | `/admin/documents/:id/verify` | 200, status "Verified", history entry |
| 24 | POST | `/admin/documents/:id/reject` | Body `{ "reason": "..." }` → 200, status "Rejected" |

---

## 9. Admin — Pricing, Vouchers, Users

| # | Method | URL | Check |
|---|--------|-----|--------|
| 25 | GET | `/admin/pricing` | Paginated; each: id, vehicleId, vehicleLabel, immat, type, agence, prixJour, prixLongSejour, caution, status (Actif|Inactif), dateEffet (ISO) |
| 26 | POST | `/admin/pricing` | 201; PATCH :id, PATCH :id/archive → 200 |
| 27 | GET | `/admin/vouchers` | Paginated; each: code, type (AMOUNT|PERCENT), value, validFrom, validTo, status (ACTIVE|INACTIVE), channels[], etc. |
| 28 | PATCH | `/admin/vouchers/:id/status` | Body `{ "status": "ACTIVE" }` or `"INACTIVE"` → 200 |
| 29 | GET | `/admin/users` | Paginated; each: id, role, firstName, lastName, email, phone, loyalty, status (Actif|Suspendu), lastLogin, createdAt (ISO) |
| 30 | GET | `/admin/users/:id` | 200, user + optional reservations[] |
| 31 | PATCH | `/admin/users/:id/status` | Body `{ "status": "Suspendu" }` → 200; login with that user → 401 "Compte suspendu" (if implemented) |

---

## 10. Admin — Dashboard, Reports, Settings

| # | Method | URL | Check |
|---|--------|-----|--------|
| 32 | GET | `/admin/dashboard/stats` | 200, body: reservations, reservationsDelta, revenue, revenueDelta, occupancyRate, cancellations, cancellationRate, inMaintenance, avgTicket |
| 33 | GET | `/admin/dashboard/reservations` | 200, paginated `{ data, page, limit, total }` |
| 34 | GET | `/admin/reports/export?type=reservations` | 200, CSV attachment (or CSV body) |
| 35 | GET | `/admin/settings/profile` | 200, firstName, lastName, email, phone, role, photo?, lastLogin? |
| 36 | PATCH | `/admin/settings/profile` | 200 |
| 37 | POST | `/admin/settings/password` | Body `{ "currentPassword", "newPassword" }` → 200 |
| 38 | GET | `/admin/settings/login-history` | 200, `{ "data": [ { date, browser, ip, status } ] }` |

---

## 11. Upload (multipart/form-data, field `file`)

| # | Method | URL | Check |
|---|--------|-----|--------|
| 39 | POST | `/upload/vehicle-image` | 200, body `{ "url": "..." }` only (PRD 2.4) |
| 40 | POST | `/upload/document` | 200, body `{ "url", "fileName", "fileSize" }` (fileSize string e.g. "2.3 MB") |

---

## 12. Client — Me (CLIENT token only)

Use a token from **register** (role CLIENT). Admin token must get 403 on /me.

| # | Method | URL | Check |
|---|--------|-----|--------|
| 41 | GET | `/me/profile` | 200, firstName, lastName, email, phone, address, dateOfBirth, loyalty, memberSince, loyaltyPoints |
| 42 | PATCH | `/me/profile` | Partial → 200 |
| 43 | GET | `/me/reservations` | 200, `{ "data": [ { id, vehicle, dates, pickup, dropoff, status (Confirmée|En attente|Annulée|Terminée), total (string with " €") } ] }` |
| 44 | GET | `/me/documents` | 200, `{ driverLicense: { status, fileName?, uploadDate? }, idCard: {...}, proofOfAddress: {...} }`, status lowercase (missing|pending|verified) |
| 45 | PATCH | `/me/documents/driverLicense` | Body `{ "status", "fileName?", "uploadDate?" }` → 200, full documents object |
| 46 | GET | `/me/history` | 200, `{ "data": [ { id, type, description, date } ] }`, types: reservation | login | profile_update | document_upload |

---

## 13. Public (no auth)

| # | Method | URL | Check |
|---|--------|-----|--------|
| 47 | GET | `/vehicles` | 200, paginated list (same vehicle shape as admin) |
| 48 | GET | `/vehicles/:id` | 200, single vehicle |
| 49 | GET | `/agencies` | 200, `{ "data": [ ... ] }` |

---

## 14. Errors and validation

| # | Check |
|---|--------|
| 50 | Invalid JSON or unknown body field → 400, body `{ "error": "VALIDATION_ERROR", "message": "Validation failed", "details": [ { "field", "message" } ] }` |
| 51 | Missing or invalid Bearer → 401 |
| 52 | Valid token but CLIENT on /admin/* → 403 |
| 53 | Valid token but ADMIN on /me/* → 403 |
| 54 | GET /admin/vehicles/invalid-uuid → 404, body `{ "error": "NOT_FOUND", "message": "..." }` |

---

## 15. Enums (spot check)

- [ ] Vehicle `statut`: only `Disponible`, `Réservé`, `Loué`, `Prolongée`, `Maintenance`
- [ ] Agency `type`: only `Aéroport`, `Centre-ville`, `Partenaire`; `status`: `Active`, `Fermée temporairement`
- [ ] KycDocument `status`: `Missing`, `Pending`, `Received`, `Verified`, `Rejected`, `Expired`; `source`: `Client`, `Admin`, `Agence`
- [ ] Voucher `type`: `AMOUNT`, `PERCENT`; `status`: `ACTIVE`, `INACTIVE`
- [ ] User `status`: `Actif`, `Suspendu`; `role`: `CLIENT`, `ADMIN`

---

**When all items pass**, the backend is ready for frontend connection per PRD Section 6 (integration rollout plan).

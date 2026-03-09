# Backend routes summary (PRD contract)

Reference: `docs/PRD-Backend-Implementation.md`. All response shapes and enums must match the PRD.

---

## Implemented routes

### Auth
| Method | Path | Auth | Notes |
|--------|------|------|------|
| POST | `/auth/login` | No | Returns success, role, token, user |
| POST | `/auth/register` | No | CLIENT; phone optional |
| GET | `/auth/me` | Bearer | User + optional profile |
| POST | `/auth/logout` | Bearer | 200 |

### Admin (Bearer + AdminGuard)
| Method | Path | Paginated | Notes |
|--------|------|-----------|--------|
| GET | `/admin/agencies` | No `{ data }` | PRD: non-paginated |
| GET | `/admin/agencies/:id` | — | |
| POST | `/admin/agencies` | — | CreateAgencyDto |
| PATCH | `/admin/agencies/:id` | — | UpdateAgencyDto |
| GET | `/admin/vehicles` | Yes | Filters, search, sort |
| GET | `/admin/vehicles/:id` | — | |
| POST | `/admin/vehicles` | — | CreateVehicleDto |
| PATCH | `/admin/vehicles/:id` | — | UpdateVehicleDto |
| PATCH | `/admin/vehicles/:id/maintenance` | — | Body: { inMaintenance } |
| GET | `/admin/reservations` | Yes | Filters, search, sort |
| GET | `/admin/reservations/:id` | — | |
| PATCH | `/admin/reservations/:id` | — | |
| POST | `/admin/reservations/:id/cancel` | — | Body: { reason? } |
| GET | `/admin/documents` | Yes | KYC list |
| GET | `/admin/documents/:id` | — | |
| POST | `/admin/documents` | — | |
| PATCH | `/admin/documents/:id` | — | |
| POST | `/admin/documents/:id/verify` | — | |
| POST | `/admin/documents/:id/reject` | — | Body: { reason } |
| GET | `/admin/pricing` | Yes | |
| GET | `/admin/pricing/:id` | — | |
| POST | `/admin/pricing` | — | |
| PATCH | `/admin/pricing/:id` | — | |
| PATCH | `/admin/pricing/:id/archive` | — | |
| GET | `/admin/vouchers` | Yes | |
| GET | `/admin/vouchers/:id` | — | |
| POST | `/admin/vouchers` | — | |
| PATCH | `/admin/vouchers/:id` | — | |
| PATCH | `/admin/vouchers/:id/status` | — | Body: { status } |
| GET | `/admin/users` | Yes | |
| GET | `/admin/users/:id` | — | With reservations[] |
| POST | `/admin/users` | — | Returns tempPassword once |
| PATCH | `/admin/users/:id` | — | |
| PATCH | `/admin/users/:id/status` | — | Body: { status } |
| GET | `/admin/dashboard/stats` | — | KPIs object |
| GET | `/admin/dashboard/reservations` | Yes | page, limit |
| GET | `/admin/reports/export` | — | Query type=reservations\|vehicles\|users → CSV |
| GET | `/admin/settings/profile` | — | |
| PATCH | `/admin/settings/profile` | — | |
| POST | `/admin/settings/password` | — | currentPassword, newPassword |
| GET | `/admin/settings/login-history` | — | { data: [ { date, browser, ip, status } ] } |

### Upload (Bearer + Admin)
| Method | Path | Notes |
|--------|------|------|
| POST | `/upload/vehicle-image` | multipart file; max 5 MB; response { url } |
| POST | `/upload/document` | multipart file; max 10 MB; response { url, fileName, fileSize } |

### Client — Me (Bearer + ClientGuard)
| Method | Path | Notes |
|--------|------|------|
| GET | `/me/profile` | UserProfile shape |
| PATCH | `/me/profile` | Partial |
| GET | `/me/reservations` | { data } client format; total as "X €" |
| GET | `/me/documents` | driverLicense, idCard, proofOfAddress; status lowercase |
| PATCH | `/me/documents/:type` | type = driverLicense | idCard | proofOfAddress |
| GET | `/me/history` | { data } HistoryItem[] |

### Public (no auth)
| Method | Path | Notes |
|--------|------|------|
| GET | `/vehicles` | Paginated; same shape as admin list |
| GET | `/vehicles/:id` | Single vehicle |
| GET | `/agencies` | { data } list |

---

## Missing or optional (not required for Phase 1 frontend)

- **POST /admin/reservations** — PRD does not define admin *creating* a reservation; frontend may only edit/cancel. Can be added later if needed.
- **Refresh token** — PRD says optional; not implemented.
- **Dashboard query params** — PRD mentions view, month, year, agency for stats/reservations; currently stats and dashboard reservations ignore them. Can be added for filtering.
- **Reservation filters** — GET /admin/reservations accepts pagination; filters (dateFrom, dateTo, pickupCity, agency, vehicleType, registration, client, status) are in PRD but not fully wired in service (where clause). Same for documents, pricing, vouchers list filters: params exist, implementation can be extended.

---

## List endpoints — strict response shape

All paginated lists must return **exactly**:

```json
{ "data": [ ... ], "page": 1, "limit": 15, "total": N }
```

Non-paginated lists (admin agencies, public agencies, me/reservations, me/history, settings login-history) return `{ "data": [ ... ] }` without page/limit/total (or just the object for login-history per PRD example).

---

## Swagger

- URL: `http://localhost:4001/api-docs`
- Bearer token: use the `token` from POST `/auth/login` in the Authorize dialog.

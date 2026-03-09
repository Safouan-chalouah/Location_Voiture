# Backend Implementation PRD (Strict API Contract)
## Sokes Car — Location de véhicules

**Version:** 1.1  
**Date:** 2025-03-06  
**Purpose:** Strict frontend-compatible technical contract. Backend must implement exactly as specified. **Frontend must NOT be modified.** No alternative naming or shapes.

**Reference:** `docs/PRD-Frontend-Backend-Contract.md` (product context).

**Hardening (v1.1):** Section 0 (enums: stored value = display label = allowed values); Section 0.1 (date/money formats); Section 1.12 (relations: reservation↔vehicle, reservation↔agencies, user↔kyc, pricing scope, voucher targeting); Section 2.2.1 (frontend compatibility constraints); list endpoints (filters, search, sort, pagination); DB model vs response DTO vs create/update payload (Section 2 intro); Section 6 (integration rollout plan).

---

## 0. Enums (stored value = API value = frontend value)

All enums are stored and returned **exactly** as below. The frontend uses these values for filters, badges, and display; do not use different codes or labels.

| Enum domain | Stored / API value | Frontend display label | Allowed values (exact) |
|-------------|--------------------|------------------------|------------------------|
| **User.role** | Same | Same | `CLIENT`, `ADMIN` |
| **User.status** | Same | Same | `Actif`, `Suspendu` |
| **User.loyalty** (AdminUser) | Same | Same | `Standard`, `Silver`, `Gold`, `Platinum` |
| **UserProfile.loyalty** (client) | Same | Same | `Standard`, `Silver`, `Gold` |
| **Agency.type** | Same | Same | `Aéroport`, `Centre-ville`, `Partenaire` |
| **Agency.status** | Same | Same | `Active`, `Fermée temporairement` |
| **Vehicle.statut** | Same | Same | `Disponible`, `Réservé`, `Loué`, `Prolongée`, `Maintenance` |
| **Vehicle.previousStatus** | Same | Same | `Disponible`, `Réservé`, `Loué`, `Prolongée` (no Maintenance) |
| **Reservation.status** (admin) | Same | Same | `Réservé`, `Loué`, `Prolongée`, `En retard`, `Retour`, `Annulée` |
| **Reservation.status** (client) | Same | Same | `Confirmée`, `En attente`, `Annulée`, `Terminée` |
| **KycDocument.type** | Same | Same | `Pièce d'identité`, `Permis de conduire`, `Justificatif de domicile`, `Autre` |
| **KycDocument.status** | Same | Same | `Missing`, `Pending`, `Received`, `Verified`, `Rejected`, `Expired` |
| **KycDocument.source** | Same | Same | `Client`, `Admin`, `Agence` |
| **Pricing.status** | Same | Same | `Actif`, `Inactif` |
| **Voucher.type** | Same | Same | `AMOUNT`, `PERCENT` |
| **Voucher.status** | Same | Same | `ACTIVE`, `INACTIVE` |
| **Voucher.channels** (each) | Same | Same | `Web`, `WhatsApp`, `Sur place` |
| **UserDocument.status** (client /me/documents) | Same | Same | `missing`, `pending`, `verified` (lowercase) |
| **HistoryItem.type** | Same | Same | `reservation`, `login`, `profile_update`, `document_upload` |
| **LoginHistory.status** | Same | Same | `Réussie`, `Échouée` |

**Note:** Frontend `status-dictionary.ts` and `kyc-status-dictionary.ts` use the **exact** enum value as key (e.g. `getStatusBadge("Loué")`, `getKycBadge("Verified")`). Returning a different string will break badges.

---

## 0.1 Date and money formats

| Concept | Rule | Example |
|--------|------|--------|
| **Dates (API)** | ISO 8601 full format | `2025-02-01T10:00:00.000Z` |
| **Dates (pickup/dropoff in reservation)** | ISO 8601 string (frontend uses `new Date(...)` and `.toLocaleString("fr-FR")`) | `2025-02-01T10:00:00.000Z` |
| **KycDocument.updated** | Date-only or ISO; frontend displays with `toLocaleDateString("fr-FR")` | `2025-01-15` or `2025-01-15T00:00:00.000Z` |
| **User.lastLogin, createdAt** | ISO 8601 | `2025-01-27T10:30:00.000Z` |
| **Amount storage (DB)** | Number in **EUR**, no currency symbol | `180`, `65.5` |
| **Amount in API (admin)** | Number (frontend displays with `.toLocaleString("fr-FR")` + " €") | `180`, `297.62` |
| **Client reservation total** | **String** with currency (frontend expects `total: string` e.g. "164,90 €") | `"164,90 €"` |
| **Currency** | EUR only; no currency code in admin API response (frontend appends " €") | — |

---

## 1. Data models (database schema)

**Purpose:** Internal storage only. **API response and request shapes** are defined in Section 2 (response DTO, create/update payload DTO). Map DB rows to response DTO when returning data.

All IDs are **UUID** (string). **Database** may use snake_case columns; **API** uses **camelCase** only. Dates stored as ISO 8601 or date-only where specified.

---

### 1.1 User (single table for clients and admins)

| Field         | Type     | Constraints        | Notes |
|---------------|----------|--------------------|-------|
| id            | UUID     | PK                 |       |
| firstName     | string   | required           |       |
| lastName      | string   | required           |       |
| email         | string   | unique, required   |       |
| phone         | string   | optional           |       |
| passwordHash  | string   | required           | bcrypt |
| role          | enum     | required           | `CLIENT` \| `ADMIN` |
| loyalty       | enum     | optional           | `Standard` \| `Silver` \| `Gold` \| `Platinum` (frontend AdminUser) |
| status        | enum     | required           | `Actif` \| `Suspendu` |
| lastLogin     | datetime | optional           | ISO string |
| createdAt     | datetime | required           | ISO string |
| updatedAt     | datetime | required           | ISO string |

**Indexes:** `email` (unique), `role`, `status`, `createdAt`.

---

### 1.2 UserProfile (extended profile for clients; optional for ADMIN)

| Field        | Type   | Constraints  | Notes |
|--------------|--------|--------------|-------|
| id           | UUID   | PK           |       |
| userId       | UUID   | FK User, unique |      |
| address      | string | optional     |       |
| dateOfBirth  | string | optional     |       |
| loyalty      | enum   | optional     | `Standard` \| `Silver` \| `Gold` (frontend UserProfile) |
| memberSince  | string | optional     | e.g. "Janvier 2024" |
| loyaltyPoints| number | optional     | default 0 |
| createdAt    | datetime | required   |       |
| updatedAt    | datetime | required   |       |

**Indexes:** `userId` (unique).

**Relation:** User 1 — 1 UserProfile.

---

### 1.3 Agency

| Field   | Type   | Constraints | Notes |
|---------|--------|-------------|-------|
| id      | UUID   | PK          |       |
| name    | string | required    |       |
| address | string | required    |       |
| city    | string | required    |       |
| type    | enum   | required    | `Aéroport` \| `Centre-ville` \| `Partenaire` |
| hours   | string | required    | e.g. "Lun-Dim: 06:00 - 23:00" |
| phone   | string | optional    |       |
| email   | string | optional    |       |
| mapsLink| string | optional    |       |
| status  | enum   | required    | `Active` \| `Fermée temporairement` |
| services| string[] | optional  | e.g. ["24/7", "Livraison"] |
| createdAt | datetime | required |  |
| updatedAt | datetime | required |  |

**Indexes:** `city`, `status`, `type`.

---

### 1.4 Vehicle

| Field       | Type    | Constraints | Notes |
|-------------|---------|-------------|-------|
| id          | UUID    | PK          |       |
| marque      | string  | required    |       |
| modele      | string  | required    |       |
| annee       | number  | required    |       |
| anneeArret  | number  | optional    |       |
| immat       | string  | required    | unique recommended |
| type        | string  | required    | e.g. Mini, Citadine, Berline, SUV, Premium |
| statut      | enum    | required    | `Disponible` \| `Réservé` \| `Loué` \| `Prolongée` \| `Maintenance` |
| km          | number  | required    | default 0 |
| prixJour    | number  | required    |       |
| agence      | string  | required    | agency name or agencyId (frontend uses string) |
| agencyId    | UUID    | optional FK  | if normalized |
| image       | string  | optional    | URL after upload |
| description | string  | optional    |       |
| previousStatus | enum  | optional    | `Disponible` \| `Réservé` \| `Loué` \| `Prolongée` (for maintenance restore) |
| createdAt   | datetime | required   |       |
| updatedAt   | datetime | required   |       |

**Indexes:** `immat`, `statut`, `agence` (or agencyId), `type`, `annee`.

**Relation:** Agency 1 — N Vehicle (via agence/agencyId).

---

### 1.5 Reservation

| Field       | Type    | Constraints | Notes |
|-------------|---------|-------------|-------|
| id          | UUID    | PK          |       |
| userId      | UUID    | FK User     | client |
| vehicleId   | UUID    | FK Vehicle  |       |
| vehicleLabel| string  | required    | denormalized e.g. "Dacia Duster 2023" |
| immat       | string  | required    | vehicle registration |
| type        | string  | required    | vehicle type |
| status      | enum    | required    | see ReservationStatus |
| pricePerDay | number  | required    |       |
| days        | number  | required    |       |
| total       | number  | required    |       |
| pickupLieu  | string  | required    |       |
| pickupDate  | datetime| required    | ISO   |
| dropoffLieu | string  | required    |       |
| dropoffDate | datetime| required    | ISO   |
| kmIllimites | boolean | optional    | default false |
| notes       | string  | optional    |       |
| createdAt   | datetime| required    |       |
| updatedAt   | datetime| required    |       |

**Indexes:** `userId`, `vehicleId`, `status`, `pickupDate`, `dropoffDate`, `createdAt`.

**Relations:** User N — 1 Reservation; Vehicle 1 — N Reservation.

**Client sub-object in response:** Backend must return `client: { prenom, nom, email, tel }` (from User).  
**documents in response:** Array `{ name, url }[]` (from user documents or reservation-linked docs).  
**options in response:** `{ kmIllimites?: boolean }`.

---

### 1.6 ReservationStatus (enum only; no separate table)

Values (exactly as frontend):  
`Réservé` | `Loué` | `Prolongée` | `En retard` | `Retour` | `Annulée`

---

### 1.7 KycDocument (KYC / admin Documents)

| Field           | Type     | Constraints | Notes |
|-----------------|----------|-------------|-------|
| id              | UUID     | PK          |       |
| userId          | UUID     | FK User optional |    |
| client          | string   | required    | display name "Prénom Nom" |
| email           | string   | required    |       |
| phone           | string   | optional    |       |
| type            | enum     | required    | `Pièce d'identité` \| `Permis de conduire` \| `Justificatif de domicile` \| `Autre` |
| file            | string   | optional    | filename or URL (required when status not Missing) |
| fileSize        | string   | optional    | e.g. "2.3 MB" |
| status          | enum     | required    | `Missing` \| `Pending` \| `Received` \| `Verified` \| `Rejected` \| `Expired` |
| source          | enum     | required    | `Client` \| `Admin` \| `Agence` |
| agency          | string   | required    |       |
| comment         | string   | optional    |       |
| rejectionReason | string   | optional    | required when status = Rejected |
| updated         | string   | required    | date ISO or date-only |
| createdAt       | datetime | required    |       |

**Indexes:** `userId`, `email`, `status`, `type`, `source`, `agency`.

**History:** Store as JSON array or separate table: `{ action: string, date: string, user: string }[]`.

**Relation:** User 1 — N KycDocument.

---

### 1.8 Pricing (vehicle-level)

| Field         | Type     | Constraints | Notes |
|---------------|----------|-------------|-------|
| id            | UUID     | PK          |       |
| vehicleId     | UUID     | FK Vehicle  |       |
| vehicleLabel  | string   | required    | denormalized |
| immat         | string   | required    |       |
| type          | string   | required    |       |
| agence        | string   | required    |       |
| prixJour      | number   | required    |       |
| prixLongSejour| number   | optional    | ≥ 30 days |
| caution       | number   | optional    |       |
| status        | enum     | required    | `Actif` \| `Inactif` |
| dateEffet     | datetime | required    | ISO   |
| createdAt     | datetime | required    |       |
| updatedAt     | datetime | required    |       |

**Indexes:** `vehicleId`, `agence`, `status`, `dateEffet`.

**Relation:** Vehicle 1 — N Pricing.

---

### 1.9 Voucher

| Field           | Type     | Constraints | Notes |
|-----------------|----------|-------------|-------|
| id              | UUID     | PK          |       |
| code            | string   | unique, required | no spaces |
| type            | enum     | required    | `AMOUNT` \| `PERCENT` |
| value           | number   | required    | percent ≤ 100 if PERCENT |
| validFrom       | datetime | required    | ISO   |
| validTo         | datetime | required    | ISO   |
| status          | enum     | required    | `ACTIVE` \| `INACTIVE` |
| globalQuota     | number   | required    |       |
| quotaPerAccount | number   | required    |       |
| usedCount       | number   | required    | default 0 |
| cumulative      | boolean  | required    | default false |
| firstTimeOnly   | boolean  | required    | default false |
| agencies        | string[] | optional    |       |
| vehicleTypes    | string[] | optional    |       |
| registrations   | string[] | optional    |       |
| channels        | enum[]   | optional    | `Web` \| `WhatsApp` \| `Sur place` |
| minAmount       | number   | optional    | EUR   |
| label           | string   | required    |       |
| conditions      | string   | optional    |       |
| createdAt       | datetime | required    |       |
| updatedAt       | datetime | required    |       |

**Indexes:** `code` (unique), `status`, `validFrom`, `validTo`.

---

### 1.10 Reports (no dedicated table)

Reports are **aggregations** from Reservations, Vehicles, Users (counts, revenue, etc.). No schema; use existing tables and computed queries.

---

### 1.11 AuditLog / LoginHistory (optional)

| Field     | Type     | Constraints | Notes |
|-----------|----------|-------------|-------|
| id        | UUID     | PK          |       |
| userId    | UUID     | FK User     |       |
| action    | string   | required    | e.g. "login", "password_change" |
| ip        | string   | optional    |       |
| userAgent | string   | optional    |       |
| status    | string   | optional    | "Réussie" \| "Échouée" |
| createdAt | datetime | required    |       |

**Indexes:** `userId`, `createdAt`.

---

## 1.12 Relations (clarified)

| Relation | Cardinality | Description |
|----------|-------------|-------------|
| **Reservation ↔ Vehicle** | N — 1 | Each reservation has one `vehicleId`; each vehicle can have many reservations. API response must include `vehicleId`, `vehicleLabel`, `immat`, `type` (denormalized from vehicle for display). |
| **Reservation ↔ Agencies** | N — 1 (pickup/dropoff) | Reservation has `pickup.lieu` and `dropoff.lieu` (strings). Frontend uses these as **agency/location names** (e.g. "Fès", "Rabat"). Backend can store agency ID or name; API must return **string** `lieu` so filters (pickupCity, agency) work. Optionally link reservation to an Agency entity by storing agency id/name for pickup and dropoff. |
| **User ↔ KycDocument** | 1 — N | One user (client) can have multiple KYC documents (e.g. one per type). KycDocument can have `userId` in DB; API response uses `client` (display name), `email`, `phone` for table display. Frontend does not require `userId` in list response. |
| **Pricing scope** | Vehicle × Agence | Pricing is **per vehicle** and **per agence** (string). One vehicle can have multiple pricing rows (one per agence). Frontend lists by vehicle and filters by `agence`, `type`, `status`. |
| **Voucher targeting** | Optional | Voucher can target: `agencies` (string[]), `vehicleTypes` (string[]), `channels` (Web | WhatsApp | Sur place), `minAmount` (number). When applying to a reservation, backend checks these; frontend only displays them. No FK: store as arrays/values on Voucher. |

---

## 2. API contract (exact request/response)

For each endpoint:
- **Request body** = exact JSON example below (create/update payload DTO).
- **Response body** = exact JSON example below (response DTO). Frontend expects these keys and types; do not add or remove fields used by the UI.
- **Database model** = internal storage (Section 1); can use snake_case, extra columns, FKs. Map to/from response DTO when reading/writing API.
- **Create payload DTO** = request body for POST (required fields marked).
- **Update payload DTO** = request body for PATCH (all fields optional; partial update).

Base URL: `{API_BASE}` (e.g. `http://localhost:4001`).  
All request/response bodies are **JSON**.  
Auth header for protected routes: `Authorization: Bearer <token>`.

---

### 2.1 Pagination standard (global)

**Query params for list endpoints:** `page` (default 1), `limit` (default 15).

**Response format for paginated lists:**

```json
{
  "data": [ ],
  "page": 1,
  "limit": 15,
  "total": 200
}
```

The frontend uses `limit = 15` and computes pages from `total`. Non-paginated list endpoints (e.g. agencies list for dropdowns) may return `{ "data": [ ] }` without page/limit/total.

---

### 2.2 Error format (global)

**HTTP status:** 4xx/5xx as appropriate.

**Body:**

```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable message"
}
```

**Error codes (examples):**  
`INVALID_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT` (e.g. duplicate email), `VALIDATION_ERROR`, `INTERNAL_ERROR`.

For validation errors, optional detail:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Validation failed",
  "details": [ { "field": "email", "message": "Invalid format" } ]
}
```

---

## 2.2.1 Frontend compatibility constraints

The following are **mandatory** so the existing frontend works without change.

1. **Field names**
   - Use **camelCase** in all JSON (e.g. `vehicleId`, `pricePerDay`, `firstName`). The frontend uses these exact names (admin-data, auth, kyc-data).
   - Admin reservation **client** object: `prenom`, `nom`, `email`, `tel` (not firstName/lastName).
   - Reservation **pickup** / **dropoff**: objects with `lieu` (string) and `date` (ISO string).
   - Vehicle: `statut` (not status), `marque`, `modele`, `annee`, `anneeArret`, `immat`, `prixJour`, `agence`, `previousStatus`.
   - Pricing: `prixJour`, `prixLongSejour`, `caution`, `dateEffet`, `vehicleLabel`, `agence`.
   - KycDocument: `client` (full display name string), `updated` (string), `history` array with `action`, `date`, `user`.

2. **Enum values**
   - Return only the **exact** values listed in Section 0. The frontend uses them as keys in STATUS_DICT and KYC_STATUS (badges) and in filter dropdowns. Do not use UPPER_SNAKE for French labels (e.g. use `Loué` not `LOUE`).

3. **Object shapes**
   - **Admin reservation:** Must include `client: { prenom, nom, email, tel }`, `pickup: { lieu, date }`, `dropoff: { lieu, date }`, `options: { kmIllimites?: boolean }`, `documents: { name, url }[]`.
   - **Client reservation (GET /me/reservations):** Must include `id`, `vehicle` (string), `dates` (string, e.g. "24/10/2025 → 28/10/2025"), `pickup`, `dropoff` (strings for place), `status`, `total` (string with " €").
   - **UserDocuments (GET /me/documents):** Object with keys `driverLicense`, `idCard`, `proofOfAddress`; each value is `{ status, fileName?, uploadDate? }` with status lowercase.
   - **Paginated list:** Always `{ data: T[], page, limit, total }` when the frontend calls a list endpoint (admin tables use this).

4. **LocalStorage / mock replacement**
   - The frontend currently reads from `adminData.getReservations()`, `adminData.getVehicles()`, etc. (and auth from `auth.login()`). When switching to API, the backend response for each of these must match the **shape** of the mock data (same keys and value types). Do not rename or restructure.

---

### 2.3 Authentication (JWT)

#### POST /auth/login  
**Auth required:** No  

**Request:**

```json
{
  "email": "admin@sokescar.com",
  "password": "admin1234"
}
```

**Response 200:**

```json
{
  "success": true,
  "role": "ADMIN",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "firstName": "Admin",
    "lastName": "Sokes Car",
    "email": "admin@sokescar.com",
    "role": "ADMIN"
  }
}
```

If credentials are valid but role is CLIENT, frontend expects success + role so it can show "Accès refusé" and logout. So return 200 with `"role": "CLIENT"` and frontend will handle. Alternatively return 403 with message "Accès refusé. Vous n'avez pas les droits administrateur." for admin-only flows; the current frontend checks role client-side after 200.

**Response 401:** `{ "error": "UNAUTHORIZED", "message": "Email ou mot de passe incorrect." }`

---

#### POST /auth/register  
**Auth required:** No  

**Request:**

```json
{
  "firstName": "Jean",
  "lastName": "Dupont",
  "email": "jean@example.com",
  "phone": "+33 6 12 34 56 78",
  "password": "secret123"
}
```

**Response 200:**

```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid",
    "firstName": "Jean",
    "lastName": "Dupont",
    "email": "jean@example.com",
    "phone": "+33 6 12 34 56 78",
    "role": "CLIENT"
  }
}
```

**Response 400:** `{ "success": false, "error": "Cet email est déjà utilisé." }` or validation errors.

---

#### GET /auth/me  
**Auth required:** Yes (Bearer token)  

**Response 200:**

```json
{
  "user": {
    "id": "uuid",
    "firstName": "Admin",
    "lastName": "Sokes Car",
    "email": "admin@sokescar.com",
    "phone": "+212 6 60 97 19 03",
    "role": "ADMIN"
  }
}
```

For CLIENT, include profile if stored: e.g. `"profile": { "firstName", "lastName", "email", "phone", "address", "dateOfBirth", "loyalty", "memberSince", "loyaltyPoints" }`.

---

#### POST /auth/logout  
**Auth required:** Yes (optional; frontend may only clear local storage)  

**Response 200:** `{}` or 204 No Content.

---

### 2.4 File upload

#### POST /upload/vehicle-image  
**Auth required:** Yes (ADMIN)  
**Content-Type:** `multipart/form-data`. Field name: `file`.  
**Constraints:** image/*, max **5 MB**.

**Response 200:**

```json
{
  "url": "https://api.example.com/uploads/vehicles/abc123.jpg"
}
```

Frontend stores this URL in Vehicle `image`.

---

#### POST /upload/document  
**Auth required:** Yes (ADMIN)  
**Content-Type:** `multipart/form-data`. Field name: `file`.  
**Constraints:** PDF, JPG, JPEG, PNG; max **10 MB**.

**Response 200:**

```json
{
  "url": "https://api.example.com/uploads/documents/xyz789.pdf",
  "fileName": "permis.pdf",
  "fileSize": "2.3 MB"
}
```

Use when creating/updating a KYC document (link URL to KycDocument and set file/fileSize).

---

### 2.5 Admin — Dashboard

#### GET /admin/dashboard/stats  
**Auth required:** Yes (ADMIN)  
**Query:** `view` (month | year), `month` (0–11), `year`, `agency` (id or name; "all" = all).

**Response 200:** Frontend computes KPIs from reservation/vehicle lists. So either return aggregated stats, e.g.:

```json
{
  "reservations": 42,
  "reservationsDelta": 5.2,
  "revenue": 12500,
  "revenueDelta": -2.1,
  "occupancyRate": 78.5,
  "cancellations": 3,
  "cancellationRate": 7.1,
  "inMaintenance": 2,
  "avgTicket": 297.62
}
```

Or return raw data and let frontend compute (current frontend uses local data). Prefer aggregated response so one call suffices.

---

#### GET /admin/dashboard/reservations  
**Auth required:** Yes (ADMIN)  
**Query:** same as dashboard filters: `view`, `month`, `year`, `agency`, plus `page`, `limit`.  
**Response 200:** Paginated list of reservations (see Admin Reservation response shape below). Used for charts and “Réservations récentes” (e.g. limit 8 for recent). **Filters:** view, month, year, agency. **Pagination:** page, limit.

---

### 2.6 Admin — Reservations

#### GET /admin/reservations  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | Frontend uses 15 per page. |
| **Filters** | `dateFrom` (date ISO or YYYY-MM-DD), `dateTo`, `pickupCity` (string), `agency` (string), `vehicleType` (string), `registration` (string, immat), `client` (string, name search), `status` (repeatable: Réservé, Loué, Prolongée, En retard, Retour, Annulée) | Filter by reservation attributes. |
| **Search** | `search` (optional string) | Search in client name, vehicleLabel, immat, pickup.lieu, dropoff.lieu, status. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=pickup.date; default: newest first. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "client": { "prenom": "Yassine", "nom": "El Amrani", "email": "y@example.com", "tel": "+212 6 12 34 56 78" },
      "vehicleId": "uuid",
      "vehicleLabel": "Dacia Duster 2023",
      "immat": "A-12345",
      "type": "SUV",
      "pickup": { "lieu": "Fès", "date": "2025-02-01T10:00:00.000Z" },
      "dropoff": { "lieu": "Fès", "date": "2025-02-05T10:00:00.000Z" },
      "status": "Loué",
      "pricePerDay": 45,
      "days": 4,
      "total": 180,
      "options": { "kmIllimites": false },
      "documents": [ { "name": "permis.pdf", "url": "https://..." } ],
      "notes": null
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 100
}
```

---

#### GET /admin/reservations/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single object, same shape as one element in `data` above.

---

#### PATCH /admin/reservations/:id  
**Auth required:** Yes (ADMIN)  
**Request body (all optional):**

```json
{
  "vehicleLabel": "Dacia Duster 2023",
  "pickup": { "lieu": "Fès", "date": "2025-02-01T10:00:00.000Z" },
  "dropoff": { "lieu": "Rabat", "date": "2025-02-05T10:00:00.000Z" },
  "status": "Loué",
  "notes": "Note interne"
}
```

**Validation:** dropoff.date > pickup.date.  
**Response 200:** Updated reservation (full object).

---

#### POST /admin/reservations/:id/cancel  
**Auth required:** Yes (ADMIN)  
**Request body:**

```json
{
  "reason": "Raison optionnelle"
}
```

**Response 200:** Updated reservation with `status: "Annulée"` and notes updated if reason provided.

---

### 2.7 Admin — Vehicles

#### GET /admin/vehicles  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | — |
| **Filters** | `status` (repeatable: Disponible, Réservé, Loué, Prolongée, Maintenance), `type` (string), `agency` (string), `registration` (string, immat), `yearMin`, `yearMax` (number), `priceMin`, `priceMax` (number) | — |
| **Search** | `search` (optional string) | Search in marque, modele, immat, type, statut. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=marque, sortBy=prixJour. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "marque": "Kia",
      "modele": "Sportage",
      "annee": 2023,
      "anneeArret": 2028,
      "immat": "A-12345",
      "type": "SUV",
      "statut": "Disponible",
      "km": 25000,
      "prixJour": 65,
      "agence": "Fès Aéroport",
      "image": "https://...",
      "description": "Excellent état"
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 50
}
```

---

#### GET /admin/vehicles/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single vehicle (same shape).

---

#### POST /admin/vehicles  
**Auth required:** Yes (ADMIN)  
**Request:**

```json
{
  "marque": "Kia",
  "modele": "Sportage",
  "annee": 2023,
  "anneeArret": 2028,
  "immat": "A-12345",
  "type": "SUV",
  "statut": "Disponible",
  "km": 0,
  "prixJour": 65,
  "agence": "Fès Aéroport",
  "image": "https://...",
  "description": "Excellent état"
}
```

**Response 201:** Created vehicle (full object with `id`).

---

#### PATCH /admin/vehicles/:id  
**Auth required:** Yes (ADMIN)  
**Request:** Same fields as POST (partial allowed).  
**Response 200:** Updated vehicle.

---

#### PATCH /admin/vehicles/:id/maintenance  
**Auth required:** Yes (ADMIN)  
**Request:**

```json
{
  "inMaintenance": true
}
```

If `true`, set `statut` to `Maintenance` and store current status in `previousStatus`. If `false`, restore `statut` from `previousStatus` and clear `previousStatus`.  
**Response 200:** Updated vehicle.

---

### 2.8 Admin — Documents (KYC)

#### GET /admin/documents  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | — |
| **Filters** | `status` (Missing, Pending, Received, Verified, Rejected, Expired), `type` (KycDocument.type), `source` (Client, Admin, Agence), `agency` (string) | — |
| **Search** | `search` (optional string) | Search in client, email, type, file, agency, source. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=updated. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "client": "Jean Dupont",
      "email": "demo@client.com",
      "phone": "+212660971903",
      "type": "Permis de conduire",
      "file": "permis.pdf",
      "fileSize": "2.3 MB",
      "status": "Verified",
      "updated": "2025-01-15",
      "source": "Client",
      "agency": "Fès Aéroport",
      "comment": null,
      "rejectionReason": null,
      "history": [
        { "action": "Document vérifié", "date": "2025-01-15", "user": "Admin" }
      ]
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 20
}
```

---

#### GET /admin/documents/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single document (same shape).

---

#### POST /admin/documents  
**Auth required:** Yes (ADMIN)  
**Request:** After file upload, send document metadata. File can be multipart in same request or reference URL from POST /upload/document.

```json
{
  "client": "Jean Dupont",
  "email": "jean@example.com",
  "phone": "+212 6 12 34 56 78",
  "type": "Permis de conduire",
  "file": "permis.pdf",
  "fileSize": "2.3 MB",
  "source": "Admin",
  "agency": "Fès Aéroport",
  "comment": "Optional",
  "status": "Received"
}
```

**Response 201:** Created document (full object with `id`, `updated`, `history`).

---

#### PATCH /admin/documents/:id  
**Auth required:** Yes (ADMIN)  
**Request (partial):** `status`, `file`, `fileSize`, `comment`, `rejectionReason`, `history` (append entry).  
**Response 200:** Updated document.

---

#### POST /admin/documents/:id/verify  
**Auth required:** Yes (ADMIN)  
**Request:** `{}` or optional note.  
**Response 200:** Document with `status: "Verified"` and history entry added.

---

#### POST /admin/documents/:id/reject  
**Auth required:** Yes (ADMIN)  
**Request:**

```json
{
  "reason": "Document illisible"
}
```

**Response 200:** Document with `status: "Rejected"`, `rejectionReason` set, history entry added.

---

### 2.9 Admin — Agencies

#### GET /admin/agencies  
**Auth required:** Yes (ADMIN)  
**Response 200:** Non-paginated list (frontend shows cards).

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Sokes Car Fès Aéroport",
      "address": "Aéroport Fès-Saïss",
      "city": "Fès Aéroport",
      "type": "Aéroport",
      "hours": "Lun-Dim: 06:00 - 23:00",
      "phone": "+212 5 35 94 00 00",
      "email": "fes.airport@sokescar.ma",
      "mapsLink": "https://maps.google.com/...",
      "status": "Active",
      "services": ["24/7", "Livraison"]
    }
  ]
}
```

---

#### GET /admin/agencies/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single agency.

---

#### POST /admin/agencies  
**Auth required:** Yes (ADMIN)  
**Request:** All agency fields (name, address, city, type, hours, phone, email, mapsLink, status, services).  
**Response 201:** Created agency.

---

#### PATCH /admin/agencies/:id  
**Auth required:** Yes (ADMIN)  
**Request:** Partial agency fields.  
**Response 200:** Updated agency.

---

### 2.10 Admin — Pricing

#### GET /admin/pricing  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | — |
| **Filters** | `agence` (string), `type` (string), `status` (Actif, Inactif), `prixMin`, `prixMax` (number) | — |
| **Search** | `search` (optional string) | Search in vehicleLabel, immat, agence. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=dateEffet. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "vehicleId": "uuid",
      "vehicleLabel": "Kia Sportage",
      "immat": "A-12345",
      "type": "SUV",
      "agence": "Fès Aéroport",
      "prixJour": 65,
      "prixLongSejour": 52,
      "caution": 650,
      "status": "Actif",
      "dateEffet": "2025-01-01T00:00:00.000Z"
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 80
}
```

---

#### GET /admin/pricing/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single pricing object.

---

#### POST /admin/pricing  
**Auth required:** Yes (ADMIN)  
**Request:** vehicleId, agence, prixJour, prixLongSejour?, caution?, status, dateEffet. Backend can fill vehicleLabel, immat, type from Vehicle.  
**Response 201:** Created pricing.

---

#### PATCH /admin/pricing/:id  
**Auth required:** Yes (ADMIN)  
**Request:** Partial (agence, prixJour, prixLongSejour, caution, status, dateEffet).  
**Response 200:** Updated pricing.

---

#### PATCH /admin/pricing/:id/archive  
**Auth required:** Yes (ADMIN)  
**Request:** `{}` or `{ "archived": true }`. Toggle `status` between `Actif` and `Inactif`.  
**Response 200:** Updated pricing.

---

### 2.11 Admin — Vouchers

#### GET /admin/vouchers  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | — |
| **Filters** | `type` (AMOUNT, PERCENT), `status` (ACTIVE, INACTIVE), `cumulative` (true \| false), `agency` (string, match vouchers.agencies), `dateFrom`, `dateTo` (validity range intersection) | — |
| **Search** | `search` (optional string) | Search in code, label. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=validFrom. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "code": "WELCOME20",
      "type": "PERCENT",
      "value": 20,
      "validFrom": "2025-01-01T00:00:00.000Z",
      "validTo": "2026-01-01T23:59:59.000Z",
      "status": "INACTIVE",
      "globalQuota": 100,
      "quotaPerAccount": 1,
      "usedCount": 23,
      "cumulative": false,
      "firstTimeOnly": true,
      "agencies": ["Fès Aéroport"],
      "vehicleTypes": ["Citadine", "SUV"],
      "channels": ["Web", "WhatsApp"],
      "minAmount": 150,
      "label": "-20% première location",
      "conditions": "Hors franchises, non cumulable"
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 10
}
```

---

#### GET /admin/vouchers/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** Single voucher.

---

#### POST /admin/vouchers  
**Auth required:** Yes (ADMIN)  
**Request:** All voucher fields. Code must be unique, no spaces. value ≤ 100 if type PERCENT.  
**Response 201:** Created voucher.

---

#### PATCH /admin/vouchers/:id  
**Auth required:** Yes (ADMIN)  
**Request:** Partial voucher fields.  
**Response 200:** Updated voucher.

---

#### PATCH /admin/vouchers/:id/status  
**Auth required:** Yes (ADMIN)  
**Request:** `{ "status": "ACTIVE" }` or `"INACTIVE"`.  
**Response 200:** Updated voucher.

---

### 2.12 Admin — Users

#### GET /admin/users  
**Auth required:** Yes (ADMIN)  

| Param type | Params | Description |
|------------|--------|-------------|
| **Pagination** | `page` (default 1), `limit` (default 15) | — |
| **Filters** | `role` (CLIENT, ADMIN), `loyalty` (Standard, Silver, Gold, Platinum), `status` (Actif, Suspendu) | — |
| **Search** | `search` (optional string) | Search in firstName, lastName, email, phone. |
| **Sort** | `sortBy` (optional), `sortOrder` (asc \| desc) | e.g. sortBy=createdAt. |

**Response 200 (paginated):**

```json
{
  "data": [
    {
      "id": "uuid",
      "role": "CLIENT",
      "firstName": "Jean",
      "lastName": "Dupont",
      "email": "demo@client.com",
      "phone": "+33 6 12 34 56 78",
      "loyalty": "Silver",
      "status": "Actif",
      "lastLogin": "2025-01-27T10:30:00.000Z",
      "createdAt": "2024-01-15T00:00:00.000Z"
    }
  ],
  "page": 1,
  "limit": 15,
  "total": 50
}
```

---

#### GET /admin/users/:id  
**Auth required:** Yes (ADMIN)  
**Response 200:** User object plus optional `reservations` (last N reservations, same shape as admin reservation list item) for profile drawer.

```json
{
  "id": "uuid",
  "role": "CLIENT",
  "firstName": "Jean",
  "lastName": "Dupont",
  "email": "demo@client.com",
  "phone": "+33 6 12 34 56 78",
  "loyalty": "Silver",
  "status": "Actif",
  "lastLogin": "2025-01-27T10:30:00.000Z",
  "createdAt": "2024-01-15T00:00:00.000Z",
  "reservations": [ ]
}
```

---

#### POST /admin/users  
**Auth required:** Yes (ADMIN)  
**Request:**

```json
{
  "firstName": "Marie",
  "lastName": "Martin",
  "email": "marie@example.com",
  "phone": "+33 6 23 45 67 89",
  "role": "CLIENT",
  "loyalty": "Standard"
}
```

Backend may generate temporary password and return it once in response (frontend displays it for copy).  
**Response 201:** User object; optional `tempPassword` in body (e.g. `"tempPassword": "Generated1!"`).

---

#### PATCH /admin/users/:id  
**Auth required:** Yes (ADMIN)  
**Request:** firstName, lastName, email, phone, role, loyalty (no password).  
**Response 200:** Updated user.

---

#### PATCH /admin/users/:id/status  
**Auth required:** Yes (ADMIN)  
**Request:** `{ "status": "Suspendu" }` or `"Actif"`.  
**Response 200:** Updated user. Backend must enforce suspension (e.g. reject login or token for suspended users).

---

### 2.13 Admin — Reports

#### GET /admin/reports/export  
**Auth required:** Yes (ADMIN)  
**Query:** `type` = reservations | vehicles | documents | users (or as needed).  
**Response:** CSV file (e.g. Content-Disposition attachment) or JSON array. Frontend currently “exports” from list data; backend can return CSV directly.

---

### 2.14 Admin — Settings

#### GET /admin/settings/profile  
**Auth required:** Yes (ADMIN)  
**Response 200:** Current admin user + optional photo, lastLogin.

```json
{
  "firstName": "Admin",
  "lastName": "Sokes Car",
  "email": "admin@sokescar.com",
  "phone": "+212 6 60 97 19 03",
  "role": "ADMIN",
  "photo": "https://...",
  "lastLogin": "2025-10-26T14:30:00.000Z"
}
```

---

#### PATCH /admin/settings/profile  
**Auth required:** Yes (ADMIN)  
**Request:** firstName, lastName, email, phone, photo (URL).  
**Response 200:** Updated profile.

---

#### POST /admin/settings/password  
**Auth required:** Yes (ADMIN)  
**Request:**

```json
{
  "currentPassword": "admin1234",
  "newPassword": "newSecure456"
}
```

**Response 200:** `{}`. Validation: newPassword length ≥ 8.

---

#### GET /admin/settings/login-history  
**Auth required:** Yes (ADMIN)  
**Response 200:** List of login events (e.g. date, browser, ip, status).

```json
{
  "data": [
    { "date": "2025-10-27", "browser": "Chrome - Windows", "ip": "197.64.22.1", "status": "Réussie" }
  ]
}
```

---

### 2.15 Client — Compte (me)

#### GET /me/profile  
**Auth required:** Yes (CLIENT)  
**Response 200:** UserProfile shape expected by frontend.

```json
{
  "firstName": "Jean",
  "lastName": "Dupont",
  "email": "jean@example.com",
  "phone": "+33 6 12 34 56 78",
  "address": "123 Rue de la Paix",
  "dateOfBirth": "1990-05-15",
  "loyalty": "Silver",
  "memberSince": "Janvier 2024",
  "loyaltyPoints": 450
}
```

---

#### PATCH /me/profile  
**Auth required:** Yes (CLIENT)  
**Request:** Partial UserProfile fields.  
**Response 200:** Updated profile.

---

#### GET /me/reservations  
**Auth required:** Yes (CLIENT)  
**Response 200:** List of reservations in **client** format (frontend auth.ts Reservation).

```json
{
  "data": [
    {
      "id": "R-2025-00123",
      "vehicle": "FIAT 500",
      "dates": "24/10/2025 → 28/10/2025",
      "pickup": "Paris CDG",
      "dropoff": "Paris CDG",
      "status": "Confirmée",
      "total": "164,90 €"
    }
  ]
}
```

**Response DTO (client Reservation):** `id`, `vehicle` (string), `dates` (string e.g. "24/10/2025 → 28/10/2025"), `pickup` (string), `dropoff` (string), `status` (Confirmée | En attente | Annulée | Terminée), `total` (string with " €", e.g. "164,90 €"). Backend must format these strings so the frontend can display without change.

---

#### GET /me/documents  
**Auth required:** Yes (CLIENT)  
**Response 200:** UserDocuments shape.

```json
{
  "driverLicense": { "status": "verified", "fileName": "permis.pdf", "uploadDate": "2024-01-15" },
  "idCard": { "status": "verified", "fileName": "carte-identite.pdf", "uploadDate": "2024-01-15" },
  "proofOfAddress": { "status": "pending", "fileName": "justificatif.pdf", "uploadDate": "2025-10-20" }
}
```

Status values: `missing` | `pending` | `verified`.

---

#### PATCH /me/documents/:type  
**Auth required:** Yes (CLIENT)  
**Path:** `:type` = driverLicense | idCard | proofOfAddress  
**Request:** `{ "status", "fileName?", "uploadDate?" }`  
**Response 200:** Updated UserDocuments (full object).

---

#### GET /me/history  
**Auth required:** Yes (CLIENT)  
**Response 200:** List of HistoryItem.

```json
{
  "data": [
    { "id": "H-001", "type": "login", "description": "Connexion au compte", "date": "2025-10-24 14:30" },
    { "id": "H-002", "type": "reservation", "description": "Réservation R-2025-00123 créée", "date": "2025-10-20 10:15" }
  ]
}
```

Types: `reservation` | `login` | `profile_update` | `document_upload`.

---

### 2.16 Public (catalogue)

#### GET /vehicles  
**Auth required:** No  
**Query:** optional filters (type, agence, etc.), pagination.  
**Response 200:** Paginated list of vehicles (same shape as admin but may omit internal fields). Used for /vehicules, /catalogue.

---

#### GET /vehicles/:id  
**Auth required:** No  
**Response 200:** Single vehicle (public detail).

---

#### GET /agencies  
**Auth required:** No  
**Response 200:** `{ "data": [ ... ] }` list of agencies (same shape as admin). For /agences page.

---

## 3. Business rules (explicit)

### 3.1 Reservation workflow

- **Status flow:** `Réservé` → `Loué` → (`Prolongée` | `En retard`) → `Retour` | `Annulée`.
- **Rules:**
  - Only reservations in status `Réservé` or `Loué` can be set to `Annulée` (frontend disables cancel for `Annulée` and `Retour`).
  - On edit: `dropoff.date` must be strictly after `pickup.date`.
  - Revenue for dashboard/reports: consider only status `Loué` or `Retour` for total and averages.

### 3.2 Vehicle maintenance status

- **Statut values:** `Disponible` | `Réservé` | `Loué` | `Prolongée` | `Maintenance`.
- **Maintenance toggle:**  
  - When setting to Maintenance: store current `statut` in `previousStatus`, set `statut` to `Maintenance`.  
  - When clearing Maintenance: set `statut` from `previousStatus`, clear `previousStatus`.
- Vehicles in Maintenance must not be selectable for new reservations (backend validation).

### 3.3 Voucher validity

- **Code:** Unique, no spaces.
- **Type PERCENT:** `value` must be ≤ 100.
- **Validity:** `validTo` must be ≥ `validFrom`.
- **Quotas:** `usedCount` ≤ `globalQuota`; per-user usage ≤ `quotaPerAccount`.
- **firstTimeOnly:** If true, apply only to first reservation of the user.
- **minAmount:** Reservation total must be ≥ minAmount (EUR) to apply voucher.
- When applying a voucher to a reservation, increment `usedCount` and check quotas/channels/agencies/vehicleTypes if present.

### 3.4 User suspension

- **Status:** `Actif` | `Suspendu`.
- **Rule:** On login, if user.status is `Suspendu`, return 403 or 200 with a flag so frontend can show “Compte suspendu” and not allow access. Admin can toggle via PATCH /admin/users/:id/status.

### 3.5 KYC validation workflow

- **Status flow:** `Missing` → `Pending` | `Received` → `Verified` | `Rejected` | `Expired`.
- **Rules:**
  - Reject: `rejectionReason` is required when status is set to `Rejected`.
  - On verify: set status to `Verified`, append history entry (action: "Document vérifié", user: admin identifier).
  - On reject: set status to `Rejected`, set rejectionReason, append history entry.
  - Document upload (admin): can set status to `Received` and append history.
  - Expired: can be set by system or admin when document is past validity (e.g. license expiry).

---

## 4. Authentication (JWT) — summary

- **Issue JWT** on POST /auth/login and POST /auth/register. Payload must include at least: `userId`, `email`, `role` (CLIENT | ADMIN).
- **Expiry:** e.g. 7 days; refresh strategy is optional (frontend does not implement refresh yet).
- **Protected routes:**
  - All `/admin/*`: require valid JWT and `role === ADMIN`. Return 403 if role is not ADMIN.
  - All `/me/*`: require valid JWT and `role === CLIENT` (or allow ADMIN for testing; frontend uses /me for client only).
- **CORS:** Allow frontend origin (e.g. `http://localhost:3000`, production frontend URL).

---

## 5. Project structure (backend)

Recommended layout for implementation:

```
backend/
├── package.json
├── .env.example
├── src/
│   ├── index.js                 # Express app entry
│   ├── config/
│   │   └── db.js                # DB connection (e.g. MongoDB/Mongoose or SQL)
│   ├── middleware/
│   │   ├── auth.js              # JWT verify, attach user
│   │   ├── requireAdmin.js      # Require role ADMIN
│   │   └── errorHandler.js      # Global error format
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.js
│   │   │   ├── auth.service.js
│   │   │   ├── auth.routes.js
│   │   │   └── auth.validation.js
│   │   ├── vehicles/
│   │   │   ├── vehicle.controller.js
│   │   │   ├── vehicle.service.js
│   │   │   ├── vehicle.routes.js
│   │   │   └── vehicle.model.js
│   │   ├── reservations/
│   │   │   ├── reservation.controller.js
│   │   │   ├── reservation.service.js
│   │   │   ├── reservation.routes.js
│   │   │   └── reservation.model.js
│   │   ├── users/
│   │   │   ├── user.controller.js
│   │   │   ├── user.service.js
│   │   │   ├── user.routes.js
│   │   │   └── user.model.js
│   │   ├── agencies/
│   │   │   ├── agency.controller.js
│   │   │   ├── agency.service.js
│   │   │   ├── agency.routes.js
│   │   │   └── agency.model.js
│   │   ├── documents/           # KYC
│   │   │   ├── document.controller.js
│   │   │   ├── document.service.js
│   │   │   ├── document.routes.js
│   │   │   └── document.model.js
│   │   ├── pricing/
│   │   │   ├── pricing.controller.js
│   │   │   ├── pricing.service.js
│   │   │   ├── pricing.routes.js
│   │   │   └── pricing.model.js
│   │   ├── vouchers/
│   │   │   ├── voucher.controller.js
│   │   │   ├── voucher.service.js
│   │   │   ├── voucher.routes.js
│   │   │   └── voucher.model.js
│   │   ├── dashboard/
│   │   │   ├── dashboard.controller.js
│   │   │   ├── dashboard.service.js
│   │   │   └── dashboard.routes.js
│   │   ├── reports/
│   │   │   ├── reports.controller.js
│   │   │   ├── reports.service.js
│   │   │   └── reports.routes.js
│   │   ├── settings/
│   │   │   ├── settings.controller.js
│   │   │   ├── settings.service.js
│   │   │   └── settings.routes.js
│   │   └── upload/
│   │       ├── upload.controller.js
│   │       ├── upload.service.js
│   │       └── upload.routes.js
│   ├── utils/
│   │   ├── pagination.js        # Parse page/limit, build { data, page, limit, total }
│   │   └── apiError.js          # error + message format
│   └── routes/
│       └── index.js             # Mount all module routes
└── uploads/                      # Local storage for files (or use S3)
    ├── vehicles/
    └── documents/
```

- **Mounting:** e.g. `/auth` → auth.routes, `/admin/vehicles` → vehicles.routes (with requireAdmin), `/admin/documents` → documents.routes, `/me` → user profile/reservations/documents/history (client), `/upload` → upload.routes.
- **Database:** Current backend uses MongoDB (Mongoose). Keep same or align schema with Section 1 (models). Use camelCase in API; map to/from DB as needed.

---

## 6. Integration rollout plan (order to connect frontend to backend)

Connect the frontend to the API in the following order so that each step is testable without breaking existing pages.

| Phase | Scope | Frontend change (config only) | Backend must provide |
|-------|--------|-------------------------------|----------------------|
| **1. Auth** | Login / Register / Logout | Point `auth.login()` and `auth.register()` to `POST /auth/login`, `POST /auth/register`; store `token` and `user`/`role` from response. Keep fallback to mock if API unavailable during dev. | POST /auth/login, POST /auth/register, GET /auth/me, POST /auth/logout; JWT; response shape exactly as in Section 2.3. |
| **2. Admin – Agencies** | Admin agences list + create/edit | Replace `adminData.getAgencies()` and `adminData.saveAgencies()` with GET /admin/agencies, POST /admin/agencies, PATCH /admin/agencies/:id. | Agencies CRUD; response DTO matching Agency interface. |
| **3. Admin – Vehicles** | Admin parc véhicules | Replace `adminData.getVehicles()` / `saveVehicles()` with GET/POST/PATCH /admin/vehicles, PATCH /admin/vehicles/:id/maintenance. Use POST /upload/vehicle-image for image. | Vehicles CRUD + maintenance; upload endpoint; response DTO matching Vehicle. |
| **4. Admin – Users** | Admin utilisateurs | Replace `adminData.getUsers()` / `saveUsers()` with GET/POST/PATCH /admin/users, PATCH /admin/users/:id/status. | Users CRUD + status; response DTO matching AdminUser; GET /admin/users/:id with reservations. |
| **5. Admin – Reservations** | Admin réservations | Replace `adminData.getReservations()` / `saveReservations()` with GET/PATCH /admin/reservations, POST /admin/reservations/:id/cancel. | Reservations list (with filters), get one, update, cancel; response DTO matching AdminReservation. |
| **6. Admin – Documents (KYC)** | Admin documents | Replace `getKycDocuments()` / `updateKycDocument()` / `addKycDocument()` with GET/POST/PATCH /admin/documents, POST verify/reject. Use POST /upload/document. | Documents CRUD + verify/reject; upload; response DTO matching KycDocument. |
| **7. Admin – Pricing** | Admin tarifs | Replace `adminData.getVehiclePricing()` / `saveVehiclePricing()` with GET/POST/PATCH /admin/pricing, PATCH archive. | Pricing CRUD + archive; response DTO matching Pricing. |
| **8. Admin – Vouchers** | Admin vouchers | Replace `adminData.getVouchers()` / `saveVouchers()` with GET/POST/PATCH /admin/vouchers, PATCH status. | Vouchers CRUD + status; response DTO matching Voucher. |
| **9. Admin – Dashboard & Reports** | Dashboard + Reports | Replace dashboard data source with GET /admin/dashboard/stats and GET /admin/dashboard/reservations (or equivalent). Reports export: GET /admin/reports/export. | Dashboard stats + reservations list; report export CSV. |
| **10. Admin – Settings** | Paramètres | Replace localStorage for admin profile/password with GET/PATCH /admin/settings/profile, POST /admin/settings/password, GET /admin/settings/login-history. | Settings endpoints; profile shape compatible with sidebar (firstName, lastName, email, role). |
| **11. Client – Compte** | Compte (profil, réservations, documents, historique) | Replace auth.getUserProfile(), getReservations(), getDocuments(), getHistory() and their updates with GET/PATCH /me/profile, GET /me/reservations, GET/PATCH /me/documents, GET /me/history. | /me/* endpoints; response shapes matching UserProfile, Reservation (client), UserDocuments, HistoryItem. |
| **12. Public** | Catalogue, agences | Replace any static/mock data for /vehicules, /catalogue, /agences with GET /vehicles, GET /vehicles/:id, GET /agencies. | Public list/detail; same DTO shapes as admin where applicable. |

**Rule:** For each phase, the frontend only **switches the data source** (e.g. from `adminData.getVehicles()` to `fetch(API_BASE + '/admin/vehicles')`). No change to component state shape, prop types, or UI logic. Backend must return the exact response DTOs defined in this PRD.

---

## 7. Checklist for backend developer

- [ ] Implement all models (Section 1) and relations.
- [ ] Implement JWT auth and middleware (requireAdmin, auth for /me).
- [ ] Implement pagination helper and use `{ data, page, limit, total }` on all list endpoints specified.
- [ ] Implement global error middleware (Section 2.2).
- [ ] Implement auth routes: login, register, me, logout (Section 2.3).
- [ ] Implement upload routes: vehicle-image (5 MB), document (10 MB) (Section 2.4).
- [ ] Implement admin routes: dashboard, reservations, vehicles, documents, agencies, pricing, vouchers, users, reports, settings (Sections 2.5–2.14).
- [ ] Implement client routes: /me/profile, /me/reservations, /me/documents, /me/history (Section 2.15).
- [ ] Implement public routes: GET /vehicles, GET /vehicles/:id, GET /agencies (Section 2.16).
- [ ] Enforce business rules (Section 3): reservation dates, maintenance toggle, voucher validity, user suspension, KYC reject reason and history.
- [ ] CORS: allow frontend origin.
- [ ] Seed at least one admin user (e.g. admin@sokescar.com / admin1234) for demo.

---

**End of Backend Implementation PRD.** The frontend must not be modified; the backend must conform to this contract so that integration is a matter of wiring the existing frontend to the API base URL and auth token.

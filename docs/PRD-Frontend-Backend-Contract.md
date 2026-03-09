# Product Requirements Document (PRD)
## Frontend–Backend Contract — Sokes Car Location

**Version:** 1.0  
**Date:** 2025-03-06  
**Scope:** Document the **existing** frontend architecture and the API/data contract the backend must fulfill to connect to the current frontend.

---

## 1. Product overview

- **Product name:** Sokes Car — plateforme de location de véhicules.
- **Frontend stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind, Radix UI, Recharts.
- **Current state:** The frontend is fully implemented with **mock data** (localStorage and seed data). **No backend API calls** are made yet. This PRD describes the modules, data models, and API endpoints that the frontend expects so the backend can be developed and wired easily.
- **Preview:** [Sokes Car — Vercel](https://sokar-git-dev-clinital-33908753.vercel.app/)

### 1.1 User roles

| Role   | Description                    | Entry point        |
|--------|--------------------------------|--------------------|
| CLIENT | Client utilisateur (réservation, compte, documents) | `/login`, `/register`, `/compte/*` |
| ADMIN  | Administrateur (dashboard, gestion complète)       | `/admin/login`, `/admin/*`         |

### 1.2 High-level flows

- **Client:** Inscription → Connexion → Compte (profil, réservations, documents, historique) + Catalogue / Véhicules / Agences / Contact / Blog.
- **Admin:** Connexion (email + mot de passe, rôle ADMIN) → Dashboard → modules (Réservations, Parc véhicules, Documents, Agences, Tarifs, Vouchers, Utilisateurs, Paramètres, Rapports, KYC).

---

## 2. Authentication system

### 2.1 Admin authentication

- **Login:** `POST` (expected) with `email` + `password`.
- **Expected response:** Success returns a **role** (`ADMIN` | `CLIENT`). If role is `CLIENT`, the frontend shows "Accès refusé. Vous n'avez pas les droits administrateur." and logs out.
- **Demo credentials (UI hint):** `admin@sokescar.com` / `admin1234`.
- **Session:** Frontend expects a **token** (e.g. JWT) and **role** to be stored (e.g. `auth_token`, `auth_role`). It checks `auth.isAuthenticated()` and `auth.isAdmin()` before allowing access to `/admin/*` (except `/admin/login`).
- **Profile:** Admin profile includes `firstName`, `lastName`, `email`, `role: "ADMIN"`. Used in sidebar and settings.
- **Logout:** Clears token and role (and admin profile). Redirect to `/admin/login`.

### 2.2 Client authentication

- **Login:** Email + password. Backend must return `success` and `role` (`CLIENT` | `ADMIN`).
- **Register:**  
  - Body: `firstName`, `lastName`, `email`, `phone`, `password`.  
  - Validation (frontend): email format, phone format, password ≥ 8 chars + 1 digit, unique email, accept CGU.  
  - On success: frontend expects to receive a session (token + role) and may initialize profile/documents/reservations/history.
- **Password reset:** UI links to WhatsApp for "Mot de passe oublié" (no dedicated API specified).

### 2.3 Expected auth API shape (inferred)

- `POST /auth/login` — body: `{ email, password }` → `{ success, role?, token?, user? }`
- `POST /auth/register` — body: `{ firstName, lastName, email, phone, password }` → `{ success, error?, token?, user? }`
- `POST /auth/logout` — optional; frontend can clear local state only.
- `GET /auth/me` or inclusion of user in login/register response — to get profile (firstName, lastName, email, role, etc.).
- **Authorization header:** `Authorization: Bearer <token>` for protected routes.

---

## 3. Admin modules and functionalities

All admin modules live under `/admin/*` and use the sidebar (`AdminSidebar`). Access is guarded by admin auth.

### 3.1 Dashboard (`/admin/dashboard`)

- **Purpose:** Vue d’ensemble KPIs et graphiques.
- **Data used:** Reservations, Vehicles, Agencies (for filters).
- **Features:**
  - Filters: period (month/year), month, year, agency (Toutes, Fès, Rabat, Casablanca, Marrakech).
  - KPI cards: Réservations (count + delta %), Chiffre d’affaires (€ + delta %), Taux d’occupation (%), Annulations (count + %), Alertes / Maintenance (véhicules en maintenance), Ticket moyen (€).
  - Charts: Réservations par jour/mois, CA par semaine/mois, Répartition par ville, Top véhicules par jours loués.
  - Table: “Réservations récentes” (Client, Véhicule, Immatriculation, Dates, Statut, Total) — last 8 rows.
- **Backend expectations:**
  - List reservations with filters (date range, agency).
  - List vehicles with status and agency.
  - Aggregations for KPIs and charts (or raw data for frontend aggregation).

### 3.2 Réservations (`/admin/reservations`)

- **Purpose:** Liste et gestion des réservations.
- **Features:**
  - Filters: date début/fin, ville prise en charge, agence, type de véhicule, immatriculation, client, statuts (multi: Réservé, Loué, Prolongée, En retard, Retour, Annulée).
  - Search: client, véhicule, immat, lieu, statut.
  - Table: Client, Véhicule, Immatriculation, Prise en charge (lieu + date), Restitution (lieu + date), Statut, Total, Actions (Voir, Modifier, Annuler).
  - Pagination: 15 per page.
  - Actions:
    - **View:** Detail modal (client, réservation, documents client, notes).
    - **Edit:** Update vehicle label, pickup/dropoff lieu & date, status, notes. Validation: dropoff > pickup.
    - **Cancel:** Set status to "Annulée" with optional reason (notes).
  - Export CSV (client, véhicule, immat, prise en charge, restitution, statut, total).
- **CRUD:** Read list, Read one, Update (full edit), Update (cancel = status + notes). No create from this screen in current UI.

### 3.3 Parc véhicules (`/admin/vehicles`)

- **Purpose:** Gestion de la flotte.
- **Features:**
  - Filters: type (Mini, Citadine, Berline, SUV, Premium), agence, immatriculation, année min/max, prix/jour min/max, statuts (Disponible, Réservé, Loué, Prolongée, Maintenance).
  - Search: marque, modèle, immat, type, statut.
  - Table: Véhicule (marque + modèle), Immatriculation, Type, Année d’arrêt, Statut, Km, Prix/jour, Actions (Modifier, Maintenance on/off).
  - Pagination: 15 per page.
  - Add vehicle dialog: marque, modèle, année, année d’arrêt, immatriculation, type, agence, description, image (optionnelle, max 5 Mo).
  - Edit vehicle dialog: same fields + image upload.
  - Toggle maintenance: switch between "Maintenance" and previous status (e.g. Disponible).
- **CRUD:** Create, Read list, Read one (for edit), Update, no Delete in UI.

### 3.4 Documents (`/admin/documents`) — KYC

- **Purpose:** Vérification des documents clients (KYC).
- **Data source (frontend):** `lib/kyc-data` — type `KycDocument`.
- **Features:**
  - Filters: statut (Missing, Pending, Received, Verified, Rejected, Expired), type (Pièce d’identité, Permis de conduire, Justificatif de domicile, Autre), source (Client, Admin, Agence), agence.
  - Search: client, email, type, fichier, agence, source.
  - Table: Client, Email, Type, Fichier, Statut, Mise à jour, Source, Agence, Actions (Voir, Télécharger, Uploader, Vérifier, Rejeter).
  - Detail sheet: client info, document info, fichier, raison du rejet (if rejected), actions (Vérifier, Rejeter, Demander via WhatsApp, Uploader).
  - Upload dialog: client, email, phone, type, fichier (PDF/JPG/PNG, max 10 Mo), commentaire. Can create new or update existing.
  - Reject dialog: raison du rejet (obligatoire).
  - Historique: timeline (action, date, user) per document.
- **CRUD:** Create (upload for client), Read list, Read one, Update (status: Verified/Rejected, file, comment, rejectionReason, history).

### 3.5 Agences (`/admin/agencies`)

- **Purpose:** Gestion des agences et points de location.
- **Features:**
  - List: cards with name, city, address, hours, phone, email, type badge, status badge, services, actions (Modifier, Maps link).
  - Add/Edit dialog: name*, address*, city*, type* (Aéroport | Centre-ville | Partenaire), hours*, phone, email, mapsLink, status (Active | Fermée temporairement). *Required in UI.
- **CRUD:** Create, Read list, Update. No Delete in UI.

### 3.6 Tarifs (`/admin/pricing`)

- **Purpose:** Tarification par véhicule et agence.
- **Data:** Two concepts in frontend — `RatePlan` (category + agency, basePricePerDay, weekendMultiplier, oneWayFee, youngDriverFee) and `Pricing` (per vehicle: vehicleId, vehicleLabel, immat, type, agence, prixJour, prixLongSejour, caution, status, dateEffet).
- **UI uses:** `Pricing[]` (vehicle-level pricing). Filters: agence, type, statut, prix min/max, search (vehicle label, immat, agence). Table: Véhicule, Immatriculation, Type, Agence, Prix/j, Prix long séjour, Caution, Statut, Date d’effet, Actions (Edit, Archive/Activer).
- **Add/Edit:** vehicleId (select), agence, prixJour, prixLongSejour, caution, status (Actif | Inactif), dateEffet.
- **CRUD:** Create, Read list, Update (including archive = toggle status Actif/Inactif). No Delete.

### 3.7 Vouchers (`/admin/vouchers`)

- **Purpose:** Codes promo et réductions.
- **Features:**
  - Filters: type (AMOUNT | PERCENT), status (ACTIVE | INACTIVE), cumulative (yes/no), agence, date début/fin (validity range).
  - Search: code, label.
  - Table: Code, Label, Type, Valeur, Validité, Quotas (global / par compte), Utilisations, Statut, Cumulable, Première fois, Actions (Voir, Modifier, Dupliquer, Activer/Désactiver).
  - Form (create/edit): code (unique, no spaces), type, value (percent ≤ 100), validFrom, validTo, status, globalQuota, quotaPerAccount, cumulative, firstTimeOnly, agencies[], vehicleTypes[], channels[] (Web, WhatsApp, Sur place), minAmount, label, conditions.
- **CRUD:** Create, Read list, Read one, Update, duplicate (create copy with new code, usedCount=0). Toggle status ACTIVE/INACTIVE.

### 3.8 Utilisateurs (`/admin/users`)

- **Purpose:** Gestion des comptes utilisateurs (clients et admins).
- **Features:**
  - Filters: rôle (CLIENT | ADMIN), fidélité (Standard, Silver, Gold, Platinum), statut (Actif | Suspendu).
  - Search: nom, prénom, email, téléphone.
  - Table: Nom, Prénom, Email, Téléphone, Rôle, Fidélité, Statut, Dernière connexion, Créé le, Actions (Voir, Modifier, Suspendre/Activer).
  - Add user: firstName, lastName, email, phone, role, loyalty, tempPassword (auto-generated, displayed once).
  - Edit user: same fields (no password in form).
  - View profile drawer: user info + last reservations (from admin reservations data).
  - Suspend/Activate: toggle status Actif ↔ Suspendu.
- **CRUD:** Create, Read list, Read one (profile + reservations), Update, Update status (suspend/activate). No Delete.

### 3.9 Paramètres (`/admin/settings`)

- **Purpose:** Profil admin et sécurité.
- **Features:**
  - Profil: name, email, phone, role, photo (upload), lastLogin. Save to “backend” (currently localStorage).
  - Changement mot de passe: current, new, confirm. Validation: new === confirm, length ≥ 8.
  - 2FA: toggle (mock), dialog for enabling.
  - Historique des connexions: date, browser, IP, status (Réussie/Échouée).
- **Backend expectations:** Update admin profile, change password, optional 2FA, optional login history.

### 3.10 Rapports (`/admin/reports`)

- **Purpose:** Statistiques et exports.
- **Features:** Cards (CA total, Réservations totales, Véhicules, Clients), placeholder “CA par mois”, exports simulés (CSV). Data comes from reservations, vehicles, users. Note: frontend code filters revenue by `status === "CONFIRMED" | "COMPLETED"`; elsewhere reservation statuses are "Loué", "Retour", etc. Backend should align status enum with dashboard/reservations.
- **Backend expectations:** Same aggregates as dashboard (or report-specific endpoints) and export (e.g. CSV).

### 3.11 KYC (`/admin/kyc`)

- **Purpose:** Same as Documents — list and verify KYC documents. Uses same `KycDocument` model and filters (status, type, source, agency). Same actions: view, verify, reject, request via WhatsApp, upload. Can be merged with Documents in backend (one “documents/kyc” API).

---

## 4. Data models (expected backend entities)

### 4.1 User & Auth

- **User (client/admin):**  
  `id`, `firstName`, `lastName`, `email`, `phone?`, `password` (hashed), `role` (CLIENT | ADMIN), `loyalty?` (Standard | Silver | Gold | Platinum), `status` (Actif | Suspendu), `lastLogin?`, `createdAt`.
- **AdminProfile:** subset of User for current admin (firstName, lastName, email, role).

### 4.2 Agency

- `id`, `name`, `address`, `city`, `type` (Aéroport | Centre-ville | Partenaire), `hours`, `phone`, `email`, `mapsLink`, `status` (Active | Fermée temporairement), `services?` (string[]).

### 4.3 Vehicle

- `id`, `marque`, `modele`, `annee`, `anneeArret?`, `immat`, `type` (string, e.g. Mini, Citadine, Berline, SUV, Premium), `statut` (Disponible | Réservé | Loué | Prolongée | Maintenance), `km`, `prixJour`, `agence` (string, agency name or id), `image?`, `description?`, `previousStatus?` (for maintenance toggle).

### 4.4 VehicleCategory (reference)

- `id`, `acriss`, `name`, `seats`, `doors`, `bags`, `transmission`. Used in seed; pricing can reference category or vehicle.

### 4.5 Reservation (admin view)

- `id`, `client` (prenom, nom, email, tel), `vehicleId`, `vehicleLabel`, `immat`, `type`, `pickup` (lieu, date ISO), `dropoff` (lieu, date ISO), `status` (Réservé | Loué | Prolongée | En retard | Retour | Annulée), `pricePerDay`, `days`, `total`, `options` (e.g. kmIllimites), `documents` (name, url)[], `notes?`.

### 4.6 Document / KYC

- **KycDocument (admin Documents/KYC):**  
  `id`, `client` (display name), `email`, `phone`, `type` (Pièce d'identité | Permis de conduire | Justificatif de domicile | Autre), `file`, `fileSize?`, `status` (Missing | Pending | Received | Verified | Rejected | Expired), `updated`, `source` (Client | Admin | Agence), `agency`, `comment?`, `rejectionReason?`, `history?` ({ action, date, user }[]).
- **AdminDocument (alternative list view):** `id`, `userId`, `userName`, `userEmail`, `type` (DRIVER_LICENSE | ID_CARD | PROOF_ADDRESS), `status` (MISSING | PENDING | VERIFIED | REJECTED), `fileName?`, `updatedAt`, `note?`. Can be mapped from same backend entity.

### 4.7 Pricing (vehicle-level)

- `id`, `vehicleId`, `vehicleLabel`, `immat`, `type`, `agence`, `prixJour`, `prixLongSejour?`, `caution?`, `status` (Actif | Inactif), `dateEffet` (ISO).

### 4.8 RatePlan (category-level, optional)

- `id`, `categoryId`, `agencyId`, `basePricePerDay`, `weekendMultiplier?`, `seasonJson?`, `oneWayFee?`, `youngDriverFee?`. Used in seed; UI primarily uses vehicle-level Pricing.

### 4.9 Voucher

- `id`, `code`, `type` (AMOUNT | PERCENT), `value`, `validFrom`, `validTo`, `status` (ACTIVE | INACTIVE), `globalQuota`, `quotaPerAccount`, `usedCount`, `cumulative`, `firstTimeOnly`, `agencies?`, `vehicleTypes?`, `registrations?`, `channels?` (Web | WhatsApp | Sur place), `minAmount?`, `label`, `conditions?`.

### 4.10 Client-facing (compte)

- **UserProfile:** firstName, lastName, email, phone, address, dateOfBirth, loyalty, memberSince, loyaltyPoints.
- **Reservation (client):** id, vehicle, dates, pickup, dropoff, status (Confirmée | En attente | Annulée | Terminée), total.
- **UserDocuments:** driverLicense, idCard, proofOfAddress — each { status (missing | pending | verified), fileName?, uploadDate? }.
- **HistoryItem:** id, type (reservation | login | profile_update | document_upload), description, date.

---

## 5. Entity relationships (inferred)

- **User** 1 — N **Reservation** (client id).
- **User** 1 — N **Document/KYC** (userId or client/email).
- **Agency** 1 — N **Vehicle** (agence name or agencyId).
- **Vehicle** 1 — N **Reservation** (vehicleId).
- **Vehicle** 1 — 1 or N **Pricing** (per vehicle per agence possible in UI).
- **Reservation** N — 1 **Vehicle**, N — 1 **User** (client).
- **Voucher** — used in reservations (usedCount, quotaPerAccount); optional link to agencies, vehicleTypes, channels.

---

## 6. API endpoints required

Base URL assumed: `{API_BASE}` (e.g. `http://localhost:4001`). All protected routes expect `Authorization: Bearer <token>` unless stated.

### 6.1 Auth

| Method | Endpoint           | Description                | Body / Response |
|--------|--------------------|----------------------------|-----------------|
| POST   | `/auth/login`      | Login                      | Body: `{ email, password }` → `{ success, role, token?, user? }` |
| POST   | `/auth/register`   | Register client            | Body: `{ firstName, lastName, email, phone, password }` → `{ success, error?, token?, user? }` |
| POST   | `/auth/logout`     | Logout (optional)          | — |
| GET    | `/auth/me`         | Current user (optional)    | → `{ user, profile? }` |

### 6.2 Admin — Reservations

| Method | Endpoint                        | Description        |
|--------|----------------------------------|--------------------|
| GET    | `/admin/reservations`           | List (query: dateFrom, dateTo, status[], pickupCity, agency, vehicleType, registration, client) |
| GET    | `/admin/reservations/:id`       | One reservation    |
| PATCH  | `/admin/reservations/:id`       | Update (pickup, dropoff, status, notes, vehicleLabel, etc.) |
| PATCH  | `/admin/reservations/:id/cancel`| Cancel (body: reason?) |

### 6.3 Admin — Vehicles

| Method | Endpoint                  | Description |
|--------|---------------------------|-------------|
| GET    | `/admin/vehicles`         | List (query: status[], type, agency, registration, yearMin, yearMax, priceMin, priceMax) |
| GET    | `/admin/vehicles/:id`     | One vehicle  |
| POST   | `/admin/vehicles`         | Create       |
| PATCH  | `/admin/vehicles/:id`     | Update       |
| PATCH  | `/admin/vehicles/:id/maintenance` | Toggle maintenance (body: { inMaintenance: boolean }?) |

### 6.4 Admin — Documents / KYC

| Method | Endpoint                     | Description |
|--------|------------------------------|-------------|
| GET    | `/admin/documents`           | List (query: status, type, source, agency, search) |
| GET    | `/admin/documents/:id`       | One document |
| POST   | `/admin/documents`           | Create (upload for client) |
| PATCH  | `/admin/documents/:id`       | Update (status, file, comment, rejectionReason, history) |
| POST   | `/admin/documents/:id/verify`| Set status Verified |
| POST   | `/admin/documents/:id/reject`| Set status Rejected (body: reason) |

### 6.5 Admin — Agencies

| Method | Endpoint              | Description |
|--------|------------------------|-------------|
| GET    | `/admin/agencies`      | List        |
| GET    | `/admin/agencies/:id`  | One         |
| POST   | `/admin/agencies`      | Create      |
| PATCH  | `/admin/agencies/:id`  | Update      |

### 6.6 Admin — Pricing

| Method | Endpoint                 | Description |
|--------|--------------------------|-------------|
| GET    | `/admin/pricing`         | List (query: agence, type, status, prixMin, prixMax, search) |
| GET    | `/admin/pricing/:id`     | One         |
| POST   | `/admin/pricing`         | Create (vehicleId, agence, prixJour, etc.) |
| PATCH  | `/admin/pricing/:id`     | Update      |
| PATCH  | `/admin/pricing/:id/archive` | Toggle Actif/Inactif |

### 6.7 Admin — Vouchers

| Method | Endpoint                | Description |
|--------|-------------------------|-------------|
| GET    | `/admin/vouchers`       | List (query: type, status, cumulative, agency, dateFrom, dateTo, search) |
| GET    | `/admin/vouchers/:id`   | One         |
| POST   | `/admin/vouchers`       | Create      |
| PATCH  | `/admin/vouchers/:id`   | Update      |
| PATCH  | `/admin/vouchers/:id/status` | Toggle ACTIVE/INACTIVE |

### 6.8 Admin — Users

| Method | Endpoint                | Description |
|--------|-------------------------|-------------|
| GET    | `/admin/users`          | List (query: role, loyalty, status, search) |
| GET    | `/admin/users/:id`       | One (profile + last reservations) |
| POST   | `/admin/users`          | Create (body: firstName, lastName, email, phone, role, loyalty; backend may generate temp password) |
| PATCH  | `/admin/users/:id`       | Update       |
| PATCH  | `/admin/users/:id/status` | Suspend/Activate (body: status) |

### 6.9 Admin — Dashboard & Reports

| Method | Endpoint                    | Description |
|--------|-----------------------------|-------------|
| GET    | `/admin/dashboard/stats`    | KPIs (reservations count, revenue, occupancy, cancellations, maintenance count, avg ticket) with optional query (period, month, year, agency) |
| GET    | `/admin/dashboard/reservations` | List for charts and “recent” table (same filters) |
| GET    | `/admin/reports/export?type=...` | Export CSV (type = reservations, vehicles, documents, users, etc.) |

### 6.10 Admin — Settings

| Method | Endpoint                      | Description |
|--------|-------------------------------|-------------|
| GET    | `/admin/settings/profile`     | Admin profile |
| PATCH  | `/admin/settings/profile`     | Update profile (name, email, phone, photo) |
| POST   | `/admin/settings/password`   | Change password (body: currentPassword, newPassword) |
| GET    | `/admin/settings/login-history` | List login history (optional) |

### 6.11 Client — Compte

| Method | Endpoint                     | Description |
|--------|------------------------------|-------------|
| GET    | `/me/profile`                 | User profile |
| PATCH  | `/me/profile`                 | Update profile |
| GET    | `/me/reservations`            | My reservations |
| GET    | `/me/documents`               | My documents (driverLicense, idCard, proofOfAddress) |
| PATCH  | `/me/documents/:type`         | Update one document |
| GET    | `/me/history`                 | Activity history |

### 6.12 Public (optional)

| Method | Endpoint           | Description |
|--------|--------------------|-------------|
| GET    | `/vehicles`        | Catalogue (list for /vehicules, /catalogue) |
| GET    | `/vehicles/:id`     | Détail véhicule |
| GET    | `/agencies`        | List agences (for /agences) |

---

## 7. Business logic inferred from the frontend

1. **Reservation status workflow:** Réservé → Loué → (Prolongée | En retard) → Retour | Annulée. Edit and Cancel actions must update status and optionally notes.
2. **Vehicle status:** Disponible, Réservé, Loué, Prolongée, Maintenance. Maintenance is a toggle that stores previous status to restore.
3. **Document/KYC workflow:** Missing → Pending/Received → Verified | Rejected. Reject requires a reason. History log for each action.
4. **Voucher:** Unique code; value is percent (≤100) or amount; validity range; global and per-account quotas; usedCount; cumulative and firstTimeOnly flags; optional targeting (agencies, vehicleTypes, channels, minAmount).
5. **User status:** Actif | Suspendu. Suspend/Activate toggles access (backend should enforce).
6. **Pricing:** One active pricing row per vehicle (and agence in UI). Archive = set status Inactif without delete.
7. **Admin role:** Only role ADMIN can access `/admin/*`. Login response must include role so frontend can redirect or show error for CLIENT.
8. **Client registration:** Email unique; password rules (8+ chars, 1 digit). Frontend may send same payload as future API.

---

## 8. Pagination and filtering

- **Convention:** List endpoints should support at least:
  - `page`, `limit` (e.g. 15) for pagination.
  - Filter query params as per each module (status, date range, agency, type, search, etc.).
- Frontend uses 15 items per page in admin tables and recalculates total pages from total count. Backend can return `{ data: [], total, page, limit }` or `{ data: [], total }` and frontend will adapt.

---

## 9. File uploads

- **Vehicle image:** Max 5 Mo; types image/*. Stored as URL or base64 in mock; backend should store file and return URL.
- **Document/KYC:** PDF/JPG/PNG, max 10 Mo. Backend: store file, associate to document entity, return file URL for download.
- **Admin profile photo:** Optional; same pattern (upload → URL).

---

## 10. CORS and environment

- Frontend expects to call the API from the same origin or configured `NEXT_PUBLIC_API_URL`. Backend must allow origin of the frontend (e.g. `http://localhost:3000` in dev).
- Admin login and all admin endpoints must require a valid admin token and role ADMIN (enforced server-side).

---

This PRD reflects the **current frontend implementation only**. It is the contract for building or adapting the backend so that the existing admin and client UIs can be connected without changing frontend behaviour.

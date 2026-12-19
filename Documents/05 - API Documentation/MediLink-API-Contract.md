# MediLink — API Contract

**Software Engineering Project — Implemented API reference**

**Prepared by:** Team Nexora  
**Baseline date:** 17 December 2026  
**OpenAPI specification:** [MediLink-OpenAPI.json](MediLink-OpenAPI.json)

## Table of contents

- [1. Overview and scope](#1-overview-and-scope)
- [2. Shared API conventions](#2-shared-api-conventions)
  - [2.1 Base URLs and authentication](#21-base-urls-and-authentication)
  - [2.2 Request format, pagination and concurrency](#22-request-format-pagination-and-concurrency)
  - [2.3 Error contract and response handling](#23-error-contract-and-response-handling)
  - [2.4 Authorization and data ownership](#24-authorization-and-data-ownership)
- [3. Endpoint catalogue](#3-endpoint-catalogue)
  - [3.1 Health (2 operations)](#31-health-2-operations)
  - [3.2 Registration (1 operations)](#32-registration-1-operations)
  - [3.3 Profiles (4 operations)](#33-profiles-4-operations)
  - [3.4 Account Support (4 operations)](#34-account-support-4-operations)
  - [3.5 Organizations (8 operations)](#35-organizations-8-operations)
  - [3.6 Verification (7 operations)](#36-verification-7-operations)
  - [3.7 Doctor Qr (2 operations)](#37-doctor-qr-2-operations)
  - [3.8 Consent (3 operations)](#38-consent-3-operations)
  - [3.9 Consultations (4 operations)](#39-consultations-4-operations)
  - [3.10 Clinical Records (8 operations)](#310-clinical-records-8-operations)
  - [3.11 Prescriptions (26 operations)](#311-prescriptions-26-operations)
  - [3.12 Medicines (3 operations)](#312-medicines-3-operations)
  - [3.13 Medication (10 operations)](#313-medication-10-operations)
  - [3.14 Prescription Sharing (8 operations)](#314-prescription-sharing-8-operations)
  - [3.15 Dispensing (4 operations)](#315-dispensing-4-operations)
  - [3.16 Documents (4 operations)](#316-documents-4-operations)
  - [3.17 Laboratory (11 operations)](#317-laboratory-11-operations)
  - [3.18 Measurements (4 operations)](#318-measurements-4-operations)
  - [3.19 Vaccinations (4 operations)](#319-vaccinations-4-operations)
  - [3.20 Notifications (2 operations)](#320-notifications-2-operations)
  - [3.21 Operations And Activity (7 operations)](#321-operations-and-activity-7-operations)
  - [3.22 Integration Management (7 operations)](#322-integration-management-7-operations)
  - [3.23 Integration Reports (2 operations)](#323-integration-reports-2-operations)
  - [3.24 Fhir Export (2 operations)](#324-fhir-export-2-operations)
- [4. Using examples in API workflows](#4-using-examples-in-api-workflows)
  - [4.1 Access and patient workflows](#41-access-and-patient-workflows)
  - [4.2 Using error examples](#42-using-error-examples)
- [5. Frontend integration and contract differences](#5-frontend-integration-and-contract-differences)
  - [5.1 Static integration trace](#51-static-integration-trace)
  - [5.2 Differences from the design baseline](#52-differences-from-the-design-baseline)
- [6. Schema dictionary](#6-schema-dictionary)
- [7. Verification and maintenance](#7-verification-and-maintenance)

---

## 1. Overview and scope

This implemented API contract is for MediLink frontend, backend, integration and QA teams. It records the actual UAT route tree and generated request/response schemas, rather than treating the older proposed design as the deployed interface.

Baseline: 17 December 2026. Both repositories are pinned to the UAT branch commits below. API application version: 0.1.0. The contract includes an illustrative request, success response and representative error example for every operation.

- Backend: [medilink-backend / uat](https://github.com/nexora-neural/medilink-backend/commit/e7828aa7587d455c684a33fa357ab382eaa96d0d) — e7828aa7587d455c684a33fa357ab382eaa96d0d
- Frontend: [medilink-frontend / uat](https://github.com/nexora-neural/medilink-frontend/commit/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc) — 2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc
- Inventory: 137 method/path operations, 122 distinct paths, 207 component schemas. Generated OpenAPI 3.1.0 from app.openapi() without starting a database or external service.

Use the endpoint catalogue in section 3 and the schema dictionary in section 6 together: each body or response model is named exactly as generated and its fields are defined in section 6. Required means required by the schema; optional does not automatically mean nullable. Business rules and cross-field validation may be stricter than OpenAPI.

Verification level: source and generated schema review, plus the existing route/session coverage test. No HTTP calls against a deployed backend, Firebase authentication, OCR execution, PostgreSQL transaction, or browser UI tests were performed for this document. The Angular mapping is a static method/path trace, not a complete payload-level conformance test.

## 2. Shared API conventions

### 2.1 Base URLs and authentication

- Local example: http://127.0.0.1:8000/api/v1 (Angular public/medilink-config.example.js). Configure the actual host for each environment. /health and /fhir/r4 are outside /api/v1. The backend defaults to /api/v1; the prefix is configurable.
- FirebaseBearer: Authorization: Bearer &lt;Firebase ID token&gt;. Firebase handles sign-in and password recovery; MediLink reconciles identities via POST /api/v1/me/onboard. Use the local account UUID, not Firebase UID, in resource routes.
- IntegrationKey: X-API-Key header on mock integration reports. This credential is distinct from the human token. Never log or expose tokens, private files or patient data.
- No security scheme declared: registration availability and process/database health. These still have their own input and availability controls.

Sources: [app/main.py:49](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/main.py#L49); [app/modules/identity/auth.py:18](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/auth.py#L18); [app/modules/integrations/auth.py:17](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/auth.py#L17); [AuthService](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts#L184).

### 2.2 Request format, pagination and concurrency

- JSON uses application/json; multipart/form-data for file uploads. Use the exact body fields and schema constraints for the operation. Dates and UUIDs use the formats specified; FHIR exports use application/fhir+json. Do not send a JSON body to bodyless actions.
- Where declared, page is 1-based, usually page_size defaults to 20 and is capped at 100; read endpoint-specific filters and constraints. Page responses typically contain items, page, page_size and total. Do not assume all GETs are paginated.
- If-Match and Idempotency-Key are operation-specific. Keep the same key for a retry of the same request; do not reuse it for a changed payload. If-Match carries the expected version where implemented. Some version parameters are optional in the runtime schema but useful for optimistic concurrency: see operation notes. Doctor issue uses expected_version query, not a JSON body.
- Angular AuthService uses 10-second JSON and 30-second file request timeouts, attaches Firebase ID token, and has a dedicated bodyless POST helper. It strips /api/v1 before requesting /fhir/r4.
### 2.3 Error contract and response handling

Most protected modules use a safe error object with code, message, field_errors and request_id. The global request validation handler returns 422 with this shape. Authentication failures use the same envelope; some HTTPException paths (e.g. registration availability and account reconciliation) instead use FastAPI detail. Generated 422 models can therefore differ from runtime validation responses. Parse both shapes and do not display raw internal details.

```http
HTTP/1.1 422 Unprocessable Entity
X-Request-ID: <request UUID>
Content-Type: application/json

{"code":"VALIDATION_ERROR","message":"Invalid request input.","field_errors":{"request":["Invalid value."]},"request_id":"<request UUID>"}
```

- 200 successful read/update; 201 created/action result; 202 queued async job; 204 no body. Use the exact successful status per operation.
- 400 invalid action; 401 missing/invalid authentication; 403 denied role or state; 404 absent or concealed resource; 409 conflict; 422 validation; 429 rate limit; 500 safe internal failure; 503 unavailable DB, quota, audit or related service. The endpoint catalogue lists OpenAPI-declared errors only; middleware and business handlers can add others.
- X-Request-ID is assigned by middleware; errors use Cache-Control: no-store. Observe Retry-After when present. CORS allows Accept, Authorization, Content-Type, Idempotency-Key and If-Match; exposes X-Request-ID, Retry-After and Content-Disposition.

Source: [app/main.py:59](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/main.py#L59). Default configurable limits: 120 authenticated requests/minute, 10 resolution requests/account/minute, 30/IP/minute, 20 uploads/account/hour and 60 integration requests/client/minute. Limits apply where the relevant dependency is installed; see [app/core/config.py:15](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/core/config.py#L15).

### 2.4 Authorization and data ownership

A Firebase token is authentication only. Current local role, account status, verification, organization membership, scope/consent, ownership and record state determine access. Current doctor grants must match the resource category and organization; clinical writes require consultation permission where implemented. Admin roles do not imply clinical access. Private document download inherits parent-resource authorization. See [authorization guard documentation](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/docs/authorization-guards.md).

MFA remains in the pinned UAT code for appointing/revoking Admin and changing a privileged target account status; the Super Admin must have MFA sign-in claims for these actions. Do not assume MFA was removed everywhere. Source: [app/modules/identity/service.py:121](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/service.py#L121) and [app/modules/identity/service.py:185](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/service.py#L185).

Actor notes in section 3 are taken from the repository design contract when an exact method/path exists; they are a guide to business scope, not an independent proof of all service-level permissions. Where the generated description or current source differs, the implemented behavior takes precedence.

## 3. Endpoint catalogue

Every runtime business operation is listed below, with copyable request headers and illustrative payloads. Parameters display location and requiredness. Models refer to section 6; response errors listed are the generated documentation, not an exhaustive status-code guarantee. A frontend link means a matching call site was traced; absent evidence does not prove a feature is unused. Each example is synthetic and independent, not a captured response or sequential integration fixture. Replace IDs, tokens, version values, dates and state-dependent fields with values from the active environment. Schema and model checks do not prove business eligibility or persisted state.

### 3.1 Health (2 operations)

#### `GET /api/v1/health/database`

| Property | Details |
| --- | --- |
| **Purpose** | Database Health Check |
| **Authentication** | None declared. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — object map of string |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/api/router.py:62](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/api/router.py#L62) (database_health_check). |
| **Angular** | No matching call site identified in this static review. |

**Request example**

```http
GET /api/v1/health/database HTTP/1.1
Host: 127.0.0.1:8000
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{"database": "ok"}
```

**Error response example — 500 Internal Server Error**

Representative global unexpected-error response from middleware.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "INTERNAL_ERROR",
  "message": "Internal server error.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /health`

| Property | Details |
| --- | --- |
| **Purpose** | Health Check. Return API process health without exposing configuration or secrets. |
| **Authentication** | None declared. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — object map of string |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/main.py:252](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/main.py#L252) (health_check). |
| **Angular** | No matching call site identified in this static review. |

**Request example**

```http
GET /health HTTP/1.1
Host: 127.0.0.1:8000
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{"status": "ok"}
```

**Error response example — 500 Internal Server Error**

Representative global unexpected-error response from middleware.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "INTERNAL_ERROR",
  "message": "Internal server error.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.2 Registration (1 operations)

#### `POST /api/v1/registration/availability`

| Property | Details |
| --- | --- |
| **Purpose** | Availability |
| **Authentication** | None declared. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — AvailabilityRequest |
| **Success** | 200 — application/json — object map of boolean |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/profiles/availability.py:27](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/availability.py#L27) (availability). |
| **Angular** | [core/auth.service.ts:549](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts#L549) |

**Request example**

```http
POST /api/v1/registration/availability HTTP/1.1
Host: 127.0.0.1:8000
Accept: application/json
Content-Type: application/json
```

```json
{"field": "email", "value": "demo@example.invalid"}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{"available": true, "recoverable": false}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.3 Profiles (4 operations)

#### `POST /api/v1/me/onboard`

| Property | Details |
| --- | --- |
| **Purpose** | Onboard. Reconcile a verified identity and its requested local profile. |
| **Authentication** | FirebaseBearer. Design actor note: Verified Firebase identity. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — OnboardRequest |
| **Success** | 200 — application/json — MeResponse |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/profiles/router.py:43](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/router.py#L43) (onboard). |
| **Angular** | [core/auth.service.ts:635](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts#L635) |

**Request example**

```http
POST /api/v1/me/onboard HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "display_name": "Demo User",
  "requested_role": "patient",
  "date_of_birth": "1995-01-01",
  "sex": "female"
}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user": {
    "id": "cc310c91-fb4d-535d-91fb-272d8c08cf91",
    "display_name": "Demo User",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  },
  "roles": ["patient"],
  "memberships": [
    {
      "id": "60dfef09-bcaf-5bdd-91d3-4754d5a19d2d",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
      "role": "patient",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me`

| Property | Details |
| --- | --- |
| **Purpose** | Get Me. Return account details for the authenticated user. |
| **Authentication** | FirebaseBearer. Design actor note: Own account. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MeResponse |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/modules/profiles/router.py:110](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/router.py#L110) (get_me). |
| **Angular** | [features/doctors/pages/doctor-dashboard/doctor-dashboard-api.service.ts:45](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-dashboard/doctor-dashboard-api.service.ts#L45); [features/patients/pages/patient-dashboard/patient-dashboard-api.service.ts:43](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-dashboard/patient-dashboard-api.service.ts#L43) |

**Request example**

```http
GET /api/v1/me HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user": {
    "id": "cc310c91-fb4d-535d-91fb-272d8c08cf91",
    "display_name": "Demo User",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  },
  "roles": ["patient"],
  "memberships": []
}
```

**Error response example — 401 Unauthorized**

Representative missing-credential error from authentication dependency.

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "AUTHENTICATION_REQUIRED",
  "message": "Authentication is required.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `PATCH /api/v1/me`

| Property | Details |
| --- | --- |
| **Purpose** | Patch Me. Update the authenticated user's account and record the change. |
| **Authentication** | FirebaseBearer. Design actor note: Own account. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — AccountUpdateRequest |
| **Success** | 200 — application/json — MeResponse |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/profiles/router.py:132](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/router.py#L132) (patch_me). |
| **Angular** | [core/auth.service.ts:385](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts#L385) |

**Request example**

```http
PATCH /api/v1/me HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"display_name": "Demo User"}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user": {
    "id": "cc310c91-fb4d-535d-91fb-272d8c08cf91",
    "display_name": "Demo User",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  },
  "roles": ["patient"],
  "memberships": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `PATCH /api/v1/me/patient-profile`

| Property | Details |
| --- | --- |
| **Purpose** | Patch Patient Profile. Update the authenticated patient's own profile. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — PatientProfileUpdateRequest |
| **Success** | 200 — application/json — PatientProfileResponse |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/profiles/router.py:151](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/router.py#L151) (patch_patient_profile). |
| **Angular** | [core/auth.service.ts:418](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts#L418) |

**Request example**

```http
PATCH /api/v1/me/patient-profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"emergency_contact_name": "example"}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "date_of_birth": "1995-01-01",
  "sex": "female",
  "notification_preferences": {},
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.4 Account Support (4 operations)

Active delegated Admin or Super Admin as appropriate. Privileged target changes and Admin assignment changes enforce Super Admin and MFA; final active Super Admin cannot be disabled.

---

#### `GET /api/v1/admin/users`

| Property | Details |
| --- | --- |
| **Purpose** | List Support Users. Search operational account information within delegated support permissions. |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | query q (optional): (string; max length=200; pattern="^[^\\x00]*$" \| null); query status (optional): (AccountStatus \| null); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — UsersReadPage |
| **Declared errors** | 401, 403, 404, 409, 422, 429, 500, 503 — application/json — AccountSupportErrorResponse |
| **Backend** | [app/modules/identity/router.py:56](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/router.py#L56) (list_support_users). |
| **Angular** | [features/administration/account-support-api.service.ts:48](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/account-support-api.service.ts#L48) |

**Request example**

```http
GET /api/v1/admin/users?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "26d9af88-d4a3-515b-a369-4161b5968113",
      "display_name": "Demo User",
      "status": "active",
      "is_admin": false,
      "created_at": "2026-12-17T10:00:00Z",
      "updated_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/users/{user_id}/status`

| Property | Details |
| --- | --- |
| **Purpose** | Update Support User Status. Suspend, disable or reactivate an account with an audited decision. |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | path user_id (required): string (uuid) |
| **Request body** | required; application/json — AccountDecision |
| **Success** | 201 — application/json — UsersRead |
| **Declared errors** | 401, 403, 404, 409, 422, 429, 500, 503 — application/json — AccountSupportErrorResponse |
| **Backend** | [app/modules/identity/router.py:80](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/router.py#L80) (update_support_user_status). |
| **Angular** | [features/administration/account-support-api.service.ts:56](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/account-support-api.service.ts#L56) |

**Request example**

```http
POST /api/v1/admin/users/27b570e5-f054-5bb5-afaa-2fc9dad25b9a/status HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review", "status": "active"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "26d9af88-d4a3-515b-a369-4161b5968113",
  "display_name": "Demo User",
  "status": "active",
  "is_admin": false,
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/role-assignments`

| Property | Details |
| --- | --- |
| **Purpose** | Appoint Admin. Allow an MFA-authenticated Super Admin to appoint an Admin. |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — AdminRoleInput |
| **Success** | 201 — application/json — ActionResult |
| **Declared errors** | 401, 403, 404, 409, 422, 429, 500, 503 — application/json — AccountSupportErrorResponse |
| **Backend** | [app/modules/identity/router.py:95](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/router.py#L95) (appoint_admin). |
| **Angular** | [features/administration/account-support-api.service.ts:63](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/account-support-api.service.ts#L63) |

**Request example**

```http
POST /api/v1/admin/role-assignments HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "reason": "Example reason for review",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "role": "admin"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "aa99af93-0077-507a-9d5b-c3a0963b22f5",
  "status": "active",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/users/{user_id}/admin-role/revoke`

| Property | Details |
| --- | --- |
| **Purpose** | Revoke Admin. Allow an MFA-authenticated Super Admin to revoke an Admin assignment. |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path user_id (required): string (uuid) |
| **Request body** | required; application/json — app__modules__identity__schemas__ReasonInput |
| **Success** | 201 — application/json — ActionResult |
| **Declared errors** | 401, 403, 404, 409, 422, 429, 500, 503 — application/json — AccountSupportErrorResponse |
| **Backend** | [app/modules/identity/router.py:109](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/identity/router.py#L109) (revoke_admin). |
| **Angular** | [features/administration/account-support-api.service.ts:71](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/account-support-api.service.ts#L71) |

**Request example**

```http
POST /api/v1/admin/users/27b570e5-f054-5bb5-afaa-2fc9dad25b9a/admin-role/revoke HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "aa99af93-0077-507a-9d5b-c3a0963b22f5",
  "status": "active",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.5 Organizations (8 operations)

#### `GET /api/v1/organizations`

| Property | Details |
| --- | --- |
| **Purpose** | Get Organizations |
| **Authentication** | FirebaseBearer. Design actor note: Authenticated human. |
| **Parameters** | query type (optional): (string; pattern="^(clinic\|hospital\|pharmacy\|laboratory\|other)$" \| null); query q (optional): (string; min length=1; max length=200 \| null); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — OrganizationPublicPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:48](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L48) (get_organizations). |
| **Angular** | [features/lab-upload-requests/services/lab-upload-request-api.service.ts:61](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/lab-upload-requests/services/lab-upload-request-api.service.ts#L61) |

**Request example**

```http
GET /api/v1/organizations?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "d67cd4a4-789e-53fe-b16e-d32f4f69692d",
      "name": "Demo entry",
      "type": "note"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/organizations`

| Property | Details |
| --- | --- |
| **Purpose** | Post Organization |
| **Authentication** | FirebaseBearer. Design actor note: Professional applicant. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — OrganizationInput |
| **Success** | 201 — application/json — OrganizationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:64](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L64) (post_organization). |
| **Angular** | No matching call site identified in this static review. |

**Request example**

```http
POST /api/v1/organizations HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"name": "Demo entry", "type": "clinic"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "ec60df32-324a-5a26-86f4-c50d49698e4f",
  "name": "Demo entry",
  "type": "note",
  "registration_ref": "DEMO-ORG-001",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/me/memberships`

| Property | Details |
| --- | --- |
| **Purpose** | Post Membership |
| **Authentication** | FirebaseBearer. Design actor note: Own professional account. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — MembershipInput |
| **Success** | 201 — application/json — MembershipRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:71](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L71) (post_membership). |
| **Angular** | [features/administration/organizations/organizations.service.ts:53](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/organizations/organizations.service.ts#L53) |

**Request example**

```http
POST /api/v1/me/memberships HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "role": "doctor"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a0481ae1-01c3-5daa-a3ba-00bbe97d06df",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "role": "patient",
  "status": "active",
  "verified_at": "2026-12-17T10:00:00Z",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/organizations`

| Property | Details |
| --- | --- |
| **Purpose** | Get Admin Organizations |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | query status (optional): (string; pattern="^(pending\|active\|suspended\|rejected\|inactive)$" \| null); query type (optional): (string; pattern="^(clinic\|hospital\|pharmacy\|laboratory\|other)$" \| null); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — OrganizationReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:76](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L76) (get_admin_organizations). |
| **Angular** | [features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts:59](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts#L59) |

**Request example**

```http
GET /api/v1/admin/organizations?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "ec60df32-324a-5a26-86f4-c50d49698e4f",
      "name": "Demo entry",
      "type": "note",
      "registration_ref": "DEMO-ORG-001",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z",
      "updated_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/organizations/{organization_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Admin Organization |
| **Authentication** | FirebaseBearer. |
| **Parameters** | path organization_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — OrganizationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:95](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L95) (get_admin_organization). |
| **Angular** | [features/administration/professional-applications/professional-applications.service.ts:194](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L194); [features/administration/organizations/organizations.service.ts:64](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/organizations/organizations.service.ts#L64) |

**Request example**

```http
GET /api/v1/admin/organizations/2552748a-1cbe-5705-81ae-d4afa51f5654 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "name": "Demo entry",
  "type": "note",
  "registration_ref": "DEMO-ORG-001",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/memberships`

| Property | Details |
| --- | --- |
| **Purpose** | Get Admin Memberships |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | query organization_id (optional): (string (uuid) \| null); query status (optional): (string; pattern="^(not_submitted\|pending\|approved\|rejected\|more_info_requested\|suspended)$" \| null); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MembershipReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:102](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L102) (get_admin_memberships). |
| **Angular** | [features/administration/organizations/organizations.service.ts:71](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/organizations/organizations.service.ts#L71) |

**Request example**

```http
GET /api/v1/admin/memberships?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "a0481ae1-01c3-5daa-a3ba-00bbe97d06df",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
      "role": "patient",
      "status": "active",
      "verified_at": "2026-12-17T10:00:00Z",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/organizations/{organization_id}/decision`

| Property | Details |
| --- | --- |
| **Purpose** | Post Organization Decision |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path organization_id (required): string (uuid) |
| **Request body** | required; application/json — OrganizationDecision |
| **Success** | 201 — application/json — OrganizationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:123](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L123) (post_organization_decision). |
| **Angular** | [features/administration/organizations/organizations.service.ts:79](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/organizations/organizations.service.ts#L79) |

**Request example**

```http
POST /api/v1/admin/organizations/2552748a-1cbe-5705-81ae-d4afa51f5654/decision HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"status": "active", "reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "ec60df32-324a-5a26-86f4-c50d49698e4f",
  "name": "Demo entry",
  "type": "note",
  "registration_ref": "DEMO-ORG-001",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/memberships/{membership_id}/decision`

| Property | Details |
| --- | --- |
| **Purpose** | Post Membership Decision |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path membership_id (required): string (uuid) |
| **Request body** | required; application/json — MembershipDecision |
| **Success** | 201 — application/json — MembershipRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/organizations/router.py:138](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/organizations/router.py#L138) (post_membership_decision). |
| **Angular** | [features/administration/organizations/organizations.service.ts:90](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/organizations/organizations.service.ts#L90) |

**Request example**

```http
POST /api/v1/admin/memberships/7224247d-a6e1-5147-8ede-840f5b4c409f/decision HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"status": "approved", "reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a0481ae1-01c3-5daa-a3ba-00bbe97d06df",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "role": "patient",
  "status": "active",
  "verified_at": "2026-12-17T10:00:00Z",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.6 Verification (7 operations)

#### `PUT /api/v1/me/professional-profile`

| Property | Details |
| --- | --- |
| **Purpose** | Put Professional Profile |
| **Authentication** | FirebaseBearer. Design actor note: Own professional account. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — ProfessionalProfileInput |
| **Success** | 200 — application/json — ProfessionalProfileRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:51](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L51) (put_professional_profile). |
| **Angular** | [features/professional-verification/professional-verification.service.ts:42](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L42) |

**Request example**

```http
PUT /api/v1/me/professional-profile HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "role": "doctor",
  "registration_number": "DEMO-REG-001",
  "workplace": "example"
}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "role": "doctor",
  "doctor_reference": "DEMO-DOCTOR-REFERENCE",
  "registration_number": "DEMO-REG-001",
  "workplace": "example",
  "qualifications": "example",
  "specialty": "example",
  "verification_status": "example",
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/verification-applications`

| Property | Details |
| --- | --- |
| **Purpose** | Post Verification Application |
| **Authentication** | FirebaseBearer. Design actor note: Own professional account. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — VerificationApplicationInput |
| **Success** | 201 — application/json — VerificationApplicationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:58](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L58) (post_verification_application). |
| **Angular** | [features/professional-verification/professional-verification.service.ts:58](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L58) |

**Request example**

```http
POST /api/v1/verification-applications HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "role": "doctor",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "registration_number": "DEMO-REG-001",
  "evidence_document_ids": ["5286b19b-6cef-5485-aa5d-b046eb890c90"]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "af78a47f-9a96-5a91-8a29-e872b0196452",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "role": "doctor",
  "registration_number": "DEMO-REG-001",
  "status": "active",
  "submitted_at": "2026-12-17T10:00:00Z",
  "reviewed_by": null,
  "reviewed_at": null,
  "review_reason": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/verification-applications`

| Property | Details |
| --- | --- |
| **Purpose** | Get My Verification Applications |
| **Authentication** | FirebaseBearer. Design actor note: Own account. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VerificationApplicationsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:69](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L69) (get_my_verification_applications). |
| **Angular** | [features/professional-verification/professional-verification.service.ts:62](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L62) |

**Request example**

```http
GET /api/v1/me/verification-applications?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "af78a47f-9a96-5a91-8a29-e872b0196452",
      "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "role": "doctor",
      "registration_number": "DEMO-REG-001",
      "status": "active",
      "submitted_at": "2026-12-17T10:00:00Z",
      "reviewed_by": null,
      "reviewed_at": null,
      "review_reason": "example"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/verification-applications`

| Property | Details |
| --- | --- |
| **Purpose** | Get Verification Review Queue |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; max length=200 \| null); query role (optional): (string; max length=200 \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VerificationApplicationsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:80](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L80) (get_verification_review_queue). |
| **Angular** | [features/administration/professional-applications/professional-applications.service.ts:167](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L167); [features/administration/admin-dashboard/admin-dashboard.service.ts:85](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/admin-dashboard/admin-dashboard.service.ts#L85) |

**Request example**

```http
GET /api/v1/admin/verification-applications?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "af78a47f-9a96-5a91-8a29-e872b0196452",
      "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "role": "doctor",
      "registration_number": "DEMO-REG-001",
      "status": "active",
      "submitted_at": "2026-12-17T10:00:00Z",
      "reviewed_by": null,
      "reviewed_at": null,
      "review_reason": "example"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/verification-applications/{application_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Verification Application |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | path application_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VerificationApplicationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:102](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L102) (get_verification_application). |
| **Angular** | [features/administration/professional-applications/professional-applications.service.ts:182](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L182) |

**Request example**

```http
GET /api/v1/admin/verification-applications/faea30b0-9363-5ff0-a100-5448725d51e5 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "faea30b0-9363-5ff0-a100-5448725d51e5",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "role": "doctor",
  "registration_number": "DEMO-REG-001",
  "status": "active",
  "submitted_at": "2026-12-17T10:00:00Z",
  "reviewed_by": null,
  "reviewed_at": null,
  "review_reason": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/verification-applications/{application_id}/decision`

| Property | Details |
| --- | --- |
| **Purpose** | Post Verification Decision |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | path application_id (required): string (uuid) |
| **Request body** | required; application/json — VerificationDecisionInput |
| **Success** | 201 — application/json — VerificationApplicationRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:113](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L113) (post_verification_decision). |
| **Angular** | [features/administration/professional-applications/professional-applications.service.ts:141](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L141) |

**Request example**

```http
POST /api/v1/admin/verification-applications/faea30b0-9363-5ff0-a100-5448725d51e5/decision HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"status": "approved", "reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "af78a47f-9a96-5a91-8a29-e872b0196452",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "role": "doctor",
  "registration_number": "DEMO-REG-001",
  "status": "active",
  "submitted_at": "2026-12-17T10:00:00Z",
  "reviewed_by": null,
  "reviewed_at": null,
  "review_reason": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/verification-applications/{application_id}/decisions`

| Property | Details |
| --- | --- |
| **Purpose** | Get Verification Decision History |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | path application_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VerificationDecisionsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/verification/router.py:129](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/verification/router.py#L129) (get_verification_decision_history). |
| **Angular** | [features/administration/professional-applications/professional-applications.service.ts:189](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L189) |

**Request example**

```http
GET /api/v1/admin/verification-applications/faea30b0-9363-5ff0-a100-5448725d51e5/decisions?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "b69c7153-be4a-5f43-b09e-489d9542a399",
      "application_id": "faea30b0-9363-5ff0-a100-5448725d51e5",
      "reviewer_user_id": "94c1f90f-2db6-5178-8015-1c2a9d69202b",
      "decision": "example",
      "reason": "Example reason for review",
      "decided_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.7 Doctor Qr (2 operations)

#### `GET /api/v1/me/doctor-qr`

| Property | Details |
| --- | --- |
| **Purpose** | Get My Doctor Qr |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — DoctorQrRead |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/modules/profiles/doctor_qr/router.py:21](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/doctor_qr/router.py#L21) (get_my_doctor_qr). |
| **Angular** | [features/doctor-identity/doctor-identity.service.ts:23](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctor-identity/doctor-identity.service.ts#L23) |

**Request example**

```http
GET /api/v1/me/doctor-qr HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{"doctor_reference": "DEMO-DOCTOR-REFERENCE", "qr_payload": "example"}
```

**Error response example — 401 Unauthorized**

Representative missing-credential error from authentication dependency.

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "AUTHENTICATION_REQUIRED",
  "message": "Authentication is required.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/doctor-qr/resolve`

| Property | Details |
| --- | --- |
| **Purpose** | Resolve Doctor Qr |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — DoctorQrResolveRequest |
| **Success** | 200 — application/json — app__modules__profiles__doctor_qr__schemas__ProfessionalIdentity |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/profiles/doctor_qr/router.py:31](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/profiles/doctor_qr/router.py#L31) (resolve_doctor_qr). |
| **Angular** | [features/doctor-identity/doctor-identity.service.ts:27](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctor-identity/doctor-identity.service.ts#L27); [features/patients/pages/patient-doctor-access/access-grants-api.service.ts:50](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-doctor-access/access-grants-api.service.ts#L50) |

**Request example**

```http
POST /api/v1/doctor-qr/resolve HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"doctor_reference": "DEMO-DOCTOR-REFERENCE"}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "role": "doctor",
  "display_name": "Demo User",
  "verification_status": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.8 Consent (3 operations)

Patient grants selected doctor access with valid organization, approved membership and expiry; revocation affects subsequent requests. Organization_id is nullable in schema but required by the business rule.

---

#### `POST /api/v1/access-grants`

| Property | Details |
| --- | --- |
| **Purpose** | Create Access Grant |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — GrantInput |
| **Success** | 201 — application/json — GrantDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — GrantErrorResponse |
| **Backend** | [app/modules/consent/router.py:78](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consent/router.py#L78) (create_access_grant). |
| **Angular** | [features/patients/pages/patient-doctor-access/access-grants-api.service.ts:60](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-doctor-access/access-grants-api.service.ts#L60) |

**Request example**

```http
POST /api/v1/access-grants HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "doctor_reference": "DEMO-DOCTOR-REFERENCE",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "categories": ["prescriptions"],
  "duration_hours": 24,
  "allow_consultation": true
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "grant": {
    "id": "379ec5a4-1b59-56fa-9583-21f5998a655e",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "professional_user_id": "c60036f8-fc2e-5c71-9c81-3978177c1a1e",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "allow_consultation": true,
    "status": "active",
    "starts_at": "2026-12-17T10:00:00Z",
    "expires_at": "2026-12-18T10:00:00Z",
    "revoked_at": null,
    "created_at": "2026-12-17T10:00:00Z"
  },
  "categories": ["prescriptions"]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/access-grants`

| Property | Details |
| --- | --- |
| **Purpose** | List My Access Grants |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; allowed: ["active", "expired", "revoked"] \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — GrantDetailPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — GrantErrorResponse |
| **Backend** | [app/modules/consent/router.py:87](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consent/router.py#L87) (list_my_access_grants). |
| **Angular** | [features/patients/pages/patient-doctor-access/access-grants-api.service.ts:64](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-doctor-access/access-grants-api.service.ts#L64); [features/medical-records/services/clinical-record-api.service.ts:160](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medical-records/services/clinical-record-api.service.ts#L160) |

**Request example**

```http
GET /api/v1/me/access-grants?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "grant": {
        "id": "379ec5a4-1b59-56fa-9583-21f5998a655e",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "professional_user_id": "c60036f8-fc2e-5c71-9c81-3978177c1a1e",
        "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
        "allow_consultation": true,
        "status": "active",
        "starts_at": "2026-12-17T10:00:00Z",
        "expires_at": "2026-12-18T10:00:00Z",
        "revoked_at": null,
        "created_at": "2026-12-17T10:00:00Z"
      },
      "categories": ["prescriptions"]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/access-grants/{grant_id}/revoke`

| Property | Details |
| --- | --- |
| **Purpose** | Revoke Access Grant |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path grant_id (required): string (uuid) |
| **Request body** | required; application/json — GrantRevokeInput |
| **Success** | 201 — application/json — GrantDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — GrantErrorResponse |
| **Backend** | [app/modules/consent/router.py:94](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consent/router.py#L94) (revoke_access_grant). |
| **Angular** | [features/patients/pages/patient-doctor-access/access-grants-api.service.ts:68](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-doctor-access/access-grants-api.service.ts#L68) |

**Request example**

```http
POST /api/v1/access-grants/cb747d2c-d155-5f68-8be2-c9ba051094cb/revoke HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "grant": {
    "id": "379ec5a4-1b59-56fa-9583-21f5998a655e",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "professional_user_id": "c60036f8-fc2e-5c71-9c81-3978177c1a1e",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "allow_consultation": true,
    "status": "revoked",
    "starts_at": "2026-12-17T10:00:00Z",
    "expires_at": "2026-12-18T10:00:00Z",
    "revoked_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "categories": ["prescriptions"]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.9 Consultations (4 operations)

#### `GET /api/v1/me/patient-queue`

| Property | Details |
| --- | --- |
| **Purpose** | Get Patient Queue |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — QueueEntryPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ConsultationErrorResponse |
| **Backend** | [app/modules/consultations/router.py:93](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consultations/router.py#L93) (get_patient_queue). |
| **Angular** | [features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts:31](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts#L31) |

**Request example**

```http
GET /api/v1/me/patient-queue?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "patient": {
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "display_name": "Demo User"
      },
      "grant_id": "cb747d2c-d155-5f68-8be2-c9ba051094cb",
      "categories": ["prescriptions"],
      "expires_at": "2026-12-18T10:00:00Z",
      "allow_consultation": true
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/consultations`

| Property | Details |
| --- | --- |
| **Purpose** | Post Consultation |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — ConsultationInput |
| **Success** | 201 — application/json — ConsultationsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ConsultationErrorResponse |
| **Backend** | [app/modules/consultations/router.py:102](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consultations/router.py#L102) (post_consultation). |
| **Angular** | [features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts:34](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts#L34) |

**Request example**

```http
POST /api/v1/consultations HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"grant_id": "cb747d2c-d155-5f68-8be2-c9ba051094cb"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a805d790-0e48-56ec-be59-ef4b90f5b28f",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "grant_id": "cb747d2c-d155-5f68-8be2-c9ba051094cb",
  "started_at": "2026-12-17T10:00:00Z",
  "ended_at": null,
  "summary": "Example summary"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/consultations`

| Property | Details |
| --- | --- |
| **Purpose** | Get Patient Consultations |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ConsultationsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ConsultationErrorResponse |
| **Backend** | [app/modules/consultations/router.py:119](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consultations/router.py#L119) (get_patient_consultations). |
| **Angular** | [features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts:43](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts#L43) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/consultations?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "a805d790-0e48-56ec-be59-ef4b90f5b28f",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "grant_id": "cb747d2c-d155-5f68-8be2-c9ba051094cb",
      "started_at": "2026-12-17T10:00:00Z",
      "ended_at": null,
      "summary": "Example summary"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/consultations/{consultation_id}/end`

| Property | Details |
| --- | --- |
| **Purpose** | Post Consultation End |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path consultation_id (required): string (uuid) |
| **Request body** | required; application/json — ConsultationEnd |
| **Success** | 201 — application/json — ConsultationsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ConsultationErrorResponse |
| **Backend** | [app/modules/consultations/router.py:138](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/consultations/router.py#L138) (post_consultation_end). |
| **Angular** | [features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts:37](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts#L37) |

**Request example**

```http
POST /api/v1/consultations/3874a42d-267f-555a-b379-50f8f9955a89/end HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"summary": "Example summary"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a805d790-0e48-56ec-be59-ef4b90f5b28f",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "grant_id": "cb747d2c-d155-5f68-8be2-c9ba051094cb",
  "started_at": "2026-12-17T10:00:00Z",
  "ended_at": null,
  "summary": "Example summary"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.10 Clinical Records (8 operations)

Patient-owned corrections and professional records preserve source and history. A patient may request a correction to professional data without directly overwriting it.

---

#### `GET /api/v1/patients/{patient_id}/clinical-records`

| Property | Details |
| --- | --- |
| **Purpose** | List Clinical Records. List permitted typed records, retaining original source and status. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; max=2147483647; default=1; query page_size (optional): integer; min=1; max=100; default=20; query type (optional): (string; allowed: ["condition", "diagnosis", "allergy", "note"] \| null); query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ClinicalRecordReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:89](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L89) (list_clinical_records). |
| **Angular** | [features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts:61](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/doctors/pages/doctor-patient-queue/doctor-patient-queue-api.service.ts#L61); [features/medical-records/services/clinical-record-api.service.ts:77](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medical-records/services/clinical-record-api.service.ts#L77) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/clinical-records?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "f95fade3-175f-5d03-b044-2e6905bc4ef9",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "type": "condition",
      "title": "Demo clinical record",
      "source": "patient",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "status": "active",
      "recorded_at": "2026-12-17T10:00:00Z",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/clinical-records`

| Property | Details |
| --- | --- |
| **Purpose** | Post Clinical Record. Append a patient entry or an authorized doctor's consultation entry. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | required; application/json — ClinicalInput |
| **Success** | 201 — application/json — ClinicalRecordRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:111](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L111) (post_clinical_record). |
| **Angular** | [features/medical-records/services/clinical-record-api.service.ts:149](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medical-records/services/clinical-record-api.service.ts#L149) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/clinical-records HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "type": "condition",
  "title": "Demo clinical record",
  "recorded_at": "2026-12-17T10:00:00Z"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "7812c3e9-eef6-5ada-8c9d-70048c2a7aaf",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "type": "condition",
  "title": "Demo clinical record",
  "source": "patient",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "status": "active",
  "recorded_at": "2026-12-17T10:00:00Z",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/clinical-records/{record_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Clinical Record. Read one record only after current category authorization. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path record_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ClinicalRecordRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:128](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L128) (get_clinical_record). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:268](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L268) |

**Request example**

```http
GET /api/v1/clinical-records/f2422d6f-a581-5c13-9eb3-b867c8f7753c HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "f2422d6f-a581-5c13-9eb3-b867c8f7753c",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "type": "condition",
  "title": "Demo clinical record",
  "source": "patient",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "status": "active",
  "recorded_at": "2026-12-17T10:00:00Z",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/clinical-records/{record_id}/versions`

| Property | Details |
| --- | --- |
| **Purpose** | Post Clinical Record Version. Append a corrected version while retaining the original record and source. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for own self-reported record; Verified Doctor: current category grant; clinical writes also require patient-approved consultation for own authored record. |
| **Parameters** | path record_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — ClinicalVersionInput |
| **Success** | 201 — application/json — ClinicalRecordRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:136](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L136) (post_clinical_record_version). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:321](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L321) |

**Request example**

```http
POST /api/v1/clinical-records/f2422d6f-a581-5c13-9eb3-b867c8f7753c/versions HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "type": "condition",
  "title": "Demo clinical record",
  "recorded_at": "2026-12-17T10:00:00Z",
  "reason": "Example reason for review"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "7812c3e9-eef6-5ada-8c9d-70048c2a7aaf",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "type": "condition",
  "title": "Demo clinical record",
  "source": "patient",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "status": "active",
  "recorded_at": "2026-12-17T10:00:00Z",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/clinical-records/{record_id}/history`

| Property | Details |
| --- | --- |
| **Purpose** | Get Clinical Record History. Read the complete linked version lineage for any record in it. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path record_id (required): string (uuid); query page (optional): integer; min=1; max=2147483647; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ClinicalRecordReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:162](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L162) (get_clinical_record_history). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:261](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L261) |

**Request example**

```http
GET /api/v1/clinical-records/f2422d6f-a581-5c13-9eb3-b867c8f7753c/history?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "f95fade3-175f-5d03-b044-2e6905bc4ef9",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "type": "condition",
      "title": "Demo clinical record",
      "source": "patient",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "status": "active",
      "recorded_at": "2026-12-17T10:00:00Z",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/clinical-records/{record_id}/correction-requests`

| Property | Details |
| --- | --- |
| **Purpose** | Post Clinical Correction Request. Let a patient flag an active professional record without changing it. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path record_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — app__modules__clinical_records__schemas__ReasonInput |
| **Success** | 201 — application/json — RecordCorrectionsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:180](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L180) (post_clinical_correction_request). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:305](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L305) |

**Request example**

```http
POST /api/v1/clinical-records/f2422d6f-a581-5c13-9eb3-b867c8f7753c/correction-requests HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "ee8299fb-0e3b-54d4-84bd-eb49c7f61e6d",
  "requested_by": "2694e95e-d53b-54e3-bce8-18ed31021934",
  "reason": "Example reason for review",
  "request_status": "open",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/clinical-records/{record_id}/correction-requests`

| Property | Details |
| --- | --- |
| **Purpose** | Get Clinical Correction Requests. List requests for the patient or the verified original author. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or original author Doctor. |
| **Parameters** | path record_id (required): string (uuid); query page (optional): integer; min=1; max=2147483647; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — RecordCorrectionsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:206](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L206) (get_clinical_correction_requests). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:265](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L265) |

**Request example**

```http
GET /api/v1/clinical-records/f2422d6f-a581-5c13-9eb3-b867c8f7753c/correction-requests?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "ee8299fb-0e3b-54d4-84bd-eb49c7f61e6d",
      "requested_by": "2694e95e-d53b-54e3-bce8-18ed31021934",
      "reason": "Example reason for review",
      "request_status": "open",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/correction-requests/{correction_id}/decision`

| Property | Details |
| --- | --- |
| **Purpose** | Post Clinical Correction Decision. Record the original doctor's decision without replacing the original row. |
| **Authentication** | FirebaseBearer. Design actor note: Original author Doctor with active consent. |
| **Parameters** | path correction_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — CorrectionDecision |
| **Success** | 201 — application/json — RecordCorrectionsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalErrorResponse |
| **Backend** | [app/modules/clinical_records/router.py:224](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/clinical_records/router.py#L224) (post_clinical_correction_decision). |
| **Angular** | [features/clinical-corrections/clinical-corrections.ts:308](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/clinical-corrections/clinical-corrections.ts#L308) |

**Request example**

```http
POST /api/v1/correction-requests/9816d88d-3f4a-5562-b970-1c8d35259e04/decision HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"request_status": "rejected", "reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "ee8299fb-0e3b-54d4-84bd-eb49c7f61e6d",
  "requested_by": "2694e95e-d53b-54e3-bce8-18ed31021934",
  "reason": "Example reason for review",
  "request_status": "open",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.11 Prescriptions (26 operations)

Patient OCR/drafts are owned, editable and unconfirmed until explicit confirmation. Doctor issue requires current grant and consultation context; patient-source data does not become dispensable by confirmation. Review, renewal and version actions preserve lineage. PDF is generated on demand after authorization.

---

#### `POST /api/v1/prescriptions/{prescription_id}/confirm`

| Property | Details |
| --- | --- |
| **Purpose** | Confirm patient-added draft for personal use. After reviewing the saved items, the owning patient explicitly confirms the draft. No body or query parameters. Source remains patient and confirmation does not grant clinical verification or dispensing permission. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path prescription_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:56](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L56) (confirm_patient_prescription). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:92](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L92) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/confirm HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "active",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `PUT /api/v1/prescriptions/{prescription_id}/draft`

| Property | Details |
| --- | --- |
| **Purpose** | Update Prescription Draft. Replace an owned draft prescription using optimistic concurrency. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or owner Doctor. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (required): string |
| **Request body** | required; application/json — PrescriptionInput |
| **Success** | 200 — application/json — PrescriptionDetail |
| **Declared errors** | 403, 404, 409, 422 — no response body schema declared |
| **Backend** | [app/modules/prescriptions/router.py:193](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L193) (update_prescription_draft). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:84](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L84) |

**Request example**

```http
PUT /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/draft HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "draft",
    "issued_at": null,
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `DELETE /api/v1/prescriptions/{prescription_id}/draft`

| Property | Details |
| --- | --- |
| **Purpose** | Delete Prescription Draft |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or owner Doctor. |
| **Parameters** | path prescription_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 204 — no response body schema declared |
| **Declared errors** | 403, 404, 409 — no response body schema declared; 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:387](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L387) (delete_prescription_draft). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:133](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L133) |

**Request example**

```http
DELETE /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/draft HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 204 No Content
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

No response body.

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/prescriptions`

| Property | Details |
| --- | --- |
| **Purpose** | Get Patient Prescriptions |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; pattern="^(draft\|active\|completed\|discontinued\|cancelled\|superseded)$" \| null); query source (optional): (string; pattern="^(patient\|doctor\|approved_external_system)$" \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionDetailPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:241](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L241) (get_patient_prescriptions). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:26](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L26) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/prescriptions?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "prescription": {
        "id": "4d534827-67b7-51ec-bc23-b327bb836645",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "consultation_id": null,
        "prescriber_user_id": null,
        "source": "patient",
        "claimed_prescriber": "example",
        "review_status": "not_reviewed",
        "reviewed_by": null,
        "reviewed_at": null,
        "status": "active",
        "issued_at": null,
        "starts_on": "2026-12-17",
        "ends_on": "2026-12-18",
        "previous_prescription_id": null,
        "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
        "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
        "created_at": "2026-12-17T10:00:00Z",
        "updated_at": "2026-12-17T10:00:00Z",
        "version": 1,
        "status_reason": null
      },
      "items": [
        {
          "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
          "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
          "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
          "medicine_name_snapshot": "Sample medicine",
          "strength": "Example strength",
          "dose_text": "Example dose text",
          "route": "oral",
          "frequency": "daily",
          "duration_days": 1,
          "instructions": "example",
          "quantity": "1",
          "quantity_unit": "tablet",
          "is_prn": false,
          "suggested_reminder_times": ["08:00:00"],
          "created_at": "2026-12-17T10:00:00Z"
        }
      ],
      "reviews": [
        {
          "id": "08e0862c-146d-5acc-ab66-e1933931418f",
          "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
          "reviewer_user_id": "94c1f90f-2db6-5178-8015-1c2a9d69202b",
          "outcome": "reviewed",
          "notes": "Illustrative example",
          "reviewed_at": "2026-12-17T10:00:00Z"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/prescriptions`

| Property | Details |
| --- | --- |
| **Purpose** | Create Patient Prescription |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | required; application/json — PrescriptionCreateInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 403, 422 — no response body schema declared |
| **Backend** | [app/modules/prescriptions/router.py:361](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L361) (create_patient_prescription). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:66](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L66) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/prescriptions HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "4d534827-67b7-51ec-bc23-b327bb836645",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "draft",
    "issued_at": null,
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "4d534827-67b7-51ec-bc23-b327bb836645",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescriptions/{prescription_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Prescription |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionDetail |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:280](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L280) (get_prescription). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:32](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L32) |

**Request example**

```http
GET /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "active",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescriptions/{prescription_id}/pdf`

| Property | Details |
| --- | --- |
| **Purpose** | Export prescription as PDF. Patient: own record or Verified Doctor: current prescriptions-category grant. This is a read operation and does not require an active consultation. Generates the current authorized projection on demand without storing a duplicate PDF. Characters outside WinAnsi appear as explicit Unicode code points until a Unicode font is provided. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current prescriptions-category grant; active consultation is not required for this read operation. |
| **Parameters** | path prescription_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/pdf — string (binary) ; headers: Content-Disposition, Cache-Control, X-Content-Type-Options |
| **Declared errors** | 401, 403, 404, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:299](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L299) (export_prescription_pdf). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:38](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L38) |

**Request example**

```http
GET /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/pdf HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/pdf
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/pdf
Content-Disposition: attachment; filename="sample.pdf"
Cache-Control: no-store
X-Content-Type-Options: nosniff

<PDF bytes>
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/issue`

| Property | Details |
| --- | --- |
| **Purpose** | Issue Doctor Prescription |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); query expected_version (optional): (integer; min=1 \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionDetail |
| **Declared errors** | 403, 404, 409, 422 — no response body schema declared |
| **Concurrency** | expected_version is optional in both schema and service; Angular supplies the reviewed draft version to detect changes. |
| **Backend** | [app/modules/prescriptions/router.py:412](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L412) (issue_doctor_prescription). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:99](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L99) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/issue?expected_version=1 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": "3874a42d-267f-555a-b379-50f8f9955a89",
    "prescriber_user_id": "d8fb73cb-5e41-5dd3-bad9-cab38b8e112a",
    "source": "doctor",
    "claimed_prescriber": "example",
    "review_status": "not_applicable",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "active",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/reviews`

| Property | Details |
| --- | --- |
| **Purpose** | Review patient-added evidence. Verified doctors with a current prescriptions category grant may review confirmed patient-added evidence during an active patient-approved consultation. The review is append-only, preserves the patient source, and never issues an order or authorizes dispensing. A required Idempotency-Key safely replays retries; use a new key for a follow-up review. |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor: current prescriptions category grant and active patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — PrescriptionReviewInput |
| **Success** | 201 — application/json — PrescriptionReviewsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:468](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L468) (review_patient_prescription_evidence). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:72](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L72) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/reviews HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"outcome": "reviewed"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "5b954ad6-75cf-5891-9fbd-f58e43592e30",
  "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
  "reviewer_user_id": "94c1f90f-2db6-5178-8015-1c2a9d69202b",
  "outcome": "reviewed",
  "reviewed_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/prescription-ocr-jobs`

| Property | Details |
| --- | --- |
| **Purpose** | Start printed English prescription OCR. Patient: own record only. Starts an offline OCR job for an active, patient-owned prescription document detected as PDF, JPEG or PNG. Handwriting is unsupported. OCR output is untrusted and requires patient review; it never verifies, issues or authorizes dispensing. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path patient_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — PrescriptionOcrJobInput |
| **Success** | 202 — application/json — PrescriptionOcrJobRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:520](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L520) (create_prescription_ocr_job). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:190](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L190) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/prescription-ocr-jobs HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14"}
```

**Success response example**

```http
HTTP/1.1 202 Accepted
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "9cb4c613-2c89-557e-b2fd-5dcc7162931b",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
  "status": "queued",
  "extracted_fields": null,
  "attempt_count": 0,
  "error_code": null,
  "resulting_prescription_id": null,
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/prescription-ocr-jobs`

| Property | Details |
| --- | --- |
| **Purpose** | List own prescription OCR jobs. Patient owner only. Filters by job status and supports bounded pagination. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; pattern="^(queued\|processing\|ready_for_review\|failed\|draft_created)$" \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionOcrJobReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:556](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L556) (list_prescription_ocr_jobs). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:148](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L148) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/prescription-ocr-jobs?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "9cb4c613-2c89-557e-b2fd-5dcc7162931b",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
      "status": "queued",
      "extracted_fields": {},
      "attempt_count": 0,
      "error_code": null,
      "resulting_prescription_id": "ac68986b-a34f-585d-99d7-2f8e2304eee2",
      "created_at": "2026-12-17T10:00:00Z",
      "updated_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescription-ocr-jobs/{job_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Read OCR state and extracted draft fields. Only the owning patient can read job metadata or extracted fields. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path job_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionOcrJobRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:589](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L589) (read_prescription_ocr_job). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:159](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L159) |

**Request example**

```http
GET /api/v1/prescription-ocr-jobs/a033edaf-a819-5d47-8d65-3a602d5acde5 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a033edaf-a819-5d47-8d65-3a602d5acde5",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
  "status": "queued",
  "extracted_fields": {},
  "attempt_count": 0,
  "error_code": null,
  "resulting_prescription_id": "ac68986b-a34f-585d-99d7-2f8e2304eee2",
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescription-ocr-jobs/{job_id}/retry`

| Property | Details |
| --- | --- |
| **Purpose** | Retry a failed prescription OCR job. The owning patient can queue a failed job again while it is below the configured total-attempt limit. The retained original file is reused. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path job_id (required): string (uuid) |
| **Request body** | required; application/json — PrescriptionOcrRetryInput |
| **Success** | 202 — application/json — PrescriptionOcrJobRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:613](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L613) (retry_prescription_ocr_job). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:205](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L205) |

**Request example**

```http
POST /api/v1/prescription-ocr-jobs/a033edaf-a819-5d47-8d65-3a602d5acde5/retry HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 202 Accepted
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "9cb4c613-2c89-557e-b2fd-5dcc7162931b",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
  "status": "queued",
  "extracted_fields": null,
  "attempt_count": 0,
  "error_code": null,
  "resulting_prescription_id": null,
  "created_at": "2026-12-17T10:00:00Z",
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/prescription-ocr-jobs/{job_id}/draft`

| Property | Details |
| --- | --- |
| **Purpose** | Save patient-reviewed OCR fields as a prescription draft. The owning patient submits reviewed/corrected fields for a review-ready job. The resulting prescription remains patient-source and unconfirmed; explicit patient confirmation remains a separate action. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path patient_id (required): string (uuid); path job_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — PrescriptionOcrDraftInput |
| **Success** | 201 — application/json — PrescriptionOcrDraftCreated |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/router.py:645](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L645) (create_prescription_ocr_draft). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:264](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L264) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/prescription-ocr-jobs/a033edaf-a819-5d47-8d65-3a602d5acde5/draft HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "job": {
    "id": "9cb4c613-2c89-557e-b2fd-5dcc7162931b",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "status": "draft_created",
    "extracted_fields": {},
    "attempt_count": 0,
    "error_code": null,
    "resulting_prescription_id": "4d534827-67b7-51ec-bc23-b327bb836645",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  },
  "prescription": {
    "prescription": {
      "id": "4d534827-67b7-51ec-bc23-b327bb836645",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "consultation_id": null,
      "prescriber_user_id": null,
      "source": "patient",
      "claimed_prescriber": "example",
      "review_status": "not_reviewed",
      "reviewed_by": null,
      "reviewed_at": null,
      "status": "active",
      "issued_at": null,
      "starts_on": "2026-12-17",
      "ends_on": "2026-12-18",
      "previous_prescription_id": null,
      "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
      "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
      "created_at": "2026-12-17T10:00:00Z",
      "updated_at": "2026-12-17T10:00:00Z",
      "version": 1,
      "status_reason": null
    },
    "items": [
      {
        "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
        "medicine_name_snapshot": "Sample medicine",
        "strength": "Example strength",
        "dose_text": "Example dose text",
        "route": "oral",
        "frequency": "daily",
        "duration_days": 1,
        "instructions": "example",
        "quantity": "1",
        "quantity_unit": "tablet",
        "is_prn": false,
        "suggested_reminder_times": ["08:00:00"],
        "created_at": "2026-12-17T10:00:00Z"
      }
    ],
    "reviews": [
      {
        "id": "08e0862c-146d-5acc-ab66-e1933931418f",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "reviewer_user_id": "94c1f90f-2db6-5178-8015-1c2a9d69202b",
        "outcome": "reviewed",
        "notes": "Illustrative example",
        "reviewed_at": "2026-12-17T10:00:00Z"
      }
    ]
  }
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/versions`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription version |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for patient-source versions only; Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionVersionInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:724](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L724) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/versions HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{
  "reason": "Example reason for review",
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "draft",
    "issued_at": null,
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/renewals`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription renewal |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for patient-source versions only; Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionVersionInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:724](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L724) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/renewals HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{
  "reason": "Example reason for review",
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "draft",
    "issued_at": null,
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/reissues`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription reissue |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for patient-source versions only; Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionVersionInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:724](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L724) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/reissues HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{
  "reason": "Example reason for review",
  "claimed_prescriber": "example",
  "starts_on": "2026-12-17",
  "ends_on": "2026-12-18",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "draft",
    "issued_at": null,
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/cancel`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription cancel |
| **Authentication** | FirebaseBearer. Design actor note: Owner Doctor with current consultation permission; Patient only for own patient-source personal record. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionReasonInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:750](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L750) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/cancel HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "cancelled",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/discontinue`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription discontinue |
| **Authentication** | FirebaseBearer. Design actor note: Owner Doctor with current consultation permission; Patient only for own patient-source personal record. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionReasonInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:750](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L750) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/discontinue HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "discontinued",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/complete`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription complete |
| **Authentication** | FirebaseBearer. Design actor note: Owner Doctor with current consultation permission; Patient only for own patient-source personal record. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionReasonInput |
| **Success** | 201 — application/json — PrescriptionDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:750](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L750) (endpoint). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L117) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/complete HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription": {
    "id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "consultation_id": null,
    "prescriber_user_id": null,
    "source": "patient",
    "claimed_prescriber": "example",
    "review_status": "not_reviewed",
    "reviewed_by": null,
    "reviewed_at": null,
    "status": "completed",
    "issued_at": "2026-12-17T10:00:00Z",
    "starts_on": "2026-12-17",
    "ends_on": "2026-12-18",
    "previous_prescription_id": null,
    "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z",
    "version": 1,
    "status_reason": null
  },
  "items": [
    {
      "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
      "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
      "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "instructions": "example",
      "quantity": "1",
      "quantity_unit": "tablet",
      "is_prn": false,
      "suggested_reminder_times": ["08:00:00"],
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "reviews": []
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescriptions/{prescription_id}/history`

| Property | Details |
| --- | --- |
| **Purpose** | Get Prescription History |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path prescription_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PrescriptionDetailPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:802](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L802) (get_prescription_history). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:106](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L106) |

**Request example**

```http
GET /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/history?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "prescription": {
        "id": "4d534827-67b7-51ec-bc23-b327bb836645",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "consultation_id": null,
        "prescriber_user_id": null,
        "source": "patient",
        "claimed_prescriber": "example",
        "review_status": "not_reviewed",
        "reviewed_by": null,
        "reviewed_at": null,
        "status": "active",
        "issued_at": null,
        "starts_on": "2026-12-17",
        "ends_on": "2026-12-18",
        "previous_prescription_id": null,
        "original_document_id": "e69d8346-1f49-59e9-9eab-54d7df8f9c14",
        "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
        "created_at": "2026-12-17T10:00:00Z",
        "updated_at": "2026-12-17T10:00:00Z",
        "version": 1,
        "status_reason": null
      },
      "items": [
        {
          "id": "94c44dcd-45c3-540c-81db-c417cfb9485d",
          "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
          "medicine_id": "2295facc-7bbd-596e-aa7c-bf31fa7d4d8e",
          "medicine_name_snapshot": "Sample medicine",
          "strength": "Example strength",
          "dose_text": "Example dose text",
          "route": "oral",
          "frequency": "daily",
          "duration_days": 1,
          "instructions": "example",
          "quantity": "1",
          "quantity_unit": "tablet",
          "is_prn": false,
          "suggested_reminder_times": ["08:00:00"],
          "created_at": "2026-12-17T10:00:00Z"
        }
      ],
      "reviews": [
        {
          "id": "08e0862c-146d-5acc-ab66-e1933931418f",
          "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
          "reviewer_user_id": "94c1f90f-2db6-5178-8015-1c2a9d69202b",
          "outcome": "reviewed",
          "notes": "Illustrative example",
          "reviewed_at": "2026-12-17T10:00:00Z"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescriptions/{prescription_id}/discard`

| Property | Details |
| --- | --- |
| **Purpose** | Discard an owned unissued linked prescription draft. Retain the cancelled draft, items, reasons and audit; leave its predecessor unchanged. Owner cleanup only, with no clinical patient data in the result. |
| **Authentication** | FirebaseBearer. |
| **Parameters** | path prescription_id (required): string (uuid); header If-Match (optional): (string \| null) |
| **Request body** | required; application/json — PrescriptionReasonInput |
| **Success** | 201 — application/json — PrescriptionDraftDiscardRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ClinicalWriteErrorResponse |
| **Concurrency** | If-Match is optional; when supplied, the backend validates the positive version and rejects stale versions. Angular supplies the current version. |
| **Backend** | [app/modules/prescriptions/router.py:837](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L837) (discard_linked_prescription_draft). |
| **Angular** | [features/prescriptions/services/prescription-api.service.ts:125](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-api.service.ts#L125) |

**Request example**

```http
POST /api/v1/prescriptions/ba4f933b-84f3-5a7d-8dab-8132d44cb818/discard HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "8d028174-8bc7-531f-9744-64bb8863f01a",
  "status": "cancelled",
  "version": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/prescription-templates`

| Property | Details |
| --- | --- |
| **Purpose** | List Templates |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query template_type (optional): (PrescriptionTemplateType \| null); query status (optional): (PrescriptionTemplateStatus \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — TemplatePage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/template_router.py:88](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/template_router.py#L88) (list_templates). |
| **Angular** | [features/prescriptions/services/prescription-library-api.service.ts:19](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-library-api.service.ts#L19) |

**Request example**

```http
GET /api/v1/me/prescription-templates?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "379f2257-4fdf-56ad-b9be-9fc45dc46474",
      "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
      "name": "Demo entry",
      "template_type": "favourite",
      "status": "active",
      "items": [
        {
          "medicine_name_snapshot": "Sample medicine",
          "strength": "Example strength",
          "dose_text": "Example dose text",
          "frequency": "daily",
          "is_prn": false
        }
      ],
      "created_at": "2026-12-17T10:00:00Z",
      "updated_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/me/prescription-templates`

| Property | Details |
| --- | --- |
| **Purpose** | Create Template |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — TemplateInput |
| **Success** | 201 — application/json — TemplateDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/template_router.py:114](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/template_router.py#L114) (create_template). |
| **Angular** | [features/prescriptions/services/prescription-library-api.service.ts:25](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-library-api.service.ts#L25) |

**Request example**

```http
POST /api/v1/me/prescription-templates HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "name": "Demo entry",
  "template_type": "favourite",
  "items": [
    {
      "medicine_name_snapshot": "Sample medicine",
      "strength": "Example strength",
      "dose_text": "Example dose text",
      "route": "oral",
      "frequency": "daily",
      "duration_days": 1,
      "quantity": 1,
      "quantity_unit": "tablet",
      "is_prn": false
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "template": {
    "id": "379f2257-4fdf-56ad-b9be-9fc45dc46474",
    "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
    "name": "Demo entry",
    "template_type": "favourite",
    "status": "active",
    "items": [
      {
        "medicine_name_snapshot": "Sample medicine",
        "strength": "Example strength",
        "dose_text": "Example dose text",
        "frequency": "daily",
        "is_prn": false
      }
    ],
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  }
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `PATCH /api/v1/prescription-templates/{template_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Edit Template |
| **Authentication** | FirebaseBearer. Design actor note: Owner Verified Doctor. |
| **Parameters** | path template_id (required): string (uuid) |
| **Request body** | required; application/json — TemplatePatch |
| **Success** | 200 — application/json — TemplateDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/template_router.py:138](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/template_router.py#L138) (edit_template). |
| **Angular** | [features/prescriptions/services/prescription-library-api.service.ts:33](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-library-api.service.ts#L33) |

**Request example**

```http
PATCH /api/v1/prescription-templates/17afd5f2-cd5f-52b8-852c-6746bac4e177 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"name": "Demo entry"}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "template": {
    "id": "379f2257-4fdf-56ad-b9be-9fc45dc46474",
    "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
    "name": "Demo entry",
    "template_type": "favourite",
    "status": "active",
    "items": [
      {
        "medicine_name_snapshot": "Sample medicine",
        "strength": "Example strength",
        "dose_text": "Example dose text",
        "frequency": "daily",
        "is_prn": false
      }
    ],
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  }
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescription-templates/{template_id}/archive`

| Property | Details |
| --- | --- |
| **Purpose** | Archive Template |
| **Authentication** | FirebaseBearer. Design actor note: Owner Verified Doctor. |
| **Parameters** | path template_id (required): string (uuid) |
| **Request body** | required; application/json — PrescriptionReasonInput |
| **Success** | 201 — application/json — TemplateDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/template_router.py:163](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/template_router.py#L163) (archive_template). |
| **Angular** | [features/prescriptions/services/prescription-library-api.service.ts:40](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescriptions/services/prescription-library-api.service.ts#L40) |

**Request example**

```http
POST /api/v1/prescription-templates/17afd5f2-cd5f-52b8-852c-6746bac4e177/archive HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "template": {
    "id": "379f2257-4fdf-56ad-b9be-9fc45dc46474",
    "doctor_user_id": "535ea47e-06d9-5f68-a0a0-9f347944a1ea",
    "name": "Demo entry",
    "template_type": "favourite",
    "status": "active",
    "items": [
      {
        "medicine_name_snapshot": "Sample medicine",
        "strength": "Example strength",
        "dose_text": "Example dose text",
        "frequency": "daily",
        "is_prn": false
      }
    ],
    "created_at": "2026-12-17T10:00:00Z",
    "updated_at": "2026-12-17T10:00:00Z"
  }
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.12 Medicines (3 operations)

#### `GET /api/v1/medicines`

| Property | Details |
| --- | --- |
| **Purpose** | Search sample medicine catalogue |
| **Authentication** | FirebaseBearer. Design actor note: Patient or Doctor. |
| **Parameters** | query q (optional): (string; max length=200 \| null); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MedicinesReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:115](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L115) (get_medicines). |
| **Angular** | [features/administration/medicine-catalogue/medicine-catalogue-api.service.ts:49](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/medicine-catalogue/medicine-catalogue-api.service.ts#L49) |

**Request example**

```http
GET /api/v1/medicines?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "b864ac3b-77c9-509a-abf7-57a7ecdb3b1a",
      "generic_name": "Sample medicine",
      "brand_name": "Sample brand",
      "strength": "Example strength",
      "form": "example",
      "is_sample": false,
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/medicines`

| Property | Details |
| --- | --- |
| **Purpose** | List sample medicine catalogue entries for management |
| **Authentication** | FirebaseBearer. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MedicinesReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:150](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L150) (get_admin_medicines). |
| **Angular** | [features/administration/medicine-catalogue/medicine-catalogue-api.service.ts:53](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/medicine-catalogue/medicine-catalogue-api.service.ts#L53) |

**Request example**

```http
GET /api/v1/admin/medicines?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "b864ac3b-77c9-509a-abf7-57a7ecdb3b1a",
      "generic_name": "Sample medicine",
      "brand_name": "Sample brand",
      "strength": "Example strength",
      "form": "example",
      "is_sample": false,
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/medicines`

| Property | Details |
| --- | --- |
| **Purpose** | Add curated sample catalogue entry |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — MedicineInput |
| **Success** | 201 — application/json — MedicinesRead |
| **Declared errors** | 409 — no response body schema declared; 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/prescriptions/router.py:171](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/router.py#L171) (create_medicine). |
| **Angular** | [features/administration/medicine-catalogue/medicine-catalogue-api.service.ts:57](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/medicine-catalogue/medicine-catalogue-api.service.ts#L57) |

**Request example**

```http
POST /api/v1/admin/medicines HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"generic_name": "Sample medicine"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "b864ac3b-77c9-509a-abf7-57a7ecdb3b1a",
  "generic_name": "Sample medicine",
  "brand_name": "Sample brand",
  "strength": "Example strength",
  "form": "example",
  "is_sample": false,
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.13 Medication (10 operations)

Patient-confirmed fixed daily schedules, dose responses, corrections, snooze and adherence. Snooze changes reminder delivery, not scheduled_for. Current doctor medication_logs access governs authorized reads.

---

#### `POST /api/v1/patients/{patient_id}/medication-schedules`

| Property | Details |
| --- | --- |
| **Purpose** | Confirm Medication Schedule. Confirm daily reminder times without altering prescription instructions. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | required; application/json — ScheduleInput |
| **Success** | 201 — application/json — ScheduleDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:102](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L102) (confirm_medication_schedule). |
| **Angular** | [features/medicine-schedule/services/medicine-schedule-api.service.ts:54](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medicine-schedule/services/medicine-schedule-api.service.ts#L54) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/medication-schedules HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
  "timezone": "Asia/Colombo",
  "starts_at": "2026-12-17T10:00:00Z",
  "times": ["08:00:00"],
  "confirmed": true
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "schedule": {
    "id": "0ec3ca18-e958-5be6-a1e8-8cf945fb29c8",
    "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "timezone": "Asia/Colombo",
    "starts_at": "2026-12-17T10:00:00Z",
    "ends_at": "2026-12-18T10:00:00Z",
    "confirmed_at": "2026-12-17T10:00:00Z",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "version": 1
  },
  "times": [
    {
      "id": "c7b39d39-d7da-582b-97cd-0c341535d71f",
      "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
      "time_of_day": "08:00:00"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/medication-schedules`

| Property | Details |
| --- | --- |
| **Purpose** | List Medication Schedules. Read own schedules or use current Doctor medication_logs consent. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; max=2147483647; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (ScheduleStatus \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ScheduleDetailPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:125](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L125) (list_medication_schedules). |
| **Angular** | [features/medicine-schedule/services/medicine-schedule-api.service.ts:113](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medicine-schedule/services/medicine-schedule-api.service.ts#L113) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/medication-schedules?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "schedule": {
        "id": "0ec3ca18-e958-5be6-a1e8-8cf945fb29c8",
        "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "timezone": "Asia/Colombo",
        "starts_at": "2026-12-17T10:00:00Z",
        "ends_at": "2026-12-18T10:00:00Z",
        "confirmed_at": "2026-12-17T10:00:00Z",
        "status": "active",
        "created_at": "2026-12-17T10:00:00Z",
        "version": 1
      },
      "times": [
        {
          "id": "c7b39d39-d7da-582b-97cd-0c341535d71f",
          "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
          "time_of_day": "08:00:00"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/medication-schedules/{schedule_id}/status`

| Property | Details |
| --- | --- |
| **Purpose** | Change Medication Schedule Status. Pause/resume/end reminder state, retaining reasons and clinical history. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path schedule_id (required): string (uuid); header If-Match (required): string |
| **Request body** | required; application/json — ScheduleAction |
| **Success** | 201 — application/json — ScheduleDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:147](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L147) (change_medication_schedule_status). |
| **Angular** | [features/medicine-schedule/services/medicine-schedule-api.service.ts:78](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medicine-schedule/services/medicine-schedule-api.service.ts#L78) |

**Request example**

```http
POST /api/v1/medication-schedules/4be5b4ce-4386-5595-a574-c357b23a428b/status HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{"status": "active", "reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "schedule": {
    "id": "0ec3ca18-e958-5be6-a1e8-8cf945fb29c8",
    "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "timezone": "Asia/Colombo",
    "starts_at": "2026-12-17T10:00:00Z",
    "ends_at": "2026-12-18T10:00:00Z",
    "confirmed_at": "2026-12-17T10:00:00Z",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "version": 1
  },
  "times": [
    {
      "id": "c7b39d39-d7da-582b-97cd-0c341535d71f",
      "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
      "time_of_day": "08:00:00"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/medication-schedules/{schedule_id}/replacement`

| Property | Details |
| --- | --- |
| **Purpose** | Replace Medication Schedule. Replace a current reminder schedule while retaining its predecessor. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path schedule_id (required): string (uuid); header If-Match (required): string |
| **Request body** | required; application/json — ScheduleInput |
| **Success** | 201 — application/json — ScheduleDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:172](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L172) (replace_medication_schedule). |
| **Angular** | [features/medicine-schedule/services/medicine-schedule-api.service.ts:65](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medicine-schedule/services/medicine-schedule-api.service.ts#L65) |

**Request example**

```http
POST /api/v1/medication-schedules/4be5b4ce-4386-5595-a574-c357b23a428b/replacement HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
If-Match: 1
Accept: application/json
Content-Type: application/json
```

```json
{
  "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
  "timezone": "Asia/Colombo",
  "starts_at": "2026-12-17T10:00:00Z",
  "times": ["08:00:00"],
  "confirmed": true
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "schedule": {
    "id": "0ec3ca18-e958-5be6-a1e8-8cf945fb29c8",
    "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "timezone": "Asia/Colombo",
    "starts_at": "2026-12-17T10:00:00Z",
    "ends_at": "2026-12-18T10:00:00Z",
    "confirmed_at": "2026-12-17T10:00:00Z",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z",
    "version": 1
  },
  "times": [
    {
      "id": "c7b39d39-d7da-582b-97cd-0c341535d71f",
      "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
      "time_of_day": "08:00:00"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/dose-occurrences`

| Property | Details |
| --- | --- |
| **Purpose** | List Dose Occurrences. List retained dose occurrences using patient or current doctor consent. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current medication_logs grant. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; max=2147483647; default=1; query page_size (optional): integer; min=1; max=100; default=20; query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null); query status (optional): (DoseStatus \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — DoseOccurrencesReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:197](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L197) (list_dose_occurrences). |
| **Angular** | [features/dose-occurrences/services/dose-occurrences-api.service.ts:22](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/dose-occurrences/services/dose-occurrences-api.service.ts#L22) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/dose-occurrences?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "4ce96356-76e3-502e-9a40-44bfde5e1ae0",
      "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
      "scheduled_for": "2026-12-17T10:00:00Z",
      "status": "upcoming",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/dose-occurrences/{occurrence_id}/snooze`

| Property | Details |
| --- | --- |
| **Purpose** | Snooze Dose Occurrence. Postpone reminder delivery on the same unanswered dose occurrence. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path occurrence_id (required): string (uuid) |
| **Request body** | required; application/json — SnoozeInput |
| **Success** | 201 — application/json — DoseOccurrencesRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:219](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L219) (snooze_dose_occurrence). |
| **Angular** | [features/dose-occurrences/services/dose-occurrences-api.service.ts:51](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/dose-occurrences/services/dose-occurrences-api.service.ts#L51) |

**Request example**

```http
POST /api/v1/dose-occurrences/c7a31c13-b43f-54cd-95c6-f7874ae8536e/snooze HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"snoozed_until": "2026-12-18T10:00:00Z"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "4ce96356-76e3-502e-9a40-44bfde5e1ae0",
  "schedule_id": "4be5b4ce-4386-5595-a574-c357b23a428b",
  "scheduled_for": "2026-12-17T10:00:00Z",
  "status": "upcoming",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/dose-occurrences/{occurrence_id}/responses`

| Property | Details |
| --- | --- |
| **Purpose** | Post Dose Response |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path occurrence_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — DoseResponseInput |
| **Success** | 201 — application/json — MedicationLogsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:242](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L242) (post_dose_response). |
| **Angular** | [features/patients/pages/patient-dashboard/patient-dashboard-api.service.ts:142](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-dashboard/patient-dashboard-api.service.ts#L142) |

**Request example**

```http
POST /api/v1/dose-occurrences/c7a31c13-b43f-54cd-95c6-f7874ae8536e/responses HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"response": "taken", "reported_taken_at": "2026-12-17T10:00:00Z"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "d6193678-6270-5699-9a1c-5fd6ac56a2e9",
  "dose_occurrence_id": "26a09b3e-b560-5288-ba9b-e3d3cade9945",
  "response": "taken",
  "reported_taken_at": "2026-12-17T10:00:00Z",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "recorded_at": "2026-12-17T10:00:00Z",
  "correction_of_id": "bca8dac9-0763-5e5d-8168-57dff4fb002b",
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/dose-occurrences/{occurrence_id}/responses`

| Property | Details |
| --- | --- |
| **Purpose** | List Dose Responses |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path occurrence_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MedicationLogsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:294](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L294) (list_dose_responses). |
| **Angular** | [features/patients/pages/medication-responses/medication-responses-api.service.ts:81](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/medication-responses/medication-responses-api.service.ts#L81) |

**Request example**

```http
GET /api/v1/dose-occurrences/c7a31c13-b43f-54cd-95c6-f7874ae8536e/responses?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "d6193678-6270-5699-9a1c-5fd6ac56a2e9",
      "dose_occurrence_id": "26a09b3e-b560-5288-ba9b-e3d3cade9945",
      "response": "taken",
      "reported_taken_at": "2026-12-17T10:00:00Z",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "recorded_at": "2026-12-17T10:00:00Z",
      "correction_of_id": "bca8dac9-0763-5e5d-8168-57dff4fb002b",
      "correction_reason": "Example correction reason"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/medication-logs/{log_id}/corrections`

| Property | Details |
| --- | --- |
| **Purpose** | Correct Dose Response |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path log_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — DoseCorrectionInput |
| **Success** | 201 — application/json — MedicationLogsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:268](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L268) (correct_dose_response). |
| **Angular** | [features/patients/pages/medication-responses/medication-responses-api.service.ts:99](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/medication-responses/medication-responses-api.service.ts#L99) |

**Request example**

```http
POST /api/v1/medication-logs/b52c3f46-e47a-5c50-a308-ead721ab2ca7/corrections HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "response": "taken",
  "reported_taken_at": "2026-12-17T10:00:00Z",
  "correction_reason": "Example correction reason"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "d6193678-6270-5699-9a1c-5fd6ac56a2e9",
  "dose_occurrence_id": "26a09b3e-b560-5288-ba9b-e3d3cade9945",
  "response": "taken",
  "reported_taken_at": "2026-12-17T10:00:00Z",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "recorded_at": "2026-12-17T10:00:00Z",
  "correction_of_id": "bca8dac9-0763-5e5d-8168-57dff4fb002b",
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/adherence`

| Property | Details |
| --- | --- |
| **Purpose** | Get Patient Adherence. Summarize past eligible doses using the current patient-reported response. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query from (required): string (date-time); query to (required): string (date-time); query include_doses (optional): boolean; default=false |
| **Request body** | None declared. |
| **Success** | 200 — application/json — AdherenceRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — ScheduleErrorResponse |
| **Backend** | [app/modules/medication/router.py:312](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/medication/router.py#L312) (get_patient_adherence). |
| **Angular** | [features/medication-summary/medication-summary-api.service.ts:90](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medication-summary/medication-summary-api.service.ts#L90) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/adherence?from=2026-12-17T10%3A00%3A00Z&to=2026-12-18T10%3A00%3A00Z HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "period_from": "2026-12-17T10:00:00Z",
  "period_to": "2026-12-18T10:00:00Z",
  "taken": 1,
  "skipped": 0,
  "unreported": 0,
  "eligible": 1,
  "percentage": 100
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.14 Prescription Sharing (8 operations)

Patient creates share; pharmacist claims within allowed organization; patient confirms and can revoke. Only active doctor-issued prescription may be shared for dispensing. Claim tokens and access windows are enforced server-side.

---

#### `POST /api/v1/prescription-shares`

| Property | Details |
| --- | --- |
| **Purpose** | Create |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — ShareInput |
| **Success** | 201 — application/json — ShareCreated |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:65](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L65) (create). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:129](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L129) |

**Request example**

```http
POST /api/v1/prescription-shares HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "share": {
    "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "status": "created",
    "claim_expires_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "claim_token": "<claim-token>",
  "claim_expires_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescription-shares/claim`

| Property | Details |
| --- | --- |
| **Purpose** | Claim |
| **Authentication** | FirebaseBearer. Design actor note: Verified Pharmacist: active pharmacy membership. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — ClaimInput |
| **Success** | 200 — application/json — ShareDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:77](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L77) (claim). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:138](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L138) |

**Request example**

```http
POST /api/v1/prescription-shares/claim HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "claim_token": "<claim-token>",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654"
}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "share": {
    "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "status": "claimed",
    "claim_expires_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "access_expires_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/prescription-shares`

| Property | Details |
| --- | --- |
| **Purpose** | Listing |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ShareDetailPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:89](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L89) (listing). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:55](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L55) |

**Request example**

```http
GET /api/v1/me/prescription-shares?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "share": {
        "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "status": "created",
        "claim_expires_at": "2026-12-17T10:00:00Z",
        "created_at": "2026-12-17T10:00:00Z"
      },
      "access_expires_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/prescription-share-claims`

| Property | Details |
| --- | --- |
| **Purpose** | Claim Listing |
| **Authentication** | FirebaseBearer. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ShareDetailPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:107](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L107) (claim_listing). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:55](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L55) |

**Request example**

```http
GET /api/v1/me/prescription-share-claims?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "share": {
        "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
        "status": "created",
        "claim_expires_at": "2026-12-17T10:00:00Z",
        "created_at": "2026-12-17T10:00:00Z"
      },
      "access_expires_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescription-shares/{share_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Read |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or claimant Pharmacist. |
| **Parameters** | path share_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ShareDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:124](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L124) (read). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:161](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L161) |

**Request example**

```http
GET /api/v1/prescription-shares/58eb79b4-643b-50e4-9d1a-891112ddf264 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "share": {
    "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "status": "created",
    "claim_expires_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "access_expires_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescription-shares/{share_id}/confirm`

| Property | Details |
| --- | --- |
| **Purpose** | Confirm |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path share_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ShareDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:135](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L135) (confirm). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:144](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L144) |

**Request example**

```http
POST /api/v1/prescription-shares/58eb79b4-643b-50e4-9d1a-891112ddf264/confirm HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "share": {
    "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "status": "confirmed",
    "claim_expires_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "access_expires_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/prescription-shares/{share_id}/revoke`

| Property | Details |
| --- | --- |
| **Purpose** | Revoke |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path share_id (required): string (uuid) |
| **Request body** | required; application/json — app__modules__prescriptions__share_schemas__ReasonInput |
| **Success** | 201 — application/json — ShareDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:146](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L146) (revoke). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:151](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L151) |

**Request example**

```http
POST /api/v1/prescription-shares/58eb79b4-643b-50e4-9d1a-891112ddf264/revoke HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "share": {
    "id": "105d8ac7-d2c2-5c20-905a-c22423d05a44",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "status": "revoked",
    "claim_expires_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "access_expires_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/prescription-shares/{share_id}/prescription`

| Property | Details |
| --- | --- |
| **Purpose** | Prescription |
| **Authentication** | FirebaseBearer. Design actor note: Verified Pharmacist: active pharmacy membership plus confirmed unexpired share. |
| **Parameters** | path share_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PharmacyPrescription |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/prescriptions/share_router.py:160](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/prescriptions/share_router.py#L160) (prescription). |
| **Angular** | [features/prescription-sharing/prescription-sharing-api.service.ts:155](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/prescription-sharing/prescription-sharing-api.service.ts#L155) |

**Request example**

```http
GET /api/v1/prescription-shares/58eb79b4-643b-50e4-9d1a-891112ddf264/prescription HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
  "patient": {
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "display_name": "Demo User"
  },
  "issuer": {
    "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
    "display_name": "Demo User",
    "role": "doctor",
    "verification_status": "example"
  },
  "source": "doctor",
  "status": "active",
  "items": [
    {
      "item": {
        "id": "3d8fef52-07c2-570c-900f-48f97c2b651c",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "medicine_name_snapshot": "Sample medicine",
        "strength": "Example strength",
        "dose_text": "Example dose text",
        "frequency": "daily",
        "is_prn": false,
        "created_at": "2026-12-17T10:00:00Z"
      },
      "dispensed_quantity": "1",
      "remaining_quantity": "1"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.15 Dispensing (4 operations)

#### `POST /api/v1/dispensing-events`

| Property | Details |
| --- | --- |
| **Purpose** | Create |
| **Authentication** | FirebaseBearer. Design actor note: Verified Pharmacist: active pharmacy membership plus confirmed unexpired share. |
| **Parameters** | header Idempotency-Key (required): string; min length=8; max length=128; pattern="^\\S(?:.*\\S)?$" |
| **Request body** | required; application/json — DispenseInput |
| **Success** | 201 — application/json — DispenseDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/dispensing/router.py:44](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/dispensing/router.py#L44) (create). |
| **Angular** | [features/dispensing/dispensing-api.service.ts:106](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/dispensing/dispensing-api.service.ts#L106) |

**Request example**

```http
POST /api/v1/dispensing-events HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "share_id": "58eb79b4-643b-50e4-9d1a-891112ddf264",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "items": [
    {
      "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
      "quantity": 1,
      "quantity_unit": "tablet"
    }
  ]
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "event": {
    "id": "84bf375e-f2cf-5374-bf4d-5587dfbc0c1a",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "pharmacist_user_id": "e9afdf04-f9d6-5f4f-865b-dacb03f20cea",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "dispensed_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "items": [
    {
      "id": "66428de4-a5a4-5bb0-9b03-8ea82f027175",
      "event_id": "9025acdc-8fdb-54bb-a4d4-2a63894d135b",
      "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
      "quantity": 1,
      "quantity_unit": "tablet"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/dispensing-events`

| Property | Details |
| --- | --- |
| **Purpose** | Own History |
| **Authentication** | FirebaseBearer. Design actor note: Verified Pharmacist: active pharmacy membership. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — DispenseHistoryPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/dispensing/router.py:63](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/dispensing/router.py#L63) (own_history). |
| **Angular** | [features/dispensing/dispensing-api.service.ts:95](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/dispensing/dispensing-api.service.ts#L95); [features/pharmacists/pages/pharmacist-dashboard/pharmacist-dashboard-api.service.ts:75](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/pharmacists/pages/pharmacist-dashboard/pharmacist-dashboard-api.service.ts#L75) |

**Request example**

```http
GET /api/v1/me/dispensing-events?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "0ac83510-cb9e-5505-abbc-14e0006833cf",
      "prescription_reference": "44a5cf4d-e374-5649-a85f-223ea1bc71b2",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "dispensed_at": "2026-12-17T10:00:00Z",
      "items": [
        {
          "id": "66428de4-a5a4-5bb0-9b03-8ea82f027175",
          "event_id": "9025acdc-8fdb-54bb-a4d4-2a63894d135b",
          "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
          "quantity": 1,
          "quantity_unit": "tablet"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/dispensing-events`

| Property | Details |
| --- | --- |
| **Purpose** | Patient History |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — DispenseDetailPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/dispensing/router.py:81](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/dispensing/router.py#L81) (patient_history). |
| **Angular** | [features/medication-summary/medication-summary-api.service.ts:106](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/medication-summary/medication-summary-api.service.ts#L106) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/dispensing-events?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "event": {
        "id": "84bf375e-f2cf-5374-bf4d-5587dfbc0c1a",
        "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
        "pharmacist_user_id": "e9afdf04-f9d6-5f4f-865b-dacb03f20cea",
        "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
        "dispensed_at": "2026-12-17T10:00:00Z",
        "created_at": "2026-12-17T10:00:00Z"
      },
      "items": [
        {
          "id": "66428de4-a5a4-5bb0-9b03-8ea82f027175",
          "event_id": "9025acdc-8fdb-54bb-a4d4-2a63894d135b",
          "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
          "quantity": 1,
          "quantity_unit": "tablet"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/dispensing-events/{event_id}/reversal`

| Property | Details |
| --- | --- |
| **Purpose** | Reverse |
| **Authentication** | FirebaseBearer. Design actor note: Verified Pharmacist: active pharmacy membership. |
| **Parameters** | path event_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128; pattern="^\\S(?:.*\\S)?$" |
| **Request body** | required; application/json — app__modules__dispensing__schemas__ReasonInput |
| **Success** | 201 — application/json — DispenseDetail |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — ClinicalWriteErrorResponse |
| **Backend** | [app/modules/dispensing/router.py:100](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/dispensing/router.py#L100) (reverse). |
| **Angular** | [features/dispensing/dispensing-api.service.ts:110](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/dispensing/dispensing-api.service.ts#L110) |

**Request example**

```http
POST /api/v1/dispensing-events/9025acdc-8fdb-54bb-a4d4-2a63894d135b/reversal HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "event": {
    "id": "84bf375e-f2cf-5374-bf4d-5587dfbc0c1a",
    "prescription_id": "ba4f933b-84f3-5a7d-8dab-8132d44cb818",
    "pharmacist_user_id": "e9afdf04-f9d6-5f4f-865b-dacb03f20cea",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "dispensed_at": "2026-12-17T10:00:00Z",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "items": [
    {
      "id": "66428de4-a5a4-5bb0-9b03-8ea82f027175",
      "event_id": "9025acdc-8fdb-54bb-a4d4-2a63894d135b",
      "prescription_item_id": "98223092-0415-5eab-85ec-0bbab0b26633",
      "quantity": 1,
      "quantity_unit": "tablet"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.16 Documents (4 operations)

Detected PDF, JPEG and PNG up to 10 MiB. Authorization is checked again at metadata/content read. Download returns bytes, actual stored media type and attachment filename; runtime OpenAPI describes this response incompletely.

---

#### `POST /api/v1/patients/{patient_id}/documents`

| Property | Details |
| --- | --- |
| **Purpose** | Upload Patient Document |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | path patient_id (required): string (uuid); header Idempotency-Key (optional): (string; min length=8; max length=128 \| null) |
| **Request body** | required; multipart/form-data — Body_upload_patient_document_api_v1_patients__patient_id__documents_post |
| **Success** | 201 — application/json — DocumentRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/documents/router.py:29](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/documents/router.py#L29) (upload_patient_document). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:179](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L179); [features/patient-prescriptions/patient-prescriptions.store.ts:314](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L314) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/documents HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: multipart/form-data; boundary=demo-boundary
```

Multipart form fields (illustrative upload; let the client construct the boundary):

```http
file: sample.pdf (file bytes; application/pdf)
document_type: prescription
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "7fd7496c-8525-5ebd-84cd-0b056c4cb344",
  "owner_user_id": "55643833-723b-5fc0-9c00-c38285d8a446",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "source": "patient",
  "document_type": "prescription",
  "original_filename": "sample.pdf",
  "media_type": "application/pdf",
  "byte_size": 1024,
  "sha256": "0000000000000000000000000000000000000000000000000000000000000000",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/me/verification-documents`

| Property | Details |
| --- | --- |
| **Purpose** | Upload Verification Document |
| **Authentication** | FirebaseBearer. Design actor note: Professional applicant. |
| **Parameters** | None declared. |
| **Request body** | required; multipart/form-data — Body_upload_verification_document_api_v1_me_verification_documents_post |
| **Success** | 201 — application/json — DocumentRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/documents/router.py:66](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/documents/router.py#L66) (upload_verification_document). |
| **Angular** | [features/professional-verification/professional-verification.service.ts:49](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L49) |

**Request example**

```http
POST /api/v1/me/verification-documents HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: multipart/form-data; boundary=demo-boundary
```

Multipart form fields (illustrative upload; let the client construct the boundary):

```http
file: sample.pdf (file bytes; application/pdf)
document_type: verification_evidence
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "7fd7496c-8525-5ebd-84cd-0b056c4cb344",
  "owner_user_id": "55643833-723b-5fc0-9c00-c38285d8a446",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "source": "patient",
  "document_type": "verification_evidence",
  "original_filename": "sample.pdf",
  "media_type": "application/pdf",
  "byte_size": 1024,
  "sha256": "0000000000000000000000000000000000000000000000000000000000000000",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/documents/{document_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Document |
| **Authentication** | FirebaseBearer. Design actor note: Owner or authorized parent-resource reader. |
| **Parameters** | path document_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — DocumentRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/documents/router.py:88](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/documents/router.py#L88) (get_document). |
| **Angular** | [features/professional-verification/professional-verification.service.ts:66](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L66); [features/administration/professional-applications/professional-applications.service.ts:157](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/professional-applications/professional-applications.service.ts#L157) |

**Request example**

```http
GET /api/v1/documents/a4f07bf7-b0e0-5e37-a81e-c83f17658bf8 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "owner_user_id": "55643833-723b-5fc0-9c00-c38285d8a446",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "source": "patient",
  "document_type": "prescription",
  "original_filename": "sample.pdf",
  "media_type": "application/pdf",
  "byte_size": 1,
  "sha256": "0000000000000000000000000000000000000000000000000000000000000000",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/documents/{document_id}/content`

| Property | Details |
| --- | --- |
| **Purpose** | Download Document |
| **Authentication** | FirebaseBearer. Design actor note: Authorized parent-resource reader. |
| **Parameters** | path document_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — private binary download; media type from persisted document, attachment Content-Disposition, no-store and nosniff (source override to incomplete OpenAPI). |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/documents/router.py:99](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/documents/router.py#L99) (download_document). |
| **Angular** | [features/patient-prescriptions/patient-prescriptions.store.ts:216](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patient-prescriptions/patient-prescriptions.store.ts#L216); [features/professional-verification/professional-verification.service.ts:70](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/professional-verification/professional-verification.service.ts#L70) |

**Request example**

```http
GET /api/v1/documents/a4f07bf7-b0e0-5e37-a81e-c83f17658bf8/content HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/pdf
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/pdf
Content-Disposition: attachment; filename="sample.pdf"
Cache-Control: no-store
X-Content-Type-Options: nosniff

<PDF bytes>
```

The actual media type and filename depend on the stored authorized document. PDF is one supported example; JPEG and PNG are also possible.

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.17 Laboratory (11 operations)

Patient upload request targets one lab; publication and corrections check source and authorization. Corrections and withdrawal preserve lineage. Files are staged privately and linked only after valid publication.

---

#### `POST /api/v1/lab-upload-requests`

| Property | Details |
| --- | --- |
| **Purpose** | Create Lab Upload Request |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — LabUploadRequestCreate |
| **Success** | 201 — application/json — LabUploadRequestCreated |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:93](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L93) (create_lab_upload_request). |
| **Angular** | [features/lab-upload-requests/services/lab-upload-request-api.service.ts:76](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/lab-upload-requests/services/lab-upload-request-api.service.ts#L76) |

**Request example**

```http
POST /api/v1/lab-upload-requests HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "request": {
    "id": "5968cdc1-978d-58ef-8eba-344290fe564c",
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
    "expires_at": "2026-12-18T10:00:00Z",
    "status": "active",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "request_token": "<request-token>"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/lab-upload-requests`

| Property | Details |
| --- | --- |
| **Purpose** | List Lab Upload Requests |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — LabUploadRequestPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:107](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L107) (list_lab_upload_requests). |
| **Angular** | [features/lab-upload-requests/services/lab-upload-request-api.service.ts:70](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/lab-upload-requests/services/lab-upload-request-api.service.ts#L70) |

**Request example**

```http
GET /api/v1/me/lab-upload-requests?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "5968cdc1-978d-58ef-8eba-344290fe564c",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
      "expires_at": "2026-12-18T10:00:00Z",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/lab-upload-requests/{request_id}/revoke`

| Property | Details |
| --- | --- |
| **Purpose** | Revoke Lab Upload Request |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path request_id (required): string (uuid) |
| **Request body** | required; application/json — LabUploadRequestRevoke |
| **Success** | 201 — application/json — LabUploadRequestRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:122](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L122) (revoke_lab_upload_request). |
| **Angular** | [features/lab-upload-requests/services/lab-upload-request-api.service.ts:82](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/lab-upload-requests/services/lab-upload-request-api.service.ts#L82) |

**Request example**

```http
POST /api/v1/lab-upload-requests/554ecbb3-2fea-5b04-b91b-d80e822e3e41/revoke HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "5968cdc1-978d-58ef-8eba-344290fe564c",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "expires_at": "2026-12-18T10:00:00Z",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/lab-upload-requests/resolve`

| Property | Details |
| --- | --- |
| **Purpose** | Resolve Lab Upload Request |
| **Authentication** | FirebaseBearer. Design actor note: Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — LabUploadRequestResolve |
| **Success** | 200 — application/json — LabUploadRequestResolved |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:140](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L140) (resolve_lab_upload_request). |
| **Angular** | [features/lab-upload-requests/services/lab-upload-request-api.service.ts:91](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/lab-upload-requests/services/lab-upload-request-api.service.ts#L91) |

**Request example**

```http
POST /api/v1/lab-upload-requests/resolve HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "request_token": "<request-token>"
}
```

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "request_id": "554ecbb3-2fea-5b04-b91b-d80e822e3e41",
  "patient": {
    "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
    "display_name": "Demo User"
  },
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "expires_at": "2026-12-18T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/reports`

| Property | Details |
| --- | --- |
| **Purpose** | Publish Report |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | path patient_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — ReportInput |
| **Success** | 201 — application/json — ReportsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:152](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L152) (publish_report). |
| **Angular** | [features/reports/services/report-api.service.ts:64](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/reports/services/report-api.service.ts#L64) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/reports HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17",
  "notes": "Illustrative example",
  "source": "patient",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null,
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/reports`

| Property | Details |
| --- | --- |
| **Purpose** | List Patient Reports |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null); query status (optional): (ReportStatus \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ReportsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:165](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L165) (list_patient_reports). |
| **Angular** | [features/reports/services/report-api.service.ts:41](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/reports/services/report-api.service.ts#L41) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/reports?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
      "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
      "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
      "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
      "report_type": "Sample laboratory report",
      "report_date": "2026-12-17",
      "notes": "Illustrative example",
      "source": "patient",
      "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z",
      "supersedes_id": null,
      "correction_reason": "Example correction reason"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/reports/{report_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Get Report |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation or originating Lab. |
| **Parameters** | path report_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ReportsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:183](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L183) (get_report). |
| **Angular** | [features/report-corrections/services/report-correction-api.service.ts:38](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/report-corrections/services/report-correction-api.service.ts#L38) |

**Request example**

```http
GET /api/v1/reports/a80628a6-4a3a-570b-8b6d-2a27363dc11d HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a80628a6-4a3a-570b-8b6d-2a27363dc11d",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17",
  "notes": "Illustrative example",
  "source": "patient",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null,
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/me/laboratory-reports`

| Property | Details |
| --- | --- |
| **Purpose** | List Laboratory Reports |
| **Authentication** | FirebaseBearer. Design actor note: Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ReportsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:191](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L191) (list_laboratory_reports). |
| **Angular** | [features/reports/services/report-api.service.ts:42](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/reports/services/report-api.service.ts#L42) |

**Request example**

```http
GET /api/v1/me/laboratory-reports?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
      "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
      "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
      "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
      "report_type": "Sample laboratory report",
      "report_date": "2026-12-17",
      "notes": "Illustrative example",
      "source": "patient",
      "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z",
      "supersedes_id": null,
      "correction_reason": "Example correction reason"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/reports/{report_id}/versions`

| Property | Details |
| --- | --- |
| **Purpose** | Create Report Version |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for own patient report or originating Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | path report_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — ReportVersionInput |
| **Success** | 201 — application/json — ReportsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:207](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L207) (create_report_version). |
| **Angular** | [features/report-corrections/services/report-correction-api.service.ts:67](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/report-corrections/services/report-correction-api.service.ts#L67) |

**Request example**

```http
POST /api/v1/reports/a80628a6-4a3a-570b-8b6d-2a27363dc11d/versions HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "reason": "Example reason for review",
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17",
  "notes": "Illustrative example",
  "source": "patient",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null,
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/reports/{report_id}/withdraw`

| Property | Details |
| --- | --- |
| **Purpose** | Withdraw Report |
| **Authentication** | FirebaseBearer. Design actor note: Owner Patient for patient-source or originating Verified Lab Staff: active matching laboratory membership. |
| **Parameters** | path report_id (required): string (uuid) |
| **Request body** | required; application/json — ReportReasonInput |
| **Success** | 201 — application/json — ReportsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:220](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L220) (withdraw_report). |
| **Angular** | [features/report-corrections/services/report-correction-api.service.ts:75](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/report-corrections/services/report-correction-api.service.ts#L75) |

**Request example**

```http
POST /api/v1/reports/a80628a6-4a3a-570b-8b6d-2a27363dc11d/withdraw HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
  "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
  "report_type": "Sample laboratory report",
  "report_date": "2026-12-17",
  "notes": "Illustrative example",
  "source": "patient",
  "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
  "status": "active",
  "created_at": "2026-12-17T10:00:00Z",
  "supersedes_id": null,
  "correction_reason": "Example correction reason"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/reports/{report_id}/history`

| Property | Details |
| --- | --- |
| **Purpose** | Report History |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation or originating Lab. |
| **Parameters** | path report_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ReportsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — LabUploadRequestErrorResponse |
| **Backend** | [app/modules/laboratory/router.py:232](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/laboratory/router.py#L232) (report_history). |
| **Angular** | [features/report-corrections/services/report-correction-api.service.ts:42](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/report-corrections/services/report-correction-api.service.ts#L42) |

**Request example**

```http
GET /api/v1/reports/a80628a6-4a3a-570b-8b6d-2a27363dc11d/history?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "8d1aefe6-9598-5f2d-b0d2-74decb9b6259",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "laboratory_id": "95e98272-eb5b-53f1-998a-d23356932199",
      "report_identity_id": "b09934b5-92fe-5ed3-a3d5-e13f80cff827",
      "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
      "document_id": "a4f07bf7-b0e0-5e37-a81e-c83f17658bf8",
      "report_type": "Sample laboratory report",
      "report_date": "2026-12-17",
      "notes": "Illustrative example",
      "source": "patient",
      "uploaded_by": "26233dfe-e9f8-5a62-894f-137310a688ab",
      "status": "active",
      "created_at": "2026-12-17T10:00:00Z",
      "supersedes_id": null,
      "correction_reason": "Example correction reason"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.18 Measurements (4 operations)

Current and historical measurement routes distinguish active records and retained corrections. The patient-level history path is implemented.

---

#### `GET /api/v1/patients/{patient_id}/measurements`

| Property | Details |
| --- | --- |
| **Purpose** | List Measurements |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query type (optional): (string; allowed: ["weight", "blood_pressure", "blood_glucose"] \| null); query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MeasurementsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — Error |
| **Backend** | [app/modules/measurements/router.py:155](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/measurements/router.py#L155) (list_measurements). |
| **Angular** | [features/measurements/services/measurement-api.service.ts:107](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/measurements/services/measurement-api.service.ts#L107) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/measurements?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "19a2ca3b-d7db-52a3-a66c-829f7eb01a66",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "type": "weight",
      "value": 65,
      "secondary_value": 1,
      "unit": "kg",
      "measured_at": "2026-12-17T10:00:00Z",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "source": "patient",
      "notes": "Illustrative example",
      "status": "active",
      "supersedes_id": null,
      "correction_reason": "Example correction reason",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/measurements`

| Property | Details |
| --- | --- |
| **Purpose** | Post Measurement |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | required; application/json — MeasurementInput |
| **Success** | 201 — application/json — MeasurementsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — Error |
| **Backend** | [app/modules/measurements/router.py:171](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/measurements/router.py#L171) (post_measurement). |
| **Angular** | [features/measurements/services/measurement-api.service.ts:180](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/measurements/services/measurement-api.service.ts#L180) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/measurements HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "value": 65,
  "unit": "kg",
  "measured_at": "2026-12-17T10:00:00Z",
  "type": "weight"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "19a2ca3b-d7db-52a3-a66c-829f7eb01a66",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "type": "weight",
  "value": 65,
  "secondary_value": 1,
  "unit": "kg",
  "measured_at": "2026-12-17T10:00:00Z",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "source": "patient",
  "notes": "Illustrative example",
  "status": "active",
  "supersedes_id": null,
  "correction_reason": "Example correction reason",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/measurements/{measurement_id}/corrections`

| Property | Details |
| --- | --- |
| **Purpose** | Post Correction |
| **Authentication** | FirebaseBearer. |
| **Parameters** | path measurement_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — MeasurementCorrectionInput |
| **Success** | 201 — application/json — MeasurementsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — Error |
| **Backend** | [app/modules/measurements/router.py:184](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/measurements/router.py#L184) (post_correction). |
| **Angular** | [features/measurements/services/measurement-api.service.ts:204](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/measurements/services/measurement-api.service.ts#L204) |

**Request example**

```http
POST /api/v1/measurements/538284a3-26e6-5f43-84df-e557711a089f/corrections HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "value": 65,
  "unit": "kg",
  "measured_at": "2026-12-17T10:00:00Z",
  "reason": "Example reason for review"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "19a2ca3b-d7db-52a3-a66c-829f7eb01a66",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "type": "weight",
  "value": 65,
  "secondary_value": 1,
  "unit": "kg",
  "measured_at": "2026-12-17T10:00:00Z",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "source": "patient",
  "notes": "Illustrative example",
  "status": "active",
  "supersedes_id": null,
  "correction_reason": "Example correction reason",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/measurements/history`

| Property | Details |
| --- | --- |
| **Purpose** | List Measurement History |
| **Authentication** | FirebaseBearer. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — MeasurementsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — Error |
| **Backend** | [app/modules/measurements/router.py:199](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/measurements/router.py#L199) (list_measurement_history). |
| **Angular** | [features/measurements/services/measurement-api.service.ts:151](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/measurements/services/measurement-api.service.ts#L151) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/measurements/history?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "19a2ca3b-d7db-52a3-a66c-829f7eb01a66",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "type": "weight",
      "value": 65,
      "secondary_value": 1,
      "unit": "kg",
      "measured_at": "2026-12-17T10:00:00Z",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "source": "patient",
      "notes": "Illustrative example",
      "status": "active",
      "supersedes_id": null,
      "correction_reason": "Example correction reason",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.19 Vaccinations (4 operations)

#### `GET /api/v1/patients/{patient_id}/vaccinations`

| Property | Details |
| --- | --- |
| **Purpose** | Get Patient Vaccinations. List active vaccination versions. Supply from and to together as timezone-aware RFC3339 timestamps. They filter the current version's created_at (from inclusive, to exclusive), not administered_on. Corrections use the replacement version's created_at. Results remain ordered by administered_on DESC, id DESC. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VaccinationsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — Error |
| **Backend** | [app/modules/vaccinations/router.py:269](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/vaccinations/router.py#L269) (get_patient_vaccinations). |
| **Angular** | [features/vaccinations/services/vaccination-store.ts:257](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/vaccinations/services/vaccination-store.ts#L257) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/vaccinations?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "2d1c329b-45b4-560e-a0e4-4a0ff6ee7a95",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "vaccine_name": "Sample vaccine",
      "administered_on": "2026-12-17",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "source": "patient",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/patients/{patient_id}/vaccinations`

| Property | Details |
| --- | --- |
| **Purpose** | Post Patient Vaccination |
| **Authentication** | FirebaseBearer. Design actor note: Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | required; application/json — VaccinationInput |
| **Success** | 201 — application/json — VaccinationsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — Error |
| **Backend** | [app/modules/vaccinations/router.py:300](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/vaccinations/router.py#L300) (post_patient_vaccination). |
| **Angular** | [features/vaccinations/services/vaccination-store.ts:323](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/vaccinations/services/vaccination-store.ts#L323) |

**Request example**

```http
POST /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/vaccinations HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "consultation_id": "3874a42d-267f-555a-b379-50f8f9955a89",
  "vaccine_name": "Sample vaccine",
  "administered_on": "2026-12-17"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "2d1c329b-45b4-560e-a0e4-4a0ff6ee7a95",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "vaccine_name": "Sample vaccine",
  "administered_on": "2026-12-17",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "source": "patient",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/vaccinations/{record_id}/versions`

| Property | Details |
| --- | --- |
| **Purpose** | Post Vaccination Version |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record for own self-reported record; Verified Doctor: current category grant; clinical writes also require patient-approved consultation for own authored record. |
| **Parameters** | path record_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — VaccinationVersionInput |
| **Success** | 201 — application/json — VaccinationsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — Error |
| **Backend** | [app/modules/vaccinations/router.py:325](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/vaccinations/router.py#L325) (post_vaccination_version). |
| **Angular** | [features/vaccinations/services/vaccination-store.ts:409](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/vaccinations/services/vaccination-store.ts#L409) |

**Request example**

```http
POST /api/v1/vaccinations/f2422d6f-a581-5c13-9eb3-b867c8f7753c/versions HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{
  "consultation_id": "3874a42d-267f-555a-b379-50f8f9955a89",
  "vaccine_name": "Sample vaccine",
  "administered_on": "2026-12-17",
  "reason": "Example reason for review"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "2d1c329b-45b4-560e-a0e4-4a0ff6ee7a95",
  "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "vaccine_name": "Sample vaccine",
  "administered_on": "2026-12-17",
  "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
  "source": "patient",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/vaccinations/{record_id}/history`

| Property | Details |
| --- | --- |
| **Purpose** | Get Vaccination History |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record or Verified Doctor: current category grant; clinical writes also require patient-approved consultation. |
| **Parameters** | path record_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — VaccinationsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — Error |
| **Backend** | [app/modules/vaccinations/router.py:356](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/vaccinations/router.py#L356) (get_vaccination_history). |
| **Angular** | [features/vaccinations/services/vaccination-store.ts:154](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/vaccinations/services/vaccination-store.ts#L154) |

**Request example**

```http
GET /api/v1/vaccinations/f2422d6f-a581-5c13-9eb3-b867c8f7753c/history?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "2d1c329b-45b4-560e-a0e4-4a0ff6ee7a95",
      "patient_user_id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
      "vaccine_name": "Sample vaccine",
      "administered_on": "2026-12-17",
      "recorded_by": "77f7914e-fb9f-5161-b7d2-1e40945841c8",
      "source": "patient",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.20 Notifications (2 operations)

Read and mark current user notifications; in-app notifications only.

---

#### `GET /api/v1/me/notifications`

| Property | Details |
| --- | --- |
| **Purpose** | Get Notifications |
| **Authentication** | FirebaseBearer. Design actor note: Own account. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query unread (optional): (boolean \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — NotificationsReadPage |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — NotificationsErrorResponse |
| **Backend** | [app/modules/notifications/router.py:78](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/notifications/router.py#L78) (get_notifications). |
| **Angular** | [features/patients/pages/patient-notifications/patient-notification.store.ts:155](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-notifications/patient-notification.store.ts#L155); [features/patients/pages/patient-notifications/patient-notification.store.ts:178](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-notifications/patient-notification.store.ts#L178) |

**Request example**

```http
GET /api/v1/me/notifications?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "0e8eeff0-5918-5d72-bc89-79b5a907ce1a",
      "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
      "notification_type": "example",
      "title": "Demo clinical record",
      "body": "example",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/notifications/{notification_id}/read`

| Property | Details |
| --- | --- |
| **Purpose** | Post Notification Read |
| **Authentication** | FirebaseBearer. Design actor note: Own account. |
| **Parameters** | path notification_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — NotificationsRead |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500 — application/json — NotificationsErrorResponse |
| **Backend** | [app/modules/notifications/router.py:106](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/notifications/router.py#L106) (post_notification_read). |
| **Angular** | [features/patients/pages/patient-notifications/patient-notification.store.ts:109](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/patients/pages/patient-notifications/patient-notification.store.ts#L109) |

**Request example**

```http
POST /api/v1/notifications/f992dbd8-6549-5cd6-889a-afea6df4ac33/read HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "0e8eeff0-5918-5d72-bc89-79b5a907ce1a",
  "user_id": "27b570e5-f054-5bb5-afaa-2fc9dad25b9a",
  "notification_type": "example",
  "title": "Demo clinical record",
  "body": "example",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.21 Operations And Activity (7 operations)

Privileged operational APIs and patient-own activity. No clinical access is granted merely by administrative role.

---

#### `GET /api/v1/admin/operations`

| Property | Details |
| --- | --- |
| **Purpose** | Get Operations |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — OperationalSummary |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/modules/operations/router.py:56](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L56) (get_operations). |
| **Angular** | [features/operations-activity/operations-activity-api.service.ts:42](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/operations-activity/operations-activity-api.service.ts#L42); [features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts:65](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts#L65) |

**Request example**

```http
GET /api/v1/admin/operations HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "pending_verifications": 1,
  "active_organizations": 1,
  "failed_jobs": 1,
  "last_backup_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 401 Unauthorized**

Representative missing-credential error from authentication dependency.

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "AUTHENTICATION_REQUIRED",
  "message": "Authentication is required.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/operations/reminder-health`

| Property | Details |
| --- | --- |
| **Purpose** | Get Reminder Health |
| **Authentication** | FirebaseBearer. |
| **Parameters** | None declared. |
| **Request body** | None declared. |
| **Success** | 200 — application/json — ReminderHealth |
| **Declared errors** | None listed; shared middleware/errors still apply. |
| **Backend** | [app/modules/operations/router.py:62](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L62) (get_reminder_health). |
| **Angular** | [features/administration/reminder-health/reminder-health.ts:117](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/reminder-health/reminder-health.ts#L117) |

**Request example**

```http
GET /api/v1/admin/operations/reminder-health HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "doses": {"status": "unknown", "last_completed_at": "2026-12-17T10:00:00Z"},
  "vaccinations": {"status": "unknown", "last_completed_at": "2026-12-17T10:00:00Z"}
}
```

**Error response example — 401 Unauthorized**

Representative missing-credential error from authentication dependency.

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "AUTHENTICATION_REQUIRED",
  "message": "Authentication is required.",
  "field_errors": {},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/jobs`

| Property | Details |
| --- | --- |
| **Purpose** | Get Jobs |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; allowed: ["pending", "running", "succeeded", "failed", "cancelled"] \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — JobStatusPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/operations/router.py:69](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L69) (get_jobs). |
| **Angular** | [features/administration/admin-dashboard/admin-dashboard.service.ts:90](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/admin-dashboard/admin-dashboard.service.ts#L90) |

**Request example**

```http
GET /api/v1/admin/jobs?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "page": 1,
  "page_size": 20,
  "total": 1,
  "items": [
    {
      "id": "10e36c55-36df-5d35-a1ed-b35fd4ecec24",
      "job_type": "example",
      "status": "pending",
      "attempt_count": 0,
      "error_code": null,
      "updated_at": "2026-12-17T10:00:00Z"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/jobs/{job_id}/retry`

| Property | Details |
| --- | --- |
| **Purpose** | Post Retry |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | path job_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; application/json — app__modules__operations__schemas__ReasonInput |
| **Success** | 202 — application/json — JobStatus |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/operations/router.py:82](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L82) (post_retry). |
| **Angular** | [features/operations-activity/operations-activity-api.service.ts:64](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/operations-activity/operations-activity-api.service.ts#L64) |

**Request example**

```http
POST /api/v1/admin/jobs/a033edaf-a819-5d47-8d65-3a602d5acde5/retry HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 202 Accepted
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "10e36c55-36df-5d35-a1ed-b35fd4ecec24",
  "job_type": "example",
  "status": "pending",
  "attempt_count": 0,
  "error_code": null,
  "updated_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/audit-events`

| Property | Details |
| --- | --- |
| **Purpose** | Get Audit |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query action (optional): (string; max length=200 \| null); query from (optional): (string (date-time) \| null); query to (optional): (string (date-time) \| null); query request_id (optional): (string (uuid) \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — AuditEventsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/operations/router.py:102](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L102) (get_audit). |
| **Angular** | [features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts:92](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts#L92); [features/administration/admin-dashboard/admin-dashboard.service.ts:91](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/admin-dashboard/admin-dashboard.service.ts#L91) |

**Request example**

```http
GET /api/v1/admin/audit-events?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "page": 1,
  "page_size": 20,
  "total": 1,
  "items": [
    {
      "id": "c01bc29b-a056-5d97-8a8f-e87ff1988a0c",
      "actor_user_id": "6ebe8e22-1d9b-57d0-9814-7264c7ca13af",
      "actor_client_id": "4f69ecbc-df90-534d-9079-5698c54b2858",
      "action": "prescription.created",
      "target_type": "example",
      "target_id": "97ffa3b0-0d88-5119-9551-1fc642b390f5",
      "outcome": "reviewed",
      "request_id": "example",
      "metadata": {},
      "created_at": "2026-12-17T10:00:00Z"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/patients/{patient_id}/activity`

| Property | Details |
| --- | --- |
| **Purpose** | Get Activity |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own record. |
| **Parameters** | path patient_id (required): string (uuid); query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — PatientActivityPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/operations/router.py:118](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L118) (get_activity). |
| **Angular** | [features/operations-activity/operations-activity-api.service.ts:59](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/operations-activity/operations-activity-api.service.ts#L59) |

**Request example**

```http
GET /api/v1/patients/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1/activity?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "page": 1,
  "page_size": 20,
  "total": 1,
  "items": [
    {
      "id": "14447679-a0ff-5762-8a02-cf81ce7e8031",
      "action": "prescription.created",
      "target_type": "example",
      "target_id": "97ffa3b0-0d88-5119-9551-1fc642b390f5",
      "outcome": "reviewed",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/backups`

| Property | Details |
| --- | --- |
| **Purpose** | Get Backups |
| **Authentication** | FirebaseBearer. Design actor note: Admin or Super Admin: delegated administrative permissions. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — BackupPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/operations/router.py:131](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/operations/router.py#L131) (get_backups). |
| **Angular** | [features/administration/admin-dashboard/admin-dashboard.service.ts:92](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/admin-dashboard/admin-dashboard.service.ts#L92) |

**Request example**

```http
GET /api/v1/admin/backups?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "page": 1,
  "page_size": 20,
  "total": 1,
  "items": [
    {
      "id": "11d8fb63-6cdd-53d9-976e-6b75d1b870eb",
      "status": "running",
      "database_included": false,
      "files_included": false,
      "started_at": "2026-12-17T10:00:00Z",
      "finished_at": "2026-12-17T10:00:00Z",
      "restore_check_status": "not_run",
      "restore_checked_at": "2026-12-17T10:00:00Z",
      "error_code": null
    }
  ]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.22 Integration Management (7 operations)

#### `GET /api/v1/admin/integration-clients/eligible-laboratories`

| Property | Details |
| --- | --- |
| **Purpose** | Get Eligible Laboratories. Return active laboratories with an eligible approved Lab Staff member. |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — EligibleLaboratoriesReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:52](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L52) (get_eligible_laboratories). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:72](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L72) |

**Request example**

```http
GET /api/v1/admin/integration-clients/eligible-laboratories?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [{"id": "3656d266-ea05-56db-890d-5be0222a7038", "name": "Demo entry"}],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/integration-clients`

| Property | Details |
| --- | --- |
| **Purpose** | Post Integration Client |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | None declared. |
| **Request body** | required; application/json — IntegrationClientInput |
| **Success** | 201 — application/json — CredentialCreated |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:70](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L70) (post_integration_client). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:92](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L92) |

**Request example**

```http
POST /api/v1/admin/integration-clients HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "name": "Demo entry",
  "scopes": ["reports:write"],
  "expires_at": "2026-12-18T10:00:00Z"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "client": {
    "id": "1a99752a-e7a7-585e-9f77-a481a41eb95b",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "name": "Demo entry",
    "scopes": ["reports:write"],
    "status": "pending",
    "expires_at": "2026-12-18T10:00:00Z",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "credential": "<one-time-credential>"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/integration-clients`

| Property | Details |
| --- | --- |
| **Purpose** | Get Integration Clients |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20 |
| **Request body** | None declared. |
| **Success** | 200 — application/json — IntegrationClientsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:82](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L82) (get_integration_clients). |
| **Angular** | [features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts:62](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/super-admin-dashboard/super-admin-dashboard-api.service.ts#L62); [features/administration/integration-clients/integration-clients-api.service.ts:58](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L58) |

**Request example**

```http
GET /api/v1/admin/integration-clients?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "1a99752a-e7a7-585e-9f77-a481a41eb95b",
      "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
      "name": "Demo entry",
      "scopes": ["reports:write"],
      "status": "pending",
      "expires_at": "2026-12-18T10:00:00Z",
      "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
      "created_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/integration-clients/{client_id}/rotate`

| Property | Details |
| --- | --- |
| **Purpose** | Post Rotate Integration Client |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path client_id (required): string (uuid) |
| **Request body** | required; application/json — RotateCredential |
| **Success** | 201 — application/json — CredentialCreated |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:96](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L96) (post_rotate_integration_client). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:113](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L113) |

**Request example**

```http
POST /api/v1/admin/integration-clients/a7bda147-e3c9-5496-8e79-967b27842967/rotate HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{
  "expires_at": "2026-12-18T10:00:00Z",
  "reason": "Example reason for review"
}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "client": {
    "id": "1a99752a-e7a7-585e-9f77-a481a41eb95b",
    "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
    "name": "Demo entry",
    "scopes": ["reports:write"],
    "status": "pending",
    "expires_at": "2026-12-18T10:00:00Z",
    "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
    "created_at": "2026-12-17T10:00:00Z"
  },
  "credential": "<one-time-credential>"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/integration-clients/{client_id}/revoke`

| Property | Details |
| --- | --- |
| **Purpose** | Post Revoke Integration Client |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path client_id (required): string (uuid) |
| **Request body** | required; application/json — app__modules__integrations__schemas__ReasonInput |
| **Success** | 201 — application/json — IntegrationClientRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:108](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L108) (post_revoke_integration_client). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:120](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L120) |

**Request example**

```http
POST /api/v1/admin/integration-clients/a7bda147-e3c9-5496-8e79-967b27842967/revoke HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "1a99752a-e7a7-585e-9f77-a481a41eb95b",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "name": "Demo entry",
  "scopes": ["reports:write"],
  "status": "pending",
  "expires_at": "2026-12-18T10:00:00Z",
  "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/admin/integration-clients/{client_id}/suspend`

| Property | Details |
| --- | --- |
| **Purpose** | Post Suspend Integration Client |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | path client_id (required): string (uuid) |
| **Request body** | required; application/json — app__modules__integrations__schemas__ReasonInput |
| **Success** | 201 — application/json — IntegrationClientRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:120](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L120) (post_suspend_integration_client). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:120](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L120) |

**Request example**

```http
POST /api/v1/admin/integration-clients/a7bda147-e3c9-5496-8e79-967b27842967/suspend HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
Content-Type: application/json
```

```json
{"reason": "Example reason for review"}
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "1a99752a-e7a7-585e-9f77-a481a41eb95b",
  "organization_id": "2552748a-1cbe-5705-81ae-d4afa51f5654",
  "name": "Demo entry",
  "scopes": ["reports:write"],
  "status": "pending",
  "expires_at": "2026-12-18T10:00:00Z",
  "created_by": "d86f2d3b-6a57-5337-8773-23a4e4cc5a17",
  "created_at": "2026-12-17T10:00:00Z"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /api/v1/admin/integration-submissions`

| Property | Details |
| --- | --- |
| **Purpose** | Get Integration Submissions |
| **Authentication** | FirebaseBearer. Design actor note: Super Admin. |
| **Parameters** | query page (optional): integer; min=1; default=1; query page_size (optional): integer; min=1; max=100; default=20; query status (optional): (string; max length=200 \| null) |
| **Request body** | None declared. |
| **Success** | 200 — application/json — IntegrationSubmissionsReadPage |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/router.py:132](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/router.py#L132) (get_integration_submissions). |
| **Angular** | [features/administration/integration-clients/integration-clients-api.service.ts:82](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/administration/integration-clients/integration-clients-api.service.ts#L82) |

**Request example**

```http
GET /api/v1/admin/integration-submissions?page=1&page_size=20 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "items": [
    {
      "id": "88b7234d-1b71-5313-b21e-37a7e2592e20",
      "client_id": "a7bda147-e3c9-5496-8e79-967b27842967",
      "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
      "external_report_id": "DEMO-REPORT-001",
      "status": "received",
      "received_at": "2026-12-17T10:00:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.23 Integration Reports (2 operations)

Mock integration client key and reports:write scope; integration endpoints are for eligible clients, not normal Angular users.

---

#### `POST /api/v1/integrations/reports`

| Property | Details |
| --- | --- |
| **Purpose** | Create Report |
| **Authentication** | IntegrationKey. Design actor note: Active matching lab client with reports:write. |
| **Parameters** | header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; multipart/form-data — Body_create_report_api_v1_integrations_reports_post |
| **Success** | 201 — application/json — IntegrationSubmissionRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/report_router.py:62](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/report_router.py#L62) (create_report). |
| **Angular** | No matching call site identified in this static review. |

**Request example**

```http
POST /api/v1/integrations/reports HTTP/1.1
Host: 127.0.0.1:8000
X-API-Key: <integration-api-key>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: multipart/form-data; boundary=demo-boundary
```

Multipart form fields (illustrative upload; let the client construct the boundary):

```http
file: sample.pdf (file bytes; application/pdf)
request_token: <request-token>
external_report_id: DEMO-REPORT-001
report_type: Sample laboratory report
lab_reference: DEMO-LAB-001
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a4f477ac-7338-5385-8580-670e18866487",
  "client_id": "a7bda147-e3c9-5496-8e79-967b27842967",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "external_report_id": "DEMO-REPORT-001",
  "status": "received",
  "received_at": "2026-12-17T10:00:00Z",
  "idempotency_key": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `POST /api/v1/integrations/reports/{report_id}/versions`

| Property | Details |
| --- | --- |
| **Purpose** | Correct Report |
| **Authentication** | IntegrationKey. Design actor note: Same active lab client with reports:write. |
| **Parameters** | path report_id (required): string (uuid); header Idempotency-Key (required): string; min length=8; max length=128 |
| **Request body** | required; multipart/form-data — Body_correct_report_api_v1_integrations_reports__report_id__versions_post |
| **Success** | 201 — application/json — IntegrationSubmissionRead |
| **Declared errors** | 422 — application/json — HTTPValidationError |
| **Backend** | [app/modules/integrations/report_router.py:91](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/integrations/report_router.py#L91) (correct_report). |
| **Angular** | No matching call site identified in this static review. |

**Request example**

```http
POST /api/v1/integrations/reports/a80628a6-4a3a-570b-8b6d-2a27363dc11d/versions HTTP/1.1
Host: 127.0.0.1:8000
X-API-Key: <integration-api-key>
Idempotency-Key: demo-idempotency-key-001
Accept: application/json
Content-Type: multipart/form-data; boundary=demo-boundary
```

Multipart form fields (illustrative upload; let the client construct the boundary):

```http
file: sample.pdf (file bytes; application/pdf)
request_token: <request-token>
external_report_id: DEMO-REPORT-001
report_type: Sample laboratory report
lab_reference: DEMO-LAB-001
reason: Example reason for review
```

**Success response example**

```http
HTTP/1.1 201 Created
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/json
```

```json
{
  "id": "a4f477ac-7338-5385-8580-670e18866487",
  "client_id": "a7bda147-e3c9-5496-8e79-967b27842967",
  "upload_request_id": "14c739e7-4f07-50c5-8692-66138308e658",
  "external_report_id": "DEMO-REPORT-001",
  "status": "received",
  "received_at": "2026-12-17T10:00:00Z",
  "idempotency_key": "example"
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

### 3.24 Fhir Export (2 operations)

Read-only limited FHIR R4 Patient and MedicationRequest exports. No search or write; success uses application/fhir+json. Current grant/ownership and exportable resource state required.

---

#### `GET /fhir/r4/Patient/{patient_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Export a limited FHIR R4 (4.0.1) Patient. Allowed actor: patient reading their own record or verified doctor with a current history_allergies grant. Returns only identity fields: internal UUID id, urn:medilink:patient identifier, authorized display name, and birthDate when available. Successful responses use application/fhir+json; inaccessible resources are concealed. FHIR search, write operations, and full server conformance are not supported. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own resource or verified doctor: current history_allergies grant. |
| **Parameters** | path patient_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/fhir+json — FhirPatient |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — object {code (required): string; message (required): string; field_errors (optional): object map of array of string; request_id (required): string} |
| **Backend** | [app/modules/fhir/router.py:55](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/fhir/router.py#L55) (get_patient_export). |
| **Angular** | [features/fhir-exports/fhir-exports-api.service.ts:14](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/fhir-exports/fhir-exports-api.service.ts#L14) |

**Request example**

```http
GET /fhir/r4/Patient/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/fhir+json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/fhir+json
```

```json
{
  "resourceType": "Patient",
  "id": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1",
  "identifier": [
    {
      "system": "urn:medilink:patient",
      "value": "1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1"
    }
  ],
  "name": [{"text": "Demo User"}]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

---

#### `GET /fhir/r4/MedicationRequest/{item_id}`

| Property | Details |
| --- | --- |
| **Purpose** | Export one doctor-issued FHIR R4 (4.0.1) MedicationRequest. Allowed actor: patient reading their own item or verified doctor with a current prescriptions grant. One resource per doctor-issued item; patient-source and external-system items return 404 even if reviewed. Draft or missing issued_at returns 409. Maps active to active, completed to completed, discontinued to stopped, cancelled and superseded to cancelled. The subject references Patient/{patient_uuid}; requester is omitted until Practitioner export is supported. Successful responses use application/fhir+json; FHIR search, write operations, Bundles, SMART authentication, and full server conformance are not supported. |
| **Authentication** | FirebaseBearer. Design actor note: Patient: own item or verified doctor: current prescriptions grant. |
| **Parameters** | path item_id (required): string (uuid) |
| **Request body** | None declared. |
| **Success** | 200 — application/fhir+json — FhirMedicationRequest |
| **Declared errors** | 400, 401, 403, 404, 409, 422, 429, 500, 503 — application/json — object {code (required): string; message (required): string; field_errors (optional): object map of array of string; request_id (required): string} |
| **Backend** | [app/modules/fhir/router.py:86](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/modules/fhir/router.py#L86) (get_medication_request_export). |
| **Angular** | [features/fhir-exports/fhir-exports-api.service.ts:20](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/features/fhir-exports/fhir-exports-api.service.ts#L20) |

**Request example**

```http
GET /fhir/r4/MedicationRequest/9f7c4635-5f26-5df2-83c8-8e35bdeb1c4f HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <firebase-id-token>
Accept: application/fhir+json
```

Request body: absent; send no JSON payload.

**Success response example**

```http
HTTP/1.1 200 OK
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
Content-Type: application/fhir+json
```

```json
{
  "resourceType": "MedicationRequest",
  "id": "9f7c4635-5f26-5df2-83c8-8e35bdeb1c4f",
  "status": "active",
  "intent": "order",
  "subject": {"reference": "Patient/1be00bfb-39d0-54f7-88c8-2ffe7fa2f3e1"},
  "medicationCodeableConcept": {"text": "Demo User"},
  "authoredOn": "2026-12-17T10:00:00Z",
  "dosageInstruction": [{"text": "Demo User", "asNeededBoolean": false}]
}
```

**Error response example — 422 Unprocessable Entity**

Representative request validation error (global handler; some business errors use different envelopes).

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Cache-Control: no-store
X-Request-ID: cd4ab906-ca9a-54d3-82fc-f54307c1ad95
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request input.",
  "field_errors": {"request": ["Invalid value."]},
  "request_id": "cd4ab906-ca9a-54d3-82fc-f54307c1ad95"
}
```

## 4. Using examples in API workflows

Section 3 contains the request, successful response, and representative error for every operation. The examples show the wire format, including request headers, query parameters, JSON bodies, and special response types. [MediLink-OpenAPI.json](MediLink-OpenAPI.json) remains the original runtime schema for this same pinned baseline; the explanatory examples in the contract do not alter the API.

### 4.1 Access and patient workflows

- Sign in through Firebase, then use GET /api/v1/me to resolve the local identity. Use the correct patient or professional role, actual resource UUIDs and current authorization state. Do not copy the example tokens or IDs into a live environment.
- OCR: upload an eligible private prescription document; submit the OCR job with an idempotency key; poll its job ID; review and correct the suggestions; save an unconfirmed patient draft. The explicit confirmation is separate. See [OCR implementation notes](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/docs/api/prescription-ocr.md).
- Prescription lifecycle: load the current version, provide applicable version parameters on edits and actions, and handle 409 by refreshing the record before retrying. PDF and private file routes return bytes; do not parse them as JSON.
- FHIR exports are limited read-only resources; use the correct Accept media type. No search, write, or live FHIR-server conformance is implied.
### 4.2 Using error examples

The per-operation example error is representative. The declared response codes in each endpoint still apply. Other business-level errors can contain a different safe code or FastAPI detail, depending on the handler. The shared 422 response is generated by the application request-validation handler; 401 examples come from the corresponding authentication dependency. A 500 example for health checks represents the global unexpected-error handler.

Use a fresh idempotency key for each new logical mutation, retaining it for retries of the same payload. For file uploads use multipart form data and let the client set the boundary. A 204 response contains no body.

## 5. Frontend integration and contract differences

### 5.1 Static integration trace

132 of 137 runtime method/path operations have a traced Angular client call site (96.4%). This includes direct literal/template paths and manually resolved helper-based calls. It is route-level source traceability, not a pass rate for schemas, authorization, UI reachability or live execution.

The following operations did not have an identified Angular client call in the review. Integration report routes are intentionally non-Angular API-key client interfaces; health endpoints are operational. For other entries, confirm whether UI integration is expected in MVP.

- GET /api/v1/health/database
- GET /health
- POST /api/v1/integrations/reports
- POST /api/v1/integrations/reports/{report_id}/versions
- POST /api/v1/organizations
### 5.2 Differences from the design baseline

The repository’s 2 November 2026 design OpenAPI has 130 operations and 176 schemas. Exact method/path comparison yields eight runtime-only operations and one design-only operation. The current runtime includes the patient-level measurements history endpoint; update clients and documentation that refer to the older measurement-ID history path.

- Runtime only: GET /api/v1/admin/medicines
- Runtime only: GET /api/v1/admin/operations/reminder-health
- Runtime only: GET /api/v1/admin/organizations/{organization_id}
- Runtime only: GET /api/v1/health/database
- Runtime only: GET /api/v1/me/prescription-share-claims
- Runtime only: GET /api/v1/patients/{patient_id}/measurements/history
- Runtime only: GET /health
- Runtime only: POST /api/v1/registration/availability
- Design only: GET /api/v1/measurements/{measurement_id}/history

Schema and behavior notes: current private content download emits a file even though generated OpenAPI has an unspecified application/json schema. Global validation handler emits a custom 422 envelope, while several operations expose default HTTPValidationError in OpenAPI. MFA remains in the UAT privileged administrative service. These are documentation and integration follow-ups, not newly asserted live defects.

Design reference: [02_API_CONTRACT.md](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/docs/reference-contract/02_API_CONTRACT.md) and [03_OPENAPI.json](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/docs/reference-contract/03_OPENAPI.json). Current frontend trace uses [AuthService](https://github.com/nexora-neural/medilink-frontend/blob/2bfe2b81458c2ef7d8665092d19e18b9ed6c5cdc/src/app/core/auth.service.ts) and the per-operation client sources listed in section 3.

## 6. Schema dictionary

All 207 component schemas generated by FastAPI are documented alphabetically. A field marked required must be included; optional fields may be omitted; null is permitted only where the type explicitly contains null. Read and write schemas are different contracts. Constraints shown are generated schema constraints; validators and service policies may add cross-field or state requirements. “Additional properties forbidden” reflects additionalProperties: false, not a blanket rule for all models.

### AccessGrantsRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `professional_user_id` — **required**: `string (uuid)`
- `organization_id` — **required**: `(string (uuid) | null)`
- `allow_consultation` — **required**: `boolean`
- `status` — **required**: `string; allowed: ["active", "expired", "revoked"]`
- `starts_at` — **required**: `string (date-time)`
- `expires_at` — **required**: `string (date-time)`
- `revoked_at` — **required**: `(string (date-time) | null)`
- `created_at` — **required**: `string (date-time)`

### AccountDecision

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000; pattern="^[^\\x00]+$"`
- `status` — **required**: `string; allowed: ["active", "suspended", "disabled"]`

### AccountStatus

string; allowed: ["active", "pending", "suspended", "disabled"]

### AccountSupportErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### AccountUpdateRequest

Object; additional properties forbidden.

- `display_name` — **optional**: `(string; min length=1; max length=150 | null)`
- `phone` — **optional**: `(string; max length=32 | null)`

### ActionResult

- `id` — **required**: `string (uuid)`
- `status` — **required**: `string`
- `updated_at` — **required**: `string (date-time)`

### AdherenceDoseRead

- `id` — **required**: `string (uuid)`
- `scheduled_for` — **required**: `string (date-time)`
- `medicine` — **required**: `string`
- `response` — **required**: `string; allowed: ["taken", "skipped", "unreported"]`

### AdherenceRead

- `period_from` — **required**: `string (date-time)`
- `period_to` — **required**: `string (date-time)`
- `taken` — **required**: `integer`
- `skipped` — **required**: `integer`
- `unreported` — **required**: `integer`
- `eligible` — **required**: `integer`
- `percentage` — **required**: `(number | null)`
- `label` — **optional**: `string; fixed: "Patient-reported adherence"; default="Patient-reported adherence"`
- `doses` — **optional**: `(array of AdherenceDoseRead | null)`

### AdminRoleInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000; pattern="^[^\\x00]+$"`
- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `string; fixed: "admin"`

### app__modules__clinical_records__schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### app__modules__consultations__schemas__PatientIdentity

Object; additional properties forbidden.

- `patient_user_id` — **required**: `string (uuid)`
- `display_name` — **required**: `string`
- `date_of_birth` — **optional**: `(string (date) | null)`

### app__modules__dispensing__schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### app__modules__identity__schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000; pattern="^[^\\x00]+$"`

### app__modules__integrations__schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### app__modules__laboratory__schemas__PatientIdentity

- `patient_user_id` — **required**: `string (uuid)`
- `display_name` — **required**: `string`
- `date_of_birth` — **optional**: `(string (date) | null)`

### app__modules__operations__schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### app__modules__prescriptions__share_schemas__PatientIdentity

Object; additional properties forbidden.

- `patient_user_id` — **required**: `string (uuid)`
- `display_name` — **required**: `string`
- `date_of_birth` — **optional**: `(string (date) | null)`

### app__modules__prescriptions__share_schemas__ProfessionalIdentity

Object; additional properties forbidden.

- `user_id` — **required**: `string (uuid)`
- `display_name` — **required**: `string`
- `role` — **required**: `string; allowed: ["doctor", "pharmacist", "lab_staff"]`
- `verification_status` — **required**: `string`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `organization_name` — **optional**: `(string | null)`

### app__modules__prescriptions__share_schemas__ReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### app__modules__profiles__doctor_qr__schemas__ProfessionalIdentity

Object; additional properties forbidden.

- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `string; fixed: "doctor"`
- `display_name` — **required**: `string`
- `verification_status` — **required**: `string`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `organization_name` — **optional**: `(string | null)`

### AuditEventsReadPage

Object; additional properties forbidden.

- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`
- `items` — **required**: `array of AuditRead`

### AuditRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `actor_user_id` — **required**: `(string (uuid) | null)`
- `actor_client_id` — **required**: `(string (uuid) | null)`
- `action` — **required**: `string`
- `target_type` — **required**: `string`
- `target_id` — **required**: `(string (uuid) | null)`
- `outcome` — **required**: `string`
- `request_id` — **required**: `string`
- `metadata` — **required**: `object`
- `created_at` — **required**: `string (date-time)`

### AvailabilityRequest

- `field` — **required**: `string; allowed: ["email", "phone"]`
- `value` — **required**: `string; min length=1; max length=254`

### BackupPage

Object; additional properties forbidden.

- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`
- `items` — **required**: `array of BackupRead`

### BackupRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `status` — **required**: `string; allowed: ["running", "succeeded", "failed"]`
- `database_included` — **required**: `boolean`
- `files_included` — **required**: `boolean`
- `started_at` — **required**: `string (date-time)`
- `finished_at` — **required**: `(string (date-time) | null)`
- `restore_check_status` — **required**: `string; allowed: ["not_run", "passed", "failed"]`
- `restore_checked_at` — **required**: `(string (date-time) | null)`
- `error_code` — **required**: `(string | null)`

### Body_correct_report_api_v1_integrations_reports__report_id__versions_post

- `file` — **required**: `string [application/octet-stream]`
- `request_token` — **required**: `string; min length=1; max length=256`
- `external_report_id` — **required**: `string; min length=1; max length=150`
- `report_type` — **required**: `string; min length=1; max length=200`
- `lab_reference` — **required**: `string; min length=1; max length=150`
- `reason` — **required**: `string; min length=1; max length=1000`
- `report_date` — **optional**: `(string (date) | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`

### Body_create_report_api_v1_integrations_reports_post

- `file` — **required**: `string [application/octet-stream]`
- `request_token` — **required**: `string; min length=1; max length=256`
- `external_report_id` — **required**: `string; min length=1; max length=150`
- `report_type` — **required**: `string; min length=1; max length=200`
- `lab_reference` — **required**: `string; min length=1; max length=150`
- `report_date` — **optional**: `(string (date) | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`

### Body_upload_patient_document_api_v1_patients__patient_id__documents_post

- `file` — **required**: `string [application/octet-stream]`
- `document_type` — **required**: `string`
- `upload_request_id` — **optional**: `(string (uuid) | null)`
- `verification_application_id` — **optional**: `(string (uuid) | null)`
- `supersedes_id` — **optional**: `(string (uuid) | null)`
- `correction_reason` — **optional**: `(string | null)`
- `stage_for_report` — **optional**: `boolean; default=false`

### Body_upload_verification_document_api_v1_me_verification_documents_post

- `file` — **required**: `string [application/octet-stream]`
- `document_type` — **required**: `string`
- `upload_request_id` — **optional**: `(string (uuid) | null)`
- `verification_application_id` — **optional**: `(string (uuid) | null)`
- `supersedes_id` — **optional**: `(string (uuid) | null)`

### ClaimInput

Object; additional properties forbidden.

- `claim_token` — **required**: `string; min length=1; max length=256`
- `organization_id` — **required**: `string (uuid)`

### ClinicalErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **optional**: `object map of array of string`
- `request_id` — **required**: `string`

### ClinicalInput

Object; additional properties forbidden.

- `consultation_id` — **optional**: `(string (uuid) | null)`
- `type` — **required**: `string; allowed: ["condition", "diagnosis", "allergy", "note"]`
- `title` — **required**: `string; min length=1; max length=200`
- `description` — **optional**: `(string; max length=8000 | null)`
- `clinical_code` — **optional**: `(string; max length=100 | null)`
- `recorded_at` — **required**: `string (date-time)`

### ClinicalRecordListItem

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `consultation_id` — **optional**: `(string (uuid) | null)`
- `type` — **required**: `string; allowed: ["condition", "diagnosis", "allergy", "note"]`
- `title` — **required**: `string`
- `description` — **optional**: `(string | null)`
- `clinical_code` — **optional**: `(string | null)`
- `source` — **required**: `RecordSource`
- `recorded_by` — **required**: `string (uuid)`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `status` — **required**: `ClinicalRecordStatus`
- `recorded_at` — **required**: `string (date-time)`
- `created_at` — **required**: `string (date-time)`
- `supersedes_id` — **optional**: `(string (uuid) | null)`
- `correction_reason` — **optional**: `(string | null)`
- `recorded_by_name` — **optional**: `(string | null)`

### ClinicalRecordRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `consultation_id` — **optional**: `(string (uuid) | null)`
- `type` — **required**: `string; allowed: ["condition", "diagnosis", "allergy", "note"]`
- `title` — **required**: `string`
- `description` — **optional**: `(string | null)`
- `clinical_code` — **optional**: `(string | null)`
- `source` — **required**: `RecordSource`
- `recorded_by` — **required**: `string (uuid)`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `status` — **required**: `ClinicalRecordStatus`
- `recorded_at` — **required**: `string (date-time)`
- `created_at` — **required**: `string (date-time)`
- `supersedes_id` — **optional**: `(string (uuid) | null)`
- `correction_reason` — **optional**: `(string | null)`

### ClinicalRecordReadPage

- `items` — **required**: `array of ClinicalRecordListItem`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### ClinicalRecordStatus

string; allowed: ["active", "entered_in_error", "superseded", "resolved"]

### ClinicalVersionInput

Object; additional properties forbidden.

- `consultation_id` — **optional**: `(string (uuid) | null)`
- `type` — **required**: `string; allowed: ["condition", "diagnosis", "allergy", "note"]`
- `title` — **required**: `string; min length=1; max length=200`
- `description` — **optional**: `(string; max length=8000 | null)`
- `clinical_code` — **optional**: `(string; max length=100 | null)`
- `recorded_at` — **required**: `string (date-time)`
- `reason` — **required**: `string; min length=1; max length=1000`

### ClinicalWriteErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### ConsultationEnd

Object; additional properties forbidden.

- `summary` — **optional**: `string; max length=4000; default=""`

### ConsultationErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### ConsultationInput

Object; additional properties forbidden.

- `grant_id` — **required**: `string (uuid)`

### ConsultationsRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `doctor_user_id` — **required**: `string (uuid)`
- `organization_id` — **required**: `(string (uuid) | null)`
- `grant_id` — **required**: `string (uuid)`
- `started_at` — **required**: `string (date-time)`
- `ended_at` — **required**: `(string (date-time) | null)`
- `summary` — **required**: `(string | null)`

### ConsultationsReadPage

Object; additional properties forbidden.

- `items` — **required**: `array of ConsultationsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### CorrectionDecision

Object; additional properties forbidden.

- `request_status` — **required**: `string; allowed: ["accepted", "rejected", "resolved"]`
- `reason` — **required**: `string; min length=1; max length=1000`
- `replacement_record_id` — **optional**: `(string (uuid) | null)`

### CredentialCreated

- `client` — **required**: `IntegrationClientRead`
- `credential` — **required**: `string`

### DispensableItem

Object; additional properties forbidden.

- `item` — **required**: `PrescriptionItemsRead`
- `dispensed_quantity` — **required**: `string; pattern="^(?!^[-+.]*$)[+-]?0*\\d*\\.?\\d*$"`
- `remaining_quantity` — **required**: `string; pattern="^(?!^[-+.]*$)[+-]?0*\\d*\\.?\\d*$"`

### DispenseDetail

Object; additional properties forbidden.

- `event` — **required**: `DispensingEventsRead`
- `items` — **required**: `array of DispensingItemsRead`

### DispenseDetailPage

Object; additional properties forbidden.

- `items` — **required**: `array of DispenseDetail`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### DispenseHistory

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `prescription_reference` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `dispensed_at` — **required**: `string (date-time)`
- `reversal_of_id` — **optional**: `(string (uuid) | null)`
- `reason` — **optional**: `(string | null)`
- `items` — **required**: `array of DispensingItemsRead`

### DispenseHistoryPage

Object; additional properties forbidden.

- `items` — **required**: `array of DispenseHistory`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### DispenseInput

Object; additional properties forbidden.

- `share_id` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `items` — **required**: `array of DispenseItemInput; min items=1; max items=100`
- `notes` — **optional**: `(string; max length=1000 | null)`

### DispenseItemInput

Object; additional properties forbidden.

- `prescription_item_id` — **required**: `string (uuid)`
- `quantity` — **required**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,9}|(?=[\\d.]{1,13}0*$)\\d{0,9}\\.\\d{0,3}0*$)")`
- `quantity_unit` — **required**: `string; allowed: ["tablet", "capsule", "mL"]`

### DispensingEventsRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `pharmacist_user_id` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `share_id` — **optional**: `(string (uuid) | null)`
- `dispensed_at` — **required**: `string (date-time)`
- `notes` — **optional**: `(string | null)`
- `reversal_of_id` — **optional**: `(string (uuid) | null)`
- `reason` — **optional**: `(string | null)`
- `created_at` — **required**: `string (date-time)`

### DispensingItemsRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `event_id` — **required**: `string (uuid)`
- `prescription_item_id` — **required**: `string (uuid)`
- `quantity` — **required**: `number`
- `quantity_unit` — **required**: `string`

### DoctorQrRead

- `doctor_reference` — **required**: `string; min length=1; max length=256`
- `qr_payload` — **required**: `string`

### DoctorQrResolveRequest

Object; additional properties forbidden.

- `doctor_reference` — **required**: `string; min length=1; max length=256`

### DocumentRead

- `id` — **required**: `string (uuid)`
- `owner_user_id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `(string (uuid) | null)`
- `uploaded_by` — **required**: `(string (uuid) | null)`
- `source` — **required**: `string`
- `document_type` — **required**: `string`
- `original_filename` — **required**: `string`
- `media_type` — **required**: `string`
- `byte_size` — **required**: `integer`
- `sha256` — **required**: `(string | null)`
- `status` — **required**: `string`
- `created_at` — **required**: `string (date-time)`
- `supersedes_id` — **required**: `(string (uuid) | null)`

### DoseCorrectionInput

Object; additional properties forbidden.

- `response` — **required**: `string; allowed: ["taken", "skipped"]`
- `reported_taken_at` — **optional**: `(string (date-time) | null)`
- `correction_reason` — **required**: `string; min length=1; max length=1000`

### DoseOccurrencesRead

- `id` — **required**: `string (uuid)`
- `schedule_id` — **required**: `string (uuid)`
- `scheduled_for` — **required**: `string (date-time)`
- `status` — **required**: `DoseStatus`
- `snoozed_until` — **optional**: `(string (date-time) | null)`
- `created_at` — **required**: `string (date-time)`

### DoseOccurrencesReadPage

- `items` — **required**: `array of DoseOccurrencesRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### DoseResponseInput

Object; additional properties forbidden.

- `response` — **required**: `string; allowed: ["taken", "skipped"]`
- `reported_taken_at` — **optional**: `(string (date-time) | null)`

### DoseStatus

string; allowed: ["upcoming", "due", "taken", "skipped", "unreported", "cancelled"]

### EligibleLaboratoriesReadPage

- `items` — **required**: `array of EligibleLaboratoryRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### EligibleLaboratoryRead

Minimal organization option; never expose staff identity or verification evidence.

- `id` — **required**: `string (uuid)`
- `name` — **required**: `string`

### Error

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### FhirCodeableConcept

Object; additional properties forbidden.

- `text` — **required**: `string; min length=1`

### FhirDosage

Object; additional properties forbidden.

- `text` — **required**: `string; min length=1`
- `asNeededBoolean` — **required**: `boolean`

### FhirHumanName

Object; additional properties forbidden.

- `text` — **required**: `string; min length=1`

### FhirIdentifier

Object; additional properties forbidden.

- `system` — **required**: `string; min length=1`
- `value` — **required**: `string; min length=1`

### FhirMedicationRequest

Object; additional properties forbidden.

- `resourceType` — **required**: `string; fixed: "MedicationRequest"`
- `id` — **required**: `string; min length=1; max length=64; pattern="^[A-Za-z0-9.\\-]+$"`
- `status` — **required**: `string; allowed: ["active", "completed", "stopped", "cancelled", "draft", "entered-in-error"]`
- `intent` — **required**: `string; fixed: "order"`
- `subject` — **required**: `FhirReference`
- `medicationCodeableConcept` — **required**: `FhirCodeableConcept`
- `authoredOn` — **required**: `string (date-time)`
- `dosageInstruction` — **required**: `array of FhirDosage; min items=1`

### FhirPatient

Object; additional properties forbidden.

- `resourceType` — **required**: `string; fixed: "Patient"`
- `id` — **required**: `string; min length=1; max length=64; pattern="^[A-Za-z0-9.\\-]+$"`
- `identifier` — **required**: `array of FhirIdentifier; min items=1`
- `name` — **required**: `array of FhirHumanName; min items=1`
- `birthDate` — **optional**: `(string (date) | null)`

### FhirReference

Object; additional properties forbidden.

- `reference` — **required**: `string; min length=1`

### GrantDetail

- `grant` — **required**: `AccessGrantsRead`
- `categories` — **required**: `array of string; allowed: ["history_allergies", "prescriptions", "reports", "measurements_vaccinations", "medication_logs"]`
- `doctor_display_name` — **optional**: `(string | null)`

### GrantDetailPage

- `items` — **required**: `array of GrantDetail`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### GrantErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### GrantInput

Object; additional properties forbidden.

- `doctor_reference` — **required**: `string; min length=1; max length=256`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `categories` — **required**: `array of string; allowed: ["history_allergies", "prescriptions", "reports", "measurements_vaccinations", "medication_logs"]; min items=1; max items=5`
- `duration_hours` — **optional**: `integer; allowed: [24, 168, 720]; default=24`
- `allow_consultation` — **required**: `boolean`

### GrantRevokeInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### HTTPValidationError

- `detail` — **optional**: `array of ValidationError`

### IntegrationAdminSubmissionRead

- `id` — **required**: `string (uuid)`
- `client_id` — **required**: `string (uuid)`
- `upload_request_id` — **required**: `string (uuid)`
- `external_report_id` — **required**: `string`
- `status` — **required**: `SubmissionStatus`
- `report_id` — **optional**: `(string (uuid) | null)`
- `received_at` — **required**: `string (date-time)`
- `error_code` — **optional**: `(string | null)`

### IntegrationClientInput

Object; additional properties forbidden.

- `organization_id` — **required**: `string (uuid)`
- `name` — **required**: `string; min length=1; max length=200`
- `scopes` — **required**: `array of string; min items=1; max items=1`
- `expires_at` — **required**: `string (date-time)`

### IntegrationClientRead

- `id` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `name` — **required**: `string`
- `scopes` — **required**: `array of string`
- `status` — **required**: `IntegrationStatus`
- `expires_at` — **required**: `string (date-time)`
- `created_by` — **required**: `string (uuid)`
- `created_at` — **required**: `string (date-time)`
- `revoked_at` — **optional**: `(string (date-time) | null)`

### IntegrationClientsReadPage

- `items` — **required**: `array of IntegrationClientRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### IntegrationStatus

string; allowed: ["pending", "active", "suspended", "revoked", "expired"]

### IntegrationSubmissionRead

Report submission/correction response preserving request idempotency.

- `id` — **required**: `string (uuid)`
- `client_id` — **required**: `string (uuid)`
- `upload_request_id` — **required**: `string (uuid)`
- `external_report_id` — **required**: `string`
- `status` — **required**: `SubmissionStatus`
- `report_id` — **optional**: `(string (uuid) | null)`
- `received_at` — **required**: `string (date-time)`
- `error_code` — **optional**: `(string | null)`
- `idempotency_key` — **required**: `string`

### IntegrationSubmissionsReadPage

- `items` — **required**: `array of IntegrationAdminSubmissionRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### JobStatus

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `job_type` — **required**: `string`
- `status` — **required**: `string; allowed: ["pending", "running", "succeeded", "failed", "cancelled"]`
- `attempt_count` — **required**: `integer`
- `error_code` — **required**: `(string | null)`
- `updated_at` — **required**: `string (date-time)`

### JobStatusPage

Object; additional properties forbidden.

- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`
- `items` — **required**: `array of JobStatus`

### LabUploadRequestCreate

Object; additional properties forbidden.

- `laboratory_id` — **required**: `string (uuid)`

### LabUploadRequestCreated

- `request` — **required**: `LabUploadRequestRead`
- `request_token` — **required**: `string`

### LabUploadRequestErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### LabUploadRequestPage

- `items` — **required**: `array of LabUploadRequestRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### LabUploadRequestRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `laboratory_id` — **required**: `string (uuid)`
- `expires_at` — **required**: `string (date-time)`
- `status` — **required**: `UploadRequestStatus`
- `created_at` — **required**: `string (date-time)`
- `used_at` — **optional**: `(string (date-time) | null)`

### LabUploadRequestResolve

Object; additional properties forbidden.

- `laboratory_id` — **required**: `string (uuid)`
- `request_token` — **required**: `string; min length=1; max length=256`

### LabUploadRequestResolved

- `request_id` — **required**: `string (uuid)`
- `patient` — **required**: `app__modules__laboratory__schemas__PatientIdentity`
- `laboratory_id` — **required**: `string (uuid)`
- `expires_at` — **required**: `string (date-time)`

### LabUploadRequestRevoke

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### MeasurementCorrectionInput

Object; additional properties forbidden.

- `value` — **required**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,8}|(?=[\\d.]{1,13}0*$)\\d{0,8}\\.\\d{0,4}0*$)")`
- `secondary_value` — **optional**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,8}|(?=[\\d.]{1,13}0*$)\\d{0,8}\\.\\d{0,4}0*$)" | null)`
- `unit` — **required**: `string; allowed: ["kg", "lb", "mmol/L", "mg/dL", "mmHg"]`
- `measured_at` — **required**: `string (date-time)`
- `notes` — **optional**: `(string; max length=2000 | null)`
- `reason` — **required**: `string; min length=1; max length=2000`

### MeasurementInput

Object; additional properties forbidden.

- `value` — **required**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,8}|(?=[\\d.]{1,13}0*$)\\d{0,8}\\.\\d{0,4}0*$)")`
- `secondary_value` — **optional**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,8}|(?=[\\d.]{1,13}0*$)\\d{0,8}\\.\\d{0,4}0*$)" | null)`
- `unit` — **required**: `string; allowed: ["kg", "lb", "mmol/L", "mg/dL", "mmHg"]`
- `measured_at` — **required**: `string (date-time)`
- `notes` — **optional**: `(string; max length=2000 | null)`
- `type` — **required**: `string; allowed: ["weight", "blood_pressure", "blood_glucose"]`
- `consultation_id` — **optional**: `(string (uuid) | null)`

### MeasurementsRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `type` — **required**: `string; allowed: ["weight", "blood_pressure", "blood_glucose"]`
- `value` — **required**: `number`
- `secondary_value` — **required**: `(number | null)`
- `unit` — **required**: `string; allowed: ["kg", "lb", "mmol/L", "mg/dL", "mmHg"]`
- `measured_at` — **required**: `string (date-time)`
- `recorded_by` — **required**: `string (uuid)`
- `source` — **required**: `string; allowed: ["patient", "doctor", "pharmacist", "lab_staff", "approved_external_system", "admin"]`
- `notes` — **required**: `(string | null)`
- `status` — **required**: `string; allowed: ["active", "superseded", "entered_in_error"]`
- `supersedes_id` — **required**: `(string (uuid) | null)`
- `correction_reason` — **required**: `(string | null)`
- `created_at` — **required**: `string (date-time)`

### MeasurementsReadPage

- `items` — **required**: `array of MeasurementsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### MedicationLogsRead

- `id` — **required**: `string (uuid)`
- `dose_occurrence_id` — **required**: `string (uuid)`
- `response` — **required**: `string; allowed: ["taken", "skipped"]`
- `reported_taken_at` — **required**: `(string (date-time) | null)`
- `recorded_by` — **required**: `string (uuid)`
- `recorded_at` — **required**: `string (date-time)`
- `correction_of_id` — **required**: `(string (uuid) | null)`
- `correction_reason` — **required**: `(string | null)`

### MedicationLogsReadPage

- `items` — **required**: `array of MedicationLogsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### MedicationScheduleRead

- `id` — **required**: `string (uuid)`
- `prescription_item_id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `timezone` — **required**: `string`
- `starts_at` — **required**: `string (date-time)`
- `ends_at` — **required**: `(string (date-time) | null)`
- `confirmed_at` — **required**: `string (date-time)`
- `status` — **required**: `ScheduleStatus`
- `created_at` — **required**: `string (date-time)`
- `version` — **required**: `integer`
- `previous_schedule_id` — **optional**: `(string (uuid) | null)`

### MedicineInput

Input for an administrator-created sample medicine.

Object; additional properties forbidden.

- `generic_name` — **required**: `string; min length=1; max length=200`
- `brand_name` — **optional**: `(string; max length=200 | null)`
- `strength` — **optional**: `(string; max length=100 | null)`
- `form` — **optional**: `(string; max length=100 | null)`

### MedicinesRead

Public medicine catalogue entry.

- `id` — **required**: `string (uuid)`
- `generic_name` — **required**: `string`
- `brand_name` — **required**: `(string | null)`
- `strength` — **required**: `(string | null)`
- `form` — **required**: `(string | null)`
- `is_sample` — **required**: `boolean`
- `created_at` — **required**: `string (date-time)`

### MedicinesReadPage

Paginated catalogue response.

- `items` — **required**: `array of MedicinesRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### MembershipDecision

- `status` — **required**: `string; pattern="^(approved|rejected|more_info_requested|suspended)$"`
- `reason` — **required**: `string; min length=1; max length=1000`

### MembershipInput

- `organization_id` — **required**: `string (uuid)`
- `role` — **required**: `string; pattern="^(doctor|pharmacist|lab_staff)$"`

### MembershipRead

- `id` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `string`
- `status` — **required**: `string`
- `verified_at` — **required**: `(string (date-time) | null)`
- `created_at` — **required**: `string (date-time)`

### MembershipReadPage

- `items` — **required**: `array of MembershipRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### MembershipResponse

- `id` — **required**: `string (uuid)`
- `organization_id` — **required**: `string (uuid)`
- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `string`
- `status` — **required**: `string`
- `verified_at` — **optional**: `(string (date-time) | null)`
- `created_at` — **required**: `string (date-time)`

### MeResponse

- `user` — **required**: `UserResponse`
- `roles` — **required**: `array of string`
- `memberships` — **required**: `array of MembershipResponse`
- `patient_profile` — **optional**: `(PatientProfileResponse | null)`
- `professional_profile` — **optional**: `(ProfessionalProfileResponse | null)`

### NotificationPreferencesUpdate

Object; additional properties forbidden.

- `medication_in_app` — **optional**: `(boolean | null)`
- `vaccination_in_app` — **optional**: `(boolean | null)`

### NotificationsErrorResponse

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **optional**: `object map of array of string`
- `request_id` — **required**: `string`

### NotificationsRead

The contract projection for a notification owned by the caller.

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `user_id` — **required**: `string (uuid)`
- `notification_type` — **required**: `string`
- `title` — **required**: `string`
- `body` — **required**: `string`
- `related_type` — **optional**: `(string | null)`
- `related_id` — **optional**: `(string (uuid) | null)`
- `created_at` — **required**: `string (date-time)`
- `read_at` — **optional**: `(string (date-time) | null)`

### NotificationsReadPage

Object; additional properties forbidden.

- `items` — **required**: `array of NotificationsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### OnboardRequest

Object; additional properties forbidden.

Alternatives: (unspecified | unspecified)

- `display_name` — **required**: `string; min length=1; max length=150`
- `phone` — **optional**: `(string; max length=32 | null)`
- `requested_role` — **required**: `string; allowed: ["patient", "doctor", "pharmacist", "lab_staff"]`
- `professional_registration_number` — **optional**: `(string; max length=100 | null)`
- `workplace` — **optional**: `(string; max length=200 | null)`
- `date_of_birth` — **optional**: `(string (date) | null)`
- `sex` — **optional**: `(string; allowed: ["female", "male"] | null)`

### OperationalSummary

Object; additional properties forbidden.

- `pending_verifications` — **required**: `integer`
- `active_organizations` — **required**: `integer`
- `failed_jobs` — **required**: `integer`
- `last_backup_at` — **required**: `(string (date-time) | null)`

### OrganizationDecision

- `status` — **required**: `string; pattern="^(active|suspended|rejected|inactive)$"`
- `reason` — **required**: `string; min length=1; max length=1000`

### OrganizationInput

Object; additional properties forbidden.

- `name` — **required**: `string; min length=1; max length=200`
- `type` — **required**: `string; pattern="^(clinic|hospital|pharmacy|laboratory|other)$"`
- `registration_ref` — **optional**: `(string; max length=100 | null)`

### OrganizationPublic

- `id` — **required**: `string (uuid)`
- `name` — **required**: `string`
- `type` — **required**: `string`

### OrganizationPublicPage

- `items` — **required**: `array of OrganizationPublic`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### OrganizationRead

- `id` — **required**: `string (uuid)`
- `name` — **required**: `string`
- `type` — **required**: `string`
- `registration_ref` — **required**: `(string | null)`
- `status` — **required**: `string`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### OrganizationReadPage

- `items` — **required**: `array of OrganizationRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### PatientActivity

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `action` — **required**: `string`
- `target_type` — **required**: `string`
- `target_id` — **required**: `(string (uuid) | null)`
- `outcome` — **required**: `string`
- `created_at` — **required**: `string (date-time)`

### PatientActivityPage

Object; additional properties forbidden.

- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`
- `items` — **required**: `array of PatientActivity`

### PatientProfileResponse

- `user_id` — **required**: `string (uuid)`
- `date_of_birth` — **required**: `string (date)`
- `sex` — **required**: `string`
- `emergency_contact_name` — **optional**: `(string | null)`
- `emergency_contact_phone` — **optional**: `(string | null)`
- `notification_preferences` — **required**: `object map of boolean`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### PatientProfileUpdateRequest

Object; additional properties forbidden.

- `date_of_birth` — **optional**: `(string (date) | null)`
- `sex` — **optional**: `(string; allowed: ["female", "male"] | null)`
- `emergency_contact_name` — **optional**: `(string; max length=150 | null)`
- `emergency_contact_phone` — **optional**: `(string; max length=32 | null)`
- `notification_preferences` — **optional**: `(NotificationPreferencesUpdate | null)`

### PharmacyPrescription

Object; additional properties forbidden.

- `prescription_id` — **required**: `string (uuid)`
- `patient` — **required**: `app__modules__prescriptions__share_schemas__PatientIdentity`
- `issuer` — **required**: `app__modules__prescriptions__share_schemas__ProfessionalIdentity`
- `source` — **required**: `string; fixed: "doctor"`
- `status` — **required**: `string; fixed: "active"`
- `items` — **required**: `array of DispensableItem`

### PrescriptionCreateInput

Object; additional properties forbidden.

- `consultation_id` — **optional**: `(string (uuid) | null)`
- `claimed_prescriber` — **optional**: `(string; max length=200 | null)`
- `starts_on` — **optional**: `(string (date) | null)`
- `ends_on` — **optional**: `(string (date) | null)`
- `original_document_id` — **optional**: `(string (uuid) | null)`
- `items` — **required**: `array of PrescriptionItemInput`
- `evidence_prescription_id` — **optional**: `(string (uuid) | null)`

### PrescriptionDetail

Object; additional properties forbidden.

- `prescription` — **required**: `PrescriptionRecordRead`
- `items` — **required**: `array of PrescriptionItemRead`
- `reviews` — **required**: `array of PrescriptionReviewRead`
- `lifecycle_events` — **optional**: `array of PrescriptionLifecycleRead`

### PrescriptionDetailPage

Object; additional properties forbidden.

- `items` — **required**: `array of PrescriptionDetail`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### PrescriptionDraftDiscardRead

Owned draft cleanup result; no patient or medication data is returned.

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `status` — **required**: `string; fixed: "cancelled"`
- `version` — **required**: `integer`

### PrescriptionInput

Object; additional properties forbidden.

- `consultation_id` — **optional**: `(string (uuid) | null)`
- `claimed_prescriber` — **optional**: `(string; max length=200 | null)`
- `starts_on` — **optional**: `(string (date) | null)`
- `ends_on` — **optional**: `(string (date) | null)`
- `original_document_id` — **optional**: `(string (uuid) | null)`
- `items` — **required**: `array of PrescriptionItemInput`

### PrescriptionItemInput

Object; additional properties forbidden.

- `medicine_id` — **optional**: `(string (uuid) | null)`
- `medicine_name_snapshot` — **required**: `string; min length=1; max length=200`
- `strength` — **optional**: `(string; max length=100 | null)`
- `dose_text` — **required**: `string; min length=1; max length=200`
- `route` — **optional**: `(string; max length=100 | null)`
- `frequency` — **required**: `string; min length=1; max length=200`
- `duration_days` — **optional**: `(integer; min=1.0 | null)`
- `instructions` — **optional**: `(string; max length=2000 | null)`
- `quantity` — **optional**: `(number; exclusive min=0.0 | string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,9}|(?=[\\d.]{1,13}0*$)\\d{0,9}\\.\\d{0,3}0*$)" | null)`
- `quantity_unit` — **optional**: `(string; allowed: ["tablet", "capsule", "mL"] | null)`
- `is_prn` — **required**: `boolean`
- `suggested_reminder_times` — **optional**: `array of string (time); max items=4; Optional non-clinical clinician reminder suggestions; patient confirmation is still required.`

### PrescriptionItemRead

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `medicine_id` — **required**: `(string (uuid) | null)`
- `medicine_name_snapshot` — **required**: `string`
- `strength` — **required**: `(string | null)`
- `dose_text` — **required**: `string`
- `route` — **required**: `(string | null)`
- `frequency` — **required**: `string`
- `duration_days` — **required**: `(integer | null)`
- `instructions` — **required**: `(string | null)`
- `quantity` — **required**: `(string; pattern="^(?!^[-+.]*$)[+-]?0*\\d*\\.?\\d*$" | null)`
- `quantity_unit` — **required**: `(string | null)`
- `is_prn` — **required**: `boolean`
- `suggested_reminder_times` — **required**: `array of string (time); Optional non-clinical clinician reminder suggestions; these do not change prescription directions.`
- `created_at` — **required**: `string (date-time)`

### PrescriptionItemsRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `medicine_id` — **optional**: `(string (uuid) | null)`
- `medicine_name_snapshot` — **required**: `string`
- `strength` — **required**: `(string | null)`
- `dose_text` — **required**: `string`
- `route` — **optional**: `(string | null)`
- `frequency` — **required**: `string`
- `duration_days` — **optional**: `(integer | null)`
- `instructions` — **optional**: `(string | null)`
- `quantity` — **optional**: `(string; pattern="^(?!^[-+.]*$)[+-]?0*\\d*\\.?\\d*$" | null)`
- `quantity_unit` — **optional**: `(string | null)`
- `is_prn` — **required**: `boolean`
- `created_at` — **required**: `string (date-time)`

### PrescriptionLifecycleRead

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `related_prescription_id` — **required**: `(string (uuid) | null)`
- `actor_user_id` — **required**: `string (uuid)`
- `action` — **required**: `string`
- `reason` — **required**: `string`
- `previous_status` — **required**: `(string | null)`
- `status` — **required**: `string`
- `previous_version` — **required**: `integer`
- `new_version` — **required**: `integer`
- `created_at` — **required**: `string (date-time)`

### PrescriptionOcrDraftCreated

Object; additional properties forbidden.

- `job` — **required**: `PrescriptionOcrJobRead`
- `prescription` — **required**: `PrescriptionDetail`

### PrescriptionOcrDraftInput

Patient-confirmed/corrected field values used to create a draft only.

Object; additional properties forbidden.

- `claimed_prescriber` — **optional**: `(string; max length=200 | null)`
- `starts_on` — **optional**: `(string (date) | null)`
- `ends_on` — **optional**: `(string (date) | null)`
- `items` — **required**: `array of PrescriptionItemInput; min items=1`

### PrescriptionOcrFields

Untrusted OCR suggestions that always require patient review.

Object; additional properties forbidden.

- `claimed_prescriber` — **optional**: `(string; max length=200 | null)`
- `starts_on` — **optional**: `(string (date) | null)`
- `ends_on` — **optional**: `(string (date) | null)`
- `items` — **optional**: `array of PrescriptionOcrItemFields`

### PrescriptionOcrItemFields

Untrusted OCR item suggestion; dose may be absent pending patient review.

Object; additional properties forbidden.

- `medicine_id` — **optional**: `(string (uuid) | null)`
- `medicine_name_snapshot` — **required**: `string; min length=1; max length=200`
- `strength` — **optional**: `(string; max length=100 | null)`
- `dose_text` — **optional**: `(string; max length=200 | null)`
- `route` — **optional**: `(string; max length=100 | null)`
- `frequency` — **required**: `string; min length=1; max length=200`
- `duration_days` — **optional**: `(integer; min=1.0 | null)`
- `instructions` — **optional**: `(string; max length=2000 | null)`
- `quantity` — **optional**: `(string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,9}|(?=[\\d.]{1,13}0*$)\\d{0,9}\\.\\d{0,3}0*$)" | null)`
- `quantity_unit` — **optional**: `(string; allowed: ["tablet", "capsule", "mL"] | null)`
- `is_prn` — **required**: `boolean`

### PrescriptionOcrJobInput

Start OCR for one already-uploaded, patient-owned prescription document.

Object; additional properties forbidden.

- `original_document_id` — **required**: `string (uuid)`

### PrescriptionOcrJobRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `original_document_id` — **required**: `string (uuid)`
- `status` — **required**: `string; allowed: ["queued", "processing", "ready_for_review", "failed", "draft_created"]`
- `extracted_fields` — **optional**: `(PrescriptionOcrFields | null)`
- `attempt_count` — **required**: `integer`
- `error_code` — **optional**: `(string | null)`
- `resulting_prescription_id` — **optional**: `(string (uuid) | null)`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### PrescriptionOcrJobReadPage

Object; additional properties forbidden.

- `items` — **required**: `array of PrescriptionOcrJobRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### PrescriptionOcrRetryInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### PrescriptionReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### PrescriptionRecordRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `consultation_id` — **required**: `(string (uuid) | null)`
- `prescriber_user_id` — **required**: `(string (uuid) | null)`
- `source` — **required**: `string`
- `claimed_prescriber` — **required**: `(string | null)`
- `review_status` — **required**: `string`
- `reviewed_by` — **required**: `(string (uuid) | null)`
- `reviewed_at` — **required**: `(string (date-time) | null)`
- `status` — **required**: `string`
- `issued_at` — **required**: `(string (date-time) | null)`
- `starts_on` — **required**: `(string (date) | null)`
- `ends_on` — **required**: `(string (date) | null)`
- `previous_prescription_id` — **required**: `(string (uuid) | null)`
- `evidence_prescription_id` — **optional**: `(string (uuid) | null)`
- `original_document_id` — **required**: `(string (uuid) | null)`
- `created_by` — **required**: `string (uuid)`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`
- `version` — **required**: `integer`
- `status_reason` — **required**: `(string | null)`

### PrescriptionReviewInput

A doctor's append-only review of confirmed patient-added evidence.

Object; additional properties forbidden.

- `outcome` — **required**: `string; allowed: ["reviewed", "approved", "needs_clarification", "not_accepted"]`
- `notes` — **optional**: `string; max length=2000`

### PrescriptionReviewRead

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `reviewer_user_id` — **required**: `string (uuid)`
- `outcome` — **required**: `string`
- `notes` — **required**: `(string | null)`
- `reviewed_at` — **required**: `string (date-time)`

### PrescriptionReviewsRead

One persisted review event returned by the review action.

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `reviewer_user_id` — **required**: `string (uuid)`
- `outcome` — **required**: `string; allowed: ["reviewed", "approved", "needs_clarification", "not_accepted"]`
- `notes` — **optional**: `(string | null)`
- `reviewed_at` — **required**: `string (date-time)`

### PrescriptionSharesRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `prescription_id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `status` — **required**: `string; allowed: ["created", "claimed", "confirmed", "expired", "revoked"]`
- `claim_expires_at` — **required**: `string (date-time)`
- `claimed_by` — **optional**: `(string (uuid) | null)`
- `claimed_organization_id` — **optional**: `(string (uuid) | null)`
- `claimed_at` — **optional**: `(string (date-time) | null)`
- `confirmed_at` — **optional**: `(string (date-time) | null)`
- `confirmed_access_expires_at` — **optional**: `(string (date-time) | null)`
- `revoked_at` — **optional**: `(string (date-time) | null)`
- `created_at` — **required**: `string (date-time)`

### PrescriptionSource

string; allowed: ["patient", "doctor", "approved_external_system"]

### PrescriptionTemplateStatus

string; allowed: ["active", "archived"]

### PrescriptionTemplateType

string; allowed: ["favourite", "template"]

### PrescriptionVersionInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`
- `consultation_id` — **optional**: `(string (uuid) | null)`
- `claimed_prescriber` — **optional**: `(string; max length=200 | null)`
- `starts_on` — **optional**: `(string (date) | null)`
- `ends_on` — **optional**: `(string (date) | null)`
- `original_document_id` — **optional**: `(string (uuid) | null)`
- `items` — **required**: `array of PrescriptionItemInput; min items=1; max items=100`

### ProfessionalProfileInput

Object; additional properties forbidden.

- `role` — **required**: `ProfessionalRole`
- `registration_number` — **optional**: `(string; max length=100 | null)`
- `workplace` — **optional**: `(string; max length=200 | null)`
- `qualifications` — **optional**: `(string; max length=2000 | null)`
- `specialty` — **optional**: `(string; max length=150 | null)`

### ProfessionalProfileRead

- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `ProfessionalRole`
- `doctor_reference` — **required**: `(string | null)`
- `registration_number` — **required**: `(string | null)`
- `workplace` — **required**: `(string | null)`
- `qualifications` — **required**: `(string | null)`
- `specialty` — **required**: `(string | null)`
- `verification_status` — **required**: `string`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### ProfessionalProfileResponse

- `user_id` — **required**: `string (uuid)`
- `role` — **required**: `string`
- `doctor_reference` — **optional**: `(string | null)`
- `registration_number` — **optional**: `(string | null)`
- `workplace` — **optional**: `(string | null)`
- `qualifications` — **optional**: `(string | null)`
- `specialty` — **optional**: `(string | null)`
- `verification_status` — **required**: `string`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### ProfessionalRole

string; allowed: ["doctor", "pharmacist", "lab_staff"]

### QueueEntry

Object; additional properties forbidden.

- `patient` — **required**: `app__modules__consultations__schemas__PatientIdentity`
- `grant_id` — **required**: `string (uuid)`
- `categories` — **required**: `array of string`
- `expires_at` — **required**: `string (date-time)`
- `allow_consultation` — **required**: `boolean`

### QueueEntryPage

Object; additional properties forbidden.

- `items` — **required**: `array of QueueEntry`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### RecordCorrectionsRead

- `id` — **required**: `string (uuid)`
- `condition_id` — **optional**: `(string (uuid) | null)`
- `diagnosis_id` — **optional**: `(string (uuid) | null)`
- `allergy_id` — **optional**: `(string (uuid) | null)`
- `clinical_note_id` — **optional**: `(string (uuid) | null)`
- `requested_by` — **required**: `string (uuid)`
- `reason` — **required**: `string`
- `request_status` — **required**: `string; allowed: ["open", "accepted", "rejected", "resolved"]`
- `reviewed_by` — **optional**: `(string (uuid) | null)`
- `reviewed_at` — **optional**: `(string (date-time) | null)`
- `resolution_reason` — **optional**: `(string | null)`
- `replacement_record_type` — **optional**: `(string; allowed: ["condition", "diagnosis", "allergy", "note"] | null)`
- `replacement_record_id` — **optional**: `(string (uuid) | null)`
- `created_at` — **required**: `string (date-time)`

### RecordCorrectionsReadPage

- `items` — **required**: `array of RecordCorrectionsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### RecordSource

string; allowed: ["patient", "doctor", "pharmacist", "lab_staff", "approved_external_system", "admin"]

### ReminderHealth

Object; additional properties forbidden.

- `doses` — **required**: `ReminderJobHealth`
- `vaccinations` — **required**: `ReminderJobHealth`

### ReminderJobHealth

Object; additional properties forbidden.

- `status` — **required**: `string; allowed: ["unknown", "healthy", "failed", "stale"]`
- `last_completed_at` — **required**: `(string (date-time) | null)`

### ReportInput

Object; additional properties forbidden.

- `document_id` — **required**: `string (uuid)`
- `report_type` — **required**: `string; min length=1; max length=200`
- `report_date` — **optional**: `(string (date) | null)`
- `upload_request_id` — **optional**: `(string (uuid) | null)`
- `lab_reference` — **optional**: `(string; max length=150 | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`

### ReportReasonInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`

### ReportsRead

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `laboratory_id` — **required**: `(string (uuid) | null)`
- `lab_reference` — **optional**: `(string | null)`
- `report_identity_id` — **required**: `(string (uuid) | null)`
- `upload_request_id` — **required**: `(string (uuid) | null)`
- `document_id` — **required**: `string (uuid)`
- `report_type` — **required**: `string`
- `report_date` — **required**: `(string (date) | null)`
- `notes` — **required**: `(string | null)`
- `source` — **required**: `RecordSource`
- `uploaded_by` — **required**: `(string (uuid) | null)`
- `status` — **required**: `ReportStatus`
- `created_at` — **required**: `string (date-time)`
- `supersedes_id` — **required**: `(string (uuid) | null)`
- `correction_reason` — **required**: `(string | null)`
- `withdrawal_reason` — **optional**: `(string | null)`

### ReportsReadPage

- `items` — **required**: `array of ReportsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### ReportStatus

string; allowed: ["active", "superseded", "withdrawn"]

### ReportVersionInput

Object; additional properties forbidden.

- `reason` — **required**: `string; min length=1; max length=1000`
- `document_id` — **required**: `string (uuid)`
- `report_type` — **required**: `string; min length=1; max length=200`
- `report_date` — **optional**: `(string (date) | null)`
- `upload_request_id` — **optional**: `(string (uuid) | null)`
- `lab_reference` — **optional**: `(string; max length=150 | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`

### RotateCredential

Object; additional properties forbidden.

- `expires_at` — **required**: `string (date-time)`
- `reason` — **required**: `string; min length=1; max length=1000`

### ScheduleAction

Object; additional properties forbidden.

- `status` — **required**: `ScheduleStatus`
- `reason` — **required**: `string; min length=1; max length=1000`

### ScheduleDetail

Object; additional properties forbidden.

- `schedule` — **required**: `MedicationScheduleRead`
- `times` — **required**: `array of ScheduleTimeRead`
- `prescription_source` — **optional**: `(PrescriptionSource | null)`

### ScheduleDetailPage

- `items` — **required**: `array of ScheduleDetail`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### ScheduleErrorResponse

Object; additional properties forbidden.

- `code` — **required**: `string`
- `message` — **required**: `string`
- `field_errors` — **required**: `object map of array of string`
- `request_id` — **required**: `string`

### ScheduleInput

Object; additional properties forbidden.

- `prescription_item_id` — **required**: `string (uuid)`
- `timezone` — **required**: `string; min length=1; max length=100`
- `starts_at` — **required**: `string (date-time)`
- `ends_at` — **optional**: `(string (date-time) | null)`
- `times` — **required**: `array of string; min items=1; max items=24`
- `confirmed` — **required**: `boolean; fixed: true`

### ScheduleStatus

string; allowed: ["active", "paused", "completed", "cancelled"]

### ScheduleTimeRead

- `id` — **required**: `string (uuid)`
- `schedule_id` — **required**: `string (uuid)`
- `time_of_day` — **required**: `string (time)`

### ShareCreated

Object; additional properties forbidden.

- `share` — **required**: `PrescriptionSharesRead`
- `claim_token` — **required**: `string`
- `claim_expires_at` — **required**: `string (date-time)`

### ShareDetail

Object; additional properties forbidden.

- `share` — **required**: `PrescriptionSharesRead`
- `pharmacist` — **optional**: `(app__modules__prescriptions__share_schemas__ProfessionalIdentity | null)`
- `access_expires_at` — **required**: `(string (date-time) | null)`

### ShareDetailPage

Object; additional properties forbidden.

- `items` — **required**: `array of ShareDetail`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### ShareInput

Object; additional properties forbidden.

- `prescription_id` — **required**: `string (uuid)`

### SnoozeInput

Object; additional properties forbidden.

- `snoozed_until` — **required**: `string (date-time)`

### SubmissionStatus

string; allowed: ["received", "processing", "accepted", "rejected", "failed"]

### TemplateDetail

- `template` — **required**: `TemplateRead`

### TemplateInput

Object; additional properties forbidden.

- `name` — **required**: `string; min length=1; max length=120`
- `template_type` — **required**: `PrescriptionTemplateType`
- `items` — **required**: `array of PrescriptionItemInput; min items=1; max items=100`

### TemplateItemRead

Medication fields returned by a template, without prescription-only reminders.

Object; additional properties forbidden.

- `medicine_id` — **optional**: `(string (uuid) | null)`
- `medicine_name_snapshot` — **required**: `string; min length=1; max length=200`
- `strength` — **required**: `(string; max length=100 | null)`
- `dose_text` — **required**: `string; min length=1; max length=200`
- `route` — **optional**: `(string; max length=100 | null)`
- `frequency` — **required**: `string; min length=1; max length=200`
- `duration_days` — **optional**: `(integer; min=1.0 | null)`
- `instructions` — **optional**: `(string; max length=2000 | null)`
- `quantity` — **optional**: `(string; pattern="^(?!^[-+.]*$)[+-]?0*(?:\\d{0,9}|(?=[\\d.]{1,13}0*$)\\d{0,9}\\.\\d{0,3}0*$)" | null)`
- `quantity_unit` — **optional**: `(string; allowed: ["tablet", "capsule", "mL"] | null)`
- `is_prn` — **required**: `boolean`

### TemplatePage

- `items` — **required**: `array of TemplateRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### TemplatePatch

Object; additional properties forbidden.

- `name` — **optional**: `(string; min length=1; max length=120 | null)`
- `items` — **optional**: `(array of PrescriptionItemInput; min items=1; max items=100 | null)`

### TemplateRead

- `id` — **required**: `string (uuid)`
- `doctor_user_id` — **required**: `string (uuid)`
- `name` — **required**: `string`
- `template_type` — **required**: `PrescriptionTemplateType`
- `status` — **required**: `PrescriptionTemplateStatus`
- `items` — **required**: `array of TemplateItemRead`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### UploadRequestStatus

string; allowed: ["active", "used", "expired", "revoked"]

### UserResponse

- `id` — **required**: `string (uuid)`
- `email` — **optional**: `(string | null)`
- `display_name` — **required**: `string`
- `phone` — **optional**: `(string | null)`
- `status` — **required**: `string`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### UsersRead

- `id` — **required**: `string (uuid)`
- `email` — **optional**: `(string | null)`
- `display_name` — **required**: `string`
- `phone` — **optional**: `(string | null)`
- `status` — **required**: `AccountStatus`
- `is_admin` — **required**: `boolean`
- `created_at` — **required**: `string (date-time)`
- `updated_at` — **required**: `string (date-time)`

### UsersReadPage

- `items` — **required**: `array of UsersRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### VaccinationInput

Object; additional properties forbidden.

- `consultation_id` — **required**: `string (uuid)`
- `vaccine_name` — **required**: `string; min length=1; max length=200`
- `administered_on` — **required**: `string (date)`
- `dose_details` — **optional**: `(string; max length=200 | null)`
- `next_dose_on` — **optional**: `(string (date) | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`

### VaccinationsRead

Object; additional properties forbidden.

- `id` — **required**: `string (uuid)`
- `patient_user_id` — **required**: `string (uuid)`
- `vaccine_name` — **required**: `string`
- `administered_on` — **required**: `string (date)`
- `dose_details` — **optional**: `(string | null)`
- `next_dose_on` — **optional**: `(string (date) | null)`
- `recorded_by` — **required**: `string (uuid)`
- `source` — **required**: `string; allowed: ["patient", "doctor", "pharmacist", "lab_staff", "approved_external_system", "admin"]`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `notes` — **optional**: `(string | null)`
- `created_at` — **required**: `string (date-time)`
- `supersedes_id` — **optional**: `(string (uuid) | null)`
- `correction_reason` — **optional**: `(string | null)`

### VaccinationsReadPage

Object; additional properties forbidden.

- `items` — **required**: `array of VaccinationsRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### VaccinationVersionInput

Object; additional properties forbidden.

- `consultation_id` — **required**: `string (uuid)`
- `vaccine_name` — **required**: `string; min length=1; max length=200`
- `administered_on` — **required**: `string (date)`
- `dose_details` — **optional**: `(string; max length=200 | null)`
- `next_dose_on` — **optional**: `(string (date) | null)`
- `notes` — **optional**: `(string; max length=2000 | null)`
- `reason` — **required**: `string; min length=1; max length=1000`

### ValidationError

- `loc` — **required**: `array of (string | integer)`
- `msg` — **required**: `string`
- `type` — **required**: `string`
- `input` — **optional**: `unspecified`
- `ctx` — **optional**: `object`

### VerificationApplicationInput

Object; additional properties forbidden.

- `role` — **required**: `ProfessionalRole`
- `organization_id` — **optional**: `(string (uuid) | null)`
- `registration_number` — **required**: `string; min length=1; max length=100`
- `workplace` — **optional**: `(string; max length=200 | null)`
- `evidence_document_ids` — **required**: `array of string (uuid); min items=1; max items=20`

### VerificationApplicationRead

- `id` — **required**: `string (uuid)`
- `user_id` — **required**: `string (uuid)`
- `organization_id` — **required**: `(string (uuid) | null)`
- `role` — **required**: `ProfessionalRole`
- `registration_number` — **required**: `(string | null)`
- `workplace` — **optional**: `(string | null)`
- `status` — **required**: `string`
- `submitted_at` — **required**: `string (date-time)`
- `reviewed_by` — **required**: `(string (uuid) | null)`
- `reviewed_at` — **required**: `(string (date-time) | null)`
- `review_reason` — **required**: `(string | null)`
- `evidence_document_ids` — **optional**: `array of string (uuid)`
- `applicant_display_name` — **optional**: `(string | null)`
- `organization_name` — **optional**: `(string | null)`

### VerificationApplicationsReadPage

- `items` — **required**: `array of VerificationApplicationRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`

### VerificationDecisionInput

Object; additional properties forbidden.

- `status` — **required**: `string; allowed: ["approved", "rejected", "more_info_requested"]`
- `reason` — **required**: `string; min length=1; max length=1000`

### VerificationDecisionRead

- `id` — **required**: `string (uuid)`
- `application_id` — **required**: `string (uuid)`
- `reviewer_user_id` — **required**: `string (uuid)`
- `decision` — **required**: `string`
- `reason` — **required**: `string`
- `decided_at` — **required**: `string (date-time)`
- `reviewer_display_name` — **optional**: `(string | null)`

### VerificationDecisionsReadPage

- `items` — **required**: `array of VerificationDecisionRead`
- `page` — **required**: `integer`
- `page_size` — **required**: `integer`
- `total` — **required**: `integer`
## 7. Verification and maintenance

- Generated app.openapi() directly from the pinned backend in isolated Python environment; route inventory matches all 137 registered APIRoute method/path pairs, including dynamically registered lifecycle actions. Existing test test_ml215_route_session_coverage.py passed (1 test).
- The contract includes 137 request examples, 137 successful response examples (134 JSON/FHIR JSON payloads, two binary downloads, one no-content response), and 137 representative error examples. All 70 declared request payload samples (66 JSON and four multipart field maps), 134 JSON response payloads and included path/query/header values were checked against the generated OpenAPI schema. All 66 JSON request models and 131 Pydantic response models also accepted the synthetic values in local validation; three inline-map responses were validated against OpenAPI only. Multipart file bytes were not submitted. Examples are schema/model-valid illustrations, not proof of live HTTP behavior or service-level state consistency.
- Dependencies were installed in an isolated environment using available versions, not the repository’s CPython 3.13 lock in full. No source modification, remote commit, repository setting change, or merge was performed.
- OpenAPI is authoritative for declared request/response shape; source and test references establish additional business context. Verify role/ownership matrices, conditional requirements, duplicate idempotency, concurrency, private-file handling and error variants with targeted integration tests before signing off.
- Regenerate the OpenAPI and this contract when UAT or release branch changes. Review the difference in operation keys, parameters, request/response models, statuses and Angular consumers before approving breaking changes.

Source references: [backend route/session regression](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/tests/test_ml215_route_session_coverage.py), [ML-215 inventory (historical)](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/docs/ml-215-api-inventory.md), [backend application](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/main.py), [backend API router](https://github.com/nexora-neural/medilink-backend/blob/e7828aa7587d455c684a33fa357ab382eaa96d0d/app/api/router.py).

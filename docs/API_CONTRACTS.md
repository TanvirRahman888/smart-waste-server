
# Smart Waste Collection & Recycling Platform

## REST API Contracts Specification

- Version: 0.1
- Status: Proposed API Contract
- API Version: v1
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Frontend: Next.js App Router
- Backend: Express.js and TypeScript
- Database: MongoDB and Mongoose
- Authentication: Better Auth
- Authorization: JWT, RBAC, and Resource Ownership

---

## 1. Purpose

This document defines the communication contract between the
independent frontend and backend applications.

It specifies:

- API endpoint paths.
- HTTP methods.
- Authentication requirements.
- Role-based permissions.
- Resource ownership requirements.
- Request payloads.
- Response structures.
- Validation rules.
- Pagination, searching, filtering, and sorting.
- Business workflow operations.
- Payment gateway integration.
- Image upload operations.
- AI assistant communication.
- Error handling.

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md

Mandatory assignment requirements take precedence over
proposed implementation decisions.

The frontend must consume the documented API contract rather
than depend directly on Mongoose document structures.

No API endpoint is claimed to have been implemented or tested
by this document.

---

## 2. API Base URLs

### 2.1 Local Development

Frontend:

    http://localhost:3000

Backend:

    http://localhost:5000

Application API:

    http://localhost:5000/api/v1

Authentication API:

    http://localhost:5000/api/auth

### 2.2 Production

Example deployment:

    Frontend: https://app.example.com

    Backend: https://api.example.com

    Application API:
    https://api.example.com/api/v1

These are example domains.

Actual deployment URLs will be configured through
environment variables.

### 2.3 Frontend Environment Variables

    NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1

    NEXT_PUBLIC_AUTH_URL=http://localhost:5000

Do not hardcode backend URLs throughout frontend components.

Use a centralized API client.

Authentication forwarding may use a same-origin proxy when
required by the deployment topology.

---

## 3. API Design Conventions

### 3.1 HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or initiate operations |
| PATCH | Update resources or execute workflow actions |
| DELETE | Remove eligible unused resources |

GET endpoints must not perform business mutations.

### 3.2 Content Types

Normal application requests:

    Content-Type: application/json

Image uploads:

    Content-Type: multipart/form-data

Payment gateway callbacks:

    application/x-www-form-urlencoded

Provider-specific content types must follow official
integration requirements.

### 3.3 Field Naming

Use camelCase for JSON fields.

Examples:

- requestNumber
- customerId
- actualWeightGrams
- estimatedFeeMinor
- finalFeeMinor
- paymentStatus
- createdAt

Use lowercase application role values.

Use uppercase request, payment, and processing statuses.

### 3.4 Resource Identifiers

Application ObjectIds must be serialized as strings.

API responses should expose application document identifiers
as id rather than MongoDB-specific _id.

Embedded waste item identifiers must also be serialized as id.

Better Auth user identifiers are opaque strings.

Do not assume authentication user IDs are MongoDB ObjectIds.

### 3.5 Money

All application API monetary values use integer minor units.

Currency:

    BDT

Example:

    12500 poisha = BDT 125.00

Use explicit field names:

- pricePerKgMinor
- estimatedFeeMinor
- finalFeeMinor
- amountMinor

The frontend is responsible for converting these values
into human-readable taka amounts.

### 3.6 Weight

Use integer grams for authoritative API weight values.

Examples:

    1000 grams = 1 kg

    2500 grams = 2.5 kg

Field examples:

- estimatedWeightGrams
- actualWeightGrams
- recyclableWeightGrams
- nonRecyclableWeightGrams

The frontend converts kilogram inputs into validated
integer grams before submitting them.

The backend independently validates all quantities.

### 3.7 Date and Time

Actual timestamps use ISO 8601 UTC strings.

Example:

    2026-12-17T10:30:00.000Z

Local pickup and collection dates use:

    YYYY-MM-DD

Example:

    2026-12-20

Pickup time slots use Asia/Dhaka timezone.

Supported initial slots:

    09:00-11:00
    11:00-13:00
    14:00-16:00
    16:00-18:00

### 3.8 Nullable Values

Return null for workflow values that have not yet been set.

Examples:

    actualWeightGrams: null

    finalFeeMinor: null

    operator: null

Do not represent an unknown weight or uncalculated fee as zero.

### 3.9 Response Mapping

Do not return unrestricted Mongoose documents.

Map database records into approved response DTOs.

Internal database fields must not automatically become
public API fields.

---

## 4. Authentication and Authorization

### 4.1 Protected API Header

Protected application requests must include:

    Authorization: Bearer <jwt>

Example:

    GET /api/v1/customer/requests
    Authorization: Bearer <jwt>

Use the JWT issued by the Better Auth JWT plugin.

Do not use an ordinary session token or Google ID token
as the application bearer JWT.

### 4.2 Authentication Processing

The Express backend must:

1. Extract the bearer JWT.
2. Verify its signature.
3. Validate expected issuer and audience.
4. Validate token expiration.
5. Resolve the authenticated user.
6. Load the current authoritative role.
7. Check current account status.
8. Apply role authorization.
9. Apply resource ownership.
10. Apply applicable business state validation.

### 4.3 Role Values

    customer
    operator
    admin

Guests are not a fourth user role.

Trusted backend operations are not a user role.

### 4.4 Access Legend

| Access | Meaning |
|---|---|
| Public | Authentication not required |
| Session | Valid Better Auth session required |
| Authenticated | Valid application JWT and active eligible account |
| Customer | Customer role required |
| Operator | Operator role required |
| Admin | Admin role required |
| Owner | Authenticated owner only |
| Assigned | Currently assigned operator only |
| Gateway | Provider-specific server-side verification |

All role-specific endpoints must also enforce applicable
business rules.

### 4.5 Frontend Route Authorization

Unauthenticated dashboard visitors must be redirected
to Login.

Authenticated users must access only their permitted
dashboard.

| Role | Dashboard |
|---|---|
| customer | /dashboard |
| operator | /operator/dashboard |
| admin | /admin/dashboard |

Frontend restrictions do not replace backend authorization.

### 4.6 Ownership Rules

Customers can retrieve only their own private records.

Operators can retrieve only currently assigned requests.

Admin permissions must remain explicitly defined.

Do not implement an automatic Admin bypass for customer
or operator workflow actions.

---

## 5. Standard API Responses

### 5.1 Successful Response

HTTP 200:

    {
      "success": true,
      "message": "Operation completed successfully",
      "data": {}
    }

### 5.2 Resource Created

HTTP 201:

    {
      "success": true,
      "message": "Resource created successfully",
      "data": {
        "id": "resource-id"
      }
    }

### 5.3 Paginated Response

HTTP 200:

    {
      "success": true,
      "message": "Records retrieved successfully",
      "data": [],
      "meta": {
        "page": 1,
        "limit": 10,
        "total": 100,
        "totalPages": 10
      }
    }

The data array contains the current page of authorized
records.

### 5.4 Error Response

    {
      "success": false,
      "message": "Operation could not be completed",
      "code": "RESOURCE_CONFLICT",
      "errors": []
    }

### 5.5 Validation Error

HTTP 422:

    {
      "success": false,
      "message": "Validation failed",
      "code": "VALIDATION_ERROR",
      "errors": [
        {
          "field": "wasteItems.0.estimatedWeightGrams",
          "message": "Estimated weight must be positive"
        }
      ]
    }

Validation errors should use consistent field paths.

### 5.6 Error Details

An optional details object may be included when a
documented error requires safe additional information.

Examples:

- Updated price quote.
- Current request version.
- Payment pending state.

Do not expose private records or internal stack traces.

### 5.7 Third-Party Protocol Exceptions

The standard application response envelope does not
automatically apply to:

- Native Better Auth endpoints.
- Payment gateway callback responses.
- IPN acknowledgements.
- OAuth redirects.
- File delivery redirects.

These endpoints must follow their respective protocols.

---

## 6. HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | Successful operation |
| 201 | Resource created |
| 303 | Redirect after external payment callback |
| 400 | Malformed request or invalid JSON |
| 401 | Missing, invalid, or expired authentication |
| 403 | Insufficient permission or account restriction |
| 404 | Resource not found or outside ownership scope |
| 409 | Conflict or invalid business state |
| 413 | Uploaded file or request body too large |
| 415 | Unsupported media type |
| 422 | Input validation failed |
| 429 | Too many requests |
| 500 | Unexpected server failure |
| 503 | Required external service unavailable |

Use consistent application error codes.

Do not return HTTP 200 for failed business operations.

---

## 7. Pagination, Search, Filtering, and Sorting

### 7.1 Common Query Parameters

List endpoints that support pagination may accept:

| Parameter | Type | Default |
|---|---|---|
| page | Positive integer | 1 |
| limit | Positive integer | 10 |
| search | String | Empty |
| sortBy | Allowed field | Endpoint-specific |
| sortOrder | asc or desc | desc |

Maximum limit:

    100

Proposed maximum search length:

    120 characters

### 7.2 Common Request Filters

Where explicitly supported:

- requestStatus
- paymentStatus
- categoryId
- areaId
- operatorId
- fromDate
- toDate

Master data filters:

- isActive
- cityOrDistrict

Notification filters:

- isRead

### 7.3 Date Range Semantics

fromDate and toDate use YYYY-MM-DD.

For timestamp-based lists, interpret the selected local
calendar dates using Asia/Dhaka.

fromDate is inclusive.

toDate includes the selected local calendar day by using
an exclusive boundary at the start of the next day.

Unless otherwise documented, request list date filters
apply to createdAt.

Payment history date filters apply to attempt createdAt.

Reporting endpoints use their documented reporting dates.

### 7.4 Query Validation

The backend must:

- Reject invalid pagination values.
- Reject unsupported sorting fields.
- Validate filter values.
- Escape unsafe search expressions.
- Reject arbitrary MongoDB query operators.
- Apply ownership before retrieving records.
- Apply ownership before calculating total counts.

### 7.5 Stable Sorting

Use a stable secondary sort by resource identifier.

Default request and payment list sorting:

    createdAt descending

Default notification sorting:

    createdAt descending

Default master data sorting:

    name ascending

Service areas use areaName ascending.

### 7.6 Empty Lists

Return a successful empty response when no authorized
records match.

Example:

    {
      "success": true,
      "message": "No records found",
      "data": [],
      "meta": {
        "page": 1,
        "limit": 10,
        "total": 0,
        "totalPages": 0
      }
    }

---

## 8. Shared Enumerations

### 8.1 Request Status

    REQUESTED
    APPROVED
    REJECTED
    SCHEDULED
    COLLECTED
    AWAITING_PAYMENT
    PAID
    COMPLETED
    CANCELLED

### 8.2 Payment Status

    UNPAID
    PENDING
    PAID
    FAILED

### 8.3 Processing Status

    PENDING
    PROCESSED

### 8.4 Image Purpose

    CATEGORY_IMAGE
    PROFILE_IMAGE
    WASTE_IMAGE
    COLLECTION_PROOF

### 8.5 Payment Gateway

    SSLCOMMERZ

Gateway-specific outcomes and internal event types are
not additional application workflow statuses.

---

## 9. Shared Response DTOs

The following DTO definitions specify response field shapes.

Notation:

- string: JSON string
- integer: JSON safe integer
- boolean: JSON boolean
- nullable: value may be null
- DateTime: ISO 8601 UTC string
- LocalDate: YYYY-MM-DD string
- arrays contain the stated item type

These are data contracts, not final TypeScript interfaces.

### 9.1 ImageDTO

    {
      id: string | null,
      url: string
    }

Public category images may use permanent public URLs.

Private images must use authorized restricted delivery
or short-lived access URLs.

The response must not expose Cloudinary credentials or
unnecessary internal storage identifiers.

A provider profile image may have id set to null.

### 9.2 PublicCategoryDTO

    {
      id: string,
      name: string,
      description: string,
      image: ImageDTO,
      acceptedWaste: string[],
      pricePerKgMinor: integer | null,
      currency: "BDT",
      priceVersion: integer,
      isActive: boolean
    }

Public category responses must contain active categories only.

### 9.3 AdminCategoryDTO

Contains all PublicCategoryDTO fields plus:

    {
      createdAt: DateTime,
      updatedAt: DateTime,
      canDelete: boolean
    }

canDelete is an advisory UI capability.

The backend must revalidate deletion eligibility.

Do not expose internal reference coordination fields.

### 9.4 ServiceAreaDTO

    {
      id: string,
      areaName: string,
      cityOrDistrict: string,
      description: string,
      isActive: boolean
    }

Admin responses additionally include:

    {
      createdAt: DateTime,
      updatedAt: DateTime,
      canDelete: boolean
    }

### 9.5 RecyclingCenterDTO

    {
      id: string,
      name: string,
      address: string,
      cityOrDistrict: string,
      phoneNumber: string | null,
      email: string | null,
      description: string,
      isActive: boolean
    }

Admin responses additionally include:

    {
      createdAt: DateTime,
      updatedAt: DateTime,
      canDelete: boolean
    }

### 9.6 UserProfileDTO

    {
      id: string,
      name: string,
      email: string,
      phoneNumber: string | null,
      image: ImageDTO | null,
      role: "customer" | "operator" | "admin",
      isActive: boolean,
      profileComplete: boolean,
      mustChangePassword: boolean,
      createdAt: DateTime,
      updatedAt: DateTime
    }

Do not expose password hashes, account tokens, signing
keys, or raw session documents.

### 9.7 OperatorSummaryDTO

    {
      id: string,
      name: string,
      phoneNumber: string | null
    }

Admin operator management responses use a more detailed
profile projection defined in Section 14.

### 9.8 RecyclingDTO

    {
      processingStatus: "PENDING" | "PROCESSED",
      recyclableWeightGrams: integer | null,
      nonRecyclableWeightGrams: integer | null,
      recyclingCenter: {
        id: string,
        name: string,
        address: string,
        cityOrDistrict: string
      } | null,
      processingNotes: string,
      processedAt: DateTime | null
    }

Use saved recycling center information for historical
records.

### 9.9 WasteItemDTO

    {
      id: string,
      categoryId: string,
      categoryName: string,
      savedPricePerKgMinor: integer,
      savedPriceVersion: integer,
      estimatedWeightGrams: integer,
      estimatedSubtotalMinor: integer,
      actualWeightGrams: integer | null,
      finalSubtotalMinor: integer | null,
      description: string,
      wasteImage: ImageDTO | null,
      recycling: RecyclingDTO
    }

### 9.10 RequestSummaryDTO

    {
      id: string,
      requestNumber: string,
      requestStatus: RequestStatus,
      paymentStatus: PaymentStatus,
      categoryNames: string[],
      estimatedWeightGrams: integer,
      actualWeightGrams: integer | null,
      estimatedFeeMinor: integer,
      finalFeeMinor: integer | null,
      currency: "BDT",
      area: {
        id: string,
        areaName: string,
        cityOrDistrict: string
      },
      preferredDate: LocalDate,
      preferredTimeSlot: string,
      scheduledDate: LocalDate | null,
      scheduledTimeSlot: string | null,
      collectionStartedAt: DateTime | null,
      createdAt: DateTime,
      updatedAt: DateTime
    }

Admin list responses additionally include:

    {
      customerName: string,
      operator: OperatorSummaryDTO | null
    }

Operator list responses additionally include:

    {
      customerName: string,
      pickupAddress: string
    }

### 9.11 StatusHistoryDTO

    {
      id: string,
      eventType: string,
      fromStatus: RequestStatus | null,
      toStatus: RequestStatus | null,
      message: string,
      createdAt: DateTime
    }

Admin history responses may additionally include:

    {
      actorType: "USER" | "SYSTEM",
      actorId: string | null,
      actorRole: string | null,
      metadata: object
    }

Admin metadata must be explicitly mapped and sanitized.

### 9.12 RequestDetailDTO

Contains all RequestSummaryDTO fields plus:

    {
      customer: {
        id: string,
        name: string,
        phoneNumber: string
      },
      operator: OperatorSummaryDTO | null,
      wasteItems: WasteItemDTO[],
      pickup: {
        address: string,
        preferredDate: LocalDate,
        preferredTimeSlot: string,
        additionalInstructions: string
      },
      schedule: {
        date: LocalDate,
        timeSlot: string,
        confirmedByCurrentOperator: boolean,
        confirmedAt: DateTime | null
      } | null,
      collection: {
        collectedDate: LocalDate,
        proofImage: ImageDTO | null,
        notes: string,
        recordedAt: DateTime
      } | null,
      recyclingSummary: {
        totalItems: integer,
        processedItems: integer,
        recyclableWeightGrams: integer,
        nonRecyclableWeightGrams: integer
      },
      rejectionReason: string | null,
      cancellationReason: string | null,
      completedAt: DateTime | null,
      feeCalculatedAt: DateTime | null,
      paymentIssueCode: string | null,
      successfulPaymentId: string | null,
      statusHistory: StatusHistoryDTO[],
      version: integer,
      capabilities: RequestCapabilitiesDTO
    }

Admin and owner-customer detail responses may include the
saved customer email.

Operator responses must exclude unnecessary customer
and transaction information.

### 9.13 RequestCapabilitiesDTO

    {
      canApprove: boolean,
      canReject: boolean,
      canReassign: boolean,
      canCancel: boolean,
      canSchedule: boolean,
      canReschedule: boolean,
      canStartCollection: boolean,
      canRecordCollection: boolean,
      canPay: boolean,
      canRetryPayment: boolean,
      canResumePayment: boolean,
      canRecordRecycling: boolean,
      canComplete: boolean
    }

These fields help the frontend render permitted actions.

They must be calculated for the current authenticated
viewer and current resource state.

Capabilities are not authorization credentials.

Every mutation must independently revalidate permission
and business conditions.

### 9.14 PaymentDTO

    {
      id: string,
      requestId: string,
      requestNumber: string,
      merchantTransactionId: string,
      gatewayTransactionId: string | null,
      amountMinor: integer,
      currency: "BDT",
      gateway: "SSLCOMMERZ",
      status: PaymentStatus,
      gatewayOutcome: string | null,
      paymentMethod: string | null,
      failureCode: string | null,
      failureMessage: string | null,
      paymentDate: DateTime | null,
      verifiedAt: DateTime | null,
      createdAt: DateTime
    }

paymentDate represents the trustworthy gateway payment
date or approved verification timestamp fallback.

Admin payment responses additionally include:

    {
      customerId: string,
      reconciliationRequired: boolean,
      reconciliationReason: string | null,
      lastCheckedAt: DateTime | null
    }

Customer responses must not expose raw gateway evidence
or internal sensitive reconciliation information.

### 9.15 NotificationDTO

    {
      id: string,
      type: string,
      title: string,
      message: string,
      requestId: string | null,
      paymentId: string | null,
      isRead: boolean,
      readAt: DateTime | null,
      createdAt: DateTime
    }

### 9.16 UploadAssetDTO

    {
      id: string,
      purpose: string,
      image: ImageDTO,
      format: string,
      bytes: integer,
      width: integer | null,
      height: integer | null,
      createdAt: DateTime
    }

---

## 10. Health Check API

This endpoint is outside the application API version prefix.

### HEALTH-01: Server Health

    GET /health

Access: Public

Success: HTTP 200

    {
      "success": true,
      "message": "Server is healthy",
      "data": {
        "status": "ok"
      }
    }

If required resources are unavailable:

    HTTP 503

    {
      "success": false,
      "message": "Service temporarily unavailable",
      "code": "SERVICE_UNAVAILABLE",
      "errors": []
    }

Do not expose database credentials, environment variables,
or internal infrastructure information.

---

## 11. Authentication APIs

### 11.1 Authentication Ownership

Better Auth owns authentication operations.

Mount its native handler at:

    /api/auth

The frontend should use Better Auth Client rather than
reimplementing authentication protocols manually.

Native authentication responses must follow the installed
Better Auth version.

### 11.2 Native Authentication Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/sign-up/email | Customer registration |
| POST | /api/auth/sign-in/email | Email/password login |
| POST | /api/auth/sign-in/social | Google login initiation |
| GET | /api/auth/callback/google | Google OAuth callback |
| GET | /api/auth/get-session | Retrieve session |
| GET | /api/auth/token | Retrieve application JWT |
| GET | /api/auth/jwks | Public JWT verification keys |
| POST | /api/auth/sign-out | Logout |
| POST | /api/auth/change-password | Supported password change |

Verify exact endpoint behavior against the installed
Better Auth version and enabled plugins.

Do not expose unnecessary privileged plugin endpoints.

### 11.3 AUTH-API-01: Customer Registration

Better Auth Client method:

    authClient.signUp.email(...)

Registration input:

    {
      "name": "Example Customer",
      "email": "customer@example.com",
      "password": "<user-password>",
      "phoneNumber": "01700000000"
    }

These are illustrative values.

Requirements:

- Full name required.
- Unique valid email required.
- Password must satisfy the approved security policy.
- Phone number required for email/password registration.
- Public registration assigns customer role only.
- Privileged fields are prohibited.

The additional phoneNumber field requires the approved
Better Auth schema configuration.

Do not assume registration always creates a session when
additional verification policies are enabled.

### 11.4 AUTH-API-02: Email Login

Better Auth Client method:

    authClient.signIn.email(...)

Input:

    {
      "email": "customer@example.com",
      "password": "<user-password>"
    }

Better Auth manages authentication and session cookies.

The frontend must obtain the authoritative application
profile before role-based dashboard navigation.

### 11.5 AUTH-API-03: Google Login

Better Auth Client method:

    authClient.signIn.social(...)

Input:

    {
      "provider": "google",
      "callbackURL": "<allowed-frontend-callback-url>"
    }

Rules:

- New public Google users become customers.
- Existing users retain their roles.
- Callback destinations must be approved.
- Missing phone information must be completed before
  collection request creation.

### 11.6 AUTH-API-04: JWT Retrieval

    GET /api/auth/token

Access: Valid Better Auth session

Response from the JWT plugin:

    {
      "token": "<jwt>"
    }

Preferred frontend method:

    authClient.token()

Use the configured Better Auth JWT client plugin.

Do not introduce a duplicate custom JWT issuance system.

### 11.7 AUTH-API-05: Logout

Better Auth Client method:

    authClient.signOut()

After logout, the frontend must:

- Clear its access JWT.
- Clear private query caches.
- Clear account-specific client state.
- Redirect appropriately.

Server-side session revocation behavior and JWT lifetime
are defined in SECURITY.md.

### 11.8 Authentication Error Handling

Native Better Auth error formats may differ from the
standard application API envelope.

The frontend authentication service must normalize these
errors into appropriate user-facing messages.

Do not assume all native authentication operations return
the application's success and data fields.

---

## 12. Public APIs

All endpoints in this and following application sections
use the /api/v1 prefix.

### 12.1 Endpoint Summary

| Method | Endpoint | Access | Response |
|---|---|---|---|
| GET | /categories | Public | Paginated PublicCategoryDTO |
| GET | /categories/:id | Public | PublicCategoryDTO |
| GET | /areas | Public | Paginated ServiceAreaDTO |
| GET | /config/pickup-options | Public | Pickup configuration |
| GET | /analytics/public | Public | Approved aggregate statistics |

### 12.2 PUB-API-01: List Active Categories

    GET /api/v1/categories

Supported query parameters:

- page
- limit
- search
- sortBy: name, pricePerKgMinor
- sortOrder

Default sort:

    name asc

Return only active categories.

Used by:

- Homepage.
- Services page.
- Waste categories page.
- Customer request form.
- Public footer category links.

### 12.3 PUB-API-02: Category Details

    GET /api/v1/categories/:id

Return PublicCategoryDTO.

Return 404 when the category does not exist or is inactive.

### 12.4 PUB-API-03: Active Service Areas

    GET /api/v1/areas

Supported query parameters:

- page
- limit
- search
- cityOrDistrict
- sortBy: areaName, cityOrDistrict
- sortOrder

Return active service areas only.

### 12.5 PUB-API-04: Pickup Options

    GET /api/v1/config/pickup-options

Response data:

    {
      "timezone": "Asia/Dhaka",
      "currency": "BDT",
      "timeSlots": [
        {
          "value": "09:00-11:00",
          "label": "09:00 AM - 11:00 AM"
        },
        {
          "value": "11:00-13:00",
          "label": "11:00 AM - 01:00 PM"
        },
        {
          "value": "14:00-16:00",
          "label": "02:00 PM - 04:00 PM"
        },
        {
          "value": "16:00-18:00",
          "label": "04:00 PM - 06:00 PM"
        }
      ]
    }

This endpoint exposes supported configuration.

It does not guarantee operator availability for a slot.

### 12.6 PUB-API-05: Public Environmental Statistics

    GET /api/v1/analytics/public

Response data:

    {
      completedRequests: integer,
      totalCollectedWeightGrams: integer,
      totalProcessedRecyclableWeightGrams: integer
    }

Return only approved aggregate statistics.

Do not expose:

- Customer identities.
- Operator identities.
- Private payment records.
- Internal revenue information.

When no records exist, return zero values.

This endpoint supports the proposed Environmental Impact
homepage section.

---

## 13. Profile APIs

### 13.1 Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| GET | /profile | Authenticated |
| PATCH | /profile | Authenticated |

These shared endpoints serve all three role-specific
profile pages.

Separate duplicated customer, operator, and admin profile
APIs are not required.

### 13.2 PROFILE-API-01: Get Own Profile

    GET /api/v1/profile

Response: UserProfileDTO

Use the authenticated user ID.

This endpoint provides authoritative information for
role-based navigation and account restrictions.

A user with a required temporary password change may
receive a restricted own-profile response needed for
account recovery instructions.

Inactive accounts must not receive normal private
business access.

### 13.3 PROFILE-API-02: Update Own Profile

    PATCH /api/v1/profile

Allowed input fields:

    {
      name?: string,
      phoneNumber?: string,
      profileImageAssetId?: string | null
    }

At least one editable field must be provided.

An explicit null image reference requests removal of
the current profile image reference.

Validate upload ownership and purpose.

Response: Updated UserProfileDTO

Prohibited fields:

- id
- email
- role
- isActive
- mustChangePassword
- authentication credentials

Password changes must use approved Better Auth operations.

General profile updates must not clear a required
password-change flag.

---

## 14. Admin Management APIs

All endpoints in this section require:

- Valid application JWT.
- Current admin role.
- Active eligible account.

### 14.1 Waste Category Endpoints

| Method | Endpoint | Response |
|---|---|---|
| GET | /admin/categories | Paginated AdminCategoryDTO |
| POST | /admin/categories | AdminCategoryDTO |
| GET | /admin/categories/:id | AdminCategoryDTO |
| PATCH | /admin/categories/:id | AdminCategoryDTO |
| PATCH | /admin/categories/:id/status | AdminCategoryDTO |
| DELETE | /admin/categories/:id | DeletionResult |

DeletionResult:

    {
      id: string,
      deleted: true
    }

Use HTTP 200 for successful deletion with this response.

#### ADM-CAT-01: Create Category

    POST /api/v1/admin/categories

Request body:

    {
      "name": "Plastic Waste",
      "description": "Collection of accepted plastic waste.",
      "imageAssetId": "<uploaded-asset-id>",
      "acceptedWaste": [
        "Plastic bottles",
        "Plastic containers"
      ],
      "pricePerKgMinor": 1000,
      "isActive": true
    }

Validation:

- Name and description required.
- Unique normalized name.
- Valid category image asset required.
- Accepted waste examples validated.
- Active category price must be positive.
- Currency is determined by the backend.

Response: HTTP 201 and AdminCategoryDTO.

#### ADM-CAT-02: List Categories

    GET /api/v1/admin/categories

Filters:

- isActive
- search
- page
- limit
- sortBy: name, pricePerKgMinor, createdAt
- sortOrder

Include active and inactive categories.

#### ADM-CAT-03: Update Category

    PATCH /api/v1/admin/categories/:id

Allowed fields:

    {
      name?: string,
      description?: string,
      imageAssetId?: string,
      acceptedWaste?: string[],
      pricePerKgMinor?: integer | null
    }

Validate the resulting category state.

Increment priceVersion when the price changes.

Do not update historical collection prices.

#### ADM-CAT-04: Update Category Status

    PATCH /api/v1/admin/categories/:id/status

Request body:

    {
      "isActive": false
    }

Activation requires valid image and pricing information.

Deactivation must not invalidate existing requests.

#### ADM-CAT-05: Delete Category

    DELETE /api/v1/admin/categories/:id

Allowed only for unused categories.

Referenced categories return:

    HTTP 409
    code: RESOURCE_REFERENCED

---

### 14.2 Service Area Endpoints

| Method | Endpoint | Response |
|---|---|---|
| GET | /admin/areas | Paginated ServiceAreaDTO |
| POST | /admin/areas | ServiceAreaDTO |
| GET | /admin/areas/:id | ServiceAreaDTO |
| PATCH | /admin/areas/:id | ServiceAreaDTO |
| PATCH | /admin/areas/:id/status | ServiceAreaDTO |
| DELETE | /admin/areas/:id | DeletionResult |

#### ADM-AREA-01: Create Service Area

    POST /api/v1/admin/areas

Request body:

    {
      "areaName": "Example Collection Area",
      "cityOrDistrict": "Example District",
      "description": "Available waste collection area.",
      "isActive": true
    }

Response: HTTP 201 and administrative ServiceAreaDTO.

Require a unique normalized area name within the
normalized city or district.

#### ADM-AREA-02: List Service Areas

Supported query parameters:

- page
- limit
- search
- isActive
- cityOrDistrict
- sortBy: areaName, cityOrDistrict, createdAt
- sortOrder

#### ADM-AREA-03: Update Service Area

Allowed fields:

    {
      areaName?: string,
      cityOrDistrict?: string,
      description?: string
    }

#### ADM-AREA-04: Change Service Area Status

Request body:

    {
      "isActive": false
    }

Inactive areas are unavailable for new requests.

#### ADM-AREA-05: Delete Service Area

Delete only unused areas.

Referenced areas return HTTP 409 with
RESOURCE_REFERENCED.

---

### 14.3 Recycling Center Endpoints

| Method | Endpoint | Response |
|---|---|---|
| GET | /admin/recycling-centers | Paginated RecyclingCenterDTO |
| POST | /admin/recycling-centers | RecyclingCenterDTO |
| GET | /admin/recycling-centers/:id | RecyclingCenterDTO |
| PATCH | /admin/recycling-centers/:id | RecyclingCenterDTO |
| PATCH | /admin/recycling-centers/:id/status | RecyclingCenterDTO |
| DELETE | /admin/recycling-centers/:id | DeletionResult |

#### ADM-RC-01: Create Recycling Center

Request body:

    {
      "name": "Example Recycling Center",
      "address": "Example center address",
      "cityOrDistrict": "Example District",
      "phoneNumber": null,
      "email": null,
      "description": "Recycling processing center.",
      "isActive": true
    }

Response: HTTP 201 and administrative RecyclingCenterDTO.

#### ADM-RC-02: List Centers

Supported query parameters:

- page
- limit
- search
- isActive
- cityOrDistrict
- sortBy: name, cityOrDistrict, createdAt
- sortOrder

#### ADM-RC-03: Update Center

Allowed fields:

    {
      name?: string,
      address?: string,
      cityOrDistrict?: string,
      phoneNumber?: string | null,
      email?: string | null,
      description?: string
    }

#### ADM-RC-04: Change Center Status

Request body:

    {
      "isActive": false
    }

#### ADM-RC-05: Delete Center

Delete only unused recycling centers.

Preserve referenced centers and historical snapshots.

---

### 14.4 Operator Management Endpoints

| Method | Endpoint | Response |
|---|---|---|
| GET | /admin/operators | Paginated OperatorAdminDTO |
| POST | /admin/operators | OperatorAdminDTO |
| GET | /admin/operators/:id | OperatorAdminDetailDTO |
| PATCH | /admin/operators/:id | OperatorAdminDTO |
| PATCH | /admin/operators/:id/status | OperatorAdminDTO |
| DELETE | /admin/operators/:id | DeletionResult |
| GET | /admin/operators/:id/requests | Paginated RequestSummaryDTO |

OperatorAdminDTO:

    {
      id: string,
      name: string,
      email: string,
      phoneNumber: string | null,
      image: ImageDTO | null,
      role: "operator",
      isActive: boolean,
      mustChangePassword: boolean,
      canDelete: boolean,
      canDeactivate: boolean,
      createdAt: DateTime,
      updatedAt: DateTime
    }

OperatorAdminDetailDTO contains all OperatorAdminDTO fields
plus:

    {
      statistics: OperatorDashboardSummaryDTO
    }

Capability fields must be calculated from current
eligibility and historical references.

#### ADM-OPR-01: Create Operator

    POST /api/v1/admin/operators

Request body:

    {
      "name": "Example Operator",
      "email": "operator@example.com",
      "phoneNumber": "01700000000",
      "temporaryPassword": "<temporary-password>"
    }

Rules:

- Email must be unique.
- Required fields must be validated.
- Backend assigns operator role.
- Create the account through supported Better Auth
  server-side operations.
- Initialize required lifecycle coordination data.
- Apply the approved temporary password policy.

Response: HTTP 201 and OperatorAdminDTO.

Never return the temporary password in the response.

#### ADM-OPR-02: List Operators

Query parameters:

- page
- limit
- search
- isActive
- sortBy: name, email, createdAt
- sortOrder

Search may match name, email, or phone number.

#### ADM-OPR-03: Update Operator

Allowed fields:

    {
      name?: string,
      phoneNumber?: string,
      profileImageAssetId?: string | null
    }

Email changes and password-reset administration are
outside this general update endpoint.

Do not allow arbitrary role modifications.

#### ADM-OPR-04: Activate or Deactivate Operator

Request body:

    {
      "isActive": false
    }

Follow operator lifecycle restrictions defined in
BUSINESS_RULES.md and DATABASE.md.

If unresolved assignments prevent normal deactivation:

    HTTP 409
    code: OPERATOR_HAS_ACTIVE_REQUESTS

#### ADM-OPR-05: Delete Operator

Delete only eligible unused operator accounts.

Historical operator references prevent permanent deletion.

Use approved Better Auth account deletion mechanisms.

#### ADM-OPR-06: Operator Assigned Requests

    GET /api/v1/admin/operators/:id/requests

Return current assigned requests for the selected operator.

Support requestStatus, paymentStatus, search, date filters,
pagination, and createdAt sorting.

Historical reassignment information remains available
through administrative request history.

---

## 15. Customer Collection Request APIs

All endpoints require an active eligible customer account.

Request creation additionally requires complete required
profile information.

### 15.1 Endpoint Summary

| Method | Endpoint | Response |
|---|---|---|
| POST | /customer/requests/quote | QuoteDTO |
| POST | /customer/requests | RequestDetailDTO |
| GET | /customer/requests | Paginated RequestSummaryDTO |
| GET | /customer/requests/:id | RequestDetailDTO |
| PATCH | /customer/requests/:id/cancel | RequestDetailDTO |

### 15.2 CUS-REQ-01: Calculate Request Quote

    POST /api/v1/customer/requests/quote

Request body:

    {
      "wasteItems": [
        {
          "categoryId": "<plastic-category-id>",
          "estimatedWeightGrams": 10000
        },
        {
          "categoryId": "<paper-category-id>",
          "estimatedWeightGrams": 5000
        }
      ]
    }

Rules:

- At least one active category.
- No duplicate categories.
- Every estimated weight must be positive.
- Use current authoritative database prices.
- Do not create a collection request.

QuoteDTO:

    {
      items: [
        {
          categoryId: string,
          categoryName: string,
          estimatedWeightGrams: integer,
          pricePerKgMinor: integer,
          priceVersion: integer,
          estimatedSubtotalMinor: integer
        }
      ],
      totalEstimatedWeightGrams: integer,
      estimatedFeeMinor: integer,
      currency: "BDT"
    }

Illustrative response data:

    {
      "items": [
        {
          "categoryId": "<plastic-category-id>",
          "categoryName": "Plastic Waste",
          "estimatedWeightGrams": 10000,
          "pricePerKgMinor": 1000,
          "priceVersion": 1,
          "estimatedSubtotalMinor": 10000
        },
        {
          "categoryId": "<paper-category-id>",
          "categoryName": "Paper Waste",
          "estimatedWeightGrams": 5000,
          "pricePerKgMinor": 500,
          "priceVersion": 1,
          "estimatedSubtotalMinor": 2500
        }
      ],
      "totalEstimatedWeightGrams": 15000,
      "estimatedFeeMinor": 12500,
      "currency": "BDT"
    }

The quote is not a permanently reserved price.

Prices must be checked again during submission.

### 15.3 CUS-REQ-02: Create Collection Request

    POST /api/v1/customer/requests

Required request header:

    Idempotency-Key: <unique-client-generated-key>

Request body:

    {
      "areaId": "<service-area-id>",
      "wasteItems": [
        {
          "categoryId": "<plastic-category-id>",
          "estimatedWeightGrams": 10000,
          "expectedPriceVersion": 1,
          "description": "Used plastic bottles",
          "wasteImageAssetId": null
        },
        {
          "categoryId": "<paper-category-id>",
          "estimatedWeightGrams": 5000,
          "expectedPriceVersion": 1
        }
      ],
      "pickup": {
        "address": "Example pickup address",
        "preferredDate": "2026-12-20",
        "preferredTimeSlot": "09:00-11:00",
        "additionalInstructions": "Call before arrival."
      }
    }

Dates and identifiers shown above are illustrative.

Backend responsibilities:

- Resolve the authenticated customer.
- Verify profile completion.
- Verify selected active categories.
- Verify the active service area.
- Validate all quantities.
- Validate pickup date and time.
- Validate optional image references.
- Verify expected price versions.
- Calculate the estimated fee.
- Generate a unique request number.
- Save authoritative snapshots.
- Create initial history and notification records.

Initial states:

    requestStatus = REQUESTED
    paymentStatus = UNPAID

Response:

    HTTP 201

    data: RequestDetailDTO

For an equivalent replay of an already successful
submission, return HTTP 200 and the existing authorized
request representation.

#### Price Changed Response

    HTTP 409

    {
      "success": false,
      "message": "Category prices have changed. Review the updated quote.",
      "code": "PRICE_CHANGED",
      "errors": [],
      "details": {
        "quote": "<QuoteDTO object>"
      }
    }

The quote field contains the actual QuoteDTO object,
not a string.

The frontend must:

- Display updated prices.
- Require customer confirmation.
- Submit updated expected price versions.

Never silently accept a different quoted fee.

### 15.4 CUS-REQ-03: List Own Requests

    GET /api/v1/customer/requests

Supported query parameters:

- page
- limit
- search: request number
- requestStatus
- paymentStatus
- fromDate
- toDate
- sortBy: createdAt, updatedAt
- sortOrder

Response: Paginated RequestSummaryDTO.

Scope all records and counts by the authenticated
customerId.

### 15.5 CUS-REQ-04: View Request Details

    GET /api/v1/customer/requests/:id

Response: RequestDetailDTO.

Return 404 when the request does not exist or does
not belong to the authenticated customer.

### 15.6 CUS-REQ-05: Cancel Own Request

    PATCH /api/v1/customer/requests/:id/cancel

Request body:

    {
      "reason": "Pickup is no longer required."
    }

reason is optional for customer cancellation.

Requirements:

- Request belongs to the customer.
- Status is REQUESTED, APPROVED, or SCHEDULED.
- Collection has not started.

Response: Updated RequestDetailDTO.

Do not delete the request.

Use CANCELLED as the resulting request status.

---

## 16. Admin Collection Request APIs

All endpoints require Admin authorization.

### 16.1 Endpoint Summary

| Method | Endpoint | Response |
|---|---|---|
| GET | /admin/requests | Paginated RequestSummaryDTO |
| GET | /admin/requests/:id | RequestDetailDTO |
| PATCH | /admin/requests/:id/approve | RequestDetailDTO |
| PATCH | /admin/requests/:id/reject | RequestDetailDTO |
| PATCH | /admin/requests/:id/reassign | RequestDetailDTO |
| PATCH | /admin/requests/:id/cancel | RequestDetailDTO |

No unrestricted request status update endpoint is permitted.

### 16.2 ADM-REQ-01: List All Requests

Supported query parameters:

- page
- limit
- search
- requestStatus
- paymentStatus
- categoryId
- areaId
- operatorId
- fromDate
- toDate
- sortBy: createdAt, updatedAt, estimatedFeeMinor, finalFeeMinor
- sortOrder

Search may match:

- Request number.
- Customer snapshot name.

### 16.3 ADM-REQ-02: View Request Details

    GET /api/v1/admin/requests/:id

Return authorized administrative RequestDetailDTO.

Include appropriate collection, payment, recycling,
and history information.

### 16.4 ADM-REQ-03: Approve and Assign

    PATCH /api/v1/admin/requests/:id/approve

Request body:

    {
      "operatorId": "<operator-user-id>"
    }

Requirements:

- Current status is REQUESTED.
- Selected operator exists.
- Operator is active and eligible.
- Collection has not started.
- Operator lifecycle guard permits assignment.

Backend actions:

- Assign operator.
- Save approval information.
- Update status to APPROVED.
- Save history.
- Notify customer and operator.

Response: Updated RequestDetailDTO.

### 16.5 ADM-REQ-04: Reject Request

    PATCH /api/v1/admin/requests/:id/reject

Request body:

    {
      "reason": "The submitted waste is outside the accepted collection scope."
    }

A non-empty reason is required.

Eligible states:

- REQUESTED
- APPROVED
- SCHEDULED

Collection must not have started.

Result:

    requestStatus = REJECTED

### 16.6 ADM-REQ-05: Reassign Operator

    PATCH /api/v1/admin/requests/:id/reassign

Request body:

    {
      "operatorId": "<replacement-operator-id>",
      "reason": "Operator availability changed."
    }

operatorId is required.

reason is optional but recommended.

Requirements:

- Current status is APPROVED or SCHEDULED.
- Collection has not started.
- Replacement operator is active and eligible.
- Replacement differs from current operator.

Preserve historical assignment information.

For an already scheduled request, clear current operator
schedule confirmation and require replacement confirmation.

Preserve the SCHEDULED state.

### 16.7 ADM-REQ-06: Cancel Request

    PATCH /api/v1/admin/requests/:id/cancel

Request body:

    {
      "reason": "Collection cannot be provided."
    }

A non-empty reason is mandatory.

Collection must not have started.

Result:

    requestStatus = CANCELLED

### 16.8 Request Deletion

No permanent collection request deletion endpoint will
be exposed under the proposed initial policy.

---

## 17. Operator Collection APIs

All endpoints require:

- Current operator role.
- Active account.
- Completion of required account security actions.
- Current assignment ownership for target requests.

### 17.1 Endpoint Summary

| Method | Endpoint | Response |
|---|---|---|
| GET | /operator/requests | Paginated RequestSummaryDTO |
| GET | /operator/requests/:id | RequestDetailDTO |
| PATCH | /operator/requests/:id/schedule | RequestDetailDTO |
| PATCH | /operator/requests/:id/start-collection | RequestDetailDTO |
| PATCH | /operator/requests/:id/collect | RequestDetailDTO |

### 17.2 OPR-REQ-01: Assigned Requests

    GET /api/v1/operator/requests

Query parameters:

- page
- limit
- search
- requestStatus
- categoryId
- areaId
- fromDate
- toDate
- sortBy: createdAt, updatedAt
- sortOrder

Search may match request number and assigned customer name.

Apply current operator assignment before filtering,
counting, and pagination.

### 17.3 OPR-REQ-02: View Assigned Request

    GET /api/v1/operator/requests/:id

Return the authorized operator RequestDetailDTO.

Return 404 when the request is not currently assigned
to the authenticated operator.

### 17.4 OPR-REQ-03: Confirm or Revise Schedule

    PATCH /api/v1/operator/requests/:id/schedule

Request body:

    {
      "date": "2026-12-20",
      "timeSlot": "09:00-11:00"
    }

The endpoint supports:

- Initial scheduling of APPROVED requests.
- Rescheduling of SCHEDULED requests before collection.
- Confirmation by a replacement assigned operator.

Requirements:

- Operator currently owns the assignment.
- Collection has not started.
- Confirmed pickup window is valid.

Result:

    requestStatus = SCHEDULED

Persist schedule confirmation and history.

Notify the customer when required.

### 17.5 OPR-REQ-04: Start Collection

    PATCH /api/v1/operator/requests/:id/start-collection

Request body:

    {}

Requirements:

- Request status is SCHEDULED.
- Current operator confirmed the schedule.
- Collection has not already started.
- Operator is still assigned.

Backend actions:

- Set collectionStartedAt using server time.
- Record COLLECTION_STARTED history event.
- Keep request status as SCHEDULED.

After this operation, normal cancellation, rejection,
reassignment, and rescheduling are prohibited.

### 17.6 OPR-REQ-05: Record Actual Collection

    PATCH /api/v1/operator/requests/:id/collect

Request body:

    {
      "wasteItems": [
        {
          "wasteItemId": "<plastic-waste-item-id>",
          "actualWeightGrams": 12000
        },
        {
          "wasteItemId": "<paper-waste-item-id>",
          "actualWeightGrams": 4000
        }
      ],
      "collectedDate": "2026-12-20",
      "proofImageAssetId": null,
      "notes": "Waste collected successfully."
    }

Validation:

- Request is SCHEDULED.
- Physical collection has started.
- Caller remains the assigned operator.
- Every existing waste item appears exactly once.
- No unrelated waste items are accepted.
- Actual weights are valid non-negative integers.
- Collection date is valid.
- Optional proof asset is authorized.

The frontend must not submit:

- Unit prices.
- Final fee.
- Payment status.
- Arbitrary request status.

Backend processing:

1. Save actual quantities.
2. Save collection information.
3. Record COLLECTED history event.
4. Calculate final fee from saved unit prices.
5. Save final subtotals and final fee.
6. Record AWAITING_PAYMENT history event.
7. Notify customer.

Normal successful response:

    requestStatus = AWAITING_PAYMENT
    paymentStatus = UNPAID

Response: Updated RequestDetailDTO.

Both logical collection and fee calculation events must
be preserved even if finalized in one database operation.

No separate frontend-controlled final fee endpoint is
required.

---

## 18. Payment APIs

### 18.1 Payment Gateway

Use SSLCommerz as the proposed payment gateway.

Use sandbox mode during development and assignment testing.

All authoritative payment operations belong to Express.

### 18.2 Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| POST | /payments/initiate | Owner customer |
| GET | /customer/payments | Customer |
| GET | /customer/payments/:id | Owner customer |
| GET | /customer/requests/:id/payment-status | Owner customer |
| GET | /admin/payments | Admin |
| GET | /admin/payments/:id | Admin |
| POST | /admin/payments/:id/reconcile | Admin |
| POST | /payments/callback/success | Gateway |
| POST | /payments/callback/fail | Gateway |
| POST | /payments/callback/cancel | Gateway |
| POST | /payments/ipn | Gateway |

The administrative reconciliation endpoint is a proposed
supporting operation.

It does not authorize manual payment approval.

### 18.3 PAY-API-01: Initiate Payment

    POST /api/v1/payments/initiate

Required header:

    Idempotency-Key: <unique-payment-operation-key>

Request body:

    {
      "requestId": "<collection-request-id>"
    }

The client must not submit:

- amountMinor
- finalFeeMinor
- currency
- customerId
- paymentStatus
- gateway transaction identifiers
- arbitrary gateway callback URLs

Backend requirements:

- Authenticate the customer.
- Verify request ownership.
- Require AWAITING_PAYMENT status.
- Verify the authoritative final fee.
- Verify gateway-supported amount.
- Check for existing successful payment.
- Check unresolved payment attempts.
- Reserve or reuse an eligible payment attempt.
- Create the gateway session.

Response data:

    {
      "paymentId": "<payment-attempt-id>",
      "requestId": "<collection-request-id>",
      "requestNumber": "WC-2026-000001",
      "amountMinor": 20000,
      "currency": "BDT",
      "paymentStatus": "PENDING",
      "redirectUrl": "<validated-gateway-url>"
    }

Return HTTP 201 for a newly initialized payment attempt.

Return HTTP 200 when reusing an eligible existing session.

Only redirect to gateway URLs validated against the
configured provider integration.

#### Uncertain or Pending Initialization

When a payment attempt exists but no safe redirect URL
can be returned:

    HTTP 409
    code: PAYMENT_ATTEMPT_PENDING

Safe error details may include:

    {
      paymentId: string,
      requestId: string
    }

The frontend must check authoritative payment status.

It must not create repeated competing payment sessions.

#### Unsupported Amount

    HTTP 409
    code: PAYMENT_AMOUNT_UNSUPPORTED

Do not modify the saved fee.

Do not fabricate successful payment.

Follow the unresolved fee handling policy in BUSINESS_RULES.md.

### 18.4 PAY-API-02: Customer Payment History

    GET /api/v1/customer/payments

Query parameters:

- page
- limit
- search
- status
- fromDate
- toDate
- sortBy: createdAt, amountMinor
- sortOrder

Search may match:

- Request number.
- Merchant transaction identifier.
- Permitted gateway transaction identifier.

Response: Paginated PaymentDTO.

Scope all results to the authenticated customer.

### 18.5 PAY-API-03: Customer Payment Details

    GET /api/v1/customer/payments/:id

Response: PaymentDTO.

The path identifier is the internal payment attempt ID.

It is not the gateway transaction identifier.

Verify both payment ownership and related request ownership.

### 18.6 PAY-API-04: Request Payment Status

    GET /api/v1/customer/requests/:id/payment-status

Response data:

    {
      requestId: string,
      requestNumber: string,
      requestStatus: RequestStatus,
      paymentStatus: PaymentStatus,
      finalFeeMinor: integer | null,
      currency: "BDT",
      activePayment: PaymentDTO | null,
      successfulPayment: PaymentDTO | null,
      latestAttempt: PaymentDTO | null,
      paymentIssueCode: string | null,
      capabilities: {
        canPay: boolean,
        canRetryPayment: boolean,
        canResumePayment: boolean
      }
    }

Use this endpoint for payment result pages and bounded
status polling.

Do not perform business mutations from this GET endpoint.

Payment reconciliation must occur through the approved
backend reconciliation mechanism.

### 18.7 PAY-API-05: Administrative Payment History

    GET /api/v1/admin/payments

Query parameters:

- page
- limit
- search
- status
- requestId
- reconciliationRequired
- fromDate
- toDate
- sortBy: createdAt, amountMinor, verifiedAt
- sortOrder

Response: Paginated administrative PaymentDTO.

### 18.8 PAY-API-06: Administrative Payment Details

    GET /api/v1/admin/payments/:id

Response: Administrative PaymentDTO.

Do not expose raw sensitive provider data.

### 18.9 PAY-API-07: Reconcile Payment

    POST /api/v1/admin/payments/:id/reconcile

Request body:

    {}

The backend queries the gateway using its supported
verification or transaction lookup mechanisms.

The administrator cannot supply the transaction result.

Response data:

    {
      payment: PaymentDTO,
      reconciliationRequired: boolean
    }

Return the administrative payment projection.

If the result remains uncertain, preserve that state.

If the provider is unavailable, return HTTP 503 without
inventing a transaction result.

Apply rate limiting and idempotency safeguards.

### 18.10 PAY-API-08: Successful Payment Callback

    POST /api/v1/payments/callback/success

Access: Gateway verification.

No customer JWT required.

Relevant provider fields may include:

- tran_id
- val_id
- amount
- currency
- status
- bank_tran_id

These are provider fields, not trusted application
payment results.

Backend actions:

1. Locate the existing payment attempt.
2. Perform server-side gateway verification.
3. Verify expected transaction details.
4. Verify amount and currency.
5. Apply duplicate transaction protection.
6. Atomically settle the accepted payment.
7. Update the related request to PAID.
8. Create history and notifications.

Redirect using HTTP 303 to an approved frontend
payment result route.

Example:

    /payment/success?paymentId=<internal-payment-id>

Use the success result route only after accepted
verified settlement.

If payment cannot yet be verified, use a neutral pending
result route.

### 18.11 PAY-API-09: Failed Payment Callback

    POST /api/v1/payments/callback/fail

Treat callback input as untrusted.

Verify or reconcile the reported outcome.

Mark the attempt FAILED only when the unsuccessful
outcome is conclusively established.

Never overwrite a verified successful payment.

Example redirect:

    /payment/failed?paymentId=<internal-payment-id>

If uncertain, redirect to the pending result page.

### 18.12 PAY-API-10: Cancelled Payment Callback

    POST /api/v1/payments/callback/cancel

Record the provider cancellation outcome safely.

An unresolved attempt must remain protected from
competing payment sessions.

Cancellation of a payment attempt does not cancel
the collection request.

Example redirect:

    /payment/cancelled?paymentId=<internal-payment-id>

Use the pending route when payment settlement remains
uncertain.

### 18.13 PAY-API-11: IPN

    POST /api/v1/payments/ipn

Access: Gateway verification.

IPN processing does not require a browser session.

Use the provider's documented server-side validation.

Repeated IPN messages must not duplicate:

- Payment records.
- Accepted settlement.
- Revenue.
- Status history.
- Notifications.

Acknowledge successfully handled messages using the
provider-compatible HTTP response.

Do not acknowledge an unpersisted result as successfully
processed.

Return an appropriate failure response for retryable
processing failures.

Preserve uncertain outcomes for reconciliation.

### 18.14 Payment Result Pages

Frontend routes:

    /payment/success
    /payment/failed
    /payment/cancelled
    /payment/pending

The pending page is a proposed additional route.

All four pages must obtain authoritative payment results
from the backend.

The route name and query parameters are not proof of
successful payment.

If authentication is missing, require login before
displaying private payment information.

Do not include private payment data or credentials
in redirect URLs.

### 18.15 Payment Retry

Use the same initiation endpoint:

    POST /api/v1/payments/initiate

A new eligible retry uses a new idempotency key.

A network retry of the same logical initiation uses
the original key.

The backend must confirm that previous unresolved
attempts cannot result in duplicate charging.

No unrestricted retry endpoint is required.

### 18.16 Gateway Integration Boundary

Exact SSLCommerz payload fields, session responses,
validation responses, amount limits, and callback
acknowledgement behavior must follow the selected
merchant integration.

Never assume the local payment status is identical
to the provider's raw transaction outcome.

The application must preserve verified external evidence
for unexpected settlements without accepting duplicate
canonical successful payments.

---

## 19. Operator Recycling APIs

All endpoints require Operator authorization.

Request-specific operations require current assignment
ownership.

### 19.1 Endpoint Summary

| Method | Endpoint | Response |
|---|---|---|
| GET | /operator/recycling | Paginated RequestSummaryDTO |
| GET | /operator/recycling/:id | RequestDetailDTO |
| GET | /operator/recycling-centers | Paginated RecyclingCenterDTO |
| PATCH | /operator/requests/:id/recycling/:wasteItemId | RequestDetailDTO |
| PATCH | /operator/requests/:id/complete | RequestDetailDTO |

### 19.2 REC-API-01: List Recycling Requests

    GET /api/v1/operator/recycling

Supported query parameters:

- page
- limit
- search
- requestStatus: PAID or COMPLETED
- sortBy: createdAt, updatedAt
- sortOrder

Default requestStatus:

    PAID

Return assigned eligible recycling requests.

Completed records may be retrieved using the COMPLETED
filter for read-only historical viewing.

### 19.3 REC-API-02: Recycling Request Details

    GET /api/v1/operator/recycling/:id

Return RequestDetailDTO for an assigned paid or completed
request.

Unpaid requests are not eligible for recycling operations.

### 19.4 REC-API-03: Active Recycling Centers

    GET /api/v1/operator/recycling-centers

Query parameters:

- page
- limit
- search
- cityOrDistrict
- sortBy: name, cityOrDistrict
- sortOrder

Return active centers only.

Historical inactive center snapshots may still appear
in existing recycling records.

### 19.5 REC-API-04: Record Category Processing

    PATCH /api/v1/operator/requests/:id/recycling/:wasteItemId

Request body:

    {
      "recyclableWeightGrams": 9000,
      "nonRecyclableWeightGrams": 3000,
      "recyclingCenterId": "<active-center-id>",
      "processingNotes": "Plastic waste sorted."
    }

recyclingCenterId may be null.

Requirements:

- Request belongs to the currently assigned operator.
- Request status is PAID.
- Payment status is PAID.
- Verified successful payment exists.
- Waste item exists.
- Actual collected weight is available.

Validation:

    recyclableWeightGrams + nonRecyclableWeightGrams
    = actualWeightGrams

Both submitted weights must be non-negative integers.

Do not allow the client to modify actualWeightGrams.

After validation, the backend sets:

    processingStatus = PROCESSED

The same endpoint supports eligible corrections while
the request remains PAID.

Corrections must preserve history.

Response: Updated RequestDetailDTO.

### 19.6 REC-API-05: Complete Collection Request

    PATCH /api/v1/operator/requests/:id/complete

Request body:

    {}

Requirements:

- Request status is PAID.
- Verified successful payment exists.
- All waste items are PROCESSED.
- All recycling quantities remain valid.
- Caller remains the assigned active operator.

Result:

    requestStatus = COMPLETED
    paymentStatus = PAID

Save completion history and notification.

Response: Updated RequestDetailDTO.

If processing remains incomplete:

    HTTP 409
    code: PROCESSING_INCOMPLETE

---

## 20. Dashboard APIs

### 20.1 Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| GET | /customer/dashboard | Customer |
| GET | /operator/dashboard | Operator |
| GET | /admin/dashboard | Admin |
| GET | /admin/analytics | Admin |

Dashboard endpoints return combined statistics and
chart data suitable for their respective pages.

Do not require individual HTTP requests for every card.

### 20.2 Common Reporting Query

Dashboard and analytics endpoints may accept:

    months=6

Default:

    6

Allowed values:

    3, 6, 12

Monthly series include the current local calendar month
and the selected number of months in total.

Summary cards remain all-time metrics.

The months parameter affects monthly chart series only.

### 20.3 Common Analytics DTOs

StatusCountDTO:

    {
      status: RequestStatus,
      count: integer
    }

CategoryWeightDTO:

    {
      categoryId: string,
      categoryName: string,
      totalWeightGrams: integer
    }

MonthlyRequestDTO:

    {
      month: string,
      count: integer
    }

MonthlyCollectionDTO:

    {
      month: string,
      collectionCount: integer,
      totalWeightGrams: integer
    }

MonthlyRevenueDTO:

    {
      month: string,
      revenueMinor: integer
    }

Month format:

    YYYY-MM

RecyclingDistributionDTO:

    {
      recyclableWeightGrams: integer,
      nonRecyclableWeightGrams: integer,
      totalProcessedWeightGrams: integer
    }

AreaCollectionDTO:

    {
      areaId: string,
      areaName: string,
      cityOrDistrict: string,
      collectionCount: integer,
      completedRequestCount: integer,
      totalWeightGrams: integer
    }

RecyclingCenterPerformanceDTO:

    {
      centerId: string,
      centerName: string,
      recyclableWeightGrams: integer,
      processedItemCount: integer,
      distinctRequestCount: integer
    }

### 20.4 DASH-CUS-01: Customer Dashboard

    GET /api/v1/customer/dashboard

Response data:

    {
      summary: {
        totalRequests: integer,
        pendingRequests: integer,
        scheduledPickups: integer,
        completedCollections: integer,
        totalCollectedWeightGrams: integer,
        totalAmountPaidMinor: integer,
        currency: "BDT"
      },
      recentRequests: RequestSummaryDTO[],
      statusDistribution: StatusCountDTO[]
    }

Return the five most recent owned requests.

All statistics must use the authenticated customer's
own records.

### 20.5 DASH-OPR-01: Operator Dashboard

    GET /api/v1/operator/dashboard

OperatorDashboardSummaryDTO:

    {
      totalAssignedRequests: integer,
      newAssignedRequests: integer,
      scheduledPickups: integer,
      collectedRequests: integer,
      completedRequests: integer,
      totalCollectedWeightGrams: integer
    }

Response data:

    {
      summary: OperatorDashboardSummaryDTO,
      monthlyCollections: MonthlyCollectionDTO[],
      wasteCategoryDistribution: CategoryWeightDTO[],
      statusDistribution: StatusCountDTO[],
      recentRequests: RequestSummaryDTO[]
    }

collectedRequests counts collected but not completed
requests under BUSINESS_RULES.md.

Scope all statistics to currently assigned records.

Return the five most recent assigned requests.

### 20.6 DASH-ADM-01: Admin Dashboard

    GET /api/v1/admin/dashboard

Response data:

    {
      summary: {
        totalCustomers: integer,
        totalOperators: integer,
        totalRequests: integer,
        pendingRequests: integer,
        scheduledPickups: integer,
        completedRequests: integer,
        totalCollectedWeightGrams: integer,
        totalRecycledWeightGrams: integer,
        totalRevenueMinor: integer,
        currency: "BDT"
      },
      monthlyRequests: MonthlyRequestDTO[],
      monthlyRevenue: MonthlyRevenueDTO[],
      wasteCategoryDistribution: CategoryWeightDTO[],
      recyclingDistribution: RecyclingDistributionDTO,
      statusDistribution: StatusCountDTO[]
    }

totalRecycledWeightGrams follows the operational processed
recyclable weight definition in BUSINESS_RULES.md.

The UI must not imply independently verified physical
recycling output when that confirmation is unavailable.

Revenue must come from canonical verified payments.

### 20.7 DASH-ADM-02: Advanced Analytics

    GET /api/v1/admin/analytics

Response data:

    {
      wasteCategoryDistribution: CategoryWeightDTO[],
      recyclingDistribution: RecyclingDistributionDTO,
      monthlyCollections: MonthlyCollectionDTO[],
      monthlyRevenue: MonthlyRevenueDTO[],
      areaWiseCollections: AreaCollectionDTO[],
      recyclingCenterPerformance: RecyclingCenterPerformanceDTO[],
      statusDistribution: StatusCountDTO[],
      unassignedCenterProcessing: {
        recyclableWeightGrams: integer,
        processedItemCount: integer,
        distinctRequestCount: integer
      }
    }

Supports all seven required advanced MongoDB
aggregation metrics.

No invented center may be created for processing
without a center reference.

### 20.8 Analytics Rules

All analytics must use actual database records.

Follow the reporting definitions in BUSINESS_RULES.md.

Requirements:

- Use actual collected weights.
- Use validated processed recycling quantities.
- Count verified successful payment revenue only.
- Prevent duplicate counting after array unwinding.
- Apply role and ownership restrictions.
- Use stable category, area, and center references.
- Return zero or empty results when no data exists.
- Use Asia/Dhaka monthly reporting boundaries.

Zero-fill required monthly chart periods.

Return counts for all nine request statuses where
statusDistribution is provided.

---

## 21. Notification APIs

All endpoints require a valid eligible authenticated account.

Every operation must be scoped to the recipient user ID.

### 21.1 Endpoint Summary

| Method | Endpoint | Response |
|---|---|---|
| GET | /notifications | Paginated NotificationDTO |
| GET | /notifications/unread-count | Unread count |
| PATCH | /notifications/:id/read | NotificationDTO |
| PATCH | /notifications/read-all | Updated count |

### 21.2 NOT-API-01: List Notifications

    GET /api/v1/notifications

Query parameters:

- page
- limit
- isRead

Sort by createdAt descending.

### 21.3 NOT-API-02: Unread Count

    GET /api/v1/notifications/unread-count

Response data:

    {
      "unreadCount": 3
    }

The example count is illustrative.

### 21.4 NOT-API-03: Mark Notification as Read

    PATCH /api/v1/notifications/:id/read

Request body:

    {}

Set isRead to true.

Set readAt when first marked as read.

Repeated operations must remain idempotent.

Response: Updated NotificationDTO.

### 21.5 NOT-API-04: Mark All as Read

    PATCH /api/v1/notifications/read-all

Request body:

    {}

Response data:

    {
      updatedCount: integer
    }

Only update notifications belonging to the current user.

### 21.6 Notification Creation

Do not expose a general public notification creation API.

Notifications are created by trusted business services.

---

## 22. Image Upload APIs

### 22.1 Endpoint Summary

| Method | Endpoint | Access |
|---|---|---|
| POST | /uploads/images | Authenticated, purpose-restricted |
| DELETE | /uploads/images/:id | Authorized unused asset only |

### 22.2 IMG-API-01: Upload Image

    POST /api/v1/uploads/images

Content type:

    multipart/form-data

Fields:

| Field | Type | Required |
|---|---|---|
| file | Binary image | Yes |
| purpose | Image purpose enum | Yes |
| requestId | String | Required for collection proof |
| targetUserId | String | Conditional for admin-managed operator image |

Supported initial image formats:

- JPEG
- PNG
- WebP

Proposed maximum size:

    5 MB per image

Upload one image per request.

The browser should generate the multipart boundary.

Do not manually set an incomplete multipart Content-Type
header when using FormData.

### 22.3 Upload Purpose Authorization

| Purpose | Allowed Actor |
|---|---|
| CATEGORY_IMAGE | Admin |
| PROFILE_IMAGE | Owner or authorized operator-management admin |
| WASTE_IMAGE | Customer |
| COLLECTION_PROOF | Assigned operator |

Collection proof upload requires an eligible assigned
collection request.

Customer waste images may be uploaded before the
collection request exists.

The resulting staged asset is owned by the customer
and must be validated when attached during creation.

### 22.4 Upload Response

Response:

    HTTP 201

    data: UploadAssetDTO

Illustrative response data:

    {
      "id": "<upload-asset-id>",
      "purpose": "CATEGORY_IMAGE",
      "image": {
        "id": "<upload-asset-id>",
        "url": "<authorized-image-url>"
      },
      "format": "webp",
      "bytes": 120000,
      "width": 1200,
      "height": 800,
      "createdAt": "2026-12-17T10:30:00.000Z"
    }

Use the returned asset ID in category, profile, request,
or collection mutation payloads.

Do not accept arbitrary Cloudinary URLs as trusted
uploaded asset references.

### 22.5 IMG-API-02: Remove Unused Upload

    DELETE /api/v1/uploads/images/:id

Requirements:

- Authorized asset ownership or management permission.
- Asset is not protected by historical references.
- Asset remains eligible for coordinated cleanup.

Response data:

    {
      id: string,
      cleanupPending: boolean
    }

Deletion and external Cloudinary cleanup must be
coordinated according to DATABASE.md.

Do not delete protected collection proof or waste images.

### 22.6 Private Image Access

Generate private image access URLs only after validating
the requesting user's resource permission.

Authorized detail responses may include short-lived
delivery URLs.

Do not persist temporary signed URLs as permanent
database references.

---

## 23. AI Assistant API

### 23.1 Endpoint

    POST /api/v1/ai/chat

Access: Authenticated active customer.

Use Gemini API through the Express backend.

### 23.2 Request Body

    {
      "messages": [
        {
          "role": "user",
          "content": "How can I recycle plastic bottles?"
        },
        {
          "role": "assistant",
          "content": "Separate them from other household waste."
        },
        {
          "role": "user",
          "content": "Which category should I select?"
        }
      ]
    }

Supported conversation message roles:

    user
    assistant

These are chat message classifications, not application
user roles.

The client cannot submit system instructions.

### 23.3 Input Validation

Proposed limits:

- Maximum 20 conversation messages per request.
- Maximum 2000 characters per message.
- Maximum 12000 characters across the conversation.
- Last message must be from the user.
- Empty messages are prohibited.

Apply backend rate limiting.

Previous conversation messages supplied by the client
are untrusted conversational context.

They must not authorize privileged operations or
override server-controlled instructions.

### 23.4 Backend Processing

The backend must:

- Validate conversation input.
- Apply server-controlled system instructions.
- Retrieve active category information where needed.
- Send bounded conversation context to the AI service.
- Handle external API errors.
- Return a normalized assistant response.

### 23.5 Successful Response

Response data:

    {
      "message": {
        "role": "assistant",
        "content": "If Plastic Waste is listed as an active category, select it for accepted plastic bottles."
      }
    }

The example is illustrative.

Actual platform-specific answers must reflect active
category information.

### 23.6 AI Restrictions

The AI must not fabricate:

- Collection requests.
- Payment transactions.
- Customer information.
- Operator assignments.
- Platform statistics.

Do not provide the AI assistant with unnecessary private
business records.

The assistant cannot execute administrative or
financial operations.

### 23.7 AI Errors

Possible errors:

    HTTP 422
    code: VALIDATION_ERROR

    HTTP 429
    code: RATE_LIMIT_EXCEEDED

    HTTP 503
    code: AI_SERVICE_UNAVAILABLE

The frontend must display appropriate messages and
allow safe retries.

### 23.8 Conversation Storage

Persistent chat history is not required.

The initial frontend may maintain conversation history
in local component state.

A streaming response is not required for the initial
implementation.

---

## 24. Idempotency and Concurrency Contract

### 24.1 Idempotency Header

For operations explicitly requiring idempotency:

    Idempotency-Key: <unique-key>

Required for:

- Collection request creation.
- Payment initiation.

Use a client-generated UUID or another approved unique
bounded string.

Proposed maximum length:

    128 characters

### 24.2 Request Creation

Scope submission keys to the authenticated customer.

Same key and same canonical payload:

- Return the already created authorized request.
- Do not create a duplicate.

Same key and different canonical payload:

    HTTP 409
    code: IDEMPOTENCY_CONFLICT

Check existing successful submissions before attempting
to create a new request from a replay.

A corrected submission after PRICE_CHANGED may use a new
key after customer confirmation.

### 24.3 Payment Initiation

A repeated initiation with the same logical key must
resolve the existing payment operation.

Persist the initiation key on the payment attempt or in
an equivalent durable operation record.

Do not rely solely on browser state or temporary
in-memory deduplication.

Different initiation keys do not authorize simultaneous
payable sessions for one collection request.

Request-level payment reservation remains mandatory.

### 24.4 Workflow Version

RequestDetailDTO exposes the current version.

Sensitive workflow mutations may include:

    If-Match: "<expected-version>"

Use the approved version contract for operations
that depend on a previously retrieved resource state.

When a supplied version is stale:

    HTTP 409
    code: RESOURCE_VERSION_CONFLICT

The frontend must refresh the resource before retrying.

### 24.5 Conditional Database Operations

The backend must independently enforce:

- Current ownership.
- Current assignment.
- Current request status.
- Collection start state.
- Payment eligibility.
- Account restrictions.

A client version check alone is not sufficient.

### 24.6 Repeated Workflow Actions

Repeated completed actions must not create duplicate
notifications or history events.

An equivalent safe replay may return the current
resource state.

A conflicting operation must return an appropriate
conflict response.

---

## 25. Application Error Codes

### 25.1 Authentication and Authorization

| Code | HTTP Status |
|---|---|
| AUTHENTICATION_REQUIRED | 401 |
| INVALID_TOKEN | 401 |
| TOKEN_EXPIRED | 401 |
| ACCESS_DENIED | 403 |
| ACCOUNT_INACTIVE | 403 |
| PASSWORD_CHANGE_REQUIRED | 403 |
| PROFILE_INCOMPLETE | 403 |

### 25.2 Validation and Resource Errors

| Code | HTTP Status |
|---|---|
| BAD_REQUEST | 400 |
| VALIDATION_ERROR | 422 |
| INVALID_IDENTIFIER | 422 |
| RESOURCE_NOT_FOUND | 404 |
| RESOURCE_CONFLICT | 409 |
| RESOURCE_REFERENCED | 409 |
| DUPLICATE_RESOURCE | 409 |
| RESOURCE_VERSION_CONFLICT | 409 |
| IDEMPOTENCY_CONFLICT | 409 |
| CATEGORY_INACTIVE | 409 |
| AREA_INACTIVE | 409 |
| OPERATOR_INACTIVE | 409 |
| OPERATOR_HAS_ACTIVE_REQUESTS | 409 |
| PRICE_CHANGED | 409 |

### 25.3 Collection Workflow Errors

| Code | HTTP Status |
|---|---|
| INVALID_STATUS_TRANSITION | 409 |
| COLLECTION_ALREADY_STARTED | 409 |
| COLLECTION_NOT_STARTED | 409 |
| REQUEST_NOT_CANCELLABLE | 409 |
| REQUEST_NOT_REASSIGNABLE | 409 |
| SCHEDULE_CONFIRMATION_REQUIRED | 409 |

### 25.4 Payment Errors

| Code | HTTP Status |
|---|---|
| PAYMENT_ALREADY_PAID | 409 |
| PAYMENT_ATTEMPT_PENDING | 409 |
| PAYMENT_NOT_VERIFIED | 409 |
| PAYMENT_AMOUNT_MISMATCH | 409 |
| PAYMENT_AMOUNT_UNSUPPORTED | 409 |
| PAYMENT_GATEWAY_UNAVAILABLE | 503 |

### 25.5 Recycling Errors

| Code | HTTP Status |
|---|---|
| INVALID_RECYCLING_WEIGHT | 422 |
| RECYCLING_CENTER_INACTIVE | 409 |
| PROCESSING_INCOMPLETE | 409 |

### 25.6 Upload and Service Errors

| Code | HTTP Status |
|---|---|
| FILE_TOO_LARGE | 413 |
| UNSUPPORTED_FILE_TYPE | 415 |
| INVALID_UPLOAD_ASSET | 422 |
| RATE_LIMIT_EXCEEDED | 429 |
| AI_SERVICE_UNAVAILABLE | 503 |
| EXTERNAL_SERVICE_ERROR | 503 |
| SERVICE_UNAVAILABLE | 503 |
| INTERNAL_SERVER_ERROR | 500 |

### 25.7 Ownership Concealment

Return RESOURCE_NOT_FOUND with HTTP 404 for private
records outside the caller's ownership scope.

Do not reveal whether an unauthorized private record
exists.

---

## 26. Frontend API Client Contract

### 26.1 Centralized Client

Proposed file:

    src/lib/api-client.ts

Responsibilities:

- Read the configured application API base URL.
- Attach application bearer JWTs.
- Serialize JSON requests.
- Support multipart uploads.
- Parse successful responses.
- Normalize application errors.
- Handle request cancellation and timeouts.
- Handle eligible token refresh.
- Avoid duplicate unsafe mutation retries.

### 26.2 Authentication Client

Proposed file:

    src/lib/auth-client.ts

Responsibilities:

- Better Auth client configuration.
- Registration.
- Login.
- Google authentication.
- Session retrieval.
- JWT retrieval.
- Logout.
- Approved password change operations.

Do not combine native Better Auth response assumptions
with custom application API response assumptions.

### 26.3 Token Expiration

When a protected API returns 401:

- Attempt an approved token refresh if a valid session exists.
- Avoid repeated refresh loops.
- Request login when the session is invalid.
- Clear private state when authentication is lost.

Do not automatically replay unsafe mutations unless their
idempotency and retry behavior is known to be safe.

### 26.4 Error Handling

Frontend behavior:

| Status | Expected Behavior |
|---|---|
| 401 | Refresh authentication or redirect to Login |
| 403 | Show Access Denied or required account action |
| 404 | Show a safe not-found message |
| 409 | Explain conflict and refresh relevant data |
| 422 | Display field-specific validation errors |
| 429 | Explain rate limiting and respect retry delay |
| 503 | Display service unavailable feedback |
| 500 | Display a user-friendly unexpected error |

### 26.5 TanStack Query

Use TanStack Query for application server state.

Proposed query keys:

    ["categories", filters]

    ["customer", "requests", filters]

    ["customer", "request", requestId]

    ["operator", "requests", filters]

    ["admin", "requests", filters]

    ["customer", "payments", filters]

    ["notifications", filters]

    ["dashboard", role, reportingFilters]

Private query keys must additionally include or be
isolated by authenticated user identity.

Never reuse another user's private query cache.

### 26.6 Cache Invalidation

After successful mutations, invalidate related queries.

Examples:

Category creation:

- Admin categories.
- Public categories.
- Relevant homepage and service data.

Request creation:

- Customer requests.
- Customer dashboard.
- Relevant administrative data.

Payment settlement:

- Customer request details.
- Customer payment history.
- Customer dashboard.
- Relevant recycling availability.
- Notifications.

Independent browser sessions do not automatically share
query cache invalidations.

Use appropriate refetching and bounded polling where
cross-role updates must become visible.

### 26.7 Frontend Data Conversion

Convert form input to documented API units.

Examples:

    12.5 kg -> 12500 grams

    BDT 15.50 -> 1550 poisha

Display values must be converted back into appropriate
human-readable units.

Use decimal-safe conversion.

Do not send formatted currency strings as authoritative
payment amounts.

---

## 27. Frontend Page to API Mapping

| Frontend Route | Primary Application APIs |
|---|---|
| / | GET /categories, GET /analytics/public |
| /services | GET /categories |
| /waste-categories | GET /categories, GET /categories/:id |
| /dashboard | GET /customer/dashboard |
| /dashboard/request-pickup | GET /categories, GET /areas, GET /config/pickup-options, POST /customer/requests/quote, POST /customer/requests |
| /dashboard/requests | GET /customer/requests |
| /dashboard/requests/[id] | GET /customer/requests/:id, PATCH cancellation, POST /payments/initiate |
| /dashboard/payments | GET /customer/payments, GET /customer/payments/:id |
| /dashboard/profile | GET /profile, PATCH /profile |
| /operator/dashboard | GET /operator/dashboard |
| /operator/requests | GET /operator/requests |
| /operator/requests/[id] | GET request details, PATCH schedule, PATCH start-collection, PATCH collect |
| /operator/recycling | GET /operator/recycling, PATCH recycling, PATCH complete |
| /operator/profile | GET /profile, PATCH /profile |
| /admin/dashboard | GET /admin/dashboard, GET /admin/analytics |
| /admin/categories | Category management endpoints |
| /admin/operators | Operator management endpoints |
| /admin/areas | Service area management endpoints |
| /admin/requests | Administrative collection request endpoints |
| /admin/recycling-centers | Recycling center management endpoints |
| /admin/profile | GET /profile, PATCH /profile |
| /payment/success | GET /customer/payments/:id, GET request payment-status |
| /payment/failed | GET /customer/payments/:id, GET request payment-status |
| /payment/cancelled | GET /customer/payments/:id, GET request payment-status |
| /payment/pending | GET /customer/payments/:id, GET request payment-status |

Shared dashboard features:

- GET /notifications
- GET /notifications/unread-count
- PATCH notification read operations
- POST /uploads/images

Customer chatbot:

- POST /ai/chat

Admin payment monitoring may initially be presented
within administrative request details.

A dedicated /admin/payments frontend page is optional.

All application endpoints in this table use /api/v1.

---

## 28. End-to-End API Workflow

### 28.1 Customer Creates Request

    GET /api/v1/categories

    GET /api/v1/areas

    GET /api/v1/config/pickup-options

    POST /api/v1/customer/requests/quote

    POST /api/v1/customer/requests

Result:

    REQUESTED / UNPAID

### 28.2 Admin Approves and Assigns

    GET /api/v1/admin/requests

    GET /api/v1/admin/operators?isActive=true

    PATCH /api/v1/admin/requests/:id/approve

Result:

    APPROVED / UNPAID

### 28.3 Operator Schedules Pickup

    GET /api/v1/operator/requests

    PATCH /api/v1/operator/requests/:id/schedule

Result:

    SCHEDULED / UNPAID

### 28.4 Operator Collects Waste

    PATCH /api/v1/operator/requests/:id/start-collection

    PATCH /api/v1/operator/requests/:id/collect

Logical intermediate state:

    COLLECTED / UNPAID

Normal final response:

    AWAITING_PAYMENT / UNPAID

### 28.5 Customer Pays

    POST /api/v1/payments/initiate

Result:

    AWAITING_PAYMENT / PENDING

Gateway callback or IPN:

    POST /api/v1/payments/callback/success

    or

    POST /api/v1/payments/ipn

After verified accepted settlement:

    PAID / PAID

### 28.6 Operator Records Recycling

    GET /api/v1/operator/recycling

    PATCH /api/v1/operator/requests/:id/recycling/:wasteItemId

Repeat for every selected waste item.

Request state remains:

    PAID / PAID

### 28.7 Operator Completes Request

    PATCH /api/v1/operator/requests/:id/complete

Result:

    COMPLETED / PAID

### 28.8 Customer Reviews Completed Request

    GET /api/v1/customer/requests/:id

Response includes:

- Final collection information.
- Verified payment status.
- Recycling summary.
- Completed request timeline.

---

## 29. API Security Requirements

API-SEC-01:

Every private application endpoint must enforce JWT
authentication and applicable authorization.

API-SEC-02:

Validate all request bodies, parameters, headers,
and query parameters.

API-SEC-03:

Do not trust client-provided identities, roles,
authoritative prices, or statuses.

API-SEC-04:

Do not expose unrestricted MongoDB filters or
aggregation pipelines.

API-SEC-05:

Apply explicit CORS and trusted-origin configuration.

API-SEC-06:

Protect cookie-based authentication operations using
appropriate origin and CSRF protections.

API-SEC-07:

Rate limit authentication, payment initiation, AI,
upload, and sensitive administrative operations.

API-SEC-08:

Use HTTPS in production.

API-SEC-09:

Do not expose backend credentials or sensitive
third-party integration metadata.

API-SEC-10:

Gateway callbacks must use provider verification,
not customer JWT authorization.

API-SEC-11:

Use explicit response projections.

API-SEC-12:

Do not return cached private responses to other users.

API-SEC-13:

Validate redirect destinations against approved
application and gateway origins.

API-SEC-14:

Do not expose an unrestricted endpoint for setting
request, payment, or processing statuses.

Detailed security implementation belongs in SECURITY.md.

---

## 30. API Documentation and Versioning

### 30.1 Canonical Contract

The backend repository owns the canonical API contract:

    smart-waste-server/docs/API_CONTRACTS.md

The frontend repository maintains a synchronized copy:

    smart-waste-client/docs/API_CONTRACTS.md

### 30.2 Contract Changes

When an API contract changes:

1. Review the requirements and business rules.
2. Update the canonical API document.
3. Update affected database or security documentation.
4. Update backend validation and implementation.
5. Synchronize the frontend API document.
6. Update frontend types and API functions.
7. Update automated tests.
8. Commit verified changes.

### 30.3 Breaking Changes

Avoid silently changing:

- Endpoint paths.
- Required request fields.
- Response field names.
- Field types.
- Authorization rules.
- Status values.
- Error contracts.

A significant incompatible change must use an
explicitly coordinated migration or API version.

### 30.4 OpenAPI Specification

An OpenAPI specification may be introduced after
the initial API implementation is verified.

Proposed future file:

    docs/openapi.yaml

Generated frontend API types may be used later.

A shared runtime package is not required.

Do not claim that this Markdown specification is
already a machine-readable OpenAPI document.

---

## 31. API Acceptance Tests

| ID | Scenario | Expected Result |
|---|---|---|
| API-T01 | GET /health with ready dependencies | 200 |
| API-T02 | GET public categories | Active categories only |
| API-T03 | GET inactive public category | 404 |
| API-T04 | Private API without JWT | 401 |
| API-T05 | Customer calls Admin endpoint | 403 |
| API-T06 | Customer retrieves another customer's request | 404 |
| API-T07 | Operator retrieves an unassigned request | 404 |
| API-T08 | Invalid pagination input | 422 |
| API-T09 | Invalid sorting field | 422 |
| API-T10 | Create valid category | 201 |
| API-T11 | Create duplicate category | 409 |
| API-T12 | Delete referenced category | 409 |
| API-T13 | Public signup requests admin role | Privilege escalation prevented |
| API-T14 | Admin creates valid operator | 201 |
| API-T15 | Public user calls operator creation API | Denied |
| API-T16 | Update own profile role | Denied |
| API-T17 | Request quote uses database prices | Correct quote |
| API-T18 | Request contains inactive category | 409 |
| API-T19 | Request contains duplicate category | 422 |
| API-T20 | Request uses outdated price version | 409 PRICE_CHANGED |
| API-T21 | Create valid request | 201 REQUESTED |
| API-T22 | Replay successful request idempotency key | Existing request returned |
| API-T23 | Reuse key with different payload | 409 |
| API-T24 | Admin approves valid request | APPROVED |
| API-T25 | Admin assigns inactive operator | 409 |
| API-T26 | Operator confirms pickup schedule | SCHEDULED |
| API-T27 | Operator starts collection | Start timestamp saved |
| API-T28 | Customer cancels after collection starts | 409 |
| API-T29 | Admin reassigns after collection starts | 409 |
| API-T30 | Operator submits actual weights | Final fee calculated |
| API-T31 | Operator submits arbitrary final fee | Rejected |
| API-T32 | Customer initiates eligible payment | Gateway session returned |
| API-T33 | Customer submits manipulated payment amount | Rejected |
| API-T34 | Concurrent payment initiation | One eligible payable attempt |
| API-T35 | Gateway callback without customer JWT | Gateway verification performed |
| API-T36 | Forged success callback | No accepted payment |
| API-T37 | Verified amount mismatch | Payment not accepted |
| API-T38 | Verified payment callback repeated | One canonical settlement |
| API-T39 | Failed payment | Request remains AWAITING_PAYMENT |
| API-T40 | Cancelled payment | Request remains AWAITING_PAYMENT |
| API-T41 | Unsupported final fee | 409; no fabricated settlement |
| API-T42 | Fake frontend success URL | No payment state change |
| API-T43 | Operator records recycling before payment | 409 |
| API-T44 | Invalid recycling weight equality | 422 |
| API-T45 | Complete request with pending items | 409 |
| API-T46 | Complete fully processed paid request | COMPLETED |
| API-T47 | Customer dashboard | Own statistics only |
| API-T48 | Operator dashboard | Assigned statistics only |
| API-T49 | Admin analytics | Actual database aggregates |
| API-T50 | Empty database analytics | Zero or empty values |
| API-T51 | Retrieve another user's notification | Access denied |
| API-T52 | Mark own notification as read twice | Idempotent result |
| API-T53 | Upload unsupported image type | 415 |
| API-T54 | Upload oversized image | 413 |
| API-T55 | Attach another user's uploaded asset | Denied |
| API-T56 | Guest calls customer chatbot | 401 |
| API-T57 | Submit excessive AI conversation history | 422 |
| API-T58 | AI provider unavailable | 503 |
| API-T59 | Sensitive response field exposed | Test fails |
| API-T60 | Stale supplied resource version | 409 |

Detailed automated and manual test implementation
belongs in TEST_CASES.md.

---

## 32. API Design Decisions

| ID | Decision | Status |
|---|---|---|
| API-01 | REST communication | Selected |
| API-02 | Independent client and server | Required |
| API-03 | Application prefix /api/v1 | Proposed |
| API-04 | Better Auth prefix /api/auth | Selected |
| API-05 | JWT bearer authentication | Required |
| API-06 | Standard application response envelope | Proposed |
| API-07 | Role-specific collection request APIs | Proposed |
| API-08 | Shared profile endpoints | Proposed |
| API-09 | Action-based workflow endpoints | Selected |
| API-10 | Explicit response DTOs | Selected |
| API-11 | Serialize application IDs as strings | Proposed |
| API-12 | Integer minor-unit monetary fields | Proposed |
| API-13 | Integer gram weight fields | Proposed |
| API-14 | Server-side pagination | Selected |
| API-15 | Ownership-hidden resources return 404 | Proposed |
| API-16 | Backend request quote endpoint | Proposed |
| API-17 | Expected price version confirmation | Proposed |
| API-18 | Request creation idempotency key | Proposed |
| API-19 | Payment initiation idempotency key | Proposed |
| API-20 | Separate gateway callback endpoints | Selected |
| API-21 | Pending payment result page | Proposed |
| API-22 | Combined dashboard response | Proposed |
| API-23 | Multipart image upload | Proposed |
| API-24 | Customer-only AI endpoint | Proposed |
| API-25 | No persistent chatbot history initially | Proposed |
| API-26 | No generic request status mutation | Selected |
| API-27 | No permanent request deletion API | Proposed |
| API-28 | Server-calculated action capabilities | Proposed |
| API-29 | Administrative payment reconciliation | Proposed |
| API-30 | Optional future OpenAPI specification | Proposed |

Review and record approved decisions in DECISIONS.md.

---

## 33. Required Cross-Document Alignment

The following proposed contract additions require
corresponding design alignment before implementation.

### 33.1 Payment Idempotency Persistence

DATABASE.md defines request submission idempotency and
payment attempt reservation.

The payment initiation contract additionally requires a
durable initiation key.

Proposed database addition:

    payments.initiationKey: String

With uniqueness scoped to:

    customerId + initiationKey

Store a canonical initiation payload hash or otherwise
reliably compare the intended request identity.

The same key must not be reused for a different
collection request.

This addition must be recorded in DATABASE.md or
approved through DECISIONS.md before implementing
the payment module.

### 33.2 Shared Profile Endpoints

Use:

    GET /api/v1/profile

    PATCH /api/v1/profile

These replace the earlier proposed duplicated customer
profile API path.

Role-specific frontend profile pages remain unchanged.

### 33.3 Pending Payment Result

Add the proposed frontend route:

    /payment/pending

This supports unresolved or delayed payment verification
without falsely displaying payment success or failure.

### 33.4 Server-Controlled Capabilities

RequestCapabilitiesDTO is a calculated response field.

It does not require a persistent database field.

### 33.5 Operator Management Scope

Operator list and detail responses use Better Auth
identity information and approved business statistics.

No separate credential model is introduced.

### 33.6 Contract Status

This document remains a proposed contract until reviewed.

Do not silently change mandatory requirements to satisfy
a proposed API convenience.

---

## 34. Remaining Open Decisions

The following require further planning or implementation
verification:

1. Exact Better Auth package version and native response
   schemas.
2. JWT lifetime and revocation strategy.
3. Password-change enforcement implementation.
4. Final field validation and operational quantity limits.
5. Final image validation and private delivery mechanism.
6. Gateway amount limits and unsupported-fee resolution.
7. Exact SSLCommerz transaction field mapping.
8. Gateway callback acknowledgement and reconciliation timing.
9. Durable payment initiation key schema.
10. Exact rate limits and retry policies.
11. Production API and authentication origins.
12. Final AI model configuration.
13. OpenAPI generation strategy.
14. Emergency operator account recovery policy.
15. Final field-level administrative response projections.

Resolve these items in SECURITY.md, DECISIONS.md, or
the relevant implementation phase.

Do not weaken payment, ownership, or security requirements
to resolve implementation uncertainty.

---

## 35. Official Technical References

Better Auth:

- https://better-auth.com/docs
- https://better-auth.com/docs/basic-usage
- https://better-auth.com/docs/integrations/express
- https://better-auth.com/docs/plugins/jwt

Express:

- https://expressjs.com/

MongoDB and Mongoose:

- https://www.mongodb.com/docs/
- https://mongoosejs.com/docs/

SSLCommerz:

- https://developer.sslcommerz.com/doc/v4/

Gemini:

- https://ai.google.dev/gemini-api/docs

Cloudinary:

- https://cloudinary.com/documentation

TanStack Query:

- https://tanstack.com/query/latest

Verify installed package versions and provider integration
details before implementation.

---

## 36. API Contract Acceptance Criteria

The API contract is ready for implementation when:

- Application base URLs and API versioning are defined.
- Native authentication boundaries are defined.
- Public API endpoints are specified.
- Customer request APIs are specified.
- Administrative management APIs are specified.
- Operator collection APIs are specified.
- Payment initiation and callback APIs are specified.
- Recycling APIs are specified.
- Dashboard analytics APIs are specified.
- Notification APIs are specified.
- Image upload APIs are specified.
- AI assistant API is specified.
- Shared request and response structures are defined.
- Role and ownership restrictions are defined.
- Error responses are consistent.
- Pagination and filtering conventions are defined.
- Payment idempotency requirements are documented.
- Cross-document alignment requirements are identified.
- Critical API acceptance tests are documented.

This document specifies the intended API behavior.

No Express route, controller, service, frontend API
function, gateway integration, or automated API test
is claimed to have been implemented or executed.

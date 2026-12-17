
# Smart Waste Collection & Recycling Platform

## Database Design and Data Modeling Specification

- Version: 0.1
- Status: Proposed Database Design
- Requirements Reference: docs/REQUIREMENTS.md
- Architecture Reference: docs/ARCHITECTURE.md
- Business Rules Reference: docs/BUSINESS_RULES.md
- Authorization Reference: docs/USER_PERMISSIONS.md
- Database: MongoDB
- ODM: Mongoose
- Authentication: Better Auth MongoDB Adapter
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo

---

## 1. Purpose

This document defines the database architecture, collections,
document structures, data types, relationships, indexes,
validation rules, transaction boundaries, and historical
data preservation strategy.

It serves as the blueprint for implementing Mongoose models,
database queries, business services, and aggregation pipelines.

All developers and AI coding assistants must follow this
document together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md

Mandatory assignment requirements and approved business rules
take precedence over proposed database implementation decisions.

This document defines the intended database design.

It does not claim that any database model has already been
implemented or tested.

---

## 2. Database Architecture

### 2.1 Database Ownership

The Express backend is the only application responsible for
direct database access.

The Next.js frontend communicates with the backend through
documented REST APIs.

The frontend must not:

- Connect directly to MongoDB.
- Import Mongoose models.
- Receive database credentials.
- Execute unrestricted database queries.
- Import backend source code across repositories.

### 2.2 Database Hosting

Use MongoDB Atlas as the proposed database hosting service.

Use a transaction-capable MongoDB deployment.

Database transactions must be supported in environments
where payment settlement and other multi-document
operations are tested.

### 2.3 Environment Isolation

Proposed database names:

| Environment | Database Name |
|---|---|
| Development | smart_waste_dev |
| Testing | smart_waste_test |
| Production | smart_waste_prod |

Requirements:

- Separate development and production data.
- Isolate automated test data.
- Never run destructive test operations on production.
- Use environment-specific credentials where practical.
- Restrict production database access.

### 2.4 Database Connection Strategy

The Express backend initializes database access during
application startup.

Better Auth uses its MongoDB adapter.

Mongoose manages application-specific data models.

Both must target the intended environment database.

Reuse database connections and connection pools.

Do not create a new database connection per request.

A shared compatible MongoDB client may be considered,
but the exact integration must be verified against the
installed Better Auth, MongoDB driver, and Mongoose versions.

If separate clients are used, do not assume that MongoDB
sessions can be shared across those clients.

Normal application traffic must not be accepted before
required database connections are ready.

---

## 3. Data Modeling Principles

DB-GEN-01: Single Source of Truth

Authoritative business information must be stored in the
appropriate database document.

Avoid storing redundant values unless they are required for:

- Historical snapshots.
- Financial calculations.
- Query efficiency.
- Transaction coordination.
- Consistent reporting.

DB-GEN-02: Historical Integrity

Current category prices and master data changes must not
modify historical collection information.

DB-GEN-03: Embedding

Embed information that belongs to a single collection
request and shares its lifecycle.

Examples:

- Selected waste items.
- Estimated and actual quantities.
- Category price snapshots.
- Pickup information.
- Confirmed schedule.
- Recycling information.
- Request history.

DB-GEN-04: Referencing

Use document references for independently managed entities.

Examples:

- Users.
- Waste categories.
- Service areas.
- Payment attempts.
- Recycling centers.
- Notifications.
- Uploaded image assets.

DB-GEN-05: Backend Validation

Mongoose validation must be combined with:

- Zod input validation.
- Service-level business validation.
- Authorization checks.
- Database indexes.
- Conditional updates.
- Transactions where appropriate.

DB-GEN-06: No Hardcoded Application Data

Dashboard statistics, waste categories, service areas,
operators, and payment records must come from actual
database records.

---

## 4. Collection Inventory

### 4.1 Authentication Collections

The following are logical Better Auth entities.

| Entity | Owner | Responsibility |
|---|---|---|
| user | Better Auth | User identity and profile |
| account | Better Auth | Authentication provider accounts |
| session | Better Auth | Login sessions |
| verification | Better Auth | Authentication verification records |
| jwks | Better Auth JWT Plugin | JWT signing key records |

Exact physical collection names, field names, indexes,
and ID storage types must follow the installed Better Auth
version and approved adapter configuration.

Additional plugin-specific records may be required.

Do not create duplicate authentication collections using
independent Mongoose credential models.

### 4.2 Primary Application Collections

| Collection | Mongoose Model |
|---|---|
| wasteCategories | WasteCategory |
| serviceAreas | ServiceArea |
| collectionRequests | CollectionRequest |
| payments | Payment |
| recyclingCenters | RecyclingCenter |
| notifications | Notification |

### 4.3 Supporting Collections

| Collection | Mongoose Model | Purpose |
|---|---|---|
| counters | Counter | Atomic request number sequences |
| uploadAssets | UploadAsset | Image metadata and ownership |
| auditEvents | AuditEvent | Important administrative and integration events |
| operatorGuards | OperatorGuard | Operator lifecycle coordination |

These supporting collections are proposed internal
implementation details.

They do not introduce additional user roles or mandatory
user-facing modules.

### 4.4 Embedded Documents

The following do not require independent collections:

- Customer snapshots.
- Operator snapshots.
- Service area snapshots.
- Waste items.
- Category price snapshots.
- Pickup information.
- Confirmed schedules.
- Collection information.
- Fee information.
- Recycling records.
- Request status history.

Embed them inside collectionRequests.

---

## 5. Common Schema Conventions

### 5.1 Application Document IDs

Use MongoDB ObjectId for application collection identifiers.

Examples:

- Waste category ID.
- Service area ID.
- Collection request ID.
- Payment ID.
- Recycling center ID.
- Notification ID.
- Upload asset ID.
- Audit event ID.

Serialize ObjectId values as strings in REST API responses.

### 5.2 Authentication User IDs

Use the canonical user identifier exposed by Better Auth.

Store user references in application models as String.

Examples:

- customerId
- operatorId
- userId
- createdBy
- updatedBy
- actorId
- processedBy
- recipient userId

Treat these identifiers as opaque strings.

Do not assume that every Better Auth user ID is a
MongoDB ObjectId.

Do not use new ObjectId(userId) without a verified mapping.

The authentication adapter may use a different physical
database representation from the logical user ID.

Resolve user identities through supported Better Auth
operations or a verified identity mapping.

Do not blindly use Mongoose populate across authentication
collections.

### 5.3 Field Naming

Use camelCase for document fields.

Examples:

- requestNumber
- customerId
- estimatedWeightGrams
- actualWeightGrams
- savedPricePerKgMinor
- finalFeeMinor
- paymentStatus
- createdAt

Use PascalCase for Mongoose model names.

Use explicitly configured collection names to avoid
unexpected Mongoose collection-name pluralization.

### 5.4 Timestamps

Use Mongoose timestamps for mutable application models.

Common fields:

- createdAt: Date
- updatedAt: Date

Both timestamps are server-controlled.

Use dedicated event timestamps for business operations.

Examples:

- approvedAt
- collectionStartedAt
- recordedAt
- feeCalculatedAt
- verifiedAt
- processedAt
- completedAt

Store timestamps in UTC.

### 5.5 Money

Store money in integer minor currency units.

Currency:

    BDT

Conversion:

    1 BDT = 100 poisha

Examples:

| Display Amount | Stored Integer |
|---|---:|
| BDT 10.00 | 1000 |
| BDT 25.50 | 2550 |
| BDT 165.00 | 16500 |
| BDT 200.00 | 20000 |

Use non-negative safe integers for monetary values.

Do not use unrestricted floating-point financial arithmetic.

### 5.6 Weight

Store weights in integer grams.

Conversion:

    1 kg = 1000 grams

Examples:

| Display Weight | Stored Integer |
|---|---:|
| 1 kg | 1000 |
| 2.5 kg | 2500 |
| 0.125 kg | 125 |

Support up to three decimal places in kilogram input.

Reject unsupported input precision.

### 5.7 Date-Only Values

Use a validated YYYY-MM-DD string for local calendar dates.

Examples:

- Preferred pickup date.
- Confirmed pickup date.
- Recorded collection date.

Interpret these dates using the Asia/Dhaka timezone.

Use UTC Date values for actual timestamps.

Do not accidentally shift a date-only value into another
calendar date through timezone conversion.

### 5.8 Nullable Fields

Use null when a required workflow value has not yet been
established.

Examples:

- operatorId before approval.
- actualWeightGrams before collection.
- finalFeeMinor before fee calculation.
- completedAt before completion.

Zero and null represent different business meanings.

For unique optional external identifiers, omit the field
or use an appropriate partial unique index.

### 5.9 Document Versioning

Use an explicit version integer for collection requests.

Initial version:

    0

Increment it during sensitive mutations.

Use version checks together with ownership and status
conditions where concurrent updates must be prevented.

Do not assume Mongoose automatically increments its internal
version key for every query-based update.

### 5.10 Field Limits

Use bounded strings and arrays.

Proposed initial limits:

| Field | Limit |
|---|---:|
| Name | 120 characters |
| Address | 500 characters |
| Description | 2000 characters |
| Collection notes | 2000 characters |
| Rejection reason | 1000 characters |
| Cancellation reason | 1000 characters |
| Accepted waste examples | 30 entries |
| Single accepted waste example | 100 characters |
| Waste items per request | 30 entries |
| Image size | 5 MB |

These are proposed operational limits, not assignment
requirements.

Exact weight and price upper limits must be finalized before
implementing public request validation.

All limits must remain consistent across schemas, service
validation, and API contracts.

---

## 6. Database Enumerations

### 6.1 User Roles

    customer
    operator
    admin

Guests and backend system actors are not additional user roles.

### 6.2 Request Statuses

    REQUESTED
    APPROVED
    REJECTED
    SCHEDULED
    COLLECTED
    AWAITING_PAYMENT
    PAID
    COMPLETED
    CANCELLED

### 6.3 Payment Statuses

    UNPAID
    PENDING
    PAID
    FAILED

Use these values for application payment states.

Gateway-specific outcomes must remain separate metadata.

### 6.4 Processing Statuses

    PENDING
    PROCESSED

Processing status applies independently to each waste item.

### 6.5 Payment Gateway

    SSLCOMMERZ

Only one gateway will be implemented initially.

### 6.6 History Actor Types

    USER
    SYSTEM

These are audit classifications, not application user roles.

### 6.7 Image Purposes

    CATEGORY_IMAGE
    PROFILE_IMAGE
    WASTE_IMAGE
    COLLECTION_PROOF

Supporting internal classifications must not be confused
with the official request, payment, or processing statuses.

---

## 7. Better Auth Data Design

### 7.1 Authentication Ownership

Better Auth manages:

- Password credentials.
- Authentication accounts.
- Google OAuth accounts.
- User identity.
- Sessions.
- Verification records.
- JWT signing key records.

Do not manually store password hashes in application
business models.

Do not create a second authentication system.

### 7.2 User Entity

Logical user fields:

| Field | Type | Description |
|---|---|---|
| id | String | Canonical Better Auth identity |
| name | String | Full name |
| email | String | Unique email |
| emailVerified | Boolean | Authentication verification state |
| image | String or null | Profile image representation |
| createdAt | Date | Account creation timestamp |
| updatedAt | Date | Last account update |

These are logical authentication fields.

Physical field representations must follow Better Auth's
approved configuration.

### 7.3 Additional Application User Fields

Proposed fields managed within Better Auth user records:

| Field | Type | Default |
|---|---|---|
| role | String enum | customer |
| phoneNumber | String or null | null |
| isActive | Boolean | true |
| mustChangePassword | Boolean | false |
| profileImageAssetId | String or null | null |

Rules:

- role must be server-controlled.
- isActive must be server-controlled.
- mustChangePassword must be server-controlled.
- profileImageAssetId must reference an authorized upload.
- Public registration must only create customer accounts.
- Email/password registration requires phoneNumber.
- Google signup may initially have no phoneNumber.
- An incomplete customer profile blocks request creation.
- Operator creation requires the role operator.
- Temporary operator passwords are handled by Better Auth.

Use supported additional-field configuration and trusted
server-side operations.

Privileged fields must not be writable through native
public authentication or profile endpoints.

If an administrative plugin introduces account status
or role fields, define one authoritative representation
rather than maintaining contradictory status values.

Exact Better Auth configuration belongs in SECURITY.md.

### 7.4 Account Entity

Better Auth account records manage authentication
provider information and credentials.

Examples:

- Credential-based authentication.
- Google OAuth authentication.
- Provider account identifiers.
- Authentication-related sensitive fields.

Do not expose account documents through public business APIs.

Do not duplicate provider tokens in application collections.

### 7.5 Session Entity

Better Auth session records manage:

- Session identity.
- Associated user.
- Session expiration.
- Authentication session information.

Session tokens must not appear in business records.

### 7.6 Authentication Indexes

Create and verify required Better Auth indexes using
the installed version's MongoDB adapter documentation.

Important examples include:

- Unique user email.
- Unique session token.
- Appropriate user relationship indexes.

The exact authentication index setup must follow the
actual adapter schema and enabled plugins.

Application analytics may require indexes on approved
user role and activation fields.

Do not replace or remove authentication indexes blindly.

### 7.7 User Reference Rules

Application documents reference Better Auth users through
their canonical string IDs.

Examples:

    collectionRequest.customerId
    collectionRequest.operatorId
    payment.customerId
    notification.userId

User details required for historical reporting should
be captured in controlled snapshots.

Do not copy authentication credentials into snapshots.

---

## 8. Waste Category Model

### 8.1 Model Information

- Model: WasteCategory
- Collection: wasteCategories
- Requirements: ADM-03, PUB-02, PUB-08, PUB-09
- Business Rules: BR-CAT-01 through BR-CAT-06

### 8.2 Schema Fields

| Field | Type | Required | Default or Rule |
|---|---|---|---|
| _id | ObjectId | Yes | Generated |
| name | String | Yes | Trimmed |
| normalizedName | String | Yes | Server-generated |
| description | String | Yes | Non-empty |
| imageAssetId | ObjectId | Yes | UploadAsset reference |
| acceptedWaste | String[] | Yes | Validated array |
| pricePerKgMinor | Integer or null | Conditional | Required and positive when active |
| currency | String | Yes | BDT |
| priceVersion | Integer | Yes | 1 |
| isActive | Boolean | Yes | true for valid active records |
| everReferenced | Boolean | Yes | false |
| referenceVersion | Integer | Yes | 0 |
| createdBy | String | Yes | Admin user ID |
| updatedBy | String | Yes | Admin user ID |
| createdAt | Date | Yes | Server-generated |
| updatedAt | Date | Yes | Server-generated |

### 8.3 Example Document

    {
      "_id": "<categoryObjectId>",
      "name": "Plastic Waste",
      "normalizedName": "plastic waste",
      "description": "Collection of accepted plastic waste.",
      "imageAssetId": "<uploadObjectId>",
      "acceptedWaste": [
        "Plastic bottles",
        "Plastic containers"
      ],
      "pricePerKgMinor": 1000,
      "currency": "BDT",
      "priceVersion": 1,
      "isActive": true,
      "everReferenced": false,
      "referenceVersion": 0,
      "createdBy": "admin-user-id",
      "updatedBy": "admin-user-id"
    }

This is illustrative JSON.

ObjectId and Date values must use their actual database types.

### 8.4 Validation Rules

- Name is required.
- Description is required.
- Category image is required.
- Accepted waste examples must be valid strings.
- Active category price must be present and greater than zero.
- Price must be an integer number of poisha per kilogram.
- Currency must be BDT.
- Normalized category name must be unique.

Use consistent trimming, Unicode normalization, and
case normalization to generate normalizedName.

An inactive category may have missing pricing information,
but must not become active until pricing is valid.

### 8.5 Price Updates

Increment priceVersion whenever the category price changes.

Existing requests retain:

- Category reference.
- Category name snapshot.
- Saved unit price.
- Saved price version.

Current category price changes must not update existing
collection request documents.

### 8.6 Reference Protection

When a request first references a category, set:

    everReferenced = true

Touch referenceVersion within the coordinated database
operation.

Referenced categories cannot be permanently deleted.

The everReferenced flag must not be reset through normal
application operations.

### 8.7 Indexes

    { normalizedName: 1 } unique

    { isActive: 1, name: 1 }

Additional search indexes may be introduced after
evaluating actual query requirements.

---

## 9. Service Area Model

### 9.1 Model Information

- Model: ServiceArea
- Collection: serviceAreas
- Requirements: ADM-05, CUS-04
- Business Rules: BR-AREA-01 through BR-AREA-04

### 9.2 Schema Fields

| Field | Type | Required | Default or Rule |
|---|---|---|---|
| _id | ObjectId | Yes | Generated |
| areaName | String | Yes | Trimmed |
| normalizedAreaName | String | Yes | Server-generated |
| cityOrDistrict | String | Yes | Trimmed |
| normalizedCity | String | Yes | Server-generated |
| description | String | Yes | Non-empty |
| isActive | Boolean | Yes | true |
| everReferenced | Boolean | Yes | false |
| referenceVersion | Integer | Yes | 0 |
| createdBy | String | Yes | Admin ID |
| updatedBy | String | Yes | Admin ID |
| createdAt | Date | Yes | Server-generated |
| updatedAt | Date | Yes | Server-generated |

### 9.3 Example Document

    {
      "_id": "<areaObjectId>",
      "areaName": "Ishwardi",
      "normalizedAreaName": "ishwardi",
      "cityOrDistrict": "Pabna",
      "normalizedCity": "pabna",
      "description": "Available waste collection area.",
      "isActive": true,
      "everReferenced": false,
      "referenceVersion": 0
    }

### 9.4 Business Rules

- Only active areas may be selected in new requests.
- Preserve area information in existing requests.
- Deactivation must not invalidate historical records.
- Referenced areas cannot be permanently deleted.
- Request creation and area deletion must be coordinated.

### 9.5 Indexes

    {
      normalizedCity: 1,
      normalizedAreaName: 1
    } unique

    { isActive: 1, cityOrDistrict: 1, areaName: 1 }

---

## 10. Recycling Center Model

### 10.1 Model Information

- Model: RecyclingCenter
- Collection: recyclingCenters
- Requirements: OPR-07, ADM-10, CH-03
- Business Rules: BR-RC-01 through BR-RC-03

### 10.2 Schema Fields

| Field | Type | Required | Default or Rule |
|---|---|---|---|
| _id | ObjectId | Yes | Generated |
| name | String | Yes | Trimmed |
| normalizedName | String | Yes | Server-generated |
| address | String | Yes | Non-empty |
| cityOrDistrict | String | Yes | Trimmed |
| normalizedCity | String | Yes | Server-generated |
| phoneNumber | String or null | No | null |
| email | String or null | No | null |
| description | String | No | Empty string |
| isActive | Boolean | Yes | true |
| everReferenced | Boolean | Yes | false |
| referenceVersion | Integer | Yes | 0 |
| createdBy | String | Yes | Admin ID |
| updatedBy | String | Yes | Admin ID |
| createdAt | Date | Yes | Server-generated |
| updatedAt | Date | Yes | Server-generated |

### 10.3 Business Rules

- Only Admin manages center master data.
- Only active centers may be newly selected for processing.
- Center selection is optional.
- Preserve historical center information in recycling records.
- Existing center snapshots remain valid after deactivation.
- Referenced centers cannot be permanently deleted.
- Correcting a record must not remove historical evidence
  of its previous center reference.

### 10.4 Indexes

    {
      normalizedCity: 1,
      normalizedName: 1
    } unique

    { isActive: 1, name: 1 }

---

## 11. Collection Request Model

### 11.1 Model Information

- Model: CollectionRequest
- Collection: collectionRequests
- Central business entity of the application.

Relevant requirements:

- CUS-02 through CUS-09
- OPR-02 through OPR-09
- ADM-06 through ADM-09
- WF-01 through WF-06

### 11.2 Top-Level Schema

| Field | Type | Default or Rule |
|---|---|---|
| _id | ObjectId | Generated |
| requestNumber | String | Unique and immutable |
| submissionKey | String | Customer-scoped idempotency key |
| submissionHash | String | Canonical creation payload hash |
| customerId | String | Required and immutable |
| customerSnapshot | Embedded object | Required |
| operatorId | String or null | null |
| operatorSnapshot | Embedded object or null | null |
| areaId | ObjectId | Required |
| areaSnapshot | Embedded object | Required |
| wasteItems | Embedded array | At least one item |
| pickup | Embedded object | Required |
| approval | Embedded object or null | null |
| schedule | Embedded object or null | null |
| collectionStartedAt | Date or null | null |
| collection | Embedded object or null | null |
| currency | String | BDT |
| estimatedFeeMinor | Integer | Required |
| finalFeeMinor | Integer or null | null |
| feeCalculatedAt | Date or null | null |
| requestStatus | String enum | REQUESTED |
| paymentStatus | String enum | UNPAID |
| activePaymentAttemptId | ObjectId or null | null |
| successfulPaymentId | ObjectId or null | null |
| paymentIssueCode | String or null | null |
| rejection | Embedded object or null | null |
| cancellation | Embedded object or null | null |
| completedAt | Date or null | null |
| completedBy | String or null | null |
| statusHistory | Embedded array | Initial creation event |
| version | Integer | 0 |
| createdAt | Date | Server-generated |
| updatedAt | Date | Server-generated |

### 11.3 Customer Snapshot

    customerSnapshot: {
      name: String,
      email: String,
      phoneNumber: String
    }

Rules:

- Capture at request creation.
- Do not copy passwords or authentication credentials.
- Preserve original submitted customer information.
- Keep customerId as the authoritative ownership reference.
- Expose only permitted snapshot fields to each role.

Operator-facing responses should exclude unnecessary
customer information.

### 11.4 Operator Snapshot

    operatorSnapshot: {
      name: String,
      phoneNumber: String
    }

The operator snapshot is initially null.

Capture it during operator assignment.

When reassigned:

- Update the current operator reference.
- Update the current operator snapshot.
- Preserve previous assignment details in history.

The operatorId field determines current operator access.

The snapshot must never determine authorization.

### 11.5 Service Area Snapshot

    areaSnapshot: {
      areaName: String,
      cityOrDistrict: String
    }

Capture at request creation.

Preserve it even when the area name or availability changes.

### 11.6 Pickup Information

    pickup: {
      address: String,
      preferredDate: String,
      preferredTimeSlot: String,
      additionalInstructions: String
    }

Rules:

- address is required.
- preferredDate uses YYYY-MM-DD.
- preferredTimeSlot must be a supported slot.
- Additional instructions are optional.
- Use Asia/Dhaka for schedule interpretation.

Proposed slot values:

    09:00-11:00
    11:00-13:00
    14:00-16:00
    16:00-18:00

Do not confuse preferred pickup information with the
operator-confirmed schedule.

### 11.7 Approval Information

    approval: {
      approvedBy: String,
      approvedAt: Date
    }

Initially null.

Admin approval must atomically establish the assigned
operator and APPROVED request status.

### 11.8 Confirmed Schedule

    schedule: {
      date: String,
      timeSlot: String,
      confirmedByOperatorId: String | null,
      confirmedAt: Date | null
    }

Initially null.

After scheduling:

- date and timeSlot contain the confirmed window.
- confirmedByOperatorId identifies the confirming operator.
- confirmedAt records server time.

After operator reassignment:

- Preserve date and timeSlot.
- Preserve the previous confirmation in history.
- Clear current confirmation fields.
- Require confirmation by the replacement operator before
  collection can start.

Do not change SCHEDULED back to APPROVED solely because
of reassignment.

### 11.9 Collection Information

    collection: {
      collectedDate: String,
      proofImageAssetId: ObjectId | null,
      notes: String,
      recordedBy: String,
      recordedAt: Date
    }

Initially null.

Collection recording requires:

- Current status is SCHEDULED.
- Collection has started.
- Caller is the assigned active operator.
- Actual quantities are present for every selected waste item.

collectedDate is the local calendar date of the collection.

recordedAt is the server-generated submission timestamp.

Collection proof and notes are optional.

### 11.10 Rejection Information

    rejection: {
      reason: String,
      rejectedBy: String,
      rejectedAt: Date
    }

Initially null.

Only Admin may populate this information through an
authorized rejection operation.

A rejection reason is mandatory.

### 11.11 Cancellation Information

    cancellation: {
      reason: String | null,
      cancelledBy: String,
      cancelledByRole: String,
      cancelledAt: Date
    }

Initially null.

Admin cancellation requires a reason.

Customer cancellation may include an optional reason.

Cancellation must occur before collection starts.

### 11.12 Completion Information

Use top-level fields:

    completedAt: Date | null
    completedBy: String | null

Populate only after:

- Verified successful payment.
- All waste items processed.
- All recycling quantities validated.
- Authorized completion by the assigned operator.

---

## 12. Embedded Waste Item Schema

### 12.1 Schema Fields

Each selected waste category is represented by one
embedded waste item.

| Field | Type | Default or Rule |
|---|---|---|
| _id | ObjectId | Generated subdocument ID |
| categoryId | ObjectId | Required |
| categoryName | String | Historical snapshot |
| savedPricePerKgMinor | Integer | Required and immutable |
| savedPriceVersion | Integer | Required |
| estimatedWeightGrams | Integer | Greater than zero |
| estimatedSubtotalMinor | Integer | Backend-calculated |
| actualWeightGrams | Integer or null | null |
| finalSubtotalMinor | Integer or null | null |
| description | String | Optional |
| wasteImageAssetId | ObjectId or null | null |
| recycling | Embedded object | Required |

### 12.2 Example Waste Item

    {
      "_id": "<wasteItemObjectId>",
      "categoryId": "<plasticCategoryObjectId>",
      "categoryName": "Plastic Waste",
      "savedPricePerKgMinor": 1000,
      "savedPriceVersion": 1,
      "estimatedWeightGrams": 10000,
      "estimatedSubtotalMinor": 10000,
      "actualWeightGrams": null,
      "finalSubtotalMinor": null,
      "description": "Used plastic bottles",
      "wasteImageAssetId": null,
      "recycling": {
        "processingStatus": "PENDING",
        "recyclableWeightGrams": null,
        "nonRecyclableWeightGrams": null,
        "recyclingCenterId": null,
        "recyclingCenterSnapshot": null,
        "processingNotes": "",
        "processedAt": null,
        "processedBy": null
      }
    }

### 12.3 Waste Item Rules

- At least one item must exist.
- Every categoryId must be valid at creation.
- Categories must not be duplicated within a request.
- Estimated weights must be positive.
- Actual weights must be non-negative when recorded.
- Saved prices and estimated quantities remain immutable.
- Actual quantities become immutable after finalization.
- Recycling must use the saved actual quantities.

Validate uniqueness of categoryId values inside the
wasteItems array at the application level.

A unique multikey index is not a substitute for checking
duplicate array values within one MongoDB document.

### 12.4 Embedded Item Identification

Use the embedded waste item _id as its stable identifier.

Use it for targeted collection and recycling operations.

Do not rely on the current array position as the
permanent item identifier.

---

## 13. Embedded Recycling Schema

### 13.1 Schema Fields

| Field | Type | Default |
|---|---|---|
| processingStatus | String enum | PENDING |
| recyclableWeightGrams | Integer or null | null |
| nonRecyclableWeightGrams | Integer or null | null |
| recyclingCenterId | ObjectId or null | null |
| recyclingCenterSnapshot | Embedded object or null | null |
| processingNotes | String | Empty string |
| processedAt | Date or null | null |
| processedBy | String or null | null |

### 13.2 Recycling Center Snapshot

    recyclingCenterSnapshot: {
      name: String,
      cityOrDistrict: String,
      address: String
    }

Capture when a recycling center is selected.

Do not require a center when the business operation
allows processing without one.

### 13.3 Weight Invariant

For every processed waste item:

    recyclableWeightGrams + nonRecyclableWeightGrams
    = actualWeightGrams

Requirements:

- All weights must be safe integers.
- All weights must be non-negative.
- Neither processed quantity may exceed actual weight.
- Actual weight must already be recorded.
- Verified successful payment must exist.
- Request must be in the PAID state.

A selected category with zero actual weight may be
processed with zero recyclable and non-recyclable weight,
provided the overall request is eligible for processing.

### 13.4 Processed State

After validated processing:

    processingStatus = PROCESSED

Set processedAt and processedBy.

While the request remains PAID, eligible corrections
may be recorded according to BUSINESS_RULES.md.

Preserve previous processing information in history
or an associated audit event.

After the request becomes COMPLETED, normal processing
records become immutable.

---

## 14. Embedded Status History Schema

### 14.1 Schema Fields

| Field | Type | Required |
|---|---|---|
| _id | ObjectId | Yes |
| eventType | String | Yes |
| actorType | USER or SYSTEM | Yes |
| actorId | String or null | Conditional |
| actorRole | User role or null | Conditional |
| fromStatus | Request status or null | No |
| toStatus | Request status or null | No |
| message | String | Yes |
| metadata | Validated event-specific object | No |
| createdAt | Date | Yes |

### 14.2 Supported Event Types

Proposed initial history events:

    REQUEST_CREATED
    REQUEST_APPROVED
    REQUEST_REJECTED
    OPERATOR_REASSIGNED
    PICKUP_SCHEDULED
    PICKUP_RESCHEDULED
    COLLECTION_STARTED
    COLLECTION_RECORDED
    FINAL_FEE_CALCULATED
    PAYMENT_VERIFIED
    RECYCLING_RECORDED
    RECYCLING_CORRECTED
    REQUEST_CANCELLED
    REQUEST_COMPLETED

These are event names.

They are not additional request status values.

### 14.3 Example History Event

    {
      "_id": "<historyEventId>",
      "eventType": "REQUEST_APPROVED",
      "actorType": "USER",
      "actorId": "admin-user-id",
      "actorRole": "admin",
      "fromStatus": "REQUESTED",
      "toStatus": "APPROVED",
      "message": "Collection request approved.",
      "metadata": {
        "assignedOperatorId": "operator-user-id"
      },
      "createdAt": "<UTC timestamp>"
    }

### 14.4 History Rules

- History must be server-controlled.
- Normal users cannot edit or delete history.
- Preserve previous assignment and schedule details.
- Preserve relevant recycling correction information.
- Do not store secrets in history.
- Use bounded, event-specific metadata.
- Append history consistently with the associated mutation.

Avoid unlimited large history payloads.

Monitor document growth and define an archival strategy
if actual usage approaches MongoDB document limits.

Do not silently truncate historical business records.

---

## 15. Collection Request Lifecycle

### 15.1 Initial State

After request creation:

    requestStatus = REQUESTED
    paymentStatus = UNPAID
    operatorId = null
    schedule = null
    collectionStartedAt = null
    collection = null
    finalFeeMinor = null
    activePaymentAttemptId = null
    successfulPaymentId = null

For every waste item:

    actualWeightGrams = null
    finalSubtotalMinor = null
    recycling.processingStatus = PENDING

### 15.2 Normal Status Transition

    REQUESTED
        -> APPROVED
        -> SCHEDULED
        -> COLLECTED
        -> AWAITING_PAYMENT
        -> PAID
        -> COMPLETED

Alternative terminal statuses:

    REJECTED
    CANCELLED

### 15.3 Data Requirements by State

| Status | Required Workflow Data |
|---|---|
| REQUESTED | Customer, categories, price snapshots, pickup information |
| APPROVED | Assigned operator, approval information |
| SCHEDULED | Confirmed pickup window |
| COLLECTED | Collection record and all actual weights |
| AWAITING_PAYMENT | Calculated final fee and category subtotals |
| PAID | Canonical verified successful payment |
| COMPLETED | All recycling records processed and completion information |
| REJECTED | Rejection reason, actor and timestamp |
| CANCELLED | Cancellation actor and timestamp |

A reassigned SCHEDULED request may temporarily require
confirmation by its replacement operator.

### 15.4 Valid Status Combinations

| Request Status | Allowed Payment Status |
|---|---|
| REQUESTED | UNPAID |
| APPROVED | UNPAID |
| SCHEDULED | UNPAID |
| COLLECTED | UNPAID |
| AWAITING_PAYMENT | UNPAID, PENDING, FAILED |
| PAID | PAID |
| COMPLETED | PAID |
| REJECTED | UNPAID |
| CANCELLED | UNPAID |

These combinations must be enforced by business services.

### 15.5 Terminal Records

The following statuses are terminal:

- REJECTED
- CANCELLED
- COMPLETED

Do not reopen terminal requests through normal operations.

---

## 16. Collection Request Fee Design

### 16.1 Estimated Fee

For each waste item:

    estimatedSubtotalMinor =
    floor(
      (estimatedWeightGrams * savedPricePerKgMinor + 500)
      / 1000
    )

Then:

    estimatedFeeMinor =
    sum of all estimatedSubtotalMinor values

### 16.2 Final Fee

For each waste item:

    finalSubtotalMinor =
    floor(
      (actualWeightGrams * savedPricePerKgMinor + 500)
      / 1000
    )

Then:

    finalFeeMinor =
    sum of all finalSubtotalMinor values

These formulas use the proposed round-half-up policy
defined in BUSINESS_RULES.md.

Use exact integer arithmetic or BigInt for intermediate
calculations when necessary.

Convert results back to validated safe integer values
before persistence.

### 16.3 Fee Example

| Category | Estimated Grams | Actual Grams | Price Minor/KG |
|---|---:|---:|---:|
| Plastic | 10000 | 12000 | 1000 |
| Paper | 5000 | 4000 | 500 |
| Metal | 2000 | 3000 | 2000 |

Estimated subtotals:

    Plastic = 10000
    Paper = 2500
    Metal = 4000

Estimated fee:

    16500 poisha = BDT 165.00

Final subtotals:

    Plastic = 12000
    Paper = 2000
    Metal = 6000

Final fee:

    20000 poisha = BDT 200.00

### 16.4 Price Change Detection

The customer review step may receive a backend quote
containing category identifiers, price versions, and
estimated fee information.

At submission:

- Load current category information again.
- Compare the expected price versions.
- Calculate the authoritative amount.
- Reject outdated pricing with PRICE_CHANGED.
- Return updated pricing for customer confirmation.

Do not use client-supplied quote amounts as the
authoritative price.

A separate persistent quote collection is not required
for the initial design.

### 16.5 Financial Data Integrity

Validate:

- Estimated fee equals sum of estimated subtotals.
- Final fee equals sum of actual subtotals.
- Final subtotals use saved prices.
- Fee currency remains consistent.
- Monetary values are non-negative safe integers.

After finalization, monetary values must remain immutable
through ordinary application operations.

---

## 17. Payment Model

### 17.1 Model Information

- Model: Payment
- Collection: payments
- Requirements: PAY-01 through PAY-04
- Business Rules: BR-PAY-01 through BR-PAY-18

One collection request may have multiple payment attempts.

A collection request may have at most one canonical
successful payment.

### 17.2 Schema Fields

| Field | Type | Default or Rule |
|---|---|---|
| _id | ObjectId | Generated |
| requestId | ObjectId | Required |
| requestNumber | String | Historical reference |
| customerId | String | Required |
| gateway | String | SSLCOMMERZ |
| merchantTransactionId | String | Unique |
| gatewayTransactionId | String | Optional verified external ID |
| gatewayValidationId | String or null | null |
| amountMinor | Integer | Required and immutable |
| currency | String | BDT |
| status | Payment status enum | PENDING for new attempts |
| gatewayOutcome | String or null | null |
| paymentMethod | String or null | null |
| gatewaySessionKey | String or null | null |
| gatewaySessionUrl | String or null | null |
| failureCode | String or null | null |
| failureMessage | String or null | null |
| gatewayPaidAt | Date or null | null |
| verifiedAt | Date or null | null |
| settledAt | Date or null | null |
| failedAt | Date or null | null |
| lastCheckedAt | Date or null | null |
| reconciliationRequired | Boolean | false |
| reconciliationReason | String or null | null |
| gatewayEvidence | Validated embedded object | Optional |
| createdAt | Date | Server-generated |
| updatedAt | Date | Server-generated |

The payment document _id is the internal payment attempt ID.

### 17.3 Payment Identity

Distinguish:

1. Internal payment attempt ID.
2. Merchant transaction ID generated by the application.
3. Verified gateway transaction identifier.
4. Gateway validation identifier.

Do not assume that provider-specific identifiers are
interchangeable.

Map exact SSLCommerz response fields during payment
integration.

The selected gateway transaction identifier must have
documented uniqueness semantics for the merchant context.

If multiple merchant contexts are introduced later,
include the relevant context in uniqueness rules.

### 17.4 Payment Attempt Creation

A new payment attempt stores:

- Request reference.
- Customer reference.
- Expected final amount.
- Expected currency.
- Unique merchant transaction identifier.
- PENDING status.

The amountMinor must equal the request's saved final fee.

The server must derive all authoritative financial values.

### 17.5 Example Pending Payment

    {
      "_id": "<paymentObjectId>",
      "requestId": "<requestObjectId>",
      "requestNumber": "WC-2026-000001",
      "customerId": "customer-user-id",
      "gateway": "SSLCOMMERZ",
      "merchantTransactionId": "merchant-attempt-001",
      "amountMinor": 20000,
      "currency": "BDT",
      "status": "PENDING",
      "gatewayOutcome": null,
      "verifiedAt": null,
      "settledAt": null,
      "reconciliationRequired": false
    }

This is illustrative data.

A real gateway transaction identifier must not be invented.

### 17.6 Verified Gateway Evidence

Persist only necessary safe verification information.

Examples:

- Verified merchant transaction reference.
- Verified gateway transaction reference.
- Verified amount in minor units.
- Verified currency.
- Gateway validation result.
- Relevant risk indicators.
- Verification timestamp.

Use a defined field allowlist.

Do not persist unrestricted raw provider responses that
contain unnecessary sensitive information.

Never store:

- Full payment card numbers.
- Card security codes.
- Gateway credentials.
- Customer banking passwords.

Gateway session keys and redirect URLs must be protected,
excluded from normal history responses, and cleared when
no longer required.

### 17.7 Successful Payment

A payment becomes PAID only after successful gateway
verification and accepted local settlement.

After settlement:

    payment.status = PAID

    request.paymentStatus = PAID
    request.requestStatus = PAID
    request.successfulPaymentId = payment._id
    request.activePaymentAttemptId = null

Set verifiedAt and settledAt appropriately.

Persist these changes consistently through a database
transaction.

An already completed request must not return to PAID
because of a repeated callback.

### 17.8 Failed and Cancelled Attempts

A conclusively unsuccessful payment attempt becomes FAILED.

Preserve:

- Gateway outcome.
- Failure or cancellation reason.
- Failure timestamp.

Payment cancellation is represented through gatewayOutcome
and failure metadata.

Do not introduce CANCELLED into the application
payment status enumeration.

Do not release the active attempt merely because of a
network timeout or unverified browser cancellation.

### 17.9 Uncertain and Conflicting Settlements

An unresolved attempt remains PENDING when appropriate.

Record:

- reconciliationRequired
- reconciliationReason
- lastCheckedAt
- safe gateway evidence

If an unexpected external settlement arrives after another
attempt has already been accepted:

- Preserve the verified evidence.
- Record an associated audit event.
- Flag the relevant attempt for reconciliation.
- Do not mark a second canonical payment as PAID.
- Do not count it twice as recognized collection revenue.
- Do not falsely describe an external charge as failed.

The external gateway outcome and the accepted application
settlement status represent different concepts.

Unresolved external charge resolution must follow an
authorized reconciliation policy.

### 17.10 Unsupported Fee Amounts

If a final fee cannot be processed by the gateway:

- Preserve the correct final fee.
- Keep requestStatus as AWAITING_PAYMENT.
- Preserve the unpaid state.
- Set an appropriate paymentIssueCode.
- Do not fabricate a successful payment.

Zero-fee and gateway-limit policies remain open decisions
as documented in BUSINESS_RULES.md.

### 17.11 Payment Indexes

Required indexes:

    { merchantTransactionId: 1 } unique

    { gatewayTransactionId: 1 } partial unique

    { requestId: 1 } partial unique for status PAID

    { requestId: 1, createdAt: -1 }

    { customerId: 1, createdAt: -1 }

    { status: 1, settledAt: -1 }

    {
      reconciliationRequired: 1,
      lastCheckedAt: 1
    }

Use a partial unique index for gatewayTransactionId so
unassigned optional values do not create uniqueness
conflicts.

Conceptual index configuration:

    PaymentSchema.index(
      { gatewayTransactionId: 1 },
      {
        name: "unique_verified_gateway_transaction",
        unique: true,
        partialFilterExpression: {
          gatewayTransactionId: { $type: "string" }
        }
      }
    );

Canonical successful payment index:

    PaymentSchema.index(
      { requestId: 1 },
      {
        name: "one_successful_payment_per_request",
        unique: true,
        partialFilterExpression: {
          status: "PAID"
        }
      }
    );

These are proposed index definitions, not installed
database indexes.

### 17.12 Active Payment Attempt Coordination

Use collectionRequest.activePaymentAttemptId as the
authoritative reservation for normal payment initiation.

Creating an active payment attempt requires an atomic
conditional operation or database transaction.

The request must:

- Be AWAITING_PAYMENT.
- Belong to the authenticated customer.
- Have no accepted successful payment.
- Have no unresolved payable attempt.

Persist the reservation and payment attempt before
contacting the payment gateway.

Perform external gateway calls outside database
transactions.

After a conclusive failure, release the reservation only
when it still references the corresponding attempt.

If a late success settles while another attempt remains
unresolved, stop further payment initiation and reconcile
the outstanding attempt.

Do not rely solely on the successful-payment index to
prevent external duplicate charging.

---

## 18. Notification Model

### 18.1 Model Information

- Model: Notification
- Collection: notifications
- Requirements: NOT-01, WF-06
- Business Rules: BR-NOT-01 through BR-NOT-05

### 18.2 Schema Fields

| Field | Type | Default or Rule |
|---|---|---|
| _id | ObjectId | Generated |
| userId | String | Required recipient |
| requestId | ObjectId or null | Optional related request |
| paymentId | ObjectId or null | Optional related payment |
| eventKey | String | Required deduplication key |
| type | String | Required notification type |
| title | String | Required |
| message | String | Required |
| isRead | Boolean | false |
| readAt | Date or null | null |
| createdAt | Date | Server-generated |
| updatedAt | Date | Server-generated |

### 18.3 Example Document

    {
      "userId": "customer-user-id",
      "requestId": "<requestObjectId>",
      "paymentId": null,
      "eventKey": "request-approved:<historyEventId>",
      "type": "REQUEST_APPROVED",
      "title": "Request Approved",
      "message": "Your collection request has been approved.",
      "isRead": false,
      "readAt": null
    }

### 18.4 Notification Types

Proposed initial types:

    NEW_COLLECTION_REQUEST
    REQUEST_APPROVED
    REQUEST_REJECTED
    OPERATOR_REASSIGNED
    PICKUP_SCHEDULED
    PICKUP_RESCHEDULED
    REQUEST_CANCELLED
    WASTE_COLLECTED
    FINAL_FEE_AVAILABLE
    PAYMENT_COMPLETED
    REQUEST_COMPLETED

### 18.5 Notification Ownership

Every notification belongs to one userId.

All notification retrieval and update operations must
filter by the authenticated user's canonical ID.

Admin does not automatically own another user's inbox.

### 18.6 Notification Deduplication

Use a stable eventKey for one logical business event.

Examples:

    request-approved:<historyEventId>

    payment-completed:<paymentId>

    request-completed:<requestId>

The same event may generate notifications for multiple
recipients.

Use a compound unique index:

    { userId: 1, eventKey: 1 } unique

This prevents duplicate notifications for the same recipient
when an event is retried.

### 18.7 Notification Indexes

    { userId: 1, createdAt: -1 }

    { userId: 1, isRead: 1, createdAt: -1 }

    { userId: 1, eventKey: 1 } unique

---

## 19. Counter Model

### 19.1 Model Information

- Model: Counter
- Collection: counters
- Purpose: Concurrency-safe request number generation.

### 19.2 Schema Fields

| Field | Type | Default or Rule |
|---|---|---|
| _id | String | Unique sequence identifier |
| sequence | Integer | 0 before first increment |
| updatedAt | Date | Server-generated |

### 19.3 Example Document

    {
      "_id": "collectionRequest:2026",
      "sequence": 125,
      "updatedAt": "<UTC timestamp>"
    }

### 19.4 Request Number Format

    WC-YYYY-NNNNNN

Example:

    WC-2026-000125

Use the Asia/Dhaka calendar year at generation time.

### 19.5 Atomic Sequence Strategy

Increment the sequence using one atomic database
operation.

Conceptual operation:

    Counter.findOneAndUpdate(
      { _id: sequenceKey },
      { $inc: { sequence: 1 } },
      {
        upsert: true,
        new: true
      }
    )

Ensure a new counter starts correctly when incremented.

Handle concurrent initial counter creation and duplicate
key conflicts safely.

Format the generated sequence with leading zeros.

Do not truncate sequences exceeding six digits.

Enforce an independent unique requestNumber index.

Sequence gaps are acceptable.

Never generate request numbers using:

    countDocuments() + 1

---

## 20. Upload Asset Model

### 20.1 Model Information

- Model: UploadAsset
- Collection: uploadAssets
- Purpose: Authorized Cloudinary image management.

### 20.2 Schema Fields

| Field | Type | Default or Rule |
|---|---|---|
| _id | ObjectId | Generated |
| uploadedBy | String | Required uploader ID |
| purpose | Image purpose enum | Required |
| cloudinaryPublicId | String | Required |
| cloudinaryAssetId | String | Required when available |
| resourceType | String | image |
| deliveryType | String | Approved public or restricted delivery |
| secureUrl | String or null | Public delivery URL when appropriate |
| format | String | Valid image format |
| bytes | Integer | Required |
| width | Integer or null | null |
| height | Integer or null | null |
| intendedRequestId | ObjectId or null | Optional target |
| intendedUserId | String or null | Optional target |
| everAttached | Boolean | false |
| cleanupPending | Boolean | false |
| deletedAt | Date or null | null |
| createdAt | Date | Server-generated |
| updatedAt | Date | Server-generated |

### 20.3 Upload Ownership

uploadedBy records the authenticated uploader.

An upload must also have an authorized purpose.

Uploading an image does not authorize its use in an
arbitrary collection request or user profile.

Validate ownership, purpose, target, and business state
before attaching an asset.

### 20.4 Image Delivery

Public category images may use public delivery URLs.

Private waste and collection proof images must use an
appropriate restricted delivery mechanism.

Generate authorized temporary access URLs when required.

Do not persist expiring signed delivery URLs as permanent
database references.

Use the stable Cloudinary asset metadata instead.

### 20.5 Historical Image Protection

When an asset is attached to a protected business record:

    everAttached = true

Do not delete or overwrite an image in a way that breaks
historical collection records.

Use unique image storage identifiers when replacing images.

Unused staged uploads may be cleaned up through a controlled
backend process.

Do not use a MongoDB TTL index that removes asset records
before the corresponding Cloudinary cleanup is coordinated.

### 20.6 Upload Indexes

    { uploadedBy: 1, createdAt: -1 }

    { everAttached: 1, createdAt: 1 }

    { cloudinaryAssetId: 1 } partial unique

Use the correct provider-specific uniqueness scope.

Exact storage and delivery configuration will be defined
in SECURITY.md.

---

## 21. Operator Guard Model

### 21.1 Model Information

- Model: OperatorGuard
- Collection: operatorGuards
- Purpose: Coordinate operator assignment, account lifecycle,
  and historical reference protection.

Better Auth remains the authoritative account identity,
role, and activation source.

This collection is not a second authentication system.

### 21.2 Schema Fields

| Field | Type | Default or Rule |
|---|---|---|
| _id | String | Canonical operator user ID |
| everAssigned | Boolean | false |
| blockedForLifecycleChange | Boolean | false |
| lifecycleOperationId | String or null | null |
| lifecycleAction | String or null | null |
| version | Integer | 0 |
| createdAt | Date | Server-generated |
| updatedAt | Date | Server-generated |

### 21.3 Purpose

The backend must prevent races such as:

- Assigning an operator while that account is being deleted.
- Assigning a new request during operator deactivation.
- Deleting an operator immediately after a historical
  assignment has been created.

A read-only check of the operator account is insufficient
for coordinating these operations.

### 21.4 Assignment Coordination

During assignment or reassignment:

- Verify the current Better Auth account.
- Verify role is operator.
- Verify account is active.
- Check that the guard is not blocked.
- Atomically touch the guard within the assignment
  transaction.
- Set everAssigned to true.
- Save the request assignment consistently.

The guard must exist before the account becomes eligible
for new assignments.

### 21.5 Account Lifecycle Coordination

Normal operator deactivation or deletion should:

1. Reserve the lifecycle operation on the guard.
2. Block competing assignment operations.
3. Validate unresolved and historical request restrictions.
4. Execute the authorized Better Auth account operation.
5. Persist the operational audit result.
6. Resolve the guard according to the actual account state.

If an external or separate-client authentication operation
has an uncertain result, keep the account guard blocked
until safely reconciled.

Do not automatically reopen assignment eligibility after
an uncertain failure.

### 21.6 Deletion Eligibility

Operator deletion requires:

- No historical assignment.
- No protected references.
- No unresolved collection responsibilities.
- A safely reserved lifecycle operation.

Previously assigned operators remain historically
referenced even after reassignment.

The everAssigned flag must not be reset through normal
operations.

### 21.7 Scope

This is a proposed lightweight coordination mechanism.

It does not introduce another user role, account status
enumeration, or external locking service.

All privileged account-management entry points must use
the approved lifecycle coordination policy.

---

## 22. Audit Event Model

### 22.1 Model Information

- Model: AuditEvent
- Collection: auditEvents
- Purpose: Preserve important operations that do not
  naturally belong only to request history.

### 22.2 Schema Fields

| Field | Type | Required |
|---|---|---|
| _id | ObjectId | Yes |
| eventKey | String | Yes |
| eventType | String | Yes |
| actorType | USER or SYSTEM | Yes |
| actorId | String or null | Conditional |
| actorRole | User role or null | Conditional |
| targetType | String | Yes |
| targetId | String | Yes |
| metadata | Validated safe object | No |
| createdAt | Date | Yes |

Use creation timestamps for append-only audit events.

### 22.3 Example Event Types

    OPERATOR_CREATED
    OPERATOR_ACTIVATED
    OPERATOR_DEACTIVATED
    OPERATOR_DELETED
    CATEGORY_PRICE_UPDATED
    PAYMENT_RECONCILIATION_REQUIRED
    PAYMENT_UNEXPECTED_SETTLEMENT
    ACCOUNT_LIFECYCLE_RECONCILIATION_REQUIRED

### 22.4 Audit Rules

- Preserve important administrative and integration events.
- Use stable event identifiers for idempotent operations.
- Do not store credentials or raw sensitive responses.
- Store sufficient safe evidence for reconciliation.
- Do not expose unrestricted audit records to ordinary users.
- Do not allow normal users to modify audit records.

A separate audit management dashboard is not required.

### 22.5 Audit Indexes

    { eventKey: 1 } unique

    { targetType: 1, targetId: 1, createdAt: -1 }

    { eventType: 1, createdAt: -1 }

---

## 23. Entity Relationships

### 23.1 Relationship Matrix

| Parent Entity | Related Entity | Relationship |
|---|---|---|
| Better Auth User | CollectionRequest as customer | One-to-many |
| Better Auth User | CollectionRequest as operator | One-to-many |
| ServiceArea | CollectionRequest | One-to-many |
| CollectionRequest | Embedded WasteItem | One-to-many |
| WasteCategory | Embedded WasteItem | One-to-many references |
| WasteItem | Embedded Recycling | One-to-one |
| RecyclingCenter | Embedded Recycling | One-to-many references |
| CollectionRequest | Payment | One-to-many attempts |
| CollectionRequest | Accepted successful Payment | Zero-or-one |
| Better Auth User | Notification | One-to-many |
| CollectionRequest | Notification | One-to-many |
| CollectionRequest | StatusHistory | One-to-many embedded |
| Better Auth User | UploadAsset | One-to-many |
| Operator User | OperatorGuard | One-to-one |

### 23.2 Embedding Decision

Waste items and recycling records are embedded because:

- They are commonly retrieved with collection requests.
- They share the collection request lifecycle.
- They require related quantity validation.
- They support atomic request-level updates.

Do not create independent recycling record documents
unless a future approved requirement justifies it.

### 23.3 Payment Reference Decision

Payments remain separate because:

- A collection request may have multiple payment attempts.
- Gateway callbacks require independent transaction lookup.
- Payment history has independent query requirements.
- Payment uniqueness must be enforced.
- Payment reconciliation must preserve attempt history.

### 23.4 Reference Integrity

MongoDB references are not automatically equivalent to
relational database foreign key constraints.

The application must enforce:

- Referenced document existence.
- Appropriate reference types.
- Role and ownership relationships.
- Active master data eligibility.
- Historical reference preservation.

---

## 24. Collection Request Indexes

### 24.1 Unique Request Number

    { requestNumber: 1 } unique

### 24.2 Request Creation Idempotency

    { customerId: 1, submissionKey: 1 } unique

The same key and same normalized creation payload must
return the existing authorized request when appropriate.

The same key with a different payload must return a conflict.

Use submissionHash to distinguish equivalent and different
creation payloads.

### 24.3 Customer Queries

    { customerId: 1, createdAt: -1, _id: -1 }

    {
      customerId: 1,
      requestStatus: 1,
      createdAt: -1
    }

### 24.4 Operator Queries

    { operatorId: 1, createdAt: -1, _id: -1 }

    {
      operatorId: 1,
      requestStatus: 1,
      createdAt: -1
    }

### 24.5 Admin Queries

    { createdAt: -1, _id: -1 }

    { requestStatus: 1, createdAt: -1 }

    { paymentStatus: 1, createdAt: -1 }

### 24.6 Historical References and Analytics

    { areaId: 1, "collection.collectedDate": 1 }

    { "wasteItems.categoryId": 1 }

    { "wasteItems.recycling.recyclingCenterId": 1 }

    { "collection.collectedDate": 1 }

### 24.7 Index Management Rules

Indexes must follow actual query patterns.

Do not create every possible field combination.

Verify performance using representative records and
MongoDB explain results where practical.

Use explicitly named indexes.

Create and verify required uniqueness constraints before
accepting traffic that relies on those constraints.

Use a controlled index initialization or migration process.

Do not blindly run destructive index synchronization
against production databases.

---

## 25. Search and Pagination Design

### 25.1 Searchable Fields

Relevant collection request search fields:

- requestNumber
- customerSnapshot.name

Operator management searches may include:

- Operator name.
- Email.
- Phone number.

Master data searches may include:

- Waste category name.
- Service area name.
- City or district.
- Recycling center name.

### 25.2 Search Strategy

Use bounded and validated search inputs.

Escape user-supplied regular expression characters if
regular-expression matching is used.

Do not accept arbitrary regular expressions or MongoDB
query operators from clients.

Prefer indexed normalized exact or prefix matching when
appropriate.

For this project's initial data volume, controlled
case-insensitive name search may be sufficient.

Do not claim that every unanchored or case-insensitive
regular expression query is index-efficient.

### 25.3 Pagination

Default page:

    1

Default page size:

    10

Maximum page size:

    100

Use:

- Validated skip and limit.
- Documented sort field allowlists.
- Stable secondary sorting by _id.
- Ownership-scoped total counts.

Cursor pagination may be considered if real data volume
requires it.

### 25.4 Ownership Filtering

Customer queries must include customerId.

Operator queries must include the current operatorId.

Notifications must include userId.

Apply ownership before retrieving, counting, sorting,
paginating, or aggregating protected records.

---

## 26. Aggregation and Reporting Design

### 26.1 Reporting Sources

| Metric | Collection |
|---|---|
| Total customers | Better Auth user records |
| Total operators | Better Auth user records |
| Total requests | collectionRequests |
| Pending requests | collectionRequests |
| Scheduled pickups | collectionRequests |
| Completed requests | collectionRequests |
| Actual waste collected | collectionRequests.wasteItems |
| Recyclable waste | collectionRequests.wasteItems.recycling |
| Non-recyclable waste | collectionRequests.wasteItems.recycling |
| Verified revenue | payments |
| Area-wise statistics | collectionRequests |
| Recycling center performance | collectionRequests |
| Unread notifications | notifications |

### 26.2 Total Collected Waste by Category

Pipeline strategy:

1. Match eligible requests with recorded collection data.
2. Apply customer or operator ownership where required.
3. Unwind wasteItems.
4. Group by wasteItems.categoryId.
5. Sum wasteItems.actualWeightGrams.
6. Resolve a consistent category display label.
7. Sort the grouped result.

Do not sum estimated weights.

Use stable category IDs for grouping.

### 26.3 Recyclable and Non-Recyclable Waste

Pipeline strategy:

1. Match eligible paid or completed requests.
2. Apply ownership when required.
3. Unwind wasteItems.
4. Match processingStatus PROCESSED.
5. Sum recyclableWeightGrams.
6. Sum nonRecyclableWeightGrams.

Do not count unprocessed waste as non-recyclable.

### 26.4 Monthly Collection Statistics

Use:

    collection.collectedDate

Group recorded local collection dates by calendar month.

Use the Asia/Dhaka calendar convention.

Sum actual collected quantities.

Do not use request creation timestamps for physical
collection statistics.

### 26.5 Monthly Collection Requests

Use:

    createdAt

Group request creation timestamps using Asia/Dhaka
reporting boundaries.

Count each request exactly once.

### 26.6 Monthly Revenue

Use the payments collection.

Include only canonical verified successful payments.

Use the trustworthy gateway payment date when available.

Otherwise use verifiedAt according to the approved
reporting convention.

Sum amountMinor.

Do not sum collectionRequests.finalFeeMinor as revenue.

Exclude failed, pending, and unaccepted external
settlements.

### 26.7 Area-Wise Statistics

Group collection requests by areaId.

Calculate:

- Total actual collected weight.
- Distinct collection count.
- Completed collection count.

Use stored area information for historical reporting.

Avoid double-counting requests after unwinding waste items.

### 26.8 Recycling Center Performance

Use:

    wasteItems.recycling.recyclingCenterId

Include validated PROCESSED waste items.

Group by recycling center reference.

Calculate:

- Total associated recyclable weight.
- Processed waste item count.
- Distinct associated request count.

Do not attribute unassigned processing to an invented
recycling center.

### 26.9 Request Status Distribution

Group collection requests by requestStatus.

Return counts for the nine supported statuses.

Return zero where a required status has no matching
records.

### 26.10 Numerical Safety

Preserve money and weight precision during aggregation.

For large aggregate totals, use an appropriate exact
numeric representation where necessary.

Validate conversions before returning JSON numeric values.

Do not silently convert unsafe large totals into imprecise
JavaScript numbers.

### 26.11 Aggregation Security

Use approved aggregation pipelines.

Do not accept arbitrary pipelines from the frontend.

Apply role and ownership conditions before grouping
private records.

Return only permitted aggregate results.

---

## 27. Transactions and Concurrency

### 27.1 Single-Document Operations

Prefer atomic single-document operations when all affected
data belongs to one collection request.

Examples:

- Schedule confirmation.
- Start collection.
- Collection cancellation.
- Embedded waste item updates.
- Status history append.
- Version increment.

If notifications or other documents must also be updated
consistently, use a transaction or a recoverable event
persistence strategy.

### 27.2 Conditional Updates

Sensitive collection request updates must include relevant:

- Request ID.
- Current request status.
- Customer ownership or operator assignment.
- Collection start state.
- Payment state.
- Document version.

A failed update condition must not be treated as a
successful business operation.

### 27.3 Request Creation Transaction

A request creation operation may include:

1. Validate active categories and service area.
2. Validate expected price versions.
3. Coordinate category and area references.
4. Validate and attach authorized waste images.
5. Persist category and area snapshots.
6. Generate or reserve the request number.
7. Persist the collection request.
8. Persist required notification events.

Counter increments may occur outside the transaction if
sequence gaps are acceptable.

Every created request must still have a unique number.

### 27.4 Master Data Reference Protection

Reference creation and deletion must coordinate through
writes to the same master records.

For categories, service areas, and recycling centers:

- Reference creation must conditionally touch the
  master document.
- Set everReferenced when appropriate.
- Increment referenceVersion.
- Perform reference creation in the same transaction.

Deletion requires:

- everReferenced is false.
- No protected reference exists.
- The deletion remains valid under concurrent writes.

A transaction containing only a reference existence read
and an unrelated document insert may not prevent every
reference race.

Use write coordination to avoid stale eligibility decisions.

### 27.5 Operator Assignment Transaction

Coordinate:

- Operator guard reservation check.
- Active operator eligibility.
- Current request state.
- Current collection start state.
- Assignment update.
- Assignment history.
- Notifications.

The operator guard must be touched so assignment conflicts
with concurrent lifecycle reservation.

### 27.6 Collection Recording

The collection operation should consistently persist:

- Every actual waste item quantity.
- Collection information.
- Collection status history.
- Final fee subtotals.
- Final fee.
- Fee calculation history.

The logical COLLECTED and AWAITING_PAYMENT events must
remain visible in history.

The normal service may finalize both logical transitions
in one consistent operation.

If fee calculation is separated, provide a safe recovery
path for requests remaining COLLECTED.

### 27.7 Payment Initiation Transaction

Before contacting the gateway:

- Validate request ownership and eligibility.
- Reserve activePaymentAttemptId.
- Persist the payment attempt.
- Set request paymentStatus to PENDING.

Commit the local reservation.

Then create the external gateway session.

Reconcile uncertain session creation results before
allowing another payable session.

### 27.8 Verified Payment Transaction

Perform external server-side verification before opening
the final settlement transaction.

Inside the transaction:

1. Reload the relevant payment attempt.
2. Reload the collection request.
3. Verify immutable expected transaction details.
4. Confirm accepted settlement eligibility.
5. Enforce uniqueness constraints.
6. Persist the canonical successful payment.
7. Update collection request payment and request statuses.
8. Set successfulPaymentId.
9. Release the active attempt reservation as appropriate.
10. Append payment verification history.
11. Persist required payment notifications.

Handle transaction retries idempotently.

Do not duplicate gateway requests inside automatically
retried transaction callbacks.

### 27.9 Recycling Transaction

Coordinate when applicable:

- Current operator ownership.
- Verified payment state.
- Current request version.
- Recycling center eligibility.
- Recycling center reference protection.
- Embedded recycling update.
- Processing history.

Do not allow concurrent corrections to silently overwrite
each other.

### 27.10 Completion Operation

Before completion:

- Validate every embedded waste item.
- Confirm all processing statuses are PROCESSED.
- Confirm canonical successful payment.
- Validate operator ownership.
- Apply a conditional version and state update.

Persist the completion event and notification consistently.

### 27.11 Transaction Rules

- Use a transaction-capable MongoDB environment.
- Pass the correct database session to every participating
  database operation.
- Use only compatible connections within a transaction.
- Do not execute unrelated network calls inside transactions.
- Avoid parallel database operations within one transaction.
- Keep transactions short.
- Handle transient transaction errors safely.
- Handle uncertain commit outcomes idempotently.
- Never assume cross-service external operations are
  automatically rolled back by MongoDB.

---

## 28. Mongoose Implementation Standards

### 28.1 Model Structure

Example category module:

    category/
    |-- category.interface.ts
    |-- category.model.ts
    |-- category.validation.ts
    |-- category.service.ts
    |-- category.controller.ts
    |-- category.route.ts

Actual models will be created during the relevant feature
implementation phase.

### 28.2 TypeScript

Define clear interfaces or schema-inferred types for
application documents.

Keep field names aligned with this specification.

Do not introduce unnecessary any types.

### 28.3 Schema Options

Use appropriate schema options:

- Explicit collection names.
- timestamps for mutable documents.
- Strict schema behavior.
- Field-level validation.
- Embedded document validation.
- Explicit version handling where necessary.

### 28.4 Integer Validation

For money and weight fields validate:

    Number.isSafeInteger(value)

Also validate appropriate:

- Minimum value.
- Maximum value.
- Nullable behavior.
- Business-specific conditions.

Mongoose Number fields alone do not guarantee integer
values.

### 28.5 Unique Validation

A Mongoose unique option defines an index requirement.

It is not a normal field validator.

Handle duplicate-key database errors appropriately.

Do not rely solely on checking whether a value already
exists before creating a unique record.

### 28.6 Update Validation

Use appropriate update validators for query-based
mutations.

Do not assume that update validators automatically enforce
every cross-field business invariant.

Validate the proposed final business state in services.

Use conditional updates and transactions to protect
that state against concurrency.

### 28.7 Input Safety

Do not pass unrestricted request bodies into Mongoose
operations.

Prohibited pattern:

    Model.findByIdAndUpdate(id, req.body)

Use explicit validated mutation objects.

### 28.8 Response Safety

Use explicit field selection and response mapping.

Do not expose:

- Authentication records.
- Password hashes.
- Gateway session secrets.
- Internal reconciliation evidence.
- Private image delivery metadata.
- Unauthorized audit information.

### 28.9 Schema Migrations

MongoDB's flexible document model does not eliminate
the need for controlled schema changes.

When introducing new required fields:

- Plan existing data compatibility.
- Backfill safely where necessary.
- Verify indexes.
- Update corresponding API contracts.
- Record the decision.
- Test with representative historical documents.

---

## 29. Data Retention and Deletion

### 29.1 Master Data

Unused records may be deleted when eligible:

- Waste categories.
- Service areas.
- Recycling centers.
- Operator accounts.

Referenced master records should be deactivated.

### 29.2 Collection Requests

The proposed initial policy does not expose permanent
collection request deletion.

Preserve cancelled, rejected, and completed records.

Never delete collection requests containing collection or
payment records through normal operations.

### 29.3 Payments

Preserve payment attempt history.

Do not delete successful payment records.

Do not overwrite one attempt with another attempt.

Preserve unexpected external settlement evidence for
authorized reconciliation.

### 29.4 Images

Preserve protected referenced assets.

Use coordinated cleanup for eligible abandoned uploads.

Do not delete a Cloudinary asset merely because the current
master record uses a replacement image.

### 29.5 Authentication Records

Session expiration and verification cleanup must follow
the supported Better Auth mechanisms.

Do not apply unrelated business record retention rules
to authentication collections.

### 29.6 Privacy

Historical preservation does not imply public access.

Restrict private records by authorization.

Any future account anonymization, legal retention, or
data removal policy must be explicitly designed.

---

## 30. Database Security

DB-SEC-01:

Keep MongoDB credentials only in backend environment
configuration.

DB-SEC-02:

Use least-privilege database access where practical.

DB-SEC-03:

Never expose unrestricted database endpoints.

DB-SEC-04:

Validate every ObjectId supplied through API parameters.

Treat Better Auth user IDs according to their canonical
identifier representation.

DB-SEC-05:

Reject unsafe client query operators and unapproved
aggregation stages.

DB-SEC-06:

Enforce resource ownership through scoped database queries.

DB-SEC-07:

Use secure connection configuration in production.

DB-SEC-08:

Do not log credentials, tokens, or sensitive payment data.

DB-SEC-09:

Apply appropriate backups and recovery practices.

DB-SEC-10:

Use a separate database for automated tests.

DB-SEC-11:

Disable unrestricted direct production mutations through
development tools and administrative scripts.

DB-SEC-12:

Never treat a database snapshot, export, or backup as
public data.

---

## 31. Database Seed Strategy

### 31.1 Initial Admin

Create the initial admin using an authorized setup script
and supported Better Auth operations.

Do not hardcode a permanent default password.

Use environment-provided setup credentials.

Ensure repeated script execution does not create duplicate
admin accounts.

### 31.2 Development Demo Data

An optional development seed script may create:

- Sample waste categories.
- Sample service areas.
- Sample recycling centers.
- Sample customer and operator accounts.
- Sample collection requests.

Use only development or isolated testing databases.

Demo records must be identifiable as demo data.

Do not mix generated test data with real operational data.

### 31.3 Seed Restrictions

- Never bypass password handling.
- Never create fake verified production payments.
- Never overwrite existing production data.
- Never run a destructive reset without environment checks.
- Keep seed scripts repeatable where appropriate.
- Use valid references and business state combinations.

### 31.4 Proposed Script Locations

    src/app/scripts/seedAdmin.ts

    src/app/scripts/seedDemoData.ts

These files will be created during implementation.

---

## 32. Database Validation and Acceptance Tests

| ID | Scenario | Expected Result |
|---|---|---|
| DB-T01 | Duplicate request number | Unique index rejects duplicate |
| DB-T02 | Concurrent request number generation | All persisted numbers unique |
| DB-T03 | Same normalized category name | Duplicate rejected |
| DB-T04 | Same area name in same normalized city | Duplicate rejected |
| DB-T05 | Request uses inactive category | Creation rejected |
| DB-T06 | Request uses inactive area | Creation rejected |
| DB-T07 | Request contains duplicate category IDs | Validation rejects duplicates |
| DB-T08 | Estimated weight is negative | Validation rejects value |
| DB-T09 | Weight exceeds supported precision | Input rejected |
| DB-T10 | Category price changes after request creation | Saved price unchanged |
| DB-T11 | Price changes before confirmed submission | Updated quote required |
| DB-T12 | Referenced category deletion | Rejected |
| DB-T13 | Category deletion races with request creation | No invalid reference created |
| DB-T14 | Referenced service area deletion | Rejected |
| DB-T15 | Operator deletion races with assignment | Historical integrity preserved |
| DB-T16 | Same request submission key retried | Existing request returned safely |
| DB-T17 | Same submission key with different data | Conflict |
| DB-T18 | Actual weight not yet recorded | null, not zero |
| DB-T19 | Final fee not yet calculated | null, not zero |
| DB-T20 | Actual weight recorded | Final fee calculated from saved prices |
| DB-T21 | Duplicate merchant transaction ID | Rejected |
| DB-T22 | Duplicate verified gateway transaction ID | Rejected |
| DB-T23 | Multiple pending attempts with absent gateway ID | No optional-index conflict |
| DB-T24 | Second canonical PAID payment for same request | Partial unique index rejects it |
| DB-T25 | Concurrent payment initiation | Only one eligible reservation |
| DB-T26 | Payment settlement transaction fails | No partially committed settlement |
| DB-T27 | Duplicate payment callback | One accepted settlement |
| DB-T28 | Late failure after verified payment | Successful settlement unchanged |
| DB-T29 | Unexpected duplicate external charge | Evidence preserved for reconciliation |
| DB-T30 | Unsupported fee amount | No fabricated payment |
| DB-T31 | Recycling quantities do not equal actual weight | Rejected |
| DB-T32 | Recycling before verified payment | Rejected |
| DB-T33 | Completion with pending waste items | Rejected |
| DB-T34 | Duplicate notification for same recipient and event | Unique constraint prevents duplicate |
| DB-T35 | Customer query includes another user's request | Test fails; ownership must be enforced |
| DB-T36 | Operator query includes unassigned request | Test fails; ownership must be enforced |
| DB-T37 | Concurrent cancellation and collection start | Only one conflicting action succeeds |
| DB-T38 | Concurrent recycling correction and completion | No inconsistent completed record |
| DB-T39 | Unverified payment included in revenue | Excluded |
| DB-T40 | Estimated weight included in collected total | Excluded |
| DB-T41 | Unprocessed waste included in recycling totals | Excluded |
| DB-T42 | Array unwind duplicates request counts | Test fails; aggregation must be corrected |
| DB-T43 | Empty database analytics | Zero or empty results |
| DB-T44 | Unauthorized uploaded asset attached | Rejected |
| DB-T45 | Referenced image deleted | Historical image remains protected |
| DB-T46 | Test script targets production database | Execution blocked |
| DB-T47 | String user ID is not a valid ObjectId | Identity references still work correctly |
| DB-T48 | Required unique indexes are missing | Initialization fails safely or prevents dependent operations |

Detailed automated test implementations belong in
TEST_CASES.md and the corresponding model or service tests.

---

## 33. Database Design Decisions

| ID | Decision | Status |
|---|---|---|
| DATA-01 | MongoDB primary database | Required |
| DATA-02 | Mongoose for business models | Required |
| DATA-03 | Better Auth owns authentication data | Selected |
| DATA-04 | ObjectId for application document IDs | Proposed |
| DATA-05 | String canonical authentication user references | Proposed |
| DATA-06 | Embed waste items in collection requests | Proposed |
| DATA-07 | Embed category-wise recycling information | Proposed |
| DATA-08 | Separate payment attempt collection | Selected |
| DATA-09 | Separate notification collection | Selected |
| DATA-10 | Immutable request-time price snapshots | Required |
| DATA-11 | Preserve historical category and area information | Selected |
| DATA-12 | Integer minor units for money | Proposed |
| DATA-13 | Integer grams for weights | Proposed |
| DATA-14 | UTC event timestamps | Selected |
| DATA-15 | Asia/Dhaka calendar dates and reporting | Proposed |
| DATA-16 | Atomic request number counter | Proposed |
| DATA-17 | Unique request number index | Selected |
| DATA-18 | Partial unique index for canonical successful payment | Proposed |
| DATA-19 | Atomic active payment reservation | Proposed |
| DATA-20 | Master data reference write coordination | Proposed |
| DATA-21 | Embedded status history | Proposed |
| DATA-22 | Explicit collection request version | Proposed |
| DATA-23 | Upload asset ownership records | Proposed |
| DATA-24 | Operator lifecycle coordination guard | Proposed |
| DATA-25 | Append-only supporting audit events | Proposed |
| DATA-26 | Customer-scoped request creation idempotency | Proposed |
| DATA-27 | Notification event deduplication | Proposed |
| DATA-28 | Separate environment databases | Selected |
| DATA-29 | No permanent collection request deletion | Proposed |
| DATA-30 | Database-backed dashboard aggregation | Required |

Review proposed decisions and record their approved
status in DECISIONS.md.

---

## 34. Remaining Open Decisions

The following require further planning or implementation
verification:

1. Exact installed Better Auth schema and collection names.
2. Better Auth physical ID mapping and account lifecycle APIs.
3. Compatible MongoDB client and Mongoose connection setup.
4. Exact authentication index initialization.
5. Exact JWT session revocation strategy.
6. Maximum allowed operational weight and price.
7. Final text and array validation limits.
8. Zero-fee and unsupported gateway amount resolution.
9. Exact gateway identifier mapping and uniqueness semantics.
10. Payment reconciliation timing and resolution procedures.
11. Refund and unexpected external charge handling.
12. Emergency operator account revocation and recovery.
13. Exact private Cloudinary delivery configuration.
14. Exact API serialization formats.
15. Final production backup and retention policies.
16. Query-specific index optimization after testing.

Do not resolve open decisions by weakening mandatory
security, payment, or historical integrity requirements.

---

## 35. Technical References

MongoDB:

- https://www.mongodb.com/docs/manual/core/data-modeling-introduction/
- https://www.mongodb.com/docs/manual/core/index-unique/
- https://www.mongodb.com/docs/manual/core/index-partial/
- https://www.mongodb.com/docs/manual/core/transactions/
- https://www.mongodb.com/docs/manual/core/aggregation-pipeline/

Mongoose:

- https://mongoosejs.com/docs/guide.html
- https://mongoosejs.com/docs/validation.html
- https://mongoosejs.com/docs/transactions.html
- https://mongoosejs.com/docs/timestamps.html

Better Auth:

- https://better-auth.com/docs/adapters/mongo
- https://better-auth.com/docs/concepts/database
- https://better-auth.com/docs/plugins/jwt

Payment and image integrations:

- https://developer.sslcommerz.com/doc/v4/
- https://cloudinary.com/documentation

Verify technical references against the actual installed
package versions before implementation.

---

## 36. Database Design Acceptance Criteria

The database design is ready for implementation when:

- Authentication and application data ownership are defined.
- Every required business entity has a storage design.
- User references are consistently represented.
- Collection request structure is defined.
- Embedded waste and recycling structures are defined.
- Historical price snapshots are defined.
- Payment attempts and successful settlement rules are defined.
- Unique and compound indexes are specified.
- Resource ownership queries are supported.
- Notification deduplication is defined.
- Image ownership and historical protection are defined.
- Request number generation is concurrency-safe by design.
- Database transaction boundaries are defined.
- All seven required aggregation metrics are supported.
- Data validation and deletion restrictions are documented.
- Outstanding decisions are explicitly recorded.

This document describes the proposed database architecture.

No Mongoose model, database index, transaction, or automated
test is claimed to have been implemented or executed.

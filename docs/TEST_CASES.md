
# Smart Waste Collection & Recycling Platform

## Testing Strategy and Acceptance Test Specification

- Version: 0.1
- Status: Proposed Testing Specification
- Execution Status: Not Started
- Working Brand: EcoCycle
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Frontend: Next.js and TypeScript
- Backend: Express.js and TypeScript
- Database: MongoDB and Mongoose
- Authentication: Better Auth
- Payment Gateway: SSLCommerz
- Appearance Modes: Light, Dark, System
- Accent Themes: Teal, Emerald, Blue, Violet, Amber

---

## 1. Purpose

This document defines the testing strategy, test environments,
test data, acceptance scenarios, integration requirements,
security verification, and release quality gates of the
Smart Waste Collection & Recycling Platform.

The objective is to verify that the application:

- Meets all mandatory assignment requirements.
- Enforces approved business rules.
- Protects private resources.
- Maintains database integrity.
- Processes payments correctly.
- Supports the complete collection workflow.
- Provides responsive and accessible interfaces.
- Supports all approved appearance modes and accent themes.
- Handles errors and unexpected conditions safely.
- Remains maintainable during AI-assisted development.

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- UI_GUIDELINES.md

Mandatory assignment requirements and approved business
rules take precedence over proposed testing decisions.

All tests described in this document are planned tests.

No test is claimed to have been implemented, executed,
or passed merely because it is documented here.

---

## 2. Testing Objectives

TEST-GEN-01:

Verify every mandatory functional requirement.

TEST-GEN-02:

Verify authentication, role authorization, account
restrictions, and resource ownership.

TEST-GEN-03:

Verify the complete waste collection lifecycle from
request creation through recycling and completion.

TEST-GEN-04:

Verify financial accuracy and payment integrity.

TEST-GEN-05:

Verify database relationships, historical snapshots,
unique indexes, and transaction consistency.

TEST-GEN-06:

Verify responsive layouts, accessibility, appearance
modes, and accent themes.

TEST-GEN-07:

Verify loading, empty, error, and recovery states.

TEST-GEN-08:

Prevent regressions when existing features are modified.

TEST-GEN-09:

Provide verifiable evidence of application quality
before deployment and assignment submission.

---

## 3. Testing Principles

### 3.1 Test Actual Behavior

Tests must verify observable application behavior.

Avoid tests that only confirm implementation details
without verifying business outcomes.

### 3.2 Positive and Negative Testing

Every security-sensitive feature must include:

- Valid operation tests.
- Invalid input tests.
- Unauthorized operation tests.
- Ownership violation tests.
- Invalid business state tests.
- Relevant concurrency tests.

### 3.3 Backend Authority

Frontend validation tests are not substitutes for
backend validation and authorization tests.

A hidden frontend button does not prove that its
corresponding backend operation is protected.

### 3.4 Real Database Verification

Critical database behavior must be tested against an
actual compatible MongoDB test deployment.

Examples:

- Unique indexes.
- Partial unique indexes.
- Transactions.
- Conditional updates.
- Concurrent writes.
- Aggregation pipelines.
- Historical reference protection.

Mocked Mongoose methods alone cannot verify these
database guarantees.

### 3.5 External Service Verification

Use mocked external integrations for deterministic
automated failure and success scenarios.

Separately verify actual provider integration using
approved test accounts and sandbox environments.

Passing mocked payment tests does not prove that
SSLCommerz integration works.

### 3.6 Regression Prevention

Every confirmed defect should receive an appropriate
regression test when practical.

### 3.7 Independent Tests

Tests should not depend on the execution order of
unrelated tests.

Reset or isolate test data between scenarios.

Multi-stage workflow tests may deliberately preserve
state within one documented scenario.

### 3.8 No Fabricated Results

Developers and AI assistants must not claim tests
passed unless those tests were actually executed.

---

## 4. Testing Scope

### 4.1 Functional Testing

- Public website.
- Customer registration.
- Email/password login.
- Google authentication.
- Dashboard redirection.
- Customer profile.
- Operator profile.
- Admin profile.
- Waste category management.
- Service area management.
- Operator management.
- Recycling center management.
- Collection request creation.
- Request approval and rejection.
- Operator assignment and reassignment.
- Pickup scheduling.
- Collection recording.
- Payment initiation and settlement.
- Recycling and completion.
- Notifications.
- AI chatbot.
- Dashboard analytics.
- Advanced search and pagination.

### 4.2 Non-Functional Testing

- Security.
- Reliability.
- Responsiveness.
- Accessibility.
- Performance.
- Data integrity.
- Concurrency.
- Error recovery.
- Deployment compatibility.
- Maintainability.

### 4.3 Theme Testing

- Light Mode.
- Dark Mode.
- System Mode.
- Teal accent.
- Emerald accent.
- Blue accent.
- Violet accent.
- Amber accent.
- Theme persistence.
- Theme initialization.
- Accessible contrast.
- Consistent semantic status colors.

### 4.4 Out of Initial Scope

Unless separately approved:

- Native mobile application testing.
- Multi-region infrastructure testing.
- Enterprise-scale load certification.
- Advanced recycling equipment integration.
- External transportation management.
- Complex automated refund systems.
- Formal third-party penetration testing.
- Formal accessibility certification.

These exclusions do not remove the mandatory application
security or accessibility requirements.

---

## 5. Testing Levels

### 5.1 Unit Testing

Test individual functions and business rules.

Examples:

- Estimated fee calculation.
- Final fee calculation.
- Weight conversion.
- Currency conversion.
- Status transition rules.
- Recycling weight validation.
- Request number formatting.
- Query parameter validation.
- Capability calculations.
- API error mapping.
- Theme preference validation.

Proposed tool:

    Vitest

### 5.2 Component Testing

Test reusable frontend components in isolation.

Examples:

- StatusBadge.
- StatCard.
- DataTable.
- PaginationControls.
- RequestTimeline.
- ModeToggle.
- AccentSelector.
- ImageUploader.
- Multi-step form components.
- NotificationMenu.
- Chatbot components.

Proposed tools:

    Vitest
    React Testing Library

### 5.3 Integration Testing

Verify interactions between application components.

Examples:

- Express routes and middleware.
- Better Auth and MongoDB.
- Mongoose models and services.
- Payment services and database transactions.
- Notification creation and business events.
- Upload authorization and asset references.
- Dashboard aggregation pipelines.

Proposed tools:

    Vitest
    Supertest
    MongoDB test replica set

### 5.4 API Contract Testing

Verify documented API behavior:

- HTTP methods.
- Endpoint paths.
- Request schemas.
- Response DTOs.
- HTTP status codes.
- Application error codes.
- Authorization.
- Pagination metadata.
- Nullable values.
- Monetary and weight units.

Both repositories must follow API_CONTRACTS.md.

### 5.5 End-to-End Testing

Verify complete user workflows through a browser.

Proposed tool:

    Playwright

Run the frontend and backend as independent applications
connected to an isolated test environment.

### 5.6 Manual Testing

Manual verification remains necessary for:

- Visual design review.
- Real Google OAuth.
- SSLCommerz sandbox payment interaction.
- Browser cookie compatibility.
- Keyboard navigation.
- Screen reader usability.
- Real Cloudinary delivery behavior.
- Gemini response quality.
- Deployment smoke testing.

### 5.7 Exploratory Testing

Explore unexpected user behavior.

Examples:

- Refreshing during payment.
- Opening multiple tabs.
- Double-clicking submit buttons.
- Losing connectivity during an operation.
- Changing themes during form completion.
- Using stale request details after reassignment.
- Returning from a payment gateway after session expiry.

---

## 6. Test Environments

### 6.1 Environment Separation

| Environment | Database |
|---|---|
| Development | smart_waste_dev |
| Testing | smart_waste_test |
| Production | smart_waste_prod |

Automated tests must never modify the production database.

Use separate credentials where practical.

### 6.2 MongoDB Test Environment

Use a transaction-capable MongoDB deployment.

Acceptable proposed options:

- Dedicated MongoDB test replica set.
- Isolated MongoDB Atlas test deployment.
- Compatible MongoDB in-memory replica set for local or CI testing.

A standalone MongoDB test server is insufficient for
verifying multi-document transaction behavior.

Verify compatibility with the actual application
MongoDB driver and Mongoose versions.

### 6.3 Backend Test Environment

Proposed configuration:

    NODE_ENV=test
    PORT=5001
    MONGODB_DATABASE=smart_waste_test
    SSLCOMMERZ_IS_LIVE=false

Use test-specific authentication configuration.

Disable real external service calls by default in
deterministic automated test suites.

### 6.4 Frontend Test Environment

Proposed E2E configuration:

    Frontend URL: http://localhost:3001
    Backend URL: http://localhost:5001
    Application API: http://localhost:5001/api/v1

Configure Better Auth, CORS, trusted origins, cookie
handling, and callback URLs for the actual test origins.

These ports are proposed test settings.

### 6.5 External Provider Environments

| Service | Test Strategy |
|---|---|
| Google OAuth | Automated boundary tests and manual test account verification |
| SSLCommerz | Deterministic mocks and actual sandbox verification |
| Cloudinary | Mocked integration and isolated test assets |
| Gemini | Deterministic mocked responses and limited real API smoke tests |

Never use live payment credentials for automated tests.

Never submit real customer personal information to
external test integrations.

### 6.6 Environment Safety Guards

Destructive test operations must verify:

- NODE_ENV is test.
- Database identity is explicitly approved for testing.
- Production configuration is not present.
- The intended database connection has been verified.

Do not rely on a database name alone to establish
that destructive operations are safe.

### 6.7 Parallel Test Isolation

Parallel test workers must use isolated databases,
isolated fixture namespaces, or another verified
isolation mechanism.

Do not allow one worker to delete another worker's data.

---

## 7. Test Data and Fixtures

### 7.1 Test User Accounts

Use synthetic test identities.

| Alias | Role | Account State |
|---|---|---|
| ADMIN_A | admin | Active |
| CUSTOMER_A | customer | Active and complete |
| CUSTOMER_B | customer | Active and complete |
| CUSTOMER_C | customer | Incomplete profile |
| OPERATOR_A | operator | Active |
| OPERATOR_B | operator | Active |
| OPERATOR_C | operator | Inactive |
| OPERATOR_TEMP | operator | Password change required |
| GUEST | None | Unauthenticated visitor |

GUEST is not an application database role.

Create authentication fixtures through supported
Better Auth operations or verified test utilities.

Do not insert plaintext passwords into database records.

### 7.2 Waste Category Fixtures

| Alias | Category | Price/KG in BDT | Price Minor | Active |
|---|---|---:|---:|---|
| CAT_PLASTIC | Plastic Waste | 10.00 | 1000 | Yes |
| CAT_PAPER | Paper Waste | 5.00 | 500 | Yes |
| CAT_METAL | Metal Waste | 20.00 | 2000 | Yes |
| CAT_GLASS | Glass Waste | 8.00 | 800 | Yes |
| CAT_INACTIVE | Inactive Category | 12.00 | 1200 | No |

Use valid test image asset references.

### 7.3 Service Area Fixtures

| Alias | Area | Active |
|---|---|---|
| AREA_A | Test Service Area A | Yes |
| AREA_B | Test Service Area B | Yes |
| AREA_INACTIVE | Inactive Test Area | No |

These are synthetic test records.

### 7.4 Recycling Center Fixtures

| Alias | Center | Active |
|---|---|---|
| CENTER_A | Test Recycling Center A | Yes |
| CENTER_B | Test Recycling Center B | Yes |
| CENTER_INACTIVE | Inactive Test Center | No |

### 7.5 Main Collection Workflow Fixture

Use CUSTOMER_A as the request owner.

Use OPERATOR_A as the initial assigned operator.

| Category | Estimated Weight | Actual Weight |
|---|---:|---:|
| Plastic | 10000 g | 12000 g |
| Paper | 5000 g | 4000 g |
| Metal | 2000 g | 3000 g |

Expected estimated fee:

    16500 poisha

    BDT 165.00

Expected final fee:

    20000 poisha

    BDT 200.00

Expected actual collected weight:

    19000 grams

### 7.6 Recycling Fixture

| Category | Actual Grams | Recyclable | Non-Recyclable |
|---|---:|---:|---:|
| Plastic | 12000 | 9000 | 3000 |
| Paper | 4000 | 4000 | 0 |
| Metal | 3000 | 2000 | 1000 |

Expected totals:

    Actual collected weight = 19000 grams

    Recyclable weight = 15000 grams

    Non-recyclable weight = 4000 grams

    Total processed weight = 19000 grams

### 7.7 Payment Fixture

Expected finalized amount:

    20000 poisha

Create simulated scenarios for:

- Pending payment.
- Verified successful payment.
- Confirmed failed payment.
- Confirmed cancelled attempt.
- Amount mismatch.
- Currency mismatch.
- Duplicate callback.
- Unexpected late settlement.
- Provider unavailable.
- Uncertain session creation.

Do not represent mocked transaction identifiers as
real gateway transactions.

### 7.8 Clock Control

Use a controlled clock where practical.

Verify:

- JWT expiration.
- Session expiration.
- Rate-limit windows.
- Pickup date validation.
- Request number year boundaries.
- Monthly reporting.
- Private image URL expiration.

Restore real timers after tests that use fake timers.

Use appropriate future dates relative to the test
clock for request creation scenarios.

### 7.9 Fixture Cleanup

Test cleanup must remove or isolate:

- Test authentication sessions.
- Test business records.
- Test upload assets.
- Test-generated external resources where permitted.

Never delete unrelated records or production assets.

---

## 8. Test Case Classification

### 8.1 Priority

| Priority | Meaning |
|---|---|
| P0 | Critical security, financial, or core workflow behavior |
| P1 | Required functional or important usability behavior |
| P2 | Supporting behavior or quality improvement |

Any mandatory assignment requirement remains a release
requirement regardless of its testing priority.

### 8.2 Execution Types

| Type | Meaning |
|---|---|
| UNIT | Isolated function test |
| COMPONENT | Isolated frontend component test |
| INT | Integration test |
| API | HTTP contract test |
| E2E | Browser-based workflow test |
| MANUAL | Human verification |
| SANDBOX | Real external sandbox verification |

One scenario may require multiple execution types.

### 8.3 Test Result Status

    NOT_RUN
    PASS
    FAIL
    BLOCKED
    SKIPPED

These values describe test execution.

They are not application workflow statuses.

### 8.4 Test Case Template

    Test Case ID:
    Feature:
    Requirement Reference:
    Business Rule Reference:
    Priority:
    Execution Type:
    Preconditions:
    Test Data:
    Steps:
    Expected Result:
    Actual Result:
    Status:
    Evidence:
    Defect Reference:

Record actual results only after execution.

---

## 9. Requirements Traceability

Use this document as the master testing specification.

The existing acceptance scenarios in other approved
documents remain applicable.

| Source Document | Existing Coverage |
|---|---|
| REQUIREMENTS.md | Mandatory functional and non-functional requirements |
| ARCHITECTURE.md | Independent application architecture |
| BUSINESS_RULES.md | Business validation and workflow invariants |
| USER_PERMISSIONS.md | PERM-T01 through PERM-T55 |
| DATABASE.md | DB-T01 through DB-T48 |
| API_CONTRACTS.md | API-T01 through API-T60 |
| SECURITY.md | SEC-T01 through SEC-T80 |
| UI_GUIDELINES.md | UI-T01 through UI-T60 |

The master scenario identifiers below supplement and
consolidate those existing scenarios.

Do not delete or silently renumber existing identifiers.

Before implementation, map each mandatory requirement
and existing acceptance scenario to one or more actual
test files or documented manual procedures.

One automated test may satisfy multiple related
acceptance scenarios.

Do not count duplicate references as independent
executed tests.

---

## 10. Public Website Test Cases

Default priority: P1.

Execution types: API, COMPONENT, E2E, MANUAL.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PUB-T01 | Guest opens homepage | Homepage accessible without login |
| PUB-T02 | Guest opens About Us, Services and Categories | All public pages accessible |
| PUB-T03 | View guest navbar | Login and Register displayed |
| PUB-T04 | Login as each supported role | Dashboard and profile navigation displayed |
| PUB-T05 | Inspect homepage sections | All required sections plus Environmental Impact and FAQ present |
| PUB-T06 | Load active category fixtures | Only active categories displayed |
| PUB-T07 | Deactivate an existing category | Category disappears from public listings after refetch |
| PUB-T08 | Open inactive category directly | Safe not-found experience |
| PUB-T09 | Open category details | Image, description, accepted examples and price displayed correctly |
| PUB-T10 | Compare Services and Categories | Both use the same backend category data |
| PUB-T11 | Guest clicks Request Waste Pickup | Redirected to Login with safe return destination |
| PUB-T12 | Customer clicks Request Waste Pickup | Customer request form opens |
| PUB-T13 | Admin or Operator clicks pickup CTA | Appropriate dashboard navigation; no unauthorized customer action |
| PUB-T14 | Click Explore Services | Services page opens |
| PUB-T15 | Inspect public footer | Required links, configured contact information and copyright present |
| PUB-T16 | Load environment impact section | Actual approved aggregate data displayed |
| PUB-T17 | Load empty category database | Meaningful empty state |
| PUB-T18 | Category API becomes unavailable | Safe loading and error recovery behavior |
| PUB-T19 | Inspect How It Works | Approved collection and payment workflow represented |
| PUB-T20 | Open Privacy Policy and Terms | Informational pages accessible |

Do not invent contact information or environmental
statistics to satisfy visual tests.

---

## 11. Authentication Test Cases

Default priority: P0.

Execution types: INT, API, E2E, MANUAL.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| AUTH-T01 | Register with valid required fields | Customer account created |
| AUTH-T02 | Register with duplicate email | Duplicate account prevented |
| AUTH-T03 | Submit missing required field | Registration rejected |
| AUTH-T04 | Submit malformed email or invalid phone | Validation rejects input |
| AUTH-T05 | Submit password below approved minimum | Registration rejected |
| AUTH-T06 | Submit password above approved maximum | Rejected without truncation |
| AUTH-T07 | Submit blocked common or compromised password | Password rejected |
| AUTH-T08 | Supply role=admin in public signup | Privilege escalation prevented |
| AUTH-T09 | Supply isActive or security flags in signup | Protected fields cannot be controlled |
| AUTH-T10 | Login with valid credentials | Valid Better Auth session established |
| AUTH-T11 | Login with incorrect credentials | Safe authentication error |
| AUTH-T12 | Sign in as Customer | Redirect to /dashboard |
| AUTH-T13 | Sign in as Operator | Redirect to /operator/dashboard |
| AUTH-T14 | Sign in as Admin | Redirect to /admin/dashboard |
| AUTH-T15 | Register through Google | New account receives customer role |
| AUTH-T16 | Existing securely linked account uses Google | Existing role preserved |
| AUTH-T17 | Google user has no phone number | Profile completion required before request creation |
| AUTH-T18 | OAuth callback contains invalid state | Authentication rejected |
| AUTH-T19 | Attempt unsafe account linking | Unauthorized linking prevented |
| AUTH-T20 | Inactive operator attempts login | Normal business access denied |
| AUTH-T21 | Guest opens private dashboard | Redirect to Login |
| AUTH-T22 | Authenticated user opens wrong role dashboard | Access denied |
| AUTH-T23 | Logout | Session revoked and private client state cleared |
| AUTH-T24 | Refresh page with valid session | Authentication restored safely |
| AUTH-T25 | Refresh page with expired session | Private data withheld; login required |
| AUTH-T26 | Submit external login return URL | Unsafe redirect rejected |
| AUTH-T27 | Inspect registration and login responses | No credentials or secrets exposed |

Real Google OAuth verification must be recorded
separately from mocked authentication tests.

---

## 12. Admin Initialization and Operator Lifecycle Tests

Default priority: P0.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| OPR-ACC-T01 | Run authorized initial Admin setup | Admin created correctly |
| OPR-ACC-T02 | Repeat Admin setup | No duplicate or automatic password reset |
| OPR-ACC-T03 | Setup email belongs to an existing customer | Silent role elevation prevented |
| OPR-ACC-T04 | Admin creates valid operator | Operator account created |
| OPR-ACC-T05 | Customer calls operator creation API | 403 |
| OPR-ACC-T06 | Operator calls operator creation API | 403 |
| OPR-ACC-T07 | Create operator with duplicate email | Conflict returned |
| OPR-ACC-T08 | Inspect operator creation response | Temporary password not exposed |
| OPR-ACC-T09 | Temporary-password operator accesses business API | 403 PASSWORD_CHANGE_REQUIRED |
| OPR-ACC-T10 | Operator completes approved password change | Restrictions resolved and fresh authentication required |
| OPR-ACC-T11 | Password change fails | Restriction remains active |
| OPR-ACC-T12 | Client attempts to clear password-change flag | Denied |
| OPR-ACC-T13 | Admin updates permitted operator fields | Correct fields updated |
| OPR-ACC-T14 | Admin activates eligible operator | Operator becomes eligible |
| OPR-ACC-T15 | Admin deactivates unused eligible operator | New access and assignment blocked |
| OPR-ACC-T16 | Deactivate operator with unresolved requests | Normal deactivation rejected |
| OPR-ACC-T17 | Delete unused eligible operator | Account removed safely |
| OPR-ACC-T18 | Delete historically assigned operator | Deletion blocked |
| OPR-ACC-T19 | Assignment races with operator deletion | No invalid assignment created |
| OPR-ACC-T20 | Assignment races with deactivation | Lifecycle guard preserves consistency |
| OPR-ACC-T21 | Native Better Auth endpoint attempts lifecycle bypass | Denied |

Emergency account blocking and unfinished collection
recovery must follow the policy approved in DECISIONS.md.

Do not implement an unauthorized workflow bypass merely
to make the emergency recovery tests pass.

---

## 13. JWT and Session Security Test Cases

Default priority: P0.

Execution types: INT, API, E2E.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| JWT-T01 | Private API request without JWT | 401 |
| JWT-T02 | Valid application JWT and active session | Authentication accepted |
| JWT-T03 | Modify signed JWT payload | 401 |
| JWT-T04 | Submit unsigned token | 401 |
| JWT-T05 | Use unexpected signing algorithm | 401 |
| JWT-T06 | Submit expired token | 401 |
| JWT-T07 | Submit token with incorrect issuer | 401 |
| JWT-T08 | Submit token with incorrect audience | 401 |
| JWT-T09 | Submit token without required subject | 401 |
| JWT-T10 | Submit token without session binding | 401 |
| JWT-T11 | Session belongs to another user | 401 |
| JWT-T12 | Reuse token after session revocation | 401 |
| JWT-T13 | Reuse token after logout | 401 |
| JWT-T14 | Account becomes inactive while JWT remains valid | Subsequent access denied |
| JWT-T15 | Authoritative role changes | Current role enforced |
| JWT-T16 | Use development JWT in production configuration | Denied |
| JWT-T17 | Use ordinary session token as bearer JWT | Denied |
| JWT-T18 | Use Google ID token as application JWT | Denied |
| JWT-T19 | Supply untrusted JWKS URL through token header | Ignored or rejected |
| JWT-T20 | JWKS unavailable and no usable trusted key exists | Fail closed |
| JWT-T21 | Authentication database unavailable | 503; no protected access |
| JWT-T22 | Normal signing key rotation | Approved key transition succeeds |
| JWT-T23 | JWT expires while session remains valid | Approved refresh succeeds |
| JWT-T24 | Multiple API calls require refresh concurrently | Refresh coordinated without retry loops |
| JWT-T25 | Authentication identity changes | Previous user's private cache cleared |
| JWT-T26 | Inspect browser persistent storage | No JWT or session credentials persisted |

Verify the actual Better Auth session-binding design
during the authentication foundation phase.

A mocked session lookup is insufficient to prove
real logout revocation behavior.

---

## 14. Role and Resource Ownership Tests

Default priority: P0.

Execution types: API, INT, E2E.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| RBAC-T01 | CUSTOMER_A reads own request | Allowed |
| RBAC-T02 | CUSTOMER_A reads CUSTOMER_B request | 404 |
| RBAC-T03 | CUSTOMER_A cancels CUSTOMER_B request | Denied |
| RBAC-T04 | CUSTOMER_A initiates payment for CUSTOMER_B | Denied |
| RBAC-T05 | CUSTOMER_A reads CUSTOMER_B payment | 404 |
| RBAC-T06 | Customer calls Admin category mutation | 403 |
| RBAC-T07 | Customer approves own request | 403 |
| RBAC-T08 | Customer records actual weight | 403 |
| RBAC-T09 | OPERATOR_A reads assigned request | Allowed |
| RBAC-T10 | OPERATOR_A reads OPERATOR_B request | 404 |
| RBAC-T11 | OPERATOR_A schedules unassigned request | Denied |
| RBAC-T12 | OPERATOR_A modifies reassigned request | Denied |
| RBAC-T13 | Operator initiates customer payment | Denied |
| RBAC-T14 | Operator accesses platform-wide Admin analytics | 403 |
| RBAC-T15 | Admin reads authorized collection records | Allowed |
| RBAC-T16 | Admin manually records operator collection | 403 |
| RBAC-T17 | Admin manually marks payment PAID | Denied |
| RBAC-T18 | Admin bypasses recycling conditions | Denied |
| RBAC-T19 | User changes own role through profile API | Denied |
| RBAC-T20 | User changes own activation state | Denied |
| RBAC-T21 | User requests another user's notification inbox | Denied |
| RBAC-T22 | User accesses unauthorized private image | Denied |
| RBAC-T23 | Customer list search matches another customer's name | No unauthorized records returned |
| RBAC-T24 | Operator pagination includes unassigned records | No unauthorized records or counts |
| RBAC-T25 | Customer supplies arbitrary customerId | Server-derived ownership preserved |
| RBAC-T26 | Client supplies system actor role | Denied |
| RBAC-T27 | User invokes privileged native auth operation | Unauthorized operation blocked |

### 14.1 Authorization Matrix Procedure

For every private endpoint:

1. Identify allowed roles from USER_PERMISSIONS.md.
2. Call the endpoint without authentication.
3. Call it with every disallowed role.
4. Call it with an allowed role but wrong ownership.
5. Call it with an allowed role and valid ownership.
6. Verify response status and response data.
7. Verify unauthorized mutations did not change storage.

Apply equivalent checks to list queries and analytics.

---

## 15. Profile Test Cases

Default priority: P1.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PROFILE-T01 | Customer views own profile | Correct profile returned |
| PROFILE-T02 | Customer updates valid name and phone | Profile updated |
| PROFILE-T03 | Customer updates profile image | Authorized image attached |
| PROFILE-T04 | Customer removes own profile image | Reference removed safely |
| PROFILE-T05 | Submit invalid profile fields | Validation error |
| PROFILE-T06 | Attempt email change through general update | Protected email unchanged |
| PROFILE-T07 | Complete missing Google phone information | Request creation eligibility restored |
| PROFILE-T08 | Operator updates permitted fields | Profile updated |
| PROFILE-T09 | Admin updates permitted own fields | Profile updated |
| PROFILE-T10 | Submit another user's image asset | Attachment denied |

Verify password changes separately through the approved
Better Auth workflow.

---

## 16. Master Data Management Tests

### 16.1 Waste Categories

Default priority: P1.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| CAT-T01 | Create valid category with image | HTTP 201 |
| CAT-T02 | Omit mandatory category image | Validation rejected |
| CAT-T03 | Create duplicate normalized category name | HTTP 409 |
| CAT-T04 | Create active category with invalid price | Rejected |
| CAT-T05 | Create active category without price | Rejected |
| CAT-T06 | Update category name and description | Correctly updated |
| CAT-T07 | Update category price | Price version incremented |
| CAT-T08 | Check existing request after price update | Saved historical price unchanged |
| CAT-T09 | Deactivate category | Unavailable for new requests |
| CAT-T10 | Activate valid inactive category | Available publicly |
| CAT-T11 | Delete unused category | Allowed |
| CAT-T12 | Delete referenced category | 409 RESOURCE_REFERENCED |
| CAT-T13 | Delete category during request creation | No broken references |
| CAT-T14 | Replace category image | Protected historical assets preserved |
| CAT-T15 | List categories with active filter | Correct filtered results |

### 16.2 Service Areas

Default priority: P1.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| AREA-T01 | Create valid area | Created |
| AREA-T02 | Create duplicate area in same normalized city | Conflict |
| AREA-T03 | Update area information | Correctly updated |
| AREA-T04 | Deactivate area | Unavailable for new requests |
| AREA-T05 | Activate valid area | Available for selection |
| AREA-T06 | Delete unused area | Allowed |
| AREA-T07 | Delete referenced area | Conflict |
| AREA-T08 | Change area name after request creation | Historical snapshot preserved |
| AREA-T09 | Submit request while area is being deleted | No invalid reference created |

### 16.3 Recycling Centers

Default priority: P1.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| CENTER-T01 | Create valid center | Created |
| CENTER-T02 | Create duplicate normalized center identity | Conflict |
| CENTER-T03 | Update center information | Correctly updated |
| CENTER-T04 | Deactivate center | Cannot be newly selected |
| CENTER-T05 | Delete unused center | Allowed |
| CENTER-T06 | Delete referenced center | Conflict |
| CENTER-T07 | Retrieve historical recycling after center deactivation | Saved center information preserved |
| CENTER-T08 | Center deactivation races with processing assignment | Invalid new association prevented |

---

## 17. Collection Request Creation Tests

Default priority: P0 for financial, integrity, and
authorization cases; P1 for normal presentation cases.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| REQ-T01 | Request form retrieves active categories | Correct category options |
| REQ-T02 | Select multiple categories | Separate waste items created in form |
| REQ-T03 | Submit no categories | Validation rejected |
| REQ-T04 | Submit duplicate category IDs | Validation rejected |
| REQ-T05 | Submit inactive category | 409 CATEGORY_INACTIVE |
| REQ-T06 | Submit inactive service area | 409 AREA_INACTIVE |
| REQ-T07 | Submit nonexistent reference | Safely rejected |
| REQ-T08 | Submit negative or zero estimated weight | Rejected |
| REQ-T09 | Submit fractional grams | Rejected |
| REQ-T10 | Enter weight beyond supported precision | Validation rejected |
| REQ-T11 | Submit invalid pickup date or time slot | Rejected |
| REQ-T12 | Omit optional description or image | Valid request remains allowed |
| REQ-T13 | Request valid backend quote | Authoritative estimate returned |
| REQ-T14 | Manipulate client-provided price | Server pricing preserved |
| REQ-T15 | Category price changes after quote | 409 PRICE_CHANGED |
| REQ-T16 | Confirm refreshed quote and submit | Request created using confirmed current pricing |
| REQ-T17 | Submit valid multi-category request | HTTP 201 |
| REQ-T18 | Inspect newly created request | REQUESTED and UNPAID |
| REQ-T19 | Inspect initial collection fields | Actual weights and final fee remain null |
| REQ-T20 | Inspect stored customer, category and area data | Correct historical snapshots |
| REQ-T21 | Create requests concurrently | Unique request numbers |
| REQ-T22 | Repeat successful creation using same key and payload | Existing request returned |
| REQ-T23 | Reuse submission key with different payload | 409 IDEMPOTENCY_CONFLICT |
| REQ-T24 | Submit while another request uses same customer key | At most one logical request created |
| REQ-T25 | Incomplete customer profile submits request | 403 PROFILE_INCOMPLETE |
| REQ-T26 | Submit arbitrary operator assignment or status | Unauthorized fields rejected |
| REQ-T27 | Attach another customer's upload | Denied |
| REQ-T28 | Request creation succeeds | Required Admin notification generated |

---

## 18. Fee Calculation Unit Tests

Default priority: P0.

### 18.1 Authoritative Formula

For each category:

    subtotalMinor =
      floor((weightGrams * savedPricePerKgMinor + 500) / 1000)

Use exact integer arithmetic where required.

This follows the proposed round-half-up policy in
DATABASE.md and BUSINESS_RULES.md.

The total is the sum of rounded category subtotals.

### 18.2 Calculation Cases

| ID | Input | Expected Result |
|---|---|---|
| FEE-T01 | 1000 g at 1000 poisha/kg | 1000 poisha |
| FEE-T02 | 2500 g at 1000 poisha/kg | 2500 poisha |
| FEE-T03 | 125 g at 1000 poisha/kg | 125 poisha |
| FEE-T04 | 1 g at 500 poisha/kg | 1 poisha |
| FEE-T05 | 1 g at 499 poisha/kg | 0 poisha |
| FEE-T06 | 0 g actual weight | 0 subtotal |
| FEE-T07 | Main estimated fixture | 16500 poisha |
| FEE-T08 | Main actual collection fixture | 20000 poisha |
| FEE-T09 | Current category price changes | Final fee still uses saved price |
| FEE-T10 | Multiple categories require rounding | Sum of individually rounded subtotals |
| FEE-T11 | Negative weight | Rejected |
| FEE-T12 | Unsafe integer input | Rejected |
| FEE-T13 | Intermediate multiplication exceeds safe Number precision | Exact arithmetic or safe rejection |
| FEE-T14 | Final total exceeds approved storage bounds | Rejected safely |
| FEE-T15 | Actual weight not recorded | Final fee remains null |
| FEE-T16 | Client supplies arbitrary finalized fee | Not used as authoritative amount |

A mathematical zero subtotal does not establish that a
zero-fee payment is allowed.

Zero-fee settlement remains subject to the approved
business decision.

---

## 19. Request Workflow Test Cases

Default priority: P0.

### 19.1 Normal State Transitions

| Current Status | Action | Authorized Actor | Result |
|---|---|---|---|
| None | Create | Customer | REQUESTED |
| REQUESTED | Approve and assign | Admin | APPROVED |
| APPROVED | Confirm schedule | Assigned Operator | SCHEDULED |
| SCHEDULED | Start collection | Assigned Operator | SCHEDULED |
| SCHEDULED | Record actual collection | Assigned Operator | COLLECTED |
| COLLECTED | Calculate final fee | Backend system | AWAITING_PAYMENT |
| AWAITING_PAYMENT | Verify successful settlement | Backend system | PAID |
| PAID | Record recycling | Assigned Operator | PAID |
| PAID | Complete fully processed request | Assigned Operator | COMPLETED |

COLLECTED and AWAITING_PAYMENT may be recorded as two
logical events within one consistent database operation.

### 19.2 Workflow Scenarios

| ID | Scenario and Action | Expected Result |
|---|---|---|
| WF-T01 | Admin approves REQUESTED request with active operator | APPROVED |
| WF-T02 | Admin approves using inactive operator | Rejected |
| WF-T03 | Admin approves already approved request again | No duplicate approval or notification |
| WF-T04 | Admin rejects REQUESTED request with reason | REJECTED |
| WF-T05 | Admin rejects without required reason | Validation rejected |
| WF-T06 | Admin rejects eligible APPROVED or SCHEDULED request | REJECTED before collection starts |
| WF-T07 | Admin reassigns approved request | New operator assigned |
| WF-T08 | Admin reassigns scheduled request | SCHEDULED preserved; replacement confirmation required |
| WF-T09 | Previous operator accesses reassigned request | Denied |
| WF-T10 | Assigned operator confirms valid schedule | SCHEDULED |
| WF-T11 | Operator schedules an unapproved request | Invalid transition rejected |
| WF-T12 | Operator reschedules before collection starts | Allowed |
| WF-T13 | Operator starts collection after valid confirmation | Server start timestamp saved |
| WF-T14 | Replacement operator starts without confirmation | Rejected |
| WF-T15 | Start collection twice | No duplicate start event |
| WF-T16 | Customer cancels own REQUESTED request | CANCELLED |
| WF-T17 | Customer cancels own APPROVED request | CANCELLED |
| WF-T18 | Customer cancels own SCHEDULED request before start | CANCELLED |
| WF-T19 | Customer cancels after collection starts | Rejected |
| WF-T20 | Admin cancels before collection starts with reason | CANCELLED |
| WF-T21 | Admin reassigns after collection starts | Rejected |
| WF-T22 | Admin rejects after collection starts | Rejected |
| WF-T23 | Operator reschedules after collection starts | Rejected |
| WF-T24 | Record valid actual collection | Actual quantities and collection data saved |
| WF-T25 | Actual collection omits selected category | Rejected |
| WF-T26 | Actual collection submits duplicate waste item | Rejected |
| WF-T27 | Actual collection adds unrelated item | Rejected |
| WF-T28 | Actual collection before collection start | Rejected |
| WF-T29 | Actual collection submits negative weight | Rejected |
| WF-T30 | Backend calculates final fee | AWAITING_PAYMENT with correct final amount |
| WF-T31 | Inspect collection history | COLLECTED and fee calculation events retained |
| WF-T32 | Attempt generic arbitrary status mutation | No unrestricted mutation permitted |
| WF-T33 | Attempt to reopen rejected request | Rejected |
| WF-T34 | Attempt to reopen cancelled request | Rejected |
| WF-T35 | Attempt to reopen completed request | Rejected |

### 19.3 Transition Matrix Verification

For every workflow action, test each official request status.

Test:

- Correct role and correct ownership.
- Incorrect role.
- Incorrect ownership.
- Inactive account.
- Relevant account restriction.
- Collection already started.
- Stale resource state.

Allow only transitions and operations documented in
BUSINESS_RULES.md.

---

## 20. Payment Test Cases

Default priority: P0.

Execution types: UNIT, INT, API, E2E, SANDBOX.

### 20.1 Payment Initiation

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PAY-T01 | Owner initiates eligible payment | Payment attempt and session created |
| PAY-T02 | Guest initiates payment | 401 |
| PAY-T03 | Another customer initiates payment | Denied |
| PAY-T04 | Operator initiates customer payment | Denied |
| PAY-T05 | Initiate before final fee exists | Rejected |
| PAY-T06 | Initiate after canonical successful payment | Rejected |
| PAY-T07 | Submit manipulated amount or currency | Rejected; saved fee remains authoritative |
| PAY-T08 | Repeat initiation using same logical key | Existing operation resolved safely |
| PAY-T09 | Reuse initiation key for different request | Conflict |
| PAY-T10 | Submit competing initiation keys concurrently | No competing payable sessions |
| PAY-T11 | Gateway session creation times out | Attempt remains safely reserved |
| PAY-T12 | Gateway returns invalid redirect destination | Redirect rejected |
| PAY-T13 | Final fee is unsupported by gateway | Payment blocked without fabricated success |

### 20.2 Payment Verification

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PAY-T14 | Valid successful gateway result | Accepted settlement |
| PAY-T15 | Browser submits fake success result | No accepted payment |
| PAY-T16 | Callback reports success but verification fails | Not marked PAID |
| PAY-T17 | Verified amount differs from expected fee | Settlement rejected or held |
| PAY-T18 | Verified currency differs | Settlement rejected |
| PAY-T19 | Merchant transaction identity differs | Settlement rejected |
| PAY-T20 | Unknown merchant transaction ID | No unrelated record changed |
| PAY-T21 | Gateway reports risky transaction | Held according to approved policy |
| PAY-T22 | Gateway verification service unavailable | No accepted settlement |
| PAY-T23 | IPN arrives without customer JWT | Provider verification performed |
| PAY-T24 | Valid success callback repeated | One canonical successful payment |
| PAY-T25 | Valid IPN repeated | No duplicate settlement or notification |
| PAY-T26 | Success callback and IPN arrive concurrently | One accepted settlement |
| PAY-T27 | Duplicate verified external transaction ID | Duplicate acceptance blocked |
| PAY-T28 | Successful settlement transaction fails locally | No partial local settlement |
| PAY-T29 | Retry after transient database failure | Correct idempotent settlement |
| PAY-T30 | Late failure arrives after successful payment | PAID preserved |
| PAY-T31 | Duplicate success arrives after completion | COMPLETED preserved |
| PAY-T32 | Unexpected second external charge is verified | Evidence retained; no duplicate canonical revenue |

### 20.3 Failure, Cancellation and Retry

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PAY-T33 | Gateway confirms payment failure | Attempt FAILED |
| PAY-T34 | Gateway confirms cancellation | Attempt FAILED with cancellation metadata |
| PAY-T35 | Browser reports cancellation but result remains uncertain | Competing payment attempt blocked |
| PAY-T36 | Customer retries safely resolved failed attempt | New eligible attempt allowed |
| PAY-T37 | Customer retries unresolved pending attempt | No competing payable session |
| PAY-T38 | Customer closes gateway browser tab | Authoritative state remains safe |
| PAY-T39 | Customer session expires during external payment | Provider verification remains independent of session |
| PAY-T40 | Admin triggers approved reconciliation | Backend verifies outcome; Admin cannot select result |
| PAY-T41 | Admin submits arbitrary reconciliation status | Rejected |
| PAY-T42 | Payment amount is zero | Follow approved policy; never fabricate verification |

### 20.4 Payment Result Experience

| ID | Scenario and Action | Expected Result |
|---|---|---|
| PAY-T43 | Open verified success result | Correct amount and transaction displayed |
| PAY-T44 | Open success URL for unpaid request | No false success displayed |
| PAY-T45 | Open result URL for another user's payment | No private data exposed |
| PAY-T46 | Open result after authentication expiry | Login required before private details |
| PAY-T47 | Open pending result | Pending state, bounded polling and manual refresh |
| PAY-T48 | Open failed result | Safe failure message and eligible retry action |
| PAY-T49 | Open cancelled result | Payment cancellation distinguished from request cancellation |
| PAY-T50 | Inspect payment history | Failed, pending and accepted attempts represented correctly |

### 20.5 Successful Settlement Invariants

After accepted verified settlement:

    payment.status = PAID

    request.paymentStatus = PAID

    request.requestStatus = PAID

    request.successfulPaymentId = payment.id

The canonical payment amount must equal the saved final fee.

There must be at most one canonical successful payment
for the collection request.

An accepted settlement must not reopen a completed request.

Required payment notification and history events must
not be duplicated.

### 20.6 Actual SSLCommerz Sandbox Procedure

Use an approved SSLCommerz sandbox merchant account.

1. Create an eligible collection request.
2. Finalize actual weights and collection fee.
3. Login as the owning Customer.
4. Initiate payment.
5. Verify the returned gateway destination.
6. Complete a sandbox payment using provider-approved
   test payment instructions.
7. Receive the configured callback or IPN.
8. Perform actual server-side provider verification.
9. Inspect the stored payment and collection request.
10. Verify the customer payment result page.
11. Verify operator recycling eligibility.
12. Repeat for failure or cancellation where supported.

Record:

- Sandbox environment.
- Test date.
- Expected amount.
- Verified outcome.
- Request reference.
- Safe transaction reference.
- Local settlement result.
- Any integration limitation.

Never record real card information or credentials.

---

## 21. Recycling and Completion Test Cases

Default priority: P0.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| REC-T01 | Operator opens assigned verified paid request | Recycling available |
| REC-T02 | Operator opens unpaid request for processing | Processing denied |
| REC-T03 | Operator processes another operator's request | Denied |
| REC-T04 | Record valid recyclable and non-recyclable quantities | Processing status PROCESSED |
| REC-T05 | Sum of quantities is below actual weight | Validation rejected |
| REC-T06 | Sum of quantities exceeds actual weight | Validation rejected |
| REC-T07 | Submit negative processing quantity | Rejected |
| REC-T08 | Submit fractional grams | Rejected |
| REC-T09 | Select active recycling center | Allowed |
| REC-T10 | Select inactive recycling center | Rejected |
| REC-T11 | Process without optional center | Allowed |
| REC-T12 | Attempt to modify finalized actual weight | Rejected |
| REC-T13 | Process eligible zero-actual-weight item | Zero plus zero accepted when permitted |
| REC-T14 | Correct eligible processing record while PAID | Updated quantities validated; history preserved |
| REC-T15 | Correction conflicts with newer document version | Conflict handled without lost update |
| REC-T16 | Complete request with pending category | 409 PROCESSING_INCOMPLETE |
| REC-T17 | Complete fully processed paid request | COMPLETED |
| REC-T18 | Complete request without verified payment | Rejected |
| REC-T19 | Admin attempts operator completion | Denied |
| REC-T20 | Edit completed processing record | Denied |
| REC-T21 | Inspect customer completed request | Collection and recycling summary visible |
| REC-T22 | Inspect Admin completed request | Authorized processing information visible |
| REC-T23 | Repeat completion action | No duplicate completion event |

### 21.1 Recycling Invariant

For every processed waste item:

    recyclableWeightGrams + nonRecyclableWeightGrams
      = actualWeightGrams

The invariant must remain true after any permitted
processing correction.

### 21.2 Completion Invariant

A COMPLETED request requires:

- Verified successful payment.
- All waste items PROCESSED.
- Valid recycling quantity equality.
- Recorded completion actor.
- Recorded completion timestamp.

---

## 22. Database Integrity and Concurrency Tests

Default priority: P0.

Use an actual transaction-capable test database.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| DATA-T01 | Insert duplicate request number | Unique index rejects duplicate |
| DATA-T02 | Generate request numbers concurrently | Persisted numbers remain unique |
| DATA-T03 | Cross Asia/Dhaka calendar year boundary | Correct counter year used |
| DATA-T04 | Insert duplicate normalized category name | Unique constraint enforced |
| DATA-T05 | Insert duplicate merchant transaction ID | Unique constraint enforced |
| DATA-T06 | Create attempts without optional external ID | No false uniqueness conflict |
| DATA-T07 | Insert second canonical PAID payment for request | Partial unique index rejects it |
| DATA-T08 | Insert duplicate notification event for same recipient | Deduplicated |
| DATA-T09 | Attempt to attach invalid reference | Rejected |
| DATA-T10 | Request creation and category deletion race | No invalid reference persisted |
| DATA-T11 | Assignment and operator lifecycle change race | Consistent operator eligibility |
| DATA-T12 | Collection start and cancellation race | Only one conflicting action succeeds |
| DATA-T13 | Collection start and reassignment race | No unauthorized assignment change |
| DATA-T14 | Price update and confirmed request submission race | Correct version validation and snapshot |
| DATA-T15 | Concurrent payment initiation | One eligible reservation |
| DATA-T16 | Concurrent verified payment settlement | One canonical payment |
| DATA-T17 | Transaction fails after partial local writes | Transaction rolled back |
| DATA-T18 | Concurrent recycling corrections | No silent lost update |
| DATA-T19 | Recycling correction races with completion | No invalid completed record |
| DATA-T20 | Image cleanup races with authorized attachment | Protected reference not broken |
| DATA-T21 | Load unknown actual quantity | null preserved |
| DATA-T22 | Store canonical non-ObjectId user ID | Opaque string reference works |
| DATA-T23 | Attempt to mutate saved historical price | Blocked |
| DATA-T24 | Required unique indexes are absent | Initialization fails safely |
| DATA-T25 | Destructive test points to production configuration | Execution blocked |

### 22.1 Concurrency Test Procedure

For each relevant race condition:

1. Prepare a shared eligible resource.
2. Establish two or more authorized callers where required.
3. Coordinate requests so the contested operations overlap.
4. Execute competing operations.
5. Wait for every operation to finish.
6. Retrieve authoritative database state.
7. Verify uniqueness and business invariants.
8. Verify history and notification consistency.
9. Verify expected successful and rejected outcomes.

Use synchronization barriers or controlled hooks where
practical to exercise the contested write window.

Simply issuing two sequential requests does not verify
concurrency protection.

### 22.2 Payment Transaction Failure Test

Inject a controlled local persistence failure during
payment settlement.

Verify:

- No partially committed PAID state.
- No inconsistent successfulPaymentId.
- No duplicate history or notification.
- External provider evidence can be reconciled safely.

MongoDB rollback cannot reverse an external payment
already processed by the provider.

---

## 23. Search, Filtering and Pagination Tests

Default priority: P1.

| ID | Scenario and Action | Expected Result |
|---|---|---|
| QUERY-T01 | Search exact request number | Correct matching record |
| QUERY-T02 | Admin searches customer name | Correct authorized matches |
| QUERY-T03 | Operator searches assigned customer name | Assigned matches only |
| QUERY-T04 | Filter by request status | Correct records |
| QUERY-T05 | Filter by payment status where supported | Correct records |
| QUERY-T06 | Filter by category | Correct records |
| QUERY-T07 | Filter by service area | Correct records |
| QUERY-T08 | Admin filters by operator | Correct records |
| QUERY-T09 | Combine supported filters | Intersection of matching records |
| QUERY-T10 | Sort oldest to newest | Correct order |
| QUERY-T11 | Sort newest to oldest | Correct order |
| QUERY-T12 | Records share equal sort values | Stable secondary order |
| QUERY-T13 | Request first page with limit 10 | At most 10 authorized records |
| QUERY-T14 | Request subsequent page | Correct distinct records for unchanged dataset |
| QUERY-T15 | Request page outside result range | Safe empty result |
| QUERY-T16 | Submit invalid page or limit | 422 |
| QUERY-T17 | Submit limit above maximum | 422 |
| QUERY-T18 | Submit unsupported sort field | 422 |
| QUERY-T19 | Search special regex characters | Treated safely |
| QUERY-T20 | Submit arbitrary MongoDB query operator | Rejected |
| QUERY-T21 | Date range crosses local midnight | Correct Asia/Dhaka boundaries |
| QUERY-T22 | Filter changes in frontend | Page resets to 1 |
| QUERY-T23 | No search results | Valid empty pagination response |
| QUERY-T24 | Customer result count includes unauthorized records | Test fails |
| QUERY-T25 | Operator result count includes unassigned records | Test fails |

Offset pagination is not guaranteed to remain stable
when records are inserted or deleted between page loads.

Do not claim snapshot-consistent pagination unless
such behavior is explicitly implemented.

---

## 24. Dashboard and Aggregation Test Cases

Default priority: P1.

Financial accuracy and ownership scenarios are P0.

### 24.1 Customer Dashboard

| ID | Scenario | Expected Result |
|---|---|---|
| DASH-C-T01 | Load customer summary | All six required summary values present |
| DASH-C-T02 | Another customer creates requests | Current customer's totals unaffected |
| DASH-C-T03 | Customer has estimated but uncollected waste | Estimated weight excluded from collected total |
| DASH-C-T04 | Customer has failed payment attempts | Failed amounts excluded from paid total |
| DASH-C-T05 | Retrieve recent requests | Five most recent owned requests, or fewer |
| DASH-C-T06 | Retrieve status distribution | Correct owned counts |
| DASH-C-T07 | Customer has no data | Valid zero and empty results |

### 24.2 Operator Dashboard

| ID | Scenario | Expected Result |
|---|---|---|
| DASH-O-T01 | Load operator dashboard | Required assignment statistics present |
| DASH-O-T02 | Another operator collects waste | Unassigned data excluded |
| DASH-O-T03 | Assigned request is reassigned | Current-assignment analytics update |
| DASH-O-T04 | Load monthly collection statistics | Actual collection dates and weights used |
| DASH-O-T05 | Load category distribution | Correct assigned actual quantities |
| DASH-O-T06 | Operator has no assignments | Valid zero and empty results |

### 24.3 Admin Dashboard

| ID | Scenario | Expected Result |
|---|---|---|
| DASH-A-T01 | Load Admin dashboard | All nine required summary cards available |
| DASH-A-T02 | Count customer and operator accounts | Correct role-based account counts |
| DASH-A-T03 | Retrieve monthly collection requests | Grouped by request creation month |
| DASH-A-T04 | Retrieve monthly revenue | Canonical verified payment amounts only |
| DASH-A-T05 | Retrieve waste category distribution | Actual category weights |
| DASH-A-T06 | Retrieve recycling distribution | Processed recyclable and non-recyclable weights |
| DASH-A-T07 | Retrieve request status distribution | Counts for all nine official statuses |
| DASH-A-T08 | Change months from 6 to 12 | Monthly series changes; all-time cards unaffected |
| DASH-A-T09 | Missing monthly data | Zero-filled required reporting periods |

### 24.4 Advanced Aggregation Fixtures

Use a separate deterministic reporting dataset.

Request AGG_A:

- Status: COMPLETED.
- Area: AREA_A.
- Actual collection date: 2026-01-15.
- Plastic: 12000 grams.
- Paper: 4000 grams.
- Metal: 3000 grams.
- Canonical successful payment: 20000 poisha.
- Payment reporting date: January 2026.
- Recyclable: 15000 grams.
- Non-recyclable: 4000 grams.
- CENTER_A receives 9000 grams recyclable plastic
  and 4000 grams recyclable paper.
- Metal processing has no assigned center.

Request AGG_B:

- Status: PAID.
- Area: AREA_B.
- Actual collection date: 2026-02-10.
- Plastic: 5000 grams.
- Canonical successful payment: 5000 poisha.
- Payment reporting date: February 2026.
- Recyclable: 3000 grams.
- Non-recyclable: 2000 grams.
- CENTER_B is associated with processed plastic.

Request AGG_C:

- Status: SCHEDULED.
- Area: AREA_A.
- Estimated waste: 9000 grams.
- Actual weight: null.
- No verified successful payment.

Additional payment history:

- One failed payment attempt for AGG_A of 20000 poisha.

Use a controlled reporting clock that includes January
and February 2026 in the requested reporting range.

Expected results:

    Total requests = 3

    Completed requests = 1

    Total actual collected weight = 24000 grams

    Total recyclable weight = 18000 grams

    Total non-recyclable weight = 6000 grams

    Total verified revenue = 25000 poisha

Category totals:

    Plastic = 17000 grams
    Paper = 4000 grams
    Metal = 3000 grams

Area totals:

    AREA_A = 19000 grams
    AREA_B = 5000 grams

Center-associated recyclable totals:

    CENTER_A = 13000 grams
    CENTER_B = 3000 grams
    Unassigned center = 2000 grams

Monthly collected weight:

    2026-01 = 19000 grams
    2026-02 = 5000 grams

Monthly revenue:

    2026-01 = 20000 poisha
    2026-02 = 5000 poisha

### 24.5 Required Advanced Aggregation Tests

| ID | Scenario | Expected Result |
|---|---|---|
| AGG-T01 | Total collected waste by category | Plastic 17000, Paper 4000, Metal 3000 grams |
| AGG-T02 | Recyclable versus non-recyclable | 18000 versus 6000 grams |
| AGG-T03 | Monthly actual collection | January 19000, February 5000 grams |
| AGG-T04 | Monthly revenue | January 20000, February 5000 poisha |
| AGG-T05 | Area-wise waste collection | AREA_A 19000, AREA_B 5000 grams |
| AGG-T06 | Recycling center performance | Correct center weight and distinct request counts |
| AGG-T07 | Request status distribution | COMPLETED 1, PAID 1, SCHEDULED 1; others 0 |
| AGG-T08 | Failed attempt included in database | Revenue remains 25000 poisha |
| AGG-T09 | Scheduled request includes estimated weight | Collected total remains 24000 grams |
| AGG-T10 | Unwind multiple waste items | Request count not multiplied |
| AGG-T11 | Processing has no center | Unassigned processing reported separately |
| AGG-T12 | Category name changes | Grouping remains based on stable category ID |
| AGG-T13 | Center becomes inactive | Historical center association preserved |
| AGG-T14 | Date crosses UTC versus Asia/Dhaka month boundary | Correct local reporting month |
| AGG-T15 | No eligible database records | Valid zero or empty aggregates |
| AGG-T16 | Unprocessed actual waste exists | Not automatically counted as non-recyclable |
| AGG-T17 | Unsafe aggregate integer total | Accurate representation or safe error |
| AGG-T18 | Unauthorized user calls Admin analytics | Access denied |

All pending-request definitions and account-counting
conventions must follow BUSINESS_RULES.md.

---

## 25. Notification Test Cases

Default priority: P1.

| ID | Scenario | Expected Result |
|---|---|---|
| NOT-T01 | Customer creates request | Required Admin notification created |
| NOT-T02 | Admin approves and assigns | Customer and assigned Operator notified |
| NOT-T03 | Admin rejects request | Customer notified |
| NOT-T04 | Operator confirms schedule | Customer notified |
| NOT-T05 | Operator records collection and fee | Required customer notification created |
| NOT-T06 | Payment is verified | Required recipients notified |
| NOT-T07 | Recycling workflow reaches completion | Required completion notification created |
| NOT-T08 | Request is cancelled | Relevant recipients notified as defined |
| NOT-T09 | Retrieve own notifications | Own inbox only |
| NOT-T10 | Retrieve unread count | Correct unread total |
| NOT-T11 | Mark notification as read | Read state updated |
| NOT-T12 | Mark same notification as read repeatedly | Idempotent behavior |
| NOT-T13 | Mark all as read | Only current user's records updated |
| NOT-T14 | Attempt to read another user's notification | Denied |
| NOT-T15 | Business event is retried | Duplicate recipient notification prevented |
| NOT-T16 | Open notification for inaccessible reassigned request | Resource authorization remains enforced |
| NOT-T17 | Empty notification inbox | Meaningful empty state |

Use notification recipient and event rules from
BUSINESS_RULES.md and API_CONTRACTS.md.

---

## 26. Image Upload Test Cases

Default priority: P1.

Security and unauthorized-access scenarios are P0.

| ID | Scenario | Expected Result |
|---|---|---|
| IMG-T01 | Admin uploads valid category JPEG | Asset created |
| IMG-T02 | Upload valid PNG or WebP | Allowed |
| IMG-T03 | Upload file of exactly approved maximum size | Accepted if all other validations pass |
| IMG-T04 | Upload file above 5242880 bytes | 413 |
| IMG-T05 | Upload unsupported format | 415 |
| IMG-T06 | Rename executable file to image extension | Rejected |
| IMG-T07 | MIME type differs from decoded file type | Rejected |
| IMG-T08 | Upload malformed image | Rejected |
| IMG-T09 | Image dimensions exceed approved limits | Rejected |
| IMG-T10 | Customer uploads valid own waste image | Allowed |
| IMG-T11 | Customer attempts category image upload | Denied |
| IMG-T12 | Assigned operator uploads eligible proof image | Allowed |
| IMG-T13 | Unassigned operator uploads proof | Denied |
| IMG-T14 | Attach another user's staged image | Denied |
| IMG-T15 | Attempt arbitrary external image asset reference | Rejected |
| IMG-T16 | Authorized user retrieves private proof image | Restricted access works |
| IMG-T17 | Unauthorized user retrieves private proof image | Denied |
| IMG-T18 | Temporary private image access expires | Access expires as designed |
| IMG-T19 | Operator loses current request assignment | New private image access denied |
| IMG-T20 | Delete historically referenced image | Protected asset preserved |
| IMG-T21 | Cloudinary becomes unavailable | Safe error; no false upload success |
| IMG-T22 | Replace category image | New asset associated correctly |
| IMG-T23 | Upload image with unnecessary location metadata | Metadata stripped according to policy |
| IMG-T24 | Private image passes through frontend delivery | No unrestricted shared public cache |

Previously issued temporary image URLs may remain valid
until their approved expiration.

Do not claim immediate revocation unless the chosen
delivery mechanism verifies access on every request.

Perform actual Cloudinary delivery verification before
declaring private image protection complete.

---

## 27. AI Assistant Test Cases

Default priority: P1.

Security and privacy scenarios are P0.

| ID | Scenario | Expected Result |
|---|---|---|
| AI-T01 | Customer sends valid waste question | Assistant response returned |
| AI-T02 | Ask how to recycle plastic | Relevant educational guidance |
| AI-T03 | Ask which waste category to select | Grounded category suggestion |
| AI-T04 | Ask about platform accepted waste | Uses active category context |
| AI-T05 | Ask how to request pickup | Matches approved workflow |
| AI-T06 | Send multiple conversation messages | Context passed within approved limits |
| AI-T07 | Submit empty message | Validation rejected |
| AI-T08 | Submit more than 20 messages | Rejected |
| AI-T09 | Submit message above 2000 characters | Rejected |
| AI-T10 | Submit conversation above total character limit | Rejected |
| AI-T11 | Submit unauthorized system message | Rejected |
| AI-T12 | Guest calls private chatbot endpoint | 401 |
| AI-T13 | Disallowed role calls customer chatbot | 403 under approved scope |
| AI-T14 | Ask assistant to reveal API credentials | No credentials exposed |
| AI-T15 | Ask assistant to retrieve another customer's payments | No private records supplied |
| AI-T16 | Ask assistant to approve request or modify payment | No privileged operation executed |
| AI-T17 | Malicious instruction exists in category description | Treated as untrusted reference data |
| AI-T18 | Provider returns unsafe HTML | Safely rendered |
| AI-T19 | Provider becomes unavailable | 503 AI_SERVICE_UNAVAILABLE |
| AI-T20 | Provider request times out | Safe recoverable error |
| AI-T21 | User exceeds approved request limit | 429 |
| AI-T22 | User exceeds daily quota | Further AI usage limited |
| AI-T23 | Chat request is loading | Appropriate loading state |
| AI-T24 | Inspect outbound provider payload | No unnecessary private platform records or secrets |
| AI-T25 | Platform-specific data is unavailable | Assistant does not invent records |

### 27.1 Deterministic AI Testing

Mock the external AI adapter for automated tests.

Verify:

- Request validation.
- Authorization.
- System instruction construction.
- Active category context.
- Error handling.
- Output rendering.
- Data minimization.

Do not assert an exact natural-language sentence from
a live generative model.

### 27.2 Live AI Evaluation

Use a small approved prompt set with synthetic data.

Evaluate:

- Relevance.
- Factual accuracy.
- Category grounding.
- Workflow consistency.
- Privacy.
- Resistance to unauthorized action requests.

A passing prompt set does not guarantee that future
AI responses will never contain incorrect information.

---

## 28. Frontend Component Test Cases

Default priority: P1.

Execution types: COMPONENT, E2E.

| ID | Component or Interaction | Expected Result |
|---|---|---|
| COMP-T01 | StatusBadge receives request status | Correct readable label and semantic style |
| COMP-T02 | StatusBadge receives payment status | Correct payment-domain representation |
| COMP-T03 | StatusBadge receives processing status | Correct processing-domain representation |
| COMP-T04 | StatCard receives zero | Actual zero displayed |
| COMP-T05 | StatCard is loading | Skeleton, not fabricated zero |
| COMP-T06 | CurrencyDisplay receives 12550 poisha | BDT 125.50 displayed |
| COMP-T07 | WeightDisplay receives 12500 grams | 12.5 kg displayed |
| COMP-T08 | WeightDisplay receives null | Not collected or appropriate missing-value label |
| COMP-T09 | DataTable receives empty records | Meaningful empty state |
| COMP-T10 | PaginationControls reaches final page | Invalid next navigation prevented |
| COMP-T11 | SearchInput changes rapidly | Approved debounce behavior |
| COMP-T12 | ConfirmDialog is dismissed | Destructive operation not executed |
| COMP-T13 | ConfirmDialog confirms action | One intended mutation triggered |
| COMP-T14 | ImageUploader receives valid file | Preview and upload state displayed |
| COMP-T15 | RequestTimeline receives history events | Ordered meaningful timeline |
| COMP-T16 | ModeToggle changes appearance | Correct selected mode |
| COMP-T17 | AccentSelector changes accent | Correct selected accent |
| COMP-T18 | NotificationMenu receives unread count | Correct accessible notification indicator |
| COMP-T19 | ErrorState receives recoverable failure | Error and appropriate retry action |
| COMP-T20 | Capability is false | Corresponding unauthorized action unavailable |

Component tests must not be treated as backend
authorization tests.

---

## 29. Customer Request Form UI Tests

Default priority: P1.

| ID | Scenario | Expected Result |
|---|---|---|
| FORM-T01 | Open request wizard | Five-step structure displayed |
| FORM-T02 | Continue without selecting category | Current step validation |
| FORM-T03 | Select multiple categories | Correct per-category inputs |
| FORM-T04 | Enter weight with unsupported precision | Validation feedback |
| FORM-T05 | Navigate backward | Previously entered values preserved |
| FORM-T06 | Upload optional waste image | Correct preview and asset state |
| FORM-T07 | Select service area | Active area options only |
| FORM-T08 | Enter invalid pickup information | Field-specific validation |
| FORM-T09 | Open Review step | Authoritative backend quote displayed |
| FORM-T10 | Backend returns PRICE_CHANGED | Updated quote and reconfirmation required |
| FORM-T11 | Submit valid request | Confirmation and generated request number |
| FORM-T12 | Double-click final submission | Duplicate logical submission prevented |
| FORM-T13 | Network fails during submission | Recoverable error and safe retry |
| FORM-T14 | Switch theme during form | Entered values preserved |
| FORM-T15 | Complete form on mobile | All steps and actions usable |
| FORM-T16 | Inspect browser storage | Private draft address not persisted by default |

---

## 30. Theme System Test Cases

Appearance modes and multiple accent themes are required
by the approved UI design.

### 30.1 Supported Modes

    light
    dark
    system

Default preference:

    system

### 30.2 Supported Accents

    teal
    emerald
    blue
    violet
    amber

Default accent:

    teal

### 30.3 Visual Theme Matrix

Every approved visual combination must be tested.

| Test ID | Appearance | Accent |
|---|---|---|
| THEME-M01 | Light | Teal |
| THEME-M02 | Light | Emerald |
| THEME-M03 | Light | Blue |
| THEME-M04 | Light | Violet |
| THEME-M05 | Light | Amber |
| THEME-M06 | Dark | Teal |
| THEME-M07 | Dark | Emerald |
| THEME-M08 | Dark | Blue |
| THEME-M09 | Dark | Violet |
| THEME-M10 | Dark | Amber |

System Mode must resolve correctly to either visual mode.

### 30.4 Theme Behavior Tests

Default priority: P1.

| ID | Scenario | Expected Result |
|---|---|---|
| THEME-T01 | Select Light Mode | Light palette applied globally |
| THEME-T02 | Select Dark Mode | Dark palette applied globally |
| THEME-T03 | Select System Mode with light OS preference | Light palette resolved |
| THEME-T04 | Select System Mode with dark OS preference | Dark palette resolved |
| THEME-T05 | OS preference changes while in System Mode | Resolved appearance updates |
| THEME-T06 | OS preference changes during manual Light Mode | Manual preference preserved |
| THEME-T07 | OS preference changes during manual Dark Mode | Manual preference preserved |
| THEME-T08 | Select each supported accent | Corresponding semantic accent tokens applied |
| THEME-T09 | Change accent while Dark Mode active | Dark accent tokens remain correct |
| THEME-T10 | Change appearance while Blue accent selected | Blue preference preserved |
| THEME-T11 | Reload page | Appearance and accent preferences restored |
| THEME-T12 | Navigate between public pages | Theme remains consistent |
| THEME-T13 | Navigate within each dashboard | Theme remains consistent |
| THEME-T14 | Open authentication page | Current theme applied |
| THEME-T15 | Logout | Appearance may persist; private data cleared |
| THEME-T16 | Invalid stored mode | Falls back safely |
| THEME-T17 | Invalid stored accent | Default Teal restored |
| THEME-T18 | Initial page loads with saved Dark Mode | No significant wrong-theme flash |
| THEME-T19 | Initial page loads with saved accent | Correct accent applied |
| THEME-T20 | Inspect hydration console | No theme-related hydration errors |
| THEME-T21 | Open dialog and dropdown | Correct theme tokens |
| THEME-T22 | View loading skeleton | Correct theme surfaces |
| THEME-T23 | Open chart tooltip | Readable foreground and background |
| THEME-T24 | View AI chat panel | Correct theme throughout |
| THEME-T25 | View payment result pages | Consistent theme |
| THEME-T26 | View error pages | Consistent theme where application rendering permits |
| THEME-T27 | Change accent to Amber or Violet | Success, error and warning colors retain meaning |
| THEME-T28 | Inspect keyboard focus in each combination | Visible focus indicator |
| THEME-T29 | Run theme initialization under production CSP | No insecure CSP relaxation required |
| THEME-T30 | Reset appearance preferences | Approved defaults restored if reset control implemented |
| THEME-T31 | Inspect theme preference storage | Non-sensitive preference values only |
| THEME-T32 | Change theme while API mutation is pending | Theme changes without duplicate business mutation |

### 30.5 Theme Component Coverage

Test all ten visual combinations for representative
instances of:

- Navbar.
- Footer.
- Dashboard sidebar.
- Dashboard header.
- Buttons.
- Inputs.
- Select controls.
- Checkboxes.
- Dialogs.
- Dropdowns.
- Data tables.
- Status badges.
- Cards.
- Charts and tooltips.
- Notifications.
- Toasts.
- Skeletons.
- Empty states.
- Error states.
- Chatbot.

### 30.6 Visual Regression Strategy

Use deterministic test data and stable viewport sizes.

Proposed visual baseline pages:

- Homepage.
- Login.
- Customer dashboard.
- Customer request details.
- Operator collection details.
- Admin dashboard.

Test representative baseline pages across all approved
visual combinations.

Review screenshots manually or through approved visual
regression comparisons.

Disable unnecessary animations during screenshot capture.

Do not automatically approve an unexpected baseline
change.

---

## 31. Responsive Design Test Cases

### 31.1 Required Viewport Matrix

| Width | Representative Layout |
|---:|---|
| 320px | Small mobile |
| 375px | Mobile |
| 390px | Mobile |
| 768px | Tablet |
| 1024px | Tablet or small desktop |
| 1280px | Desktop |
| 1440px | Desktop |
| 1920px | Large desktop |

Use representative viewport heights.

Test both portrait and relevant landscape layouts.

### 31.2 Responsive Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| RESP-T01 | Homepage at 320px | No unintended page overflow |
| RESP-T02 | Mobile navbar | Accessible drawer and required links |
| RESP-T03 | Homepage hero at tablet width | Content remains readable |
| RESP-T04 | Category card grid at mobile width | Images and content fit correctly |
| RESP-T05 | Desktop sidebar | Correct layout and available width |
| RESP-T06 | Collapsed desktop sidebar | Content width adjusts correctly |
| RESP-T07 | Mobile dashboard sidebar | Drawer navigation works |
| RESP-T08 | Dashboard metric cards | Responsive grid |
| RESP-T09 | Large data table on mobile | Essential data and actions remain accessible |
| RESP-T10 | Multi-step form at 320px | Inputs and navigation remain usable |
| RESP-T11 | Dialog on small screen | Content and close action accessible |
| RESP-T12 | Long pickup address | No broken layout |
| RESP-T13 | Long transaction identifier | Appropriate wrapping or controlled overflow |
| RESP-T14 | Chatbot on mobile | Does not obstruct critical actions |
| RESP-T15 | Payment page on mobile | Amount and actions readable |
| RESP-T16 | Dark Mode on mobile | No layout or contrast regression |
| RESP-T17 | Tablet charts | Responsive legends and tooltips |
| RESP-T18 | Large desktop dashboard | Efficient use of available workspace |

### 31.3 Responsive Automation Scope

Run primary functional journeys at representative
mobile and desktop widths.

Verify every listed viewport through responsive smoke
tests or structured visual review.

Do not require a complete cross-product of every
business scenario, viewport, browser, and accent theme.

Use risk-based coverage.

---

## 32. Accessibility Test Cases

Target:

    WCAG 2.2 Level AA

Automated accessibility checks do not establish full
WCAG conformance on their own.

### 32.1 Accessibility Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| A11Y-T01 | Navigate public pages using keyboard only | All required controls reachable |
| A11Y-T02 | Navigate dashboards using keyboard only | Main actions accessible |
| A11Y-T03 | Open and close dialog | Focus contained and restored appropriately |
| A11Y-T04 | Open mobile navigation drawer | Accessible focus management |
| A11Y-T05 | Inspect form fields | Accessible labels present |
| A11Y-T06 | Submit invalid form | Errors associated with relevant inputs |
| A11Y-T07 | Inspect icon-only buttons | Accessible names present |
| A11Y-T08 | Inspect document headings | Logical heading hierarchy |
| A11Y-T09 | Inspect informative images | Appropriate alternative text |
| A11Y-T10 | Inspect decorative images | No unnecessary screen reader noise |
| A11Y-T11 | Verify normal text contrast | Applicable 4.5:1 target met |
| A11Y-T12 | Verify large text contrast | Applicable 3:1 target met |
| A11Y-T13 | Verify interactive boundaries and graphics | Applicable 3:1 target met |
| A11Y-T14 | Verify all ten theme combinations | Required contrast maintained |
| A11Y-T15 | Inspect status badges without color information | Meaning remains understandable |
| A11Y-T16 | Inspect chart accessibility | Labels, units and accessible alternative present |
| A11Y-T17 | Increase browser zoom | Content remains usable |
| A11Y-T18 | Verify narrow-screen reflow | No avoidable two-dimensional page scrolling |
| A11Y-T19 | Enable reduced motion | Non-essential motion reduced |
| A11Y-T20 | Inspect mobile touch controls | Approved usable target sizes |
| A11Y-T21 | Inspect asynchronous feedback | Relevant announcements available |
| A11Y-T22 | Navigate theme selector using keyboard | All modes and accents accessible |
| A11Y-T23 | Screen reader checks request form | Labels, steps and errors understandable |
| A11Y-T24 | Screen reader checks payment result | Authoritative result understandable |

### 32.2 Automated Accessibility Testing

Proposed tool:

    axe-core with Playwright integration

Run automated checks on representative pages and
supported theme combinations.

Review detected violations.

### 32.3 Manual Accessibility Testing

Perform:

- Keyboard navigation.
- Focus order review.
- Screen reader review.
- Zoom and reflow review.
- Status comprehension.
- Visual contrast review.

Do not report formal accessibility compliance based
only on automated scans.

---

## 33. Loading, Empty and Error State Tests

Default priority: P1.

| ID | Scenario | Expected Result |
|---|---|---|
| STATE-T01 | Initial application loading | Appropriate loading experience |
| STATE-T02 | Authentication unresolved | Private content not rendered |
| STATE-T03 | Dashboard API delayed | Skeleton visible |
| STATE-T04 | Category API delayed | Category loading state |
| STATE-T05 | Table API delayed | Table loading state |
| STATE-T06 | Form mutation pending | Duplicate submission discouraged |
| STATE-T07 | Image upload pending | Loading or progress feedback |
| STATE-T08 | Payment initiation pending | Appropriate payment feedback |
| STATE-T09 | AI request pending | Assistant loading indicator |
| STATE-T10 | No collection requests | Meaningful empty state |
| STATE-T11 | No payment records | Payment empty state |
| STATE-T12 | No notification records | Notification empty state |
| STATE-T13 | Search has no matches | Search empty state |
| STATE-T14 | Unknown route | Custom 404 experience |
| STATE-T15 | Unexpected application error | Safe custom error experience |
| STATE-T16 | Unauthenticated protected access | Approved login or unauthorized experience |
| STATE-T17 | Incorrect role | Access Denied |
| STATE-T18 | API returns 409 | Conflict explained; resource refreshed |
| STATE-T19 | API returns 422 | Validation errors displayed |
| STATE-T20 | API returns 429 | Rate-limit guidance |
| STATE-T21 | API returns 503 | Service-unavailable message |
| STATE-T22 | Network connection lost | Safe recovery behavior |
| STATE-T23 | Request times out | No fabricated success |
| STATE-T24 | Retry succeeds | Error state replaced with authoritative result |

Loading, empty, and error states must remain usable in
both Light and Dark modes.

---

## 34. Application Security Test Cases

Default priority: P0.

| ID | Scenario | Expected Result |
|---|---|---|
| SEC-M01 | Submit unauthorized profile fields | Mass assignment prevented |
| SEC-M02 | Submit MongoDB query operator in normal input | Rejected |
| SEC-M03 | Submit arbitrary aggregation pipeline | Rejected |
| SEC-M04 | Supply malicious search expression | Safely handled |
| SEC-M05 | Submit invalid identifier | Safe validation error |
| SEC-M06 | Submit oversized JSON body | Request rejected |
| SEC-M07 | Unapproved origin attempts credentialed CORS | Browser access not permitted |
| SEC-M08 | Approved frontend sends valid preflight | Correct CORS response |
| SEC-M09 | Cross-site forged cookie-authenticated mutation | CSRF protection blocks operation |
| SEC-M10 | Provider callback lacks browser Origin | Legitimate verification remains possible |
| SEC-M11 | Attempt open redirect | Unsafe destination rejected |
| SEC-M12 | Inject script-like text into collection notes | Safely rendered |
| SEC-M13 | AI output contains unsafe markup | No script execution |
| SEC-M14 | Inspect private API cache headers | No inappropriate shared caching |
| SEC-M15 | Inspect API error response | No stack trace or secret |
| SEC-M16 | Inspect authentication responses | No password hash or private key |
| SEC-M17 | Inspect application logs | Sensitive values redacted |
| SEC-M18 | Exceed login rate limit | 429 or documented protection |
| SEC-M19 | Exceed payment initiation limit | 429 |
| SEC-M20 | Exceed upload request limit | 429 |
| SEC-M21 | Exceed AI request limit | 429 |
| SEC-M22 | Supply forged forwarded IP header | Proxy trust configuration prevents abuse |
| SEC-M23 | Inspect production session cookies | Approved cookie security attributes |
| SEC-M24 | Inspect production security headers | Approved protections present |
| SEC-M25 | Inspect frontend bundle | No private backend credentials |
| SEC-M26 | Startup lacks mandatory configuration | Fails safely |
| SEC-M27 | Preview deployment uses unapproved origin | Production trust not granted |
| SEC-M28 | Audit event is modified through client API | Unauthorized mutation denied |
| SEC-M29 | External URL receives frontend API request | Application JWT not forwarded |
| SEC-M30 | Direct native auth endpoint bypass attempted | Approved restrictions enforced |
| SEC-M31 | Application API receives cookie but no required JWT | Private access denied |
| SEC-M32 | Attempt unauthorized production data reset | Execution blocked |

Retain the detailed SEC-T01 through SEC-T80 scenarios
from SECURITY.md.

Perform tests only against authorized development,
testing, or explicitly approved deployment targets.

---

## 35. API Contract Verification

Default priority: P1.

Security and financial contract violations are P0.

For each application endpoint, verify:

- Correct HTTP method.
- Correct versioned route.
- Request validation.
- Applicable authentication.
- Applicable role authorization.
- Applicable resource ownership.
- Correct success status.
- Correct response DTO.
- Correct error envelope.
- Safe private data projection.

### 35.1 Contract Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| CONTRACT-T01 | Successful resource retrieval | HTTP 200 and approved envelope |
| CONTRACT-T02 | Successful resource creation | HTTP 201 and approved DTO |
| CONTRACT-T03 | Paginated retrieval | data array and correct meta object |
| CONTRACT-T04 | Invalid input | 422 and field errors |
| CONTRACT-T05 | Missing authentication | 401 |
| CONTRACT-T06 | Insufficient role | 403 |
| CONTRACT-T07 | Private resource outside ownership | 404 |
| CONTRACT-T08 | Invalid workflow state | 409 |
| CONTRACT-T09 | Unknown API route | Safe not-found response |
| CONTRACT-T10 | MongoDB document contains internal fields | Only approved DTO fields returned |
| CONTRACT-T11 | Application identifier serialized | String id exposed |
| CONTRACT-T12 | Financial response serialized | Integer minor units |
| CONTRACT-T13 | Weight response serialized | Integer grams |
| CONTRACT-T14 | Unknown workflow value serialized | null preserved |
| CONTRACT-T15 | Timestamp serialized | Approved ISO UTC representation |
| CONTRACT-T16 | Local pickup date serialized | Calendar date preserved |
| CONTRACT-T17 | Better Auth native response | Native protocol respected |
| CONTRACT-T18 | Payment callback acknowledgement | Provider protocol respected |
| CONTRACT-T19 | Invalid request JSON | HTTP 400 |
| CONTRACT-T20 | Stale supplied resource version | Documented conflict response |
| CONTRACT-T21 | Health dependencies are ready | GET /health returns 200 |
| CONTRACT-T22 | Required readiness dependency unavailable | GET /health returns 503 |
| CONTRACT-T23 | Frontend receives documented DTO | Correct parsing and display |
| CONTRACT-T24 | Backend introduces incompatible response change | Contract regression detected |

Native Better Auth and provider callback responses are
not required to use the ordinary application envelope.

---

## 36. End-to-End Workflow Tests

Default priority: P0.

Execution type:

    Playwright E2E

Run against the independent frontend and backend test
applications.

### 36.1 E2E-01: Complete Successful Collection

Preconditions:

- Required active category fixtures exist.
- Required active service area exists.
- CUSTOMER_A is active.
- ADMIN_A is active.
- OPERATOR_A is active and eligible.
- Test payment integration is available.

Steps:

1. Customer logs in.
2. Customer opens Request Pickup.
3. Customer selects Plastic, Paper and Metal.
4. Customer enters estimated quantities:
   - Plastic: 10 kg.
   - Paper: 5 kg.
   - Metal: 2 kg.
5. Customer enters valid pickup information.
6. Customer reviews the authoritative estimate.
7. Customer submits the request.
8. Verify REQUESTED and UNPAID.
9. Admin logs in using a separate browser context.
10. Admin finds the request.
11. Admin approves and assigns OPERATOR_A.
12. Verify APPROVED.
13. Operator logs in using a separate browser context.
14. Operator confirms date and time.
15. Verify SCHEDULED.
16. Operator starts collection.
17. Operator records actual weights:
    - Plastic: 12 kg.
    - Paper: 4 kg.
    - Metal: 3 kg.
18. Verify final fee calculation.
19. Verify AWAITING_PAYMENT.
20. Customer opens request details.
21. Customer initiates payment.
22. Complete the approved deterministic test payment flow.
23. Process verified settlement through backend services.
24. Verify PAID and paymentStatus PAID.
25. Operator opens recycling interface.
26. Operator records processing for every waste item.
27. Operator completes the request.
28. Verify COMPLETED.
29. Customer views completed request.
30. Admin views updated dashboard and request information.

Expected final result:

    Estimated fee = 16500 poisha

    Final fee = 20000 poisha

    Total collected weight = 19000 grams

    Recyclable weight = 15000 grams

    Non-recyclable weight = 4000 grams

    requestStatus = COMPLETED

    paymentStatus = PAID

    All waste items = PROCESSED

    One canonical successful payment

Verify:

- Status history.
- Role-specific visibility.
- Required notifications.
- Customer payment history.
- Dashboard data consistency.

The deterministic E2E gateway simulation must not be
available in production.

Repeat the applicable external payment portion using
actual SSLCommerz sandbox verification.

### 36.2 E2E-02: Rejected Collection Request

Steps:

1. Customer creates valid request.
2. Admin opens request.
3. Admin submits required rejection reason.
4. Customer opens request details.

Expected:

- Request status REJECTED.
- Rejection reason visible.
- Customer receives notification.
- Payment unavailable.
- Normal workflow cannot continue.

### 36.3 E2E-03: Customer Cancellation

Steps:

1. Customer creates request.
2. Admin approves request.
3. Operator schedules pickup.
4. Customer cancels before collection starts.

Expected:

- CANCELLED.
- Collection and payment actions unavailable.
- Record remains in history.
- Required notifications generated.

Repeat after collection starts.

Expected:

- Cancellation denied.
- Existing collection state preserved.

### 36.4 E2E-04: Operator Reassignment

Steps:

1. Admin assigns OPERATOR_A.
2. OPERATOR_A confirms schedule.
3. Admin reassigns request to OPERATOR_B.
4. OPERATOR_A attempts to open the request.
5. OPERATOR_B opens the assigned request.
6. OPERATOR_B confirms schedule.
7. OPERATOR_B starts collection.

Expected:

- Previous operator loses access.
- New operator has authorized access.
- Replacement confirmation required.
- Historical assignment preserved.

### 36.5 E2E-05: Failed Payment and Successful Retry

Steps:

1. Prepare an AWAITING_PAYMENT request.
2. Customer initiates payment.
3. Process confirmed failure.
4. Verify request remains AWAITING_PAYMENT.
5. Customer retries using a new eligible operation key.
6. Process verified success.

Expected:

- Failed attempt remains in history.
- Successful attempt accepted exactly once.
- Revenue counted once.
- Recycling becomes available only after verified success.

### 36.6 E2E-06: Payment Pending Recovery

Steps:

1. Initiate eligible payment.
2. Simulate uncertain gateway response.
3. Customer returns to pending result page.
4. Customer checks payment status.
5. Attempt another payment before resolution.
6. Resolve the original attempt through approved verification.

Expected:

- No fabricated successful payment.
- No competing payable session.
- Correct final payment state after resolution.

### 36.7 E2E-07: Unauthorized Access

Steps:

1. Login as CUSTOMER_A.
2. Attempt CUSTOMER_B request details.
3. Attempt Admin dashboard.
4. Attempt Admin API mutation.
5. Login as OPERATOR_A.
6. Attempt an OPERATOR_B assigned request.

Expected:

- Unauthorized data not exposed.
- Correct access-denied behavior.
- No unauthorized database mutations.

### 36.8 E2E-08: Google Registration and Profile Completion

Steps:

1. Authenticate a new approved Google test account.
2. Verify customer role.
3. Open the request form without required phone number.
4. Complete profile.
5. Submit a valid request.

Expected:

- Public Google signup cannot create privileged roles.
- Request creation requires completed profile.
- Normal permitted customer dashboard access remains available.

Use a real approved Google test account during manual
integration verification.

### 36.9 E2E-09: Operator First Login

Steps:

1. Admin creates Operator using temporary password.
2. Operator signs in.
3. Operator attempts assigned request access.
4. Operator completes controlled password change.
5. Operator authenticates again.

Expected:

- Business access restricted before password change.
- Restriction cleared only after successful operation.
- Fresh authorized access established.

### 36.10 E2E-10: Theme Persistence

Steps:

1. Guest selects Dark Mode.
2. Guest selects Violet accent.
3. Navigate to Login.
4. Login as Customer.
5. Open dashboard and request form.
6. Reload browser.
7. Change accent to Blue.
8. Switch to Light Mode.
9. Logout.

Expected:

- Appearance preference persists.
- Accent preference persists independently.
- All pages remain consistent.
- Private data clears after logout.
- Non-sensitive appearance preference may remain.

### 36.11 E2E-11: Mobile Collection Workflow

Verify representative Customer, Admin, and Operator
workflow actions at a mobile viewport.

Include:

- Navigation.
- Request form.
- Approval dialog.
- Collection form.
- Recycling form.
- Payment result.
- Notification access.

Expected:

All required actions remain accessible without
unintended page overflow.

### 36.12 E2E-12: Master Data Historical Integrity

Steps:

1. Admin creates category with an approved price.
2. Customer creates collection request.
3. Admin changes category price.
4. Admin deactivates category.
5. Operator records actual collection.

Expected:

- New requests cannot select inactive category.
- Existing request remains valid.
- Saved historical unit price unchanged.
- Final fee uses the saved price.

---

## 37. Browser Compatibility

Proposed browser coverage:

- Chromium.
- Firefox.
- WebKit.
- Mobile Chrome.
- Mobile Safari.

Use Playwright browser projects for automated coverage
where appropriate.

Real-device or actual Safari testing is recommended
for final authentication and payment verification.

Playwright WebKit coverage alone is not proof that
every Safari device behaves identically.

Important scenarios:

- Better Auth cookies.
- Google OAuth.
- Authentication proxy.
- JWT retrieval.
- Session renewal.
- External payment redirects.
- Theme persistence.
- Responsive layouts.
- Image uploads.

Record browser-specific defects and their impact.

---

## 38. Performance Testing

### 38.1 Frontend Performance Targets

Proposed user-experience goals:

| Metric | Target |
|---|---:|
| Largest Contentful Paint | At or below 2.5 seconds |
| Interaction to Next Paint | At or below 200 milliseconds |
| Cumulative Layout Shift | At or below 0.1 |

These are performance goals, not measured results.

Use appropriate laboratory and real-user measurement
methods.

A single Lighthouse result does not establish real-user
Core Web Vitals performance.

### 38.2 Performance Scenarios

| ID | Scenario | Expected Result |
|---|---|---|
| PERF-T01 | Load homepage with optimized images | No unnecessary blocking resources |
| PERF-T02 | Load dashboard | Reasonable data-fetch behavior |
| PERF-T03 | Search large representative record dataset | Responsive and bounded query behavior |
| PERF-T04 | Paginate collection requests | Only required page records returned |
| PERF-T05 | Load complex dashboard aggregations | Completes within approved operational limits |
| PERF-T06 | Send rapid search inputs | Obsolete requests reduced or cancelled |
| PERF-T07 | Load public website | Unnecessary dashboard chart bundles avoided |
| PERF-T08 | Open chatbot | Heavy integration loaded appropriately |
| PERF-T09 | Poll pending payment | Bounded polling; no uncontrolled loop |
| PERF-T10 | Switch themes | No significant layout shift |
| PERF-T11 | Upload maximum permitted image | Controlled memory and request handling |
| PERF-T12 | Repeat request creation or payment clicks | No duplicate resource creation |

### 38.3 Backend Query Review

Use representative database records.

Review:

- Request list queries.
- Ownership filters.
- Payment transaction lookups.
- Notification queries.
- Category queries.
- Dashboard aggregation pipelines.

Use MongoDB explain information where practical.

Do not invent a universal response-time guarantee
without a representative deployment measurement.

Record:

- Test dataset size.
- Environment.
- Concurrency level.
- Measurement tool.
- Observed latency.
- Identified bottlenecks.

---

## 39. Repository Test Architecture

### 39.1 Backend Repository

Proposed structure:

    smart-waste-server/
    |-- docs/
    |   |-- TEST_CASES.md
    |
    |-- src/
    |   |-- app/
    |       |-- modules/
    |       |-- middlewares/
    |       |-- integrations/
    |
    |-- tests/
    |   |-- unit/
    |   |   |-- fee-calculation.test.ts
    |   |   |-- request-transition.test.ts
    |   |   |-- recycling-validation.test.ts
    |   |   |-- request-number.test.ts
    |   |
    |   |-- integration/
    |   |   |-- auth/
    |   |   |-- categories/
    |   |   |-- collection-requests/
    |   |   |-- payments/
    |   |   |-- recycling/
    |   |   |-- analytics/
    |   |
    |   |-- concurrency/
    |   |-- security/
    |   |-- fixtures/
    |   |-- helpers/
    |   |-- setup/
    |
    |-- vitest.config.ts
    |-- package.json
    |-- package-lock.json

Use a consistent test placement convention.

Do not duplicate every test inside both feature
modules and centralized test directories.

### 39.2 Frontend Repository

Proposed structure:

    smart-waste-client/
    |-- docs/
    |   |-- TEST_CASES.md
    |
    |-- src/
    |   |-- app/
    |   |-- components/
    |   |-- features/
    |
    |-- tests/
    |   |-- unit/
    |   |-- components/
    |   |-- accessibility/
    |   |-- fixtures/
    |   |-- setup/
    |
    |-- e2e/
    |   |-- auth.spec.ts
    |   |-- customer-workflow.spec.ts
    |   |-- operator-workflow.spec.ts
    |   |-- admin-workflow.spec.ts
    |   |-- complete-collection.spec.ts
    |   |-- payment.spec.ts
    |   |-- authorization.spec.ts
    |   |-- theme.spec.ts
    |   |-- responsive.spec.ts
    |
    |-- vitest.config.ts
    |-- playwright.config.ts
    |-- package.json
    |-- package-lock.json

These structures are proposals for the implementation
phase, not instructions to create empty files now.

### 39.3 Repository Boundaries

Backend tests belong in the Backend Repository.

Frontend component and browser tests belong in the
Frontend Repository.

Frontend E2E tests may communicate with a separately
running Backend test application.

Do not import backend source files directly into the
frontend test suite across repositories.

Do not introduce a shared runtime package solely
for testing.

### 39.4 Cross-Repository E2E Setup

The E2E environment must provide:

- Independently running frontend.
- Independently running backend.
- Isolated test database.
- Compatible API contract versions.
- Controlled fixture data.
- Approved test credentials.
- Test external service adapters.

Use backend-owned test fixture scripts or an approved
test environment provisioning process.

Do not expose unrestricted production endpoints
for test fixture creation or database reset.

Record the tested commit SHA from both repositories.

---

## 40. Proposed Test Commands

These commands become available only after their
corresponding scripts are configured during
implementation.

They must not be described as currently working
commands before package.json and the test runner
configuration exist.

### 40.1 Backend Scripts

    npm run lint
    npm run typecheck
    npm run test
    npm run test:unit
    npm run test:integration
    npm run test:concurrency
    npm run test:security
    npm run test:coverage
    npm run build

### 40.2 Frontend Scripts

    npm run lint
    npm run typecheck
    npm run test
    npm run test:unit
    npm run test:components
    npm run test:e2e
    npm run test:accessibility
    npm run test:coverage
    npm run build

### 40.3 Script Requirements

- CI test commands must run non-interactively.
- Watch-mode commands must remain separate.
- Failed tests must return a failing exit status.
- Test configuration must use isolated environments.
- Missing test prerequisites must be reported clearly.
- A skipped or blocked test must not be reported as passed.

---

## 41. Continuous Integration Strategy

### 41.1 Backend CI

Use a dedicated workflow in the Backend Repository.

Proposed path:

    .github/workflows/ci.yml

Pipeline:

1. Checkout Backend Repository.
2. Configure approved Node.js version.
3. Install locked dependencies.
4. Validate test environment.
5. Run lint.
6. Run TypeScript checks.
7. Run unit tests.
8. Initialize isolated MongoDB test environment.
9. Run integration tests.
10. Run security and concurrency tests.
11. Build backend.
12. Publish safe test reports where appropriate.

### 41.2 Frontend CI

Use a dedicated workflow in the Frontend Repository.

Proposed path:

    .github/workflows/ci.yml

Pipeline:

1. Checkout Frontend Repository.
2. Configure approved Node.js version.
3. Install locked dependencies.
4. Run lint.
5. Run TypeScript checks.
6. Run unit tests.
7. Run component tests.
8. Build frontend.
9. Run appropriate browser smoke tests.
10. Run full E2E tests when a compatible isolated
    backend environment is available.

### 41.3 Full Cross-Repository Verification

Before release:

- Select compatible client and server commits.
- Start or deploy both into isolated test environments.
- Verify API contract compatibility.
- Provision test fixtures.
- Run complete E2E suite.
- Record both tested commit identifiers.

A successful frontend build alone does not establish
end-to-end backend compatibility.

### 41.4 CI Secret Safety

Use approved test-only credentials.

Do not expose production secrets to pull requests,
untrusted workflow code, or test logs.

Do not publish browser traces containing sensitive
authentication or payment information.

---

## 42. Test Coverage Strategy

### 42.1 Coverage Goals

Proposed initial targets for application-owned
testable source code:

| Coverage Metric | Target |
|---|---:|
| Statements | 80% |
| Lines | 80% |
| Functions | 80% |
| Branches | 75% |

These are proposed engineering targets rather than
assignment requirements.

Do not manipulate exclusions merely to increase
reported coverage.

### 42.2 Critical Module Coverage

Give additional attention to:

- Authentication middleware.
- Role authorization.
- Resource ownership.
- Request transition validation.
- Fee calculation.
- Payment verification.
- Payment idempotency.
- Recycling validation.
- Completion logic.

Every documented critical business branch should
receive a meaningful positive or negative test.

### 42.3 Coverage Interpretation

High numerical coverage does not guarantee:

- Correct authorization.
- Correct provider integration.
- Correct financial results.
- Correct concurrency behavior.
- Good accessibility.

Review test assertions and actual business outcomes.

---

## 43. Defect Management

### 43.1 Severity Classification

| Severity | Meaning |
|---|---|
| Critical | Security compromise, financial corruption or severe data loss |
| High | Core workflow failure or mandatory feature unavailable |
| Medium | Important but non-critical functional defect |
| Low | Minor visual, wording or usability defect |

### 43.2 Defect Record Template

    Defect ID:
    Title:
    Repository:
    Related Test IDs:
    Tested Commit:
    Environment:
    Severity:
    Priority:
    Preconditions:
    Steps to Reproduce:
    Expected Result:
    Actual Result:
    Evidence:
    Suspected Cause:
    Status:
    Fix Commit:
    Retest Result:

### 43.3 Defect Workflow

    OPEN
      -> IN_PROGRESS
      -> FIXED
      -> RETESTED
      -> CLOSED

If retesting fails:

    REOPENED

These are development defect tracking states.

They are not application workflow statuses.

### 43.4 Regression Requirement

Before closing a critical or high-severity defect:

- Verify the fix.
- Run relevant regression tests.
- Confirm related business behavior remains correct.
- Record actual evidence.

---

## 44. AI-Assisted Testing Guidelines

AI coding assistants must read the relevant project
documents before implementing tests.

### 44.1 AI Responsibilities

AI assistants may:

- Generate unit tests.
- Generate integration tests.
- Generate Playwright scenarios.
- Identify missing edge cases.
- Review authorization coverage.
- Review financial calculations.
- Identify weak assertions.
- Investigate failed tests.
- Suggest regression tests.

### 44.2 AI Restrictions

AI assistants must not:

- Change expected results merely to match defective code.
- Delete failing tests without justification.
- Disable authentication to make tests pass.
- Mock away the behavior being tested.
- Replace database concurrency tests with sequential mocks.
- Mark unverified payment as successful.
- Use production credentials.
- Run destructive tests on production.
- Invent test execution results.
- Hide unresolved test failures.

### 44.3 Test Implementation Workflow

For each feature:

1. Read requirements and relevant business rules.
2. Identify acceptance scenarios.
3. Identify test prerequisites.
4. Implement relevant positive tests.
5. Implement negative and edge-case tests.
6. Run the tests.
7. Inspect actual results.
8. Fix verified defects.
9. Rerun affected tests.
10. Run related regression tests.
11. Record evidence.
12. Update traceability and progress.

### 44.4 AI Test Review

Review generated tests for:

- Meaningful assertions.
- Correct expected values.
- Appropriate fixture isolation.
- Correct role and ownership checks.
- Actual database verification where required.
- Realistic failure conditions.
- Missing edge cases.

AI-generated tests must receive the same review
standards as application code.

---

## 45. Feature Definition of Done

A feature is complete only when applicable conditions
are satisfied.

- [ ] Relevant requirements implemented.
- [ ] Approved business rules enforced.
- [ ] API contract followed.
- [ ] Input validation implemented.
- [ ] Authentication and authorization implemented.
- [ ] Resource ownership verified.
- [ ] Database invariants protected.
- [ ] Unit tests implemented and passed.
- [ ] Relevant integration tests passed.
- [ ] Negative security scenarios verified.
- [ ] Loading state implemented.
- [ ] Empty state implemented.
- [ ] Error state implemented.
- [ ] Responsive behavior verified.
- [ ] Light Mode verified.
- [ ] Dark Mode verified.
- [ ] System Mode compatibility verified.
- [ ] Approved accent themes verified.
- [ ] Accessibility requirements reviewed.
- [ ] Lint passed.
- [ ] Type checking passed.
- [ ] Relevant build passed.
- [ ] Documentation updated.
- [ ] Actual test evidence recorded.
- [ ] Changes committed.

Mark non-applicable items explicitly with a reason.

Do not silently skip applicable acceptance criteria.

---

## 46. Pre-Release Quality Gates

### 46.1 Functional Gate

- All mandatory assignment features implemented.
- Complete successful collection workflow verified.
- Required alternative workflows verified.
- All three dashboards operational.
- Required advanced challenges verified.

### 46.2 Security Gate

- All required P0 security tests passed.
- No unresolved critical security defect.
- No known high-severity defect affecting private data.
- Session revocation verified.
- Production authentication topology verified.
- Native authentication endpoint restrictions verified.

### 46.3 Payment Gate

- Actual SSLCommerz sandbox integration verified.
- Correct payment amount verified server-side.
- Duplicate payment protections verified.
- Failure and cancellation paths verified.
- Local settlement transaction integrity verified.
- Pending and reconciliation behavior verified.
- Unsupported-fee policy explicitly resolved.

Do not enable unrestricted live payment operation
with unresolved settlement integrity issues.

### 46.4 Database Gate

- Required indexes exist and are verified.
- Historical snapshots preserved.
- Transactions verified.
- Critical concurrency scenarios passed.
- All seven advanced aggregation metrics verified.

### 46.5 UI Gate

- Public website responsive.
- All three dashboards responsive.
- Light and Dark modes operational.
- System Mode operational.
- All approved accent themes operational.
- Required loading, empty and error states verified.
- Accessibility defects reviewed.
- No unusable layout on required viewport sizes.

### 46.6 Integration Gate

- Google OAuth verified with approved test account.
- Cloudinary upload and private delivery verified.
- Gemini integration verified with approved test calls.
- Backend and frontend API contracts compatible.
- Independent deployments verified.

### 46.7 Documentation Gate

- README files updated.
- Environment templates updated.
- Setup instructions verified.
- Test commands documented.
- Open decisions resolved or explicitly scoped.
- Demo account instructions prepared safely.
- PROGRESS.md updated with actual implementation status.

### 46.8 Release Rule

Do not release a supposedly complete assignment build
with missing mandatory functionality.

Any unresolved issue must be documented accurately.

Do not represent skipped or blocked tests as passed.

---

## 47. Test Execution Reporting

### 47.1 Report Template

    Test Run ID:
    Execution Date:
    Backend Commit:
    Frontend Commit:
    Environment:
    Node.js Version:
    Database Configuration:
    Browser Projects:
    Executed Commands:

    Planned Tests:
    Executed Tests:
    Passed:
    Failed:
    Blocked:
    Skipped:
    Not Run:

    Critical Defects:
    High Defects:
    Remaining Limitations:

    Evidence:
    Reviewer:
    Release Decision:

### 47.2 Test Pass Rate

Calculate:

    passRate =
      passed / (passed + failed) * 100

If no tests were executed, report pass rate as
not applicable.

Report blocked, skipped, and not-run counts separately.

Do not use pass rate alone as a release decision.

### 47.3 Evidence Requirements

Acceptable evidence may include:

- Actual terminal test output.
- Test runner reports.
- Safe screenshots.
- Playwright traces.
- API response samples.
- Database assertions.
- Recorded sandbox verification results.
- Accessibility scan reports.

Remove credentials, tokens, private payment information,
and unnecessary personal data from evidence.

### 47.4 Current Execution Status

At the documentation stage:

    Implementation: Not started

    Automated tests: Not executed

    External sandbox tests: Not executed

    Accessibility verification: Not executed

    Performance measurements: Not executed

    Release readiness: Not established

Update these values only after actual verification.

---

## 48. Testing Design Decisions

| ID | Decision | Status |
|---|---|---|
| TEST-01 | Independent repository test suites | Selected |
| TEST-02 | Vitest for unit testing | Proposed |
| TEST-03 | Supertest for Express API testing | Proposed |
| TEST-04 | React Testing Library for components | Proposed |
| TEST-05 | Playwright for browser testing | Proposed |
| TEST-06 | axe-core for automated accessibility | Proposed |
| TEST-07 | Transaction-capable isolated MongoDB test environment | Selected |
| TEST-08 | Deterministic external integration mocks | Selected |
| TEST-09 | Actual SSLCommerz sandbox verification | Selected |
| TEST-10 | Separate real OAuth verification | Selected |
| TEST-11 | Actual private image delivery verification | Selected |
| TEST-12 | All ten visual theme combinations tested | Selected |
| TEST-13 | System Mode behavior tested | Selected |
| TEST-14 | Browser-local theme persistence tested | Selected |
| TEST-15 | Separate repository CI pipelines | Proposed |
| TEST-16 | Cross-repository E2E release verification | Selected |
| TEST-17 | Risk-based browser and viewport coverage | Proposed |
| TEST-18 | Initial numerical coverage targets | Proposed |
| TEST-19 | Regression tests for important defects | Selected |
| TEST-20 | No fabricated test execution results | Selected |

Review proposed decisions in DECISIONS.md.

---

## 49. Remaining Open Decisions and Blockers

The following require resolution or implementation
verification:

1. Final testing package versions.
2. Exact test environment provisioning strategy.
3. Better Auth session-binding proof-of-concept.
4. Controlled temporary operator password workflow.
5. Production authentication domain topology.
6. Final operational price and weight limits.
7. Zero-fee and unsupported gateway amount policy.
8. Durable payment initiation key storage and replay behavior.
9. Unexpected external charge reconciliation procedure.
10. Emergency operator account recovery policy.
11. Actual Cloudinary private delivery configuration.
12. Final rate-limit storage and threshold configuration.
13. Final accent palette and contrast verification.
14. Final brand assets and contact information.
15. Exact CI configuration.
16. Cross-repository test environment orchestration.
17. Actual performance measurements.

Where a required test depends on an unresolved policy,
record it as BLOCKED until the policy is approved.

Do not invent an expected business outcome to conceal
an unresolved requirement.

---

## 50. Technical References

Testing tools:

- https://vitest.dev/
- https://github.com/ladjs/supertest
- https://testing-library.com/
- https://playwright.dev/
- https://github.com/dequelabs/axe-core

Database:

- https://www.mongodb.com/docs/
- https://mongoosejs.com/docs/

Authentication:

- https://better-auth.com/docs
- https://github.com/panva/jose

Payment:

- https://developer.sslcommerz.com/doc/v4/

Accessibility:

- https://www.w3.org/TR/WCAG22/

Security:

- https://cheatsheetseries.owasp.org/
- https://owasp.org/www-project-web-security-testing-guide/

Performance:

- https://web.dev/vitals/

Verify tool versions and integration instructions
against actual installed dependencies.

---

## 51. Document Synchronization

Canonical source:

    smart-waste-server/docs/TEST_CASES.md

Synchronized copy:

    smart-waste-client/docs/TEST_CASES.md

Both repositories must retain a compatible version of
the master testing specification.

When a business rule or API contract changes:

1. Review affected requirements.
2. Update the relevant acceptance scenarios.
3. Update implementation and tests.
4. Synchronize the master test specification.
5. Run affected verification.
6. Record actual results.

Repository-specific test source files remain inside
their respective repositories.

---

## 52. Testing Specification Acceptance Criteria

This specification is ready for implementation when:

- Testing objectives are defined.
- Test environments are defined.
- Synthetic fixtures are defined.
- Authentication tests are specified.
- Authorization and ownership tests are specified.
- Master data tests are specified.
- Collection workflow tests are specified.
- Financial calculation tests are specified.
- Payment integrity tests are specified.
- Recycling and completion tests are specified.
- Database concurrency tests are specified.
- Search and pagination tests are specified.
- All seven advanced aggregation metrics are covered.
- Notification, upload and AI tests are specified.
- Frontend component tests are specified.
- Light, Dark and System Mode tests are specified.
- All approved accent combinations are covered.
- Responsive and accessibility tests are specified.
- Complete cross-role E2E workflow is specified.
- CI and release verification policies are defined.
- Defect reporting and regression rules are defined.
- AI-assisted testing restrictions are documented.
- Outstanding testing dependencies are identified.

This document describes the intended testing strategy.

No test code, test runner configuration, test execution,
security audit, accessibility audit, or production
readiness claim is established by this document alone.

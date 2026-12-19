
# Smart Waste Collection & Recycling Platform

## Architecture Decision Records and Engineering Decision Register

- Version: 0.1
- Status: Proposed Consolidated Decision Baseline
- Working Brand: EcoCycle
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Development Method: AI-Assisted Incremental Development
- Current Planning Task: 2.11

---

## 1. Purpose

This document consolidates architectural, technical,
business, security, database, API, UI, testing, and
deployment decisions for the Smart Waste Collection
& Recycling Platform.

It records:

- Mandatory requirements.
- Previously established project decisions.
- Proposed engineering decisions.
- Rejected alternatives.
- Technical verification requirements.
- Cross-document inconsistencies.
- Outstanding business decisions.
- Implementation blockers.
- Decision ownership and approval requirements.

This document must prevent developers and AI coding
assistants from silently changing approved project
behavior.

It does not replace the detailed requirements,
business rules, database design, or API specification.

This document does not establish that any application
feature has been implemented or tested.

---

## 2. Related Documents

Read this document together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- UI_GUIDELINES.md
- TEST_CASES.md
- DEVELOPMENT_PLAN.md
- AGENTS.md, after creation
- PROGRESS.md, after creation

The exact committed local documents must be reviewed
when resolving cross-document inconsistencies.

Earlier conversation drafts may differ from locally
committed versions.

Do not assume a complete file-level audit has already
been performed.

---

## 3. Decision Governance

### 3.1 Decision Status

| Status | Meaning |
|---|---|
| REQUIRED | Explicit assignment or project owner requirement |
| ACCEPTED | Established project baseline |
| PROPOSED | Recommended decision awaiting approval |
| VERIFY_REQUIRED | Selected approach requiring technical verification |
| OPEN | Unresolved decision |
| REJECTED | Alternative not selected |
| SUPERSEDED | Replaced by a later approved decision |

A decision may have an established design direction
while its implementation feasibility remains unverified.

An ACCEPTED decision does not mean implementation
or testing has been completed.

### 3.2 Decision Authority

The project owner has final authority over:

- Project scope.
- Business rules.
- Architecture changes.
- Security policy changes.
- Financial policies.
- External provider selection.
- Branding.
- Deployment.
- Release approval.

AI coding assistants may recommend decisions.

They must not independently approve material scope,
security, or financial changes.

### 3.3 Conflict Resolution

Apply the following order:

1. Explicit mandatory assignment requirements.
2. Explicit project owner requirements.
3. Approved business and security invariants.
4. Approved architecture decisions.
5. Detailed implementation specifications.
6. Proposed engineering preferences.

If mandatory requirements conflict, record the
conflict and request an explicit decision.

Do not resolve conflicts by silently choosing the
most recently edited document.

An approved ADR must identify affected documents
and required synchronization changes.

### 3.4 Approval Procedure

For material decisions:

1. Identify the problem.
2. Review existing requirements.
3. Document alternatives.
4. Evaluate consequences.
5. Obtain project owner approval.
6. Update the decision status.
7. Update affected specifications.
8. Update relevant acceptance tests.
9. Synchronize both repositories.
10. Implement and verify the approved decision.

### 3.5 Decision Record Template

    Decision ID:
    Title:
    Status:
    Context:
    Decision:
    Alternatives:
    Rationale:
    Consequences:
    Affected Documents:
    Implementation Gate:
    Verification Evidence:
    Approved By:
    Approval Date:
    Supersedes:

Preserve stable decision identifiers.

Do not erase historical decisions after they have
been superseded.

---

## 4. Architecture Decisions

### ADR-ARCH-001: Independent Frontend and Backend

Status: REQUIRED

Context:

The project owner explicitly requires completely
independent frontend and backend applications.

Decision:

Use two separate Git repositories:

    smart-waste-client
    smart-waste-server

Both repositories remain inside the local parent
workspace:

    Smart-Waste-Workspace/

Each repository owns its own:

- Git history.
- package.json.
- package-lock.json.
- Dependencies.
- Environment configuration.
- Source code.
- Test configuration.
- CI pipeline.
- Deployment configuration.
- README.md.
- AGENTS.md.

The parent workspace is not an application repository.

Rejected alternatives:

- Monorepo.
- Shared npm workspace.
- Combined Next.js and Express application.
- Direct cross-repository runtime imports.
- Shared root package.json.

Rationale:

Independent application ownership, development,
deployment, and AI agent task boundaries.

Consequences:

API compatibility and shared documentation must
be maintained explicitly.

Affected documents:

- ARCHITECTURE.md
- DEVELOPMENT_PLAN.md
- AGENTS.md

Implementation gate:

All development phases.

---

### ADR-ARCH-002: Feature-Based Application Structure

Status: ACCEPTED

Decision:

Organize the Express application by business modules.

Organize the Next.js application by features,
route groups, and reusable components.

Backend responsibility flow:

    Route
      -> Middleware
      -> Validation
      -> Controller
      -> Service
      -> Persistence
      -> Response

Frontend responsibility flow:

    Page or Component
      -> Feature Hook
      -> API Client
      -> Express REST API

Do not introduce separate network services for every
business module.

A single Express application may contain multiple
internal modules while remaining completely separate
from the frontend application.

Rejected alternatives:

- Microservice per feature.
- Business logic duplicated in Next.js.
- Entire backend implementation inside controllers.

Rationale:

Maintainability without unnecessary infrastructure.

Implementation gate:

Phases 3 and 4.

---

### ADR-ARCH-003: REST API Communication

Status: ACCEPTED

Decision:

Use REST APIs as the primary frontend-backend
communication mechanism.

Application API base path:

    /api/v1

Native authentication base path:

    /api/auth

Health endpoint:

    /health

API_CONTRACTS.md remains the authoritative detailed
endpoint and DTO specification.

Rejected alternatives:

- GraphQL for the initial implementation.
- Direct database access from the frontend.
- Direct imports of backend Mongoose models.

Consequences:

Both repositories must maintain compatible API
contracts.

Implementation gate:

Phases 3 and 4.

---

### ADR-ARCH-004: Independent Application Runtime

Status: ACCEPTED

Decision:

Development defaults:

    Frontend: http://localhost:3000
    Backend: http://localhost:5000

Testing defaults:

    Frontend: http://localhost:3001
    Backend: http://localhost:5001

Run each application independently.

Use environment-configured origins and base URLs.

Do not hardcode localhost into production code.

Consequences:

CORS, OAuth, authentication cookies, and payment
callback configuration must match the environment.

Implementation gate:

Phases 3, 4, 5 and 16.

---

### ADR-ARCH-005: Incremental Vertical Slice Development

Status: ACCEPTED

Decision:

Implement bounded features through:

1. Requirements review.
2. Backend implementation.
3. Backend verification.
4. Frontend implementation.
5. Integrated verification.
6. Code review.
7. Documentation update.
8. Git commit.

Risk-first experiments are allowed before their
complete feature phase.

Do not implement the entire application from a
single unrestricted AI prompt.

Implementation gate:

All development phases.

---

## 5. Technology Stack Decisions

### ADR-TECH-001: Core Technology Stack

Status: ACCEPTED

| Layer | Selected Technology |
|---|---|
| Frontend | Next.js App Router |
| Frontend language | TypeScript |
| Backend | Node.js and Express |
| Backend language | TypeScript |
| Database | MongoDB |
| Business data ODM | Mongoose |
| Authentication | Better Auth |
| Authentication adapter | Better Auth MongoDB adapter |
| JWT issuance | Better Auth JWT plugin |
| JWT verification | jose |
| Styling | Tailwind CSS |
| UI components | ShadCN UI |
| Icons | Lucide React |
| Theme management | next-themes plus accent provider |
| Server state | TanStack Query |
| Forms | React Hook Form |
| Validation | Zod |
| Animation | Motion |
| Charts | Recharts |
| Payment | SSLCommerz |
| Image storage | Cloudinary |
| AI assistant | Gemini |
| Unit testing | Vitest |
| API testing | Supertest |
| Component testing | React Testing Library |
| E2E testing | Playwright |
| Accessibility testing | axe-core and manual review |
| Version control | Git |
| CI | Independent GitHub Actions workflows |

The technologies selected by the assignment remain
mandatory where applicable.

The remaining selections are project engineering
choices and may change only through an approved
decision.

---

### ADR-TECH-002: Dependency Versions

Status: VERIFY_REQUIRED

Decision:

Select a supported Node.js LTS release and compatible
stable package versions during implementation.

Commit dependency lockfiles independently.

Do not invent future version numbers.

Do not upgrade unrelated dependencies during feature
implementation.

Verify:

- Node.js compatibility.
- TypeScript compatibility.
- Express major version.
- Better Auth compatibility.
- MongoDB driver compatibility.
- Mongoose compatibility.
- Next.js and React compatibility.
- Tailwind and ShadCN compatibility.

Implementation gate:

Before each relevant package installation.

---

### ADR-TECH-003: TypeScript and Module Configuration

Status: PROPOSED

Decision:

Use strict TypeScript in both repositories.

Use the frontend module configuration recommended
for the selected Next.js version.

Prefer a consistent modern ESM backend configuration
if all required libraries and test tools support it.

Verify the backend compiler, runtime, development
runner, and production build together.

Do not mix incompatible CommonJS and ESM assumptions.

Rejected alternatives:

- Disabling TypeScript strictness to avoid errors.
- Unnecessary widespread use of any.
- Suppressing type errors without explanation.

Implementation gate:

Tasks 3.1 and 4.1.

---

### ADR-TECH-004: Incremental Dependency Installation

Status: ACCEPTED

Decision:

Install dependencies when the corresponding feature
requires them.

Do not install every anticipated dependency during
initial project setup.

Use the installation sequence in DEVELOPMENT_PLAN.md.

Early technical experiments may introduce temporary
test-only dependencies when justified.

Remove unnecessary experiment dependencies before
merging into the normal application.

---

## 6. Authentication Decisions

### ADR-AUTH-001: Authentication Authority

Status: REQUIRED

Decision:

Better Auth is the only authentication authority.

Use Better Auth for:

- Customer registration.
- Email/password login.
- Google login.
- Session management.
- Credential management.
- JWT issuance.

Use the Better Auth MongoDB adapter for authentication
persistence.

Mongoose manages application business records.

Do not create duplicate credential models.

Rejected alternatives:

- Separate custom password authentication.
- NextAuth as an additional authentication system.
- Manually storing password hashes in business models.
- Firebase as a second identity system.

Implementation gate:

Phase 5.

---

### ADR-AUTH-002: Application Roles

Status: REQUIRED

Decision:

Support exactly three application roles:

    customer
    operator
    admin

Public registration always creates customer accounts.

Only authorized Admin accounts may create Operators.

Initial Admin creation uses an authorized backend
initialization script.

Public users cannot select or change privileged roles.

A guest is not a fourth database role.

Implementation gate:

Phase 5.

---

### ADR-AUTH-003: Google Authentication and Phone Number

Status: ACCEPTED

Decision:

Public Google authentication may create a customer
account without an initial phone number.

The customer must complete required profile information
before creating a collection request.

Other permitted authenticated customer functionality
must remain available.

Existing securely linked users retain their existing
authoritative roles.

Do not automatically link accounts using an
unverified email address.

Implementation gate:

Tasks 5.2, 5.3 and 5.11.

---

### ADR-AUTH-004: Password Policy

Status: PROPOSED

Decision:

Initial password policy:

    Minimum length: 15 characters
    Maximum length: 128 characters

Use Better Auth-managed secure password hashing.

Allow appropriate passphrases.

Reject blocked common or compromised passwords
using a suitable privacy-preserving mechanism.

Do not silently truncate or trim passwords.

Apply the same approved password policy to initial
Admin credentials and temporary Operator credentials.

The exact blocklist implementation must be verified.

Affected documents:

- SECURITY.md
- TEST_CASES.md
- REQUIREMENTS.md, if explicit policy is added

Implementation gate:

Before customer registration and operator creation.

---

### ADR-AUTH-005: Session and Access JWT Separation

Status: ACCEPTED

Decision:

Use database-backed Better Auth sessions for primary
authentication continuity.

Use a separate application access JWT for private
Express business APIs.

Request header:

    Authorization: Bearer <jwt>

The following are not application access JWTs:

- Google ID tokens.
- Ordinary Better Auth session tokens.
- Client-generated tokens.
- Unapproved session-cache tokens.

Access JWTs must remain in browser memory.

Do not persist JWTs in localStorage or sessionStorage.

Implementation gate:

Phase 5.

---

### ADR-AUTH-006: Session-Bound JWT Verification

Status: VERIFY_REQUIRED

Decision:

Use a cryptographically verified application JWT
that identifies its originating Better Auth session.

Conceptual claims:

    sub
    sid
    tokenUse
    iss
    aud
    iat
    exp

The sid claim contains a canonical non-secret
session identifier.

It must not contain the session credential itself.

Express must verify:

- Signature.
- Expected signing algorithm.
- Issuer.
- Audience.
- Expiration.
- Issued-at time.
- Maximum token lifetime.
- Subject.
- Session binding.
- Token purpose.
- Current session validity.
- Current user existence.
- Current account status.
- Current role.

Load the originating session from authoritative
authentication storage.

Do not trust role information merely because it
appears inside a signed token.

Rejected alternatives:

- Decoding JWT without signature verification.
- Trusting stale role claims.
- Long-lived access JWTs without revocation checks.
- Building a second refresh-token system.

Technical verification:

Confirm that the installed Better Auth JWT plugin
supports the required trusted session context.

Confirm canonical session ID mapping.

Verify logout and account deactivation with an
existing previously issued JWT.

If the selected implementation is unsupported,
propose a secure alternative before proceeding.

Do not silently remove immediate subsequent-request
revocation requirements.

Implementation gate:

Tasks 5.4 and 5.5.

---

### ADR-AUTH-007: Authentication Lifetime Baseline

Status: PROPOSED

| Setting | Proposed Value |
|---|---|
| JWT algorithm | EdDSA |
| JWT curve | Ed25519 |
| Access JWT lifetime | 5 minutes |
| Clock tolerance | 5 seconds |
| Session lifetime | 7 days, rolling |
| Session update interval | 24 hours |
| Session cookie cache | Disabled |
| Signing key rotation | 30 days |
| Previous signing key grace period | 1 hour |

These are project-specific proposed values,
not mandatory assignment requirements.

Verify actual package configuration and key rotation
behavior.

Emergency signing-key compromise requires a separate
incident response rather than normal rotation grace.

Implementation gate:

Phase 5.

---

### ADR-AUTH-008: Native Authentication Endpoint Restrictions

Status: ACCEPTED

Decision:

Inventory every enabled Better Auth endpoint.

Prevent unauthorized:

- Role modification.
- Account activation.
- Privileged account creation.
- Impersonation.
- Protected email changes.
- Protected account deletion.
- Security flag modification.

The Better Auth Admin plugin may be considered,
but only when its permissions can be restricted
to the approved application policy.

Do not expose unnecessary native privileged operations.

Implementation gate:

Before enabling public authentication.

---

### ADR-AUTH-009: Initial Admin Creation

Status: ACCEPTED

Decision:

Use an explicitly authorized backend script.

The script must:

- Validate its environment.
- Use supported Better Auth account operations.
- Create the intended Admin safely.
- Avoid duplicate accounts.
- Avoid silent customer role elevation.
- Avoid automatic password reset.
- Avoid credential logging.

Do not expose an initial Admin registration endpoint.

Remove temporary setup secrets after initialization.

Implementation gate:

Task 5.7.

---

### ADR-AUTH-010: Temporary Operator Passwords

Status: VERIFY_REQUIRED

Decision:

Operators created by Admin receive a temporary
password under the proposed first-login policy.

A server-controlled flag identifies accounts
requiring password change.

Before normal business access, the Operator must
successfully complete the approved password-change
workflow.

Clear the restriction only after successful
credential update.

Require appropriate session revocation and fresh
authentication.

If credential update succeeds but restriction
clearing fails, keep the account restricted.

Do not expose an unrestricted clear-flag endpoint.

Technical verification:

Confirm the supported Better Auth server operation
or authentication hook for coordinating this flow.

Implementation gate:

Task 5.12 before operator management release.

---

### ADR-AUTH-011: Optional Authentication Features

Status: PROPOSED

Decision:

The initial assignment baseline does not require:

- Email verification infrastructure.
- Password recovery email infrastructure.
- Multi-factor authentication.
- Advanced device management.

Do not display working-looking controls for features
that have not been implemented.

Never claim email ownership was verified when it
was not verified.

Review additional authentication requirements before
real public production operation.

---

## 7. Authorization and Security Decisions

### ADR-SEC-001: Role and Ownership Enforcement

Status: REQUIRED

Decision:

Apply role-based access control and resource
ownership checks to every relevant private API.

Customer scope:

    customerId = authenticatedUserId

Operator scope:

    operatorId = authenticatedUserId

Operator ownership uses the current assignment.

Admin permissions must be explicitly authorized.

Admin is not an unrestricted business workflow
bypass role.

List queries, counts, aggregations, file access,
and mutations must apply the correct scope.

Implementation gate:

All private features.

---

### ADR-SEC-002: Error and Access Semantics

Status: ACCEPTED

Decision:

Use the documented HTTP status and error contract.

Core distinction:

    401: Authentication missing or invalid
    403: Insufficient permissions or account restriction
    404: Resource unavailable within authorized scope
    409: State or concurrency conflict
    422: Input validation failure
    429: Rate limit exceeded
    503: Required dependency unavailable

The exact error code and response shape must follow
API_CONTRACTS.md.

Private resources belonging to another user should
not expose unnecessary existence information.

Frontend behavior:

- Guest accessing protected pages: Login.
- Authenticated user with wrong role: Access Denied.
- Inactive or restricted account: appropriate
  restricted-access experience.

Do not redirect every authorization failure to Login.

---

### ADR-SEC-003: Authentication Deployment Topology

Status: VERIFY_REQUIRED

Decision:

Keep authentication ownership in the independent
Express backend.

Preferred production topology:

- Frontend and backend under compatible same-site
  domains when available.

Alternative for unrelated hosting domains:

- Fixed same-origin authentication reverse proxy
  through the frontend origin.
- Direct bearer-authenticated business API traffic
  to Express where appropriate.

The proxy must not implement a second authentication
system or duplicate database business logic.

Keep cookie scope as narrow as practical.

Verify:

- Google OAuth redirects.
- Session cookie delivery.
- Session persistence.
- JWT retrieval.
- Logout.
- Restrictive browser cookie behavior.

Implementation gates:

Tasks 5.13 and 16.8.

---

### ADR-SEC-004: Network and Browser Protection

Status: ACCEPTED

Decision:

Use:

- Explicit CORS origin allowlists.
- Better Auth trusted origins.
- Supported CSRF protections.
- HTTPS in production.
- Secure HttpOnly authentication cookies.
- Helmet for Express.
- Frontend Content Security Policy.
- Safe response caching policies.
- Safe redirect validation.

Do not use wildcard credentialed CORS.

Do not disable CSRF protections to solve integration
problems.

The exact CSP must support Next.js and theme
initialization without unnecessary security weakening.

---

### ADR-SEC-005: Validation and Data Exposure

Status: ACCEPTED

Decision:

Validate untrusted input at the backend boundary.

Use explicit allowed mutation fields.

Do not pass arbitrary client objects into MongoDB
queries or update operations.

Return approved DTOs rather than unrestricted
database records.

Treat uploaded files, external responses, and
AI output as untrusted.

Use safe text rendering in the frontend.

---

### ADR-SEC-006: Rate Limiting

Status: PROPOSED

Decision:

Use endpoint-specific rate limits.

Initial thresholds are defined in SECURITY.md.

Use in-memory limits for isolated local development.

For production deployments requiring consistency
across instances or restarts, use supported shared
durable storage.

Prefer an appropriate MongoDB-compatible solution
if it satisfies operational requirements.

Do not introduce mandatory Redis infrastructure
without a justified requirement.

Exact storage adapter and thresholds remain subject
to implementation verification.

Implementation gate:

Baseline limits in Phase 3; feature limits before
their respective feature release.

---

### ADR-SEC-007: Secret Management

Status: ACCEPTED

Decision:

Keep secrets in environment configuration.

Never commit real:

- MongoDB credentials.
- Better Auth secrets.
- Google OAuth client secrets.
- SSLCommerz store passwords.
- Cloudinary API secrets.
- Gemini API keys.

Frontend public environment variables may contain
only intentionally public values.

Provide .env.example files with safe placeholders.

Never copy real production credentials into AI prompts
or ordinary development documentation.

---

### ADR-SEC-008: Logging and Audit History

Status: ACCEPTED

Decision:

Use structured safe logs and request correlation IDs.

Persist appropriate business history and important
security audit events.

Never log bearer JWTs, session credentials,
passwords, gateway secrets, or unnecessary private
customer information.

Operational logs and historical financial records
have different retention requirements.

The proposed operational log retention is 30 days.

Final retention policies require deployment review.

---

## 8. Database Decisions

### ADR-DB-001: MongoDB and Mongoose

Status: REQUIRED

Decision:

Use MongoDB for application persistence.

Use Mongoose for business schemas, validation,
indexes, and data access.

Use the native MongoDB adapter for Better Auth.

Both may use the same intended logical database.

Do not create duplicate authentication credentials
in Mongoose business collections.

---

### ADR-DB-002: Business Collection Structure

Status: ACCEPTED

Decision:

Use separate logical business collections for:

- Waste categories.
- Service areas.
- Collection requests.
- Payment attempts.
- Recycling centers.
- Notifications.
- Upload assets.
- Request counters.
- Required lifecycle coordination records.
- Required audit records.

Better Auth owns its authentication collections.

Exact physical collection names, indexes, fields,
and relationships follow DATABASE.md.

This summary must not be used to invent a new
collection name or duplicate existing records.

Additional supporting collections require
documentation before introduction.

---

### ADR-DB-003: Embedded Request Items

Status: ACCEPTED

Decision:

Store waste items within the collection request
document.

Each waste item preserves approved:

- Category reference.
- Category snapshot.
- Saved unit price.
- Price version.
- Estimated quantity.
- Actual quantity.
- Processing information.

Keep payment attempts in a separate collection.

Rationale:

Waste items belong to one collection workflow and
can be validated together.

Payment attempts have an independent external
transaction lifecycle.

Consequences:

Bound the number of waste items and embedded
history according to approved operational limits.

---

### ADR-DB-004: Canonical Identifiers

Status: ACCEPTED

Decision:

Treat Better Auth user IDs as opaque canonical strings.

Business document identifiers may use MongoDB ObjectIds
according to DATABASE.md.

Do not assume every authentication user ID is an
ObjectId.

Verify physical adapter ID representation before
performing authentication storage lookups.

Expose approved serialized string identifiers
through business API DTOs.

---

### ADR-DB-005: Integer Monetary and Weight Units

Status: ACCEPTED

Decision:

Use integer minor units for money.

    Currency: BDT
    1 BDT = 100 poisha

Use integer grams for weight.

    1 kilogram = 1000 grams

Examples:

    BDT 125.50 = 12550 poisha
    12.5 kg = 12500 grams

Use exact decimal conversion and safe integer
arithmetic.

Reject invalid precision, non-finite numbers,
unsafe integers, and values beyond approved limits.

Do not calculate authoritative monetary values
using uncontrolled floating-point arithmetic.

---

### ADR-DB-006: Historical Snapshots

Status: ACCEPTED

Decision:

Preserve approved historical snapshots when
collection requests are created.

These include relevant:

- Customer information.
- Category identity and name.
- Unit price.
- Price version.
- Service area information.

Recycling records preserve the approved center
information when associated.

Later master data updates must not rewrite
historical collection or financial meaning.

Existing request prices remain immutable.

---

### ADR-DB-007: Unknown Values and Zero Values

Status: ACCEPTED

Decision:

Use null for values that are not yet known.

Examples:

    actualWeightGrams = null
    finalFeeMinor = null

Use zero only when zero is an actual known value.

Do not treat an uncollected request as a zero-weight
completed collection.

Do not treat an uncalculated fee as free.

---

### ADR-DB-008: Unique Request Numbers

Status: ACCEPTED

Decision:

Generate unique human-readable request numbers
on the backend.

Preserve the approved request number format
and counter strategy in DATABASE.md.

Use atomic counter updates and a real unique index.

Do not derive uniqueness by counting documents.

Request number gaps are acceptable when required
for safe concurrent creation.

---

### ADR-DB-009: Transactions and Concurrency

Status: ACCEPTED

Decision:

Use a transaction-capable MongoDB environment.

Use atomic conditional updates for sensitive
single-document operations.

Use transactions for approved multi-document
operations requiring consistent persistence.

Use explicit lifecycle and reference coordination
to prevent conflicting concurrent operations.

A read-only eligibility check inside a transaction
is not sufficient when a concurrent operation
can change the referenced resource.

Competing operations must coordinate through
appropriate shared writes, guards, versions,
or another verified concurrency mechanism.

Do not keep database transactions open while
waiting for external providers.

Implementation gates:

Tasks 3.11, 6.13, 8.11, 9.10, 10.11, 11.12 and 12.8.

---

### ADR-DB-010: Index Management

Status: ACCEPTED

Decision:

Define and verify required database indexes before
enabling dependent operations.

Examples:

- Request number uniqueness.
- Normalized master-data uniqueness.
- Merchant transaction uniqueness.
- Verified provider transaction uniqueness.
- Canonical successful payment uniqueness.
- Idempotency key uniqueness.
- Notification deduplication.
- Ownership and list query indexes.

Do not treat Mongoose unique declarations alone
as proof that database indexes exist.

Use reviewed index initialization or migration
procedures in deployment environments.

---

### ADR-DB-011: Master Data Deletion

Status: ACCEPTED

Decision:

Delete only eligible unused master-data records.

Deactivate referenced records instead of deleting
their historical meaning.

Inactive categories and areas cannot be newly
selected for collection requests.

Inactive recycling centers cannot be newly
associated with processing records.

Inactive operators cannot receive new assignments.

Historical records remain readable to authorized
users.

Prevent deletion and new-reference creation from
racing into inconsistent storage.

---

### ADR-DB-012: Environment Separation

Status: ACCEPTED

Decision:

Use isolated development, testing, and production
database environments.

Proposed database names:

    smart_waste_dev
    smart_waste_test
    smart_waste_prod

Use environment-specific credentials where practical.

Destructive testing requires multiple verified
environment safety conditions.

A database name alone is not a sufficient
destructive-operation safety guard.

---

## 9. Pricing and Calculation Decisions

### ADR-FEE-001: Authoritative Pricing

Status: REQUIRED

Decision:

The backend is the pricing authority.

The client cannot determine authoritative:

- Unit prices.
- Estimated fees.
- Final fees.
- Payment amounts.

At request creation, save the confirmed applicable
category prices and price versions.

Final fee calculations use actual collected weight
and saved unit prices.

Operators cannot manually edit final fees.

---

### ADR-FEE-002: Rounding Policy

Status: ACCEPTED

Decision:

Use the previously documented per-category
round-half-up policy.

For non-negative integer values:

    subtotalMinor =
      floor(
        (weightGrams * savedPricePerKgMinor + 500)
        / 1000
      )

Total fee:

    Sum of rounded category subtotals

Use exact integer arithmetic or a verified safe
arithmetic implementation.

Validate intermediate and final bounds.

Do not round each weight before calculation.

Do not independently select a different rounding
policy on the frontend.

Example:

| Category | Weight | Price/KG | Fee |
|---|---:|---:|---:|
| Plastic | 12 kg | BDT 10 | BDT 120 |
| Paper | 4 kg | BDT 5 | BDT 20 |
| Metal | 3 kg | BDT 20 | BDT 60 |

Final fee:

    BDT 200.00
    20000 poisha

Implementation gate:

Tasks 8.2 and 10.5.

---

### ADR-FEE-003: Quote and Price Changes

Status: ACCEPTED

Decision:

Use an authoritative backend quote.

The quote must reflect active eligible categories
and current applicable prices.

At request submission, revalidate the confirmed
price versions.

If relevant pricing changes:

- Reject the stale confirmation.
- Return the approved conflict response.
- Obtain a refreshed quote.
- Require customer confirmation.
- Submit the confirmed revised request.

Do not silently charge a newly changed price
without the approved review behavior.

---

### ADR-FEE-004: Operational Limits

Status: OPEN

Decision required:

Approve maximum and minimum operational values for:

- Estimated item weight.
- Actual item weight.
- Total request weight.
- Number of selected categories.
- Category price.
- Maximum total collection fee.
- Description and instruction lengths.
- Pickup scheduling constraints.

Existing known integer precision rules remain
mandatory.

The exact operational values must be chosen using
realistic service requirements, safe arithmetic,
and provider constraints.

Do not invent final production limits during
unrelated feature implementation.

Implementation gate:

Before corresponding category, quote, and request
validation schemas are finalized.

---

## 10. Collection Workflow Decisions

### ADR-WF-001: Official Request Statuses

Status: REQUIRED

Decision:

Support exactly the following nine request statuses:

    REQUESTED
    APPROVED
    REJECTED
    SCHEDULED
    COLLECTED
    AWAITING_PAYMENT
    PAID
    COMPLETED
    CANCELLED

Normal lifecycle:

    REQUESTED
        -> APPROVED
        -> SCHEDULED
        -> COLLECTED
        -> AWAITING_PAYMENT
        -> PAID
        -> COMPLETED

REJECTED and CANCELLED are terminal alternative
outcomes under approved business conditions.

Do not introduce additional request status values
for convenience.

---

### ADR-WF-002: Separate Payment and Processing Statuses

Status: REQUIRED

Decision:

Request payment status values:

    UNPAID
    PENDING
    PAID
    FAILED

Waste item processing status values:

    PENDING
    PROCESSED

Keep request, payment, and processing status
domains separate.

Payment cancellation metadata does not introduce
a new request status.

Do not interpret cancellation of a payment attempt
as cancellation of the collection request.

---

### ADR-WF-003: Action-Based Workflow APIs

Status: ACCEPTED

Decision:

Use dedicated operations for:

- Approval.
- Rejection.
- Reassignment.
- Scheduling.
- Collection start.
- Actual collection recording.
- Cancellation.
- Payment initiation.
- Recycling.
- Completion.

Do not expose an unrestricted generic status
mutation endpoint.

Every action validates:

- Current authenticated actor.
- Role.
- Resource ownership where applicable.
- Current workflow state.
- Required input.
- Concurrency conditions.

---

### ADR-WF-004: Collection Start

Status: ACCEPTED

Decision:

Use a server-controlled collectionStartedAt field.

Starting collection does not introduce a tenth
request status.

The request remains SCHEDULED until actual
collection is recorded.

After collection starts, prohibit normal:

- Cancellation.
- Rejection.
- Reassignment.
- Rescheduling.

Record the start event in the approved history.

---

### ADR-WF-005: Scheduling and Reassignment

Status: ACCEPTED

Decision:

Store preferred pickup information separately
from confirmed schedule information.

Admin may reassign eligible requests before
collection starts.

An already scheduled request remains SCHEDULED
after eligible reassignment.

Require the replacement operator to confirm
the schedule before starting collection.

Preserve historical assignments.

The previous operator immediately loses normal
current-assignment access on subsequent requests.

Do not allow a previously authorized UI state
to bypass backend ownership validation.

---

### ADR-WF-006: Actual Collection and Final Fee

Status: ACCEPTED

Decision:

Require actual weight information for every
selected waste item.

Persist collection information and calculate
the authoritative final fee.

Preserve both logical history events:

    COLLECTED
    AWAITING_PAYMENT

These events may occur inside one consistent
database operation.

COLLECTED does not need to be a separately
observable long-lived database state.

Do not leave a normal request indefinitely
COLLECTED because fee calculation failed silently.

If the final fee is unsupported by the gateway,
follow the explicitly approved exception policy.

---

### ADR-WF-007: Cancellation and Rejection

Status: ACCEPTED

Decision:

Customers may cancel their own eligible requests
before collection starts.

Eligible customer cancellation statuses:

    REQUESTED
    APPROVED
    SCHEDULED

Admin rejection and cancellation follow the
approved business rules.

Require administrative reasons where specified.

Preserve cancelled and rejected records.

Do not permanently delete historical requests to
represent cancellation.

---

### ADR-WF-008: Recycling Eligibility

Status: REQUIRED

Decision:

Normal recycling requires verified successful
payment.

For every processed item:

    recyclableWeightGrams
      + nonRecyclableWeightGrams
      = actualWeightGrams

Actual collected weight remains immutable during
recycling.

Use only approved processing statuses.

An optional recycling center must be eligible
when newly selected.

---

### ADR-WF-009: Processing Correction and Completion

Status: ACCEPTED

Decision:

Permit processing corrections only within the
approved pre-completion workflow.

Validate all corrected quantities.

Preserve processing history.

Prevent lost updates through approved versioning
or conditional writes.

Completion requires:

- Current authorized Operator.
- Verified successful payment.
- All waste items PROCESSED.
- Valid quantity equality.
- Required completion history.

COMPLETED requests cannot be reopened through
ordinary workflow APIs.

---

## 11. Operator Lifecycle Decisions

### ADR-OPR-001: Normal Deactivation

Status: ACCEPTED

Decision:

Normal operator deactivation must coordinate with
assignment eligibility and unresolved responsibilities.

Reject normal deactivation when unresolved
assignments prevent a safe lifecycle transition.

Block new assignments to inactive operators.

Revoke applicable authentication sessions.

Preserve historical operator references.

---

### ADR-OPR-002: Emergency Security Blocking

Status: PROPOSED

Context:

An operator may have unresolved collection requests
when account compromise is suspected.

Normal deactivation rules must not force a
compromised account to remain accessible.

Recommended decision:

Treat emergency security blocking as a separate
authorized administrative operation.

Immediately:

- Disable normal authenticated business access.
- Block new assignments.
- Revoke applicable sessions.
- Preserve existing business records.
- Record the reason and authorized actor.
- Flag unresolved responsibilities for review.

Reuse the authoritative account activation policy
unless an additional lifecycle field is explicitly
approved and documented.

Do not create another user role.

Do not introduce another collection request status.

The account-blocking operation must coordinate
with the operator assignment guard.

Reactivation must require explicit authorized
security review and must not restore old sessions.

Rejected alternative:

Keep a compromised operator account active until
every collection request is completed.

Affected documents:

- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- TEST_CASES.md

Implementation gate:

Before finalizing Task 6.8.

Owner approval required.

---

### ADR-OPR-003: Exceptional Recovery After Collection Starts

Status: OPEN

Problem:

A blocked or unavailable operator may have started
collection but may be unable to complete the
remaining workflow.

The ordinary reassignment prohibition must remain
enforced.

Recommended interim behavior:

- Preserve request and collection state.
- Keep the compromised account blocked.
- Notify or flag the matter for authorized Admin review.
- Prevent unauthorized continuation.
- Preserve payment and historical evidence.

Do not implement an unrestricted reassignment or
manual completion bypass.

A separately approved exceptional recovery procedure
may be introduced later if required.

That procedure must define:

- Eligible circumstances.
- Authorized actors.
- Evidence requirements.
- Audit history.
- Preservation of actual weights and saved prices.
- Payment integrity.
- Responsibility transfer.
- Customer communication.

Implementation gate:

Before claiming support for operational recovery
from unavailable operators after collection starts.

The normal assignment demonstration may remain
within the approved ordinary workflow.

---

## 12. Payment Architecture Decisions

### ADR-PAY-001: Payment Provider

Status: ACCEPTED

Decision:

Use SSLCommerz as the selected payment gateway.

Use BDT as the initial payment currency.

Use SSLCommerz sandbox during development,
testing, and assignment demonstrations.

Live merchant operation requires separate approval
and verified merchant configuration.

Do not implement multiple payment gateways in
the initial project.

Rejected alternative:

Implement Stripe and SSLCommerz simultaneously.

---

### ADR-PAY-002: Hosted Payment Flow

Status: ACCEPTED

Decision:

Use a provider-hosted checkout flow.

The Express backend creates the authorized
payment session.

The frontend redirects to the approved returned
provider destination.

The application must not collect card credentials
through ordinary custom frontend forms.

Keep provider credentials exclusively on the backend.

---

### ADR-PAY-003: Payment Verification Authority

Status: REQUIRED

Decision:

Only verified provider results may establish
successful payment.

Validate:

- Merchant transaction identity.
- Expected amount.
- Currency.
- Provider transaction identity.
- Successful validation outcome.
- Merchant environment.
- Applicable risk indicators.

Do not trust:

- Browser success pages.
- Query parameters.
- Unverified callback bodies.
- Client-supplied amounts.
- Administrative manual success requests.

Risky or inconsistent results require appropriate
reconciliation.

---

### ADR-PAY-004: Payment Attempt Model

Status: ACCEPTED

Decision:

Keep payment attempts separate from collection
requests.

Preserve failed and cancelled attempt history.

Track the active unresolved attempt and canonical
accepted successful payment according to DATABASE.md.

Use the approved attempt metadata for:

- Failure.
- Cancellation.
- Uncertain outcome.
- Verification.
- Reconciliation.
- Unexpected external settlement.

Do not use unrelated request status values to
represent internal payment attempt conditions.

---

### ADR-PAY-005: Durable Payment Initiation Idempotency

Status: PROPOSED

Problem:

A network retry or double-click can initiate
multiple payment sessions.

An in-memory request flag is not sufficient.

Recommended decision:

Persist a durable initiation operation identity.

The identity must include:

- Authenticated customer identity.
- Operation scope.
- Client-supplied idempotency key.
- Canonical logical request fingerprint.
- Associated collection request.
- Associated payment attempt or operation result.

Enforce an actual unique database constraint on
the approved idempotency scope.

Replay behavior:

Same key and same logical operation:

- Return or resolve the existing operation.
- Do not create another payable session.

Same key and different logical operation:

- Return the documented idempotency conflict.

Different key with unresolved active attempt:

- Resolve or reuse the eligible existing attempt,
  or return the approved conflict.
- Do not create a competing payable session.

After conclusive failure or cancellation:

- A new approved retry may use a new key.

A previously successful key must not initiate
a new payment.

Recommended storage:

Use a small dedicated payment initiation operation
record when required to map multiple initiation
keys safely to one payment attempt.

The final physical model must be approved in
DATABASE.md.

Do not rely on storing only one key on a payment
attempt if multiple accepted key mappings are
required.

Use a retention policy that preserves required
replay protection.

Affected documents:

- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- TEST_CASES.md

Implementation gate:

Before Task 11.2.

Owner approval required for the final storage design.

---

### ADR-PAY-006: Atomic Payment Reservation

Status: ACCEPTED

Decision:

Before creating an external payable session:

1. Verify request ownership.
2. Verify payment eligibility.
3. Verify authoritative finalized fee.
4. Check canonical successful payment.
5. Check unresolved payment reservation.
6. Persist the approved payment attempt.
7. Reserve the request-level payment operation.
8. Commit local reservation.
9. Contact the gateway.

Do not keep the MongoDB transaction open while
waiting for the gateway.

If the external session creation result is
uncertain, retain appropriate reservation protection.

Do not treat a communication timeout as proof
that no external session exists.

---

### ADR-PAY-007: Atomic Successful Settlement

Status: ACCEPTED

Decision:

After verified successful provider validation,
persist accepted settlement consistently.

Within the approved transaction boundary:

- Update canonical successful payment record.
- Update request payment status.
- Update request workflow status.
- Save successful payment reference.
- Save required status history.
- Save required notifications.
- Resolve the active payment reservation.

Result for normal first accepted settlement:

    requestStatus = PAID
    paymentStatus = PAID

Use actual database uniqueness constraints.

Repeated successful verification must be idempotent.

Do not reopen a COMPLETED request.

Do not duplicate revenue or notifications.

---

### ADR-PAY-008: Callback and IPN Security

Status: ACCEPTED

Decision:

Use dedicated provider-compatible callback routes.

Support approved:

- Success callback.
- Failure callback.
- Cancellation callback.
- Instant Payment Notification.

Provider callbacks do not require the customer's JWT.

Their security boundary is verified provider
transaction information.

Do not reject a legitimate provider callback
merely because the customer session has expired.

Do not trust callback values without the required
verification.

---

### ADR-PAY-009: Failed, Cancelled and Pending Attempts

Status: ACCEPTED

Decision:

Use the approved four payment status values.

A conclusively failed or cancelled attempt is
represented using the approved failure state
and corresponding metadata.

An uncertain outcome remains unresolved until
safe verification or reconciliation establishes
the result.

The collection request remains AWAITING_PAYMENT
until accepted settlement.

The exact aggregate request payment status after
failed or cancelled attempts must follow the
approved API and business rules.

A failed browser redirect does not prove that
the external payment cannot settle later.

Retries must not create competing payable sessions.

---

### ADR-PAY-010: Zero-Fee and Unsupported-Fee Policy

Status: OPEN

Context:

Valid collection measurements may produce:

- A zero final fee.
- A positive fee below the provider minimum.
- A fee outside the provider-supported range.

The approved normal workflow requires successful
payment before recycling.

A zero-value request may not be payable through
the selected gateway.

Options:

Option A:

Restrict the operational service and pricing policy
so that every normal billable collection remains
within the supported gateway range.

Option B:

Approve a separate documented no-charge completion
policy for genuinely zero-fee collections.

This would require explicit reconciliation with
the mandatory payment-before-recycling requirement.

Option C:

Approve another legitimate financial handling
procedure for unsupported collection fees.

Recommended initial policy:

Use supported positive-fee collections for normal
assignment demonstrations.

Preserve actual measurements and truthful final
fees for all collected requests.

If the calculated fee is unsupported:

- Preserve the finalized fee.
- Prevent unsupported gateway initiation.
- Explain that payment cannot currently proceed.
- Flag the collection for authorized review.
- Do not unlock normal recycling.
- Do not fabricate a successful payment.

This is a safe interim behavior, not a complete
operational resolution.

Do not:

- Inflate the actual weight.
- Modify the saved unit price.
- Add an undisclosed minimum fee.
- Fabricate a gateway transaction.
- Mark the request PAID without approved settlement.

Before final implementation, verify actual sandbox
and merchant-supported amount constraints.

No numerical provider limit is established by
this ADR.

Affected documents:

- REQUIREMENTS.md
- BUSINESS_RULES.md
- DATABASE.md
- API_CONTRACTS.md
- UI_GUIDELINES.md
- SECURITY.md
- TEST_CASES.md

Implementation gate:

Initial feasibility in Task 5.15.

Resolve before finalizing Task 10.5 and completing
Phase 11.

Owner approval required.

---

### ADR-PAY-011: Unexpected Duplicate External Charges

Status: PROPOSED

Context:

A local unique index prevents multiple canonical
successful records.

It does not guarantee that the external provider
cannot charge a customer more than once.

Recommended decision:

If another verified external charge is discovered:

- Preserve provider transaction evidence.
- Do not overwrite the existing canonical payment.
- Do not count the extra charge as canonical
  collection revenue.
- Record a reconciliation issue.
- Alert authorized administrative reviewers.
- Preserve the customer's financial history.

Do not discard the second charge simply because
the request already has a successful payment.

Do not introduce automated refunds without an
approved provider integration and business policy.

Exact reconciliation record structure and external
refund procedure remain subject to approval.

Implementation gate:

Tasks 11.7 and 11.12.

---

### ADR-PAY-012: Reconciliation Mechanism

Status: PROPOSED

Decision:

Implement a bounded reconciliation service using
approved provider verification or transaction lookup.

Potential triggers:

- Provider IPN.
- Provider callback.
- Customer status refresh, subject to limits.
- Authorized administrative reconciliation action.
- Approved scheduled reconciliation if justified.

The Admin may trigger verification but cannot
choose the desired payment result.

Do not introduce a separate queue platform or
distributed job system unless required.

Unresolved attempts must retain duplicate-payment
protection until safely resolved.

Implementation gate:

Task 11.7.

---

### ADR-PAY-013: Payment Result Pages

Status: ACCEPTED

Decision:

Support the approved payment result experiences:

    /payment/success
    /payment/failed
    /payment/cancelled
    /payment/pending

The route name is not proof of payment status.

Retrieve authoritative payment information.

Enforce resource ownership.

Display verified success only after backend
confirmation.

Use bounded polling for unresolved payment outcomes.

Never create payment success by frontend navigation.

---

## 13. Recycling Center and Analytics Decisions

### ADR-REC-001: Recycling Center Master Data

Status: ACCEPTED

Decision:

Implement a simple Admin-managed recycling center
collection to support approved processing records
and center performance analytics.

Support:

- Center name.
- Approved location fields.
- Optional contact information.
- Active or inactive status.
- Historical reference protection.

Operator center selection is optional where the
business rules permit it.

Rejected alternatives:

- Complex transportation routing.
- Recycling facility inventory systems.
- External industrial automation.
- Advanced recycling batch management.

---

### ADR-ANL-001: Real MongoDB Aggregation

Status: REQUIRED

Decision:

Use real MongoDB aggregation pipelines for all
seven required advanced analytics challenges.

Required metrics:

1. Collected waste by category.
2. Recyclable versus non-recyclable waste.
3. Monthly actual waste collection.
4. Monthly verified revenue.
5. Area-wise waste collection.
6. Recycling center performance.
7. Request status distribution.

Do not use fabricated charts or frontend-only
aggregation over all database records.

---

### ADR-ANL-002: Authoritative Metric Definitions

Status: ACCEPTED

Decision:

Collected waste:

Use actual recorded collection quantities.

Do not include uncollected estimated quantities.

Revenue:

Use canonical verified successful payments.

Do not include failed, unresolved, or duplicate
non-canonical settlements.

Recycling quantities:

Use valid processed recycling records.

Unprocessed waste must not be automatically
classified as non-recyclable.

Center performance:

Use actual associated processing records.

Count distinct requests where request counts are
required.

Do not multiply request counts through array
unwinding.

---

### ADR-ANL-003: Meaning of Recycled Waste

Status: ACCEPTED

Decision:

The assignment's Total Recycled Waste metric
represents processed recyclable weight under
the initial application scope.

The platform does not independently verify the
physical manufacturing or transformation outcome
at an external recycling facility.

Use clear UI wording or supporting descriptions.

Do not claim independently measured carbon savings
or verified environmental impact without evidence.

---

### ADR-ANL-004: Date and Time Policy

Status: ACCEPTED

Decision:

Use UTC for persisted timestamps.

Use Asia/Dhaka for:

- User-facing collection schedules.
- Calendar date interpretation.
- Reporting month boundaries.
- Request counter year boundaries where specified.

Preserve date-only pickup fields according to
the approved API contract.

Do not apply accidental UTC conversion to
calendar date-only values.

Use the correct event date for each metric.

Examples:

- Monthly requests: creation date.
- Monthly collection: actual collection date.
- Monthly revenue: approved verified payment
  reporting date.

---

### ADR-ANL-005: Reporting Defaults

Status: PROPOSED

Decision:

Initial dashboard reporting periods:

    3 months
    6 months
    12 months

Default reporting period:

    6 months

Summary cards remain all-time where documented.

Use the exact supported period parameters in
API_CONTRACTS.md.

If existing API parameters differ, reconcile the
UI specification before implementation.

---

## 14. API and Query Decisions

### ADR-API-001: Contract-First Integration

Status: ACCEPTED

Decision:

API_CONTRACTS.md is the detailed endpoint
and response contract authority.

Do not derive new endpoints solely from examples
inside other planning documents.

Do not silently change:

- Route paths.
- HTTP methods.
- Request schemas.
- Response schemas.
- Error codes.
- Pagination formats.
- Authorization requirements.
- Field names.

Resolve inconsistencies through approved contract
updates.

Maintain compatibility across the two independent
repositories.

---

### ADR-API-002: Response Envelopes

Status: ACCEPTED

Decision:

Use the approved application response envelope
for ordinary application REST APIs.

Native Better Auth responses retain their required
protocol.

Provider callback responses retain the approved
provider protocol.

Do not force native provider responses into an
incompatible general application envelope.

---

### ADR-API-003: Search, Sorting and Pagination

Status: REQUIRED

Decision:

Implement advanced backend-driven list queries
for the required application pages.

Support documented:

- Search.
- Filtering.
- Sorting.
- Pagination.

Apply role and resource ownership filters before
calculating results and total counts.

Allow only approved searchable and sortable fields.

Use deterministic secondary sorting where required.

Proposed frontend defaults:

    Page size: 10
    Search debounce: 350 milliseconds

Maximum page size and supported filters remain
subject to the exact API contract.

---

### ADR-API-004: Mutation Concurrency

Status: ACCEPTED

Decision:

Use approved document versioning, conditional
updates, or transaction coordination for sensitive
mutations.

Use the documented version or If-Match contract
where applicable.

Do not require version headers on unrelated
endpoints unless documented.

Handle stale state using the approved conflict
response.

The frontend must refresh the affected resource
and explain relevant conflicts.

---

### ADR-API-005: Action Capabilities

Status: ACCEPTED

Decision:

Return server-calculated action capabilities where
defined in the API contract.

Examples:

    canCancel
    canPay
    canSchedule
    canStartCollection
    canRecordCollection
    canRecordRecycling
    canComplete

Exact names and availability must follow the
approved API contract.

Capabilities guide the frontend only.

They are not authorization credentials.

The backend must revalidate every action.

---

## 15. Image Storage Decisions

### ADR-IMG-001: Cloudinary Integration

Status: ACCEPTED

Decision:

Use Cloudinary for application image storage.

Use backend-controlled upload authorization.

Store approved asset metadata and references in
MongoDB.

Supported purposes:

    CATEGORY_IMAGE
    PROFILE_IMAGE
    WASTE_IMAGE
    COLLECTION_PROOF

Category images are mandatory.

Other approved image purposes remain optional
unless a business rule requires them.

---

### ADR-IMG-002: Image Validation Baseline

Status: PROPOSED

Decision:

Supported image formats:

    JPEG
    PNG
    WebP

Exact proposed maximum file size:

    5242880 bytes

This is 5 MiB, not decimal 5 MB.

Proposed image dimension limits:

    Width: 4096 pixels
    Height: 4096 pixels
    Decoded pixel count: 16777216

Validate actual image content, not just the
filename or declared MIME type.

Strip unnecessary location metadata.

Synchronize exact limits across database, API,
security, UI, and testing specifications.

Implementation gate:

Task 6.2.

---

### ADR-IMG-003: Private Image Delivery

Status: VERIFY_REQUIRED

Decision:

Waste images and collection proof images must
not use unrestricted public delivery URLs.

Prefer Cloudinary restricted authenticated delivery.

Proposed temporary access lifetime:

    5 minutes

Verify that the actual selected delivery method
enforces expiration.

A signed URL is not automatically time-limited.

If the selected account does not support the
required expiring restricted delivery, use a
backend-authorized delivery mechanism.

Document any necessary private delivery endpoint
in API_CONTRACTS.md before implementation.

Previously issued temporary links may remain
valid until expiration.

Do not claim immediate image-link revocation
unless access is checked on every delivery.

Do not pass private images through unrestricted
shared public optimization caches.

Implementation gate:

Before enabling private uploads in Phase 6.

---

### ADR-IMG-004: Asset Reference Protection

Status: ACCEPTED

Decision:

Authorize both upload creation and final
attachment to the business record.

An asset uploaded by one user must not become
attachable by another unauthorized user.

Prevent image cleanup from deleting historically
referenced assets.

Coordinate database references and external asset
deletion safely.

External deletion cannot be reversed by MongoDB
transaction rollback.

---

## 16. Notification Decisions

### ADR-NOT-001: In-App Notifications

Status: ACCEPTED

Decision:

Store notifications in MongoDB.

Associate each notification with its intended
recipient.

Support approved workflow events.

Examples:

- New collection request.
- Approval.
- Rejection.
- Assignment.
- Scheduling.
- Collection.
- Payment verification.
- Completion.

Use normal API retrieval and refetching.

WebSocket infrastructure is not required.

---

### ADR-NOT-002: Notification Consistency

Status: ACCEPTED

Decision:

Create required business notifications consistently
with the associated business event.

Use approved transaction coordination and
deduplication keys.

Do not generate duplicate notifications after
idempotent workflow retries.

Notification persistence must exist before the
first dependent business operation is released.

Notification UI may be completed later.

Implementation gate:

Before customer request creation in Phase 8.

---

## 17. AI Assistant Decisions

### ADR-AI-001: AI Provider

Status: ACCEPTED

Decision:

Use Gemini as the selected AI provider.

Call the provider only through the Express backend.

Use an environment-configured supported model.

Do not expose Gemini API credentials to the frontend.

Verify the supported SDK and model during Phase 13.

---

### ADR-AI-002: Chatbot Scope

Status: ACCEPTED

Decision:

The initial assistant provides text-based help for:

- Waste category selection.
- Accepted waste information.
- Recycling guidance.
- Pickup request instructions.
- Collection process explanation.
- Waste reduction education.

Use active public category information when
answering platform-specific questions.

Do not invent platform records or statistics.

---

### ADR-AI-003: Chatbot Access

Status: PROPOSED

Decision:

Initially restrict the chatbot API to authenticated
eligible customers.

This follows the current security and UI proposals.

Confirm that customer-only access satisfies the
complete assignment wording.

If public access is required, review rate limits,
privacy, and provider cost controls before enabling it.

Do not create another application role.

Implementation gate:

Before Task 13.7.

---

### ADR-AI-004: AI Security and Conversation State

Status: ACCEPTED

Decision:

The AI assistant does not receive privileged
business mutation tools.

Do not supply unnecessary:

- Pickup addresses.
- Customer contact information.
- Collection records.
- Payment records.
- Authentication credentials.
- Private configuration.

Treat client-supplied messages as untrusted.

Use server-controlled instructions.

Apply input limits, output limits, timeouts,
rate limits, and safe response rendering.

Persistent AI conversation storage is not
required for the initial application.

---

## 18. UI and Design Decisions

### ADR-UI-001: Appearance Modes

Status: REQUIRED

Decision:

Support Light Mode and Dark Mode throughout the
application.

The project owner explicitly requested both modes.

The initial design additionally supports:

    system

Default appearance:

    system

System Mode follows the operating system
appearance preference.

Use next-themes or the approved compatible
appearance implementation.

---

### ADR-UI-002: Multiple Accent Themes

Status: ACCEPTED

Decision:

Support the five previously selected accent themes:

    teal
    emerald
    blue
    violet
    amber

Default accent:

    teal

Appearance mode and accent color are independent.

| Accent | Light Primary | Dark Primary |
|---|---|---|
| teal | #0F766E | #5EEAD4 |
| emerald | #047857 | #6EE7B7 |
| blue | #1D4ED8 | #93C5FD |
| violet | #6D28D9 | #C4B5FD |
| amber | #92400E | #FCD34D |

Use the complete design token specification in
UI_GUIDELINES.md.

Verify actual accessible contrast for all
component states.

---

### ADR-UI-003: Theme Persistence

Status: ACCEPTED

Decision:

Store non-sensitive theme preferences locally
in the browser.

Proposed keys:

    eco-cycle-mode
    eco-cycle-accent

No additional backend theme API is required.

No theme preference MongoDB collection is required.

Preferences remain independent of authentication
and may persist after logout.

Private application state must still be cleared
when authentication identity changes.

---

### ADR-UI-004: Semantic Colors

Status: ACCEPTED

Decision:

Separate appearance accent colors from semantic
business status colors.

Examples:

- Successful payment: Success.
- Failed payment: Destructive.
- Awaiting payment: Warning.
- Scheduled collection: Information.
- Cancelled collection: Neutral.

Changing accent color must not change the
meaning of financial or workflow statuses.

Do not communicate status using color alone.

---

### ADR-UI-005: Shared Dashboard Foundation

Status: ACCEPTED

Decision:

Use a shared responsive dashboard shell with
role-specific navigation and page content.

Required dashboard destinations:

    /dashboard
    /operator/dashboard
    /admin/dashboard

Reuse:

- Sidebar.
- Dashboard header.
- Cards.
- Data tables.
- Forms.
- Status badges.
- Confirmation dialogs.
- Loading states.
- Empty states.
- Error states.
- Notification controls.
- Appearance controls.

Do not create three unrelated dashboard design
systems.

---

### ADR-UI-006: Branding and Typography

Status: PROPOSED

Working brand:

    EcoCycle

Working tagline:

    Collect smarter. Recycle better.

Chatbot name:

    Eco Assistant

Proposed fonts:

    Geist Sans
    Geist Mono

These are working design selections.

They are not verified trademarks or finalized
company identity information.

Centralize brand configuration.

Final logo, company information, and branding
remain subject to project owner approval.

Do not invent contact details or social accounts.

---

### ADR-UI-007: Additional Homepage Sections

Status: ACCEPTED

Decision:

Use the previously selected additional sections:

- Environmental Impact.
- Frequently Asked Questions.

Environmental Impact must use approved actual
aggregate data.

Before analytics are available, use an honest
unavailable state or defer data-dependent content.

Do not invent environmental statistics.

Complete the final real-data integration in Phase 14.

---

### ADR-UI-008: Responsive and Accessible Design

Status: ACCEPTED

Decision:

Use mobile-first responsive layouts.

Target WCAG 2.2 Level AA.

Support:

- Keyboard navigation.
- Visible focus.
- Accessible labels.
- Meaningful image alternative text.
- Reduced-motion preferences.
- Responsive reflow.
- Readable contrast.
- Accessible error feedback.

Test all ten appearance-accent combinations.

Automated accessibility checks alone do not prove
complete WCAG conformance.

---

### ADR-UI-009: Frontend State Management

Status: ACCEPTED

Decision:

Use TanStack Query for server-managed application
data.

Use React Hook Form for appropriate forms.

Use local component state for ordinary UI behavior.

Use dedicated appearance providers for theme state.

Do not introduce Redux or another global state
library without a demonstrated requirement.

Do not persist sensitive query caches by default.

---

## 19. Testing and Quality Decisions

### ADR-TEST-001: Testing Layers

Status: ACCEPTED

Decision:

Use:

- Unit tests.
- Component tests.
- API tests.
- Integration tests.
- Database concurrency tests.
- Browser E2E tests.
- Manual provider verification.
- Accessibility review.
- Deployment smoke tests.

Implement relevant tests with each feature.

Do not postpone all verification until Phase 15.

---

### ADR-TEST-002: Real Database Tests

Status: ACCEPTED

Decision:

Use an isolated transaction-capable MongoDB
test environment.

Critical database guarantees must be verified
against actual MongoDB behavior.

Mocked Mongoose methods alone cannot establish:

- Unique index enforcement.
- Transaction rollback.
- Concurrent update protection.
- Reference protection.
- Aggregation accuracy.

---

### ADR-TEST-003: External Integration Tests

Status: ACCEPTED

Decision:

Use deterministic mocked provider responses
for automated tests.

Separately verify actual:

- Google OAuth.
- Better Auth session behavior.
- SSLCommerz sandbox.
- Cloudinary restricted delivery.
- Gemini integration.

Do not claim actual provider readiness based
only on mocks.

---

### ADR-TEST-004: Theme Verification

Status: ACCEPTED

Decision:

Test all ten visual theme combinations.

Test System Mode separately.

Verify:

- Persistence.
- Theme initialization.
- Hydration.
- Chart readability.
- Semantic status colors.
- Keyboard focus.
- Contrast.
- CSP compatibility.

Use risk-based viewport and browser coverage.

Do not require an unnecessary full cross-product
of every business test and theme combination.

---

### ADR-TEST-005: Coverage Targets

Status: PROPOSED

| Metric | Initial Target |
|---|---:|
| Statements | 80% |
| Lines | 80% |
| Functions | 80% |
| Branches | 75% |

These are engineering goals.

They are not mandatory assignment grading
requirements.

Critical business and security branches must
receive meaningful tests regardless of coverage
percentage.

---

### ADR-TEST-006: Quality Gates

Status: ACCEPTED

Decision:

Before feature completion, verify applicable:

- Requirements.
- API contracts.
- Authorization.
- Ownership.
- Business rules.
- Database invariants.
- Unit tests.
- Integration tests.
- Loading, empty and error states.
- Theme compatibility.
- Responsiveness.
- Lint.
- Type checking.
- Build.
- Git diff.
- Documentation.

Record actual execution results.

Do not mark blocked or unexecuted tests as passed.

---

## 20. Deployment Decisions

### ADR-DEP-001: Independent Deployment

Status: ACCEPTED

Decision:

Deploy the frontend and backend independently.

Proposed hosting:

    Frontend: Vercel
    Backend: Railway or Render
    Database: MongoDB Atlas

The backend remains a separately deployed
Express application.

Do not migrate all business logic into Next.js
for hosting convenience.

Final backend hosting provider remains OPEN.

Implementation gate:

Before Phase 16.

---

### ADR-DEP-002: Database Deployment Requirements

Status: ACCEPTED

Decision:

The deployed database must support required
MongoDB transactions.

Verify:

- Secure connectivity.
- Required indexes.
- Appropriate application credentials.
- Network access restrictions.
- Backup requirements.
- Recovery procedures.

Do not use production data for destructive tests.

---

### ADR-DEP-003: Sandbox Demonstration

Status: ACCEPTED

Decision:

Use SSLCommerz sandbox for assignment demonstrations
unless live merchant operation is separately approved.

Clearly identify sandbox payment behavior.

Do not claim that real funds were transferred
during simulated or sandbox payment.

Use synthetic demonstration accounts and records.

---

### ADR-DEP-004: Compatible Releases

Status: ACCEPTED

Decision:

Record the compatible deployed client and server
commit identifiers.

Maintain API compatibility during independent
deployment and rollback.

Review database schema compatibility before
rolling back application code.

Do not introduce destructive automatic migrations
without approval.

---

## 21. Development and AI Agent Decisions

### ADR-DEV-001: Git Workflow

Status: ACCEPTED

Decision:

Use independent Git histories.

Proposed branch strategy:

    main
    feat/*
    fix/*
    docs/*
    test/*
    refactor/*

Use descriptive scoped commits.

Review Git diff and test results before merging.

Do not introduce a mandatory develop branch.

---

### ADR-DEV-002: Independent CI

Status: ACCEPTED

Decision:

Maintain one CI configuration per repository.

Backend CI verifies backend build, tests,
security behavior, and database integration.

Frontend CI verifies frontend build, component
tests, and appropriate browser tests.

Full cross-repository E2E testing uses a
compatible isolated backend and frontend pair.

The exact orchestration method remains subject
to implementation verification.

---

### ADR-DEV-003: AI Agent Task Boundaries

Status: ACCEPTED

Decision:

Use one bounded development task at a time.

Before implementing a task, the agent must read:

- AGENTS.md.
- PROGRESS.md.
- DEVELOPMENT_PLAN.md.
- DECISIONS.md.
- Relevant detailed specifications.

The agent must inspect actual repository state.

Do not rely exclusively on earlier chat history.

The agent must not modify the other repository
unless coordinated work is authorized.

---

### ADR-DEV-004: AI Agent Verification

Status: ACCEPTED

Decision:

Every implementation task must report:

- Actual files changed.
- Applicable requirements.
- Relevant decisions.
- Commands executed.
- Actual test results.
- Remaining defects.
- Blockers.
- Documentation updates.
- Proposed commit message.

AI assistants must not invent implementation
results or hide failed tests.

---

### ADR-DEV-005: Scope and Infrastructure Control

Status: ACCEPTED

Decision:

Initially avoid:

- Microservices.
- Kubernetes.
- Mandatory Redis.
- Event brokers.
- Complex distributed infrastructure.
- GraphQL.
- WebSocket infrastructure.
- Additional user roles.
- Multiple payment gateways.
- Complex recycling logistics.
- Unapproved account or payment automation.

Introduce new infrastructure only after a
documented requirement and explicit review.

---

## 22. Cross-Document Alignment Register

This register identifies inconsistencies or
alignment risks found in the available planning
specifications.

Verify each item against the actual committed
local documents before marking it resolved.

### ALIGN-001: Independent Repository Architecture

Status: DESIGN_RESOLVED

Issue:

Earlier generic project suggestions included
monorepo structures.

Resolution:

The project owner's explicit polyrepo requirement
takes precedence.

Both repositories remain completely independent.

Affected documents:

- ARCHITECTURE.md
- DEVELOPMENT_PLAN.md
- AGENTS.md

Decision:

ADR-ARCH-001.

---

### ALIGN-002: JWT Revocation

Status: VERIFICATION_PENDING

Issue:

Short-lived signed JWTs do not automatically become
invalid after logout or session deletion.

Resolution:

Require live originating-session validation and
current account authorization.

Technical feasibility must be demonstrated.

Affected documents:

- ARCHITECTURE.md
- USER_PERMISSIONS.md
- API_CONTRACTS.md
- SECURITY.md
- TEST_CASES.md

Decision:

ADR-AUTH-006.

---

### ALIGN-003: Trusted Authentication Context

Status: SYNC_REQUIRED

Issue:

Earlier authentication context definitions may
not include session identity and password-change
restrictions.

Resolution:

Include the approved server-controlled context:

    userId
    sessionId
    role
    isActive
    mustChangePassword

Do not expose this entire internal context as
an unrestricted frontend response.

Affected documents:

- USER_PERMISSIONS.md
- SECURITY.md
- API_CONTRACTS.md, where relevant

---

### ALIGN-004: Operator Deactivation Versus Account Security

Status: APPROVAL_PENDING

Issue:

Normal operator deactivation is restricted when
unresolved assignments exist.

Emergency security blocking must not be prevented
by an ordinary operational restriction.

Resolution:

Separate normal deactivation from emergency
security blocking.

Do not silently authorize post-start reassignment.

Decisions:

ADR-OPR-002 and ADR-OPR-003.

---

### ALIGN-005: Unsupported and Zero Final Fees

Status: OPEN

Issue:

Real collected quantities may produce fees that
cannot be processed by the selected gateway.

The normal workflow requires successful payment.

Resolution:

Use truthful finalized amounts.

Do not fabricate settlement.

Approve an explicit exception policy before
finalizing affected operations.

Decision:

ADR-PAY-010.

---

### ALIGN-006: Payment Idempotency Persistence

Status: APPROVAL_PENDING

Issue:

The security and API specifications require
durable payment initiation idempotency.

The exact persistent key mapping must be sufficient
for retries and active attempt reuse.

Resolution:

Approve a durable operation identity design.

Update DATABASE.md and API_CONTRACTS.md.

Decision:

ADR-PAY-005.

---

### ALIGN-007: Payment Cancellation Status

Status: REVIEW_REQUIRED

Issue:

Frontend cancellation result pages may appear to
imply an additional payment status.

Resolution:

Keep the four approved payment status values.

Represent payment cancellation using approved
attempt metadata.

Confirm the aggregate request payment status
after conclusive failure or cancellation.

Decision:

ADR-PAY-009.

---

### ALIGN-008: Exact Image Size

Status: SYNC_REQUIRED

Issue:

Earlier documents may describe the maximum size
as 5 MB without defining its byte representation.

Resolution:

Proposed exact limit:

    5242880 bytes

Use the same value across all relevant
validation and test specifications.

Decision:

ADR-IMG-002.

---

### ALIGN-009: Private Image Access

Status: VERIFICATION_PENDING

Issue:

General Cloudinary image URLs are not sufficient
to establish private resource access control.

Resolution:

Verify restricted delivery and actual expiration.

If necessary, approve an additional authenticated
delivery contract.

Decision:

ADR-IMG-003.

---

### ALIGN-010: Light and Dark Mode

Status: SYNC_REQUIRED

Issue:

Earlier UI planning initially considered
a light-only interface.

Resolution:

Replace light-only assumptions with:

    light
    dark
    system

Support five independent accent themes.

The updated UI_GUIDELINES.md is the current
visual design direction.

Decisions:

ADR-UI-001 through ADR-UI-004.

---

### ALIGN-011: Working Brand and Typography

Status: DESIGN_RESOLVED

Issue:

Earlier brainstorming used EcoWaste, Manrope,
and Inter.

The revised UI specification uses EcoCycle,
Geist Sans, and Geist Mono.

Resolution:

Use EcoCycle and Geist as the current working
design proposal.

Keep final identity approval open.

Decision:

ADR-UI-006.

---

### ALIGN-012: Notification Foundation Ordering

Status: ROADMAP_UPDATE_REQUIRED

Issue:

DEVELOPMENT_PLAN.md lists Task 8.4 request creation
before Task 8.5 notification persistence.

Request creation already requires an Admin
notification.

Resolution:

After the collection model and required utilities,
implement the notification foundation before
finalizing request creation.

Suggested effective execution order:

    8.1
    8.2
    8.3
    8.5
    8.4
    8.6 and subsequent eligible tasks

Keep existing task identifiers stable.

Task numbering does not override a required
dependency.

Decision:

ADR-NOT-002.

---

### ALIGN-013: Operator Query Task Overlap

Status: ROADMAP_UPDATE_REQUIRED

Issue:

Task 9.9 introduces operator assigned request
views.

Tasks 10.1 and 10.6 also implement operator
request APIs and UI.

Resolution:

Use Task 9.9 for assignment integration
verification and any explicitly required minimal
read projection.

Use Task 10.1 for the complete operator query
contract.

Use Task 10.6 for the complete assigned requests UI.

Do not independently implement duplicate
operator list modules.

---

### ALIGN-014: Early Payment Experiment Dependencies

Status: ROADMAP_UPDATE_REQUIRED

Issue:

The SSLCommerz feasibility experiment occurs
in Task 5.15.

The normal payment package installation phase
is Phase 11.

Resolution:

Allow only the necessary verified test integration
or isolated experiment dependency in Task 5.15.

Do not implement an unrestricted production
payment shortcut.

Finalize the real payment module in Phase 11.

---

### ALIGN-015: Deferred Environmental Analytics

Status: DESIGN_RESOLVED

Issue:

The public website is implemented in Phase 7.

Real environmental analytics are finalized
in Phase 14.

Resolution:

Build appropriate public presentation components
without fabricated data.

Track completion of real analytics integration
in Task 14.11.

Final homepage acceptance requires the completed
data integration.

---

### ALIGN-016: Frontend and Backend Route Examples

Status: REVIEW_REQUIRED

Issue:

Several planning documents contain illustrative
route paths and endpoint names.

Illustrative routes may differ from the exact
API contract.

Resolution:

Compare all relevant examples against the actual
committed API_CONTRACTS.md.

Use the approved contract as the detailed
endpoint authority.

Do not add duplicate endpoint aliases merely
to satisfy inconsistent examples.

Record approved changes before implementation.

---

### ALIGN-017: Processing and Revenue Terminology

Status: SYNC_REQUIRED

Issue:

Recyclable waste and physically recycled output
may be described interchangeably.

Resolution:

Use processed recyclable weight for the initial
application metric.

Use canonical verified collection payments for
revenue.

Do not count failed attempts or unverified
environmental outcomes.

Decisions:

ADR-ANL-002 and ADR-ANL-003.

---

### ALIGN-018: Mandatory Versus Supporting Features

Status: REVIEW_REQUIRED

Issue:

Some planning additions are not explicitly
listed as mandatory assignment features.

Examples:

- Recycling center CRUD.
- Temporary password enforcement.
- Public environmental aggregate endpoint.
- Operator and Admin profile pages.
- Multiple accent selection.
- Detailed payment reconciliation UI.

Resolution:

Preserve features explicitly requested by the
project owner.

Distinguish assignment requirements from
approved supporting features.

Do not remove a required supporting dependency
merely because it is not separately graded.

Do not introduce additional unrelated scope.

---

### ALIGN-019: Test Scenario References

Status: REVIEW_REQUIRED

Issue:

TEST_CASES.md references earlier test identifier
ranges and example API error codes.

The exact committed identifiers must be verified.

Resolution:

Compare test references against:

- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- UI_GUIDELINES.md

Correct mismatched references.

Preserve stable existing test identifiers.

Do not report planned or duplicate scenarios as
executed tests.

---

### ALIGN-020: Authentication Task Dependencies

Status: ROADMAP_UPDATE_REQUIRED

Issue:

Task 5.3 includes full authentication integration,
while Task 5.8 introduces the frontend auth client.

Resolution:

Treat Task 5.3 as backend configuration and
protocol verification initially.

Complete browser integration after the frontend
authentication client and pages are available.

Keep the final Phase 5 acceptance gate dependent
on actual email/password and Google browser flows.

Do not implement duplicate frontend authentication
clients.

---

### ALIGN-021: Profile Image Feature Dependencies

Status: DESIGN_RESOLVED

Issue:

Profile APIs are implemented in Phase 5.

Image uploads are implemented in Phase 6.

Resolution:

Implement text-based permitted profile fields first.

Complete image-based profile editing after
the approved upload service is ready.

Do not use unrestricted external image URLs as
a temporary production bypass.

---

### ALIGN-022: Collection Start and Recorded Collection

Status: DESIGN_RESOLVED

Issue:

Some workflow diagrams may show SCHEDULED moving
directly to COLLECTED.

The later business and security design includes
an explicit collection start operation.

Resolution:

Collection start remains an operation within
SCHEDULED.

Do not introduce another request status.

Use collectionStartedAt to enforce prohibited
post-start actions.

---

### ALIGN-023: Private Business APIs and Native Auth

Status: SYNC_REQUIRED

Issue:

A general rule requiring JWT authentication for
every private endpoint may be interpreted as
requiring JWTs for native session operations.

Resolution:

Private application REST APIs require the
approved bearer JWT.

Native Better Auth operations follow their
session and protocol requirements.

Provider callbacks follow provider verification.

Do not apply one incompatible authentication
middleware to every route.

---

### ALIGN-024: Required Health Check Behavior

Status: REVIEW_REQUIRED

Issue:

Planning documents refer to both basic health
and dependency readiness through /health.

Resolution:

Confirm the exact readiness contract in
API_CONTRACTS.md.

Return only minimal safe information.

Do not introduce another public health route
without an approved contract.

---

### ALIGN-025: Public Pricing Display

Status: REVIEW_REQUIRED

Issue:

The assignment allows displaying a category price
where available.

The test specification expects active billable
categories to have a valid price.

Resolution:

Do not allow customers to submit a billable
collection request using an unknown price.

The baseline may require valid pricing before
activation of requestable categories.

If informational unpriced categories are needed,
define their behavior explicitly.

Do not represent missing prices as zero or free.

---

## 23. Outstanding Business Decision Register

The following decisions require project owner
approval.

| ID | Decision | Status | Required Before |
|---|---|---|---|
| OPEN-B01 | Operational weight and price limits | OPEN | Category and request validation |
| OPEN-B02 | Zero-fee collection policy | OPEN | Final fee and payment eligibility |
| OPEN-B03 | Unsupported gateway amount policy | OPEN | Phase 11 |
| OPEN-B04 | Emergency operator blocking policy | PROPOSED | Task 6.8 |
| OPEN-B05 | Exceptional post-start operator recovery | OPEN | Operational recovery release |
| OPEN-B06 | Duplicate external charge handling | PROPOSED | Task 11.7 |
| OPEN-B07 | Refund policy and authority | OPEN | Any real refund implementation |
| OPEN-B08 | Final company identity and contact details | OPEN | Public website acceptance |
| OPEN-B09 | Final brand and logo | PROPOSED | Final UI review |
| OPEN-B10 | Customer-only chatbot access | PROPOSED | Task 13.7 |
| OPEN-B11 | Optional authentication enhancements | PROPOSED | Real production release review |
| OPEN-B12 | Final password policy | PROPOSED | Phase 5 |

No unresolved financial exception may be resolved
by inventing successful payment.

No unresolved operator recovery policy may be
resolved by removing authorization restrictions.

---

## 24. Outstanding Technical Verification Register

| ID | Verification | Required Before |
|---|---|---|
| VERIFY-01 | Node.js and backend dependency compatibility | Task 3.1 |
| VERIFY-02 | MongoDB transaction support | Task 3.11 |
| VERIFY-03 | Next.js and UI package compatibility | Task 4.1 |
| VERIFY-04 | Theme initialization and hydration | Tasks 4.3 and 4.4 |
| VERIFY-05 | Better Auth MongoDB adapter ID mapping | Task 5.1 |
| VERIFY-06 | Session-bound JWT payload | Task 5.4 |
| VERIFY-07 | Immediate subsequent-request JWT revocation | Task 5.5 |
| VERIFY-08 | Native authentication endpoint restrictions | Phase 5 |
| VERIFY-09 | Temporary password workflow | Task 5.12 |
| VERIFY-10 | Cross-origin cookies and OAuth | Task 5.13 |
| VERIFY-11 | SSLCommerz sandbox feasibility | Task 5.15 |
| VERIFY-12 | Private Cloudinary delivery and expiration | Phase 6 |
| VERIFY-13 | Shared rate-limit storage | Before affected production release |
| VERIFY-14 | Durable payment idempotency storage | Task 11.2 |
| VERIFY-15 | Provider reconciliation and transaction lookup | Task 11.7 |
| VERIFY-16 | Actual payment concurrency guarantees | Task 11.12 |
| VERIFY-17 | Real SSLCommerz sandbox settlement | Task 11.13 |
| VERIFY-18 | Gemini SDK and model compatibility | Task 13.6 |
| VERIFY-19 | All seven real MongoDB aggregations | Task 14.12 |
| VERIFY-20 | Contrast across ten visual themes | Phase 15 |
| VERIFY-21 | Cross-repository E2E orchestration | Phase 15 |
| VERIFY-22 | Final backend hosting suitability | Phase 16 |
| VERIFY-23 | Production authentication topology | Phase 16 |
| VERIFY-24 | Backup and recovery behavior | Production release review |
| VERIFY-25 | Actual performance targets | Phase 15 |

All verification entries are initially unverified.

Record actual evidence when the corresponding
technical experiment or test is completed.

---

## 25. Planning Blockers and Implementation Gates

### 25.1 Phase 2 Completion Blockers

Before Phase 2 is marked complete:

- Confirm independent repository boundaries.
- Review all shared planning documents.
- Resolve critical contradictory requirements.
- Approve the baseline development roadmap.
- Record outstanding decisions.
- Assign decision resolution stages.
- Create repository-specific AGENTS.md files.
- Create PROGRESS.md.
- Synchronize applicable documentation.

A later technical verification may remain open
when it does not prevent safe foundation work.

### 25.2 Authentication Blockers

Do not release private business features until:

- Better Auth works.
- Application JWT verification works.
- Session revocation behavior is verified.
- Current role and account checks work.
- Native privileged endpoints are restricted.

### 25.3 Collection Blockers

Before collection request and fee implementation:

- Validate operational quantity limits.
- Confirm pricing and rounding.
- Confirm authoritative quote contract.
- Verify reference protection.
- Establish notification persistence.

### 25.4 Payment Blockers

Before normal payment release:

- Resolve gateway amount eligibility.
- Approve zero-fee and unsupported-fee handling.
- Approve durable idempotency storage.
- Verify provider validation.
- Verify concurrency protection.
- Verify reconciliation.
- Verify real sandbox settlement.

### 25.5 Recycling Blockers

Before normal recycling release:

- Verified payment behavior must be established.
- Actual weight records must be authoritative.
- Quantity equality rules must be enforced.
- Completion conditions must be verified.

### 25.6 Production Blockers

Before production readiness claims:

- Resolve production authentication topology.
- Verify HTTPS and security headers.
- Verify private image delivery.
- Review database network access.
- Verify provider credentials and integrations.
- Resolve applicable operational recovery policies.
- Complete mandatory tests.
- Resolve release-blocking defects.

Do not mark the entire application blocked by a
future-stage decision when unrelated safe foundation
work can proceed.

---

## 26. Rejected Alternatives Register

| ID | Alternative | Reason |
|---|---|---|
| REJ-01 | Monorepo | Conflicts with explicit owner requirement |
| REJ-02 | Shared runtime package | Weakens independent repository boundaries |
| REJ-03 | Frontend directly accesses MongoDB | Violates backend security boundary |
| REJ-04 | Second authentication system | Duplicates identity authority |
| REJ-05 | Public Admin or Operator registration | Violates role restrictions |
| REJ-06 | JWT verification by decoding only | No signature assurance |
| REJ-07 | Long-lived persistent browser JWT | Unnecessary credential exposure |
| REJ-08 | Unrestricted generic status mutation | Bypasses business transitions |
| REJ-09 | Client-controlled pricing | Violates financial integrity |
| REJ-10 | Historical price recalculation | Breaks historical snapshots |
| REJ-11 | Floating-point authoritative money | Creates precision risks |
| REJ-12 | Manual Admin payment success | Violates payment verification |
| REJ-13 | Browser success URL as proof | Untrusted payment evidence |
| REJ-14 | Multiple competing payable sessions | Duplicate external charge risk |
| REJ-15 | Recycling before verified payment | Violates normal workflow |
| REJ-16 | Completion with pending waste items | Violates processing integrity |
| REJ-17 | Public permanent collection proof URLs | Private data exposure |
| REJ-18 | Hardcoded production analytics | Violates data accuracy |
| REJ-19 | Light-only interface | Conflicts with owner requirement |
| REJ-20 | Unrelated colors for each page | Breaks design consistency |
| REJ-21 | Accent colors replace status meaning | Financial and operational ambiguity |
| REJ-22 | Unrestricted AI business actions | Security and scope violation |
| REJ-23 | Destructive production testing | Unacceptable data risk |
| REJ-24 | Complete project in one AI task | Poor scope and verification control |
| REJ-25 | Fabricated test results | Invalid quality evidence |

Rejected alternatives may be reconsidered only
through an explicitly approved decision.

Mandatory requirements cannot be overridden by
an engineering preference.

---

## 27. Document Ownership

### 27.1 Shared Documentation

Keep synchronized copies of shared planning
documents in both repositories.

### 27.2 Frontend-Owned Specification

Canonical:

    smart-waste-client/docs/UI_GUIDELINES.md

Synchronized copy:

    smart-waste-server/docs/UI_GUIDELINES.md

### 27.3 Backend-Owned Decision Register

Canonical:

    smart-waste-server/docs/DECISIONS.md

Synchronized copy:

    smart-waste-client/docs/DECISIONS.md

Preserve existing canonical ownership for other
documents.

### 27.4 Repository-Specific Instructions

The following are repository-specific and are
not required to be identical:

- Root AGENTS.md.
- Root README.md.
- Environment templates.
- Package configuration.
- CI workflow.
- Test implementation.
- Deployment configuration.

Do not place a shared application package in
the parent workspace.

---

## 28. Required Documentation Update Procedure

For each approved alignment item:

1. Inspect the actual committed file.
2. Identify the exact conflicting section.
3. Confirm the applicable ADR.
4. Obtain approval if required.
5. Update the canonical specification.
6. Update affected acceptance scenarios.
7. Synchronize the corresponding repository copy.
8. Review the Git diff.
9. Commit the change independently.
10. Mark alignment complete with evidence.

Do not overwrite a complete approved document
merely to change a small affected section.

The proposed changes in this register are not
automatically applied to existing repository files.

Recommended alignment states:

    REVIEW_REQUIRED
    APPROVAL_PENDING
    SYNC_REQUIRED
    ROADMAP_UPDATE_REQUIRED
    VERIFICATION_PENDING
    DESIGN_RESOLVED
    OPEN
    CLOSED

CLOSED requires the appropriate approved document
updates or verification evidence.

---

## 29. AI Agent Decision Rules

AI coding assistants must:

- Read this decision register.
- Follow mandatory architecture constraints.
- Respect accepted business rules.
- Recognize proposed decisions as unapproved.
- Recognize technical verification requirements.
- Identify task-specific blockers.
- Preserve independent repository boundaries.
- Report conflicting documentation.
- Propose explicit changes when needed.
- Preserve security and payment integrity.
- Record actual test results.

AI coding assistants must not:

- Convert OPEN decisions into silent assumptions.
- Treat proposals as mandatory approved requirements.
- Remove security controls to simplify implementation.
- Add undocumented API fields or endpoints.
- Invent provider capabilities.
- Change official status enumerations.
- Fabricate financial transactions.
- Merge independent repositories.
- Invent verification evidence.
- Mark alignment closed without actual review.

When blocked:

    Report the decision ID.
    Explain the dependency.
    Describe the options.
    Recommend a safe approach.
    Wait for approval before material changes.

Continue unrelated authorized tasks when they
are not affected by the blocker.

---

## 30. Decision Approval Record

Initial record:

    Decision register version: 0.1

    Project owner approval:
    Pending review of this consolidated register.

    Previously reported planning completion:
    Tasks 2.1 through 2.10.

    Application implementation:
    Not started according to the reported roadmap.

    Technical verification:
    Not executed as part of this document.

    Local committed file audit:
    Not independently verified.

Before accepting this register:

- Confirm REQUIRED decisions reflect actual
  assignment and owner requirements.
- Confirm ACCEPTED entries match existing
  approved documents.
- Review PROPOSED decisions.
- Confirm OPEN decisions and their deadlines.
- Confirm outstanding verification gates.
- Review cross-document alignment items.

Committing this document records the decision
register.

It does not automatically approve every
PROPOSED or OPEN decision within it.

Record specific approvals explicitly.

---

## 31. Technical References

Better Auth:

- https://better-auth.com/docs
- https://better-auth.com/docs/plugins/jwt
- https://better-auth.com/docs/concepts/session-management
- https://better-auth.com/docs/concepts/cookies

JWT verification:

- https://github.com/panva/jose

MongoDB:

- https://www.mongodb.com/docs/manual/core/transactions/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

Mongoose:

- https://mongoosejs.com/docs/

SSLCommerz:

- https://developer.sslcommerz.com/doc/v4/

Cloudinary:

- https://cloudinary.com/documentation/control_access_to_media

Gemini:

- https://ai.google.dev/gemini-api/docs

Frontend:

- https://nextjs.org/docs
- https://tailwindcss.com/docs
- https://ui.shadcn.com/docs
- https://github.com/pacocoursey/next-themes

Security and accessibility:

- https://cheatsheetseries.owasp.org/
- https://www.w3.org/TR/WCAG22/

Official references support design and integration
review.

They do not establish successful implementation
in this project.

---

## 32. Decision Register Acceptance Criteria

The decision register is ready for baseline review
when:

- Independent repository architecture is protected.
- Core technology decisions are consolidated.
- Authentication authority is defined.
- Session and JWT decisions are documented.
- Authorization and ownership decisions are documented.
- Database decisions are documented.
- Historical pricing decisions are documented.
- Collection workflow decisions are documented.
- Payment idempotency decisions are documented.
- Payment exception policies are tracked.
- Operator lifecycle exceptions are tracked.
- Recycling and analytics decisions are documented.
- API compatibility rules are documented.
- Private image delivery requirements are documented.
- Notification consistency is defined.
- AI assistant scope is defined.
- Light, Dark and System modes are preserved.
- Multiple accent color themes are preserved.
- Testing decisions are documented.
- Independent deployment is preserved.
- Cross-document inconsistencies are identified.
- Outstanding decisions have resolution gates.
- Rejected alternatives are recorded.
- AI agent decision boundaries are defined.
- Owner approval requirements are explicit.

No application implementation, test execution,
provider integration, or deployment is claimed
to be complete by this decision register alone.

---

## 33. Next Planning Task

After this document has been reviewed,
synchronized, and committed:

    Task 2.12: AGENTS.md

Create independent root-level agent instruction
files for:

    smart-waste-client
    smart-waste-server

The agent instructions must preserve all mandatory
requirements and approved decisions in this
register.

Unresolved decisions must remain visible in
PROGRESS.md.

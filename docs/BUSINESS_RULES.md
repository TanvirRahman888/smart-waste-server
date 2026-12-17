
# Smart Waste Collection & Recycling Platform

## Business Rules and Workflow Specification

- Version: 0.1
- Status: Proposed Business Rules
- Requirements Reference: docs/REQUIREMENTS.md
- Architecture Reference: docs/ARCHITECTURE.md
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo

---

## 1. Purpose

This document defines the business rules, workflow restrictions,
state transitions, validation requirements, financial calculations,
payment processing rules, recycling operations, and reporting
definitions of the Smart Waste Collection & Recycling Platform.

All backend services must enforce the rules defined in this
document.

Frontend validation and UI restrictions must not replace
backend enforcement.

Mandatory assignment requirements take precedence over proposed
implementation policies.

Any unresolved business decision must be documented rather than
silently implemented.

---

## 2. General Business Principles

BR-GEN-01: Backend Authority

The Express backend is the authoritative source for:

- User identity.
- User roles.
- Account activation status.
- Category availability.
- Service area availability.
- Unit prices.
- Estimated collection fees.
- Final collection fees.
- Request status.
- Payment status.
- Recycling status.
- Dashboard statistics.

The frontend must not make authoritative business decisions.

BR-GEN-02: Resource Ownership

Customers may access only their own private resources.

Operators may manage only collection requests assigned to them.

Admins may access authorized administrative resources.

BR-GEN-03: Historical Integrity

Historical collection, payment, and recycling information must
remain accurate even when current master data changes.

BR-GEN-04: Valid State Transitions

Business entities must follow their approved state transitions.

No generic unrestricted status update operation is permitted.

BR-GEN-05: Concurrent Operations

Business rules must remain valid when multiple requests are
processed concurrently.

Use atomic database operations, conditional updates, unique
indexes, and transactions where appropriate.

BR-GEN-06: Server-Controlled Metadata

The backend must generate authoritative:

- Record identifiers.
- Request numbers.
- Creation timestamps.
- Update timestamps.
- Status history timestamps.
- Payment verification timestamps.

Do not trust client-provided server metadata.

---

## 3. User and Account Rules

### 3.1 Supported Roles

BR-USR-01:

The system must support exactly three roles:

- customer
- operator
- admin

Unauthenticated visitors are guests, not a fourth user role.

### 3.2 Customer Registration

BR-USR-02:

Public email/password registration must collect:

- Full name.
- Email address.
- Password.
- Phone number.

Requirements:

- Required fields must be validated.
- Email addresses must be unique.
- Passwords must be handled securely by Better Auth.
- Public registration must always create a customer account.
- Public registration must not accept privileged roles.
- Public registration must not allow account activation controls.

BR-USR-03: Google Authentication

New accounts created through public Google authentication must
receive the customer role.

Existing accounts must retain their assigned roles.

Google authentication must not downgrade or elevate an existing
user's role.

Account linking must follow secure Better Auth mechanisms.

### 3.3 Profile Completion

BR-USR-04:

Google authentication may not provide a phone number.

A customer without the required profile information may log in
but must complete the required profile fields before submitting
a collection request.

Required customer profile information:

- Full name.
- Valid email address.
- Valid phone number.

Profile images remain optional.

### 3.4 Admin Accounts

BR-USR-05:

Admin accounts must be created through an authorized initial
setup procedure.

There must be no public admin registration endpoint.

Default admin credentials must not be hardcoded.

Admin credentials must be securely provided during initialization.

The initial setup procedure must be safe to run repeatedly
without creating duplicate admin accounts.

### 3.5 Operator Accounts

BR-USR-06:

Only an authenticated and authorized admin may create an
operator account.

Required information:

- Full name.
- Unique email address.
- Phone number.
- Temporary password.

Operator accounts must be created through supported Better Auth
server-side account creation mechanisms.

Proposed security policy:

- Require operators to change their temporary passwords
  after the first successful login.
- Restrict normal collection operations until the required
  password change has been completed.

Exact implementation will be defined in SECURITY.md.

### 3.6 Role Modification

BR-USR-07:

Users must not be able to modify their own roles.

Profile update operations must allow only explicitly permitted
fields.

The role field must not be accepted by general profile update
operations.

Operator management must not expose unrestricted role changes.

### 3.7 Account Activation

BR-USR-08:

Only active operators may receive new collection assignments.

Inactive accounts must not perform protected business operations,
even when a previously issued JWT remains cryptographically valid.

Proposed operator deactivation policy:

- Operators with unresolved collection requests must not be
  deactivated until those requests are safely resolved.
- Eligible pre-collection requests may be reassigned first.
- Requests whose collection has started must be completed
  by the assigned operator before normal deactivation.

Exceptional operational cases require an explicitly approved
recovery policy.

### 3.8 Account Deletion

BR-USR-09:

Unused operator accounts may be deleted by Admin.

Operators referenced by historical collection records must
be deactivated instead of deleted.

Do not remove authentication identities in ways that break
historical collection or payment records.

---

## 4. Waste Category Rules

### 4.1 Category Information

BR-CAT-01:

Each waste category must contain:

- Category name.
- Description.
- Category image.
- Accepted waste examples.
- Collection price per kilogram.
- Active or inactive status.

Category images are mandatory.

Accepted waste examples support public category information
and AI assistant context.

### 4.2 Category Validation

BR-CAT-02:

Category names must not be empty.

Category names must be unique under the selected name
normalization policy.

Descriptions must not be empty.

Category images must reference valid uploaded images.

Proposed pricing policy:

- Active categories available for pickup must have a valid
  collection unit price.
- The unit price must be greater than zero.
- The unit price must support at most two decimal places
  when expressed in BDT.
- Missing prices must not silently become zero.

Inactive categories may remain unavailable while their
pricing information is being prepared.

### 4.3 Category Availability

BR-CAT-03:

Only active categories may appear in:

- Homepage dynamic category sections.
- Public waste category listings.
- Available collection service listings.
- New customer collection request forms.
- Platform-specific accepted waste information supplied to AI.

Public category detail endpoints must not expose inactive
categories as currently available collection services.

### 4.4 Price Updates

BR-CAT-04:

Admins may update current category prices.

Updated prices apply only to newly created collection requests.

Existing requests must retain their saved applicable prices.

Existing estimated and final fees must not be recalculated
using updated category prices.

### 4.5 Category Deactivation

BR-CAT-05:

Inactive categories cannot be selected in new requests.

Deactivation must not invalidate historical requests.

Existing valid requests may continue using their saved
category information and unit prices.

### 4.6 Category Deletion

BR-CAT-06:

A category may be permanently deleted only when it has never
been referenced by a collection request.

Referenced categories must be deactivated instead of deleted.

The deletion restriction must apply regardless of whether
the referencing request is completed, cancelled, or rejected.

Creation and deletion operations must be coordinated to prevent
a category from being deleted while a new request references it.

---

## 5. Service Area Rules

### 5.1 Service Area Information

BR-AREA-01:

Each service area must contain:

- Area name.
- City or district.
- Short description.
- Active or inactive status.

Area names must be unambiguous within their associated city
or district.

### 5.2 Area Availability

BR-AREA-02:

Customers may submit new collection requests only for active
service areas.

The backend must verify the area's current active status
during request creation.

A client-provided address must not bypass service area
validation.

### 5.3 Area Deactivation

BR-AREA-03:

Inactive service areas must not appear as selectable areas
in new collection request forms.

Existing requests must retain their historical pickup details.

Area deactivation must not automatically cancel existing
collection requests.

### 5.4 Area Deletion

BR-AREA-04:

Unused service areas may be deleted.

Referenced service areas must be deactivated instead of
permanently deleted.

Historical area information must remain available for
collection records and reporting.

---

## 6. Collection Request Rules

### 6.1 Request Creation Eligibility

BR-REQ-01:

Only an authenticated customer with an active account and
complete required profile information may create a collection
request.

Admins and operators must not create customer requests
through customer-only endpoints.

### 6.2 Category Selection

BR-REQ-02:

A collection request must contain at least one waste category.

Multiple waste categories are permitted in a single request.

The same category must not appear more than once in the
same request.

Every selected category must exist and be active at the time
the request is created.

### 6.3 Estimated Weight

BR-REQ-03:

Each selected category must have an estimated weight.

Estimated weights must:

- Be valid numeric values.
- Be greater than zero.
- Use kilograms in the user interface.
- Respect the supported weight precision.
- Remain within configured safe operational limits.

Negative, missing, infinite, or invalid weights are prohibited.

Estimated weights are used for planning and initial pricing.

They are not the basis of the final collection fee.

### 6.4 Optional Waste Information

BR-REQ-04:

Each selected waste category may contain:

- Optional waste description.
- Optional waste image.

Optional images must satisfy upload validation and ownership
requirements.

### 6.5 Pickup Information

BR-REQ-05:

Each request must include:

- Pickup address.
- Active service area.
- Preferred pickup date.
- Preferred pickup time slot.

Additional instructions are optional.

Pickup addresses must not be empty.

Preferred pickup dates and time slots must represent a
valid future collection window at the time of submission.

Same-day pickup is allowed only when the selected time
slot has not already started.

Preferred pickup dates are customer preferences, not
confirmed schedules.

### 6.6 Time Slots

BR-REQ-06:

Use a consistent set of supported pickup time slots.

Proposed initial time slots:

- 09:00 to 11:00
- 11:00 to 13:00
- 14:00 to 16:00
- 16:00 to 18:00

Time slots use the Asia/Dhaka timezone.

Available slots may be maintained as backend configuration.

Complex route optimization and operator capacity planning
are not required.

The operator is responsible for confirming a feasible
collection schedule.

### 6.7 Request Number

BR-REQ-07:

Every collection request must have a unique,
human-readable request number.

Proposed format:

    WC-YYYY-NNNNNN

Example:

    WC-2026-000001

Request numbers must be generated by the backend.

Use an atomic sequence or another concurrency-safe
generation mechanism.

Enforce uniqueness through a database index.

Do not use collection document count plus one as a
request-number generation strategy.

Request numbers are immutable after creation.

Sequence gaps are acceptable.

### 6.8 Customer Information

BR-REQ-08:

The customer identity must be derived from the verified
authentication context.

The backend must not trust a customerId supplied by the
frontend.

Save the canonical customer reference and relevant customer
information snapshot with the collection request.

### 6.9 Category and Price Snapshot

BR-REQ-09:

For every selected category, save:

- Category reference.
- Category name snapshot.
- Estimated weight.
- Applicable unit price snapshot.
- Optional description.
- Optional image reference.

The backend must load authoritative prices from the database.

Client-provided prices must not determine the saved price.

The saved unit price becomes immutable after request creation.

### 6.10 Estimated Fee

BR-REQ-10:

The backend must calculate the estimated collection fee
using the saved category prices and estimated weights.

Formula:

    Estimated Fee =
    Sum of (Estimated Weight x Saved Unit Price)

The frontend may calculate a preview for display purposes.

The backend-calculated amount is authoritative.

If prices change between review and submission, return the
updated quote and require customer confirmation before creating
the request with a different estimated amount.

The final saved prices must be revalidated during submission.

### 6.11 Initial Request State

BR-REQ-11:

New collection requests must have:

- requestStatus: REQUESTED
- paymentStatus: UNPAID
- operatorId: null
- confirmedSchedule: null
- collectionStartedAt: null
- actual weights: null
- finalFee: null

Each selected waste item starts with:

- processingStatus: PENDING

Recycling quantities must remain unset until processing.

A final fee that has not been calculated must be represented
as null, not as zero.

### 6.12 Request Submission

BR-REQ-12:

After successful submission:

- Persist the complete request.
- Create the initial status history entry.
- Return the unique request number.
- Display a confirmation message.
- Make the request available in the Admin dashboard.
- Create an appropriate admin notification.

Repeated submissions should be protected against accidental
duplicate creation using a suitable idempotency mechanism.

### 6.13 Request Editing

BR-REQ-13:

A submitted collection request must not allow unrestricted
editing of:

- Selected categories.
- Estimated quantities.
- Saved unit prices.
- Customer ownership.
- Pickup information.
- Request status.
- Payment status.

If a customer entered incorrect information before collection
starts, the proposed initial policy is to cancel the request
and create a corrected request.

Complex request amendment workflows are not required.

---

## 7. Request Status State Machine

### 7.1 Official Request Statuses

BR-STS-01:

Use exactly these nine request statuses:

- REQUESTED
- APPROVED
- REJECTED
- SCHEDULED
- COLLECTED
- AWAITING_PAYMENT
- PAID
- COMPLETED
- CANCELLED

Do not introduce additional request status values without
an approved requirement change.

### 7.2 Normal Workflow

    REQUESTED
        |
        v
    APPROVED
        |
        v
    SCHEDULED
        |
        v
    COLLECTED
        |
        v
    AWAITING_PAYMENT
        |
        v
    PAID
        |
        v
    COMPLETED

### 7.3 Allowed State Transitions

BR-STS-02:

| Current Status | Next Status | Authorized Actor | Condition |
|---|---|---|---|
| None | REQUESTED | Customer | Valid new request |
| REQUESTED | APPROVED | Admin | Active operator assigned |
| REQUESTED | REJECTED | Admin | Rejection reason provided |
| APPROVED | REJECTED | Admin | Collection not started |
| SCHEDULED | REJECTED | Admin | Collection not started |
| REQUESTED | CANCELLED | Customer or Admin | Collection not started |
| APPROVED | CANCELLED | Customer or Admin | Collection not started |
| SCHEDULED | CANCELLED | Customer or Admin | Collection not started |
| APPROVED | SCHEDULED | Assigned operator | Valid confirmed schedule |
| SCHEDULED | COLLECTED | Assigned operator | Actual weights recorded |
| COLLECTED | AWAITING_PAYMENT | Backend | Final fee calculated and saved |
| AWAITING_PAYMENT | PAID | Backend | Successful payment verified |
| PAID | COMPLETED | Assigned operator | All waste items processed |

Customer cancellation requires resource ownership.

Operator actions require assignment ownership.

Admin actions require administrative authorization.

System-driven transitions must not be directly controlled
by frontend status values.

### 7.4 Same-State Operations

BR-STS-03:

Some valid operations do not change the request status.

| Operation | Required Status | Resulting Status |
|---|---|---|
| Reassign operator | APPROVED | APPROVED |
| Reassign operator | SCHEDULED | SCHEDULED |
| Update confirmed schedule | SCHEDULED | SCHEDULED |
| Start collection | SCHEDULED | SCHEDULED |
| Initiate payment | AWAITING_PAYMENT | AWAITING_PAYMENT |
| Payment fails | AWAITING_PAYMENT | AWAITING_PAYMENT |
| Payment cancelled | AWAITING_PAYMENT | AWAITING_PAYMENT |
| Record recycling | PAID | PAID |

All relevant operation-specific conditions must still pass.

Repeated successful payment callbacks must be handled
idempotently without changing a COMPLETED request back to PAID.

### 7.5 Terminal Statuses

BR-STS-04:

The following are terminal request statuses:

- REJECTED
- CANCELLED
- COMPLETED

Terminal requests must not return to normal workflow states.

Rejected and cancelled requests must not be reopened.

Completed requests must not be changed back to earlier
workflow states.

Historical information remains available to authorized users.

### 7.6 Invalid Transitions

BR-STS-05:

The backend must reject all unauthorized or unsupported
state transitions.

Examples:

- REQUESTED to COLLECTED.
- APPROVED to PAID.
- SCHEDULED to COMPLETED.
- AWAITING_PAYMENT to COMPLETED.
- CANCELLED to APPROVED.
- COMPLETED to SCHEDULED.

Use a consistent conflict response for invalid business
state transitions.

---

## 8. Admin Approval and Rejection

### 8.1 Request Approval

BR-APR-01:

Only Admin may approve collection requests.

Approval requires:

- Current request status is REQUESTED.
- A valid operator exists.
- The selected operator is active.
- The request has not been cancelled or rejected.

Approval and operator assignment must be saved as one
consistent business operation.

After approval:

- Save assigned operator ID.
- Save approval timestamp.
- Save approving admin identity.
- Change request status to APPROVED.
- Create status history entry.
- Notify the customer.
- Notify the assigned operator.

### 8.2 Request Rejection

BR-APR-02:

Admin may reject a request only before collection begins.

Eligible statuses:

- REQUESTED
- APPROVED
- SCHEDULED

The collectionStartedAt field must remain unset.

A non-empty rejection reason is mandatory.

After rejection:

- Set request status to REJECTED.
- Save rejection reason.
- Save rejecting admin identity.
- Save rejection timestamp.
- Create status history entry.
- Notify the customer.
- Notify the assigned operator if applicable.

Preserve historical assignment and schedule information.

### 8.3 Operator Reassignment

BR-APR-03:

Admin may reassign an operator only before collection begins.

Eligible statuses:

- APPROVED
- SCHEDULED

Requirements:

- The replacement operator must exist.
- The replacement operator must be active.
- The replacement operator must differ from the current operator.
- Collection must not have started.
- A reassignment reason should be recorded.

Preserve previous assignment information in history.

After reassignment:

- Update the assigned operator.
- Notify the previous operator.
- Notify the replacement operator.
- Notify the customer.

The previous operator immediately loses permission to manage
the reassigned request.

### 8.4 Reassignment After Scheduling

BR-APR-04:

Proposed policy:

When an already scheduled request is reassigned:

- Keep the request status as SCHEDULED.
- Preserve the existing confirmed schedule.
- Allow the replacement operator to confirm or revise it.
- Record schedule confirmation by the replacement operator.
- Notify the customer when the confirmed schedule changes.

The replacement operator must confirm the schedule before
starting collection.

Do not introduce a backward transition from SCHEDULED to
APPROVED solely because of reassignment.

---

## 9. Request Cancellation Rules

### 9.1 Customer Cancellation

BR-CAN-01:

Customers may cancel only their own collection requests.

Eligible statuses:

- REQUESTED
- APPROVED
- SCHEDULED

Cancellation is prohibited if collectionStartedAt is set.

Cancellation is prohibited after waste collection begins.

### 9.2 Admin Cancellation

BR-CAN-02:

Admin may cancel a collection request before collection starts.

Admin cancellation must include a reason.

Admin cancellation must not bypass collection or payment
record integrity.

### 9.3 Cancellation Result

BR-CAN-03:

After successful cancellation:

- Set request status to CANCELLED.
- Save cancellation timestamp.
- Save cancelling user identity.
- Save cancellation reason when provided.
- Create status history entry.
- Notify relevant users.

Do not delete cancelled requests.

A request cancelled before collection retains its unpaid
payment status.

### 9.4 Cancellation and Collection Race Conditions

BR-CAN-04:

Starting collection and cancelling a request are mutually
exclusive operations.

Use atomic conditional updates to ensure that both actions
cannot succeed against the same pre-collection state.

If collection starts first, cancellation must fail.

If cancellation succeeds first, collection must not start.

---

## 10. Pickup Scheduling and Collection

### 10.1 Scheduling

BR-COL-01:

Only the assigned active operator may confirm a pickup schedule.

The request must have status APPROVED.

The operator must provide:

- Confirmed pickup date.
- Confirmed pickup time slot.

The confirmed pickup window must be valid and must not
already have started at the time of confirmation.

The confirmed schedule may differ from the customer's
preferred schedule.

After confirmation:

- Save confirmed pickup information.
- Set request status to SCHEDULED.
- Record schedule confirmation timestamp.
- Record schedule-confirming operator identity.
- Create status history entry.
- Notify the customer.

### 10.2 Rescheduling

BR-COL-02:

An assigned active operator may revise the confirmed schedule
while the request is SCHEDULED and collection has not started.

Preserve previous schedule information in history.

The replacement schedule must be valid.

Notify the customer when the confirmed schedule changes.

Rescheduling does not introduce a new request status.

### 10.3 Collection Start

BR-COL-03:

To distinguish scheduled requests from requests whose physical
collection has started, use collectionStartedAt.

The operator must explicitly start collection before recording
the completed collection.

Requirements:

- Request status must be SCHEDULED.
- Operator must be the current assigned operator.
- Operator account must be active.
- The confirmed schedule must exist.
- The current operator must have confirmed the schedule.
- Request must not be cancelled or rejected.

After starting:

- Set collectionStartedAt using server time.
- Record a COLLECTION_STARTED history event.
- Keep request status as SCHEDULED.

COLLECTION_STARTED is a history event, not a new request status.

After collection starts:

- Customer cancellation is prohibited.
- Admin cancellation is prohibited.
- Admin rejection is prohibited.
- Operator reassignment is prohibited.
- Rescheduling is prohibited.

### 10.4 Actual Weight Recording

BR-COL-04:

Only the assigned active operator may record actual waste
collection quantities.

Requirements:

- Request status must be SCHEDULED.
- Collection must have started.
- Every selected category must have an actual weight.
- Actual weights must be valid and non-negative.
- Actual weights must respect supported precision.
- Actual weights must remain within safe operational limits.
- Categories must match the original selected categories.

An actual weight may be zero for an individual category
when no waste of that category was collected.

An actual weight may be greater or less than its estimated
weight.

Estimated weights are not hard collection limits.

Do not permit duplicate or unrelated category records.

### 10.5 Collection Evidence

BR-COL-05:

The operator may provide:

- Optional collection proof image.
- Optional collection notes.

The collection date is required.

The collection date must be consistent with collection start
and must not represent a future completed collection.

The server must also record the actual submission timestamp.

### 10.6 Collection Submission

BR-COL-06:

After successful collection recording:

- Save actual collected weights.
- Save collection proof image if provided.
- Save collection notes if provided.
- Save collection date.
- Save collection record submission timestamp.
- Set request status to COLLECTED.
- Create status history entry.
- Notify the customer.

The backend must then calculate the final collection fee.

### 10.7 Collection Record Integrity

BR-COL-07:

Actual weights must not be changed through unrestricted
request update operations.

Once actual quantities have been finalized, normal operators
must not modify them.

After payment initiation, actual weights and final fees must
remain immutable.

An exceptional correction workflow would require a separately
approved policy and is outside the normal assignment flow.

---

## 11. Money and Weight Conventions

### 11.1 Currency

BR-MNY-01:

Use BDT as the collection fee currency.

The user interface displays monetary values in taka.

The database stores authoritative monetary values in integer
minor currency units.

    1 BDT = 100 poisha

Examples:

| Display Value | Stored Value |
|---|---:|
| BDT 10.00 | 1000 |
| BDT 25.50 | 2550 |
| BDT 100.75 | 10075 |

Monetary values must not be negative.

### 11.2 Weight

BR-MNY-02:

Display waste weights in kilograms.

Store authoritative weights in integer grams.

    1 kilogram = 1000 grams

Examples:

| Display Weight | Stored Weight |
|---|---:|
| 1 kg | 1000 |
| 2.5 kg | 2500 |
| 0.125 kg | 125 |

Support up to three decimal places when weight is entered
in kilograms.

Reject unsupported precision rather than silently rounding
input weights.

### 11.3 Decimal Input Conversion

BR-MNY-03:

Convert decimal input to integer representation using a
consistent decimal-safe conversion strategy.

Avoid unrestricted floating-point financial arithmetic.

Validate that:

- Input is finite.
- Input uses supported precision.
- Stored values are safe integers.
- Intermediate calculations do not overflow safe limits.

### 11.4 Currency Rounding

BR-MNY-04:

Proposed rounding policy:

Calculate each waste category subtotal independently.

Round each subtotal to the nearest whole poisha using
round-half-up for non-negative amounts.

Then sum the rounded subtotals.

Use the same rounding policy for estimated and final fees.

For a non-negative integer numerator:

    subtotalMinor =
    floor((weightGrams * unitPriceMinor + 500) / 1000)

This formula assumes that intermediate multiplication and
addition are performed with safe integer arithmetic.

Use BigInt or another suitable exact arithmetic approach
when required.

### 11.5 Rounding Example

Weight:

    1.255 kg = 1255 grams

Price:

    BDT 7.50/kg = 750 poisha/kg

Calculation:

    1255 * 750 / 1000
    = 941.25 poisha

Rounded subtotal:

    941 poisha = BDT 9.41

A half-poisha result must round upward.

---

## 12. Estimated and Final Fee Rules

### 12.1 Estimated Fee

BR-FEE-01:

The estimated collection fee is calculated using the
estimated weight of every selected category and its saved
unit price.

    Estimated Fee =
    Sum of rounded estimated category subtotals

Save the estimated collection fee when the request is created.

The estimated fee must remain available for historical
comparison.

### 12.2 Final Fee

BR-FEE-02:

The final collection fee is calculated exclusively on the
backend.

    Final Fee =
    Sum of rounded actual category subtotals

Use:

- Actual collected weights.
- Saved request-time unit prices.
- The approved monetary rounding policy.

Never use current category prices to recalculate an
existing collection request.

### 12.3 Calculation Example

| Category | Estimated KG | Actual KG | Saved Price/KG |
|---|---:|---:|---:|
| Plastic | 10 | 12 | BDT 10 |
| Paper | 5 | 4 | BDT 5 |
| Metal | 2 | 3 | BDT 20 |

Estimated fee:

    (10 x 10) + (5 x 5) + (2 x 20)
    = BDT 165

Final fee:

    (12 x 10) + (4 x 5) + (3 x 20)
    = BDT 200

### 12.4 Final Fee Authority

BR-FEE-03:

Customers, operators, and admins must not enter arbitrary
final collection amounts.

The operator may record actual quantities only.

The backend must derive the final fee from validated
stored values.

### 12.5 Final Fee Finalization

BR-FEE-04:

Final fee calculation requires:

- Request status is COLLECTED.
- Every selected waste item has an actual weight.
- All actual weights are valid.
- Every saved unit price is valid.

After successful calculation:

- Save category-level final subtotals.
- Save the final collection fee.
- Save final fee calculation timestamp.
- Set request status to AWAITING_PAYMENT.
- Preserve payment status as UNPAID.
- Create status history entry.
- Notify the customer.

The normal collection operation may automatically perform
final fee calculation without requiring another operator action.

Preserve both logical workflow events in the request history.

Collection recording and final fee calculation must be
transactionally consistent or safely recoverable if interrupted.

### 12.6 Fee Immutability

BR-FEE-05:

After the final fee has been finalized:

- Saved category prices remain immutable.
- Actual collected quantities remain immutable.
- The final payable amount remains immutable.

Payment retries must use the same authoritative final amount.

### 12.7 Gateway Amount Limits

BR-FEE-06:

The payment integration must respect the selected gateway's
supported transaction amount range.

SSLCommerz documentation currently specifies an amount range
of BDT 10.00 to BDT 500,000.00.

Confirm the applicable merchant and sandbox limits during
payment integration.

Do not create unsupported payment sessions.

Do not silently increase or decrease the calculated final fee
to satisfy gateway limits.

### 12.8 Zero-Fee and Unsupported-Fee Collections

BR-FEE-07:

Actual collected quantities may result in:

- A final fee of zero.
- A positive fee below the gateway minimum.
- A fee above the gateway maximum.

The assignment requires verified payment before recycling,
but does not define a workflow for these cases.

Until an explicit resolution is approved:

- Preserve the accurately calculated final fee.
- Keep the request in AWAITING_PAYMENT.
- Do not initiate an unsupported payment session.
- Do not automatically mark the request as PAID.
- Do not fabricate a successful payment transaction.
- Display an appropriate explanation.
- Flag the request for administrative review.
- Do not allow normal recycling or completion.

These cases remain open business decisions.

Possible future solutions may include an approved zero-fee
settlement policy or an explicitly documented collection
pricing policy.

No minimum fee, surcharge, or payment bypass may be added
without approval.

---

## 13. Payment Business Rules

### 13.1 Payment Gateway

BR-PAY-01:

Integrate exactly one payment gateway.

Selected implementation proposal:

- SSLCommerz.

Use sandbox mode during development and assignment testing.

### 13.2 Payment Statuses

BR-PAY-02:

Use exactly four application payment statuses:

- UNPAID
- PENDING
- PAID
- FAILED

Request status and payment status must remain separate.

Gateway-specific response values must be mapped to the
application's supported payment statuses.

Raw gateway outcomes may be stored separately.

### 13.3 Payment Eligibility

BR-PAY-03:

Only the authenticated customer who owns the collection
request may initiate its payment.

Payment initiation requires:

- Customer account is active.
- Request belongs to the customer.
- Request status is AWAITING_PAYMENT.
- Final fee has been calculated.
- Final fee is within supported gateway limits.
- No verified successful payment exists.
- No unresolved payable gateway session can cause duplicate
  charging.

The backend must reject unauthorized payment initiation.

### 13.4 Authoritative Payment Amount

BR-PAY-04:

Read the payable amount from the saved final collection fee.

Do not trust payment amounts provided by the frontend.

Use the saved currency and immutable final amount.

Convert stored minor units to the gateway's required
decimal amount format.

### 13.5 Payment Attempt Creation

BR-PAY-05:

Every gateway payment attempt must have a unique internal
attempt identifier.

Persist relevant attempt information before or as part of
gateway session initialization.

Each attempt must reference:

- Collection request.
- Customer.
- Expected payment amount.
- Expected currency.
- Merchant transaction identifier.
- Attempt creation timestamp.
- Current payment status.

Failed attempts must not overwrite historical successful
or unsuccessful attempt records.

### 13.6 Payment Session

BR-PAY-06:

Payment sessions must be created by Express.

The frontend receives the authorized gateway redirect URL.

After a valid payment initiation:

- Request status remains AWAITING_PAYMENT.
- Payment status becomes PENDING.

The customer completes payment using the gateway's
supported payment interface.

Do not collect or store sensitive card credentials directly.

### 13.7 Gateway Callback Handling

BR-PAY-07:

Support gateway callbacks for:

- Successful payment.
- Failed payment.
- Cancelled payment.
- Instant Payment Notification (IPN).

Gateway callbacks must not depend on the customer's browser
session or JWT.

Treat callback data as untrusted until verified.

A successful frontend redirect does not prove payment success.

### 13.8 Server-Side Verification

BR-PAY-08:

Before marking a payment as successful, the backend must:

1. Identify the existing internal payment attempt.
2. Contact the gateway using the documented server-side
   verification mechanism.
3. Verify the gateway's successful transaction result.
4. Verify the expected merchant transaction identifier.
5. Verify the expected payment amount.
6. Verify the expected currency.
7. Verify the relevant merchant or gateway context.
8. Match the attempt with its saved collection request.
9. Verify that the payment has not already been processed.
10. Check that the request is eligible for settlement.

For SSLCommerz, documented successful validation responses
include VALID and VALIDATED.

A previously validated gateway transaction must still pass
local idempotency and transaction-matching checks.

Risk-flagged, ambiguous, or mismatched transactions must
be held for reconciliation rather than accepted automatically.

### 13.9 Successful Payment

BR-PAY-09:

After successful server-side verification:

- Save verified gateway transaction information.
- Set the successful payment record status to PAID.
- Set collection request paymentStatus to PAID.
- Set collection request requestStatus to PAID.
- Save verified payment timestamp.
- Create payment verification history entry.
- Create customer notification.

Persist payment and collection request changes atomically.

A successfully verified payment must not be lost when
the customer's browser closes before returning.

### 13.10 Failed Payment

BR-PAY-10:

When a payment is conclusively confirmed as failed:

- Mark the corresponding payment attempt as FAILED.
- Preserve the failed attempt information.
- Set request paymentStatus to FAILED if no newer active
  attempt or successful payment exists.
- Keep request status as AWAITING_PAYMENT.
- Allow a safe retry.

Do not mark the request as PAID.

A gateway communication timeout alone does not conclusively
prove that a payment failed.

### 13.11 Cancelled Payment

BR-PAY-11:

When a customer cancels the gateway payment process:

- Preserve the gateway cancellation outcome.
- Record the corresponding attempt as FAILED after confirming
  that it cannot subsequently settle successfully.
- Record cancellation as the failure reason or gateway outcome.
- Set request paymentStatus to FAILED when appropriate.
- Keep request status as AWAITING_PAYMENT.
- Allow a safe retry after reconciliation.

If settlement remains uncertain, retain PENDING until resolved.

Do not introduce CANCELLED as an additional application
payment status.

Payment cancellation does not cancel the collection request.

### 13.12 Payment Retry

BR-PAY-12:

Customers may retry failed or cancelled payment attempts.

A retry requires:

- Request status remains AWAITING_PAYMENT.
- No verified successful payment exists.
- The previous attempt is conclusively unsuccessful or
  otherwise proven unable to charge the customer.
- The saved final payment amount remains unchanged.

Create a new unique attempt identifier for a new gateway attempt.

Do not overwrite previous payment attempts.

### 13.13 Duplicate Transaction Prevention

BR-PAY-13:

A verified gateway transaction must be processed only once.

Enforce uniqueness using appropriate database indexes.

Repeated callback and IPN delivery must not:

- Create duplicate successful payment records.
- Increase total revenue more than once.
- Duplicate payment completion notifications.
- Duplicate request state transitions.
- Reopen completed collection requests.

Idempotent repeated verification should return the existing
successful result where appropriate.

### 13.14 One Successful Payment per Request

BR-PAY-14:

A collection request must have at most one canonical
successful payment record.

Use:

- Unique gateway transaction constraints.
- A partial unique index for successful request payments.
- Atomic conditional database updates.
- Transactional payment finalization.
- Concurrency-safe payment initiation.

These database constraints protect internal records.

They do not independently guarantee that an external payment
gateway cannot charge a customer more than once.

Prevent concurrent payable sessions whenever possible.

### 13.15 Concurrent Payment Initiation

BR-PAY-15:

Multiple simultaneous Pay Now requests must not create
multiple independently payable sessions.

Reserve the payment attempt using an atomic operation.

A repeated initiation request should reuse the existing
eligible session or return a pending-attempt response.

If session creation times out, reconcile the existing attempt
before creating a replacement.

Do not release payment protection merely because a local
timeout has elapsed.

### 13.16 Late and Conflicting Gateway Responses

BR-PAY-16:

A late failure or cancellation response must not overwrite
an already verified successful payment.

If an older attempt reports successful settlement after
another attempt was accepted:

- Do not create a second canonical successful payment.
- Preserve the unexpected gateway settlement information.
- Flag the duplicate external charge for reconciliation.
- Do not increase recognized collection revenue twice.
- Do not perform an unapproved automatic refund.

Refund automation is not required by the assignment.

Unexpected external charges require an authorized resolution
process.

### 13.17 Payment Reconciliation

BR-PAY-17:

Payment attempts with uncertain outcomes must be reconciled
using the gateway's supported transaction query or verification
mechanism.

Examples:

- Customer closes the browser.
- Gateway response times out.
- IPN delivery is delayed.
- Database update fails after external payment.
- Contradictory callback results arrive.

Provide a safe backend reconciliation mechanism.

A complex distributed queue is not required.

The reconciliation operation must be idempotent.

### 13.18 Payment History

BR-PAY-18:

Customers may view only their own payment records.

Display:

- Collection request number.
- Transaction identifier.
- Payment amount.
- Payment method when available.
- Payment date when available.
- Payment status.
- Payment result details.

Failed and cancelled attempts may be displayed with
appropriate explanatory information.

Do not expose sensitive gateway credentials or raw
sensitive payment response data.

---

## 14. Payment Status State Machine

BR-PST-01:

Normal payment flow:

    UNPAID
       |
       v
    PENDING
       |
       +-------> PAID
       |
       +-------> FAILED
                    |
                    v
                 PENDING

An authenticated payment retry may transition FAILED to PENDING.

Verified PAID is terminal for normal payment processing.

A failure must never change PAID back to FAILED.

A browser redirect must not cause a status transition.

A conclusive gateway settlement may resolve an older failed
attempt through reconciliation when no other successful
payment exists.

BR-PST-02:

Valid combinations:

| Request Status | Payment Status |
|---|---|
| REQUESTED | UNPAID |
| APPROVED | UNPAID |
| SCHEDULED | UNPAID |
| COLLECTED | UNPAID |
| REJECTED | UNPAID |
| CANCELLED | UNPAID |
| AWAITING_PAYMENT | UNPAID |
| AWAITING_PAYMENT | PENDING |
| AWAITING_PAYMENT | FAILED |
| PAID | PAID |
| COMPLETED | PAID |

Any combination outside the approved rules must be
investigated as an inconsistent application state.

---

## 15. Recycling Center Rules

### 15.1 Recycling Center Information

BR-RC-01:

A simple admin-managed recycling center module is the
proposed implementation.

Each recycling center should contain:

- Center name.
- Location or address.
- City or district.
- Optional contact information.
- Optional description.
- Active or inactive status.

Only Admin may manage recycling center master data.

### 15.2 Center Availability

BR-RC-02:

Only active recycling centers may be selected in new
recycling processing records.

Recycling center selection remains optional unless a future
approved business policy requires it.

### 15.3 Historical Center Information

BR-RC-03:

Existing processing records must preserve their recycling
center information.

Referenced recycling centers must not be permanently deleted.

Deactivate previously referenced centers instead.

No external recycling center API integration is required.

---

## 16. Waste Sorting and Recycling Rules

### 16.1 Recycling Eligibility

BR-REC-01:

Only the assigned active operator may record recycling
information.

Recycling requires:

- Request status is PAID.
- Payment status is PAID.
- Successful payment has been verified and persisted.
- Actual waste collection has been recorded.
- Final fee has been finalized.

An operator cannot process recycling for another operator's
assigned request.

### 16.2 Processing Statuses

BR-REC-02:

Use exactly two processing statuses:

- PENDING
- PROCESSED

Every selected waste category maintains its own processing
status independently.

Initial processing status is PENDING.

### 16.3 Processing Information

BR-REC-03:

For each selected waste category, record:

- Existing actual collected weight.
- Recyclable weight.
- Non-recyclable weight.
- Optional recycling center reference.
- Processing notes.
- Processing status.
- Processing timestamp.
- Processing operator identity.

The actual collected weight is read from the existing
collection record.

The recycling form must not modify that actual weight.

### 16.4 Weight Validation

BR-REC-04:

Recyclable and non-recyclable weights must:

- Be valid numeric values.
- Be non-negative.
- Use the supported weight precision.
- Not individually exceed the actual collected weight.

Mandatory formula:

    Recyclable Weight + Non-Recyclable Weight
    = Actual Collected Weight

Perform authoritative validation using integer grams.

### 16.5 Valid Processing Examples

| Actual KG | Recyclable KG | Non-Recyclable KG | Result |
|---:|---:|---:|---|
| 20 | 15 | 5 | Valid |
| 20 | 20 | 0 | Valid |
| 20 | 0 | 20 | Valid |
| 20 | 10 | 5 | Invalid |
| 20 | 15 | 10 | Invalid |
| 20 | -5 | 25 | Invalid |
| 0 | 0 | 0 | Valid |

A selected category with zero collected weight may be
processed with zero recyclable and non-recyclable weights,
provided the overall request is eligible for recycling.

### 16.6 Processing Completion

BR-REC-05:

After successfully validating and saving a category's
processing information:

- Set its processing status to PROCESSED.
- Save processing timestamp.
- Save processing operator identity.
- Make authorized recycling information available for display.

Recording one category does not automatically complete the
entire collection request.

### 16.7 Processing Record Correction

BR-REC-06:

Proposed initial policy:

While the request remains PAID, the assigned operator may
correct a processing record if:

- Payment remains verified.
- The original collected weight remains unchanged.
- All updated processing information passes validation.
- The correction is recorded in history.

Once the request becomes COMPLETED, normal processing
records become read-only.

### 16.8 Recycling Reporting Accuracy

BR-REC-07:

Recyclable weight represents waste classified as suitable
for recycling.

Non-recyclable weight represents waste classified as unsuitable
for recycling under the recorded processing decision.

Do not claim independently verified physical recycling output
unless such confirmation actually exists.

For the assignment's recycling dashboard:

- Use validated processed recyclable quantities as the
  operational recycling metric.
- Clearly describe this metric in the interface.
- Do not count unprocessed waste as recycled.

Complex recycling batch and transportation management
are outside scope.

---

## 17. Collection Completion Rules

BR-CMP-01:

Only the assigned active operator may complete a request.

Required conditions:

- Request status is PAID.
- Payment status is PAID.
- A verified successful payment record exists.
- Every selected waste category has processing status PROCESSED.
- Every processing record satisfies weight validation.
- Collection and final fee information are present.

BR-CMP-02:

If any category remains PENDING, completion must fail.

BR-CMP-03:

After successful completion:

- Set request status to COMPLETED.
- Save completion timestamp.
- Save completing operator identity.
- Create status history entry.
- Notify the customer.
- Display the complete recycling summary.
- Update applicable dashboard statistics through database
  queries.

BR-CMP-04:

Completed requests must not be reopened or normally edited.

Repeated completion requests must not create duplicate
completion events or notifications.

---

## 18. Notification Rules

### 18.1 Notification Recipients

BR-NOT-01:

Create notifications for the following events:

| Event | Recipient |
|---|---|
| New collection request | Active admins |
| Request approved | Customer and assigned operator |
| Request rejected | Customer and assigned operator when applicable |
| Operator reassigned | Customer, previous operator, new operator |
| Pickup scheduled | Customer |
| Pickup rescheduled | Customer |
| Request cancelled by customer | Admin and assigned operator when applicable |
| Request cancelled by admin | Customer and assigned operator when applicable |
| Waste collected | Customer |
| Final fee available | Customer |
| Payment completed | Customer and assigned operator |
| Request completed | Customer |

### 18.2 Notification Content

BR-NOT-02:

Notifications should contain:

- Recipient identity.
- Event type.
- Title.
- User-friendly message.
- Related collection request reference when applicable.
- Read status.
- Creation timestamp.

New notifications start as unread.

### 18.3 Notification Ownership

BR-NOT-03:

Users may view and update the read status of their own
notifications only.

Users must not access another user's notifications.

### 18.4 Notification Consistency

BR-NOT-04:

Notifications must correspond to successful business events.

Do not send approval notifications for failed approval
operations.

Do not send successful payment notifications before
verification.

Persist notifications consistently with the underlying
business operation or use a recoverable post-operation process.

Prevent duplicate notifications for repeated callbacks
and repeated idempotent operations.

### 18.5 Notification Delivery

BR-NOT-05:

Use database-backed in-app notifications.

Normal REST API fetching is sufficient.

Email, SMS, and WebSocket delivery are not mandatory.

---

## 19. Status History and Audit Rules

BR-HIS-01:

Each collection request must maintain a chronological history
of important workflow events.

Record:

- Event type.
- Previous status.
- New status where applicable.
- Actor identity.
- Actor role or system designation.
- Event timestamp.
- Relevant reason or safe metadata.

The system designation is not an additional user role.

BR-HIS-02:

Record important events including:

- Request creation.
- Approval.
- Rejection.
- Operator reassignment.
- Schedule confirmation.
- Rescheduling.
- Collection started.
- Collection recorded.
- Final fee calculated.
- Payment verified.
- Recycling record saved or corrected.
- Request cancelled.
- Request completed.

BR-HIS-03:

History event names must not be confused with official
request status values.

BR-HIS-04:

Status history must be server-controlled.

Users must not edit or delete status history entries.

BR-HIS-05:

Write status history consistently with the associated
business operation.

Use status history to construct the customer-facing
collection timeline.

---

## 20. Dashboard Statistics Rules

### 20.1 General Statistics Principles

BR-ANA-01:

All dashboard statistics must be generated from actual
database records.

Do not hardcode statistics.

Do not use estimated quantities to calculate actual
collected waste.

Do not include unverified payments in revenue.

Do not double-count requests when unwinding multiple
waste category records.

### 20.2 Customer Statistics

BR-ANA-02:

Scope all customer metrics to requests or payment records
owned by the authenticated customer.

| Metric | Calculation |
|---|---|
| Total Requests | Count all owned requests |
| Pending Requests | Count owned REQUESTED requests |
| Scheduled Pickups | Count owned SCHEDULED requests |
| Completed Collections | Count owned COMPLETED requests |
| Total Waste Collected | Sum owned recorded actual weights |
| Total Amount Paid | Sum owned verified successful payments |

Recent collection requests:

- Include only the authenticated customer's requests.
- Sort by creation date descending.
- Return a limited number of records.

Request status overview:

- Group owned requests by current request status.

### 20.3 Operator Statistics

BR-ANA-03:

Scope operator statistics to requests currently assigned
to the authenticated operator.

| Metric | Calculation |
|---|---|
| Total Assigned Requests | Count all currently assigned records |
| New Assigned Requests | Count assigned APPROVED requests |
| Scheduled Pickups | Count assigned SCHEDULED requests |
| Collected Requests | Count assigned COLLECTED, AWAITING_PAYMENT, and PAID requests |
| Completed Requests | Count assigned COMPLETED requests |
| Total Collected Weight | Sum actual recorded weights of assigned requests |

The Collected Requests card represents collected but not
yet completed requests.

Collection statistics must use actual collection records.

Waste category distribution must use actual collected
quantities grouped by category.

### 20.4 Admin Statistics

BR-ANA-04:

Admin metrics may include authorized platform-wide records.

| Metric | Calculation |
|---|---|
| Total Customers | Count accounts with customer role |
| Total Operators | Count accounts with operator role |
| Total Collection Requests | Count all collection requests |
| Pending Requests | Count REQUESTED requests |
| Scheduled Pickups | Count SCHEDULED requests |
| Completed Requests | Count COMPLETED requests |
| Total Waste Collected | Sum all recorded actual weights |
| Total Recycled Waste | Sum processed recyclable weights |
| Total Revenue | Sum verified canonical successful payments |

Total Operators includes active and inactive existing
operator accounts.

An active operator count may be displayed separately.

Total Recycled Waste uses the operational metric described
in BR-REC-07 and must not imply independently verified
recycling output.

### 20.5 Collected Waste Eligibility

BR-ANA-05:

Actual waste collection statistics include valid recorded
actual weights from requests in:

- COLLECTED
- AWAITING_PAYMENT
- PAID
- COMPLETED

Only records with a successfully persisted collection
record are eligible.

Do not exclude collected waste merely because payment is
still pending.

Do not count estimated weights from uncollected requests.

### 20.6 Revenue Eligibility

BR-ANA-06:

Revenue represents the gross verified collection fees
successfully paid by customers.

Include:

- Canonical verified successful payment records.

Exclude:

- UNPAID requests.
- PENDING attempts.
- FAILED attempts.
- Cancelled attempts.
- Unverified gateway responses.
- Duplicate external settlements pending reconciliation.

Do not sum collectionRequests.finalFee to calculate revenue.

Gateway fees and merchant net settlement amounts are
separate financial concepts.

### 20.7 Monthly Collection Requests

BR-ANA-07:

Group collection requests by their creation month.

Count every request once.

Use a consistent reporting date range.

The default reporting range may be the current month
and previous five calendar months.

### 20.8 Monthly Waste Collection

BR-ANA-08:

Group actual collected waste by the recorded collection date.

Sum actual collected quantities for each reporting month.

Do not group actual collection statistics using request
creation dates.

### 20.9 Monthly Revenue

BR-ANA-09:

Group verified successful payment amounts by the gateway's
confirmed payment date where available and trustworthy.

Otherwise, use the persisted verified payment timestamp
under a documented reporting convention.

Do not use request creation date or payment attempt
creation date as the payment completion date.

### 20.10 Waste Category Distribution

BR-ANA-10:

Group collected waste items by their stable category reference.

Sum actual collected weight.

Use preserved category information for historical labels.

Category price or name changes must not split the same
historical category into unrelated groups.

### 20.11 Area-Wise Statistics

BR-ANA-11:

Group collected waste records by their saved service area
reference.

Calculate:

- Collection count.
- Total actual collected weight.
- Completed request count where applicable.

Count each collection request only once for request-count
metrics.

Preserve historical area information.

### 20.12 Recycling Statistics

BR-ANA-12:

Calculate recycling statistics from waste items whose
processing status is PROCESSED.

Calculate:

- Total recyclable weight.
- Total non-recyclable weight.
- Total processed weight.

Formula:

    Total Processed Weight =
    Total Recyclable Weight + Total Non-Recyclable Weight

Recyclable percentage:

    (Total Recyclable Weight / Total Processed Weight) x 100

When total processed weight is zero, return a zero
percentage or an explicit no-data representation.

Do not divide by zero.

Do not treat unprocessed collected waste as non-recyclable.

### 20.13 Recycling Center Performance

BR-ANA-13:

Group successfully processed waste items by their saved
recycling center reference.

Calculate:

- Total recyclable weight associated with each center.
- Number of processed waste items.
- Number of distinct associated collection requests
  where applicable.

Waste processed without a selected recycling center must
not be attributed to an invented center.

Display it separately when useful.

### 20.14 Request Status Distribution

BR-ANA-14:

Group collection requests by their current request status.

Every request belongs to exactly one current status group.

Return zero counts for supported statuses with no records
where required by the frontend.

### 20.15 Date and Timezone Rules

BR-ANA-15:

Use Asia/Dhaka for calendar-based reporting boundaries.

Store actual event timestamps in UTC.

Preserve local date-only and time-slot information as
appropriate for pickup scheduling.

Use consistent inclusive start and exclusive end boundaries
for timestamp-based report ranges.

Avoid double-counting records across adjacent periods.

### 20.16 Empty Database

BR-ANA-16:

When no eligible records exist:

- Return zero for numeric summary metrics.
- Return empty or zero-filled chart series as appropriate.
- Display meaningful empty states.

Do not generate invented data to populate dashboards.

---

## 21. Search, Filtering, Sorting and Pagination

BR-QRY-01:

Implement backend-driven search, filtering, sorting, and
pagination for relevant list endpoints.

BR-QRY-02:

Supported request search fields may include:

- Request number.
- Customer name.
- Other explicitly authorized fields.

BR-QRY-03:

Support appropriate filters:

- Request status.
- Payment status.
- Category.
- Service area.
- Date range.
- Active or inactive status.

BR-QRY-04:

Only allow documented sorting fields and directions.

Use a stable secondary sorting key when necessary.

BR-QRY-05:

Proposed pagination conventions:

- Default page: 1.
- Default page size: 10.
- Maximum page size: 100.

Validate pagination input.

BR-QRY-06:

Resource ownership and role restrictions must apply before
search, filtering, counting, and pagination results are returned.

Search parameters must never bypass authorization.

---

## 22. Data Deletion and Preservation

BR-DEL-01:

Waste categories, operators, service areas, and recycling
centers may be permanently deleted only when eligible and
unused.

BR-DEL-02:

Referenced master records should be deactivated rather than
permanently deleted.

BR-DEL-03:

Collection requests containing collection or payment records
must never be deleted through normal application operations.

BR-DEL-04:

Proposed stricter initial policy:

Do not expose permanent collection request deletion at all.

Use REJECTED or CANCELLED for eligible pre-collection requests.

Preserve all request history.

BR-DEL-05:

Verified successful payment records must not be deleted or
overwritten by normal application operations.

BR-DEL-06:

Historical record preservation must not depend solely on
frontend confirmation dialogs.

Backend restrictions are mandatory.

---

## 23. Image Upload Rules

BR-IMG-01:

Waste category images are required.

Other supported image uploads are optional:

- Customer profile image.
- Operator profile image.
- Waste image.
- Collection proof image.

BR-IMG-02:

Proposed supported image formats:

- JPEG.
- PNG.
- WebP.

Proposed maximum image size:

    5 MB per image

Validate file content, not only file names or client MIME types.

BR-IMG-03:

Uploads require appropriate authentication and authorization.

Users must not attach image references that they are not
authorized to use.

BR-IMG-04:

Store appropriate Cloudinary image references and metadata.

Do not expose image hosting secrets.

BR-IMG-05:

Replacing or deleting a current image must not break
historical records that reference an earlier image.

Private waste and collection proof images must have
appropriate access restrictions.

---

## 24. AI Assistant Business Rules

BR-AI-01:

The AI assistant is a general waste management and
recycling information assistant.

It may:

- Explain waste categories.
- Suggest suitable categories.
- Explain recycling methods.
- Explain accepted waste information.
- Explain collection request creation.
- Explain the platform workflow.
- Provide waste reduction tips.

BR-AI-02:

Platform-specific accepted waste information must be based
on actual active category information supplied by the backend.

If information is unavailable, the assistant must acknowledge
that limitation.

BR-AI-03:

The AI assistant must not invent:

- Customer collection records.
- Operator assignments.
- Payment information.
- Transaction IDs.
- Recycling completion records.
- Platform statistics.

BR-AI-04:

The AI assistant must not directly:

- Create collection requests.
- Approve or reject requests.
- Assign operators.
- Modify collection records.
- Initiate payments.
- Mark payments as successful.
- Complete collection requests.

BR-AI-05:

The initial AI endpoint should be available to authenticated
customers.

Public guest access may be considered later but is not
required for the initial implementation.

BR-AI-06:

The AI service must enforce:

- Input length limits.
- Bounded conversation history.
- Rate limits.
- Appropriate error handling.
- Server-side API key protection.

The assistant must not receive unnecessary private user
or payment information.

---

## 25. Validation and Error Rules

BR-VAL-01:

Validate all external input on the backend.

Frontend validation is additional user experience support.

BR-VAL-02:

Reject unauthorized role, identity, price, status, and
ownership fields in client mutation payloads.

Use explicit allowed fields.

BR-VAL-03:

Use consistent application error codes.

Proposed error codes:

- AUTHENTICATION_REQUIRED
- INVALID_TOKEN
- ACCESS_DENIED
- ACCOUNT_INACTIVE
- PROFILE_INCOMPLETE
- VALIDATION_ERROR
- RESOURCE_NOT_FOUND
- RESOURCE_CONFLICT
- INVALID_STATUS_TRANSITION
- CATEGORY_INACTIVE
- AREA_INACTIVE
- OPERATOR_INACTIVE
- COLLECTION_ALREADY_STARTED
- REQUEST_NOT_CANCELLABLE
- REQUEST_NOT_REASSIGNABLE
- PRICE_CHANGED
- PAYMENT_ALREADY_PAID
- PAYMENT_ATTEMPT_PENDING
- PAYMENT_NOT_VERIFIED
- PAYMENT_AMOUNT_MISMATCH
- PAYMENT_AMOUNT_UNSUPPORTED
- INVALID_RECYCLING_WEIGHT
- PROCESSING_INCOMPLETE
- EXTERNAL_SERVICE_ERROR

Exact error contracts will be defined in API_CONTRACTS.md.

BR-VAL-04:

Proposed HTTP error mapping:

| Situation | HTTP Status |
|---|---|
| Missing or invalid authentication | 401 |
| Insufficient role permission | 403 |
| Resource not found or ownership-hidden resource | 404 |
| Conflicting operation or invalid business state | 409 |
| Invalid input fields | 422 |
| Request rate limit exceeded | 429 |
| Unexpected server failure | 500 |
| External service unavailable | 503 |

Do not expose internal error details or another user's
private record information.

---

## 26. Transaction and Concurrency Rules

BR-TXN-01:

Use conditional updates for sensitive state transitions.

The update condition must include relevant fields such as:

- Resource ID.
- Expected current status.
- Current owner or assigned operator.
- Collection start state.
- Payment state.
- Record version where necessary.

BR-TXN-02:

Use database transactions for operations that must
consistently modify multiple documents.

Examples:

- Verified payment record and collection request settlement.
- Payment completion and associated notification.
- Request creation and required reference protection.
- Master data deletion and reference integrity checks.

BR-TXN-03:

Do not keep database transactions open while waiting for
external payment or AI network requests.

Perform external calls outside long-running database
transactions and reconcile their results safely.

BR-TXN-04:

A database transaction alone does not automatically prevent
every cross-document race condition.

Master data reference checks must use a suitable coordination
strategy when concurrent creation and deletion are possible.

BR-TXN-05:

Important unique constraints should include:

- Collection request number.
- Internal payment attempt identifier.
- Merchant transaction identifier.
- Verified gateway transaction identifier when available.
- Canonical successful payment per collection request.
- Notification event key where applicable.

BR-TXN-06:

Retries must not repeat completed business side effects.

Handle duplicate key conflicts and repeated operations
safely.

---

## 27. Critical Business Rule Acceptance Tests

The following scenarios must be covered during implementation.

| Test ID | Scenario | Expected Result |
|---|---|---|
| BR-T01 | Public signup sends admin role | Customer role only or rejected input |
| BR-T02 | Customer profile has no phone | Request creation blocked |
| BR-T03 | Request contains inactive category | Rejected |
| BR-T04 | Request contains inactive area | Rejected |
| BR-T05 | Same category submitted twice | Rejected |
| BR-T06 | Estimated weight is negative | Rejected |
| BR-T07 | Client submits manipulated unit price | Backend price remains authoritative |
| BR-T08 | Category price changes before submission | Updated quote requires confirmation |
| BR-T09 | Category price changes after creation | Saved price remains unchanged |
| BR-T10 | Customer approves own request | Access denied |
| BR-T11 | Admin assigns inactive operator | Rejected |
| BR-T12 | Operator views another operator's request | Access denied |
| BR-T13 | Operator collects unapproved request | Rejected |
| BR-T14 | Customer cancels before collection starts | Allowed |
| BR-T15 | Customer cancels after collection starts | Rejected |
| BR-T16 | Cancellation and collection start occur concurrently | Only one valid action succeeds |
| BR-T17 | Admin reassigns after collection starts | Rejected |
| BR-T18 | Operator records negative actual weight | Rejected |
| BR-T19 | Operator submits unselected waste category | Rejected |
| BR-T20 | Actual weight differs from estimate | Allowed when valid |
| BR-T21 | Operator submits arbitrary final fee | Rejected or ignored safely |
| BR-T22 | Final fee uses saved category prices | Correct calculation |
| BR-T23 | Zero or unsupported final fee | No fabricated payment |
| BR-T24 | Customer initiates another customer's payment | Access denied |
| BR-T25 | Customer visits fake success URL | Request remains unpaid |
| BR-T26 | Gateway amount does not match expected amount | Payment not accepted automatically |
| BR-T27 | Gateway callback arrives twice | Processed once |
| BR-T28 | Concurrent Pay Now requests | No duplicate payable session |
| BR-T29 | Gateway session creation times out | Reconciliation before replacement |
| BR-T30 | Payment fails | Request remains AWAITING_PAYMENT |
| BR-T31 | Failed payment retried safely | New eligible attempt created |
| BR-T32 | Late failure arrives after verified payment | PAID remains unchanged |
| BR-T33 | Successful callback arrives after completion | COMPLETED remains unchanged |
| BR-T34 | Operator records recycling before payment | Rejected |
| BR-T35 | Recycling quantities do not match actual weight | Rejected |
| BR-T36 | Inactive recycling center selected | Rejected |
| BR-T37 | Request completed with pending waste category | Rejected |
| BR-T38 | All categories processed after verified payment | Completion allowed |
| BR-T39 | Used waste category deleted | Rejected |
| BR-T40 | Unpaid final fee included in revenue | Excluded |
| BR-T41 | Dashboard contains no database records | Zero or empty statistics |
| BR-T42 | User accesses another user's notifications | Access denied |
| BR-T43 | AI invents a payment transaction | Must not present fabricated records |
| BR-T44 | Inactive operator uses old JWT | Protected operation denied |
| BR-T45 | Verified payment persisted but browser closes | Payment remains correctly recorded |
| BR-T46 | Master data deletion races with request creation | Historical integrity preserved |
| BR-T47 | Payment notification callback repeated | One logical notification |
| BR-T48 | Unprocessed waste included in recycling totals | Excluded |

Detailed automated and manual test specifications will be
defined in TEST_CASES.md.

---

## 28. Business Policy Decisions

The following implementation policies are proposed for the
initial project.

| Decision ID | Policy | Status |
|---|---|---|
| BUS-01 | Default public registration role is customer | Required |
| BUS-02 | Google users complete missing phone information before requesting pickup | Proposed |
| BUS-03 | Save category prices at request creation | Required |
| BUS-04 | Use collectionStartedAt without adding a request status | Proposed |
| BUS-05 | Use integer minor units for money | Proposed |
| BUS-06 | Use integer grams for weight | Proposed |
| BUS-07 | Use round-half-up per category subtotal | Proposed |
| BUS-08 | Use BDT currency | Proposed |
| BUS-09 | Use Asia/Dhaka for schedules and reporting | Proposed |
| BUS-10 | Use CANCELLED as terminal request status | Required |
| BUS-11 | Preserve gateway cancellation as an attempt outcome | Proposed |
| BUS-12 | Allow safe payment retries only after prior attempt resolution | Proposed |
| BUS-13 | Use simple admin-managed recycling centers | Proposed |
| BUS-14 | Preserve historical master data references | Required |
| BUS-15 | Disable permanent collection request deletion | Proposed |
| BUS-16 | Treat REQUESTED as pending request count | Proposed |
| BUS-17 | Calculate revenue from verified successful payments | Required |
| BUS-18 | Use processed recyclable weight as operational recycling metric | Proposed |
| BUS-19 | Require temporary operator password change | Proposed |
| BUS-20 | Preserve confirmed schedule during operator reassignment | Proposed |
| BUS-21 | Use server-defined pickup time slots | Proposed |
| BUS-22 | Use a five-megabyte image upload limit | Proposed |
| BUS-23 | Require confirmation when quoted prices change | Proposed |
| BUS-24 | Prevent deactivation of operators with unresolved assignments | Proposed |

These policies must be reviewed and recorded in DECISIONS.md.

---

## 29. Remaining Open Decisions

The following items are not yet finalized:

1. Zero-fee collection settlement policy.
2. Handling collection fees outside gateway-supported limits.
3. Exceptional operator replacement after collection begins.
4. Exceptional correction of finalized actual weight records.
5. Exact maximum allowed collection quantity.
6. Exact supported text length and field validation limits.
7. Exact payment reconciliation timing and operational procedure.
8. Refund and duplicate external charge resolution procedure.
9. Exact authentication session revocation strategy.
10. Exact database schema field names and indexes.
11. Exact API endpoint contracts and idempotency key format.

Normal feature implementation must not silently bypass these
unresolved cases.

Where appropriate, fail safely and preserve accurate records
until an approved recovery policy is available.

Items outside the assignment's mandatory scope should not
introduce unnecessary application complexity.

---

## 30. Related Documentation

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- TEST_CASES.md
- DECISIONS.md
- DEVELOPMENT_PLAN.md

Technical payment reference:

- https://developer.sslcommerz.com/doc/v4/

Verify gateway limits, response formats, and verification
requirements against the selected merchant integration before
implementation.

---

## 31. Business Rules Acceptance Criteria

The business rules are ready for implementation when:

- All three roles have defined business responsibilities.
- Request status transitions are explicitly defined.
- Payment statuses remain separate from request statuses.
- Processing statuses remain separate from both.
- Collection start behavior is defined.
- Cancellation and rejection restrictions are defined.
- Operator assignment rules are defined.
- Price snapshots are immutable.
- Money and weight precision are defined.
- Final fees are calculated exclusively on the backend.
- Payment verification and idempotency rules are defined.
- Recycling quantity validation is defined.
- Completion requirements are defined.
- Historical record protection is defined.
- Dashboard statistics have explicit calculation rules.
- Remaining open decisions are documented.

This document describes proposed and required system behavior.

It does not claim that any business operation has already
been implemented or tested.


# Smart Waste Collection & Recycling Platform

## User Permissions and Authorization Specification

- Version: 0.1
- Status: Proposed Authorization Specification
- Requirements Reference: docs/REQUIREMENTS.md
- Architecture Reference: docs/ARCHITECTURE.md
- Business Rules Reference: docs/BUSINESS_RULES.md
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo

---

## 1. Purpose

This document defines the authentication requirements,
role-based permissions, resource ownership restrictions,
administrative privileges, and authorization rules of the
Smart Waste Collection & Recycling Platform.

The application must enforce authorization on the Express
backend.

Frontend authorization is intended to improve user experience
and must never replace backend authorization.

All developers and AI coding assistants must follow this
document together with the requirements, architecture, and
business rules.

Mandatory assignment requirements take precedence over
proposed authorization policies.

---

## 2. Authorization Principles

PERM-GEN-01: Deny by Default

An operation must be denied unless the authenticated user
has explicit permission to perform it.

Missing authorization rules must not result in unrestricted
access.

PERM-GEN-02: Least Privilege

Users must receive only the permissions required for their
assigned responsibilities.

PERM-GEN-03: Backend Authority

The backend determines the authenticated user's identity,
current role, account status, and resource permissions.

Client-provided identity and role information must not be
trusted.

PERM-GEN-04: Resource Ownership

Having a valid role does not automatically grant access to
every resource belonging to that role.

Customers may access only their own private resources.

Operators may manage only their assigned collection requests.

PERM-GEN-05: Business State Validation

A user with the correct role and resource ownership must
still satisfy the relevant business state requirements.

PERM-GEN-06: No Implicit Admin Bypass

Admin permissions must be explicitly defined.

Admin must not bypass payment verification, fee calculation,
collection validation, or recycling completion rules.

PERM-GEN-07: Consistent Enforcement

Authorization must apply to:

- Resource retrieval.
- Resource creation.
- Resource updates.
- Resource deletion.
- Search results.
- Filtered results.
- Pagination.
- Dashboard statistics.
- File access.
- Business workflow actions.

---

## 3. User Roles

### 3.1 Supported Roles

PERM-ROLE-01:

The system must support exactly three user roles.

| Role | Description |
|---|---|
| customer | Requests waste collection services |
| operator | Manages assigned collection and recycling activities |
| admin | Manages authorized administrative operations |

Use lowercase role values consistently.

Do not introduce additional user roles.

### 3.2 Guest

A guest is an unauthenticated visitor.

Guest is not a database user role.

Guests may access public website information and public
authentication operations.

Guests cannot access private dashboards or business records.

### 3.3 Backend System

The backend system performs trusted automated operations.

Examples:

- Request number generation.
- Estimated fee calculation.
- Final fee calculation.
- Payment verification.
- Payment state updates.
- Notification generation.
- Status history creation.
- Dashboard aggregation.

The system designation is not a user role.

A frontend client must never authenticate as system.

System operations must be triggered through trusted backend
services or verified external integration events.

---

## 4. Authentication and Account Permissions

### 4.1 Public Registration

PERM-AUTH-01:

Public email/password registration may create customer
accounts only.

The frontend must not provide a role selection field.

The backend must prevent public registration from creating
admin or operator accounts.

Do not accept public input for:

- role
- isActive
- account activation state
- administrative privileges
- password change enforcement flags
- server-controlled authentication metadata

### 4.2 Google Authentication

PERM-AUTH-02:

New public Google accounts must receive the customer role.

Existing users must retain their assigned roles.

Google authentication and account linking must not grant
additional privileges.

### 4.3 Admin Account Creation

PERM-AUTH-03:

Admin accounts must be created through an authorized initial
setup procedure.

No public admin registration operation is allowed.

The initial admin setup operation must not be exposed as
an unrestricted HTTP endpoint.

### 4.4 Operator Account Creation

PERM-AUTH-04:

Only an authorized active admin may create operator accounts.

Operator creation must use supported Better Auth server-side
account creation mechanisms.

The role must be assigned by the backend.

Do not allow public clients to invoke privileged authentication
administration operations.

### 4.5 Authentication Configuration

PERM-AUTH-05:

Better Auth must remain the authoritative authentication
system.

Any native Better Auth endpoint or enabled plugin operation
must follow the project's authorization restrictions.

Do not assume that protecting custom Express business routes
automatically protects privileged Better Auth operations.

Review authentication configuration and native endpoints for
potential role modification or account management bypasses.

### 4.6 Account Status

PERM-AUTH-06:

Private business operations require an active account.

A valid JWT alone must not grant access to an inactive account.

The backend must verify the authoritative current account
status and role.

Inactive operators must not:

- Receive new assignments.
- Schedule pickups.
- Start collection.
- Record actual weights.
- Record recycling information.
- Complete collection requests.
- Access private assigned collection records.

Logout and specifically approved account recovery operations
may remain available.

### 4.7 Profile Completion

PERM-AUTH-07:

Customers who authenticate through Google without a phone
number may access their own permitted dashboard resources.

They must complete required profile information before
creating a collection request.

Profile completion does not change the user's role.

### 4.8 Temporary Operator Password

PERM-AUTH-08:

Under the proposed temporary password policy, newly created
operators must change their temporary passwords before
performing normal collection operations.

Until password change is completed, allow only the
authentication and account operations necessary to:

- Verify their identity.
- Change the temporary password.
- View the required password-change instructions.
- Log out.

The exact implementation will be defined in SECURITY.md.

---

## 5. Public Resource Permissions

PERM-PUB-01:

The public website must remain accessible without login.

| Resource or Operation | Guest | Customer | Operator | Admin |
|---|---|---|---|---|
| View homepage | Allow | Allow | Allow | Allow |
| View About Us | Allow | Allow | Allow | Allow |
| View Services | Allow | Allow | Allow | Allow |
| View active waste categories | Allow | Allow | Allow | Allow |
| View active category details | Allow | Allow | Allow | Allow |
| View active service area information | Allow | Allow | Allow | Allow |
| View Privacy Policy | Allow | Allow | Allow | Allow |
| View Terms and Conditions | Allow | Allow | Allow | Allow |
| View approved public impact statistics | Allow | Allow | Allow | Allow |
| Public registration | Allow | Deny | Deny | Deny |
| Login | Allow | Already authenticated | Already authenticated | Already authenticated |

Authenticated users should normally be redirected away from
Login and Register pages.

Public impact statistics, if included, must be aggregated
and must not expose private user or collection information.

PERM-PUB-02:

Public category and service endpoints must expose only
information intended for public viewing.

Public endpoints must not expose:

- Inactive category records as available services.
- Private customer information.
- Operator account details.
- Collection addresses.
- Payment records.
- Internal audit data.
- Authentication records.
- Private file references.

---

## 6. Dashboard Access Permissions

PERM-DASH-01:

Each role must access its own dashboard.

| Route | Guest | Customer | Operator | Admin |
|---|---|---|---|---|
| /dashboard | Deny | Allow | Deny | Deny |
| /dashboard/request-pickup | Deny | Allow | Deny | Deny |
| /dashboard/requests | Deny | Allow | Deny | Deny |
| /dashboard/requests/[id] | Deny | Own only | Deny | Deny |
| /dashboard/payments | Deny | Own only | Deny | Deny |
| /dashboard/profile | Deny | Allow | Deny | Deny |
| /operator/dashboard | Deny | Deny | Allow | Deny |
| /operator/requests | Deny | Deny | Assigned only | Deny |
| /operator/requests/[id] | Deny | Deny | Assigned only | Deny |
| /operator/recycling | Deny | Deny | Assigned only | Deny |
| /operator/profile | Deny | Deny | Allow | Deny |
| /admin/dashboard | Deny | Deny | Deny | Allow |
| /admin/categories | Deny | Deny | Deny | Allow |
| /admin/operators | Deny | Deny | Deny | Allow |
| /admin/areas | Deny | Deny | Deny | Allow |
| /admin/requests | Deny | Deny | Deny | Allow |
| /admin/recycling-centers | Deny | Deny | Deny | Allow |
| /admin/profile | Deny | Deny | Deny | Allow |

Operator profile, admin profile, and recycling center
management routes are proposed supporting routes.

Admin accesses collection information through administrative
pages rather than impersonating customers or operators.

PERM-DASH-02:

Unauthenticated users attempting to access private dashboard
pages must be redirected to Login.

Authenticated users with an incorrect role must be denied
access to the requested dashboard.

Provide an Access Denied page with an option to return to
the user's own dashboard.

PERM-DASH-03:

Dashboard routes must verify account status and applicable
account restrictions.

Do not render private dashboard content while the
authentication state is unresolved.

---

## 7. Customer Permissions

### 7.1 Customer Dashboard

PERM-CUS-01:

Customers may view:

- Their total collection requests.
- Their pending requests.
- Their scheduled pickups.
- Their completed collections.
- Their actual collected waste totals.
- Their verified payment totals.
- Their recent collection requests.
- Their request status distribution.

All statistics must be scoped to the authenticated customer.

### 7.2 Collection Request Creation

PERM-CUS-02:

Customers may create their own collection requests.

Requirements:

- Valid authenticated customer identity.
- Active account.
- Complete required profile information.
- Valid active waste categories.
- Valid active service area.
- Valid estimated weights.
- Valid pickup information.

Customers may provide:

- Selected category identifiers.
- Estimated quantities.
- Optional waste descriptions.
- Authorized waste image references.
- Pickup address.
- Preferred pickup date.
- Preferred pickup time slot.
- Optional additional instructions.

Customers must not provide authoritative:

- Customer ownership identifiers.
- Assigned operator identifiers.
- Request numbers.
- Saved unit prices.
- Estimated or final fees.
- Request status.
- Payment status.
- Actual collected weights.
- Processing status.

A quote identifier or expected price version may be accepted
for price change detection but cannot determine actual pricing.

### 7.3 Collection Request Access

PERM-CUS-03:

Customers may view only collection requests they own.

Ownership condition:

    collectionRequest.customerId === authenticatedUser.id

Apply this restriction to:

- Request listing.
- Request search.
- Request filtering.
- Request details.
- Status timeline.
- Collection notes.
- Recycling summary.
- Related collection images.

Customers must not access another customer's records,
even when the request identifier is known.

### 7.4 Collection Request Cancellation

PERM-CUS-04:

Customers may cancel their own requests only when the
request status is:

- REQUESTED
- APPROVED
- SCHEDULED

Collection must not have started.

The collectionStartedAt field must remain unset.

Customers cannot cancel requests after collection begins.

### 7.5 Collection Request Restrictions

PERM-CUS-05:

Customers cannot:

- Approve collection requests.
- Reject collection requests.
- Assign operators.
- Reassign operators.
- Confirm operator pickup schedules.
- Start collection.
- Record actual collected weights.
- Modify saved unit prices.
- Modify final collection fees.
- Mark payment as successful.
- Record recycling quantities.
- Mark requests as completed.
- Reopen terminal requests.
- Permanently delete collection requests.

### 7.6 Payment Permissions

PERM-CUS-06:

Customers may:

- View their own finalized collection fees.
- Initiate eligible payments.
- Retry eligible failed or cancelled payment attempts.
- View their own payment history.
- View their own payment details.
- Retrieve authoritative payment results.

Customers must not:

- Pay through another customer's request.
- Supply an authoritative payment amount.
- Modify payment transaction records.
- Manually mark payments as PAID.
- Delete payment history.
- Trigger unauthorized refunds.

### 7.7 Customer Profile

PERM-CUS-07:

Customers may view and update their own permitted profile
information.

Allowed profile fields:

- Full name.
- Phone number.
- Optional profile image.

Email changes are outside the initial project scope.

Password changes must use supported Better Auth account
operations.

### 7.8 AI Assistant

PERM-CUS-08:

Authenticated active customers may use the general AI waste
management assistant.

The AI assistant must not provide privileged access to
collection, payment, or administrative records.

---

## 8. Operator Permissions

### 8.1 Operator Dashboard

PERM-OPR-01:

Operators may view statistics scoped to their currently
assigned collection requests.

Operators must not retrieve another operator's private
dashboard statistics through operator endpoints.

### 8.2 Assigned Request Access

PERM-OPR-02:

Operators may view only collection requests currently
assigned to them.

Ownership condition:

    collectionRequest.operatorId === authenticatedUser.id

Apply this condition to:

- Assigned request listing.
- Assigned request search.
- Request details.
- Pickup scheduling.
- Collection recording.
- Recycling recording.
- Request completion.
- Related private collection images.

### 8.3 Customer Information Access

PERM-OPR-03:

An operator may view customer information necessary to
perform an assigned collection.

Permitted information may include:

- Customer name.
- Contact phone number.
- Pickup address.
- Customer instructions.
- Relevant collection information.

Operators must not receive:

- Customer passwords.
- Customer session tokens.
- Authentication account credentials.
- Unrelated customer profiles.
- Unrelated collection requests.
- Sensitive payment credentials.

### 8.4 Pickup Scheduling

PERM-OPR-04:

Only the assigned active operator may confirm a schedule.

Initial scheduling requires:

- Request status is APPROVED.
- Collection has not started.
- Operator is currently assigned.
- Confirmed date and time are valid.

Rescheduling requires:

- Request status is SCHEDULED.
- Collection has not started.
- Operator is currently assigned.

### 8.5 Start Collection

PERM-OPR-05:

Only the assigned active operator may start collection.

Requirements:

- Request status is SCHEDULED.
- Valid confirmed schedule exists.
- Current operator has confirmed the schedule.
- Collection has not already started.
- Request is not cancelled or rejected.

The backend must generate collectionStartedAt.

The operator must not provide an arbitrary authoritative
collection start timestamp.

### 8.6 Record Actual Collection

PERM-OPR-06:

Only the assigned active operator may record actual
collection information.

The request must be SCHEDULED and collection must have started.

Permitted input:

- Actual weight for each selected waste item.
- Optional collection proof image.
- Optional collection notes.
- Collection date.

Operators must not:

- Introduce unrelated waste categories.
- Modify saved unit prices.
- Enter an arbitrary final fee.
- Modify customer ownership.
- Modify payment status.

The backend must calculate the final collection fee.

### 8.7 Payment Information Access

PERM-OPR-07:

Operators may view the payment status and finalized collection
fee of their assigned requests.

This information supports collection and recycling operations.

Operators must not access unrelated payment history or
unnecessary gateway transaction details.

Operators cannot initiate or verify customer payments.

### 8.8 Recycling Operations

PERM-OPR-08:

Only the assigned active operator may record recycling
information.

Requirements:

- Request status is PAID.
- Payment status is PAID.
- A verified successful payment exists.
- Actual collected weights are available.
- All recycling weight validations pass.

Operators may provide:

- Recyclable weight.
- Non-recyclable weight.
- Optional active recycling center.
- Processing notes.

Operators must not modify the previously finalized
actual collected weight.

The backend determines processing status after validation.

### 8.9 Request Completion

PERM-OPR-09:

Only the assigned active operator may complete a collection
request.

Completion requires:

- Verified successful payment.
- Request status is PAID.
- Every waste item has processing status PROCESSED.
- All completion conditions in BUSINESS_RULES.md are satisfied.

### 8.10 Reassignment Restrictions

PERM-OPR-10:

After a request is reassigned, the previous operator must
immediately lose access to the request through operator
endpoints.

A stale JWT or previously loaded frontend page must not
preserve the previous operator's resource permissions.

Authorization must be checked again when the next request
is received.

Historical assignments remain available to authorized Admin
operations.

### 8.11 Operator Restrictions

PERM-OPR-11:

Operators cannot:

- Create operator accounts.
- Create admin accounts.
- Approve requests.
- Reject requests.
- Assign requests.
- Reassign requests.
- Cancel collection requests.
- Manage waste category master data.
- Change collection unit prices.
- Manage service area master data.
- Manage recycling center master data.
- Manually verify payments.
- Modify finalized collection fees.
- Access platform-wide administrative statistics.
- Reopen completed requests.
- Permanently delete collection records.

### 8.12 Operator Profile

PERM-OPR-12:

Operators may view and update their own permitted profile
information.

Proposed editable fields:

- Full name.
- Phone number.
- Optional profile image.

Operators cannot modify:

- Role.
- Account activation status.
- Administrative privileges.
- Assigned collection requests through profile operations.

---

## 9. Admin Permissions

### 9.1 Administrative Dashboard

PERM-ADM-01:

Admins may view platform-wide administrative statistics.

These include:

- Customer and operator counts.
- Collection request statistics.
- Actual collected waste totals.
- Recycling statistics.
- Verified collection revenue.
- Monthly reports.
- Area-wise collection statistics.
- Recycling center performance.

Administrative analytics must follow BUSINESS_RULES.md.

### 9.2 Waste Category Management

PERM-ADM-02:

Admins may:

- Create waste categories.
- View active and inactive categories.
- View category details.
- Update category information.
- Update current unit prices.
- Replace category images.
- Activate categories.
- Deactivate categories.
- Delete eligible unused categories.

Admins must not:

- Delete categories referenced by collection requests.
- Change saved prices in existing collection requests.
- Bypass category validation.

### 9.3 Operator Management

PERM-ADM-03:

Admins may:

- Create operator accounts.
- View operator account information.
- View operator assignment records.
- View operator collection statistics.
- Update permitted operator information.
- Activate operator accounts.
- Deactivate eligible operator accounts.
- Delete eligible unused operator accounts.

Operator account creation and credential operations must use
authorized Better Auth mechanisms.

Admins must not expose or retrieve existing passwords.

Admins cannot change arbitrary users into administrators
through the operator management module.

### 9.4 Operator Deactivation Restrictions

PERM-ADM-04:

Operator deactivation must follow BR-USR-08.

Under the proposed initial policy:

- An operator with unresolved collection requests cannot
  undergo normal deactivation.
- Eligible pre-collection requests must be reassigned or
  otherwise resolved first.
- Started collection requests require safe completion or
  a separately approved recovery procedure.

Immediate emergency account revocation and exceptional
collection reassignment remain security and operational
decisions requiring an explicit policy.

### 9.5 Service Area Management

PERM-ADM-05:

Admins may:

- Create service areas.
- View all service areas.
- Update service area information.
- Activate service areas.
- Deactivate service areas.
- Delete eligible unused service areas.

Referenced service areas must remain available for
historical collection records.

### 9.6 Recycling Center Management

PERM-ADM-06:

Admins may:

- Create recycling centers.
- View all recycling centers.
- Update recycling center information.
- Activate recycling centers.
- Deactivate recycling centers.
- Delete eligible unused recycling centers.

This module supports the recycling center selection
requirements.

Previously referenced centers must not be permanently
deleted.

### 9.7 Collection Request Management

PERM-ADM-07:

Admins may:

- View all collection requests.
- Search collection requests.
- Filter collection requests.
- View collection details.
- View relevant customer information.
- View assigned operator information.
- View collection notes and evidence.
- View payment status.
- View recycling summaries.
- View relevant status history.

### 9.8 Request Approval

PERM-ADM-08:

Admins may approve REQUESTED collection requests and assign
an active operator.

Approval and assignment must satisfy BR-APR-01.

Admins cannot approve a terminal or already collected
request.

### 9.9 Request Rejection

PERM-ADM-09:

Admins may reject requests before collection starts.

A rejection reason is required.

The request must satisfy BR-APR-02.

### 9.10 Operator Reassignment

PERM-ADM-10:

Admins may reassign requests to another active operator
before collection starts.

The request must satisfy BR-APR-03 and BR-APR-04.

Admins must not reassign normally collected or paid requests
through the standard reassignment operation.

### 9.11 Admin Cancellation

PERM-ADM-11:

Admins may cancel eligible requests before collection starts.

A cancellation reason is required.

Admins must not cancel requests after collection starts.

### 9.12 Payment Record Access

PERM-ADM-12:

Admins may view authorized platform-wide payment information
for operational monitoring and revenue reporting.

Permitted information may include:

- Request number.
- Merchant transaction identifier.
- Verified gateway transaction identifier.
- Payment amount.
- Payment status.
- Payment method.
- Payment date.
- Reconciliation state.
- Safe verification details.

Sensitive gateway credentials and customer payment
credentials must not be exposed.

Admins cannot manually mark payments as successful.

An approved reconciliation operation may request gateway
verification, but the backend must determine the result.

### 9.13 Admin Profile

PERM-ADM-13:

Admins may view and update their own permitted profile
information.

Role and privilege changes are outside normal profile
operations.

### 9.14 Admin Restrictions

PERM-ADM-14:

Admins cannot bypass mandatory business rules.

Admins must not:

- Create collection requests as another customer.
- Arbitrarily change request ownership.
- Schedule pickups as an operator.
- Record actual weights as an operator.
- Modify finalized collection fees.
- Manually set payment status to PAID.
- Fabricate payment transactions.
- Record recycling as an operator.
- Bypass recycling weight validation.
- Complete unprocessed collection requests.
- Reopen terminal requests.
- Delete protected historical records.
- Retrieve authentication passwords or secrets.
- Impersonate customers or operators.

Account impersonation and unrestricted administrative
overrides are outside the initial project scope.

---

## 10. Role-Based Permission Matrix

### 10.1 Legend

- Allow: The role may perform the operation.
- Own: Restricted to the authenticated user's own resource.
- Assigned: Restricted to currently assigned requests.
- Conditional: Allowed only when business conditions pass.
- Deny: The role cannot perform the operation.
- System: Trusted backend execution only.

All Allow, Own, Assigned, and Conditional permissions remain
subject to authentication and applicable account checks.

### 10.2 Account and Profile Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| View own profile | Own | Own | Own |
| Update permitted profile fields | Own | Own | Own |
| Change own password | Own | Own | Own |
| Change own role | Deny | Deny | Deny |
| Create operator account | Deny | Deny | Allow |
| View operator management records | Deny | Deny | Allow |
| Update operator account | Deny | Deny | Allow |
| Activate operator | Deny | Deny | Conditional |
| Deactivate operator | Deny | Deny | Conditional |
| Delete unused operator | Deny | Deny | Conditional |
| Create admin through public API | Deny | Deny | Deny |

### 10.3 Master Data Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| View active waste categories | Allow | Allow | Allow |
| View inactive category management records | Deny | Deny | Allow |
| Create category | Deny | Deny | Allow |
| Update category | Deny | Deny | Allow |
| Change current unit price | Deny | Deny | Allow |
| Activate or deactivate category | Deny | Deny | Allow |
| Delete unused category | Deny | Deny | Conditional |
| View active service areas | Allow | Allow | Allow |
| Manage service areas | Deny | Deny | Allow |
| Delete unused service area | Deny | Deny | Conditional |
| View active recycling centers | Deny | Allow | Allow |
| Manage recycling centers | Deny | Deny | Allow |
| Delete unused recycling center | Deny | Deny | Conditional |

Customers may view recycling center information included
in their own collection processing summaries.

This does not grant access to administrative center records.

### 10.4 Collection Request Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| Create collection request | Conditional | Deny | Deny |
| View customer request list | Own | Deny | Deny |
| View assigned request list | Deny | Assigned | Deny |
| View administrative request list | Deny | Deny | Allow |
| View collection request details | Own | Assigned | Allow |
| Approve request | Deny | Deny | Conditional |
| Reject request | Deny | Deny | Conditional |
| Assign operator | Deny | Deny | Conditional |
| Reassign operator | Deny | Deny | Conditional |
| Confirm pickup schedule | Deny | Assigned | Deny |
| Reschedule pickup | Deny | Assigned | Deny |
| Start collection | Deny | Assigned | Deny |
| Record actual collection | Deny | Assigned | Deny |
| Cancel collection request | Own | Deny | Conditional |
| Enter arbitrary final fee | Deny | Deny | Deny |
| Record collection proof | Deny | Assigned | Deny |
| Reopen terminal request | Deny | Deny | Deny |
| Permanently delete request | Deny | Deny | Deny |

### 10.5 Payment Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| View estimated fee | Own | Assigned | Allow |
| View final fee | Own | Assigned | Allow |
| Initiate payment | Own | Deny | Deny |
| Retry payment | Own | Deny | Deny |
| View payment status | Own | Assigned | Allow |
| View payment history | Own | Deny | Allow |
| View payment transaction details | Own | Deny | Allow |
| Modify payment amount | Deny | Deny | Deny |
| Manually mark payment PAID | Deny | Deny | Deny |
| Delete payment records | Deny | Deny | Deny |
| Initiate unrestricted refund | Deny | Deny | Deny |

### 10.6 Recycling Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| View recycling summary | Own | Assigned | Allow |
| View active centers for processing | Deny | Allow | Allow |
| Record recyclable weight | Deny | Assigned | Deny |
| Record non-recyclable weight | Deny | Assigned | Deny |
| Select recycling center | Deny | Assigned | Deny |
| Record processing notes | Deny | Assigned | Deny |
| Correct eligible processing record | Deny | Assigned | Deny |
| Complete collection request | Deny | Assigned | Deny |
| Edit completed recycling records | Deny | Deny | Deny |

### 10.7 Analytics and Supporting Permissions

| Operation | Customer | Operator | Admin |
|---|---|---|---|
| View customer dashboard analytics | Own | Deny | Deny |
| View operator dashboard analytics | Deny | Assigned | Deny |
| View administrative analytics | Deny | Deny | Allow |
| View operator statistics for management | Deny | Deny | Allow |
| View own notifications | Own | Own | Own |
| Mark own notifications as read | Own | Own | Own |
| View another user's notification inbox | Deny | Deny | Deny |
| Upload permitted profile image | Own | Own | Own |
| Upload waste image | Own | Deny | Deny |
| Upload collection proof image | Deny | Assigned | Deny |
| Upload category image | Deny | Deny | Allow |
| Use customer AI assistant | Allow | Deny | Deny |
| Access raw AI service credentials | Deny | Deny | Deny |

Admin profile image support is a proposed optional feature.

---

## 11. Resource Ownership Specification

### 11.1 Customer-Owned Resources

PERM-OWN-01:

Use the canonical authenticated user ID to scope:

- Collection requests.
- Payment records.
- Private waste images.
- Profile information.
- Notifications.
- Customer dashboard aggregation.

Never use an unrestricted customerId supplied by the client
to determine customer access.

### 11.2 Operator-Assigned Resources

PERM-OWN-02:

An operator's access to collection resources depends on
the request's current assigned operator ID.

Use the current assignment from the database.

Historical assignment does not grant continuing access.

### 11.3 Notification Ownership

PERM-OWN-03:

Notification access requires:

    notification.userId === authenticatedUser.id

This restriction applies to notification listing, unread
counts, and mark-as-read operations.

Admin users do not automatically own another user's
notification inbox.

### 11.4 Payment Ownership

PERM-OWN-04:

Customer payment access requires the payment record to
belong to the authenticated customer.

The related collection request must also belong to that
customer.

Inconsistent payment ownership must be treated as a
data integrity or security issue.

### 11.5 Profile Ownership

PERM-OWN-05:

Self-service profile updates must derive the target user
from the verified authentication context.

Do not permit arbitrary target user identifiers in
self-service profile update operations.

### 11.6 Resource Query Restrictions

PERM-OWN-06:

Apply authorization directly to database queries where
appropriate.

Conceptual customer query:

    {
      _id: requestId,
      customerId: authenticatedUserId
    }

Conceptual operator query:

    {
      _id: requestId,
      operatorId: authenticatedUserId
    }

List queries and analytics must use the same scope
restrictions.

Do not fetch unrestricted private records and rely on
frontend filtering.

### 11.7 Concurrent Ownership Changes

PERM-OWN-07:

Sensitive mutations must verify ownership as part of their
database update conditions.

A separate ownership check followed by an unrestricted
update may become invalid when ownership changes concurrently.

Include relevant ownership, account eligibility, current
status, and collection state conditions in sensitive
operation coordination.

---

## 12. Workflow Authorization Matrix

PERM-WF-01:

| Action | Authorized Actor | Required State | Additional Conditions |
|---|---|---|---|
| Create request | Customer | None | Active account and complete profile |
| Approve request | Admin | REQUESTED | Active operator assigned |
| Reject request | Admin | REQUESTED, APPROVED, SCHEDULED | Collection not started; reason required |
| Reassign operator | Admin | APPROVED, SCHEDULED | Collection not started; replacement active |
| Confirm schedule | Assigned operator | APPROVED | Valid confirmed schedule |
| Reschedule | Assigned operator | SCHEDULED | Collection not started |
| Start collection | Assigned operator | SCHEDULED | Current operator confirmed schedule |
| Record actual collection | Assigned operator | SCHEDULED | Collection started; valid actual weights |
| Calculate final fee | Backend system | COLLECTED | Saved prices and actual quantities valid |
| Cancel request | Owner customer or Admin | REQUESTED, APPROVED, SCHEDULED | Collection not started |
| Initiate payment | Owner customer | AWAITING_PAYMENT | Eligible final fee and payment attempt |
| Retry payment | Owner customer | AWAITING_PAYMENT | Previous attempt safely resolved |
| Verify payment | Backend system | Eligible payment attempt | Verified gateway result |
| Record recycling | Assigned operator | PAID | Verified successful payment |
| Correct recycling record | Assigned operator | PAID | Valid correction and history |
| Complete request | Assigned operator | PAID | All waste items PROCESSED |

This matrix must be applied together with BUSINESS_RULES.md.

Payment verification of repeated or late gateway responses
must remain idempotent and must not reopen a completed request.

PERM-WF-02:

Do not expose a generic endpoint allowing clients to assign
arbitrary request, payment, or processing statuses.

Use explicit business action endpoints.

---

## 13. Backend System Permissions

PERM-SYS-01:

The backend system may perform authorized automated operations
as part of validated business workflows.

System-controlled operations include:

- Generate request numbers.
- Save customer and category snapshots.
- Calculate estimated fees.
- Calculate final fees.
- Generate server timestamps.
- Verify payment gateway responses.
- Persist verified payment outcomes.
- Update request status after verified payment.
- Set processing status after recycling validation.
- Create notifications.
- Record status history.
- Generate authorized dashboard statistics.

PERM-SYS-02:

System operations must not be accessible through a client
supplied role such as system.

Do not accept actor identity or actor role values from
untrusted clients.

PERM-SYS-03:

Automated operations triggered by authenticated users must
inherit the authorization context of the initiating operation.

For example, fee calculation triggered by collection recording
must follow an authorized collection operation.

---

## 14. Payment Gateway Authorization

### 14.1 Customer Payment Initiation

PERM-PAY-01:

Payment initiation requires:

- Valid customer JWT.
- Current customer role.
- Active account.
- Request ownership.
- Eligible request status.
- Valid saved final fee.
- No existing successful payment.
- No unresolved competing payment attempt.

### 14.2 Gateway Callback Access

PERM-PAY-02:

Payment gateway callback and IPN endpoints must not require
the customer's JWT.

These endpoints may receive requests from the external
payment provider without a user session.

Absence of customer JWT does not mean that the callback
is trusted or authorized to change payment records.

### 14.3 Gateway Verification

PERM-PAY-03:

Before changing payment state, the backend must:

- Identify the existing payment attempt.
- Verify the transaction using the gateway.
- Validate the expected merchant transaction reference.
- Validate the expected amount.
- Validate the expected currency.
- Validate the successful payment result.
- Apply idempotency and concurrency protections.
- Enforce the payment business rules.

The provider must not be granted unrestricted database
access.

### 14.4 Payment Result Pages

PERM-PAY-04:

Frontend payment success, failure, and cancellation pages
must retrieve authoritative results from the backend.

Payment result data requires the appropriate customer
identity and request ownership.

If the user's authentication session has expired, require
authentication before exposing private payment information.

A transaction identifier in a URL is not authorization.

### 14.5 Payment Reconciliation

PERM-PAY-05:

Payment reconciliation is a trusted backend operation.

An authorized administrative action may trigger a supported
gateway status check if such an endpoint is implemented.

The admin cannot decide the transaction outcome.

The exact reconciliation interface remains subject to
the approved payment design.

---

## 15. Image Upload and File Access Permissions

PERM-IMG-01:

Image uploads must be associated with an authorized purpose.

| Upload Purpose | Authorized Role | Scope |
|---|---|---|
| Waste category image | Admin | Category management |
| Customer profile image | Customer | Own profile |
| Operator profile image | Operator or Admin | Own or authorized operator account |
| Admin profile image | Admin | Own profile; optional |
| Waste image | Customer | Own draft or eligible request creation |
| Collection proof image | Operator | Assigned collection request |

PERM-IMG-02:

Uploading a file does not automatically grant permission to
attach that file to arbitrary resources.

Validate:

- Upload owner.
- Authorized upload purpose.
- Target resource.
- Current resource permissions.
- Applicable business state.

PERM-IMG-03:

Public waste category images may use public delivery.

Private waste and collection proof images must use
appropriate access restrictions.

Authorized viewers may include:

- The owning customer.
- The currently assigned operator.
- Authorized administrators.

PERM-IMG-04:

Do not allow unrestricted file deletion.

Replacing or deleting an image must not break historical
collection records.

PERM-IMG-05:

Do not expose image storage API credentials to clients.

---

## 16. Field-Level Authorization

### 16.1 Profile Fields

PERM-FLD-01:

Self-service profile update allowlist:

- name
- phoneNumber
- image

These are conceptual field names.

Exact schema fields will be defined in DATABASE.md.

Protected profile fields include:

- id
- email
- role
- isActive
- administrative privileges
- authentication account records
- session metadata
- password hashes
- account security enforcement flags

Passwords must be updated through supported authentication
operations rather than general profile updates.

### 16.2 Request Fields

PERM-FLD-02:

Customers may provide request creation input only as
defined in PERM-CUS-02.

Operators may provide collection and recycling input only
through the corresponding authorized workflow operations.

Admins may provide approval, rejection, assignment,
reassignment, cancellation, and other authorized
administrative inputs.

No role may directly edit server-controlled:

- Request number.
- Customer ownership.
- Saved unit prices.
- Estimated fee.
- Final fee.
- Payment verification information.
- Status history.
- Server timestamps.

### 16.3 Mass Assignment Protection

PERM-FLD-03:

Never pass an unrestricted request body directly into
a Mongoose create or update operation.

Validate input and explicitly select allowed fields.

Example of a prohibited implementation pattern:

    User.updateOne(
      { _id: authenticatedUserId },
      req.body
    )

Unexpected privileged fields must be rejected or safely
excluded according to the approved validation contract.

### 16.4 Response Field Restrictions

PERM-FLD-04:

API responses must contain only information appropriate
for the authorized viewer.

Do not expose:

- Password hashes.
- Raw authentication sessions.
- OAuth access or refresh tokens.
- JWT signing keys.
- Private API keys.
- Payment gateway secrets.
- Sensitive payment credentials.
- Unnecessary internal audit information.

Use explicit response projections or response mapping.

---

## 17. Backend Authorization Architecture

### 17.1 Authentication Middleware

PERM-BE-01:

The proposed verifyJWT middleware must:

1. Extract the bearer JWT.
2. Reject missing or malformed tokens.
3. Verify signature and expected claims.
4. Resolve the canonical authenticated user identity.
5. Verify that the user still exists.
6. Load the authoritative current role.
7. Check applicable account restrictions.
8. Attach trusted authentication context.

Never trust JWT claims without cryptographic verification.

Exact JWT verification implementation belongs in SECURITY.md.

### 17.2 Trusted Authentication Context

PERM-BE-02:

Conceptual authentication context:

    {
      userId: string,
      role: "customer" | "operator" | "admin",
      isActive: boolean
    }

Additional security context may be included when required.

This context must be constructed by trusted middleware.

It must not be constructed using client-provided identity
or role fields.

### 17.3 Role Authorization Middleware

PERM-BE-03:

The proposed requireRole middleware must verify that the
authenticated user's current role is explicitly allowed.

Conceptual usage:

    requireRole("admin")

Multiple authorized roles may be supported where an
operation genuinely requires them.

Do not implement an automatic admin bypass.

### 17.4 Resource Ownership Validation

PERM-BE-04:

Resource ownership may be enforced through reusable
authorization helpers and service-level scoped queries.

Avoid unnecessary generic middleware abstractions when
ownership depends on complex business relationships.

Ownership enforcement must be unavoidable for every
protected resource operation.

### 17.5 Business State Validation

PERM-BE-05:

Service functions must validate the relevant business
conditions before sensitive mutations.

State validation must not depend solely on frontend controls.

Sensitive state transitions must use conditional database
updates and appropriate concurrency protection.

### 17.6 Protected Route Pattern

PERM-BE-06:

Conceptual route processing:

    HTTP Request
        -> verifyJWT
        -> requireRole
        -> validateRequest
        -> controller
        -> service ownership checks
        -> business state validation
        -> conditional database operation
        -> authorized response

Example administrative operation:

    verifyJWT
    requireRole("admin")
    validateRequest(approveRequestSchema)
    approveRequestController

Example operator operation:

    verifyJWT
    requireRole("operator")
    validateRequest(recordCollectionSchema)
    recordCollectionController

The operator service must validate current assignment
and collection state.

These examples describe architecture rather than final
Express implementation.

### 17.7 Account Status Enforcement

PERM-BE-07:

Protected business operations must deny inactive accounts.

Previously issued valid tokens must not preserve access
after account deactivation.

Any exceptional authentication-only or account recovery
operation must be explicitly defined.

### 17.8 External Integration Endpoints

PERM-BE-08:

Better Auth native routes and payment gateway callbacks
may use authentication mechanisms different from the
application's bearer JWT middleware.

Their authorization boundaries must be explicitly documented.

Do not apply customer JWT requirements to gateway callbacks.

Do not expose privileged integration operations without
appropriate verification.

---

## 18. Frontend Authorization Architecture

### 18.1 Dashboard Redirection

PERM-FE-01:

After authentication, redirect users according to their
authoritative role.

| Role | Dashboard Route |
|---|---|
| customer | /dashboard |
| operator | /operator/dashboard |
| admin | /admin/dashboard |

Unknown or unsupported roles must fail safely.

### 18.2 Protected Layouts

PERM-FE-02:

Use role-specific protected dashboard layouts.

Proposed layout boundaries:

- app/dashboard/layout.tsx
- app/operator/layout.tsx
- app/admin/layout.tsx

Each layout must handle:

- Authentication loading.
- Unauthenticated users.
- Incorrect user roles.
- Inactive accounts.
- Applicable account restrictions.
- Authorized content rendering.

### 18.3 Role-Specific Navigation

PERM-FE-03:

Dashboard sidebars must show only navigation items
appropriate for the user's role.

Customers must not see administrative navigation links.

Operators must not see customer payment initiation controls.

Admins must not see unauthorized operator workflow controls
as executable administrative actions.

### 18.4 Conditional Action Rendering

PERM-FE-04:

Display action controls according to:

- User role.
- Resource ownership.
- Current assignment.
- Current request status.
- Payment status.
- Collection start state.
- Processing completion state.

Examples:

Show Cancel Request only when the customer owns the
request and cancellation conditions pass.

Show Pay Now only when the request is eligible for payment.

Show Start Collection only to the currently assigned
operator when collection can start.

Show Complete Request only when completion conditions pass.

### 18.5 Stale Frontend State

PERM-FE-05:

Frontend permission decisions may become stale.

Examples:

- Admin reassigns an operator.
- Customer cancels a request.
- Payment is verified.
- Operator account is deactivated.
- Another valid operation changes request status.

The backend must reject operations that are no longer
authorized.

After a rejected operation, refresh the relevant resource
and display an appropriate message.

### 18.6 Authentication Cache

PERM-FE-06:

Clear private client-side cached data when:

- User logs out.
- Authentication identity changes.
- User account becomes invalid.

Private query caches must not be shared across users.

Frontend access restrictions must not be treated as the
security boundary.

---

## 19. Authorization Error Handling

PERM-ERR-01:

Use consistent authorization-related HTTP responses.

| Condition | HTTP Status |
|---|---|
| Missing authentication | 401 |
| Invalid or expired authentication | 401 |
| Insufficient role permission | 403 |
| Inactive account | 403 |
| Required account action incomplete | 403 |
| Resource does not exist | 404 |
| Resource hidden by ownership restrictions | 404 |
| Invalid business state | 409 |
| Invalid input data | 422 |

### 19.1 Unauthorized

A 401 response means the caller is not properly authenticated.

Frontend may attempt an approved session recovery or token
refresh before requesting login again.

### 19.2 Access Denied

A 403 response means the authenticated user is not permitted
to perform the operation.

Do not repeatedly retry a forbidden operation.

### 19.3 Ownership-Hidden Resources

Return 404 for private resources outside the user's ownership
scope under the proposed resource concealment policy.

Do not reveal whether another user's private record exists.

### 19.4 Invalid Business State

Return 409 when an otherwise authorized operation conflicts
with the current business state.

Examples:

- Cancelling after collection starts.
- Paying an already paid request.
- Completing a request with pending processing.
- Reassigning after collection starts.

### 19.5 Safe Error Responses

Do not expose:

- Another user's identity.
- Internal database queries.
- Authentication secrets.
- Full internal stack traces.
- Unnecessary resource existence information.

Exact response contracts belong in API_CONTRACTS.md.

---

## 20. Security and Audit Responsibilities

PERM-AUD-01:

Record authorized sensitive business actions in the relevant
status history or operational audit records.

Examples:

- Operator account creation.
- Operator activation or deactivation.
- Request approval.
- Request rejection.
- Operator assignment and reassignment.
- Collection start.
- Actual collection recording.
- Verified payment.
- Request cancellation.
- Recycling correction.
- Request completion.

PERM-AUD-02:

Audit records should identify:

- Trusted actor ID.
- Actor role or system designation.
- Action performed.
- Target resource.
- Server-generated timestamp.
- Relevant safe metadata.

PERM-AUD-03:

Users must not edit authoritative audit or status history
records.

PERM-AUD-04:

Do not expose sensitive authentication information in
audit records.

Suspicious authorization failures may be logged safely
for security investigation.

A separate advanced audit management dashboard is not
required for the assignment.

---

## 21. Authorization Acceptance Tests

The following scenarios must be verified during implementation.

| Test ID | Scenario | Expected Result |
|---|---|---|
| PERM-T01 | Guest views homepage | Allowed |
| PERM-T02 | Guest accesses customer dashboard | Redirect to Login |
| PERM-T03 | Guest calls private business API | 401 |
| PERM-T04 | Public signup submits admin role | Privilege escalation prevented |
| PERM-T05 | Public Google signup | Customer role |
| PERM-T06 | Existing operator signs in with linked Google account | Existing role preserved |
| PERM-T07 | Customer calls admin category API | 403 |
| PERM-T08 | Customer opens operator dashboard | Access denied |
| PERM-T09 | Operator opens admin dashboard | Access denied |
| PERM-T10 | Admin opens customer dashboard | Access denied |
| PERM-T11 | Customer views own request | Allowed |
| PERM-T12 | Customer views another customer's request | 404 |
| PERM-T13 | Customer cancels another customer's request | Denied |
| PERM-T14 | Customer supplies another customerId during request creation | Ownership manipulation prevented |
| PERM-T15 | Customer supplies arbitrary saved unit price | Price manipulation prevented |
| PERM-T16 | Customer approves own request | 403 |
| PERM-T17 | Operator creates another operator account | 403 |
| PERM-T18 | Operator views assigned request | Allowed |
| PERM-T19 | Operator views another operator's request | 404 |
| PERM-T20 | Operator modifies another operator's request | Denied |
| PERM-T21 | Previous operator updates reassigned request | Denied |
| PERM-T22 | Inactive operator uses valid old JWT | Denied |
| PERM-T23 | Operator with pending password change records collection | Denied under proposed policy |
| PERM-T24 | Operator starts unapproved request | 409 |
| PERM-T25 | Operator provides arbitrary final fee | Rejected or safely excluded |
| PERM-T26 | Customer initiates own eligible payment | Allowed |
| PERM-T27 | Customer initiates another customer's payment | Denied |
| PERM-T28 | Customer manually sets payment status | Denied |
| PERM-T29 | Admin manually marks payment PAID | Denied |
| PERM-T30 | Valid gateway callback has no customer JWT | Gateway verification permitted |
| PERM-T31 | Forged gateway callback is submitted | Payment state unchanged |
| PERM-T32 | Customer opens fake payment success page | Payment state unchanged |
| PERM-T33 | Operator records recycling before payment | 409 |
| PERM-T34 | Operator processes another operator's waste | Denied |
| PERM-T35 | Operator completes request with pending items | 409 |
| PERM-T36 | Admin attempts operator collection action | 403 |
| PERM-T37 | Admin deletes referenced category | Denied |
| PERM-T38 | User updates own profile role | Privilege escalation prevented |
| PERM-T39 | User modifies account activation through profile API | Denied |
| PERM-T40 | User accesses another user's notifications | 404 |
| PERM-T41 | User marks another user's notification as read | Denied |
| PERM-T42 | Customer requests platform-wide private statistics | Denied |
| PERM-T43 | Operator statistics include another operator's records | Test fails; scope must be corrected |
| PERM-T44 | User search results contain unauthorized private records | Test fails; scope must be corrected |
| PERM-T45 | User attaches another user's private uploaded image | Denied |
| PERM-T46 | Customer requests private collection proof from unrelated request | Denied |
| PERM-T47 | Guest calls customer-only AI endpoint | 401 |
| PERM-T48 | Client supplies system as actor role | Denied |
| PERM-T49 | Native auth operation attempts unauthorized role update | Denied |
| PERM-T50 | API response contains password hash or secret | Test fails; response must be corrected |
| PERM-T51 | Expired JWT accesses protected API | 401 |
| PERM-T52 | Modified JWT accesses protected API | 401 |
| PERM-T53 | JWT contains stale privileged role | Current authoritative role enforced |
| PERM-T54 | Reassignment races with operator mutation | Unauthorized mutation prevented |
| PERM-T55 | User logs out and another user logs in | Previous private cache cleared |

Detailed automated and manual test cases will be defined
in TEST_CASES.md.

---

## 22. Authorization Policy Decisions

| ID | Policy | Status |
|---|---|---|
| AUTHZ-01 | Exactly three application roles | Required |
| AUTHZ-02 | Guests are not database user roles | Selected |
| AUTHZ-03 | Public signup creates customer only | Required |
| AUTHZ-04 | Only Admin creates operators | Required |
| AUTHZ-05 | Backend JWT verification | Required |
| AUTHZ-06 | Backend role authorization | Required |
| AUTHZ-07 | Customer resource ownership | Required |
| AUTHZ-08 | Operator current assignment enforcement | Required |
| AUTHZ-09 | Deny by default | Selected |
| AUTHZ-10 | Least privilege | Selected |
| AUTHZ-11 | No implicit admin bypass | Selected |
| AUTHZ-12 | Hide unauthorized private resources with 404 | Proposed |
| AUTHZ-13 | Explicit profile field allowlists | Selected |
| AUTHZ-14 | Current account status and role verification | Selected |
| AUTHZ-15 | Restrict collection operations until temporary password is changed | Proposed |
| AUTHZ-16 | Customer-only AI endpoint | Proposed |
| AUTHZ-17 | No permanent collection request deletion | Proposed |
| AUTHZ-18 | Role-specific dashboard access | Selected |
| AUTHZ-19 | Separate gateway callback verification | Required |
| AUTHZ-20 | No account impersonation | Selected |
| AUTHZ-21 | Authorized admin payment monitoring | Proposed |
| AUTHZ-22 | No unrestricted account management endpoints | Selected |

Review proposed policies and record final decisions
in DECISIONS.md.

---

## 23. Remaining Security Decisions

The following implementation details remain subject to
the next planning documents:

- Exact JWT lifetime.
- Session revocation strategy.
- Better Auth role and account status configuration.
- Temporary operator password-change implementation.
- Emergency account revocation.
- Exceptional operator replacement after collection starts.
- Exact canonical user ID representation.
- Exact API request and response schemas.
- Private image access mechanism.
- Authentication and AI rate limits.
- Payment reconciliation authorization interface.
- Exact security logging configuration.

These details must not be silently resolved by weakening
authorization rules.

---

## 24. Related Documentation

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- TEST_CASES.md
- DECISIONS.md
- AGENTS.md

---

## 25. Acceptance Criteria

The authorization design is ready for implementation when:

- Exactly three user roles are defined.
- Public and private resource boundaries are defined.
- Public account creation restrictions are defined.
- Customer permissions are defined.
- Operator permissions are defined.
- Admin permissions are defined.
- Resource ownership rules are defined.
- Workflow action permissions are defined.
- Payment gateway authorization is defined.
- Field-level authorization is defined.
- Backend authorization layers are defined.
- Frontend protected route behavior is defined.
- Authorization error behavior is defined.
- Critical authorization test scenarios are documented.
- Outstanding implementation decisions are identified.

This document defines the intended authorization behavior.

It does not claim that authentication, authorization, or
security tests have already been implemented or executed.

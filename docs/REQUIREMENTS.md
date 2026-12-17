
# Smart Waste Collection & Recycling Platform

## Software Requirements Specification (SRS)

- Version: 0.1
- Status: Draft for Review
- Project Type: Full-Stack Web Application
- Architecture: Decoupled Client-Server Architecture
- Repositories: Independent Frontend and Backend

---

## 1. Project Overview

The Smart Waste Collection & Recycling Platform enables households
and businesses to request waste collection services and allows a
waste management company to manage waste collection, sorting,
payments, and recycling activities.

### 1.1 Project Objectives

- Simplify waste collection services.
- Encourage responsible recycling.
- Reduce improper waste disposal.
- Digitize waste collection operations.
- Provide transparent collection pricing.
- Track collection and recycling activities.
- Improve environmental awareness.

### 1.2 User Roles

The application must support exactly three user roles:

| Role | Responsibility |
|---|---|
| Customer | Request waste collection, track requests, and make payments. |
| Operator | Manage assigned requests, collect waste, and record recycling information. |
| Admin | Manage the complete platform and its operations. |

A guest is an unauthenticated visitor, not an additional user role.

### 1.3 Repository Structure

The application must consist of two independent projects.

- Frontend repository: smart-waste-client
- Backend repository: smart-waste-server

Both repositories must have independent dependencies, Git histories,
environment configurations, and deployment configurations.

The frontend and backend communicate through REST APIs.

The frontend must not directly access MongoDB.

A monorepo or shared runtime package is not required.

---

## 2. Layout and Page Structure

### 2.1 Navbar

NAV-01: Create a modern, professional, responsive navbar.

Required navigation items:

- Website logo and brand name.
- Home.
- About Us.
- Services.
- Categories.
- Login.
- Register.

NAV-02: Authentication-based navigation.

For unauthenticated users:

- Show Login and Register buttons.
- Allow access to public pages.

For authenticated users:

- Hide Login and Register buttons.
- Show Dashboard link.
- Show user profile information.
- Show profile dropdown.
- Include Profile and Logout options.
- Redirect Dashboard according to the authenticated user's role.

### 2.2 Footer

NAV-03: Create a complete responsive footer containing:

- Website logo.
- Short platform description.
- Quick navigation links.
- Waste category links.
- Contact information.
- Email address.
- Phone number.
- Social media links.
- Privacy Policy.
- Terms and Conditions.
- Copyright information.

---

## 3. Authentication and Authorization

### 3.1 Authentication Technology

AUTH-01:

- Use Better Auth for authentication.
- Use the MongoDB adapter for authentication records.
- Securely hash and store passwords.
- Use a compatible JWT integration.

### 3.2 Customer Registration

AUTH-02: Public registration must collect:

- Full name.
- Email address.
- Password.
- Phone number.

Requirements:

- Validate all required fields.
- Validate email format.
- Ensure email uniqueness.
- Securely store passwords.
- Display appropriate success and error messages.

### 3.3 Login

AUTH-03: Support:

- Email and password login.
- Google login.
- Logout.
- Appropriate authentication feedback.

### 3.4 Role Restrictions

AUTH-04:

- Public registration must only create customer accounts.
- New public Google sign-ups must only create customer accounts.
- Existing users must retain their assigned roles.
- Customers cannot select admin or operator roles.
- Admin accounts must be created through secure initial setup.
- Only admins can create operator accounts.
- Users cannot change their own roles.
- Never trust client-provided role information.

### 3.5 Role-Based Access Control

AUTH-05:

- Protect all dashboard pages.
- Protect all private backend API endpoints.
- Customers cannot access admin or operator dashboards.
- Operators cannot access admin dashboards.
- Admins can access administrative pages.
- Redirect unauthenticated dashboard visitors to Login.
- Prevent unauthorized access to protected resources.

### 3.6 Dashboard Redirection

AUTH-06:

| Role | Dashboard Route |
|---|---|
| customer | /dashboard |
| operator | /operator/dashboard |
| admin | /admin/dashboard |

### 3.7 JWT Integration

AUTH-07:

The frontend must send the authentication token to Express using:

    Authorization: Bearer <token>

The Express backend must verify JWTs before processing protected
requests.

The backend must enforce:

- Token authenticity.
- Token expiration.
- Role authorization.
- Resource ownership.

AUTH-08:

- Customers can access only their own collection and payment records.
- Operators can access only their assigned collection requests.
- Admins can access authorized administrative resources.

---

## 4. Public Website

All public website content must be accessible without login.

### 4.1 Home Page

Route: /

PUB-01: Hero Section.

Include:

- Attractive heading.
- Short description.
- Relevant waste management banner image.
- Request Waste Pickup button.
- Explore Services button.

Button behavior:

- Unauthenticated pickup visitors go to Login or Register.
- Authenticated customers go to the pickup request page.
- Explore Services redirects to /services.

PUB-02: Dynamic Waste Categories.

Fetch active categories from the backend.

Each category card must contain:

- Category image.
- Category name.
- Short description.
- Learn More option.

PUB-03: Why Choose Us.

Explain the benefits of using the platform.

PUB-04: How It Works.

Explain the collection process:

1. Customer submits a collection request.
2. Admin approves the request.
3. Operator collects the waste.
4. Customer pays the collection fee.
5. Waste is sorted and recycled.

Use suitable icons or illustrations.

PUB-05: Recycling Awareness.

Display environmental awareness and recycling-related content.

PUB-06: Include two additional homepage sections.

Proposed sections:

- Environmental Impact.
- Frequently Asked Questions.

Any displayed platform statistics must come from actual records.

The homepage must contain seven sections in total.

### 4.2 About Us Page

Provide a public About Us navigation destination describing the
platform and its environmental mission.

### 4.3 Services Page

Route: /services

PUB-07:

- Display waste management services using attractive cards.
- Display service descriptions.
- Display relevant images or icons.
- Fetch available waste categories dynamically.
- Provide Request Pickup buttons.

Do not create a separate service management system.

Admin-managed waste categories must be used to display available
collection services where applicable.

### 4.4 Waste Categories Page

Route: /waste-categories

PUB-08:

Display all active waste categories.

Each category must contain:

- Category name.
- Category image.
- Description.
- Accepted waste examples.
- Collection price per kilogram, where available.
- Category details section or modal.
- Request Pickup button.

PUB-09:

- Fetch categories from the backend.
- Display only active categories.
- Use the same category collection managed by Admin.
- Never hardcode dynamic category information on the frontend.

---

## 5. Customer Dashboard

Base route: /dashboard

### 5.1 Dashboard Overview

CUS-01:

Display summary cards:

- Total requests.
- Pending requests.
- Scheduled pickups.
- Completed collections.
- Total waste collected.
- Total amount paid.

Also display:

- Recent collection requests.
- Request status overview.

All statistics must be calculated from the authenticated customer's
own records.

### 5.2 Request Waste Collection

Route: /dashboard/request-pickup

CUS-02: Category Selection.

- Display all active waste categories.
- Allow multiple categories in one collection request.
- Require at least one category.

CUS-03: Estimated Waste Quantity.

For each selected category collect:

- Estimated weight in kilograms.
- Optional description.
- Optional waste image.

Estimated weight is used for initial pricing and planning.

Actual weight will be recorded by the assigned operator.

CUS-04: Pickup Information.

Collect:

- Pickup address.
- City or service area.
- Preferred pickup date.
- Preferred pickup time slot.
- Additional instructions, optional.

The selected area must be an active admin-managed service area.

CUS-05: Review Request.

Display:

- Selected categories.
- Estimated quantities.
- Unit prices.
- Estimated collection fee.
- Pickup address.
- Preferred pickup date and time.

Use current admin-defined prices.

CUS-06: Submit Request.

After submission, the system must:

- Generate a unique request number.
- Save customer information.
- Save selected category information.
- Save estimated quantities.
- Save applicable unit prices.
- Save pickup information.
- Calculate the estimated collection fee.
- Set request status to REQUESTED.
- Set payment status to UNPAID.
- Display a confirmation message.
- Make the request available to Admin.

Customers cannot approve requests or assign operators.

### 5.3 My Collection Requests

Route: /dashboard/requests

CUS-07:

- Display the authenticated customer's requests.
- Search by request number.
- Filter by request status.
- Sort by request date.
- Display appropriate status badges.
- Provide View Details functionality.

### 5.4 Request Details

Route: /dashboard/requests/[id]

CUS-08:

Display:

- Request number.
- Waste categories.
- Estimated weight.
- Actual collected weight.
- Pickup address.
- Scheduled pickup date.
- Assigned operator information.
- Estimated collection fee.
- Final collection fee.
- Payment status.
- Collection status.
- Collection notes.
- Recycling summary.
- Request status timeline.

Customers must only access their own requests.

CUS-09: Request Cancellation.

Customers can cancel their own requests only when:

- Status is REQUESTED, APPROVED, or SCHEDULED.
- Waste collection has not started.

After collection starts, customers cannot directly cancel requests.

### 5.5 Payment History

Route: /dashboard/payments

CUS-10:

Display:

- Request number.
- Transaction ID.
- Payment amount.
- Payment method.
- Payment date.
- Payment status.
- View Details option.

Customers can only access their own payment records.

### 5.6 Customer Profile

Route: /dashboard/profile

CUS-11:

Customers must be able to:

- View profile information.
- Update permitted profile information.
- Upload an optional profile image.

Email changes are not required.

Role modification is prohibited.

---

## 6. Operator Dashboard

Base route: /operator

Operators must only manage requests assigned to them.

### 6.1 Dashboard Overview

Route: /operator/dashboard

OPR-01:

Display summary cards:

- Total assigned requests.
- New assigned requests.
- Scheduled pickups.
- Collected requests.
- Completed requests.

Display:

- Collection statistics.
- Waste category distribution.
- Total collected waste weight.

All operator statistics must be scoped to assigned records.

### 6.2 Assigned Requests

Route: /operator/requests

OPR-02:

Display:

- Request number.
- Customer name.
- Pickup address.
- Preferred pickup date.
- Waste categories.
- Estimated weight.
- Current status.

Operators cannot view or manage another operator's requests.

### 6.3 Pickup Scheduling and Collection

Route: /operator/requests/[id]

OPR-03: View Request Information.

Display:

- Customer information.
- Pickup address.
- Selected categories.
- Estimated quantities.
- Customer instructions.
- Preferred pickup date.

OPR-04: Confirm Pickup Schedule.

The operator must be able to:

- Select a confirmed pickup date.
- Select a confirmed pickup time slot.
- Save the schedule.

After confirmation:

- Request status becomes SCHEDULED.
- Customer receives a notification.

OPR-05: Record Waste Collection.

For each selected category, the operator must record:

- Actual collected weight.

Also collect:

- Optional collection proof image.
- Optional collection notes.
- Collection date.

After successful submission:

- Save actual quantities.
- Set request status to COLLECTED.

### 6.4 Final Fee Calculation

OPR-06:

Calculate the final fee exclusively on the backend.

Formula:

    Final Fee = Sum of (Actual Weight x Saved Price per KG)

Requirements:

- Use actual collected weights.
- Use saved request-time unit prices.
- Save the final collection fee.
- Make the final fee visible to the customer.
- Set request status to AWAITING_PAYMENT after finalization.

Operators cannot:

- Modify saved unit prices.
- Enter an arbitrary final collection fee.
- Manually mark a payment as successful.

### 6.5 Waste Sorting and Recycling

Route: /operator/recycling

OPR-07:

Recycling operations are available only after successful,
verified payment.

For each waste category record:

- Actual collected weight.
- Recyclable weight.
- Non-recyclable weight.
- Active recycling center, where applicable and optional.
- Processing notes.
- Processing status.

OPR-08: Weight Validation.

    Recyclable Weight + Non-Recyclable Weight
    = Actual Collected Weight

All recorded weights must be valid and non-negative.

Processing statuses:

- PENDING
- PROCESSED

OPR-09: Request Completion.

When all selected categories have been processed:

- Allow assigned operator to complete the request.
- Set request status to COMPLETED.
- Notify the customer.
- Display recycling information to customer and admin.

OPR-10: Scope Limitation.

The following are not required:

- Complex recycling batch management.
- Automated transportation management.
- External recycling center integration.

---

## 7. Admin Dashboard

Base route: /admin

### 7.1 Dashboard Overview

Route: /admin/dashboard

ADM-01:

Display summary cards:

- Total customers.
- Total operators.
- Total collection requests.
- Pending requests.
- Scheduled pickups.
- Completed requests.
- Total waste collected.
- Total recycled waste.
- Total revenue.

ADM-02:

Display charts:

- Monthly collection requests.
- Monthly revenue.
- Waste category distribution.
- Recycled versus non-recycled waste.
- Collection request status distribution.

All statistics must come from actual database records.

### 7.2 Manage Waste Categories

Route: /admin/categories

ADM-03: Category CRUD.

Create categories with:

- Category name.
- Description.
- Category image.
- Price per kilogram.
- Active or inactive status.

Accepted waste examples are also required for the public
category page.

Admin must be able to:

- Create categories.
- View all categories.
- View category details.
- Update category information.
- Update category images.
- Activate or deactivate categories.
- Delete unused categories.

Deletion rules:

- Categories already used in collection records must not be deleted.
- Used categories may be deactivated.
- Inactive categories must not appear in new requests.
- Existing requests must preserve their saved category information
  and applicable unit prices.

### 7.3 Manage Operators

Route: /admin/operators

ADM-04:

Only Admin can create operator accounts.

Required creation fields:

- Full name.
- Email address.
- Phone number.
- Temporary password.

Admin must be able to:

- View all operators.
- View operator details.
- View assigned collection requests.
- View operator collection statistics.
- Update operator information.
- Activate or deactivate operators.
- Delete unused operator accounts.

Operators with existing collection records must be deactivated
instead of deleted.

Inactive operators cannot receive new assignments.

### 7.4 Manage Collection Areas

Route: /admin/areas

ADM-05:

Each service area must contain:

- Area name.
- City or district.
- Short description.
- Active or inactive status.

Admin must be able to:

- Create service areas.
- View all service areas.
- Update service area information.
- Activate or deactivate areas.
- Delete unused areas.

Customers can only create new requests for active service areas.

### 7.5 Manage Collection Requests

Route: /admin/requests

ADM-06:

Admin must be able to:

- View all collection requests.
- Search by request number.
- Search by customer name.
- Filter by request status.
- Filter by payment status.
- View request details.

ADM-07: Approve and Assign Operator.

Admin must be able to:

- Review a customer request.
- Select an active operator.
- Assign the selected operator.
- Approve the request.

After approval:

- Save the assigned operator.
- Set request status to APPROVED.
- Notify the customer and operator.

ADM-08: Reject and Reassign Requests.

Admin can reject a request before waste collection starts.

Rejection requirements:

- Require a rejection reason.
- Save the rejection reason.
- Set request status to REJECTED.
- Notify the customer.

Admin can reassign an active operator before collection starts.

ADM-09: Cancellation and Deletion.

- Admin can cancel requests before collection starts.
- Requests containing collection or payment records must not
  be deleted.

ADM-10: Recycling Center Data.

Active recycling center information must be available to operators.

A simple admin recycling center management module is a proposed
implementation to support this requirement.

---

## 8. Collection and Payment Workflow

### 8.1 Normal Workflow

| Step | Actor | Request Status |
|---|---|---|
| Create request | Customer | REQUESTED |
| Approve and assign operator | Admin | APPROVED |
| Confirm pickup schedule | Operator | SCHEDULED |
| Record actual waste collection | Operator | COLLECTED |
| Calculate final fee | Backend | AWAITING_PAYMENT |
| Verify successful payment | Backend | PAID |
| Record recycling information | Operator | PAID |
| Complete collection request | Operator | COMPLETED |

### 8.2 Request Statuses

WF-01:

Use exactly the following request statuses:

- REQUESTED
- APPROVED
- REJECTED
- SCHEDULED
- COLLECTED
- AWAITING_PAYMENT
- PAID
- COMPLETED
- CANCELLED

Normal transition:

    REQUESTED
        -> APPROVED
        -> SCHEDULED
        -> COLLECTED
        -> AWAITING_PAYMENT
        -> PAID
        -> COMPLETED

Alternative terminal statuses:

- REJECTED
- CANCELLED

### 8.3 Payment Statuses

WF-02:

Use exactly four payment statuses:

- UNPAID
- PENDING
- PAID
- FAILED

### 8.4 Processing Statuses

WF-03:

Use exactly two processing statuses:

- PENDING
- PROCESSED

Processing status applies independently to each selected category.

### 8.5 Business Rules

WF-04:

- Request status and payment status must be separate fields.
- Processing status must also be stored separately.
- Requests cannot skip unauthorized workflow steps.
- Cancellation and rejection are allowed only before collection.
- Only assigned operators can manage collection activities.

WF-05: Fee Calculation.

    Estimated Fee =
    Sum of (Estimated Weight x Saved Unit Price)

    Final Fee =
    Sum of (Actual Weight x Saved Unit Price)

The system must preserve the category prices applicable when the
request was created.

Later category price changes must not affect existing requests.

The backend must control all authoritative fee calculations.

WF-06: Notifications.

Notify the appropriate users after important workflow events,
including approval, rejection, scheduling, final fee availability,
payment success, and request completion.

---

## 9. Payment Integration

### 9.1 Payment Gateway

PAY-01:

Integrate exactly one payment gateway:

- SSLCommerz, or
- Stripe.

Proposed selection: SSLCommerz.

Use sandbox mode during development and testing.

### 9.2 Payment Processing

PAY-02:

- Create payment sessions from Express.
- Redirect customers to the payment gateway.
- Handle successful payments.
- Handle failed payments.
- Handle cancelled payments.
- Verify gateway responses on the backend.
- Store transaction records in MongoDB.
- Display payment results to customers.

### 9.3 Payment Security

PAY-03:

- Never trust the frontend payment success page.
- Verify payments using the gateway's server-side mechanism.
- Verify expected transaction information.
- Verify payment amount and currency.
- Use the backend-calculated final collection fee.
- Validate customer ownership of the collection request.
- Only verified payments can become PAID.
- Failed payments must not mark requests as paid.
- Allow retries for failed or cancelled payments.

After successful payment verification:

- Payment status becomes PAID.
- Request status becomes PAID.
- Transaction details are saved.
- Customer receives a notification.

PAY-04:

- Prevent duplicate transaction processing.
- Prevent multiple successful payments for one request.
- Handle repeated gateway callbacks safely.
- Handle concurrent payment initiation safely.
- Do not overwrite verified successful payments with later
  failure or cancellation responses.

---

## 10. Mandatory AI Integration

### 10.1 AI Waste Management Assistant

AI-01:

Implement an AI-powered chatbot using Gemini API or another
suitable AI service.

The assistant must be able to:

- Explain different waste categories.
- Suggest suitable categories from user descriptions.
- Explain plastic, paper, glass, and metal recycling.
- Explain which waste types the platform accepts.
- Guide users through the pickup request process.
- Explain the platform's collection workflow.
- Provide waste reduction tips.
- Answer general recycling-related questions.

### 10.2 Backend Requirements

AI-02:

- Configure the AI service on the Express backend.
- Create a dedicated AI API endpoint.
- Store the AI API key in backend environment variables.
- Provide appropriate system instructions.
- Handle AI API errors.
- Support appropriate loading and response states.

### 10.3 Frontend Requirements

AI-03:

- Create a chatbot interface.
- Display user messages.
- Display assistant responses.
- Show loading indicators.
- Display helpful error messages.
- Support multiple messages in a conversation.

### 10.4 AI Restrictions

AI-04:

The assistant must not invent:

- Collection records.
- Payment information.
- Transaction IDs.
- Platform statistics.

For platform-specific accepted waste information, use available
active category data or clearly acknowledge missing information.

AI image classification, image generation, and advanced AI
automation are optional and not required.

---

## 11. Additional Submission Requirements

These are submission expectations and are not separately graded.

### 11.1 Loading States

UX-01:

Provide loading states for:

- Initial application loading.
- Dashboard data loading.
- Table data loading.
- Form submission.
- Image uploads.
- Payment processing.
- AI responses.

Use skeleton loaders or suitable loading animations.

### 11.2 Error Pages

UX-02:

Create:

- Custom 404 page.
- Custom 500 error page.
- Unauthorized access page.
- Access denied page.

Display clear and user-friendly error messages.

### 11.3 In-App Notifications

NOT-01:

Implement basic in-app notifications.

Supported events include:

- New collection request.
- Request approved.
- Request rejected.
- Pickup scheduled.
- Waste collected.
- Final fee available.
- Payment completed.
- Recycling completed.

Requirements:

- Store notifications in MongoDB.
- Associate notifications with the correct users.
- Users must only access their own notifications.
- Support notification read status.

WebSocket and real-time push notifications are not required.

### 11.4 Image Upload

IMG-01:

Use Cloudinary or another suitable image hosting service.

Support:

- Waste category images.
- Customer profile images.
- Operator profile images.
- Waste images.
- Collection proof images.

Waste category images are required.

All other listed image uploads are optional.

Validate image type and file size.

### 11.5 Form Validation

VAL-01:

Implement frontend and backend validation for:

- Registration.
- Login.
- Collection requests.
- Category creation.
- Pricing management.
- Operator creation.
- Recycling records.
- Payment information.

Frontend validation must not replace backend validation.

### 11.6 Responsive Design

UX-03:

All pages must work correctly on:

- Mobile devices.
- Tablets.
- Desktop screens.

Avoid broken layouts and page-wide horizontal scrolling.

---

## 12. Challenge Requirements

### 12.1 Advanced Search, Sorting, Filtering and Pagination

CH-01:

Implement advanced search, sorting, filtering, and pagination
on relevant admin and operator pages.

### 12.2 Advanced JWT Verification and Resource Ownership

CH-02:

- Verify JWTs securely in Express.
- Implement role-based middleware.
- Verify resource ownership.
- Prevent unauthorized data access.
- Prevent unauthorized resource modification.

### 12.3 Advanced MongoDB Aggregation

CH-03:

Implement MongoDB aggregation pipelines for:

1. Total collected waste by category.
2. Total recyclable and non-recyclable waste.
3. Monthly waste collection statistics.
4. Monthly revenue.
5. Area-wise collection statistics.
6. Recycling center performance.
7. Collection request status distribution.

All statistics must be generated from actual database records.

Do not hardcode dashboard statistics.

### 12.4 Advanced Payment and Processing Validation

CH-04:

- Prevent duplicate successful payments.
- Prevent duplicate transaction processing.
- Verify transaction details with the payment gateway.
- Validate actual collected quantities.
- Validate recyclable and non-recyclable quantities.
- Prevent processing before verified payment.
- Prevent completion before all categories are processed.

---

## 13. Technology Stack

### 13.1 Assignment Technology Constraints

Frontend:

- Next.js App Router.
- TypeScript or JavaScript.
- ShadCN UI, DaisyUI, or HeroUI.
- Tailwind CSS.
- Framer Motion or Motion.

Authentication and authorization:

- Better Auth.
- MongoDB Adapter.
- JWT integration.
- Role-Based Access Control.

Backend:

- Node.js.
- Express.js.
- TypeScript or JavaScript.
- MongoDB.
- Mongoose.

Payment:

- SSLCommerz or Stripe.

AI:

- Gemini API or another suitable AI API.

Additional tools:

- Cloudinary or suitable image hosting.
- Recharts.
- React Hook Form and Zod, optional.
- Git and GitHub.

### 13.2 Proposed Project Technology Selection

The following choices are proposed for this implementation.

Frontend:

- Next.js App Router.
- TypeScript.
- Tailwind CSS.
- ShadCN UI.
- TanStack Query.
- React Hook Form.
- Zod.
- Motion.
- Recharts.
- Lucide React.
- Better Auth Client.

Backend:

- Node.js.
- Express.js.
- TypeScript.
- MongoDB Atlas.
- Mongoose.
- Better Auth.
- MongoDB Adapter.
- Better Auth JWT integration.
- jose.
- Zod.

External services:

- SSLCommerz Sandbox.
- Gemini API.
- Cloudinary.

Development tools:

- npm.
- Git.
- GitHub.
- VS Code.
- Postman.
- MongoDB Compass.

Testing tools:

- Vitest.
- Supertest.
- Playwright.

Proposed deployment:

- Frontend: Vercel.
- Backend: Railway or Render.
- Database: MongoDB Atlas.

Final implementation decisions will be documented separately.

---

## 14. UI Design Requirements

### 14.1 General UI

UI-01:

- Unique and professional environmental design.
- Consistent heading fonts, sizes, and colors.
- Balanced paragraph spacing.
- Readable font sizes.
- Uniform image sizes.
- Consistent button styles.
- Proper spacing and alignment.
- Equal-sized cards within similar sections.
- Suitable icons and illustrations.
- Subtle animations.
- Use the current X logo if X is included.

### 14.2 Dashboard UI

UI-02:

- Responsive sidebar.
- Consistent color theme.
- Full-width dashboard content.
- Summary cards.
- Charts and graphs.
- Tables with pagination.
- Search and filter controls.
- User profile section.
- Notification interface.
- Confirmation dialogs for destructive actions.

### 14.3 Responsiveness

UI-03:

All public pages and dashboards must support mobile, tablet,
and desktop layouts.

---

## 15. Architectural Constraints

The following constraints reflect the agreed project direction.

- Maintain two independent repositories.
- Do not use a monorepo.
- Use REST API communication.
- Keep all authoritative business logic on the backend.
- Keep database access on the backend.
- Keep private credentials on the backend.
- Use Better Auth to manage authentication records.
- Use Mongoose to manage application data.
- Enforce backend authentication and authorization.
- Validate resource ownership.
- Preserve historical collection prices.
- Preserve historical collection and payment records.
- Generate dashboard statistics from actual records.

The proposed backend architecture is module-based and layered.

The proposed frontend architecture is feature-based.

Detailed architecture will be defined in ARCHITECTURE.md.

---

## 16. Open Decisions

The following issues require clarification during system design.

These are not additional mandatory assignment features.

| ID | Issue | Proposed Resolution |
|---|---|---|
| OPEN-01 | Google login may not provide phone number | Require profile completion before creating a pickup request. |
| OPEN-02 | Collection start is not an official request status | Store collectionStartedAt without adding a new status. |
| OPEN-03 | Recycling center administration is not explicitly defined | Add simple admin-managed recycling centers. |
| OPEN-04 | Accepted waste examples are missing from category creation fields | Add an acceptedWaste field. |
| OPEN-05 | Missing or zero category price | Define required pricing and zero-fee behavior. |
| OPEN-06 | Cancelled payment has no official payment status | Store attempt cancellation details separately and define consistent request payment status behavior. |
| OPEN-07 | Recyclable and actually recycled waste are different | Define accurate reporting terminology and metric rules. |
| OPEN-08 | Pending and collected statistics are not precisely defined | Define exact status filters in business rules. |
| OPEN-09 | Temporary operator password and account deactivation | Define secure password setup and deactivation behavior. |
| OPEN-10 | Admin and operator profile routes are not specified | Define role-appropriate profile routes. |
| OPEN-11 | Operator reassignment after scheduling | Define schedule confirmation and notification behavior. |
| OPEN-12 | Payment timeout and late gateway responses | Define reconciliation and retry rules. |
| OPEN-13 | Currency, weight precision, timezone and image size | Define consistent system-wide conventions. |
| OPEN-14 | Brand name, contact information and additional homepage content | Finalize during UI planning. |

---

## 17. Acceptance Criteria

The application will be considered functionally complete when:

1. Guests can access public pages without authentication.
2. Customers can register and log in securely.
3. Google authentication works correctly.
4. Public registration cannot create privileged users.
5. All three roles can access their respective dashboards.
6. Unauthorized dashboard and API access is prevented.
7. Admin can manage categories, operators, and service areas.
8. Dynamic public category information comes from MongoDB.
9. Customers can submit multi-category collection requests.
10. Requests preserve the applicable unit prices.
11. Admin can approve, reject, and assign requests.
12. Operators can schedule and record assigned collections.
13. Final collection fees are calculated correctly on the backend.
14. Payment sessions work through the selected gateway.
15. Payment success is verified on the backend.
16. Duplicate successful payments are prevented.
17. Failed and cancelled payments can be retried safely.
18. Operators can record recycling after verified payment.
19. Recycling weight validation is enforced.
20. Requests cannot be completed before all categories are processed.
21. Customer request timelines display the correct progress.
22. Notifications reach the correct users.
23. Dashboard statistics use real database records.
24. Advanced search, sorting, filtering, and pagination work.
25. The AI assistant answers relevant recycling questions.
26. The AI assistant does not fabricate platform records.
27. Image uploads and validations work correctly.
28. Loading and error states are available.
29. All pages are responsive.
30. Historical records and resource ownership are protected.

---

## 18. Documentation Plan

Additional project documentation:

- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- UI_GUIDELINES.md
- TEST_CASES.md
- DEVELOPMENT_PLAN.md
- DECISIONS.md
- PROGRESS.md
- AGENTS.md

This document is the requirements baseline.

Detailed design documents must not silently change mandatory
requirements.

No application feature is claimed to be implemented by this document.

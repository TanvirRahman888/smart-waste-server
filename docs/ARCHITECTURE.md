
# Smart Waste Collection & Recycling Platform

## System Architecture Document

- Version: 0.1
- Status: Proposed Architecture
- Requirements Reference: docs/REQUIREMENTS.md
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Development Strategy: Backend-First Vertical Slice

---

## 1. Purpose

This document defines the technical architecture of the Smart Waste
Collection & Recycling Platform.

It establishes the system boundaries, technology choices, folder
structures, communication patterns, authentication architecture,
database access strategy, external service integrations, security
principles, testing strategy, and deployment approach.

All developers and AI coding assistants must follow this document
together with REQUIREMENTS.md.

Mandatory assignment requirements take precedence over proposed
architectural decisions.

---

## 2. Architectural Goals

The architecture must support:

- Independent frontend and backend development.
- Independent frontend and backend deployment.
- Clear separation of responsibilities.
- Maintainable and organized source code.
- Secure authentication and authorization.
- Reliable collection and payment workflows.
- Consistent database records.
- Reusable frontend components.
- Predictable REST API contracts.
- Automated and manual testing.
- AI-assisted development without unnecessary complexity.

The application must avoid overengineering.

Microservices, distributed queues, Kubernetes, and complex
event-driven infrastructure are not required.

---

## 3. High-Level System Architecture

The system consists of two independent applications.

    Customer / Operator / Admin
                |
                v
        Next.js Frontend
                |
          HTTPS REST API
          JSON + JWT
                |
                v
        Express.js Backend
                |
        Business Logic Layer
                |
     +----------+----------+
     |          |          |
     v          v          v
   MongoDB   External    Better Auth
             Services    MongoDB Adapter

External services:

- SSLCommerz for payment processing.
- Gemini API for AI assistance.
- Cloudinary for image hosting.

The Express backend is the authoritative system for application
data, security, pricing, payments, and business rules.

The Next.js frontend is responsible for presentation and user
interaction.

---

## 4. Repository Architecture

The project must maintain two independent Git repositories.

### 4.1 Local Workspace

    Smart-Waste-Workspace/
    |
    |-- smart-waste-client/
    |   |-- .git/
    |   |-- docs/
    |   |-- src/
    |   |-- package.json
    |   |-- package-lock.json
    |   |-- .env.example
    |   |-- .gitignore
    |   |-- AGENTS.md
    |   |-- README.md
    |
    |-- smart-waste-server/
        |-- .git/
        |-- docs/
        |-- src/
        |-- package.json
        |-- package-lock.json
        |-- .env.example
        |-- .gitignore
        |-- AGENTS.md
        |-- README.md

The parent workspace is not a Git repository.

### 4.2 Repository Rules

- Do not use a monorepo.
- Do not use workspace-based package sharing.
- Do not import source code across repositories.
- Maintain independent package.json files.
- Maintain independent dependency lock files.
- Maintain independent Git histories.
- Maintain independent environment variables.
- Maintain independent build configurations.
- Maintain independent deployment configurations.
- Communicate through documented HTTP APIs.

Shared API types may be generated from an OpenAPI specification
when necessary, but no shared runtime package is required.

---

## 5. Technology Stack

### 5.1 Frontend

| Technology | Responsibility |
|---|---|
| Next.js App Router | Routing, rendering, and layouts |
| TypeScript | Static type safety |
| Tailwind CSS | Styling and responsive design |
| ShadCN UI | Accessible and reusable UI components |
| TanStack Query | Server state and API cache |
| React Hook Form | Form state management |
| Zod | Form and input validation |
| Motion | Subtle animations |
| Recharts | Dashboard charts |
| Lucide React | Icons |
| Better Auth Client | Authentication and session interaction |
| Fetch API | HTTP API communication |

### 5.2 Backend

| Technology | Responsibility |
|---|---|
| Node.js | Server runtime |
| Express.js | HTTP server and REST APIs |
| TypeScript | Static type safety |
| MongoDB Atlas | Database hosting |
| MongoDB | Persistent data storage |
| Mongoose | Application data modeling |
| Better Auth | Authentication and session management |
| Better Auth MongoDB Adapter | Authentication data persistence |
| Better Auth JWT Plugin | JWT issuance and JWKS |
| jose | JWT verification |
| Zod | API input validation |
| dotenv | Environment configuration |
| cors | Cross-origin request configuration |
| helmet | HTTP security headers |
| Rate limiting middleware | Request abuse prevention |

### 5.3 External Services

| Service | Responsibility |
|---|---|
| SSLCommerz | Collection fee payments |
| Google OAuth | Google authentication |
| Gemini API | AI waste management assistant |
| Cloudinary | Image storage and delivery |

### 5.4 Development and Testing

| Tool | Responsibility |
|---|---|
| npm | Dependency management |
| Git | Version control |
| GitHub | Repository hosting |
| VS Code | Development environment |
| Postman | Manual API testing |
| MongoDB Compass | Database inspection |
| ESLint | Code quality checks |
| Prettier | Code formatting |
| Vitest | Unit and integration testing |
| Supertest | Express API testing |
| Playwright | End-to-end testing |

### 5.5 Technology Rules

- Use supported stable package versions.
- Use a supported Node.js LTS release.
- Verify package compatibility before installation.
- Use TypeScript strict mode.
- Use ES modules for the backend.
- Commit package-lock.json in each repository.
- Avoid unnecessary dependencies.
- Do not introduce alternative frameworks without a documented reason.
- Do not use both Stripe and SSLCommerz.
- Use SSLCommerz sandbox mode during development.

Exact package versions will be recorded during project setup.

---

## 6. Frontend Architecture

### 6.1 Architectural Pattern

Use feature-based frontend architecture.

Route definitions and page layouts belong inside the Next.js app
directory.

Feature-specific components, hooks, API functions, validation
schemas, and types belong inside their respective feature directories.

Reusable application-wide components belong inside components.

### 6.2 Frontend Folder Structure

    smart-waste-client/
    |
    |-- public/
    |   |-- images/
    |   |-- icons/
    |
    |-- src/
    |   |-- app/
    |   |   |-- (public)/
    |   |   |   |-- layout.tsx
    |   |   |   |-- page.tsx
    |   |   |   |-- about/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- services/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- waste-categories/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- privacy-policy/
    |   |   |   |-- terms-and-conditions/
    |   |   |
    |   |   |-- (auth)/
    |   |   |   |-- layout.tsx
    |   |   |   |-- login/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- register/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- complete-profile/
    |   |   |
    |   |   |-- dashboard/
    |   |   |   |-- layout.tsx
    |   |   |   |-- page.tsx
    |   |   |   |-- request-pickup/
    |   |   |   |   |-- page.tsx
    |   |   |   |-- requests/
    |   |   |   |   |-- page.tsx
    |   |   |   |   |-- [id]/
    |   |   |   |       |-- page.tsx
    |   |   |   |-- payments/
    |   |   |   |-- profile/
    |   |   |
    |   |   |-- operator/
    |   |   |   |-- layout.tsx
    |   |   |   |-- dashboard/
    |   |   |   |-- requests/
    |   |   |   |   |-- page.tsx
    |   |   |   |   |-- [id]/
    |   |   |   |       |-- page.tsx
    |   |   |   |-- recycling/
    |   |   |   |-- profile/
    |   |   |
    |   |   |-- admin/
    |   |   |   |-- layout.tsx
    |   |   |   |-- dashboard/
    |   |   |   |-- categories/
    |   |   |   |-- operators/
    |   |   |   |-- areas/
    |   |   |   |-- requests/
    |   |   |   |-- recycling-centers/
    |   |   |   |-- profile/
    |   |   |
    |   |   |-- payment/
    |   |   |   |-- success/
    |   |   |   |-- failed/
    |   |   |   |-- cancelled/
    |   |   |
    |   |   |-- unauthorized/
    |   |   |-- access-denied/
    |   |   |-- layout.tsx
    |   |   |-- loading.tsx
    |   |   |-- error.tsx
    |   |   |-- global-error.tsx
    |   |   |-- not-found.tsx
    |   |   |-- globals.css
    |   |
    |   |-- components/
    |   |   |-- ui/
    |   |   |-- shared/
    |   |   |-- layout/
    |   |   |-- forms/
    |   |   |-- charts/
    |   |
    |   |-- features/
    |   |   |-- auth/
    |   |   |-- categories/
    |   |   |-- operators/
    |   |   |-- service-areas/
    |   |   |-- collection-requests/
    |   |   |-- payments/
    |   |   |-- recycling/
    |   |   |-- recycling-centers/
    |   |   |-- notifications/
    |   |   |-- analytics/
    |   |   |-- profile/
    |   |   |-- chatbot/
    |   |
    |   |-- hooks/
    |   |-- providers/
    |   |-- constants/
    |   |-- types/
    |   |
    |   |-- lib/
    |       |-- auth-client.ts
    |       |-- api-client.ts
    |       |-- query-client.ts
    |       |-- env.ts
    |       |-- utils.ts
    |
    |-- tests/
    |-- docs/
    |-- AGENTS.md
    |-- README.md
    |-- .env.example
    |-- .gitignore
    |-- next.config.ts
    |-- tsconfig.json
    |-- package.json
    |-- package-lock.json

This structure represents the intended project organization.

Directories and files should be created when their corresponding
features are implemented, rather than creating unnecessary empty
files during initial setup.

### 6.3 Feature Structure

Example: Waste category feature.

    features/categories/
    |
    |-- components/
    |   |-- CategoryCard.tsx
    |   |-- CategoryForm.tsx
    |   |-- CategoryTable.tsx
    |
    |-- hooks/
    |   |-- useCategories.ts
    |
    |-- category.api.ts
    |-- category.types.ts
    |-- category.validation.ts

### 6.4 Frontend Responsibilities

The frontend must:

- Render public website pages.
- Render role-specific dashboards.
- Manage user interactions.
- Provide forms and input validation.
- Communicate with backend REST APIs.
- Manage server state and cache.
- Display authentication state.
- Display role-appropriate navigation.
- Redirect users to appropriate dashboards.
- Display loading, empty, success, and error states.
- Display notifications.
- Render responsive charts and tables.
- Display payment results obtained from the backend.

### 6.5 Frontend Restrictions

The frontend must not:

- Connect directly to MongoDB.
- Use Mongoose.
- Store backend secrets.
- Implement authoritative business logic.
- Trust browser-provided user roles.
- Decide whether a payment is successful.
- Modify final collection fees.
- Determine resource ownership without backend verification.
- Hardcode database-driven category information.
- Hardcode dashboard statistics.
- Implement duplicate business APIs using Next.js route handlers.

Infrastructure-level authentication proxying is permitted, but
authentication logic must remain in the Express backend.

### 6.6 Rendering Strategy

Use Server Components by default where appropriate.

Use Client Components for:

- Interactive forms.
- Authentication hooks.
- Dashboard state.
- Charts.
- Modals and dialogs.
- Chatbot interactions.
- Client-side API queries.
- Browser-dependent interactions.

Public category and service data may be fetched on the server.

Public data caching must use an explicit freshness or revalidation
strategy so category updates become visible within the intended
freshness window.

Private user data must not be cached globally or shared across
users.

### 6.7 State Management

Use:

- TanStack Query for remote server state.
- React Hook Form for form state.
- React useState for local component state.
- React Context for small application-wide concerns.
- Better Auth Client for authentication session state.
- URL search parameters for table filters and pagination.

Redux is not required.

Clear private query caches when users log out or accounts change.

Invalidate relevant query caches after successful mutations.

### 6.8 Reusable UI Components

Build shared components where repeated usage is justified.

Examples:

- Navbar.
- Footer.
- DashboardSidebar.
- DashboardHeader.
- PageHeader.
- StatCard.
- DataTable.
- SearchInput.
- FilterSelect.
- Pagination.
- StatusBadge.
- ConfirmDialog.
- ImageUploader.
- EmptyState.
- ErrorState.
- LoadingSkeleton.
- RequestTimeline.
- NotificationMenu.

The UI design system will be defined in UI_GUIDELINES.md.

---

## 7. Backend Architecture

### 7.1 Architectural Pattern

Use a module-based layered architecture inside the independent
Express backend.

Each business domain must have a clearly defined module.

The backend is independently deployable from the frontend.

Separate microservices are not required.

### 7.2 Backend Folder Structure

    smart-waste-server/
    |
    |-- src/
    |   |-- app.ts
    |   |-- server.ts
    |   |
    |   |-- app/
    |   |   |-- config/
    |   |   |   |-- env.ts
    |   |   |   |-- database.ts
    |   |   |   |-- auth.ts
    |   |   |
    |   |   |-- modules/
    |   |   |   |-- auth/
    |   |   |   |-- user/
    |   |   |   |-- operator/
    |   |   |   |-- category/
    |   |   |   |-- area/
    |   |   |   |-- collection-request/
    |   |   |   |-- payment/
    |   |   |   |-- recycling/
    |   |   |   |-- recycling-center/
    |   |   |   |-- notification/
    |   |   |   |-- analytics/
    |   |   |   |-- upload/
    |   |   |   |-- ai/
    |   |   |
    |   |   |-- middlewares/
    |   |   |   |-- verifyJWT.ts
    |   |   |   |-- requireRole.ts
    |   |   |   |-- validateRequest.ts
    |   |   |   |-- globalErrorHandler.ts
    |   |   |   |-- notFound.ts
    |   |   |   |-- rateLimiter.ts
    |   |   |
    |   |   |-- routes/
    |   |   |   |-- index.ts
    |   |   |
    |   |   |-- integrations/
    |   |   |   |-- sslcommerz.ts
    |   |   |   |-- gemini.ts
    |   |   |   |-- cloudinary.ts
    |   |   |
    |   |   |-- errors/
    |   |   |   |-- AppError.ts
    |   |   |
    |   |   |-- constants/
    |   |   |   |-- roles.ts
    |   |   |   |-- statuses.ts
    |   |   |
    |   |   |-- interfaces/
    |   |   |   |-- common.interface.ts
    |   |   |
    |   |   |-- types/
    |   |   |   |-- express.d.ts
    |   |   |
    |   |   |-- utils/
    |   |       |-- catchAsync.ts
    |   |       |-- sendResponse.ts
    |   |       |-- pagination.ts
    |   |       |-- money.ts
    |   |       |-- weight.ts
    |   |
    |   |-- scripts/
    |       |-- seedAdmin.ts
    |       |-- seedDemoData.ts
    |
    |-- tests/
    |   |-- unit/
    |   |-- integration/
    |   |-- fixtures/
    |
    |-- docs/
    |-- AGENTS.md
    |-- README.md
    |-- .env.example
    |-- .gitignore
    |-- tsconfig.json
    |-- package.json
    |-- package-lock.json

This is the target structure.

Do not create every module before its implementation phase.

### 7.3 Individual Module Structure

Example: Category module.

    category/
    |
    |-- category.interface.ts
    |-- category.model.ts
    |-- category.validation.ts
    |-- category.service.ts
    |-- category.controller.ts
    |-- category.route.ts

Additional files may be introduced when a module requires them.

### 7.4 Layer Responsibilities

#### Route Layer

Responsible for:

- Defining HTTP endpoints.
- Attaching authentication middleware.
- Attaching authorization middleware.
- Attaching request validation middleware.
- Calling the correct controller.

#### Middleware Layer

Responsible for:

- JWT verification.
- Authentication context creation.
- Role authorization.
- Request validation.
- Rate limiting.
- Cross-cutting security concerns.
- Global error handling.

#### Controller Layer

Responsible for:

- Reading validated request data.
- Calling service functions.
- Returning standardized HTTP responses.
- Passing errors to the error handler.

Controllers must remain thin.

Controllers must not contain complex business logic.

#### Service Layer

Responsible for:

- Business rules.
- Resource ownership validation.
- Database operations.
- Request status transitions.
- Estimated and final fee calculation.
- Payment verification workflows.
- Recycling validation.
- Notification creation.
- Transaction coordination.

Service functions must not depend unnecessarily on Express request
or response objects.

#### Model Layer

Responsible for:

- Mongoose schema definitions.
- Field types.
- Database indexes.
- Persistence-level validation.
- Data relationships.

#### Integration Layer

Responsible for communication with:

- SSLCommerz.
- Gemini API.
- Cloudinary.

External service implementation details must not be distributed
throughout unrelated modules.

### 7.5 Application Entry Points

app.ts:

- Create and configure the Express application.
- Register global middleware.
- Mount authentication endpoints.
- Mount application REST APIs.
- Register not-found handling.
- Register global error handling.
- Export the Express application for testing.

server.ts:

- Load validated environment configuration.
- Establish database connections.
- Initialize required resources.
- Start the HTTP server.
- Handle graceful shutdown.
- Close database connections on shutdown.

Do not start accepting normal requests before required database
connections are ready.

### 7.6 Middleware Order

Use an intentional middleware order:

1. Request identification and logging.
2. Security headers.
3. CORS configuration.
4. Relevant rate limiting.
5. Better Auth handler.
6. Application body-parsing middleware.
7. REST API routes.
8. Not-found handler.
9. Global error handler.

Better Auth must be mounted before application body parsers that
would consume its incoming request stream.

Payment callback routes must receive the request body format
required by the selected gateway.

---

## 8. Backend Module Responsibilities

### 8.1 Auth Module

- Better Auth configuration support.
- Authentication-related application operations.
- Customer registration restrictions.
- Google authentication.
- Session management.
- JWT issuance and verification integration.
- Secure initial admin setup.

### 8.2 User Module

- User profile retrieval.
- Permitted profile updates.
- Account information.
- User status checks.
- Role-aware user operations.

Better Auth remains the source of truth for user identity.

### 8.3 Operator Module

- Admin-controlled operator account creation.
- Operator information updates.
- Activation and deactivation.
- Assigned request information.
- Operator statistics.
- Safe account deletion restrictions.

### 8.4 Category Module

- Waste category CRUD.
- Category activation and deactivation.
- Collection unit pricing.
- Accepted waste examples.
- Public active category retrieval.
- Historical reference protection.

### 8.5 Area Module

- Service area CRUD.
- Area activation and deactivation.
- Active service area retrieval.
- Validation of available collection areas.

### 8.6 Collection Request Module

- Customer request creation.
- Unique request number generation.
- Customer and category snapshots.
- Estimated fee calculation.
- Admin approval and rejection.
- Operator assignment and reassignment.
- Pickup scheduling.
- Collection start tracking.
- Actual weight recording.
- Final fee calculation.
- Request cancellation.
- Request status transitions.
- Status history.

This is the central business module.

### 8.7 Payment Module

- Payment attempt creation.
- Gateway session creation.
- Gateway callback handling.
- Server-side payment verification.
- Payment history.
- Duplicate processing prevention.
- Failed and cancelled payment retries.
- Payment reconciliation.

### 8.8 Recycling Module

- Paid request retrieval.
- Category-wise processing records.
- Recyclable weight recording.
- Non-recyclable weight recording.
- Recycling weight validation.
- Processing status management.
- Request completion.

### 8.9 Recycling Center Module

- Recycling center information.
- Active recycling center retrieval.
- Admin-managed center records.
- Historical center reference protection.

### 8.10 Notification Module

- Event-based notification creation.
- User-specific notification retrieval.
- Notification read status.
- Unread notification count.

### 8.11 Analytics Module

- Customer dashboard statistics.
- Operator dashboard statistics.
- Admin dashboard statistics.
- MongoDB aggregation pipelines.
- Monthly statistics.
- Category distribution.
- Area-wise statistics.
- Recycling center performance.

### 8.12 Upload Module

- Authorized image uploads.
- File type validation.
- File size validation.
- Cloudinary integration.
- Image reference management.

### 8.13 AI Module

- AI chat endpoint.
- System instruction management.
- Active waste category context.
- Gemini API communication.
- Conversation input validation.
- AI response handling.
- AI rate limiting.

---

## 9. Database Architecture

### 9.1 Database Strategy

Use MongoDB as the primary persistent database.

Use a single application database unless a specific environment
requires separation.

Use separate databases for:

- Local development.
- Automated testing.
- Production.

Test data must never be written to the production database.

### 9.2 Authentication Data

Better Auth must manage its own authentication collections
through the MongoDB adapter.

These include user, account, session, verification, and any
plugin-specific authentication records.

Exact collection names and authentication fields must follow
the installed Better Auth version and approved configuration.

Do not create a second independent credential system.

Do not store passwords manually in business models.

Do not bypass Better Auth when creating password-based accounts.

### 9.3 Application Data

Use Mongoose for application-specific collections.

Proposed collections:

| Collection | Responsibility |
|---|---|
| wasteCategories | Categories and current unit prices |
| serviceAreas | Available collection areas |
| collectionRequests | Collection workflow records |
| payments | Payment attempts and transactions |
| recyclingCenters | Recycling center records |
| notifications | User-specific notifications |

User identity and roles remain associated with Better Auth's
user records.

### 9.4 Database Connections

The Express application is responsible for initializing:

- Better Auth's MongoDB database access.
- Mongoose application database access.

Both must target the correct application database.

Database clients and connections must be reused instead of
creating a new connection for each HTTP request.

Connection configuration must be compatible with the installed
MongoDB driver, Mongoose, and Better Auth versions.

Use a replica-set-capable MongoDB deployment for workflows that
require multi-document transactions.

### 9.5 User Identity References

Business records must reference the canonical Better Auth user ID.

Use the user identifier exposed by Better Auth consistently.

Do not assume that every authentication user ID can safely be
converted to a MongoDB ObjectId.

The exact identity representation will be finalized in DATABASE.md.

### 9.6 Collection Request Modeling

A collection request is the central business entity.

A request should contain:

- Request number.
- Customer reference.
- Customer information snapshot.
- Assigned operator reference.
- Service area reference.
- Waste item array.
- Category information snapshots.
- Estimated weights.
- Actual weights.
- Saved unit prices.
- Pickup information.
- Confirmed schedule.
- Collection information.
- Estimated fee.
- Final fee.
- Request status.
- Payment status.
- Category-wise recycling information.
- Status history.
- Creation and update timestamps.

Waste items and category-wise recycling records should be
embedded within the collection request.

Payments and notifications should remain separate collections.

### 9.7 Historical Data Protection

Existing collection requests must preserve:

- Applicable category names.
- Applicable unit prices.
- Relevant customer information.
- Pickup and collection information.
- Payment records.
- Recycling records.

Changing current category prices must not modify existing
collection request prices.

Referenced categories, areas, and operators must not be removed
in ways that break historical records.

### 9.8 Data Precision

Proposed conventions:

- Store monetary values in integer minor currency units.
- Use BDT as the collection payment currency.
- Use integer grams internally for precise weight calculations.
- Display waste quantities in kilograms.
- Store timestamps in UTC.
- Display local schedule information using Asia/Dhaka timezone.
- Preserve date-only and time-slot semantics where appropriate.

Apply an explicit and consistent monetary rounding rule.

The exact precision and rounding rules will be finalized in
BUSINESS_RULES.md and DATABASE.md.

### 9.9 Database Indexes

Create indexes based on actual query requirements.

Important index candidates:

- Unique request number.
- Unique internal payment attempt identifier.
- Unique gateway transaction identifier when present.
- One successful payment per collection request.
- Customer reference and creation date.
- Operator reference and request status.
- Request status and creation date.
- Payment status.
- Notification recipient and creation date.
- Active category and service area lookup.

Use an appropriate partial unique index where uniqueness should
apply only to successfully paid transactions.

Database schemas and exact indexes will be defined in DATABASE.md.

---

## 10. Authentication Architecture

### 10.1 Authentication Ownership

Better Auth Server runs inside the Express backend.

The Next.js application uses Better Auth Client.

Authentication endpoints are mounted under:

    /api/auth

Application REST endpoints are mounted under:

    /api/v1

Authentication endpoints follow Better Auth's native API contract.

### 10.2 Supported Authentication Methods

- Email and password registration.
- Email and password login.
- Google login.
- Logout.
- Session retrieval.

Public account creation must only create customer accounts.

Admin accounts must use secure initial setup.

Only authorized admins may create operator accounts.

### 10.3 Session and JWT Separation

Better Auth sessions and JWTs serve different purposes.

Better Auth manages authentication sessions.

The JWT plugin issues JWTs for protected application API access.

Do not assume the ordinary Better Auth session token is a
JWKS-verifiable JWT.

Do not use a Google ID token as an application API access token.

Do not create a duplicate custom password authentication system.

### 10.4 Authentication Flow

    User
      |
      v
    Next.js Authentication Form
      |
      v
    Better Auth Client
      |
      v
    Express Better Auth Handler
      |
      v
    Better Auth MongoDB Adapter
      |
      v
    Authenticated Session
      |
      v
    Retrieve JWT using JWT Plugin
      |
      v
    Protected Express REST APIs

### 10.5 JWT Verification

Protected API requests must include:

    Authorization: Bearer <token>

Express must:

1. Extract the bearer token.
2. Reject missing or malformed tokens.
3. Verify the token signature using trusted signing keys.
4. Validate the expected signing algorithm.
5. Validate token expiration.
6. Validate issuer and audience.
7. Validate the authenticated user identifier.
8. Load the current account status and authoritative role.
9. Attach verified identity to the request context.
10. Continue to authorization checks.

Use the jose library and Better Auth's JWT and JWKS mechanism.

Never authorize a request by merely decoding a token.

Do not accept arbitrary JWKS URLs supplied by clients.

### 10.6 Token Lifecycle

- Use short-lived JWTs.
- Prefer in-memory browser storage for access JWTs.
- Retrieve a fresh JWT using a valid Better Auth session.
- Do not persist long-lived access tokens in localStorage.
- Never include tokens in URLs.
- Never log tokens.
- Clear client authentication state and private query caches
  during logout.
- Handle expired tokens and invalid sessions safely.

A signed JWT may remain valid until expiration even after logout.

The security design must define whether immediate revocation is
required and, where necessary, implement a suitable server-side
session or revocation check.

Inactive accounts must not be authorized solely because they
still possess a previously issued JWT.

### 10.7 User Roles

Use exactly three canonical roles:

- customer
- operator
- admin

Store and validate role information on the backend.

Public account registration must not accept privileged roles.

Users cannot modify their own roles.

Account-management operations must use authorized server-side
Better Auth operations or supported configuration mechanisms.

### 10.8 Dashboard Redirection

| Role | Dashboard |
|---|---|
| customer | /dashboard |
| operator | /operator/dashboard |
| admin | /admin/dashboard |

Unauthenticated users attempting to access protected pages must
be redirected to Login.

Authenticated users must not access unauthorized dashboard
content.

Frontend route protection improves navigation and user experience.

Express authorization remains mandatory for every private
resource and operation.

### 10.9 Separate-Origin Authentication

The frontend and backend are independent applications.

Local development:

- Frontend origin: http://localhost:3000
- Backend origin: http://localhost:5000

Recommended production setup:

- Frontend: https://app.example.com
- Backend: https://api.example.com

These are example domains.

Configure:

- Explicit trusted origins.
- Correct CORS policies.
- Secure authentication cookies.
- Correct OAuth callback URLs.
- Correct JWT issuer and audience.
- HTTPS in production.

When frontend and backend use unrelated hosting domains, browsers
may restrict cross-site authentication cookies.

Use a same-origin authentication reverse proxy where necessary.

Preferred fallback:

    Browser
      |
      v
    Frontend Origin /api/auth/*
      |
      v
    Infrastructure Rewrite or Reverse Proxy
      |
      v
    Express Better Auth Handler

The proxy must only forward authentication traffic.

It must not duplicate authentication logic or business APIs.

Application REST API requests may still communicate directly with
the Express backend using bearer JWTs.

Configure Better Auth's public base URL, client URL, trusted
origins, cookie behavior, proxy handling, and Google callback URL
consistently with the selected deployment topology.

Do not disable CSRF protection to solve cross-origin issues.

Authentication must be tested on actual deployment origins,
including browsers with restrictive cookie policies.

---

## 11. Authorization Architecture

### 11.1 Authorization Layers

Every protected business operation must apply the relevant layers:

    Authentication
          |
          v
    Role Authorization
          |
          v
    Resource Ownership
          |
          v
    Business State Validation
          |
          v
    Execute Operation

### 11.2 Authentication

Verify that the caller has a valid identity.

### 11.3 Role Authorization

Verify that the authenticated user has permission to perform
the requested operation.

### 11.4 Resource Ownership

Verify that the authenticated user can access the specific record.

Examples:

- Customer ID must match request owner.
- Operator ID must match the assigned operator.
- Notification recipient must match the authenticated user.
- Payment records must belong to the authenticated customer.

### 11.5 Business State Validation

Even authorized users must obey business workflow restrictions.

Examples:

- Operators cannot collect unapproved requests.
- Customers cannot cancel after collection starts.
- Operators cannot recycle unpaid requests.
- Requests cannot be completed before all categories are processed.

Use the appropriate current state and ownership conditions in
database updates to protect against concurrent modifications.

Detailed permissions will be defined in USER_PERMISSIONS.md.

---

## 12. REST API Architecture

### 12.1 Base URLs

Application API:

    /api/v1

Authentication API:

    /api/auth

Health endpoint:

    GET /health

### 12.2 HTTP Methods

| Method | Responsibility |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or initiate operations |
| PATCH | Update resources or perform state transitions |
| DELETE | Remove eligible unused resources |

### 12.3 API Route Organization

Proposed public resources:

    /api/v1/categories
    /api/v1/areas
    /api/v1/analytics/public

Proposed customer resources:

    /api/v1/customer/requests
    /api/v1/customer/payments
    /api/v1/customer/profile
    /api/v1/customer/dashboard

Proposed operator resources:

    /api/v1/operator/requests
    /api/v1/operator/recycling
    /api/v1/operator/dashboard

Proposed administrative resources:

    /api/v1/admin/categories
    /api/v1/admin/operators
    /api/v1/admin/areas
    /api/v1/admin/requests
    /api/v1/admin/recycling-centers
    /api/v1/admin/dashboard

Proposed shared authenticated resources:

    /api/v1/notifications
    /api/v1/uploads
    /api/v1/profile
    /api/v1/ai/chat

Proposed payment integration endpoints:

    /api/v1/payments/initiate
    /api/v1/payments/callback/success
    /api/v1/payments/callback/fail
    /api/v1/payments/callback/cancel
    /api/v1/payments/ipn

These routes are architectural proposals.

Exact routes, methods, payloads, response schemas, and access
requirements will be defined in API_CONTRACTS.md.

### 12.4 Standard Success Response

Example:

    {
      "success": true,
      "message": "Operation completed successfully",
      "data": {}
    }

### 12.5 Standard Paginated Response

Example:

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

### 12.6 Standard Error Response

Example:

    {
      "success": false,
      "message": "Validation failed",
      "code": "VALIDATION_ERROR",
      "errors": [
        {
          "field": "email",
          "message": "Invalid email address"
        }
      ]
    }

Better Auth's native endpoints and external gateway callbacks
may require different response formats.

Do not wrap or alter third-party protocol responses in ways
that break their documented contracts.

### 12.7 HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Successful operation |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Missing or invalid authentication |
| 403 | Insufficient permission |
| 404 | Resource not found |
| 409 | Conflict or invalid state transition |
| 422 | Input validation failure |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

Use consistent error codes throughout the API.

Do not expose internal stack traces or database errors to clients.

### 12.8 Search, Filtering, and Pagination

List endpoints should support appropriate query parameters.

Example:

    ?page=1&limit=10&search=plastic&sortBy=createdAt&sortOrder=desc

Validate:

- Page number.
- Maximum page size.
- Allowed sorting fields.
- Allowed filter values.
- Search input length.

Do not pass unvalidated client query objects directly into
MongoDB queries.

Perform filtering, sorting, and pagination on the backend for
large or protected datasets.

---

## 13. Business Workflow Architecture

### 13.1 Request Statuses

Use exactly:

- REQUESTED
- APPROVED
- REJECTED
- SCHEDULED
- COLLECTED
- AWAITING_PAYMENT
- PAID
- COMPLETED
- CANCELLED

Normal workflow:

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

Alternative terminal statuses:

- REJECTED
- CANCELLED

### 13.2 Payment Statuses

Use exactly:

- UNPAID
- PENDING
- PAID
- FAILED

### 13.3 Processing Statuses

Use exactly:

- PENDING
- PROCESSED

Processing status applies independently to each waste item.

### 13.4 State Management

The backend must control all state transitions.

Prefer explicit action endpoints over a generic unrestricted
status update endpoint.

Examples:

- Approve request.
- Reject request.
- Assign or reassign operator.
- Confirm schedule.
- Start collection.
- Record actual collection.
- Finalize collection fee.
- Cancel request.
- Record recycling.
- Complete request.

Each action must validate:

- Authenticated identity.
- Required role.
- Resource ownership.
- Current request status.
- Additional business conditions.

Store collectionStartedAt to identify when physical collection
has started without introducing an additional request status.

Use atomic updates and database transactions where appropriate.

The detailed state transition matrix will be defined in
BUSINESS_RULES.md.

---

## 14. Payment Architecture

### 14.1 Selected Gateway

Proposed gateway: SSLCommerz.

Use sandbox mode for development and assignment testing.

The backend owns the payment integration.

### 14.2 Payment Flow

    Customer clicks Pay Now
                |
                v
    Express validates ownership and request state
                |
                v
    Backend reads saved final collection fee
                |
                v
    Create or reuse eligible payment attempt
                |
                v
    Create SSLCommerz payment session
                |
                v
    Return gateway URL to frontend
                |
                v
    Customer completes or abandons payment
                |
                v
    Gateway sends callback or IPN
                |
                v
    Express verifies payment with gateway
                |
                v
    Atomically persist verified payment result
                |
                v
    Update collection request to PAID
                |
                v
    Create customer notification

### 14.3 Payment Security Rules

- Never trust a frontend success page.
- Never trust a client-provided payment amount.
- Use the saved final collection fee.
- Verify gateway transaction information.
- Verify amount and currency.
- Validate the internal payment attempt reference.
- Only verified successful payments can become PAID.
- Prevent duplicate processing of the same transaction.
- Prevent multiple successful payments for one request.
- Allow safe retries after failed or cancelled payments.

### 14.4 Payment Callback Authentication

Gateway callbacks and IPN requests originate from the external
payment service.

These endpoints must not require the customer's JWT.

They must instead apply the gateway's documented server-side
verification and transaction-matching mechanism.

Callback data must be treated as untrusted until verified.

### 14.5 Idempotency and Concurrency

Use:

- Unique internal payment attempt identifiers.
- Unique verified gateway transaction identifiers.
- A partial unique index for successful request payments.
- Atomic state updates.
- Multi-document transactions where necessary.
- Safe retry and reconciliation rules.

Prevent multiple concurrent payment sessions for the same
collection request where feasible.

Do not create a replacement session while a previous attempt has
an unresolved possibility of successful payment.

A database uniqueness constraint alone cannot prevent an
external gateway from charging a customer twice.

Handle late or conflicting successful gateway responses through
a defined reconciliation process.

### 14.6 Payment Result Pages

Frontend payment result pages must retrieve the authoritative
payment status from the backend.

A successful browser redirect is not proof of payment.

Payment records and collection request status must be updated
consistently.

The exact callback, retry, reconciliation, and zero-fee behavior
will be finalized in the business and API specifications.

---

## 15. Recycling Architecture

Recycling operations belong to the assigned operator.

The backend must enforce:

- Verified successful payment.
- Correct operator ownership.
- Valid request status.
- Valid actual collected quantities.
- Non-negative recyclable quantities.
- Non-negative non-recyclable quantities.
- Active recycling center selection where applicable.

For each category:

    Recyclable Weight + Non-Recyclable Weight
    = Actual Collected Weight

Each waste item maintains its own processing status.

A collection request may become COMPLETED only when:

- Payment has been successfully verified.
- All required waste items have been processed.
- The assigned operator is authorized.
- All completion validations pass.

Recycling information must remain visible to authorized
customers, operators, and admins.

---

## 16. AI Integration Architecture

Use Gemini API for the mandatory AI-powered assistant.

The Gemini API must be called from the Express backend.

    Customer Chat Interface
                |
                v
    Express AI Endpoint
                |
                v
    Input Validation and Rate Limiting
                |
                v
    System Instruction + Active Category Context
                |
                v
    Gemini API
                |
                v
    Validated Response Handling
                |
                v
    Chat Interface

The AI assistant must:

- Explain waste categories.
- Suggest suitable waste categories.
- Explain recycling methods.
- Explain the platform's collection process.
- Guide users through request creation.
- Provide waste reduction advice.

The backend may provide active waste category information
as contextual data.

The AI assistant must not:

- Invent collection records.
- Invent payment records.
- Invent transaction information.
- Invent platform statistics.
- Access private customer records unnecessarily.
- Modify collection requests.
- Approve payments.
- Execute privileged business operations.

Use bounded conversation history and input limits.

Do not send private user information to the AI provider unless
explicitly required and authorized.

Keep the Gemini API key exclusively on the backend.

Handle service errors, timeouts, and rate limits gracefully.

---

## 17. Image Upload Architecture

Use Cloudinary for image hosting.

Supported images:

- Waste category images.
- Customer profile images.
- Operator profile images.
- Customer-provided waste images.
- Collection proof images.

Waste category images are mandatory.

Other listed image uploads are optional.

Upload flow:

    Frontend Image Selection
                |
                v
    Express Upload Endpoint
                |
                v
    Authentication and Authorization
                |
                v
    File Validation
                |
                v
    Cloudinary Upload
                |
                v
    Return Image Reference
                |
                v
    Save Image Reference in MongoDB

Validate actual file type, file size, and authorized upload purpose.

Do not rely solely on client-supplied MIME types or file extensions.

Store required image metadata, including the image URL and
Cloudinary public identifier where applicable.

Do not expose Cloudinary API secrets.

Private collection proof and waste images must use suitable
restricted or signed delivery mechanisms when needed.

Image deletion must respect historical record references.

Exact upload limits will be finalized in SECURITY.md.

---

## 18. Notification Architecture

Use database-backed in-app notifications.

Business events create notifications for the appropriate users.

Examples:

| Event | Recipient |
|---|---|
| New collection request | Admin |
| Request approved | Customer and assigned operator |
| Request rejected | Customer |
| Pickup scheduled | Customer |
| Waste collected | Customer |
| Final fee available | Customer |
| Payment completed | Customer |
| Request completed | Customer |

Additional relevant notifications may be defined in business rules.

Notification creation must occur after successful business
operations or be persisted consistently with those operations.

Avoid duplicate notifications caused by repeated payment callbacks.

Users must only access their own notifications.

Support:

- Notification listing.
- Unread count.
- Mark as read.
- Mark all as read.

Use normal REST APIs.

WebSocket and real-time push infrastructure are not required.

---

## 19. Analytics Architecture

All dashboard statistics must come from actual database records.

Use MongoDB aggregation pipelines for:

- Total collected waste by category.
- Total recyclable and non-recyclable waste.
- Monthly waste collection statistics.
- Monthly revenue.
- Area-wise collection statistics.
- Recycling center performance.
- Collection request status distribution.

Customer statistics must be scoped to the authenticated customer.

Operator statistics must be scoped to authorized assigned records.

Admin statistics may aggregate platform-wide records.

Revenue must only include successfully verified payments.

Collected waste calculations must use actual collected weights.

Recycling metrics must use validated processing records.

Do not misrepresent merely recyclable waste as independently
verified recycled output.

Avoid double counting when joining or unwinding records.

Use explicit date ranges and timezone rules for monthly reports.

Exact metric definitions will be documented in BUSINESS_RULES.md.

---

## 20. Error Handling Architecture

Use centralized error handling on the backend.

Create an application error abstraction that supports:

- HTTP status code.
- Error code.
- User-safe message.
- Optional validation details.

Handle:

- Input validation errors.
- Authentication errors.
- Authorization errors.
- Resource not found errors.
- Invalid state transitions.
- Duplicate database records.
- Database errors.
- Payment gateway errors.
- Image upload errors.
- AI service errors.
- Unexpected application errors.

The frontend must display appropriate messages and recovery
actions.

Provide:

- Custom 404 page.
- Server error UI.
- Unauthorized page.
- Access denied page.
- Loading states.
- Empty states.
- Form submission feedback.

Do not expose sensitive internal error details in production.

---

## 21. Security Architecture

### 21.1 General Principles

- Never trust client-provided identities.
- Never trust client-provided roles.
- Never trust client-provided prices.
- Never trust client-provided payment status.
- Validate all external input.
- Apply least-privilege access.
- Use secure authentication cookies.
- Use HTTPS in production.
- Protect private API endpoints.
- Validate resource ownership.
- Keep private credentials on the backend.

### 21.2 Backend Security

Implement:

- JWT signature and claim verification.
- Role-based authorization.
- Account activation checks.
- Resource ownership checks.
- Business state validation.
- Explicit CORS configuration.
- Appropriate CSRF protection for cookie-based operations.
- Rate limiting.
- HTTP security headers.
- Request body size limits.
- File validation.
- Database query validation.
- Safe error handling.

### 21.3 Secret Management

Do not commit:

- Environment files containing secrets.
- MongoDB credentials.
- Better Auth secrets.
- Google OAuth secrets.
- Payment gateway credentials.
- Gemini API keys.
- Cloudinary API secrets.

Commit only environment variable examples containing safe
placeholders.

Do not log passwords, access tokens, or sensitive payment data.

Detailed security implementation will be defined in SECURITY.md.

---

## 22. Environment Configuration

### 22.1 Frontend Environment

Proposed variables:

    NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
    NEXT_PUBLIC_AUTH_URL=http://localhost:5000

If same-origin authentication proxying is selected, configure
the auth client to use the corresponding frontend origin.

Infrastructure-level proxy destination configuration may require
an additional server-only frontend environment variable.

NEXT_PUBLIC variables must contain public configuration only.

### 22.2 Backend Environment

Proposed variables:

    NODE_ENV=development
    PORT=5000

    CLIENT_URL=http://localhost:3000
    SERVER_URL=http://localhost:5000

    MONGODB_URI=
    MONGODB_DATABASE=smart_waste

    BETTER_AUTH_SECRET=
    BETTER_AUTH_URL=http://localhost:5000

    JWT_ISSUER=
    JWT_AUDIENCE=

    GOOGLE_CLIENT_ID=
    GOOGLE_CLIENT_SECRET=

    ADMIN_EMAIL=
    ADMIN_PASSWORD=

    SSLCOMMERZ_STORE_ID=
    SSLCOMMERZ_STORE_PASSWORD=
    SSLCOMMERZ_IS_LIVE=false

    GEMINI_API_KEY=
    GEMINI_MODEL=

    CLOUDINARY_CLOUD_NAME=
    CLOUDINARY_API_KEY=
    CLOUDINARY_API_SECRET=

Admin credentials should be supplied only when running the
authorized initial setup procedure.

Do not use permanent hardcoded default admin passwords.

JWT issuer and audience configuration must match the actual
Better Auth JWT signing configuration.

### 22.3 Configuration Rules

- Validate required environment variables.
- Fail safely when required configuration is missing.
- Keep development and production values separate.
- Do not expose server secrets through frontend bundles.
- Provide a safe .env.example file for each repository.
- Require external service credentials when the corresponding
  integration is enabled.

Exact environment names may be refined during foundation setup.

---

## 23. Testing Architecture

### 23.1 Unit Testing

Test isolated business logic.

Examples:

- Estimated fee calculation.
- Final fee calculation.
- Money rounding.
- Weight conversion.
- Recycling weight validation.
- Status transition validation.
- Permission rules.

### 23.2 Integration Testing

Test actual backend behavior.

Examples:

- REST API responses.
- MongoDB persistence.
- JWT verification.
- Role authorization.
- Resource ownership.
- Category activation.
- Request creation.
- Payment verification.
- Payment idempotency.
- Concurrent state transitions.

Use an isolated test database.

Mock external providers where appropriate.

Test critical external integrations separately using supported
sandbox environments.

### 23.3 End-to-End Testing

Test the application through its user interface.

Critical workflow:

    Customer registration
        -> Customer login
        -> Request creation
        -> Admin approval
        -> Operator scheduling
        -> Waste collection
        -> Final fee calculation
        -> Verified payment
        -> Recycling
        -> Request completion

Also test:

- Google authentication.
- Unauthorized access.
- Resource ownership.
- Failed and cancelled payments.
- Responsive layouts.
- Notification delivery.

### 23.4 Quality Gates

Before completing a feature:

- Type checking must pass.
- Linting must pass.
- Relevant automated tests must pass.
- Manual verification must be performed.
- Related documentation must be updated.
- Git changes must be reviewed.

Do not claim tests have passed unless they were actually executed.

---

## 24. Logging and Monitoring

Use structured and meaningful server logs.

Log appropriate information for:

- Application startup.
- Database connection status.
- HTTP request failures.
- Payment verification failures.
- External service failures.
- Unexpected application errors.

Use request identifiers to help correlate failures.

Do not log:

- Passwords.
- API keys.
- Complete authentication tokens.
- Sensitive customer information.
- Raw sensitive payment credentials.

Provide a basic health endpoint for deployment monitoring.

Return an unavailable response when required application
resources are not ready.

Advanced observability infrastructure is not required.

---

## 25. Deployment Architecture

### 25.1 Frontend Deployment

Proposed hosting: Vercel.

Responsibilities:

- Build Next.js application.
- Configure public API URLs.
- Configure authentication forwarding where necessary.
- Configure production environment variables.
- Enable HTTPS.

### 25.2 Backend Deployment

Proposed hosting: Railway or Render.

Responsibilities:

- Build TypeScript source code.
- Start Express server.
- Configure required secrets.
- Connect to MongoDB Atlas.
- Expose health endpoint.
- Expose required REST APIs.
- Expose payment callback endpoints.
- Enable HTTPS.

### 25.3 Database Deployment

Use MongoDB Atlas.

Requirements:

- Secure database credentials.
- Appropriate network access restrictions.
- Separate environment databases.
- Required database indexes.
- Transaction-capable deployment.
- Appropriate backup strategy.

### 25.4 Deployment Communication

    Browser
      |
      v
    Next.js Frontend Hosting
      |
      | HTTPS REST API
      v
    Express Backend Hosting
      |
      +-- MongoDB Atlas
      +-- SSLCommerz
      +-- Google OAuth
      +-- Gemini API
      +-- Cloudinary

Deploy frontend and backend independently.

Maintain backward-compatible API changes where practical.

Test authentication cookies, CORS, OAuth redirects, JWTs,
and payment callbacks on the actual production topology.

A successful deployment build is not proof that external
integrations work correctly.

---

## 26. Development Strategy

Use backend-first vertical slice development.

For each feature:

1. Read the relevant requirements.
2. Review the architectural constraints.
3. Define business rules.
4. Define the required API contract.
5. Implement the required database model.
6. Implement backend validation and service logic.
7. Implement API routes and authorization.
8. Test the backend feature.
9. Implement the frontend feature.
10. Connect the frontend to the actual API.
11. Test the complete user workflow.
12. Review the implementation.
13. Update documentation.
14. Commit verified changes.

Features should be implemented incrementally.

Do not generate the entire application in a single AI task.

Use early technical proof-of-concept tests for authentication,
cross-origin session behavior, JWT verification, and payment
gateway integration.

Do not postpone all integration testing until the end.

---

## 27. AI-Assisted Development Rules

Use AI as a development assistant, not as the sole decision maker.

AI may assist with:

- Architecture analysis.
- Implementation planning.
- Code generation.
- Debugging.
- Refactoring.
- Test creation.
- Code review.
- Documentation.

AI assistants must:

- Read the relevant documentation.
- Follow existing project conventions.
- Work on a clearly defined feature.
- Avoid unrelated changes.
- Avoid unnecessary dependencies.
- Preserve mandatory business rules.
- Avoid inventing API contracts.
- Avoid inventing database fields.
- Never expose secrets.
- Report changed files.
- Report unresolved issues.
- Report actual verification results.

The developer is responsible for reviewing and understanding
generated code before accepting it.

Repository-specific AI instructions will be maintained in AGENTS.md.

---

## 28. Documentation Ownership

The backend repository is the canonical source for:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md

The frontend repository maintains synchronized copies of documents
required for frontend implementation.

The frontend repository is the canonical source for:

- UI_GUIDELINES.md
- Frontend-specific design decisions.
- Frontend-specific implementation notes.

Each repository maintains its own:

- AGENTS.md
- README.md
- PROGRESS.md
- Relevant development and test documentation.

When a shared document changes:

1. Update its canonical source.
2. Review the architectural impact.
3. Update affected API contracts.
4. Synchronize relevant repository copies.
5. Commit the documentation changes.

Do not allow documentation copies to silently diverge.

---

## 29. Architectural Decisions

| ID | Decision | Status |
|---|---|---|
| ARCH-01 | Independent frontend and backend repositories | Accepted |
| ARCH-02 | REST API communication | Selected |
| ARCH-03 | Next.js App Router frontend | Required |
| ARCH-04 | Express.js backend | Required |
| ARCH-05 | MongoDB and Mongoose | Required |
| ARCH-06 | Better Auth authentication | Required |
| ARCH-07 | Better Auth JWT integration and jose | Selected |
| ARCH-08 | Backend-controlled business logic | Selected |
| ARCH-09 | Module-based backend architecture | Proposed |
| ARCH-10 | Feature-based frontend architecture | Proposed |
| ARCH-11 | TypeScript in both applications | Selected |
| ARCH-12 | SSLCommerz payment gateway | Proposed |
| ARCH-13 | Gemini AI integration | Proposed |
| ARCH-14 | Cloudinary image hosting | Proposed |
| ARCH-15 | Backend-first vertical slice development | Selected |
| ARCH-16 | No shared runtime package | Selected |
| ARCH-17 | TanStack Query for server state | Proposed |
| ARCH-18 | Embedded request waste items and recycling data | Proposed |
| ARCH-19 | Separate payment and notification collections | Proposed |
| ARCH-20 | Independent frontend and backend deployment | Selected |
| ARCH-21 | Integer minor units and grams for precision | Proposed |
| ARCH-22 | API versioning using /api/v1 | Proposed |

Detailed decisions and their rationale will be recorded in
DECISIONS.md.

---

## 30. Deferred Decisions

The following decisions will be finalized in later planning steps:

- Complete request state transition rules.
- Exact dashboard metric definitions.
- Exact MongoDB schemas and indexes.
- Authentication user ID representation.
- Operator temporary password lifecycle.
- Session revocation requirements.
- Zero-fee collection behavior.
- Payment retry and reconciliation rules.
- Operator reassignment behavior.
- Exact currency rounding and weight precision.
- Recycling center management fields.
- Image upload limits.
- API request and response contracts.
- UI design system.
- Production hosting domains.
- Exact dependency versions.

Do not introduce undocumented assumptions that conflict with
mandatory assignment requirements.

---

## 31. Official Technical References

- https://nextjs.org/docs
- https://expressjs.com/
- https://mongoosejs.com/docs/
- https://www.mongodb.com/docs/
- https://better-auth.com/docs
- https://better-auth.com/docs/integrations/express
- https://better-auth.com/docs/adapters/mongo
- https://better-auth.com/docs/plugins/jwt
- https://better-auth.com/docs/concepts/cookies
- https://better-auth.com/docs/reference/security
- https://developer.sslcommerz.com/doc/v4/
- https://ai.google.dev/gemini-api/docs
- https://cloudinary.com/documentation
- https://tanstack.com/query/latest
- https://ui.shadcn.com/docs

Verify the installed package versions and corresponding official
documentation before implementation.

---

## 32. Architecture Acceptance Criteria

The architecture is ready for implementation when:

- Both repositories remain independent.
- Frontend and backend responsibilities are clearly separated.
- Backend owns business logic and database access.
- Authentication and authorization boundaries are defined.
- The API communication strategy is documented.
- Database ownership is clearly defined.
- Payment verification responsibility is defined.
- Recycling validation responsibility is defined.
- External service integrations are isolated.
- Environment and secret management are defined.
- Testing and deployment strategies are documented.
- Outstanding business decisions are identified.

This document describes the intended architecture.

It does not claim that any application feature has been
implemented or tested.

Future implementation must follow the requirements baseline
and approved design decisions.

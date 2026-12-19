
# Smart Waste Collection & Recycling Platform

## Development Roadmap and Implementation Plan

- Version: 0.1
- Status: Proposed Development Plan
- Working Brand: EcoCycle
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Development Approach: Incremental and Vertical Slice
- Development Method: AI-Assisted Development
- Frontend: Next.js App Router and TypeScript
- Backend: Express.js and TypeScript
- Database: MongoDB and Mongoose
- Authentication: Better Auth
- Payment Gateway: SSLCommerz
- AI Integration: Gemini
- Image Storage: Cloudinary
- Appearance Modes: Light, Dark, System
- Accent Themes: Teal, Emerald, Blue, Violet, Amber

---

## 1. Purpose

This document defines the complete development roadmap,
implementation sequence, feature dependencies, engineering
standards, testing gates, repository workflow, and
AI-assisted development process.

The objective is to implement the Smart Waste Collection
& Recycling Platform in small, manageable, verifiable
development increments.

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md
- UI_GUIDELINES.md
- TEST_CASES.md
- DECISIONS.md, after approval
- AGENTS.md, after creation
- PROGRESS.md, after creation

Mandatory assignment requirements and explicit user
decisions take precedence over proposed engineering
preferences.

Unresolved conflicts between documents must be reviewed
before implementing the affected feature.

This document defines planned work.

It does not claim that application features, tests,
external integrations, or deployments are complete.

---

## 2. Project Objectives

### 2.1 Primary Objective

Build a complete waste collection and recycling platform
that supports the entire collection lifecycle.

    Customer submits request
        -> Admin approves and assigns operator
        -> Operator schedules pickup
        -> Operator collects waste
        -> Backend calculates final collection fee
        -> Customer completes payment
        -> Backend verifies payment
        -> Operator records recycling
        -> Operator completes request

### 2.2 Application Roles

Support exactly three application roles:

- customer
- operator
- admin

Public visitors are not an additional application role.

### 2.3 Engineering Objectives

- Independent frontend and backend repositories.
- Maintainable feature-based code organization.
- Strong TypeScript typing.
- Explicit API contracts.
- Secure authentication and authorization.
- Reliable payment processing.
- Consistent database records.
- Responsive and accessible interfaces.
- Light, Dark, and System Mode support.
- Multiple accent color themes.
- Automated testing.
- Independent deployment.
- Clear documentation.
- Predictable AI-assisted development.

---

## 3. Repository Strategy

### 3.1 Workspace

    Smart-Waste-Workspace/
    |
    |-- smart-waste-client/
    |   |-- .git/
    |   |-- docs/
    |   |-- AGENTS.md
    |   |-- README.md
    |   |-- package.json
    |   |-- package-lock.json
    |   |-- src/
    |
    |-- smart-waste-server/
        |-- .git/
        |-- docs/
        |-- AGENTS.md
        |-- README.md
        |-- package.json
        |-- package-lock.json
        |-- src/

This represents the intended structure after foundation
setup.

The parent workspace is not an application repository.

### 3.2 Frontend Repository

Repository:

    smart-waste-client

Responsibilities:

- Public website.
- Authentication user interfaces.
- Role-specific dashboards.
- Forms and validation feedback.
- API integration.
- Theme management.
- Charts and data visualization.
- Client-side state management.
- Component testing.
- Browser-based E2E testing.

The frontend must not directly access MongoDB.

### 3.3 Backend Repository

Repository:

    smart-waste-server

Responsibilities:

- Better Auth server integration.
- JWT verification.
- Role authorization.
- Resource ownership.
- MongoDB connection.
- Mongoose business models.
- API endpoints.
- Business logic.
- Payment verification.
- Cloudinary integration.
- Gemini integration.
- Notifications.
- Analytics.
- Security and database testing.

### 3.4 Independence Requirements

Each repository must maintain its own:

- Git history.
- Dependencies.
- Package configuration.
- Environment configuration.
- Test configuration.
- Build commands.
- CI pipeline.
- Deployment configuration.
- README documentation.
- AI agent instructions.

Do not introduce:

- A monorepo.
- npm workspaces across the repositories.
- A shared runtime package.
- Direct imports from the other repository.
- A root-level application package.json.
- A shared Git history.

### 3.5 Communication

Application REST API:

    /api/v1

Better Auth API:

    /api/auth

Development frontend:

    http://localhost:3000

Development backend:

    http://localhost:5000

Use the approved authentication proxy approach where
required by the deployment topology.

The proxy must not relocate authentication ownership
or business logic into the frontend.

---

## 4. Development Methodology

### 4.1 Incremental Development

Implement the application through small development
increments.

Each increment must produce a reviewable result.

Avoid implementing unrelated features in one large change.

### 4.2 Vertical Slice Development

For each eligible feature:

1. Review requirements.
2. Review business rules and permissions.
3. Confirm database and API contracts.
4. Implement backend behavior.
5. Verify backend behavior.
6. Implement frontend integration.
7. Implement the required user interface.
8. Verify the complete feature.
9. Update documentation.
10. Commit the verified changes.

Not every task requires both repositories.

Backend-only and frontend-only tasks are allowed when
the task boundary is explicit.

### 4.3 Risk-First Development

Validate high-risk integrations early.

Priority risk areas:

- Better Auth integration with Express.
- MongoDB adapter compatibility.
- Session-bound JWT issuance.
- Immediate session revocation.
- Cross-origin authentication cookies.
- MongoDB transaction support.
- SSLCommerz sandbox integration.
- Private Cloudinary image delivery.
- Theme initialization under CSP.

A proof of concept does not replace the complete
production implementation.

### 4.4 Contract-First Development

The frontend and backend must follow API_CONTRACTS.md.

Do not invent:

- API endpoints.
- Request fields.
- Response fields.
- Authentication behavior.
- Status values.
- Error formats.

When a contract change is required:

- Document the proposed change.
- Review affected modules.
- Obtain approval for material changes.
- Update both repositories' documentation.
- Implement and test the coordinated change.

### 4.5 Test-Driven Verification

Write relevant tests alongside each implementation task.

Do not postpone all testing until the end of the project.

Use TEST_CASES.md as the master verification specification.

### 4.6 Scope Control

Do not introduce unnecessary infrastructure or
features outside the approved project scope.

Initially avoid:

- Microservices.
- Kubernetes.
- Mandatory Redis infrastructure.
- Event brokers.
- Complex distributed architecture.
- GraphQL.
- WebSocket infrastructure.
- Additional user roles.
- Complex logistics management.
- Unapproved payment or refund systems.

Introduce additional infrastructure only when a
verified requirement justifies it.

---

## 5. Development Priority

### 5.1 P0: Critical

- Authentication.
- Authorization.
- Resource ownership.
- Database integrity.
- Request workflow.
- Pricing calculations.
- Payment verification.
- Payment idempotency.
- Recycling eligibility.
- Request completion.

### 5.2 P1: Required Functional and UI Features

- Public website.
- Waste categories.
- Operator management.
- Service area management.
- Recycling centers.
- Dashboards.
- Advanced search and pagination.
- Analytics.
- Notifications.
- AI chatbot.
- Responsive design.
- Light and Dark modes.
- Approved accent themes.
- Loading, empty, and error states.

### 5.3 P2: Supporting Improvements

- Additional non-essential animations.
- Optional visual enhancements.
- Extra usability improvements.
- Additional documentation automation.

All mandatory assignment requirements remain required,
regardless of implementation priority.

---

## 6. Task Identification

Use stable phase-based task identifiers.

Examples:

    3.1  Backend project initialization
    4.3  Theme system
    5.4  JWT verification
    8.3  Collection request creation
    11.4 Payment verification
    12.3 Request completion

Task identifiers must not be silently reused for
unrelated work.

### 6.1 Task Ownership

Task ownership values:

    SERVER
    CLIENT
    BOTH
    DOCS

SERVER:

Work is limited to the backend repository.

CLIENT:

Work is limited to the frontend repository.

BOTH:

Coordinated work is required in both repositories.

DOCS:

Planning or documentation work only.

### 6.2 Task Status

    NOT_STARTED
    IN_PROGRESS
    IN_REVIEW
    BLOCKED
    COMPLETED

These are development task states.

They are not application workflow statuses.

### 6.3 Task Completion

A task is completed only when its applicable
acceptance criteria and verification steps are satisfied.

Writing code alone does not complete a task.

---

## 7. Master Phase Roadmap

| Phase | Name | Primary Dependency |
|---|---|---|
| 1 | Workspace and Repository Initialization | None |
| 2 | Project Planning and Documentation | Phase 1 |
| 3 | Backend Foundation | Phase 2 |
| 4 | Frontend Foundation and Design System | Phase 2 and API connectivity |
| 5 | Authentication and Authorization | Phases 3 and 4 |
| 6 | Master Data and Image Uploads | Phase 5 |
| 7 | Public Website | Phases 4, 5 and 6 |
| 8 | Customer Collection Requests | Phases 5 and 6 |
| 9 | Admin Request Management | Phase 8 |
| 10 | Operator Scheduling and Collection | Phase 9 |
| 11 | Payment Integration | Phase 10 |
| 12 | Recycling and Completion | Phase 11 |
| 13 | Notifications and AI Assistant | Core workflow and authentication |
| 14 | Dashboards and Advanced Analytics | Core workflow data |
| 15 | System Testing and Quality Assurance | Required features implemented |
| 16 | Independent Deployment | Phase 15 release gates |
| 17 | Final Review and Assignment Submission | Phase 16 |

Some supporting tasks may be implemented earlier
when a dependent feature requires them.

For example, notification persistence must exist before
request creation generates notifications.

The roadmap must not be interpreted as permission to
delay security, validation, or testing.

---

## 8. Phase 1: Workspace and Repository Initialization

Status:

    COMPLETED

Completion is based on the project owner's report.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 1.1 | Create Smart-Waste-Workspace | DOCS |
| 1.2 | Create frontend repository | CLIENT |
| 1.3 | Create backend repository | SERVER |
| 1.4 | Initialize independent Git repositories | BOTH |
| 1.5 | Create initial documentation structure | BOTH |

### Acceptance Criteria

- Both repositories exist independently.
- Each repository has its own Git history.
- No parent application repository is required.
- Documentation directories exist.

No application implementation is implied by completion
of this phase.

---

## 9. Phase 2: Project Planning and Documentation

Status:

    IN_PROGRESS

### Tasks

| ID | Document | Current Status |
|---|---|---|
| 2.1 | REQUIREMENTS.md | COMPLETED |
| 2.2 | ARCHITECTURE.md | COMPLETED |
| 2.3 | BUSINESS_RULES.md | COMPLETED |
| 2.4 | USER_PERMISSIONS.md | COMPLETED |
| 2.5 | DATABASE.md | COMPLETED |
| 2.6 | API_CONTRACTS.md | COMPLETED |
| 2.7 | SECURITY.md | COMPLETED |
| 2.8 | UI_GUIDELINES.md | COMPLETED |
| 2.9 | TEST_CASES.md | COMPLETED |
| 2.10 | DEVELOPMENT_PLAN.md | IN_PROGRESS |
| 2.11 | DECISIONS.md | NOT_STARTED |
| 2.12 | AGENTS.md | NOT_STARTED |
| 2.13 | PROGRESS.md | NOT_STARTED |

### 9.1 Decision Review

Before completing this phase:

- Review proposed engineering decisions.
- Identify conflicts between documents.
- Approve or revise relevant assumptions.
- Synchronize approved changes.
- Identify implementation verification gates.

### 9.2 Agent Instructions

Create repository-specific root-level files:

    smart-waste-client/AGENTS.md
    smart-waste-server/AGENTS.md

The files share common project rules but must include
repository-specific implementation boundaries.

They do not need to be identical.

### 9.3 Progress Tracking

Create PROGRESS.md to record:

- Completed phases.
- Current task.
- Pending tasks.
- Blockers.
- Implementation decisions.
- Test results.
- Relevant commit references.

### Phase Exit Gate

Do not start application foundation implementation until:

- Required planning documents exist.
- Documents have been reviewed.
- Critical conflicting decisions have been addressed.
- Repository boundaries are defined.
- AI agent instructions exist.
- Progress tracking is initialized.
- Required documentation is committed.

Decisions requiring real implementation experiments may
remain open when their verification gate is documented.

---

## 10. Phase 3: Backend Foundation

Status:

    NOT_STARTED

Objective:

Establish a reliable, modular Express and MongoDB
application foundation.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 3.1 | Initialize backend Node.js and TypeScript project | SERVER |
| 3.2 | Configure linting, formatting and scripts | SERVER |
| 3.3 | Establish backend source structure | SERVER |
| 3.4 | Implement environment validation | SERVER |
| 3.5 | Configure MongoDB and Mongoose | SERVER |
| 3.6 | Establish Express application and server bootstrap | SERVER |
| 3.7 | Implement response and error infrastructure | SERVER |
| 3.8 | Configure baseline security middleware | SERVER |
| 3.9 | Implement health endpoint | SERVER |
| 3.10 | Configure backend testing foundation | SERVER |
| 3.11 | Verify database transaction support | SERVER |
| 3.12 | Establish shared backend utilities and constants | SERVER |
| 3.13 | Configure initial backend CI | SERVER |

### 10.1 Project Initialization

Initialize the existing backend repository in place.

Do not create another nested application repository.

Configure:

- Node.js runtime.
- TypeScript.
- package.json.
- package-lock.json.
- Development scripts.
- Build scripts.
- Production start script.
- Strict TypeScript settings.
- Git ignore rules.

Verify installed package compatibility before choosing
the module system and compiler configuration.

### 10.2 Backend Source Structure

Use the approved feature-based architecture.

Proposed structure:

    src/
    |-- app.ts
    |-- server.ts
    |
    |-- app/
        |-- config/
        |-- constants/
        |-- errors/
        |-- middlewares/
        |-- modules/
        |-- integrations/
        |-- routes/
        |-- scripts/
        |-- types/
        |-- utils/

Keep Express application construction separate from
the process that starts listening on a network port.

This supports Supertest-based integration tests.

### 10.3 Environment Configuration

Create:

    .env.example

Use environment validation with Zod or the approved
equivalent.

Separate:

- Development configuration.
- Test configuration.
- Production configuration.

Do not require unused external integration credentials
during early development.

Enable feature-specific configuration validation when
the corresponding feature is introduced.

All required production integrations must be validated
before production release.

### 10.4 Database Foundation

Configure:

- Native MongoDB connectivity for Better Auth later.
- Mongoose connectivity for business models.
- Shared intended logical database.
- Connection lifecycle handling.
- Environment separation.
- Safe startup and shutdown.
- Database transaction test environment.

Better Auth-managed identity collections must not be
replaced by duplicate Mongoose credential models.

### 10.5 Express Infrastructure

Implement:

- Centralized route registration.
- Request correlation IDs.
- Safe structured logging.
- Standard success responses.
- Standard error responses.
- Custom application errors.
- Global error handler.
- Not-found handler.
- Input validation middleware.

Use the response contract in API_CONTRACTS.md.

### 10.6 Baseline Security

Configure:

- Helmet.
- Explicit CORS policy.
- Appropriate body limits.
- Safe request logging.
- Approved trust proxy configuration.
- Initial rate-limit infrastructure.

Preserve the required middleware ordering for future
Better Auth and payment gateway integrations.

### 10.7 Health Endpoint

Implement:

    GET /health

Verify dependency readiness and safe response contents.

Do not expose environment variables or credentials.

### 10.8 Shared Utilities

Implement utilities only when needed.

Initial candidates:

- Response helpers.
- Error helpers.
- Environment configuration.
- Identifier validation.
- Pagination validation.
- Date and time helpers.
- Money and weight validation.
- Application status constants.

Avoid premature generic abstractions.

### 10.9 Testing Foundation

Configure:

- Vitest.
- Supertest.
- Isolated test database.
- Test environment safety guards.
- Test fixtures and cleanup.
- Transaction verification.

### Phase Exit Gate

- Backend starts successfully.
- TypeScript build succeeds.
- MongoDB connection works.
- Health endpoint behaves as documented.
- Standard error handling works.
- Baseline security configuration is verified.
- Test environment cannot accidentally target production.
- Database transactions work.
- Initial lint, type checks and tests pass.
- Backend CI and documentation are committed.

---

## 11. Phase 4: Frontend Foundation and Design System

Status:

    NOT_STARTED

Objective:

Establish the independent Next.js application and
reusable multi-theme design foundation.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 4.1 | Initialize Next.js App Router project | CLIENT |
| 4.2 | Configure Tailwind CSS and ShadCN UI | CLIENT |
| 4.3 | Implement Light, Dark and System Mode | CLIENT |
| 4.4 | Implement five accent color themes | CLIENT |
| 4.5 | Configure typography and design tokens | CLIENT |
| 4.6 | Establish frontend source structure | CLIENT |
| 4.7 | Implement centralized API client | CLIENT |
| 4.8 | Configure TanStack Query | CLIENT |
| 4.9 | Build reusable layout primitives | CLIENT |
| 4.10 | Build reusable UI and feedback components | CLIENT |
| 4.11 | Implement error and loading experiences | CLIENT |
| 4.12 | Verify frontend-backend connectivity | BOTH |
| 4.13 | Configure frontend testing and CI | CLIENT |

### 11.1 Next.js Initialization

Initialize the existing frontend repository in place.

Use:

- App Router.
- TypeScript.
- src directory.
- Tailwind CSS.
- ESLint.
- Import alias.

Preserve:

- Existing documentation.
- AGENTS.md.
- Existing Git history.

If the project scaffolding command cannot initialize
a non-empty directory safely, generate into a temporary
directory and copy only approved application files.

Do not overwrite existing project documentation or
initialize another Git repository.

### 11.2 Theme System

Implement appearance preferences:

    light
    dark
    system

Default:

    system

Implement independent accent preferences:

    teal
    emerald
    blue
    violet
    amber

Default:

    teal

Use:

- next-themes for appearance.
- An independent accent provider.
- Semantic CSS variables.
- Browser-local preference persistence.
- Safe initialization and CSP-compatible configuration.

Implement:

- ModeToggle.
- AccentSelector.
- ThemeProvider.
- AccentProvider.

Theme switching must not trigger a business mutation.

### 11.3 Typography and Branding

Use the approved UI_GUIDELINES.md.

Initial working brand:

    EcoCycle

Proposed fonts:

    Geist Sans
    Geist Mono

Centralize:

- Brand configuration.
- Navigation configuration.
- Theme configuration.
- Design tokens.

Do not duplicate brand names and theme colors across
unrelated components.

### 11.4 Frontend Structure

Proposed structure:

    src/
    |-- app/
    |-- components/
    |   |-- ui/
    |   |-- shared/
    |   |-- layout/
    |   |-- dashboard/
    |   |-- charts/
    |   |-- feedback/
    |
    |-- features/
    |-- providers/
    |-- config/
    |-- hooks/
    |-- lib/
    |-- types/

Preserve the approved route structure.

### 11.5 API Infrastructure

Implement:

    src/lib/api-client.ts

Responsibilities:

- API base URL configuration.
- JSON requests.
- Multipart requests.
- Standard response parsing.
- Error normalization.
- Request cancellation.
- Safe timeout handling.
- Future bearer JWT attachment.

Complete authentication-specific token handling in Phase 5.

### 11.6 Server State

Configure TanStack Query.

Use:

- Central query provider.
- Consistent query keys.
- Documented mutation behavior.
- Scoped cache invalidation.
- Private query cache isolation.

### 11.7 Shared Components

Implement a practical initial set:

- PageHeader.
- SectionHeading.
- Logo.
- Button variants.
- Form controls.
- DashboardShell.
- DashboardSidebar.
- DashboardHeader.
- StatCard.
- StatusBadge.
- ConfirmDialog.
- EmptyState.
- ErrorState.
- LoadingSkeleton.

Extend reusable components when actual features require
additional functionality.

Do not create unnecessary empty abstraction layers.

### 11.8 Error Experiences

Implement:

- Custom not-found experience.
- Global and route-level error handling.
- Unauthorized experience.
- Access Denied experience.
- Appropriate loading layouts.

### 11.9 Theme and Connectivity Verification

Verify:

- All ten visual theme combinations.
- System preference changes.
- Theme persistence.
- Responsive layout primitives.
- Accessible controls.
- Frontend request to backend health endpoint.

### Phase Exit Gate

- Frontend runs independently.
- Frontend build succeeds.
- Tailwind and ShadCN UI work.
- Light, Dark and System Modes work.
- All five accent themes work.
- Semantic status colors remain independent.
- Shared layout primitives are responsive.
- Backend connectivity works.
- Initial frontend tests pass.
- Frontend CI and documentation are committed.

---

## 12. Phase 5: Authentication and Authorization

Status:

    NOT_STARTED

Objective:

Establish the complete secure identity system before
implementing private business functionality.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 5.1 | Integrate Better Auth with Express and MongoDB | SERVER |
| 5.2 | Configure user fields and public registration | SERVER |
| 5.3 | Implement email/password and Google authentication | BOTH |
| 5.4 | Configure JWT issuance and verification | SERVER |
| 5.5 | Verify session-bound JWT revocation | SERVER |
| 5.6 | Implement role and account restriction middleware | SERVER |
| 5.7 | Implement secure initial Admin setup | SERVER |
| 5.8 | Implement frontend authentication client | CLIENT |
| 5.9 | Build Login and Register pages | CLIENT |
| 5.10 | Implement protected dashboard layouts | CLIENT |
| 5.11 | Implement shared profile APIs and pages | BOTH |
| 5.12 | Implement temporary password restriction workflow | BOTH |
| 5.13 | Verify cross-origin authentication topology | BOTH |
| 5.14 | Complete authentication and security regression tests | BOTH |
| 5.15 | Perform early SSLCommerz sandbox feasibility experiment | SERVER |

### 12.1 Better Auth Foundation

Configure:

- Better Auth server.
- MongoDB adapter.
- Native authentication handler.
- Email/password authentication.
- Google OAuth.
- JWT plugin.
- Approved additional user fields.
- Native endpoint restrictions.

Public signup must create customer accounts only.

### 12.2 JWT and Session Verification

Implement the approved security design:

- EdDSA signing configuration.
- Short-lived application JWTs.
- Expected issuer and audience.
- Trusted JWKS resolver.
- Canonical subject.
- Originating session identifier.
- Live session validation.
- Current role and account checks.

Verify actual Better Auth compatibility before
implementing all dependent private APIs.

If the installed version cannot support the selected
session-binding design, record the blocker and obtain
approval for a secure alternative.

Do not remove session revocation requirements silently.

### 12.3 Authorization Middleware

Implement:

    verifyJWT
    requireRole
    applicable account restriction middleware

Establish the trusted authentication context.

Resource ownership must also be enforced inside
relevant feature services and database queries.

### 12.4 Admin Setup

Implement an authorized backend initialization script.

Requirements:

- No public Admin registration.
- Supported Better Auth account creation.
- Safe role assignment.
- Idempotent execution.
- No plaintext credential logging.

### 12.5 Frontend Authentication

Implement:

    src/lib/auth-client.ts

Support:

- Customer registration.
- Email/password login.
- Google login.
- Session retrieval.
- JWT retrieval.
- In-memory JWT storage.
- Logout.
- Safe token renewal.

### 12.6 Dashboard Authorization

Required destinations:

    /dashboard
    /operator/dashboard
    /admin/dashboard

Implement role-specific protected layouts.

Dashboard pages may initially contain genuine
foundation placeholders until their data features
are implemented.

Do not display invented production statistics.

### 12.7 Profile and Account Restrictions

Implement:

    GET /api/v1/profile
    PATCH /api/v1/profile

Support:

- View own profile.
- Update permitted fields.
- Google profile completion.
- Temporary operator password restrictions.
- Controlled password change.

Image-based profile editing becomes fully available
when Phase 6 upload functionality is ready.

### 12.8 Early Payment Feasibility Experiment

Use test-only SSLCommerz sandbox credentials.

Verify:

- Session creation.
- Callback URL requirements.
- Provider validation.
- Supported amount constraints.
- Transaction lookup behavior.
- Failure and cancellation semantics.

Use isolated synthetic test data.

Do not expose a production payment shortcut or
mark real collection requests paid.

This experiment reduces uncertainty for Phase 11.

### Phase Exit Gate

- Customer registration works.
- Email/password authentication works.
- Google OAuth is verified.
- Public privileged registration is prevented.
- Admin setup works securely.
- JWT verification works.
- Logout revokes subsequent old-token access.
- Role restrictions work.
- Account restrictions work.
- Profile completion behavior works.
- Cross-origin authentication works.
- Sensitive native authentication endpoints are restricted.
- Critical authentication tests pass.
- Payment feasibility findings are documented.

---

## 13. Phase 6: Master Data and Image Uploads

Status:

    NOT_STARTED

Objective:

Implement the administrative master data required by
the collection workflow.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 6.1 | Implement Cloudinary integration and upload assets | SERVER |
| 6.2 | Implement upload validation and access controls | SERVER |
| 6.3 | Build reusable image uploader | CLIENT |
| 6.4 | Implement waste category model and APIs | SERVER |
| 6.5 | Build Admin category management UI | CLIENT |
| 6.6 | Implement service area model and APIs | SERVER |
| 6.7 | Build Admin service area management UI | CLIENT |
| 6.8 | Implement operator management and lifecycle guard | SERVER |
| 6.9 | Build Admin operator management UI | CLIENT |
| 6.10 | Implement recycling center model and APIs | SERVER |
| 6.11 | Build recycling center management UI | CLIENT |
| 6.12 | Complete profile image support | BOTH |
| 6.13 | Implement reference protection and master data tests | BOTH |
| 6.14 | Create safe development seed data | SERVER |

### 13.1 Image Upload Module

Implement:

    POST /api/v1/uploads/images
    DELETE /api/v1/uploads/images/:id

Support approved purposes:

    CATEGORY_IMAGE
    PROFILE_IMAGE
    WASTE_IMAGE
    COLLECTION_PROOF

Validate:

- Authorization.
- Upload purpose.
- Ownership.
- Actual image content.
- File size.
- Image dimensions.
- Reference eligibility.

Verify actual private image delivery before enabling
private waste or collection proof attachments.

### 13.2 Waste Category Module

Implement the approved:

- Mongoose model.
- Validation schemas.
- Services.
- Controllers.
- Public routes.
- Admin routes.
- DTO projections.
- Unique indexes.
- Price version behavior.
- Historical reference protection.

Frontend route:

    /admin/categories

Support create, read, update, activation, deactivation,
and eligible deletion.

### 13.3 Service Area Module

Implement service area management.

Frontend route:

    /admin/areas

Public customers may retrieve active areas.

Existing requests must preserve historical area data.

### 13.4 Operator Management Module

Implement:

- Admin-only operator creation.
- Better Auth account integration.
- Temporary password policy.
- Operator listing.
- Operator details.
- Permitted updates.
- Activation and deactivation.
- Lifecycle coordination.
- Eligible deletion.

Frontend route:

    /admin/operators

Assigned request statistics and related request views
are completed as workflow and analytics modules become
available.

Do not substitute invented statistics.

### 13.5 Recycling Center Module

Implement simple center master data.

Frontend route:

    /admin/recycling-centers

Operators may retrieve active centers.

Preserve historical center references.

### 13.6 Reference Coordination

Implement the approved reference guards and supporting
database indexes before dependent business operations.

Verify:

- Referenced categories cannot be deleted.
- Referenced service areas cannot be deleted.
- Referenced operators remain historically preserved.
- Referenced recycling centers cannot be deleted.
- Protected images cannot be removed incorrectly.

Complete cross-feature race tests when collection and
recycling persistence becomes available.

### 13.7 Development Seed Data

Create synthetic categories, areas, and recycling centers.

Use safe development-only seed scripts.

Seed operations must be idempotent where appropriate.

Do not automatically seed production data.

### Phase Exit Gate

- Image upload works.
- Required image validation works.
- Private image delivery strategy is verified.
- Category management works.
- Service area management works.
- Operator management works.
- Recycling center management works.
- Role restrictions work.
- Required indexes exist.
- Reference protection infrastructure works.
- Master data tests pass.
- Relevant frontend pages are responsive and theme-aware.

---

## 14. Phase 7: Public Website

Status:

    NOT_STARTED

Objective:

Implement a professional and responsive public website
using actual backend data.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 7.1 | Implement public layout and Navbar | CLIENT |
| 7.2 | Implement Footer | CLIENT |
| 7.3 | Implement homepage hero and calls to action | CLIENT |
| 7.4 | Implement dynamic waste category section | BOTH |
| 7.5 | Implement Why Choose Us and How It Works | CLIENT |
| 7.6 | Implement Recycling Awareness section | CLIENT |
| 7.7 | Implement Environmental Impact and FAQ | BOTH |
| 7.8 | Implement About Us page | CLIENT |
| 7.9 | Implement Services page | CLIENT |
| 7.10 | Implement Waste Categories page and details | CLIENT |
| 7.11 | Implement Privacy and Terms pages | CLIENT |
| 7.12 | Verify responsive public website and theme support | CLIENT |

### 14.1 Public Navigation

Implement:

- Home.
- About Us.
- Services.
- Categories.
- Login.
- Register.
- Dashboard.
- Profile dropdown.
- Logout.
- Appearance controls.

Display authentication actions based on actual
authentication state.

### 14.2 Homepage

Implement the approved seven principal sections:

1. Hero.
2. Dynamic Waste Categories.
3. Why Choose Us.
4. How It Works.
5. Recycling Awareness.
6. Environmental Impact.
7. FAQ.

### 14.3 Dynamic Data

Use:

    GET /api/v1/categories

Display only active categories.

The Services page and Waste Categories page use the
same authoritative category source.

### 14.4 Environmental Statistics

Create the UI component for the Environmental Impact
section.

If the required workflow models and analytics endpoint
are not implemented yet, display an appropriate
unavailable state or defer the data-dependent section.

Complete real aggregate integration in Phase 14.

Do not fabricate environmental statistics.

### 14.5 Public Content

Use approved brand information and licensed or
original images.

Do not invent company contact details or social accounts.

Actual privacy and terms content must be reviewed
before final submission or public deployment.

### Phase Exit Gate

- Required public pages are accessible without login.
- Navbar and Footer work.
- Dynamic category integration works.
- Role-aware calls to action work.
- Public pages are responsive.
- All theme combinations remain usable.
- Required static content is implemented.
- Deferred analytics integration is explicitly tracked.

Final public website acceptance requires completion of
any deferred data integration in Phase 14.

---

## 15. Phase 8: Customer Collection Requests

Status:

    NOT_STARTED

Objective:

Allow authenticated customers to create and manage
their own collection requests.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 8.1 | Implement collection request model and indexes | SERVER |
| 8.2 | Implement request number and fee calculation utilities | SERVER |
| 8.3 | Implement authoritative quote API | SERVER |
| 8.4 | Implement request creation and idempotency | SERVER |
| 8.5 | Establish notification persistence and event creation | SERVER |
| 8.6 | Implement five-step customer request form | CLIENT |
| 8.7 | Implement customer request listing API | SERVER |
| 8.8 | Build My Requests page | CLIENT |
| 8.9 | Implement request details and capabilities | BOTH |
| 8.10 | Implement customer cancellation | BOTH |
| 8.11 | Verify snapshots, ownership and request creation races | BOTH |

### 15.1 Collection Request Model

Implement the approved embedded waste item structure.

Persist:

- Unique request number.
- Canonical customer reference.
- Customer snapshot.
- Category references and snapshots.
- Saved unit prices.
- Price versions.
- Estimated quantities.
- Pickup information.
- Service area snapshot.
- Request status.
- Payment status.
- Status history.
- Resource version.

Future collection, payment, and recycling fields must
follow DATABASE.md.

Unknown actual quantities and finalized fees remain null.

### 15.2 Fee Calculation

Use authoritative integer units:

    Money: poisha
    Weight: grams

Implement decimal-safe arithmetic and approved
rounding behavior.

Unit tests must verify exact monetary outcomes.

### 15.3 Quote and Submission

Implement:

    POST /api/v1/customer/requests/quote
    POST /api/v1/customer/requests

Validate:

- Active categories.
- Active service area.
- Complete customer profile.
- Positive estimated weights.
- No duplicate categories.
- Valid pickup date and time.
- Authorized upload assets.
- Current price versions.
- Submission idempotency.

Initial states:

    requestStatus = REQUESTED
    paymentStatus = UNPAID

### 15.4 Notification Foundation

Implement the notification model and trusted
business-event notification service.

Create required notifications when the business event
is persisted.

Notification retrieval UI may be completed in Phase 13.

Do not defer required notification generation until
after all workflow operations have been implemented.

### 15.5 Customer Request Form

Frontend route:

    /dashboard/request-pickup

Implement five steps:

1. Select categories.
2. Enter waste quantities and optional information.
3. Enter pickup information.
4. Review authoritative quote.
5. Submit and receive confirmation.

Preserve entered data when navigating backward.

Handle price changes through explicit reconfirmation.

### 15.6 Request List and Details

Frontend routes:

    /dashboard/requests
    /dashboard/requests/[id]

Implement:

- Owner-scoped search.
- Filtering.
- Sorting.
- Pagination.
- Request details.
- Status timeline.
- Action capabilities.

### 15.7 Cancellation

Implement the customer cancellation operation.

Allow cancellation only when:

- Caller owns the request.
- Status is REQUESTED, APPROVED, or SCHEDULED.
- Collection has not started.

Retain the cancelled request in history.

### Phase Exit Gate

- Customer can create valid multi-category requests.
- Backend quote calculations are correct.
- Historical snapshots are correct.
- Price change conflicts are handled.
- Duplicate submissions are prevented.
- Unique request numbers are verified.
- Customer ownership is enforced.
- Required notification events are generated.
- Cancellation rules are implemented.
- Customer request UI works across supported themes.
- Relevant request tests pass.

---

## 16. Phase 9: Admin Request Management

Status:

    NOT_STARTED

Objective:

Allow authorized Admin users to review collection
requests and manage operator assignments.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 9.1 | Implement Admin request list and detail APIs | SERVER |
| 9.2 | Implement advanced Admin search and filtering | SERVER |
| 9.3 | Implement approval and operator assignment | SERVER |
| 9.4 | Implement rejection with required reason | SERVER |
| 9.5 | Implement eligible operator reassignment | SERVER |
| 9.6 | Implement eligible administrative cancellation | SERVER |
| 9.7 | Build Admin collection request list | CLIENT |
| 9.8 | Build Admin request details and action dialogs | CLIENT |
| 9.9 | Integrate operator assigned request views | BOTH |
| 9.10 | Verify assignment and lifecycle concurrency | BOTH |

### 16.1 Administrative Request Queries

Implement:

    GET /api/v1/admin/requests
    GET /api/v1/admin/requests/:id

Support approved:

- Request number search.
- Customer name search.
- Request status filter.
- Payment status filter.
- Category filter.
- Service area filter.
- Operator filter.
- Date filters.
- Sorting.
- Pagination.

### 16.2 Approval

Implement:

    PATCH /api/v1/admin/requests/:id/approve

Verify:

- REQUESTED status.
- Active eligible operator.
- Operator lifecycle guard.
- No existing conflicting workflow state.

Persist:

- Assignment.
- Approval information.
- APPROVED status.
- History.
- Required notifications.

### 16.3 Rejection and Cancellation

Use dedicated action endpoints.

Require approved reasons and eligible states.

Do not permanently delete collection records.

### 16.4 Reassignment

Allow eligible reassignment before collection starts.

Preserve historical assignment information.

For an already scheduled request, require the
replacement operator to confirm the schedule.

Remove the previous operator's current resource access.

Complete schedule-specific verification when the
operator scheduling module is implemented.

### 16.5 Administrative UI

Frontend route:

    /admin/requests

Implement:

- Responsive request table.
- Filter toolbar.
- Pagination.
- Request details.
- Active operator selection.
- Approval dialog.
- Rejection dialog.
- Reassignment dialog.
- Cancellation confirmation.

Use server-calculated action capabilities.

### Phase Exit Gate

- Admin can review all authorized requests.
- Active operators can be assigned.
- Inactive operators cannot be assigned.
- Rejection requires a reason.
- Eligible reassignment works.
- Previous operator access is removed.
- Approval notifications are generated.
- Assignment and lifecycle race tests pass.
- Admin request management UI is operational.

---

## 17. Phase 10: Operator Scheduling and Collection

Status:

    NOT_STARTED

Objective:

Allow assigned operators to schedule and record
physical waste collection.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 10.1 | Implement operator-scoped request APIs | SERVER |
| 10.2 | Implement schedule confirmation and rescheduling | SERVER |
| 10.3 | Implement collection start operation | SERVER |
| 10.4 | Implement actual collection recording | SERVER |
| 10.5 | Implement backend final fee calculation | SERVER |
| 10.6 | Build operator assigned requests page | CLIENT |
| 10.7 | Build scheduling interface | CLIENT |
| 10.8 | Build actual collection form | CLIENT |
| 10.9 | Integrate private collection proof uploads | BOTH |
| 10.10 | Update customer and Admin collection details | CLIENT |
| 10.11 | Verify collection transitions and concurrency | BOTH |

### 17.1 Operator Access

Implement:

    GET /api/v1/operator/requests
    GET /api/v1/operator/requests/:id

Apply current assignment ownership before filtering,
pagination, and counting.

### 17.2 Scheduling

Implement:

    PATCH /api/v1/operator/requests/:id/schedule

Persist confirmed pickup date and time separately from
the customer's preferred schedule.

Result:

    SCHEDULED

### 17.3 Collection Start

Implement:

    PATCH /api/v1/operator/requests/:id/start-collection

Set collectionStartedAt using server time.

Keep the SCHEDULED request status.

After collection starts, prohibit normal:

- Cancellation.
- Rejection.
- Reassignment.
- Rescheduling.

### 17.4 Actual Collection

Implement:

    PATCH /api/v1/operator/requests/:id/collect

Require every selected waste item exactly once.

Persist:

- Actual collected weight for each category.
- Collection date.
- Optional collection proof.
- Optional collection notes.
- Logical COLLECTED event.

### 17.5 Final Fee

Calculate the final collection fee using actual
collected quantities and saved historical unit prices.

The operator cannot manually change the final fee.

Normal resulting states:

    requestStatus = AWAITING_PAYMENT
    paymentStatus = UNPAID

Preserve the COLLECTED and fee calculation history.

Resolve unsupported-fee and zero-fee behavior before
finalizing payment eligibility.

### 17.6 Operator UI

Frontend routes:

    /operator/requests
    /operator/requests/[id]

Implement:

- Assigned request list.
- Advanced filters.
- Request details.
- Schedule confirmation.
- Start Collection action.
- Actual weight inputs.
- Read-only saved prices.
- Optional proof upload.
- Collection submission.

### Phase Exit Gate

- Operators can access assigned requests only.
- Scheduling works.
- Collection start rules work.
- Actual weight validation works.
- Final fee calculation is correct.
- Historical unit prices remain immutable.
- Customer sees the authoritative final fee.
- Required collection notifications are generated.
- Concurrent cancellation and collection start are safe.
- Relevant workflow tests pass.

---

## 18. Phase 11: Payment Integration

Status:

    NOT_STARTED

Objective:

Implement secure customer payments with verified
SSLCommerz settlement.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 11.1 | Finalize payment design and unresolved fee policies | DOCS |
| 11.2 | Implement payment model, indexes and reservation | SERVER |
| 11.3 | Implement payment initiation and idempotency | SERVER |
| 11.4 | Integrate SSLCommerz gateway verification | SERVER |
| 11.5 | Implement success, failure and cancellation callbacks | SERVER |
| 11.6 | Implement IPN and transactional settlement | SERVER |
| 11.7 | Implement reconciliation and safe retry handling | SERVER |
| 11.8 | Implement payment history and status APIs | SERVER |
| 11.9 | Build Pay Now and payment history UI | CLIENT |
| 11.10 | Build payment result pages | CLIENT |
| 11.11 | Implement Admin payment monitoring | BOTH |
| 11.12 | Verify concurrency, duplicate callbacks and rollback | SERVER |
| 11.13 | Perform real SSLCommerz sandbox E2E verification | BOTH |

### 18.1 Payment Design Review

Before implementation, resolve:

- Durable payment initiation key storage.
- Replay behavior for reused payment sessions.
- Payment reservation lifecycle.
- Supported gateway amount limits.
- Zero-fee policy.
- Unsupported-fee policy.
- Provider transaction identity mapping.
- Pending reconciliation behavior.
- Unexpected external charge handling.

Record approved decisions and update affected
database and API documentation.

### 18.2 Payment Model

Implement the approved payment attempt model.

Support:

- Merchant transaction identity.
- Gateway transaction identity.
- Expected amount.
- Currency.
- Initiation idempotency.
- Provider verification information.
- Payment status.
- Failure metadata.
- Reconciliation information.
- Canonical successful payment reference.

Implement actual database uniqueness constraints.

### 18.3 Payment Initiation

Implement:

    POST /api/v1/payments/initiate

Verify:

- Customer ownership.
- AWAITING_PAYMENT request status.
- Authoritative final fee.
- Supported amount.
- No canonical successful payment.
- No unresolved competing payable session.

Reserve the attempt before contacting the gateway.

Do not hold a database transaction open while waiting
for the external provider.

### 18.4 Gateway Verification

Implement dedicated provider integration services.

Validate:

- Merchant transaction identifier.
- Expected gross amount.
- Currency.
- Gateway transaction identity.
- Verified successful result.
- Merchant and environment context.
- Applicable risk conditions.

Never trust frontend success pages or unverified
callback values.

### 18.5 Callback and IPN Handling

Implement:

    POST /api/v1/payments/callback/success
    POST /api/v1/payments/callback/fail
    POST /api/v1/payments/callback/cancel
    POST /api/v1/payments/ipn

Use provider-compatible parsing and acknowledgements.

No customer JWT is required for legitimate provider
callback verification.

### 18.6 Atomic Settlement

Within an approved database transaction:

- Persist accepted payment settlement.
- Update collection request payment status.
- Update collection request workflow status.
- Save successful payment reference.
- Save required history.
- Save required notification records.

Successful result:

    requestStatus = PAID
    paymentStatus = PAID

Prevent duplicate canonical successful payments.

### 18.7 Reconciliation

Implement a safe mechanism to resolve uncertain
payment attempts.

Use approved provider verification or lookup services.

Support authorized administrative reconciliation
without allowing manual success decisions.

Ensure unresolved attempts cannot produce competing
payable sessions.

### 18.8 Frontend Payment UI

Implement:

    /dashboard/payments
    /payment/success
    /payment/failed
    /payment/cancelled
    /payment/pending

Support:

- Pay Now.
- Eligible Retry Payment.
- Eligible Resume Payment.
- Payment history.
- Payment details.
- Verified payment result.
- Bounded pending-status polling.

### 18.9 Payment Testing

Verify:

- Successful settlement.
- Confirmed failure.
- Confirmed cancellation.
- Amount mismatch.
- Currency mismatch.
- Duplicate callbacks.
- Concurrent IPN and success callback.
- Concurrent initiation.
- Database settlement failure.
- Uncertain provider outcome.
- Safe retry.
- Unexpected late settlement.

Use both deterministic automated tests and actual
SSLCommerz sandbox verification.

### Phase Exit Gate

- Payment initiation is authorized and idempotent.
- Competing payable sessions are prevented.
- Provider validation is verified.
- Payment amount and currency are verified.
- Atomic settlement works.
- Duplicate successful settlement is prevented.
- Failed payments do not unlock recycling.
- Cancelled payment attempts do not cancel requests.
- Pending and reconciliation flows work.
- Payment history is accurate.
- Actual sandbox integration has been verified.
- All required payment security tests pass.

Do not proceed with normal recycling acceptance until
verified successful payment behavior is established.

---

## 19. Phase 12: Recycling and Request Completion

Status:

    NOT_STARTED

Objective:

Record validated waste processing and complete the
collection lifecycle.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 12.1 | Implement recycling eligibility queries | SERVER |
| 12.2 | Implement per-category processing records | SERVER |
| 12.3 | Implement request completion operation | SERVER |
| 12.4 | Build operator recycling list | CLIENT |
| 12.5 | Build category processing forms | CLIENT |
| 12.6 | Build processing progress and completion UI | CLIENT |
| 12.7 | Expose recycling summaries to Customer and Admin | BOTH |
| 12.8 | Verify processing integrity and concurrency | BOTH |

### 19.1 Recycling Eligibility

Require:

- Current operator assignment.
- Active eligible operator.
- PAID request status.
- PAID payment status.
- Canonical verified successful payment.

### 19.2 Processing Records

For each waste item, record:

- Actual collected weight.
- Recyclable weight.
- Non-recyclable weight.
- Optional recycling center.
- Processing notes.
- Processing status.
- Processing timestamp.

Validate:

    recyclableWeightGrams
      + nonRecyclableWeightGrams
      = actualWeightGrams

Use only approved processing statuses:

    PENDING
    PROCESSED

### 19.3 Processing Corrections

Allow only approved corrections before completion.

Preserve historical processing events.

Prevent lost updates and invalid concurrent completion.

### 19.4 Completion

Implement the dedicated completion operation.

Require:

- Verified payment.
- Every waste item PROCESSED.
- Valid recycling quantity equality.
- Current operator ownership.

Result:

    requestStatus = COMPLETED
    paymentStatus = PAID

Create completion history and notification.

### 19.5 Frontend

Implement:

    /operator/recycling

Include:

- Assigned paid request list.
- Per-category processing forms.
- Live quantity validation.
- Active center selection.
- Processing progress.
- Completion confirmation.

Show completed recycling information in Customer and
Admin request details.

### Phase Exit Gate

- Unpaid requests cannot be processed.
- Operator ownership is enforced.
- Recycling quantities are validated.
- Center references are protected.
- Incomplete processing prevents completion.
- Valid fully processed requests can be completed.
- Completion notifications are generated.
- Customer and Admin can view authorized summaries.
- Recycling and completion tests pass.
- Complete collection lifecycle is verified.

---

## 20. Phase 13: Notifications and AI Assistant

Status:

    NOT_STARTED

Objective:

Complete in-app communication and the required
AI-powered waste management assistant.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 13.1 | Review notification event coverage across workflow | SERVER |
| 13.2 | Implement notification retrieval APIs | SERVER |
| 13.3 | Implement unread count and read operations | SERVER |
| 13.4 | Build notification menu and responsive panel | CLIENT |
| 13.5 | Implement notification refetch behavior | CLIENT |
| 13.6 | Integrate Gemini backend adapter | SERVER |
| 13.7 | Implement validated AI chat API | SERVER |
| 13.8 | Implement system instructions and category context | SERVER |
| 13.9 | Implement AI rate limits and error handling | SERVER |
| 13.10 | Build customer chatbot interface | CLIENT |
| 13.11 | Verify notifications and AI integration | BOTH |

### 20.1 Notification Module

Complete the notification foundation introduced
during Phase 8.

Implement:

    GET /api/v1/notifications
    GET /api/v1/notifications/unread-count
    PATCH /api/v1/notifications/:id/read
    PATCH /api/v1/notifications/read-all

Notifications must belong to the correct recipient.

Verify events covering:

- New request.
- Approval.
- Rejection.
- Assignment.
- Scheduling.
- Collection.
- Payment.
- Completion.
- Other approved workflow events.

Do not generate duplicate notifications during
idempotent workflow retries.

### 20.2 Notification UI

Provide:

- Notification bell.
- Unread count.
- Notification dropdown or drawer.
- Read and unread indicators.
- Mark individual notification as read.
- Mark all as read.
- Authorized related resource navigation.

Use normal API refetching.

WebSockets are not required.

### 20.3 Gemini Integration

Implement the AI provider adapter exclusively
on the backend.

Use an environment-configured supported Gemini model.

Do not hardcode API keys.

### 20.4 AI Chat API

Implement:

    POST /api/v1/ai/chat

Initial access:

    Authenticated eligible customer

Support:

- Validated conversation messages.
- Server-controlled instructions.
- Active category context.
- Multiple conversation messages.
- Approved request limits.
- Provider timeouts.
- Error handling.

Do not supply unnecessary private business records
to the AI provider.

The assistant must not perform privileged operations.

### 20.5 Chatbot UI

Implement Eco Assistant or the approved chatbot name.

Support:

- Chat launcher.
- Responsive chat panel.
- User messages.
- Assistant messages.
- Suggested prompts.
- Loading state.
- Error state.
- Safe text rendering.

Persistent conversation storage is not required.

### Phase Exit Gate

- Required business notifications are generated.
- Notification ownership is enforced.
- Unread counts are accurate.
- Notification UI is operational.
- AI endpoint uses backend-only credentials.
- Chatbot supports the required waste-related questions.
- Active category context is grounded in actual data.
- AI cannot directly mutate business records.
- Rate limits and error handling work.
- Deterministic tests and limited live AI verification
  are completed.

---

## 21. Phase 14: Dashboards and Advanced Analytics

Status:

    NOT_STARTED

Objective:

Complete all dashboard metrics and required advanced
MongoDB aggregation challenges.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 14.1 | Implement Customer dashboard aggregation | SERVER |
| 14.2 | Implement Operator dashboard aggregation | SERVER |
| 14.3 | Implement Admin dashboard aggregation | SERVER |
| 14.4 | Implement seven advanced analytics metrics | SERVER |
| 14.5 | Implement approved public environmental statistics | SERVER |
| 14.6 | Build Customer dashboard overview | CLIENT |
| 14.7 | Build Operator dashboard overview | CLIENT |
| 14.8 | Build Admin dashboard overview | CLIENT |
| 14.9 | Implement responsive theme-aware charts | CLIENT |
| 14.10 | Complete operator management statistics | BOTH |
| 14.11 | Complete Environmental Impact homepage integration | CLIENT |
| 14.12 | Verify aggregation accuracy and performance | BOTH |

### 21.1 Customer Dashboard

Implement:

    GET /api/v1/customer/dashboard

Required summary values:

- Total Requests.
- Pending Requests.
- Scheduled Pickups.
- Completed Collections.
- Total Waste Collected.
- Total Amount Paid.

Include recent requests and status distribution.

Scope all data to the authenticated customer.

### 21.2 Operator Dashboard

Implement:

    GET /api/v1/operator/dashboard

Required metrics:

- Total Assigned Requests.
- New Assigned Requests.
- Scheduled Pickups.
- Collected Requests.
- Completed Requests.
- Total Collected Weight.

Include approved category, status, and monthly
collection charts.

Use current assignment ownership.

### 21.3 Admin Dashboard

Implement:

    GET /api/v1/admin/dashboard

Required summary values:

- Total Customers.
- Total Operators.
- Total Requests.
- Pending Requests.
- Scheduled Pickups.
- Completed Requests.
- Total Waste Collected.
- Total Recycled Waste.
- Total Revenue.

Required charts:

- Monthly requests.
- Monthly revenue.
- Waste category distribution.
- Recyclable versus non-recyclable waste.
- Request status distribution.

### 21.4 Advanced Aggregation Challenges

Implement:

    GET /api/v1/admin/analytics

Cover all seven required metrics:

1. Total collected waste by category.
2. Recyclable versus non-recyclable waste.
3. Monthly waste collection.
4. Monthly revenue.
5. Area-wise collection statistics.
6. Recycling center performance.
7. Request status distribution.

Use real MongoDB aggregation pipelines.

Do not calculate platform-wide analytics by retrieving
all records into the frontend.

### 21.5 Reporting Accuracy

Use:

- Actual collected weight.
- Valid processed recycling quantities.
- Canonical verified successful payments.
- Stable category and area identifiers.
- Asia/Dhaka reporting boundaries.
- Approved all-time summary definitions.

Prevent duplicate totals caused by array unwinding.

Do not treat unprocessed waste as non-recyclable.

Do not overstate processed recyclable quantities as
independently verified physical recycling output.

### 21.6 Frontend Charts

Use Recharts.

Requirements:

- Responsive chart containers.
- Light and Dark Mode support.
- Accent-compatible single-series charts.
- Distinct categorical colors.
- Readable labels and tooltips.
- Appropriate units.
- Loading and empty states.
- Accessible summaries.

### 21.7 Analytics Verification

Use deterministic fixtures from TEST_CASES.md.

Verify exact expected results.

Review database indexes and query execution behavior.

### Phase Exit Gate

- All three dashboard overview pages work.
- Required summary values are present.
- Required charts are present.
- All seven advanced analytics metrics are verified.
- Customer and Operator ownership restrictions work.
- Failed payments do not contribute to revenue.
- Estimated quantities do not inflate actual totals.
- Public environmental statistics use actual data.
- Charts support all approved visual themes.
- Aggregation tests pass.

---

## 22. Phase 15: System Testing and Quality Assurance

Status:

    NOT_STARTED

Objective:

Verify the complete application against the approved
functional, security, database, and UI specifications.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 15.1 | Complete requirements traceability review | BOTH |
| 15.2 | Execute backend unit and integration suites | SERVER |
| 15.3 | Execute security and concurrency suites | SERVER |
| 15.4 | Execute frontend unit and component suites | CLIENT |
| 15.5 | Execute full cross-role E2E workflow | BOTH |
| 15.6 | Verify failure and alternative workflows | BOTH |
| 15.7 | Verify actual external service integrations | BOTH |
| 15.8 | Execute theme and responsive testing | CLIENT |
| 15.9 | Execute accessibility checks and manual review | CLIENT |
| 15.10 | Review application performance | BOTH |
| 15.11 | Fix defects and run regression tests | BOTH |
| 15.12 | Complete security release checklist | BOTH |
| 15.13 | Verify compatible client and server builds | BOTH |
| 15.14 | Record test evidence and release decision | DOCS |

### 22.1 Mandatory Workflow Verification

Verify:

- Successful complete collection.
- Rejected request.
- Eligible customer cancellation.
- Cancellation denied after collection starts.
- Operator reassignment.
- Failed payment and safe retry.
- Pending payment recovery.
- Unauthorized access.
- Google profile completion.
- Operator first-login password change.
- Historical pricing integrity.

### 22.2 Assignment Challenge Verification

Verify all four mandatory challenges:

1. Advanced search, sorting, filtering and pagination.
2. JWT authentication, role middleware and ownership.
3. Advanced MongoDB aggregation.
4. Advanced payment and processing validation.

### 22.3 Theme Verification

Test all ten visual combinations:

    Light + Teal
    Light + Emerald
    Light + Blue
    Light + Violet
    Light + Amber

    Dark + Teal
    Dark + Emerald
    Dark + Blue
    Dark + Violet
    Dark + Amber

Verify System Mode separately.

Verify preference persistence, hydration, CSP,
semantic status colors, and accessible contrast.

### 22.4 Responsive Verification

Use representative viewport widths:

    320
    375
    390
    768
    1024
    1280
    1440
    1920

Verify required pages and important workflows.

### 22.5 External Integration Verification

Verify actual:

- Better Auth behavior.
- Google OAuth.
- SSLCommerz sandbox.
- Cloudinary public and private image delivery.
- Gemini responses.

Mocked tests alone do not establish provider readiness.

### 22.6 Release Review

Record:

- Actual test commands.
- Passed tests.
- Failed tests.
- Blocked tests.
- Skipped tests.
- Critical and high-severity defects.
- Tested client commit.
- Tested server commit.
- Remaining limitations.

Follow the release gates in TEST_CASES.md.

### Phase Exit Gate

- All mandatory functionality is implemented.
- Required P0 tests pass.
- Mandatory acceptance scenarios pass.
- Required provider integrations are verified.
- No unresolved release-blocking defect exists.
- Theme and responsive behavior are verified.
- Accessibility requirements are reviewed.
- Compatible application builds pass.
- Actual verification evidence is recorded.

---

## 23. Phase 16: Independent Deployment

Status:

    NOT_STARTED

Objective:

Deploy both applications independently using approved
hosting configuration.

### Proposed Hosting

Frontend:

    Vercel

Backend:

    Railway or Render

Database:

    MongoDB Atlas

The final backend hosting provider must be confirmed
based on actual requirements and availability.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 16.1 | Prepare production database environment | SERVER |
| 16.2 | Configure backend production environment variables | SERVER |
| 16.3 | Deploy Express backend | SERVER |
| 16.4 | Verify backend health, indexes and logs | SERVER |
| 16.5 | Configure frontend production environment variables | CLIENT |
| 16.6 | Deploy Next.js frontend | CLIENT |
| 16.7 | Configure production CORS and trusted origins | BOTH |
| 16.8 | Configure production authentication topology | BOTH |
| 16.9 | Configure Google OAuth callback URLs | SERVER |
| 16.10 | Configure SSLCommerz callback and IPN URLs | SERVER |
| 16.11 | Verify Cloudinary and Gemini production configuration | SERVER |
| 16.12 | Initialize authorized Admin and demo data | SERVER |
| 16.13 | Perform deployed application smoke tests | BOTH |
| 16.14 | Verify deployed end-to-end workflow | BOTH |
| 16.15 | Record deployment configuration and rollback procedure | DOCS |

### 23.1 Database Deployment

Verify:

- Correct production database.
- Least-privilege application credentials.
- Secure database connectivity.
- Required indexes.
- Transaction support.
- Network access policy.
- Backup and recovery approach.

### 23.2 Backend Deployment

Configure:

- Approved Node.js runtime.
- Dependency installation.
- TypeScript build.
- Production start command.
- Environment validation.
- Health endpoint.
- Safe logs.

Do not expose secrets in deployment output.

### 23.3 Frontend Deployment

Configure:

- Approved API base URL.
- Authentication base URL.
- Optional authentication proxy target.
- Approved public image sources.
- Production CSP.
- Build configuration.

Do not expose backend-only secrets.

### 23.4 Authentication Deployment

Verify actual:

- HTTPS.
- Cookie scope.
- Secure cookie attributes.
- Trusted origins.
- CORS.
- OAuth redirect URLs.
- Session persistence.
- JWT retrieval.
- Logout revocation.

Test restrictive browser cookie environments.

### 23.5 Payment Deployment

Use SSLCommerz sandbox for assignment demonstrations
unless live merchant operation is separately approved.

Verify deployed callback and IPN URLs.

Do not claim live merchant payment capability merely
because sandbox transactions work.

### 23.6 Deployment Compatibility

Record:

    Frontend deployment URL
    Backend deployment URL
    Frontend commit SHA
    Backend commit SHA
    API contract version
    Deployment environment
    Database environment

### 23.7 Rollback

Maintain an appropriate rollback approach for each
independent deployment.

Review API compatibility before rolling back one
application independently.

Database changes must have a safe compatibility or
migration strategy.

Do not roll back code in a way that corrupts
collection or payment records.

### Phase Exit Gate

- Frontend is deployed independently.
- Backend is deployed independently.
- Production HTTPS works.
- Deployed authentication works.
- Database connectivity and indexes are verified.
- Required external integrations work.
- Complete deployed demonstration workflow works.
- No production secrets are exposed.
- Deployment evidence and rollback instructions exist.

---

## 24. Phase 17: Final Review and Assignment Submission

Status:

    NOT_STARTED

Objective:

Prepare a complete, verified and presentable project
submission.

### Tasks

| ID | Task | Owner |
|---|---|---|
| 17.1 | Review every assignment requirement | DOCS |
| 17.2 | Verify all four advanced challenges | BOTH |
| 17.3 | Complete frontend README.md | CLIENT |
| 17.4 | Complete backend README.md | SERVER |
| 17.5 | Verify environment examples and setup instructions | BOTH |
| 17.6 | Prepare safe demo accounts and instructions | SERVER |
| 17.7 | Prepare demonstration scenario | BOTH |
| 17.8 | Review final UI quality | CLIENT |
| 17.9 | Review repository cleanliness and security | BOTH |
| 17.10 | Record final test results | DOCS |
| 17.11 | Prepare required repository and deployment links | DOCS |
| 17.12 | Update PROGRESS.md and final release record | DOCS |

### 24.1 README Requirements

Each repository must document:

- Project overview.
- Technology stack.
- Repository purpose.
- Local installation instructions.
- Environment variable configuration.
- Development commands.
- Build commands.
- Test commands.
- Relevant deployment information.

Include approved links to the related repository.

Do not commit actual credentials.

### 24.2 Demonstration Flow

Prepare a repeatable demonstration:

1. Open public homepage.
2. Switch appearance and accent theme.
3. Register or login as Customer.
4. Submit a multi-category collection request.
5. Login as Admin.
6. Approve and assign Operator.
7. Login as Operator.
8. Schedule and record collection.
9. Verify final collection fee.
10. Complete sandbox payment.
11. Record recycling.
12. Complete request.
13. Review Customer and Admin details.
14. Review advanced analytics.
15. Demonstrate notification behavior.
16. Demonstrate AI chatbot.
17. Demonstrate responsive layout.

Use synthetic demonstration information.

### 24.3 Submission Materials

Prepare according to the actual assignment submission
instructions:

- Frontend repository link.
- Backend repository link.
- Frontend live URL.
- Backend live URL.
- Relevant demo access instructions.
- Required documentation.
- Any explicitly required demonstration media.

Do not invent submission requirements that have not
been provided.

### Phase Exit Gate

- All mandatory features are verified.
- All required challenges are verified.
- Both repositories are clean and documented.
- Live applications work.
- Demo accounts are safely managed.
- Required submission materials are ready.
- Remaining limitations are disclosed accurately.

---

## 25. Package Installation Strategy

### 25.1 General Rules

Install dependencies incrementally.

Do not install every anticipated package during the
first foundation task.

Before installation:

- Verify official package identity.
- Review package documentation.
- Verify runtime compatibility.
- Verify framework compatibility.
- Check security advisories where applicable.
- Confirm that the dependency is necessary.

Commit the corresponding package-lock.json.

Use the approved Node.js LTS release consistently.

### 25.2 Backend Installation Order

| Group | Phase | Dependencies or Capabilities |
|---|---|---|
| Foundation | 3 | Express, TypeScript, dotenv, Zod |
| Database | 3 | MongoDB driver, Mongoose |
| Security | 3 | Helmet, CORS, rate limiting |
| Logging | 3 | Approved structured logger |
| Testing | 3 | Vitest, Supertest, coverage support |
| Authentication | 5 | Better Auth, jose |
| Image Upload | 6 | Cloudinary, multipart parser, image inspection |
| Payment | 11 | Approved SSLCommerz integration |
| AI | 13 | Official supported Gemini SDK |
| Analytics | 14 | MongoDB aggregation through existing database tools |

Install package-specific TypeScript declarations where
required.

Exact payment, upload, and AI SDK selections must be
verified before installation.

### 25.3 Frontend Installation Order

| Group | Phase | Dependencies or Capabilities |
|---|---|---|
| Foundation | 4 | Next.js, React, TypeScript |
| Styling | 4 | Tailwind CSS, ShadCN UI |
| Theme | 4 | next-themes |
| Icons | 4 | Lucide React |
| Server State | 4 | TanStack Query |
| Forms | 4 or first relevant feature | React Hook Form, Zod, compatible resolver |
| Animation | 4 or 7 | Motion |
| Testing | 4 | Vitest, React Testing Library, Playwright |
| Authentication | 5 | Better Auth client |
| Tables | 6 or first table feature | Approved table utilities |
| Notifications | First relevant feature | Approved toast component |
| Charts | 14 | Recharts |
| Accessibility | 15 or earlier | axe-core integration |

ShadCN components should be added when required.

Do not install every available component by default.

### 25.4 Version Policy

Do not specify unverified future package versions.

Record the actual installed versions and compatibility
decisions during each foundation task.

Do not automatically upgrade major dependencies in
unrelated feature branches.

---

## 26. Backend Implementation Standards

### 26.1 Module Structure

Proposed module convention:

    modules/
    |-- category/
        |-- category.interface.ts
        |-- category.model.ts
        |-- category.validation.ts
        |-- category.service.ts
        |-- category.controller.ts
        |-- category.route.ts

Create additional files only when needed.

Preserve the approved architecture naming convention.

### 26.2 Request Processing

Use the appropriate request processing sequence:

    Route
      -> Middleware
      -> Validation
      -> Controller
      -> Service
      -> Database operation
      -> Response DTO

### 26.3 Responsibility Separation

Routes:

- Define endpoints and middleware composition.

Controllers:

- Handle HTTP communication.

Services:

- Enforce business rules.
- Enforce resource ownership.
- Coordinate persistence.
- Coordinate external integrations.

Models:

- Define approved data structures and indexes.

Validation:

- Validate untrusted input.

Do not place entire business workflows inside
controllers.

### 26.4 Shared Logic

Reuse:

- Authentication context.
- Status rules.
- Fee calculation.
- Pagination.
- Query validation.
- Error handling.
- Response mapping.

Avoid unnecessary service duplication.

### 26.5 Concurrency

Implement real database constraints and conditional
operations for sensitive workflows.

Do not rely exclusively on application-level checks
followed by unrestricted writes.

### 26.6 External Integrations

Keep provider-specific code within dedicated
integration boundaries.

Business services should not depend on uncontrolled
raw provider response structures.

---

## 27. Frontend Implementation Standards

### 27.1 Feature Structure

Proposed feature convention:

    features/
    |-- collection-requests/
        |-- components/
        |-- hooks/
        |-- request.api.ts
        |-- request.types.ts
        |-- request.validation.ts

Use feature-specific components when appropriate.

Shared components belong in the shared component
structure.

### 27.2 API Functions

Use centralized API infrastructure.

Do not scatter backend URLs and authentication
logic across unrelated components.

### 27.3 Server State

Use TanStack Query for server-managed information.

Use local component state for temporary UI behavior.

Use React Hook Form for appropriate complex forms.

### 27.4 UI Standards

Follow UI_GUIDELINES.md.

Every applicable page must include:

- Responsive layout.
- Light Mode.
- Dark Mode.
- System Mode compatibility.
- Approved accent theme compatibility.
- Loading state.
- Empty state.
- Error state.
- Accessible interactions.

### 27.5 Security

Do not rely on frontend role checks as the only
authorization mechanism.

Never trust payment result route names.

Do not persist access JWTs or sensitive application
records in unrestricted browser storage.

### 27.6 Data Accuracy

Do not present hardcoded business data as real data.

Temporary mock fixtures may be used only in clearly
isolated development or test contexts.

---

## 28. Cross-Feature Dependency Management

| Feature | Required Dependencies |
|---|---|
| Public categories | Category model, public API, image delivery |
| Customer request | Auth, profile, categories, areas, pricing |
| Request approval | Collection requests, active operators |
| Scheduling | Approved request and current assignment |
| Actual collection | Confirmed schedule and collection start |
| Final fee | Actual weights and saved historical prices |
| Payment | Final fee, ownership and gateway integration |
| Recycling | Verified payment and actual collected quantities |
| Completion | All waste items processed |
| Notifications | Authenticated recipient and business events |
| Customer dashboard | Customer-owned workflow and payment records |
| Operator dashboard | Current assigned workflow records |
| Admin analytics | Workflow, payment and recycling data |
| AI assistant | Authentication and active category data |
| Deployment | Verified compatible applications |

A task must not proceed with an unresolved required
dependency.

Use an explicit BLOCKED status when appropriate.

---

## 29. Open Decision and Verification Gates

Resolve the following at the specified stage.

| Decision or Risk | Required Resolution Point |
|---|---|
| Conflicting planning documents | Phase 2 |
| Final required versus optional scope | Phase 2 |
| Exact package compatibility | Before relevant installation |
| Better Auth session-bound JWT | Phase 5 |
| Immediate logout revocation | Phase 5 |
| Native auth endpoint restrictions | Phase 5 |
| Temporary operator password enforcement | Phase 5 |
| Local authentication cookie topology | Phase 5 |
| SSLCommerz feasibility | Phase 5 experiment |
| Private image delivery | Phase 6 |
| Image size and validation consistency | Phase 6 |
| Master data reference coordination | Phases 6 and 8 |
| Request price rounding and operational limits | Before Phase 8 calculation implementation |
| Emergency operator security blocking | Before operator lifecycle implementation |
| Exceptional unfinished assignment recovery | Before affected operational release |
| Unsupported and zero-fee policy | Before payment eligibility is finalized |
| Durable payment initiation key | Before Phase 11 persistence |
| Payment reconciliation behavior | Phase 11 |
| Theme palette and contrast | Phases 4 and 15 |
| Production authentication topology | Before Phase 16 release |
| Final brand assets and company information | Before final public website acceptance |
| Cross-repository CI orchestration | Before full E2E release verification |

Do not hide unresolved decisions by implementing
weaker security or financial behavior.

Record decisions in DECISIONS.md.

Record unresolved implementation blockers in
PROGRESS.md.

---

## 30. Git Development Workflow

### 30.1 Repository Independence

All Git operations must target the correct repository.

Do not commit application code in the parent workspace.

### 30.2 Branch Strategy

Proposed initial strategy:

- main: verified application state.
- feat/*: feature implementation.
- fix/*: defect corrections.
- docs/*: documentation changes.
- test/*: isolated testing improvements.
- refactor/*: approved refactoring.

A permanent develop branch is not mandatory.

### 30.3 Branch Naming

Examples:

    feat/backend-foundation
    feat/frontend-theme-system
    feat/authentication
    feat/waste-categories
    feat/customer-request
    feat/payment-verification
    fix/payment-idempotency

For coordinated features, related branch names may
exist in both repositories.

The Git branches remain independent.

### 30.4 Commit Conventions

Use descriptive Conventional Commit-style messages.

Examples:

    feat: initialize Express application foundation
    feat: implement session-bound JWT verification
    feat: add waste category management
    feat: implement customer request wizard
    fix: prevent duplicate payment settlement
    test: verify recycling weight invariants
    docs: update API contract specification
    refactor: extract reusable status badge

### 30.5 Commit Scope

One commit should represent a coherent change.

Avoid combining unrelated:

- Security changes.
- Business features.
- Dependency upgrades.
- UI redesign.
- Large formatting changes.

### 30.6 Before Commit

Review:

    git status
    git diff
    git diff --check

Run applicable:

- Lint.
- Type checking.
- Unit tests.
- Integration tests.
- Build verification.

Stage only intended files.

Do not use unrestricted staging when unrelated
local changes or secrets may be present.

### 30.7 Cross-Repository Contract Changes

When a feature requires coordinated changes:

1. Approve the contract.
2. Update canonical documentation.
3. Synchronize the corresponding document.
4. Implement and test backend behavior.
5. Implement compatible frontend behavior.
6. Run integrated verification.
7. Record both relevant commits.

Do not deploy incompatible client and server versions
without an approved transition strategy.

### 30.8 Remote Repositories

Create or connect separate remote Git repositories
when required.

Do not assume remote repositories already exist.

Use appropriate branch protections and review
requirements when available.

---

## 31. AI-Assisted Development Strategy

### 31.1 Human Responsibilities

The project owner controls:

- Requirements.
- Architecture decisions.
- Scope.
- Credentials.
- Payment policies.
- Security decisions.
- Code review.
- Final acceptance.
- Deployment approval.

AI-generated output does not replace these decisions.

### 31.2 AI Agent Responsibilities

AI coding assistants may:

- Analyze existing code.
- Prepare implementation plans.
- Implement approved tasks.
- Generate automated tests.
- Investigate defects.
- Review code.
- Improve documentation.
- Suggest maintainability improvements.

### 31.3 Agent Repository Scope

A backend task must normally modify only:

    smart-waste-server

A frontend task must normally modify only:

    smart-waste-client

A coordinated task may access both repositories
when explicitly authorized.

Do not allow unrelated cross-repository modifications.

### 31.4 One Task at a Time

Give the agent a bounded task.

Example:

    Implement Task 6.4: Waste category backend module.

Do not use a single unrestricted prompt to implement
the entire application.

### 31.5 Context Requirements

Before implementing a task, the agent must read:

- Repository-specific AGENTS.md.
- Current PROGRESS.md.
- DEVELOPMENT_PLAN.md.
- Relevant requirements.
- Relevant business rules.
- Relevant API contracts.
- Relevant security rules.
- Relevant test cases.

The agent should inspect existing code before creating
new files.

### 31.6 AI Task Execution Cycle

Step A: Analysis

- Identify task requirements.
- Inspect existing implementation.
- Identify dependencies.
- Identify relevant constraints.
- Identify acceptance criteria.

Step B: Planning

- Propose files to create or modify.
- Explain implementation approach.
- Identify test strategy.
- Identify potential blockers.
- Request approval for material design changes.

Step C: Implementation

- Implement only the approved task.
- Reuse existing utilities and components.
- Preserve approved contracts.
- Implement relevant tests.

Step D: Verification

- Run applicable commands.
- Inspect actual test results.
- Review security and edge cases.

Step E: Review

- Inspect Git diff.
- Identify unintended changes.
- Fix verified defects.
- Rerun relevant verification.

Step F: Completion

- Report actual changes.
- Report test results.
- Update progress.
- Record unresolved limitations.
- Commit only after appropriate review.

### 31.7 AI Restrictions

AI agents must not:

- Invent requirements.
- Change architecture without approval.
- Merge the independent repositories.
- Create additional user roles.
- Bypass authorization.
- Weaken JWT verification.
- Disable security tests.
- Invent successful payment records.
- Modify real secrets unnecessarily.
- Run destructive production commands.
- Add unsupported workflow statuses.
- Present mock data as real records.
- Remove theme support.
- Delete existing documentation without approval.
- Claim tests passed without execution.
- Modify unrelated modules.

### 31.8 Context Management

At the beginning of a new AI coding session:

1. Read AGENTS.md.
2. Read PROGRESS.md.
3. Identify the current approved task.
4. Inspect Git status.
5. Inspect relevant code.
6. Review task dependencies.
7. Continue from actual repository state.

Do not rely exclusively on previous AI conversation
history.

### 31.9 Independent Code Review

For important features, use a separate review pass.

Focus on:

- Requirement compliance.
- Authorization.
- Ownership.
- Financial correctness.
- Race conditions.
- Validation.
- Error handling.
- Database integrity.
- Maintainability.
- Test quality.

A second AI review is helpful but does not guarantee
the implementation is correct.

---

## 32. AI Task Prompt Template

Use the following template for scoped implementation.

    Task ID:
    Task Name:
    Target Repository:

    Read AGENTS.md and PROGRESS.md.

    Read the relevant approved documents in docs/.

    Inspect the current implementation before making
    changes.

    Objective:

    Required Behavior:

    Applicable Business Rules:

    API Contract:

    Security Requirements:

    Dependencies:

    Expected Files:

    Relevant Test IDs:

    Acceptance Criteria:

    Constraints:

    - Keep frontend and backend repositories independent.
    - Do not modify unrelated features.
    - Do not change approved contracts silently.
    - Do not use production credentials or data.
    - Implement appropriate positive and negative tests.

    First provide an implementation plan.

    Implement only after the task scope is approved.

    After implementation, run the applicable verification
    commands and report actual results.

    Do not claim unexecuted tests passed.

---

## 33. AI Task Completion Report

Every implementation task should conclude with:

    Task ID:

    Target Repository:

    Status:

    Summary:

    Files Created:

    Files Modified:

    Requirements Implemented:

    API Contracts Affected:

    Security Rules Verified:

    Tests Added:

    Commands Executed:

    Actual Test Results:

    Known Limitations:

    Blockers:

    Documentation Updates:

    Proposed Commit Message:

    Next Task:

Do not mark a task COMPLETED when mandatory acceptance
criteria remain unsatisfied.

---

## 34. Engineering Quality Gates

### 34.1 Task-Level Gate

Before completing a task:

- Scope matches approved task.
- Relevant tests pass.
- No unauthorized architecture change.
- No introduced secret exposure.
- Git diff reviewed.
- Progress updated.

### 34.2 Feature-Level Gate

Before completing a feature:

- Required API behavior works.
- Required UI behavior works.
- Business rules are enforced.
- Security and ownership are verified.
- Database integrity is verified.
- Error states are handled.
- Relevant theme and responsive requirements are verified.
- Integration tests pass.

### 34.3 Phase-Level Gate

Before starting a dependent phase:

- Required preceding tasks are complete.
- Required acceptance criteria are satisfied.
- Blocking decisions are resolved.
- Relevant regression tests pass.
- Documentation is synchronized.

### 34.4 Release-Level Gate

Before deployment and final submission:

- Mandatory assignment requirements are satisfied.
- Four advanced challenges are verified.
- Payment sandbox is verified.
- Critical security scenarios pass.
- End-to-end workflow passes.
- All three dashboards work.
- All approved themes work.
- Responsive and accessibility reviews are complete.
- Compatible client and server builds pass.

---

## 35. Development Progress Management

Use PROGRESS.md as the authoritative development
status document.

### 35.1 Task Record

    Task ID:
    Task Name:
    Owner:
    Status:
    Dependencies:
    Relevant Test IDs:
    Started:
    Completed:
    Client Commit:
    Server Commit:
    Actual Verification:
    Blockers:
    Notes:

### 35.2 Phase Progress

Calculate completion from the agreed task scope.

A completed task count is not the same as an
accurate estimate of remaining development effort.

Do not fabricate project completion percentages.

### 35.3 Status Updates

After each task:

- Update task status.
- Record relevant commits.
- Record actual verification results.
- Record blockers.
- Identify the next eligible task.

Synchronize shared progress documentation when
appropriate.

### 35.4 Scope Changes

When a new requirement is approved:

1. Update the requirements.
2. Update affected specifications.
3. Update DECISIONS.md.
4. Update the roadmap.
5. Update relevant test cases.
6. Update progress tracking.

Do not silently expand project scope.

---

## 36. Development Risks

| Risk | Mitigation |
|---|---|
| AI loses project context | Repository-specific AGENTS.md and PROGRESS.md |
| Frontend and backend contracts diverge | Synchronized API specification and contract tests |
| Authentication fails across domains | Early topology proof of concept |
| JWT revocation does not work | Session-bound verification gate |
| Duplicate payment processing | Idempotency, reservation and actual database tests |
| Gateway cannot accept some fees | Approve explicit fee handling policy |
| Historical pricing changes | Immutable request snapshots |
| Assignment race conditions | Lifecycle coordination and conditional updates |
| Unauthorized private image access | Restricted delivery and ownership checks |
| Theme colors become inconsistent | Central semantic CSS tokens |
| AI introduces unnecessary dependencies | Incremental approved installation |
| Test data affects production | Explicit environment safety guards |
| Dashboard totals are incorrect | Deterministic aggregation fixtures |
| AI invents implementation results | Actual command and evidence reporting |
| Scope becomes too large | Stable task boundaries and priority review |

Review new risks throughout implementation.

---

## 37. Proposed Development Commands

These are target commands for the implementation phase.

They become available after the corresponding
package scripts are configured.

### 37.1 Backend

From smart-waste-server:

    npm run dev
    npm run lint
    npm run typecheck
    npm run test:unit
    npm run test:integration
    npm run test:concurrency
    npm run test:security
    npm run build
    npm run start

### 37.2 Frontend

From smart-waste-client:

    npm run dev
    npm run lint
    npm run typecheck
    npm run test:unit
    npm run test:components
    npm run test:e2e
    npm run test:accessibility
    npm run build
    npm run start

### 37.3 Local Integrated Development

Run each application in a separate terminal.

Terminal 1:

    cd smart-waste-server
    npm run dev

Terminal 2:

    cd smart-waste-client
    npm run dev

Verify:

    Backend: http://localhost:5000/health

    Frontend: http://localhost:3000

The parent workspace does not require its own
application start script.

### 37.4 Full E2E Environment

Use approved isolated frontend and backend test
applications.

Proposed test ports:

    Frontend: 3001
    Backend: 5001

Record the exact compatible commit pair.

Do not execute tests against production by default.

---

## 38. Documentation Synchronization

### 38.1 Canonical Roadmap

    smart-waste-server/docs/DEVELOPMENT_PLAN.md

Synchronized copy:

    smart-waste-client/docs/DEVELOPMENT_PLAN.md

### 38.2 Other Shared Documents

Preserve their approved canonical locations.

UI_GUIDELINES.md remains frontend-owned.

Backend-oriented specifications remain server-owned
where previously established.

### 38.3 Repository-Specific Documents

The following may differ between repositories:

- README.md.
- AGENTS.md.
- Environment templates.
- Test implementation notes.
- Deployment configuration.
- Repository-specific technical references.

Do not force repository-specific documents to be
identical.

### 38.4 Synchronization Rules

When shared documentation changes:

- Review the intended change.
- Update the canonical copy.
- Synchronize the dependent copy.
- Verify content equality.
- Commit the change independently.

---

## 39. Current Development Status

Based on the project owner's reported progress:

    Phase 1: COMPLETED

    Phase 2: IN_PROGRESS

    Completed planning tasks: 2.1 through 2.9

    Current task: 2.10

    Next task: 2.11

    Application implementation: Not started

    Application tests: Not executed

    Deployment: Not started

After DEVELOPMENT_PLAN.md has been reviewed,
synchronized, and committed:

    Mark Task 2.10 as COMPLETED.

    Continue to Task 2.11: DECISIONS.md.

This document does not independently verify the
actual local Git repositories.

---

## 40. Development Plan Acceptance Criteria

The development roadmap is ready when:

- Independent repository boundaries are defined.
- Development methodology is defined.
- All project phases are defined.
- Feature-level tasks are identified.
- Task dependencies are identified.
- Package installation order is defined.
- Authentication risks have verification gates.
- Payment risks have verification gates.
- Database integrity requirements are preserved.
- All mandatory features are included.
- All four advanced challenges are included.
- Light, Dark and System modes are included.
- All approved accent themes are included.
- Testing and quality gates are defined.
- Git development workflow is defined.
- AI agent execution rules are defined.
- Progress tracking is defined.
- Independent deployment is planned.
- Assignment submission is planned.
- Remaining decisions and blockers are documented.

This specification defines the intended implementation
sequence.

No application feature, dependency installation,
test execution, deployment, or release readiness
is claimed to be complete by this document alone.

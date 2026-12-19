
# Smart Waste Collection & Recycling Platform

## UI/UX Design System and Implementation Guidelines

- Version: 0.1
- Status: Proposed UI Specification
- Working Brand Name: EcoCycle
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Frontend: Next.js App Router
- Language: TypeScript
- Styling: Tailwind CSS
- Component Library: ShadCN UI
- Theme Modes: Light, Dark, System
- Accent Themes: Teal, Emerald, Blue, Violet, Amber

---

## 1. Purpose

This document defines the visual identity, design tokens,
theme system, responsive layouts, component standards,
accessibility requirements, and user experience of the
Smart Waste Collection & Recycling Platform.

All frontend developers and AI coding assistants must
follow this specification.

This document must be used together with:

- REQUIREMENTS.md
- ARCHITECTURE.md
- BUSINESS_RULES.md
- USER_PERMISSIONS.md
- DATABASE.md
- API_CONTRACTS.md
- SECURITY.md

The UI must not contradict approved business rules,
authorization policies, or API contracts.

Frontend restrictions must never replace backend security.

This document defines the intended UI behavior.

It does not claim that any frontend component has
already been implemented or tested.

---

## 2. Design Objectives

UI-GEN-01:

Create a unique, professional, environmentally inspired
website for waste collection and recycling services.

The interface should feel:

- Modern.
- Clean.
- Trustworthy.
- Environmentally responsible.
- Accessible.
- Professional.
- Easy to navigate.

UI-GEN-02:

Maintain visual consistency across:

- Public website.
- Authentication pages.
- Customer dashboard.
- Operator dashboard.
- Admin dashboard.
- Payment result pages.
- AI chatbot.
- Error pages.

UI-GEN-03:

Prioritize functionality and usability over unnecessary
visual effects.

UI-GEN-04:

Use real backend data for categories, requests, payments,
notifications, and dashboard statistics.

Do not use hardcoded business data in production pages.

---

## 3. Brand Identity

### 3.1 Working Brand Name

Proposed working name:

    EcoCycle

Full product description:

    Smart Waste Collection & Recycling Platform

Proposed tagline:

    Collect smarter. Recycle better.

The working brand name may be changed before implementation
without modifying the underlying business architecture.

Keep brand configuration centralized.

### 3.2 Logo

Create a simple, recognizable environmental logo.

Possible visual elements:

- Circular recycling motion.
- Leaf.
- Collection container.
- Circular economy symbol.

Requirements:

- Original visual identity.
- Readable at small sizes.
- Suitable for light and dark backgrounds.
- Consistent across all dashboards.
- Suitable for favicon and mobile navigation.

Provide light and dark logo variants when necessary.

Do not imitate an existing company logo.

### 3.3 Brand Voice

Use clear, friendly, professional language.

Prefer:

    Request Waste Pickup

    Collection Scheduled

    Payment Verified

    Recycling Completed

Avoid unnecessary technical terminology in customer-facing
messages.

Internal status values may be displayed as user-friendly
labels without changing their underlying API values.

### 3.4 Interface Language

Use English as the initial application language.

Keep user-facing labels centralized or easily maintainable.

Bengali localization may be introduced later.

A complete multilingual framework is not required for
the initial assignment.

---

## 4. Frontend Technology Standards

| Technology | Responsibility |
|---|---|
| Next.js App Router | Routing and rendering |
| TypeScript | Type safety |
| Tailwind CSS | Styling and responsive layouts |
| ShadCN UI | Accessible reusable components |
| next-themes | Appearance mode management |
| Lucide React | Icons |
| Motion | Subtle animations |
| Recharts | Dashboard charts |
| TanStack Query | Server state |
| React Hook Form | Form state and submission |
| Zod | Client-side validation |
| Geist Sans | Primary typography |
| Geist Mono | Monospace typography |

Use a compatible stable version of each dependency.

Do not combine multiple competing UI component libraries.

Do not introduce unnecessary global state libraries
for simple local component state.

Verify implementation syntax against the installed
package versions.

---

## 5. Theme System

### 5.1 Supported Appearance Modes

UI-THEME-01:

The application must support:

    light
    dark
    system

Light mode:

- Uses the approved light surface palette.
- Uses dark foreground text.
- Provides readable controls and charts.

Dark mode:

- Uses the approved dark surface palette.
- Uses light foreground text.
- Avoids unnecessary pure-black and pure-white contrast.

System mode:

- Follows the operating system appearance preference.
- Responds to system preference changes.

Default appearance preference:

    system

### 5.2 Supported Accent Themes

UI-THEME-02:

Support five predefined accent themes:

    teal
    emerald
    blue
    violet
    amber

Default accent:

    teal

Appearance mode and accent theme are independent
preferences.

Examples:

- Light + Teal
- Dark + Teal
- Light + Blue
- Dark + Blue
- Dark + Violet

The initial design supports ten visual combinations,
with System Mode resolving to either Light or Dark.

### 5.3 Theme State

Conceptual theme preference:

    {
      mode: "system",
      accent: "teal"
    }

Use next-themes for appearance mode.

Use a small dedicated accent theme provider or equivalent
client-side state for accent selection.

Do not use the same state value to represent both
appearance mode and accent color.

### 5.4 Root Theme Representation

Conceptual root element:

    <html class="dark" data-accent="blue">

The dark class represents resolved appearance mode.

The data-accent attribute represents accent selection.

Use a validated allowlist of supported accent values.

Unknown stored values must fall back to the default.

### 5.5 Theme Persistence

Persist non-sensitive theme preferences in browser storage.

Proposed storage keys:

    eco-cycle-mode

    eco-cycle-accent

Theme preferences:

- Survive page refresh.
- Survive route navigation.
- Are available to guests.
- Apply to all dashboards.
- May remain after logout.

No new MongoDB collection or backend API is required.

Theme preferences must not contain authentication tokens,
session credentials, or private business data.

### 5.6 Theme Initialization

Apply the stored or system appearance as early as
reasonably possible.

Prevent an unnecessary flash of the incorrect theme.

Avoid hydration mismatch errors.

Initialize accent selection consistently with the
appearance provider.

Any theme initialization script must remain compatible
with the approved frontend Content Security Policy.

Do not weaken CSP to make theme switching work.

### 5.7 Theme Controls

Provide appearance controls in:

- Public navbar.
- Customer dashboard header.
- Operator dashboard header.
- Admin dashboard header.

Appearance menu:

- Light.
- Dark.
- System.

Accent menu:

- Ocean Teal.
- Forest Emerald.
- Modern Blue.
- Royal Violet.
- Earth Amber.

Every color option must have a readable label.

Indicate the currently selected preference.

Provide an optional Reset Appearance action.

### 5.8 Theme Coverage

All components must support every approved theme.

Including:

- Navbar.
- Footer.
- Sidebar.
- Forms.
- Tables.
- Charts.
- Dialogs.
- Dropdown menus.
- Tooltips.
- Toasts.
- Notifications.
- Skeleton loaders.
- AI messages.
- Payment results.
- Error pages.

Do not force an individual dashboard into a different
appearance mode.

---

## 6. Design Tokens

### 6.1 Base Color Palette

| Token | Light Mode | Dark Mode |
|---|---|---|
| background | #F8FAFC | #0B1120 |
| foreground | #0F172A | #F8FAFC |
| card | #FFFFFF | #111827 |
| card-foreground | #0F172A | #F8FAFC |
| popover | #FFFFFF | #111827 |
| popover-foreground | #0F172A | #F8FAFC |
| secondary | #E2E8F0 | #1E293B |
| secondary-foreground | #0F172A | #F8FAFC |
| muted | #F1F5F9 | #1E293B |
| muted-foreground | #475569 | #CBD5E1 |
| border | #CBD5E1 | #334155 |
| input | #64748B | #64748B |
| sidebar | #FFFFFF | #111827 |
| sidebar-foreground | #0F172A | #F8FAFC |

These are proposed starting values.

Verify actual contrast across all components and states.

Decorative borders and interactive control boundaries
may require different contrast treatment.

### 6.2 Accent Palette

| Accent | Light Primary | Dark Primary |
|---|---|---|
| teal | #0F766E | #5EEAD4 |
| emerald | #047857 | #6EE7B7 |
| blue | #1D4ED8 | #93C5FD |
| violet | #6D28D9 | #C4B5FD |
| amber | #92400E | #FCD34D |

Primary foreground:

| Mode | Value |
|---|---|
| Light | #FFFFFF |
| Dark | #0B1120 |

Each accent theme must define compatible values for:

- primary
- primary-foreground
- primary-hover
- primary-active
- primary-soft
- primary-soft-foreground
- ring
- accent
- accent-foreground
- sidebar-primary
- sidebar-primary-foreground
- sidebar-accent
- sidebar-accent-foreground

Do not use one primary color blindly for every state.

Validate hover, active, focus, and disabled appearances.

### 6.3 Semantic Colors

Semantic colors communicate meaning.

They must remain independent of the selected accent.

| Semantic Token | Light Foreground | Dark Foreground |
|---|---|---|
| success | #166534 | #86EFAC |
| warning | #92400E | #FCD34D |
| destructive | #B91C1C | #FCA5A5 |
| info | #1D4ED8 | #93C5FD |
| neutral | #475569 | #CBD5E1 |

Proposed soft backgrounds:

| Semantic Token | Light Background | Dark Background |
|---|---|---|
| success | #DCFCE7 | #14532D |
| warning | #FEF3C7 | #451A03 |
| destructive | #FEE2E2 | #450A0A |
| info | #DBEAFE | #172554 |
| neutral | #F1F5F9 | #1E293B |

Semantic meanings:

- Green: Successful or completed operation.
- Amber: Pending action or attention required.
- Red: Failure, rejection, or destructive operation.
- Blue: Informational or scheduled operation.
- Neutral: Inactive, cancelled, or unavailable.

Always include readable text or an appropriate icon.

Do not communicate status using color alone.

### 6.4 CSS Variable Strategy

Centralize theme variables in:

    src/app/globals.css

Additional theme-specific files may be introduced if needed.

Use ShadCN-compatible semantic variables.

Conceptual structure:

    :root {
      --background: #f8fafc;
      --foreground: #0f172a;
      --card: #ffffff;
      --card-foreground: #0f172a;
      --primary: #0f766e;
      --primary-foreground: #ffffff;
    }

    .dark {
      --background: #0b1120;
      --foreground: #f8fafc;
      --card: #111827;
      --card-foreground: #f8fafc;
      --primary: #5eead4;
      --primary-foreground: #0b1120;
    }

    :root[data-accent="blue"] {
      --primary: #1d4ed8;
    }

    .dark[data-accent="blue"] {
      --primary: #93c5fd;
    }

This is a conceptual example, not the complete stylesheet.

The actual stylesheet must define all required tokens
for every supported combination.

Ensure dark accent overrides have the correct CSS
specificity and ordering.

Map variables to Tailwind using the syntax supported
by the installed Tailwind version.

### 6.5 Semantic Utility Classes

Prefer:

    bg-background
    text-foreground
    bg-card
    text-card-foreground
    bg-primary
    text-primary-foreground
    text-muted-foreground
    border-border
    ring-ring

Avoid hardcoding:

    bg-white
    text-black
    bg-green-600
    text-gray-900

Fixed colors may be used only for approved illustrations
or special data visualization requirements.

---

## 7. Typography

### 7.1 Fonts

Primary font:

    Geist Sans

Monospace font:

    Geist Mono

Use monospace selectively for:

- Request numbers.
- Transaction identifiers.
- Technical values.

Use tabular numerals for aligned financial and statistical
values when appropriate.

### 7.2 Typography Scale

| Element | Desktop | Mobile |
|---|---|---|
| Hero heading | 56px | 36px |
| Page heading | 36px | 28px |
| Section heading | 30px | 24px |
| Dashboard page heading | 28px | 24px |
| Card heading | 18px | 16px |
| Body | 16px | 16px |
| Supporting text | 14px | 14px |
| Table text | 14px | 14px |
| Caption | 12px | 12px |

These are target values, not rigid dimensions.

Use responsive typography where appropriate.

### 7.3 Font Weights

- 400: Normal body text.
- 500: Labels and navigation.
- 600: Card headings and emphasized text.
- 700: Major headings.

### 7.4 Line Height

- Headings: Approximately 1.2 to 1.3.
- Body text: Approximately 1.5 to 1.7.
- Supporting text: Approximately 1.4 to 1.6.

Maintain readable line lengths.

Avoid excessive uppercase text.

---

## 8. Spacing and Layout

### 8.1 Spacing Scale

Use a consistent four-pixel spacing foundation.

Preferred values:

    4
    8
    12
    16
    20
    24
    32
    40
    48
    64
    80
    96

Values are expressed in CSS pixels.

Use Tailwind spacing utilities consistently.

### 8.2 Public Website Container

Proposed maximum content width:

    1280px

Horizontal page padding:

- Mobile: 16px.
- Tablet: 24px.
- Desktop: 32px.

Keep the homepage content visually centered.

Background sections may extend to full width.

### 8.3 Section Spacing

Public section vertical padding:

- Mobile: 48px.
- Tablet: 64px.
- Desktop: 80px.

Dashboard section spacing:

- Mobile: 16px.
- Desktop: 24px.

Avoid unnecessarily large gaps in data-dense pages.

### 8.4 Border Radius

| Component | Radius |
|---|---|
| Buttons | 8px |
| Inputs | 8px |
| Cards | 12px |
| Dialogs | 16px |
| Large visual panels | 16px |
| Avatars | Full |
| Status badges | Full or consistent rounded style |

Use a centralized base radius token.

### 8.5 Shadows

Use subtle shadows.

Prefer borders and surface contrast for dashboard cards.

Dark mode must not depend on heavy black shadows
to distinguish every surface.

### 8.6 Responsive Breakpoints

Proposed breakpoint conventions:

| Name | Width |
|---|---:|
| Base | Below 640px |
| sm | 640px |
| md | 768px |
| lg | 1024px |
| xl | 1280px |
| 2xl | 1536px |

Use mobile-first responsive layouts.

Breakpoints should respond to content needs rather
than specific device brands.

---

## 9. Public Website Layout

### 9.1 Required Public Pages

| Route | Purpose |
|---|---|
| / | Homepage |
| /about-us | About Us |
| /services | Collection services |
| /waste-categories | Available waste categories |
| /login | Authentication |
| /register | Customer registration |
| /privacy-policy | Privacy information |
| /terms-and-conditions | Terms of service |

About and legal route names are proposed.

Keep all public informational pages accessible
without authentication.

### 9.2 Navbar

Desktop navbar must include:

- Brand logo and name.
- Home.
- About Us.
- Services.
- Categories.
- Appearance controls.
- Authentication actions.

Unauthenticated state:

- Login.
- Register.

Authenticated state:

- Dashboard.
- User avatar.
- Profile dropdown.
- Logout.

Dashboard links must follow the current user's role.

Mobile navbar:

- Logo.
- Compact appearance controls.
- Menu trigger.
- Accessible navigation drawer.

Use a clear active navigation state.

Sticky navigation is permitted when it does not
obstruct page content or keyboard focus.

### 9.3 Footer

Include:

- Logo and short platform description.
- Important public navigation links.
- Active waste category links.
- Company contact information.
- Approved social media links.
- Privacy Policy.
- Terms and Conditions.
- Copyright notice.

Waste category links must use actual active categories.

Do not invent company addresses, phone numbers,
email addresses, or social media accounts.

Use the current X logo instead of the old Twitter
bird when an X link is included.

---

## 10. Homepage Design

### 10.1 Hero Section

Use a professional, environmentally inspired hero.

Required content:

- Clear main heading.
- Supporting description.
- Relevant banner image or illustration.
- Request Waste Pickup button.
- Explore Services button.

Proposed heading:

    A cleaner tomorrow starts today.

Proposed supporting text:

    Schedule convenient waste collection, track your
    requests, and contribute to responsible recycling.

Primary CTA:

    Request Waste Pickup

Secondary CTA:

    Explore Services

Request CTA behavior:

- Guest: Redirect to Login with a safe return path.
- Customer: Open /dashboard/request-pickup.
- Operator or Admin: Provide appropriate dashboard
  navigation instead of a customer-only request form.

Explore Services:

    /services

### 10.2 Dynamic Waste Categories

Use:

    GET /api/v1/categories

Display:

- Category image.
- Category name.
- Short description.
- Learn More action.

Only active categories may appear.

Use equal-height category cards.

### 10.3 Why Choose Us

Suggested content:

- Convenient pickup scheduling.
- Transparent collection pricing.
- Request tracking.
- Responsible waste processing.

Do not claim environmental certifications,
guarantees, or capabilities that do not exist.

### 10.4 How It Works

Present the collection process in a visual sequence:

1. Submit collection request.
2. Admin approves and assigns an operator.
3. Operator schedules and collects waste.
4. Customer pays the finalized collection fee.
5. Operator records sorting and recycling.
6. Collection request is completed.

Use the actual approved business workflow.

### 10.5 Recycling Awareness

Explain responsible waste separation and recycling.

Use informative illustrations and short educational content.

### 10.6 Environmental Impact

First proposed additional homepage section.

Use:

    GET /api/v1/analytics/public

Show only approved aggregate statistics.

Do not hardcode environmental impact numbers.

Do not claim measured carbon savings unless reliable
calculation and supporting data exist.

### 10.7 Frequently Asked Questions

Second proposed additional homepage section.

Include questions concerning:

- Accepted waste.
- Pickup scheduling.
- Estimated and final collection fees.
- Payment.
- Cancellation.
- Recycling.

Use an accessible accordion.

Answers must follow BUSINESS_RULES.md.

### 10.8 Final Call to Action

An optional closing CTA may encourage visitors to
request waste collection.

Avoid unnecessary duplicated page sections.

---

## 11. Services and Waste Category Pages

### 11.1 Services Page

Route:

    /services

Display available services using active waste categories
retrieved from the backend.

Each service card includes:

- Image or icon.
- Service or category name.
- Description.
- Request Pickup action.

Do not create a separate frontend service inventory
that duplicates category master data.

### 11.2 Waste Categories Page

Route:

    /waste-categories

Each category card includes:

- Category name.
- Category image.
- Description.
- Accepted waste examples.
- Collection price per kilogram when available.
- Learn More.
- Request Pickup.

Use a detail dialog or accessible detail section.

Display missing pricing information as unavailable.

Never display an unknown price as free.

### 11.3 Image Consistency

Proposed category image ratio:

    4:3

Use consistent image dimensions and object-fit behavior.

Do not stretch images.

Provide meaningful alternative text.

---

## 12. Authentication Page Design

### 12.1 Login Page

Required inputs:

- Email.
- Password.

Required actions:

- Sign In.
- Continue with Google.
- Navigate to Register.

Include:

- Password visibility toggle.
- Accessible form labels.
- Loading state.
- Authentication errors.
- Appropriate brand identity.

Do not expose role selection during authentication.

### 12.2 Registration Page

Required inputs:

- Full name.
- Email.
- Phone number.
- Password.

Public registration always creates a Customer.

Do not include Admin or Operator registration options.

Use the approved password security requirements.

Display field-specific validation messages.

### 12.3 Authentication Navigation

After successful authentication:

| Role | Destination |
|---|---|
| customer | /dashboard |
| operator | /operator/dashboard |
| admin | /admin/dashboard |

Use authoritative account information.

Handle inactive accounts and required password changes.

### 12.4 Profile Completion

Google users with missing required information must
receive a clear profile-completion prompt.

Do not block unrelated permitted customer dashboard
operations solely because phone information is missing.

Block request creation until required profile information
has been completed.

### 12.5 Temporary Operator Password

Display a dedicated restricted password-change experience
when the backend reports PASSWORD_CHANGE_REQUIRED.

Do not expose normal operator business controls
before required account security actions are completed.

Use only the approved Better Auth workflow.

---

## 13. Shared Dashboard Design

### 13.1 Dashboard Shell

All three dashboards must use a shared visual foundation.

Components:

- Responsive sidebar.
- Dashboard header.
- Breadcrumb navigation where appropriate.
- Page title and description.
- Main content area.
- Notification control.
- Appearance controls.
- User profile dropdown.

Dashboard content must occupy the available workspace.

Do not constrain dashboard tables to a narrow
public website content width.

### 13.2 Sidebar Dimensions

Proposed dimensions:

- Expanded desktop sidebar: 256px.
- Collapsed desktop sidebar: 72px.

Desktop:

- Persistent sidebar.
- Optional collapse action.

Tablet:

- Collapsed sidebar or drawer based on available space.

Mobile:

- Off-canvas navigation drawer.
- Accessible close action.
- Focus management.

Collapsed icon-only items must have accessible labels
and useful tooltips.

### 13.3 Dashboard Header

Include:

- Sidebar trigger where applicable.
- Page context or breadcrumbs.
- Appearance controls.
- Notification unread count.
- User avatar and profile menu.

Keep header actions compact on small screens.

### 13.4 Navigation Security

Show role-appropriate navigation only.

Use the current authoritative application role.

Do not show unauthorized actions simply because
the relevant component exists.

Backend authorization remains mandatory.

### 13.5 Dashboard Cards

Use consistent summary cards.

Each card should contain:

- Metric label.
- Value.
- Relevant icon.
- Optional explanation or comparison.

Do not invent percentage changes.

A comparison indicator requires actual comparison data.

Use responsive card grids.

---

## 14. Customer Dashboard

### 14.1 Sidebar Navigation

| Label | Route |
|---|---|
| Overview | /dashboard |
| Request Pickup | /dashboard/request-pickup |
| My Requests | /dashboard/requests |
| Payments | /dashboard/payments |
| My Profile | /dashboard/profile |

Provide access to the customer AI assistant.

The chatbot may use a shared dashboard panel or launcher.

### 14.2 Dashboard Overview

Use:

    GET /api/v1/customer/dashboard

Required summary cards:

- Total Requests.
- Pending Requests.
- Scheduled Pickups.
- Completed Collections.
- Total Waste Collected.
- Total Amount Paid.

Additional content:

- Recent requests.
- Request status distribution.
- Request pickup CTA.

All information must belong to the authenticated customer.

### 14.3 Multi-Step Collection Request Form

Route:

    /dashboard/request-pickup

Use a five-step wizard.

Step 1: Select Waste Categories

- Display active categories.
- Support multiple selections.
- Require at least one category.

Step 2: Waste Information

For each selected category:

- Estimated weight in kilograms.
- Optional description.
- Optional waste image.

Step 3: Pickup Information

- Pickup address.
- Active service area.
- Preferred date.
- Preferred time slot.
- Optional instructions.

Step 4: Review

Display:

- Selected categories.
- Estimated quantities.
- Current applicable unit prices.
- Category subtotals.
- Backend-calculated estimated fee.
- Pickup address.
- Preferred schedule.

Retrieve the authoritative backend quote.

Step 5: Submit

- Show confirmation summary.
- Disable duplicate submissions.
- Submit with an idempotency key.
- Display submission progress.
- Show the generated request number.
- Provide navigation to request details.

### 14.4 Wizard Behavior

- Show current step.
- Preserve entered data when navigating backward.
- Validate the current step before continuing.
- Prevent invalid final submission.
- Support mobile screens.
- Clearly distinguish required and optional fields.

Do not persist private draft addresses or waste images
in unrestricted browser storage by default.

If category prices change:

- Display the updated quote.
- Explain the difference.
- Require customer confirmation.

### 14.5 My Requests Page

Provide:

- Request number search.
- Request status filter.
- Date sorting.
- Pagination.
- Status labels.
- Request detail action.

Use backend-driven list queries.

### 14.6 Request Detail Page

Display:

- Request number.
- Request status.
- Payment status.
- Selected waste categories.
- Estimated and actual quantities.
- Pickup address.
- Preferred schedule.
- Confirmed schedule.
- Assigned operator information.
- Estimated fee.
- Final fee.
- Collection notes.
- Authorized collection proof.
- Recycling summary.
- Status history.

Show Cancel Request only when permitted.

Show Pay Now, Retry Payment, or Resume Payment
according to backend capabilities.

### 14.7 Payment History

Display:

- Collection request number.
- Transaction identifier.
- Amount.
- Payment method.
- Payment date.
- Payment status.
- View Details action.

Distinguish pending, failed, and verified successful
payment attempts.

A cancelled payment attempt does not mean the
collection request is cancelled.

### 14.8 Profile

Display:

- Profile image.
- Full name.
- Email.
- Phone number.

Allow only approved editable fields.

Email is read-only under the initial scope.

Do not expose role or account activation controls.

---

## 15. Operator Dashboard

### 15.1 Sidebar Navigation

| Label | Route |
|---|---|
| Overview | /operator/dashboard |
| Assigned Requests | /operator/requests |
| Recycling | /operator/recycling |
| My Profile | /operator/profile |

The profile route is a proposed supporting route.

### 15.2 Overview

Use:

    GET /api/v1/operator/dashboard

Summary cards:

- Total Assigned Requests.
- New Assigned Requests.
- Scheduled Pickups.
- Collected Requests.
- Completed Requests.
- Total Collected Weight.

Charts:

- Monthly waste collection.
- Waste category distribution.
- Request status distribution.

Show recent assigned collection requests.

### 15.3 Assigned Requests

Display:

- Request number.
- Customer name.
- Pickup address.
- Preferred date.
- Selected categories.
- Estimated quantities.
- Request status.
- View Details action.

Provide approved search, filtering, sorting, and pagination.

### 15.4 Scheduling Interface

Allow assigned eligible operators to:

- Confirm pickup date.
- Confirm pickup time.
- Reschedule before collection starts.

Display preferred and confirmed schedules separately.

Require replacement operators to confirm the schedule
when an already scheduled request is reassigned.

### 15.5 Start Collection

Provide a Start Collection action when permitted.

Show a confirmation explaining that cancellation,
reassignment, and rescheduling will become unavailable.

After collection starts:

- Display a collection-started indicator.
- Preserve the underlying SCHEDULED request status.
- Enable eligible actual collection recording.

Do not introduce an additional backend request status.

### 15.6 Actual Collection Form

Display one row or responsive card per selected
waste item.

For each item:

- Category name.
- Estimated weight.
- Actual weight input.
- Saved collection price.
- Calculated subtotal preview.

Optional inputs:

- Collection proof image.
- Collection notes.

Required:

- Collection date.

Saved prices must be read-only.

The final payable amount is calculated by the backend.

Any frontend calculation is a preview only.

### 15.7 Recycling Interface

Display assigned paid requests.

For each selected waste item:

- Actual collected weight.
- Recyclable weight input.
- Non-recyclable weight input.
- Optional active recycling center.
- Processing notes.
- Processing status.

Display live validation:

    Recyclable + Non-Recyclable = Actual Collected Weight

Actual collected weight must remain read-only.

### 15.8 Completion Interface

Display category processing progress.

Example:

    2 of 3 waste categories processed

Enable completion only when backend capabilities
and business conditions permit.

Do not mark unpaid or partially processed requests
as completed.

---

## 16. Admin Dashboard

### 16.1 Sidebar Navigation

| Label | Route |
|---|---|
| Overview | /admin/dashboard |
| Waste Categories | /admin/categories |
| Operators | /admin/operators |
| Service Areas | /admin/areas |
| Collection Requests | /admin/requests |
| Recycling Centers | /admin/recycling-centers |
| My Profile | /admin/profile |

Recycling center and profile routes are proposed
supporting routes.

Payment monitoring may initially be integrated into
administrative collection request details.

### 16.2 Dashboard Overview

Use:

    GET /api/v1/admin/dashboard

Required summary cards:

- Total Customers.
- Total Operators.
- Total Collection Requests.
- Pending Requests.
- Scheduled Pickups.
- Completed Requests.
- Total Waste Collected.
- Total Recycled Waste.
- Total Revenue.

Required charts:

- Monthly collection requests.
- Monthly revenue.
- Waste category distribution.
- Recyclable versus non-recyclable waste.
- Request status distribution.

Additional challenge analytics:

- Monthly actual waste collection.
- Area-wise collection statistics.
- Recycling center performance.

Use actual database aggregation results.

Do not use unverified financial or environmental claims.

### 16.3 Waste Category Management

Display:

- Category image.
- Name.
- Description.
- Accepted waste examples.
- Price per kilogram.
- Active or inactive status.
- Authorized actions.

Provide create, update, activate, deactivate, and
eligible delete operations.

Category image upload is mandatory.

Show a warning explaining that price changes apply
only to new collection requests.

### 16.4 Operator Management

Display:

- Operator profile image or initials.
- Name.
- Email.
- Phone number.
- Account status.
- Assigned request information.
- Authorized actions.

Operator creation form:

- Full name.
- Email.
- Phone number.
- Temporary password.

Never display stored passwords.

Show appropriate reasons when deactivation or
deletion is unavailable.

### 16.5 Service Area Management

Display:

- Area name.
- City or district.
- Description.
- Active or inactive status.
- Authorized actions.

Allow eligible create, update, activate, deactivate,
and delete operations.

### 16.6 Collection Request Management

Display:

- Request number.
- Customer name.
- Assigned operator.
- Request status.
- Payment status.
- Date.
- Estimated fee.
- Final fee.
- Authorized actions.

Support advanced search, sorting, filtering,
and pagination.

### 16.7 Approval and Assignment

Use an accessible approval dialog.

Display:

- Request summary.
- Customer information.
- Selected categories.
- Estimated quantities.
- Active operator selection.

Confirm approval and assignment as one business action.

### 16.8 Rejection and Reassignment

Rejection requires a reason.

Admin cancellation requires a reason.

Reassignment requires a valid replacement operator.

Reassignment is available only before collection starts.

Use confirmation dialogs and display relevant
business consequences.

### 16.9 Recycling Center Management

Provide the approved simple master-data interface.

Display:

- Center name.
- Address.
- City or district.
- Optional contact information.
- Active or inactive status.
- Authorized actions.

Do not introduce unnecessary transportation or
recycling batch management interfaces.

### 16.10 Administrative Restrictions

Do not expose controls allowing Admin to:

- Manually mark payments as successful.
- Arbitrarily change finalized fees.
- Record actual collection as an operator.
- Bypass recycling validation.
- Reopen terminal requests.
- Impersonate other users.

---

## 17. Reusable Component Standards

### 17.1 Button Variants

Use consistent variants:

- Primary.
- Secondary.
- Outline.
- Ghost.
- Destructive.
- Link.

Primary buttons represent the main page action.

Destructive buttons represent irreversible or
high-consequence actions.

Do not use destructive styling for ordinary navigation.

### 17.2 Button Sizes

Proposed heights:

- Small: 32px.
- Default: 40px.
- Large: 48px.
- Icon button: 40px by 40px.

Important mobile controls should target at least
44px of usable touch area where practical.

Provide visible keyboard focus states.

### 17.3 Form Controls

Use:

- Input.
- Textarea.
- Select.
- Checkbox.
- Radio group.
- Calendar or date picker.
- Searchable combobox when appropriate.

All inputs must have accessible labels.

Do not use placeholders as the only field labels.

### 17.4 Cards

Use consistent:

- Border radius.
- Internal padding.
- Heading treatment.
- Image ratios.
- Action alignment.

Avoid unnecessary nesting of cards within cards.

### 17.5 Dialogs

Use dialogs for:

- Confirmation.
- Short forms.
- Quick details.
- Destructive actions.

Use full pages for complex multi-step workflows.

Dialogs must:

- Manage keyboard focus.
- Have accessible titles.
- Support appropriate dismissal.
- Restore focus after closing.
- Work on mobile screens.

### 17.6 Toasts

Use toast notifications for:

- Successful operations.
- Recoverable failures.
- Brief informational messages.

Do not rely exclusively on toasts for critical
payment results or form errors.

### 17.7 Icon System

Use Lucide React consistently.

Preferred sizes:

- Inline: 16px.
- Standard: 20px.
- Prominent: 24px.

Use recognizable icons.

Icon-only buttons require accessible names.

Decorative icons should not create redundant
screen reader announcements.

---

## 18. Status Badge System

### 18.1 Request Statuses

| API Status | Display Label | Semantic Color |
|---|---|---|
| REQUESTED | Requested | Warning |
| APPROVED | Approved | Info |
| REJECTED | Rejected | Destructive |
| SCHEDULED | Scheduled | Info |
| COLLECTED | Collected | Info |
| AWAITING_PAYMENT | Awaiting Payment | Warning |
| PAID | Paid | Success |
| COMPLETED | Completed | Success |
| CANCELLED | Cancelled | Neutral |

Do not create new API status values for visual styling.

### 18.2 Payment Statuses

| API Status | Display Label | Semantic Color |
|---|---|---|
| UNPAID | Unpaid | Warning |
| PENDING | Payment Pending | Info |
| PAID | Paid | Success |
| FAILED | Failed | Destructive |

For verified cancellation outcomes, display suitable
attempt details without introducing another payment
status enumeration.

### 18.3 Processing Statuses

| API Status | Display Label | Semantic Color |
|---|---|---|
| PENDING | Pending | Warning |
| PROCESSED | Processed | Success |

### 18.4 Account and Master Data Status

| State | Label | Semantic Color |
|---|---|---|
| isActive = true | Active | Success |
| isActive = false | Inactive | Neutral |

### 18.5 Status Component Rules

Use a centralized StatusBadge component.

Require the correct status domain:

- Request.
- Payment.
- Processing.
- Account.

Do not confuse identical enum values from different
status domains.

Status colors must remain consistent across all
accent themes.

---

## 19. Data Table Guidelines

### 19.1 Table Layout

Use reusable table components.

Include where relevant:

- Column headers.
- Search.
- Filters.
- Sorting.
- Pagination.
- Row actions.
- Empty state.
- Loading state.

### 19.2 Server-Side Pagination

Use API pagination metadata.

Default page size:

    10

Proposed page-size options:

    10
    20
    50
    100

Do not load every record into the frontend merely
to implement local pagination.

### 19.3 Search and Filters

Proposed search debounce:

    350 milliseconds

Reset page to 1 when relevant search or filter values
change.

Cancel obsolete network requests where practical.

Use only documented API sorting and filter parameters.

### 19.4 Mobile Data Presentation

On narrow screens:

- Prioritize essential columns.
- Provide responsive record cards where practical.
- Move secondary information into detail views.
- Provide accessible row actions.

Avoid page-level horizontal scrolling.

A local scrollable table region may be used when
tabular relationships cannot reasonably be preserved
in a stacked layout.

Never hide a required action without providing
an accessible alternative.

---

## 20. Charts and Analytics

### 20.1 Chart Types

| Metric | Preferred Chart |
|---|---|
| Monthly requests | Bar chart |
| Monthly revenue | Line or area chart |
| Monthly collection weight | Bar chart |
| Waste category distribution | Donut or horizontal bar |
| Recyclable versus non-recyclable | Donut or stacked bar |
| Request status distribution | Horizontal bar |
| Area-wise collections | Horizontal bar |
| Recycling center performance | Horizontal bar |

### 20.2 Chart Color Tokens

Use separate chart color variables.

Proposed categorical palette:

| Token | Light | Dark |
|---|---|---|
| chart-1 | #0F766E | #5EEAD4 |
| chart-2 | #1D4ED8 | #93C5FD |
| chart-3 | #B45309 | #FCD34D |
| chart-4 | #7E22CE | #D8B4FE |
| chart-5 | #BE185D | #F9A8D4 |
| chart-6 | #475569 | #CBD5E1 |

For a single-series chart, the current primary accent
may be used.

For multi-series charts, preserve meaningful distinct
colors and consistent category mappings.

Request-status charts should follow semantic status colors.

Do not rely on color alone to distinguish data series.

Use labels, legends, patterns, or other alternatives.

### 20.3 Theme Compatibility

Charts must respond to appearance changes.

Theme:

- Axis labels.
- Grid lines.
- Tooltip backgrounds.
- Tooltip foregrounds.
- Legends.
- Chart borders.

Do not hardcode white tooltip backgrounds in dark mode.

### 20.4 Reporting Period

Use the reporting options in API_CONTRACTS.md.

Supported periods:

- 3 months.
- 6 months.
- 12 months.

Default:

    6 months

Summary cards remain all-time metrics unless the
API contract explicitly changes.

### 20.5 Data Accuracy

All chart values must come from authorized API responses.

Do not invent chart series or percentage changes.

Use actual collected quantities instead of estimates.

Revenue must represent verified canonical payments.

Show processed recyclable quantities accurately
without claiming independently verified recycling output.

### 20.6 Accessible Charts

Provide:

- Readable title.
- Units.
- Meaningful legends.
- Accessible summary or tabular alternative.
- Responsive dimensions.

Charts must remain understandable without hover alone.

---

## 21. Form and Input Validation

### 21.1 Form Management

Use React Hook Form with Zod where appropriate.

Frontend validation improves usability.

Backend validation remains authoritative.

### 21.2 Validation Feedback

Display errors:

- Near the related input.
- In readable text.
- With an accessible error association.

Focus the first invalid field after failed submission
where practical.

### 21.3 Required Fields

Clearly identify required and optional fields.

Do not rely only on a red asterisk.

### 21.4 Financial Inputs

Users enter monetary values in BDT.

Convert to integer poisha for the application API.

Example:

    BDT 15.50 -> 1550 poisha

Use decimal-safe conversion.

### 21.5 Weight Inputs

Users enter weight in kilograms.

Convert to integer grams before submission.

Example:

    12.5 kg -> 12500 grams

Support up to three decimal places.

Do not silently round unsupported input precision.

### 21.6 Image Inputs

Support:

- JPEG.
- PNG.
- WebP.

Maximum proposed file size:

    5242880 bytes

Display:

- File selection.
- Image preview.
- Upload progress or loading state.
- Validation errors.
- Remove or replace action.

Category images are required.

Other supported uploads remain optional.

The exact upload validation must follow SECURITY.md.

### 21.7 Submission Protection

- Disable conflicting duplicate submissions.
- Display pending operation feedback.
- Preserve relevant form input on recoverable failure.
- Use idempotency keys where required.
- Do not report success before backend confirmation.

---

## 22. Payment User Experience

### 22.1 Payment Initiation

Show Pay Now only when payment is eligible.

Display:

- Request number.
- Final collection fee.
- Currency.
- Payment status.
- Payment gateway information.

Do not allow the customer to modify the payable amount.

Redirect using the validated URL returned by the backend.

### 22.2 Payment Result Routes

    /payment/success
    /payment/failed
    /payment/cancelled
    /payment/pending

### 22.3 Verified Success

Display:

- Payment successful heading.
- Verified amount.
- Transaction reference.
- Related request number.
- View Request action.
- View Payment History action.

Only display verified success after receiving
authoritative backend confirmation.

### 22.4 Failed Payment

Display:

- Clear failure message.
- Relevant safe failure information.
- Retry action when eligible.
- Return to Request action.

### 22.5 Cancelled Payment

Explain that the payment attempt was cancelled.

Do not imply that the collection request was cancelled.

Allow safe payment retry when permitted.

### 22.6 Pending Payment

Explain that verification or reconciliation is incomplete.

Use bounded status polling according to API_CONTRACTS.md.

Provide a manual refresh action.

Do not encourage repeated competing payment sessions.

### 22.7 Payment Security

Do not collect card details in ordinary application forms.

Do not trust URL parameters or result route names as
proof of payment.

Use protected ownership-scoped payment APIs.

---

## 23. AI Chatbot Design

### 23.1 Chatbot Name

Proposed display name:

    Eco Assistant

Label the assistant as AI-powered.

### 23.2 Access

Initial chatbot access:

    Authenticated Customer

Do not expose private AI operations to unauthorized users.

### 23.3 Interface

Use a responsive chatbot panel.

Desktop:

- Floating launcher.
- Accessible chat panel.

Mobile:

- Full-screen or appropriately sized drawer.

The launcher must not cover important form actions,
navigation, or payment controls.

### 23.4 Chat Components

Include:

- Assistant heading.
- AI disclosure.
- Conversation area.
- User message bubbles.
- Assistant message bubbles.
- Message input.
- Send button.
- Loading indicator.
- Error state.
- Optional clear-conversation action.

### 23.5 Suggested Prompts

Examples:

- What waste categories are accepted?
- How is plastic recycled?
- How do I request a pickup?
- How can I reduce household waste?

### 23.6 Message Handling

Support multiple consecutive conversation messages.

Display multiline text appropriately.

Auto-scroll when appropriate without disrupting a user
who is reading earlier messages.

Do not render unsanitized HTML.

Do not execute AI-generated instructions or code.

### 23.7 Chatbot Restrictions

The chatbot must not claim access to:

- Private collection records.
- Customer payment records.
- Operator assignments.
- Platform statistics.

The chatbot cannot perform privileged workflow actions.

Use the existing:

    POST /api/v1/ai/chat

No image classification or image generation is required.

Persistent chatbot history is not required.

---

## 24. In-App Notifications

### 24.1 Notification Control

Display a bell icon in authenticated dashboard headers.

Show the authoritative unread count.

Provide an accessible notification dropdown or drawer.

### 24.2 Notification Items

Display:

- Relevant icon.
- Title.
- Message.
- Timestamp.
- Read or unread state.
- Related resource navigation when permitted.

### 24.3 Notification Actions

Support:

- View notifications.
- Mark individual notification as read.
- Mark all notifications as read.

Use the documented notification APIs.

### 24.4 Notification Refresh

Normal API refetching is sufficient.

Use bounded polling or refetch-on-focus where appropriate.

WebSocket infrastructure is not required.

Do not assume independent browser sessions receive
instant cache invalidation.

---

## 25. Loading States

UI-STATE-01:

Every asynchronous page or operation must provide an
appropriate loading state.

Required contexts:

- Initial application loading.
- Authentication resolution.
- Dashboard data.
- Category listings.
- Data tables.
- Form submission.
- Image upload.
- Payment processing.
- AI responses.

Use layout-matching skeletons for page data.

Use button-level loading indicators for mutations.

Avoid showing false zero statistics during loading.

Do not display private content before authentication
and account eligibility are resolved.

---

## 26. Empty States

Provide meaningful empty states.

Examples:

No requests:

    You have not submitted a collection request yet.

No assigned requests:

    No collection requests are currently assigned to you.

No payment history:

    Your payment history will appear here after payment attempts.

No search results:

    No records match your current filters.

No notifications:

    You're all caught up.

Provide a relevant next action where appropriate.

Do not substitute invented demonstration data.

---

## 27. Error Pages and Error Feedback

### 27.1 Required Error Experiences

Provide:

- Custom 404 page.
- Custom 500 error experience.
- Unauthorized page.
- Access Denied page.

### 27.2 Next.js Integration

Use App Router error handling conventions.

Proposed files:

    src/app/not-found.tsx
    src/app/error.tsx
    src/app/global-error.tsx

Proposed supporting routes:

    /unauthorized
    /access-denied

Verify actual framework behavior during implementation.

Do not assume a visually rendered error page always
sets the corresponding HTTP status automatically.

### 27.3 Error Messages

Use clear user-friendly messages.

Map application error codes into meaningful guidance.

Do not expose stack traces or internal service details.

### 27.4 Authentication Errors

401:

- Attempt approved authentication recovery.
- Redirect to Login when required.

403:

- Show Access Denied or required account action.

404:

- Show resource unavailable or not found.

409:

- Explain the business conflict.
- Refresh relevant resource information.

422:

- Show validation feedback.

429:

- Explain the request limit.
- Respect retry timing.

503:

- Show a temporary service-unavailable message.

---

## 28. Responsive Design

### 28.1 Supported Screen Sizes

Test representative viewport widths:

    320px
    375px
    390px
    768px
    1024px
    1280px
    1440px
    1920px

### 28.2 Public Website

Mobile:

- Single-column hero.
- Stacked CTA buttons where necessary.
- One or two category cards per row.
- Mobile navigation drawer.

Tablet:

- Two-column layouts when suitable.
- Two or three category cards per row.

Desktop:

- Two-column hero.
- Multi-column category grids.
- Expanded navigation.

### 28.3 Dashboards

Mobile:

- Drawer sidebar.
- Responsive summary cards.
- Stacked forms.
- Responsive data presentation.

Tablet:

- Collapsible navigation.
- Two or three summary cards per row.

Desktop:

- Expanded or collapsed sidebar.
- Multi-column summary cards.
- Responsive chart grid.
- Full available content width.

### 28.4 Layout Integrity

Prevent:

- Page-level horizontal overflow.
- Overlapping controls.
- Clipped dialogs.
- Unreadable text.
- Off-screen primary actions.
- Broken image layouts.
- Excessive content shifting.

Handle long names, addresses, request numbers,
and transaction identifiers gracefully.

---

## 29. Accessibility

### 29.1 Target Standard

Target WCAG 2.2 Level AA.

The application must be tested before claiming
accessibility conformance.

### 29.2 Color Contrast

Minimum targets for applicable content:

- Normal text: 4.5:1.
- Large text: 3:1.
- Relevant interactive boundaries and graphics: 3:1.

Verify contrast across all approved theme combinations.

Semantic status text must remain readable in both modes.

### 29.3 Keyboard Navigation

Support keyboard access to:

- Navigation.
- Forms.
- Dropdown menus.
- Dialogs.
- Theme controls.
- Tables.
- Notification panels.
- Chatbot controls.

Provide visible focus indicators.

Do not remove outlines without an accessible replacement.

### 29.4 Screen Reader Support

Use:

- Semantic HTML.
- Logical heading hierarchy.
- Form labels.
- Accessible button names.
- Appropriate ARIA attributes.
- Meaningful image alternative text.
- Relevant live-region announcements.

Use native semantics before adding unnecessary ARIA.

### 29.5 Motion Preferences

Respect prefers-reduced-motion.

Reduce or disable non-essential animations when
requested by the operating system.

### 29.6 Touch Targets

Aim for at least 44px usable touch areas for important
mobile controls.

Meet applicable WCAG target-size requirements.

### 29.7 Zoom and Reflow

Ensure content remains usable with increased text size
and browser zoom.

Avoid fixed layouts that depend on one exact screen size.

### 29.8 Color Independence

Never use color as the sole indicator of:

- Error.
- Success.
- Payment status.
- Processing status.
- Current selection.
- Required action.

---

## 30. Animation Guidelines

Use Motion for subtle purposeful animations.

Suitable examples:

- Mobile sidebar transitions.
- Dialog transitions.
- Section entrances.
- Button interaction feedback.
- Chat message appearance.
- Expandable content.

Proposed timing:

| Interaction | Duration |
|---|---|
| Button feedback | 100-150ms |
| Menu and dropdown | 150-200ms |
| Dialog and drawer | 200-250ms |
| Section entrance | 250-400ms |

Prefer opacity and transform animations.

Avoid:

- Excessive parallax.
- Continuous decorative motion.
- Repeated page-entry animations.
- Distracting dashboard animations.
- Animation delays that block interaction.

Do not animate every table row or metric card
on each data refetch.

---

## 31. Image and Illustration Guidelines

Use consistent, relevant environmental imagery.

Preferred subjects:

- Household waste separation.
- Recycling materials.
- Collection workers.
- Responsible waste collection.
- Community cleanliness.
- Recycling facilities.

Use licensed, original, or appropriately permitted imagery.

Do not use unrelated stock photographs merely to
fill empty layout space.

Public illustrations should work in both themes.

Use Next.js image optimization where compatible
with the approved image delivery mechanism.

Do not expose private Cloudinary assets through
an unrestricted public image optimization cache.

Use authorized private image delivery as defined
in SECURITY.md.

---

## 32. Data Formatting

### 32.1 Currency

Display BDT values using a consistent taka format.

Examples:

    ৳125.00
    ৳1,250.50

Convert integer poisha to display amounts.

Use appropriate locale-aware formatting.

### 32.2 Weight

Display waste quantities in kilograms.

Examples:

    12 kg
    12.5 kg
    0.125 kg

Use up to three decimal places when needed.

### 32.3 Date and Time

Display understandable local dates and times.

Use Asia/Dhaka for collection scheduling.

Distinguish:

- Preferred pickup date.
- Confirmed pickup date.
- Actual collection date.
- Payment date.
- Completion date.

### 32.4 Identifiers

Display request numbers consistently.

Example:

    WC-2026-000001

Provide a copy action for long transaction identifiers
where useful.

### 32.5 Missing Values

Use a suitable placeholder such as:

    Not assigned
    Not scheduled
    Not collected yet
    Not calculated

Do not convert null values into zero quantities
or zero monetary amounts.

---

## 33. Frontend Component Architecture

### 33.1 Proposed Structure

    src/
    |-- app/
    |   |-- (public)/
    |   |-- (auth)/
    |   |-- dashboard/
    |   |-- operator/
    |   |-- admin/
    |   |-- payment/
    |   |-- globals.css
    |   |-- layout.tsx
    |   |-- not-found.tsx
    |   |-- error.tsx
    |
    |-- components/
    |   |-- ui/
    |   |-- shared/
    |   |-- layout/
    |   |-- dashboard/
    |   |-- charts/
    |   |-- feedback/
    |
    |-- features/
    |   |-- auth/
    |   |-- categories/
    |   |-- collection-requests/
    |   |-- operators/
    |   |-- service-areas/
    |   |-- payments/
    |   |-- recycling/
    |   |-- notifications/
    |   |-- analytics/
    |   |-- chatbot/
    |
    |-- providers/
    |   |-- theme-provider.tsx
    |   |-- accent-provider.tsx
    |   |-- query-provider.tsx
    |
    |-- config/
    |   |-- brand.ts
    |   |-- navigation.ts
    |   |-- themes.ts
    |
    |-- lib/
        |-- api-client.ts
        |-- auth-client.ts
        |-- formatters.ts
        |-- utils.ts

This is a proposed implementation structure.

Preserve the approved architecture conventions.

Next.js route groups must not unintentionally change
the required public URLs.

### 33.2 Shared Components

Proposed reusable components:

    PageHeader
    SectionHeading
    Logo
    ModeToggle
    AccentSelector
    DashboardShell
    DashboardSidebar
    DashboardHeader
    StatCard
    StatusBadge
    DataTable
    PaginationControls
    SearchInput
    FilterToolbar
    ConfirmDialog
    EmptyState
    ErrorState
    LoadingSkeleton
    ImageUploader
    RequestTimeline
    CurrencyDisplay
    WeightDisplay
    NotificationMenu

Keep domain-specific components within their
appropriate feature folders.

### 33.3 Component Reuse

Do not duplicate complete dashboard layouts for
every role.

Use shared layout primitives with role-specific
navigation and page content.

Do not create unnecessary generic abstractions
before genuine reuse is established.

### 33.4 Server and Client Components

Prefer Server Components where suitable.

Use Client Components for:

- Theme controls.
- Interactive forms.
- Authentication hooks.
- Charts.
- Dialogs.
- Client-side data queries.
- Chatbot interaction.

Do not mark the entire application as client-only
without a justified implementation requirement.

Private rendering must remain compatible with
the approved authentication topology.

---

## 34. Frontend Security and API Integration

### 34.1 Backend Authority

The frontend must follow:

- API_CONTRACTS.md
- USER_PERMISSIONS.md
- SECURITY.md

Do not query MongoDB directly.

Do not import backend models into the frontend.

### 34.2 Action Capabilities

Use server-calculated capability fields where available.

Examples:

    canCancel
    canPay
    canRetryPayment
    canResumePayment
    canSchedule
    canStartCollection
    canRecordCollection
    canRecordRecycling
    canComplete

Capabilities are UI guidance only.

The backend must revalidate every mutation.

### 34.3 Private Data

Do not store private API responses or authentication
tokens in unrestricted persistent browser storage.

Theme preferences are non-sensitive and may persist.

Clear private caches after identity changes.

### 34.4 Safe Rendering

Render user-generated content safely.

Do not use unsanitized HTML.

Validate external link destinations.

Do not expose private environment variables.

### 34.5 Authentication State

Handle:

- Loading.
- Authenticated.
- Unauthenticated.
- Inactive account.
- Incorrect role.
- Required password change.

Do not briefly expose protected UI while resolving
the current authentication state.

---

## 35. Frontend Performance

### 35.1 Rendering

Use appropriate Next.js rendering strategies.

Avoid unnecessary rerenders.

Use client-side interactivity only where needed.

### 35.2 Images

Optimize public images.

Specify image dimensions.

Avoid unnecessary layout shifts.

Load below-the-fold images appropriately.

### 35.3 Data Fetching

Use TanStack Query with documented APIs.

Avoid duplicate requests and uncontrolled polling.

Use scoped cache invalidation.

Do not cache private information across users.

### 35.4 Bundle Size

Avoid unnecessary dependencies.

Load expensive interactive features when needed.

Do not load dashboard chart libraries on every
public page without a reason.

### 35.5 Performance Targets

Proposed targets for representative page visits:

- LCP at or below 2.5 seconds.
- INP at or below 200 milliseconds.
- CLS at or below 0.1.

Evaluate under realistic conditions.

These are performance goals, not measured results.

---

## 36. AI-Assisted UI Development Rules

AI coding assistants must:

- Read this document before implementing UI features.
- Follow the approved design tokens.
- Reuse existing components.
- Follow documented API contracts.
- Preserve role restrictions.
- Support Light, Dark, and System modes.
- Support all approved accent themes.
- Implement responsive layouts.
- Include loading, empty, and error states.
- Use accessible controls.
- Maintain consistent typography and spacing.
- Preserve user data and security requirements.

AI coding assistants must not:

- Create unrelated color palettes per page.
- Hardcode business statistics.
- Invent backend response fields.
- Add unsupported workflow statuses.
- Expose unauthorized actions.
- Replace real API integration with permanent mock data.
- Add another UI library without approval.
- Disable security controls for visual convenience.
- Remove dark mode support.
- Introduce unnecessary dependencies.
- Modify unrelated features without justification.

Temporary isolated mock data may be used during
component development and automated testing.

It must not be presented as real application data.

---

## 37. UI Acceptance Tests

| ID | Scenario | Expected Result |
|---|---|---|
| UI-T01 | Guest opens homepage | Public content accessible |
| UI-T02 | Navbar displays guest state | Login and Register available |
| UI-T03 | Navbar displays authenticated state | Dashboard and profile controls available |
| UI-T04 | Customer opens dashboard | Customer navigation only |
| UI-T05 | Operator opens dashboard | Operator navigation only |
| UI-T06 | Admin opens dashboard | Admin navigation only |
| UI-T07 | User selects Light Mode | Entire application updates |
| UI-T08 | User selects Dark Mode | Entire application updates |
| UI-T09 | User selects System Mode | Follows system appearance |
| UI-T10 | System appearance changes | System Mode updates |
| UI-T11 | User selects Blue accent | Approved accent tokens update |
| UI-T12 | User selects Emerald accent | Approved accent tokens update |
| UI-T13 | User selects Violet accent | Approved accent tokens update |
| UI-T14 | User selects Amber accent | Approved accent tokens update |
| UI-T15 | User restores Teal accent | Default accent restored |
| UI-T16 | Browser refresh | Theme preferences preserved |
| UI-T17 | Dashboard navigation | Theme preferences preserved |
| UI-T18 | Invalid stored accent | Default accent restored |
| UI-T19 | Initial dark-mode page render | No significant incorrect-theme flash |
| UI-T20 | Accent theme changes | Semantic status colors remain correct |
| UI-T21 | Charts displayed in Dark Mode | Labels and tooltips readable |
| UI-T22 | All theme combinations | Required contrast verified |
| UI-T23 | Mobile navigation opens | Accessible drawer works |
| UI-T24 | Desktop sidebar collapses | Main content adjusts |
| UI-T25 | Multi-step form moves backward | Entered values preserved |
| UI-T26 | Request form has invalid input | Field validation displayed |
| UI-T27 | Category prices change | Updated quote requires confirmation |
| UI-T28 | Request submission is pending | Duplicate submission discouraged |
| UI-T29 | Dashboard loading | Skeleton state visible |
| UI-T30 | Empty request list | Meaningful empty state visible |
| UI-T31 | API returns 500 | User-friendly error displayed |
| UI-T32 | Invalid route opened | Custom 404 experience |
| UI-T33 | Wrong role accesses dashboard | Access Denied experience |
| UI-T34 | Customer attempts late cancellation | Conflict handled appropriately |
| UI-T35 | Operator starts collection | Start indicator displayed |
| UI-T36 | Operator records actual weights | Saved prices remain read-only |
| UI-T37 | Invalid recycling quantity | Validation feedback displayed |
| UI-T38 | Recycling incomplete | Completion unavailable |
| UI-T39 | Verified payment succeeds | Confirmed result displayed |
| UI-T40 | Fake payment success URL | No false success displayed |
| UI-T41 | Payment verification pending | Pending result displayed |
| UI-T42 | Failed payment eligible for retry | Retry action available |
| UI-T43 | Notification marked as read | Unread count updated |
| UI-T44 | Chatbot sends message | Loading and response states work |
| UI-T45 | AI service fails | Recoverable error displayed |
| UI-T46 | AI output contains unsafe HTML | Safely rendered |
| UI-T47 | Invalid image uploaded | Validation error displayed |
| UI-T48 | Category image omitted | Required-field validation |
| UI-T49 | Dashboard statistics empty | Actual zero or empty results |
| UI-T50 | Page width is 320px | No unintended page overflow |
| UI-T51 | Mobile table actions | Required actions remain accessible |
| UI-T52 | Keyboard-only navigation | Interactive features usable |
| UI-T53 | Dialog closes | Focus returns appropriately |
| UI-T54 | Reduced motion enabled | Non-essential motion reduced |
| UI-T55 | User logs out | Private UI state cleared |
| UI-T56 | Account changes | Previous user's private data absent |
| UI-T57 | Monetary amount formatted | Correct BDT display |
| UI-T58 | Weight formatted | Correct kilogram display |
| UI-T59 | Missing actual quantity | Not represented as zero |
| UI-T60 | Private image retrieved | Authorized delivery enforced |

These are planned acceptance tests, not completed results.

Detailed automation belongs in TEST_CASES.md.

---

## 38. UI Design Decisions

| ID | Decision | Status |
|---|---|---|
| UI-01 | Light Mode support | Required by user |
| UI-02 | Dark Mode support | Required by user |
| UI-03 | System Mode support | Proposed |
| UI-04 | Multiple accent color themes | Selected interpretation |
| UI-05 | Ocean Teal default accent | Proposed |
| UI-06 | Five predefined accent palettes | Proposed |
| UI-07 | Browser-local theme persistence | Proposed |
| UI-08 | ShadCN UI | Proposed |
| UI-09 | Tailwind semantic CSS variables | Selected |
| UI-10 | next-themes appearance management | Proposed |
| UI-11 | Independent accent provider | Proposed |
| UI-12 | Fixed semantic status colors | Selected |
| UI-13 | Geist Sans and Geist Mono | Proposed |
| UI-14 | Shared dashboard shell | Selected |
| UI-15 | Responsive collapsible sidebar | Selected |
| UI-16 | Five-step customer request form | Required |
| UI-17 | Backend-driven tables | Selected |
| UI-18 | Recharts analytics | Selected |
| UI-19 | WCAG 2.2 AA accessibility target | Proposed |
| UI-20 | Reduced-motion support | Selected |
| UI-21 | English initial interface language | Proposed |
| UI-22 | EcoCycle working brand name | Proposed |
| UI-23 | Eco Assistant chatbot name | Proposed |
| UI-24 | Environment impact and FAQ sections | Proposed |
| UI-25 | No new backend theme API | Proposed |
| UI-26 | Frontend canonical UI documentation | Proposed |

Review proposed policies in DECISIONS.md.

---

## 39. Cross-Document Alignment

### 39.1 Architecture

Add or confirm:

- Theme provider.
- Accent provider.
- ShadCN UI selection.
- Shared design tokens.
- Shared dashboard layout.

The independent frontend and backend architecture
remains unchanged.

### 39.2 Requirements

Light Mode and Dark Mode are user-requested
UI requirements.

Multiple predefined accent themes represent the
selected interpretation of the user's color request.

Confirm the final accent selection before implementation.

### 39.3 Database

No new theme preference collection is required
for browser-local appearance settings.

### 39.4 API Contracts

No new theme endpoint is required.

Existing profile APIs do not need modification.

Any future account-synchronized theme preference must
receive an explicitly approved API contract.

### 39.5 Security

Theme persistence must contain only non-sensitive values.

Theme initialization must remain compatible with CSP.

Private images must retain authorized delivery.

### 39.6 Canonical Documentation

Proposed canonical source:

    smart-waste-client/docs/UI_GUIDELINES.md

Synchronized copy:

    smart-waste-server/docs/UI_GUIDELINES.md

---

## 40. Remaining Open Decisions

1. Final brand name and logo.
2. Final company contact information.
3. Final accent palette selection.
4. Final font selection and Bengali localization scope.
5. Exact ShadCN and Tailwind configuration.
6. Final chart color accessibility verification.
7. Actual image and illustration assets.
8. Final mobile table patterns.
9. Final theme initialization and CSP integration.
10. Actual accessibility and performance test results.

Do not claim these items are complete before they
have been reviewed and verified.

---

## 41. Technical References

Next.js:

- https://nextjs.org/docs

Tailwind CSS:

- https://tailwindcss.com/docs

ShadCN UI:

- https://ui.shadcn.com/docs
- https://ui.shadcn.com/docs/theming
- https://ui.shadcn.com/docs/dark-mode/next

Theme management:

- https://github.com/pacocoursey/next-themes

Icons:

- https://lucide.dev

Charts:

- https://recharts.org

Animation:

- https://motion.dev

Accessibility:

- https://www.w3.org/TR/WCAG22/

Verify installed package versions before implementing
framework-specific configuration.

---

## 42. UI Design Acceptance Criteria

The UI specification is ready for implementation when:

- Brand identity direction is documented.
- Light and Dark Mode are supported by design.
- System Mode behavior is documented.
- Accent color themes are defined.
- Theme persistence is defined.
- Semantic status colors are independent of accent.
- Typography and spacing rules are defined.
- Public website layouts are defined.
- Required homepage sections are defined.
- All three dashboard layouts are defined.
- Forms, tables, charts, and dialogs are specified.
- Customer request workflow is specified.
- Operator collection and recycling UI is specified.
- Admin management interfaces are specified.
- Payment result experiences are specified.
- AI chatbot UI is specified.
- Notification interfaces are specified.
- Loading, empty, and error states are defined.
- Responsive behavior is documented.
- Accessibility requirements are documented.
- Security and API boundaries are preserved.
- UI acceptance tests are identified.
- AI-assisted development rules are documented.

This document defines the intended visual and
interaction design.

No UI component, theme provider, stylesheet,
accessibility test, or application page is claimed
to have been implemented or verified.

# AREA Web Frontend – Page Architecture

This document describes the structure, purpose, and behavior of the public and authenticated pages of the AREA web frontend. It serves as a reference for contributors when updating user flows, maintaining consistency, or documenting the product in the technical wiki.

---

## 1. Global Layout & Navigation

### Root Application Shell

* Defined in `src/app/layout.tsx`.
* Responsibilities:

  * Load Geist fonts.
  * Apply global CSS variables and theming.
  * Mount cross-cutting UI features (e.g. `ColorblindToggle`) available on all pages.

### Authenticated Navigation

* Authenticated pages reuse the `AreaNavigation` component.
* Provides consistent navigation between **Services**, **Area**, and **Profile**.
* Centralizes routing logic to avoid duplication and ensure UX consistency.

---

## 2. Public Pages

### Home / Landing Page

**Path:** `/`
**File:** `src/app/page.tsx`

Purpose: Present AREA as a product and drive user acquisition.

Key elements:

* Marketing-focused hero section with primary CTAs to **Login** and **Register**.
* Animated gradient background to reinforce brand identity.
* Feature highlights:

  * Supported integrations (service badges).
  * Key value propositions and differentiators.
  * High-level usage statistics.
* "How it works" section explaining the platform in three steps.
* Closing CTA with trust indicators (OAuth security, monitored hooks, execution logs).

---

### Login Page

**Path:** `/login`
**File:** `src/app/login/page.tsx`

Purpose: Authenticate existing users.

Behavior:

* Renders `LoginForm` with client-side validation powered by **zod**:

  * Valid email format.
  * Password length ≥ 8 characters.
* OAuth authentication entry point via Google:

  * Uses `startOAuthLogin("google")`.
  * Displays a loading state during redirect.
* On success: redirect to `/area`.
* On failure: inline error feedback, no navigation.
* Navigation links:

  * Back to landing page.
  * Redirect to registration for new users.

---

### Register Page

**Path:** `/register`
**File:** `src/app/register/page.tsx`

Purpose: Create a new user account.

Behavior:

* Renders `RegisterForm` with client-side validation:

  * Username: 3–20 characters, alphanumeric and underscores only.
  * Valid email format.
  * Password confirmation matching.
* Supports Google OAuth registration.
* On success: redirect to `/area`.
* Inline feedback indicates account creation progress or validation errors.
* Navigation links:

  * Back to login.
  * Back to landing page.

---

## 3. Authenticated Pages

### Services Catalog

**Path:** `/services`
**File:** `src/app/services/page.tsx`

Purpose: Manage third-party service connections.

Core logic:

* Uses `useAuth` to access the authenticated user and session token.
* Data loading pipeline:

  1. `fetchServices` retrieves available service identifiers.
  2. Results are merged with `mockServices` to enrich UI metadata (name, badge, gradient).
  3. `fetchUserServiceStatuses` overlays per-user connection state.

Features:

* Search bar filtering by:

  * Service name.
  * Category.
  * Available actions and reactions.
* Connected services are prioritized in the grid and marked with status chips.
* Instant UI updates on disconnect (optimistic state update).

Connection flow:

* "Connect a service" opens a modal with:

  * Dedicated search.
  * Service detail cards.
  * Connect / disconnect confirmations.
* OAuth-based connections show a blocking processing banner until callback completion.

Service inspection:

* Each service card exposes a detail modal:

  * Supported actions and reactions.
  * External documentation link.

---

### Area Builder (Dashboard)

**Path:** `/area`
**File:** `src/app/area/page.tsx`

Purpose: Create and manage user automations (AREAs).

Behavior:

* Main authenticated workspace.
* Finalizes OAuth handoffs using `useOAuthCallback` when redirected back from providers.
* Loads service metadata and user connection status (same strategy as Services Catalog).
* Only connected services are selectable when creating an AREA.

Dashboard features:

* Header displaying:

  * Number of created AREAs.
  * Number of active AREAs.
* Global search powered by `normalizeSearchValue`, matching:

  * Summary.
  * Services.
  * Creation date.

AREA creation flow:

* "Create area" opens a modal allowing users to:

  * Select a connected service.
  * Define action timing (start / end).
  * Enter summary and description.
  * Configure an optional execution delay.
* Submission triggers `createEventArea`.
* UI is immediately seeded with a locally generated `AreaCard` using a random gradient.

AREA listing:

* Grid of `AreaCard` components displaying:

  * Action → Reaction chain.
  * Active / inactive status.
* Clicking a card opens a detail modal with:

  * Services involved.
  * Action and reaction names.
  * Schedule and delay configuration.

Empty states:

* Guide users to connect services if none are available.
* "No results" state encourages filter reset.

---

### Profile Page

**Path:** `/profil`
**File:** `src/app/profil/page.tsx`

Purpose: Display and manage user account information.

Architecture:

* Server component retrieves session token using `getSessionToken`.
* Attempts to preload user data via `fetchAuthenticatedUser`.
* Graceful fallback in case of fetch failure.

Client-side features (`ProfileClient`):

* Displays:

  * Username.
  * Email address.
  * Session status.
  * Raw session token (inside a secure card).
* "Refresh session" action:

  * Calls `refreshSession` from `useAuth`.
  * Validates or renews credentials without a full page reload.

---

## 4. OAuth Callback Handling

### OAuth Callback Page

**Path:** `/auth/callback`
**File:** `src/app/auth/callback/page.tsx`

Purpose: Handle OAuth provider redirects.

Behavior:

* Executes `useOAuthCallback("/dashboard")`.
* Displays a blocking "Signing you in" state while tokens are exchanged.
* On success: automatic redirect once processing completes.
* On failure:

  * Displays a user-friendly error message.
  * Provides a link back to `/login`.

---

## 5. Summary

The AREA web frontend is structured around a clear separation between public marketing pages and authenticated, service-driven workflows. Shared layout components and centralized data-fetching strategies ensure consistency, maintainability, and scalability across the application, while OAuth-based integrations remain isolated and reusable across Services and Area creation flows.

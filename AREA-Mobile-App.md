# AREA Mobile App – Architecture & Overview

This document describes the AREA mobile application. The app is implemented as a lightweight Flutter client whose primary role is to authenticate users, display available services, and initiate OAuth connection flows while delegating all business logic to the backend APIs exposed through the AREA Gateway.

---

## 1. Role of the Mobile Client

The AREA mobile app is intentionally thin. It acts as a portable interface to the platform, enabling users to:

* Authenticate and manage their session.
* Browse and connect third-party services.
* Access core AREA navigation while on the go.

All business rules, automation logic, and security enforcement remain server-side.

---

## 2. Key Features

### Authentication

* Supports email/password login and registration.
* OAuth authentication via external providers (Google / Apple / Facebook).
* OAuth flows are initiated using backend-issued authorization URLs.
* Access tokens are stored securely using `flutter_secure_storage`.

---

### Service Catalog & Connections

* Fetches the list of available service providers for the authenticated user.
* Launches OAuth flows in the system browser.
* Listens for deep-link callbacks to detect OAuth completion and refresh service connection state.

---

### Navigation Shell

* Uses a single `MainShell` scaffold with bottom navigation.
* Tabs include:

  * Dashboard (placeholder)
  * AREA (automation placeholder)
  * Services
  * Profile

---

### Profile Management

* Displays basic user metadata.
* Supports user logout and session cleanup.

---

## 3. Technical Architecture

### Framework & UI

* Built with **Flutter**.
* Uses **Material 3** design system.
* Centralized theming defined in `lib/theme`.

---

### State Management

* Uses `Provider`.
* `AuthProvider` is responsible for:

  * Authentication state.
  * Token persistence.
  * Loading indicators and error propagation.

---

### Networking

* HTTP requests handled via the `http` package.
* Environment-based configuration using `flutter_dotenv`.
* Backend base URL injected via the `BASE_URL` variable.

---

### Authentication Flow

* `AuthService` abstracts:

  * Email/password authentication endpoints.
  * Generic OAuth initiation and completion.
* OAuth redirect handling:

  * Listens to deep links using `app_links`.
  * Redirect URI:

    ```
    com.example.area_mobile:/oauth2redirect
    ```

---

### Service Connection Flow

* `ServiceConnector` is responsible for service-related API calls:

  * Fetches providers via `/oauth2/providers/{userId}`.
  * Initiates OAuth via `/oauth2/authorize`.
* Service disconnection is currently stubbed and pending backend support.

---

## 4. Screens & Navigation

### Authentication Screens

* `auth/login_screen.dart`

  * Email or username + password login.
  * Google OAuth entry point.
  * Client-side validation and inline error banner.

* `auth/register_screen.dart`

  * Signup form with validation.
  * Automatic navigation into the main application shell on success.

---

### Main Application Shell

* `main_shell.dart`
* Hosts the bottom navigation and the following screens:

  * `home/home_screen.dart`

    * Dashboard placeholder.

  * `area/area_screen.dart`

    * Automation (AREA) placeholder.

  * `services/services_screen.dart`

    * List of service providers.
    * Search functionality.
    * Connect / disconnect UI.

  * `profile/profile_screen.dart`

    * User information.
    * Logout action.

---

## 5. Project Structure

```
lib/
├── main.dart          # Application entry point, Provider setup, routing
├── providers/         # AuthProvider (session state + secure storage)
├── services/          # AuthService, ServiceConnector (HTTP & OAuth helpers)
├── screens/           # UI screens (auth, services, profile, shell)
├── models/            # ServiceModel (provider metadata)
└── theme/             # Colors, typography, Material 3 theme
```

---

## 6. Setup & Local Execution

```bash
cd Mobile/area_mobile
echo "BASE_URL=http://10.0.2.2:8080/auth-service" > .env
flutter pub get
flutter run
```

Notes:

* `BASE_URL` must point to the **API Gateway**, not directly to a microservice.
* For Android emulators, `10.0.2.2` maps to the host machine.
* OAuth redirect URI is hardcoded to:

  ```
  com.example.area_mobile:/oauth2redirect
  ```

  Android and iOS configuration files must remain consistent with this value.

---

## 7. Testing & Release

* Run unit and widget tests:

  ```bash
  flutter test
  ```

* Build release artifacts:

  ```bash
  flutter build apk --release
  flutter build ios --release
  ```

---

## 8. Known Limitations & Future Work

* Service disconnection is not yet implemented.
* `ServiceConnector.disconnectService` currently throws an `UnimplementedError`.
* Requires a dedicated backend endpoint to revoke OAuth links and refresh state.

---

## 9. Summary

The AREA mobile application provides a clean, secure, and minimal client for interacting with the platform from mobile devices. By keeping the client thin and delegating all critical logic to the backend gateway and services, the architecture ensures maintainability, security, and long-term scalability across platforms.

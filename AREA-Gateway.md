# AREA Gateway – Architecture & Responsibilities

This document describes the API Gateway used in the AREA platform. The gateway acts as the single entry point for all backend traffic, enforcing security, routing, and cross-cutting concerns before requests reach internal microservices.

---

## 1. Role of the Gateway

The AREA Gateway fronts all backend services and is responsible for:

* Validating authentication tokens.
* Enforcing route-level permissions.
* Protecting internal-only endpoints.
* Routing and proxying requests to the appropriate upstream service.

The gateway centralizes security and networking concerns, allowing backend services to focus strictly on business logic.

---

## 2. Core Responsibilities

### Dynamic Service Routing

* Service definitions are loaded dynamically from:

  ```
  services-config/<service-name>/service.config.json
  ```
* Each service is exposed under a namespaced path:

  ```
  /<service-name>/<route>
  ```
* Routes are registered at startup into an in-memory registry.

---

### Authentication (JWT)

* Supports **Bearer JWT tokens** using:

  * `HS256` (shared secret)
  * `RS256` (public/private key pair)
* On successful verification, user identity and claims are injected into the request context.
* Authentication can be disabled per-route via configuration (`auth_required: false`).

---

### Permission Guard

* Routes may declare a list of required permissions.
* Incoming requests are rejected if the authenticated user lacks any required permission.
* Permissions are evaluated after authentication and before proxying.

---

### Internal-Only Route Protection

* Routes marked as `internal_only: true` require the presence of a valid:

  ```
  X-Internal-Secret
  ```
* This secret is shared between trusted backend services and never exposed to clients.

---

### Cross-Cutting Concerns

#### CORS

* Allowed origins are defined via the `ALLOWED_ORIGINS` environment variable.
* Requests from unauthorized origins are rejected early in the pipeline.

#### Logging

* Each request is logged with:

  * HTTP method and path
  * Response status code
  * Request latency
  * Authentication context (when available)

#### Header Sanitization

* Hop-by-hop headers are stripped from upstream responses to ensure protocol correctness.

---

## 3. Request Lifecycle

Each incoming request follows the same processing pipeline:

1. **Route Matching**

   * The gateway resolves the request against the route registry built from service configuration files.

2. **HTTP Method Validation**

   * Requests using unsupported HTTP verbs are rejected immediately.

3. **Middleware Chain Execution**

   * Logging
   * Internal-only guard
   * Authentication
   * Permission checks

4. **Reverse Proxy Forwarding**

   * The service namespace is stripped from the URL path:

     ```
     /<service>/<path> → /<path>
     ```
   * Standard proxy headers are injected:

     * `X-Real-IP`
     * `X-Forwarded-For`
     * `X-Forwarded-Proto`

---

## 4. Configuration

### Environment Configuration

**File:** `configs/gateway.env`

Key variables:

* `GATEWAY_PORT`
* `INTERNAL_SECRET`
* `JWT_ALGO` (`HS256` or `RS256`)
* `JWT_SECRET` (HS256)
* `JWT_PUBLIC_KEY`, `JWT_PRIVATE_KEY` (RS256)
* `REQUEST_TIMEOUT_MS`
* `LOG_LEVEL`
* `DEBUG_MODE`
* `ALLOWED_ORIGINS` (comma-separated)

---

### Service Configuration

**Location:** `services-config/<service-name>/service.config.json`

Required fields:

* `name`: Service identifier.
* `base_url`: Upstream service address.

Route definition:

* `path`: Exposed route path.
* `methods[]`: Allowed HTTP methods.
* `auth_required`: Enable or disable authentication.
* `permissions[]` (optional): Required user permissions.
* `internal_only` (optional): Restrict access to internal services only.

Example behavior:

* **Auth Service**

  * `/auth/login`: public, unauthenticated.
  * `/auth/me`: authenticated.
* **Area Service**

  * `/createEvent`: authenticated, permission-guarded.

---

## 5. Local Development & Execution

From the gateway directory:

```bash
cd Backend/Gateway
# Update configs/gateway.env and service.config.json files as needed
docker compose up -d --build

# Or run directly
go run ./cmd/gateway
```

* The gateway listens on `GATEWAY_PORT` (default: **8080**).
* Upstream services must be reachable at the `base_url` values defined in their service configurations.

---

## 6. Codebase Overview

Key directories:

* `cmd/gateway/main.go` — Application entry point and bootstrap.
* `internal/router` — HTTP router and reverse proxy implementation.
* `internal/middleware` — Authentication, permissions, internal-only guard, CORS, logging.
* `internal/registry` — In-memory registry of services and routes.
* `internal/config` — Environment loading and service configuration parsing/validation.

---

## 7. Summary

The AREA Gateway provides a secure, configurable, and extensible edge layer for the platform. By consolidating authentication, authorization, routing, and observability into a single component, it ensures consistent behavior across all backend services while keeping individual microservices lightweight and focused on domain logic.

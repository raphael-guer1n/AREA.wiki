# AREA Backend – Architecture & Local Execution

This document describes the backend architecture of the AREA platform. The backend is composed of an API Gateway and multiple Go-based microservices responsible for authentication, service metadata, and automation handling. It serves as the primary reference for understanding backend organization and running the system locally.

---

## 1. Backend Overview

The AREA backend follows a microservice architecture fronted by a centralized API Gateway. All external traffic (web and mobile clients) flows through the gateway, which enforces security and routing rules before proxying requests to internal services.

Key design principles:

* Centralized authentication and authorization.
* Strict separation of concerns between services.
* Docker-first local development and deployment.

---

## 2. Core Components

### API Gateway (`Gateway/`)

* Single entry point for all backend traffic.
* Responsibilities:

  * JWT validation and authentication enforcement.
  * Permission checks and internal-only route protection.
  * CORS handling and request logging.
  * Reverse proxying to backend services based on `service.config.json` descriptors.

---

### AuthService (`Services/AuthService/`)

* Manages user accounts and authentication.
* Features:

  * User registration and login.
  * JWT issuance and validation support.
  * OAuth2 provider integration.
* Persists user and credential data in **PostgreSQL**.

---

### ServiceService (`Services/ServiceService/`)

* Exposes metadata about supported providers and services.
* Responsibilities:

  * Provide service catalogs to web and mobile clients.
  * Expose OAuth2 configuration required to initiate provider connections.

---

### AreaService (`Services/AreaService/`)

* Handles automation-related endpoints.
* Currently exposes a minimal stub endpoint:

  * `/createEvent` — used to create automation (AREA) definitions.
* Designed to evolve toward full Action/Reaction orchestration.

---

### Service Template (`Template/`)

* Boilerplate used to scaffold new microservices.
* Includes:

  * Go service structure.
  * PostgreSQL integration.
  * Docker and Docker Compose setup.
* Ensures consistency across services.

---

## 3. Repository Structure

```
Backend/
├── Gateway/            # API Gateway (Go) and service route configs
├── Services/           # Backend microservices
│   ├── AuthService/
│   ├── ServiceService/
│   └── AreaService/
├── Template/           # Microservice starter template
├── services.yaml       # High-level service catalog
├── start-backend.sh    # Development launcher script
└── Makefile            # Aggregate helper targets
```

---

## 4. Quick Start (Docker-Based)

From the backend root directory:

```bash
cd Backend

# Optional: seed environment files if missing
# AuthService/.env.example
# ServiceService/.env.example
# AreaService/.env.example

# Launch gateway and all services
./start-backend.sh
```

Script behavior:

* Creates the shared Docker network: `area_network`.
* Ensures required `.env` files exist for each service.
* Starts AuthService and ServiceService (with PostgreSQL).
* Boots the API Gateway once upstream services are reachable.

Options:

* `--restart-db` — restart running database containers.
* `--reset-db` — stop services and remove database volumes (data loss).

Logs can be inspected using standard Docker Compose commands, for example:

```bash
docker compose -f Backend/Services/AuthService/docker-compose.yml logs -f
```

---

## 5. Running a Single Service Manually

Each microservice provides:

* `Dockerfile` and `docker-compose.yml`.
* `.env.example` file listing required environment variables.
* `Makefile` with common development targets (`run`, `test`, `docker-up`, etc.).

Example: running the AuthService alone

```bash
cd Backend/Services/AuthService
cp .env.example .env   # configure secrets and ports
docker compose up -d   # starts API + PostgreSQL on area_network
```

Defaults:

* API port: `${SERVER_PORT}` (default **8080**).
* PostgreSQL exposed on `${DB_EXTERNAL_PORT}` (default **5432**).

---

## 6. Gateway Routing Model

* External clients connect exclusively through the gateway on `GATEWAY_PORT` (default **8080**).
* All routes are namespaced by service name:

Examples:

* `/auth-service/auth/login`

* `/service-service/providers/services`

* `/area-service/createEvent`

* Route behavior is defined declaratively in:

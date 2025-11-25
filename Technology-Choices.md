# AREA - Technology Choices

This document summarizes the technological decisions for the AREA project, based on the POCs conducted across backend, database, web, and mobile.

<br>

## Backend - Go (Golang)
Final choice: Go after comparing Go, Python, and NestJS.

### Why Go
- Performance and concurrency: goroutines handle hundreds or thousands of hooks in parallel.
- Lightweight services: single compiled binary, low memory, near-instant startup.
- Built for distributed systems: strong ecosystem around containers and microservices.
- Type safety and maintainability: static typing with a simple, readable syntax.

### Why not Python
- Global Interpreter Lock limits true concurrency.
- Higher memory footprint.
- Dynamic typing increases runtime errors; better for prototypes than for a large-scale automation engine.

### Why not NestJS
- Heavier Node.js runtime and higher resource consumption.
- More boilerplate and slower startup.
- Good structure, but not optimal for a high-performance automation platform.

<br>

## Database - PostgreSQL
Final choice: PostgreSQL after comparing PostgreSQL, MongoDB, and Redis.

### Why PostgreSQL
- Relational fit for AREA: users, services, actions, reactions, and areas need integrity and joins.
- JSONB hybrid flexibility when some service configurations are semi-structured.
- Mature tooling: migrations, transactions, indexing, roles, and backups.

### Why not MongoDB
- Great for dynamic configs, but weaker for strongly connected entities.
- No native joins, risking inconsistent relationships.

### Why not Redis
- Excellent cache and queue engine.
- Not suitable as the primary database (RAM oriented, limited querying).

<br>

## Mobile - Flutter
Final choice: Flutter after comparing React Native, Flutter, and Kotlin.

### Why Flutter
- Consistent UI on iOS and Android via the Skia rendering engine.
- Near-native performance with native ARM compilation and smooth animations.
- Strong developer experience: Hot Reload, widget inspector, structured reactive patterns.
- Single codebase for both platforms saves significant time versus Kotlin.

### Why not React Native
- UI inconsistencies across platforms.
- Native bridge adds performance overhead.
- Library fragmentation issues.

### Why not Kotlin
- Android only, doubling the effort for iOS.
- Slower build times and no shared logic with future iOS versions.

<br>

## Web Frontend - Next.js (React)
Final choice: Next.js after comparing Next.js, Blazor, and Flutter Web.

### Why Next.js
- SEO and SSR/ISR support to deliver a web-first experience.
- Strong developer experience: App Router, file-based routing, and fast HMR.
- Large ecosystem: authentication (NextAuth), UI frameworks (Tailwind, Shadcn), HTTP clients (SWR, React Query).
- Easy deployments: static export, edge runtime, Vercel compatibility.

### Why not Blazor
- Heavier WebAssembly bundles and weaker SEO.
- Less mature ecosystem for the project needs.

### Why not Flutter Web
- Canvas rendering hurts SEO.
- Larger bundles and slower web performance than mobile.

<br>

## Summary
| Layer    | Final choice        | Rationale                                        |
| -------- | ------------------- | ------------------------------------------------ |
| Backend  | Go                  | Concurrency, performance, microservices          |
| Database | PostgreSQL          | Relations, integrity, JSONB                      |
| Mobile   | Flutter             | Cross-platform, consistent UI, native performance |
| Web      | Next.js (React)     | SEO, SSR, ecosystem, developer experience        |

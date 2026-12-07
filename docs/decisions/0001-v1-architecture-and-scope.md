# ADR-0001: V1 Architecture and Scope Baseline

- **Date:** 2026-12-07
- **Status:** Accepted
- **Owner:** Abhishek Mishra
- **Inputs:** Architecture Blueprint (2026-12-06) and V1 Product Brief (2026-12-07)

## Context

The initial Architecture Blueprint (6 December 2026) outlined a broader feature set (Redis caching/rate limiting, full admin CRUD for projects/services/FAQs/testimonials, INR starting prices, and e-commerce packages). On 7 December 2026, the V1 Product Brief tightened V1 scope so the platform can launch and operate reliably with minimal operational overhead.

Where the two documents differ, the **7 December 2026 V1 Product Brief** takes precedence for V1 scope.

## Decisions

| Topic | V1 Decision | Rationale |
|---|---|---|
| Frontend | Next.js (App Router) + React + TypeScript + Tailwind CSS | Server-rendered public pages, strong SEO metadata, and clean separation of UI from API logic. |
| Backend | Java 21 LTS + Spring Boot 3.x modular monolith | Demonstrates clean Java backend architecture without microservices overhead. |
| Database | PostgreSQL with Flyway migrations | Durable relational source of truth for inquiries, email outbox, audit logs, and project records. |
| Redis | **Deferred** for V1 | Avoids extra operational dependency and custom cache invalidation until traffic or operations justify it. Use hosting-edge abuse controls plus backend validation/throttling. |
| Admin scope | **Protected inquiry inbox only** | Keeps V1 focused on lead handling (view, status update, audit trail, email retry) without building a custom CMS. |
| Public content editing | **Codebase** for V1 (with `projects` also persisted in PostgreSQL for API/vertical slice) | Avoids premature CMS CRUD while still validating the full PostgreSQL -> Spring Boot -> Next.js vertical slice. |
| Services & pricing | Business websites, portfolio/landing pages, focused web apps, redesign/maintenance; **custom quotes** | Defers e-commerce until a verified package and project example exist; avoids unverified public prices. |
| Email reliability | PostgreSQL **transactional outbox** + scheduled worker | Ensures SMTP/provider failures never lose an accepted inquiry and failed jobs are visible and retryable in admin. |
| Admin security | Server-side authorization, secure `HttpOnly`/`SameSite` sessions, CSRF protection, login throttling, no public signup, documented recovery path | Minimizes attack surface for a single-owner admin inbox. |
| Framework versions | Select supported releases and verify compatibility at Phase 2 kickoff | Prevents pinning stale patch versions in planning docs. |

## Consequences

- **Simpler V1 infrastructure:** Local development and production launch require only Next.js, Spring Boot, PostgreSQL, and an SMTP/email provider (no Redis cluster/instance required for V1).
- **Clear upgrade path:** Because the backend is organized as a modular monolith with clean repository/service boundaries, Redis caching or CMS admin endpoints can be added incrementally in V2 without rewriting core inquiry durability.
- **No premature scaffolding:** Application source folders (`frontend/`, `backend/`) will be created during Phase 2 environment verification and validated with a single-project vertical slice before expanding to all entities.

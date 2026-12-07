# Personal Portfolio & Web Development Business Platform

Personal portfolio and client inquiry website for **Abhishek Mishra**, built as a focused, reliable V1 platform to showcase real engineering work and capture qualified project inquiries.

## V1 Scope Summary

- **Primary audience:** Small businesses in India seeking a professional website.
- **Secondary audience:** Startup founders seeking a focused web application or MVP.
- **Additional audience:** Recruiters and engineering peers assessing technical experience.
- **V1 services:**
  - Business websites
  - Portfolio and landing pages
  - Focused web applications
  - Website redesign and maintenance (supporting service)
- **Pricing approach:** Custom quotes with a clear discovery and estimation process (e-commerce deferred).
- **Admin scope:** Protected inquiry inbox only (review submissions, reference numbers, status transitions, audit history, and manual email retry).

## Planned Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS |
| Backend | Java 21 LTS, Spring Boot (modular monolith), Spring Security, Flyway |
| Database | PostgreSQL (source of truth for inquiries, email outbox, audit logs, and project content) |
| Email | Spring Mail + PostgreSQL transactional outbox with retries |
| Local orchestration | Docker Compose |

> Redis and custom CMS CRUD are intentionally deferred for V1 per [ADR-0001](docs/decisions/0001-v1-architecture-and-scope.md).

## Repository Layout (Target)

```text
portfolio-business-platform/
├── frontend/                  # Next.js public site & protected admin inbox (Phase 2+)
├── backend/                   # Spring Boot modular monolith API (Phase 2+)
├── infrastructure/            # Local/deployment configuration (Phase 2+)
├── docs/
│   ├── requirements/          # V1 Product Brief & owner-fact checklist
│   └── decisions/             # Architecture Decision Records (ADRs)
├── .gitignore
└── README.md
```

## Delivery Sequence

1. **Phase 1 — Content, Offer & Repo Baseline:** Lock V1 scope, ADR-0001, and verified owner facts.
2. **Phase 2 — Environment & Scaffold:** Verify Java 21, Node.js LTS, and PostgreSQL/Docker; scaffold `frontend/` and `backend/`.
3. **Phase 3 — First Vertical Slice:** Store one verified project in PostgreSQL, expose via Spring Boot API, and render in Next.js.
4. **Phase 4 — Public Site:** Complete Home, About, Services, Work, Case Studies, and Contact pages.
5. **Phase 5 — Inquiry Workflow & Protected Admin Inbox:** Validation, durable persistence, reference numbers, retryable outbox emails, rate controls, and admin inbox.
6. **Phase 6 — Launch Readiness:** End-to-end checks, accessibility/SEO verification, backups, monitoring, and rollback plan.

## Local Services (Docker)

1. Copy `.env.example` to `.env` for local development (`.env` is git-ignored).
2. Start local PostgreSQL and Mailpit:
   ```powershell
   docker compose up -d --wait
   ```
3. Local endpoints:
   - **PostgreSQL:** `localhost:5433` (`portfolio_db`, user `portfolio_user`) — host port `5433` avoids colliding with a native PostgreSQL service on `5432`.
   - **Mailpit SMTP / UI:** `localhost:1025` (SMTP) and `http://localhost:8025` (web inbox).

## Documentation

- [V1 Product Brief](docs/requirements/v1-product-brief.md)
- [ADR-0001: V1 Architecture and Scope Baseline](docs/decisions/0001-v1-architecture-and-scope.md)

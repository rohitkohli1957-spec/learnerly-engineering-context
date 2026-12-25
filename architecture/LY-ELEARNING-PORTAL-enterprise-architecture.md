# LY-ELEARNING-PORTAL — High-Level Enterprise Architecture

Project ID: `LY-ELEARNING-PORTAL`
Status: Draft for approval
Requirements: `business-requirements/LY-ELEARNING-PORTAL-mvp.md`
Approved domain baseline: `domain-analysis/LY-ELEARNING-PORTAL-domain-discovery.md`

## 1. Overall architecture requirements

The platform shall support a mobile-first learning marketplace with a web client, a shared backend, synchronized learner state, instructor authoring, administrator moderation, assessments, certificates, and reviews. The architecture shall preserve clear domain ownership and allow the MVP to evolve without prematurely splitting the system into distributed services.

## 2. Suggested non-functional requirements

- Consistency: enrollment and progress must be reliably synchronized across clients.
- Availability: learners should be able to access published course information and their enrolled learning content during normal operating conditions.
- Performance: catalog browsing and progress updates should feel responsive on mobile networks.
- Scalability: course catalog, content delivery, and learner activity should be independently optimizable later.
- Maintainability: domain boundaries and contracts must remain explicit.
- Testability: domain rules, synchronization, and approval workflows must be independently testable.
- Auditability: course approval, certificate issuance, and moderation decisions should be traceable.
- Accessibility: mobile and web experiences should support accessible navigation and content presentation.
- Recoverability: learner progress and certificates must be recoverable from durable backend data.

These are architectural targets, not detailed service-level objectives. Quantitative targets require a later solution-design decision.

## 3. Business domains

- Identity and Profile
- Course Catalog
- Course Authoring and Moderation
- Enrollment
- Learning Delivery and Progress
- Assessment
- Certification
- Goals
- Reviews and Ratings
- Administration

## 4. Business domain boundaries

Each domain owns its business rules and data. Authoring owns course drafts and approval workflow; Catalog owns the published discovery representation; Enrollment owns access; Learning owns progress; Assessment owns scores; Certification owns eligibility and issuance; Reviews owns feedback; Administration coordinates cross-domain moderation without owning every domain’s data.

The MVP may deploy these boundaries within one shared backend, but code modules and interfaces should respect the boundaries.

## 5. High-level data architecture

The backend is the system of record for users, roles, courses, course content metadata, enrollments, progress, assessment attempts, certificates, goals, reviews, and moderation decisions. PostgreSQL is the target durable relational store. Large media files should be treated as externally stored content referenced by metadata; the exact storage service is a solution-design decision. Mobile local storage may support caching and offline resilience but must not become the authoritative source for synchronized progress.

## 6. Technology stack

- Learner mobile client: existing Flutter application
- Instructor mobile client: existing or planned Flutter application
- Web client: to be selected during solution design, with mobile-first delivery priority
- Backend: existing shared Python FastAPI backend
- Database: PostgreSQL
- API style: versioned HTTP APIs with explicit domain-oriented contracts
- Authentication and authorization: to be designed before implementation; role enforcement is required for the three actors

No new distributed orchestration platform, container platform, or unrelated framework is introduced by this baseline.

## 7. Technology architecture

Clients communicate with the shared FastAPI backend through versioned APIs. The backend is organized into domain modules with explicit application services and persistence boundaries. PostgreSQL provides durable transactional state. Media delivery is separated from transactional metadata through a provider abstraction. Background processing, caching, and search optimization remain optional solution-design decisions and are not required for the initial architecture baseline.

## 8. Security architecture

The system shall authenticate users, enforce role-based access for Learner, Instructor, and Administrator, protect instructor and administrative operations, validate ownership of learner progress and reviews, and record sensitive moderation and certificate actions. Credentials and secrets must not be stored in client source code. Detailed identity provider, token, threat model, and compliance decisions belong to solution design.

## 9. Integration architecture

External and cross-module integrations shall use explicit contracts. Initial integrations include mobile/web clients to the FastAPI API and API to PostgreSQL. Future integrations may include payment providers, media storage, email/notification services, and external credential systems, but they are not required for the first MVP. Simulated enrollment must be isolated so a real payment integration can replace it later.

## 10. Observability architecture

The backend shall produce structured logs, request correlation identifiers, error metrics, and business telemetry for enrollment, progress synchronization, course approval, assessment recording, and certificate issuance. Operational dashboards and alert thresholds are solution-design concerns, but all domain operations should expose enough context for diagnosis without logging secrets or sensitive content.

## 11. Infrastructure architecture

The MVP should use a simple deployable topology centered on the shared FastAPI backend and PostgreSQL. Client applications communicate through HTTPS. Database backups, environment separation, secret management, migrations, and health checks are required operational capabilities. Specific cloud, hosting, networking, container, and deployment choices are intentionally deferred to solution design.

## Architectural principles

1. Preserve the approved business boundaries independently of deployment topology.
2. Keep the shared FastAPI backend as the only backend.
3. Use PostgreSQL as the durable source of truth for synchronized learner state.
4. Keep simulated enrollment replaceable by a future payment integration.
5. Prefer modularity within one backend before considering service decomposition.
6. Trace architecture decisions to `LY-ELEARNING-PORTAL` requirements and approved domain boundaries.

## Deferred solution-design decisions

- Exact module and package layout
- API resource and event contracts
- PostgreSQL schema and migration strategy
- Authentication implementation and token model
- Media storage and content delivery implementation
- Web framework selection
- Deployment platform and environments
- Quantitative NFR targets

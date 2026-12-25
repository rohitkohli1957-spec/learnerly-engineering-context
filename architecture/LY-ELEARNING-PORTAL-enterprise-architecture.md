# LY-ELEARNING-PORTAL — High-Level Enterprise Architecture

Project ID: `LY-ELEARNING-PORTAL`
Status: Approved
Approved by: User
Approval date: 2026-12-26
Requirements: `business-requirements/LY-ELEARNING-PORTAL-mvp.md`
Approved domain baseline: `domain-analysis/LY-ELEARNING-PORTAL-domain-discovery.md`

## Diagram set

The authoritative architecture diagrams are PlantUML diagrams in [`diagrams/`](diagrams/). They use system-context, container/component, data, sequence, and deployment notation rather than generic flowcharts:

- [`01-system-context.puml`](diagrams/01-system-context.puml)
- [`02-container-and-domain-components.puml`](diagrams/02-container-and-domain-components.puml)
- [`03-data-architecture.puml`](diagrams/03-data-architecture.puml)
- [`04-integration-sequence.puml`](diagrams/04-integration-sequence.puml)
- [`05-observability-and-deployment.puml`](diagrams/05-observability-and-deployment.puml)

These source files can be rendered with PlantUML to SVG or PNG for architecture reviews.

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
- Course Analytics
- Administration

## 4. Business domain boundaries

Each domain owns its business rules and data. Authoring owns course drafts and approval workflow; Catalog owns the published discovery representation; Enrollment owns access; Learning owns progress; Assessment owns scores; Certification owns eligibility and issuance; Reviews owns feedback; Administration coordinates cross-domain moderation without owning every domain’s data.

The MVP may deploy these boundaries within one shared backend, but code modules and interfaces should respect the boundaries.

## 5. High-level data architecture

The backend is the system of record for users, roles, courses, course content metadata, enrollments, progress, assessment attempts, certificates, goals, reviews, moderation decisions, and analytics projections. PostgreSQL is the target durable relational store. Large media files should be treated as externally stored content referenced by metadata; the exact storage service is a solution-design decision. Mobile local storage may support caching and offline resilience but must not become the authoritative source for synchronized progress.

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

The backend shall produce structured logs, request correlation identifiers, error metrics, and business telemetry for enrollment, progress synchronization, course approval, assessment recording, certificate issuance, and analytics generation. Operational dashboards and alert thresholds are solution-design concerns, but all domain operations should expose enough context for diagnosis without logging secrets or sensitive content.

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

## 12. Architecture communication diagram

```mermaid
flowchart LR
    Learner[ Learner Flutter App ]
    Instructor[ Instructor Flutter App ]
    Web[ Web Client ]
    API[ Shared FastAPI Backend<br/>API and application services ]

    Identity[Identity and Profile]
    Catalog[Course Catalog]
    Authoring[Authoring and Moderation]
    Enrollment[Enrollment]
    Learning[Learning Delivery and Progress]
    Assessment[Assessment]
    Certification[Certification]
    Goals[Goals]
    Reviews[Reviews and Ratings]
    Analytics[Course Analytics]
    Admin[Administration]
    DB[(PostgreSQL)]
    Media[(Media Storage)]
    Events[Domain events / analytics feed]

    Learner -->|HTTPS JSON APIs| API
    Instructor -->|HTTPS JSON APIs| API
    Web -->|HTTPS JSON APIs| API
    API --> Identity
    API --> Catalog
    API --> Authoring
    API --> Enrollment
    API --> Learning
    API --> Assessment
    API --> Certification
    API --> Goals
    API --> Reviews
    API --> Analytics
    API --> Admin
    Identity --> DB
    Catalog --> DB
    Authoring --> DB
    Enrollment --> DB
    Learning --> DB
    Assessment --> DB
    Certification --> DB
    Goals --> DB
    Reviews --> DB
    Admin --> DB
    Authoring -->|approved metadata| Catalog
    Enrollment -->|access decision| Learning
    Learning -->|completion| Certification
    Learning -->|activity events| Events
    Enrollment -->|enrollment events| Events
    Assessment -->|score events| Events
    Reviews -->|review events| Events
    Catalog -->|course events| Events
    Events --> Analytics
    Learning -->|content metadata| Media
```

Client applications communicate only through the shared FastAPI API. Domain modules communicate through explicit application interfaces and domain events. Direct client-to-database access is not permitted.

## 13. Data architecture diagram

```mermaid
flowchart TB
    Clients[Mobile and Web Clients]
    API[FastAPI API]
    Tx[(PostgreSQL transactional schemas)]
    Outbox[(Outbox / domain-event records)]
    Projections[(Analytics read models)]
    Media[(External media storage)]
    Cache[(Optional client/cache layer)]

    Clients -->|commands and queries| API
    API -->|transactional writes| Tx
    API -->|read models| Tx
    Tx -->|transactionally recorded events| Outbox
    Outbox -->|consumed by analytics module| Projections
    API -->|course media references| Media
    Clients -.->|local cache only| Cache
    Cache -.->|sync through API| API
    Projections -->|instructor/admin analytics| API
```

PostgreSQL owns transactional business data. Analytics read models are derived and can be rebuilt from recorded events or source data. Media storage owns binary content; PostgreSQL stores metadata and references. Client storage is a cache and synchronization aid, never the source of truth.

## 14. Integration architecture diagram

```mermaid
flowchart LR
    Mobile[Flutter Mobile Clients]
    Browser[Web Client]
    API[FastAPI Integration Boundary]
    Payment[Future Payment Provider<br/>not in MVP]
    Media[Future Media Provider]
    Notify[Future Notification Provider]
    Credentials[Future External Credential Provider]
    DB[(PostgreSQL)]

    Mobile -->|HTTPS, versioned API| API
    Browser -->|HTTPS, versioned API| API
    API -->|enrollment adapter| Payment
    API -->|media adapter| Media
    API -->|notification adapter| Notify
    API -->|credential adapter| Credentials
    API --> DB
```

The MVP uses a simulated enrollment adapter. Future providers must be introduced behind application-level ports so domain modules do not depend directly on vendor SDKs. Each integration requires timeout, retry, error mapping, correlation ID, and audit behavior in solution design.

## 15. Observability architecture diagram

```mermaid
flowchart LR
    Clients[Mobile and Web Clients]
    API[FastAPI API]
    Domains[Domain modules]
    Logs[Structured logs]
    Metrics[Metrics]
    Traces[Request traces]
    Events[Business events]
    Dash[Operational dashboards]
    Alerts[Alerts]
    Audit[Audit trail]

    Clients -->|client request ID| API
    API --> Domains
    API --> Logs
    API --> Metrics
    API --> Traces
    Domains --> Events
    Domains --> Audit
    Logs --> Dash
    Metrics --> Dash
    Traces --> Dash
    Events --> Dash
    Metrics --> Alerts
    Audit --> Dash
```

Every request should carry a correlation ID. Business events should identify project, actor type, aggregate identifier, operation, outcome, and timestamp without exposing secrets or sensitive content. Minimum monitored journeys are enrollment, progress synchronization, course approval, assessment submission, certificate issuance, and analytics refresh.

## 16. Infrastructure architecture diagram

```mermaid
flowchart TB
    Users[ Learners, Instructors, Administrators ]
    Edge[HTTPS entry point / reverse proxy]
    App[Shared FastAPI application]
    Worker[Optional background worker<br/>for non-blocking jobs]
    DB[(Managed PostgreSQL or PostgreSQL host)]
    Backup[(Encrypted database backups)]
    Media[(Media storage)]
    Obs[Logs, metrics, traces]
    Secrets[Secret management]
    CI[CI/CD pipeline]

    Users --> Edge
    Edge --> App
    App --> DB
    App --> Media
    App --> Obs
    App --> Secrets
    App -.-> Worker
    Worker -.-> DB
    Worker -.-> Obs
    DB --> Backup
    CI -->|validated deployment| App
    CI -->|migration control| DB
```

This is a logical topology, not a commitment to a specific cloud or container platform. The first deployment must provide HTTPS, isolated environments, PostgreSQL migrations, backups, health checks, secret management, and observable application behavior. Exact hosting and deployment technology remain solution-design decisions.

## 17. Course Analytics boundary

Course Analytics is a supporting domain. It consumes catalog, enrollment, progress, assessment, completion, certificate, rating, and review events. It owns derived reporting models and query-oriented metrics, but does not own the source transactions. Initial reports include course views, enrollments, progress distribution, completion rate, assessment score distribution, certificate issuance, ratings, and review trends.

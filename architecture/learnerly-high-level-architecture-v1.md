# Learnerly E-Learning Portal — High-Level Architecture

Document ID: `HLA-LY-001`  
Version: `0.1`  
Status: `DRAFT — PENDING ARCHITECTURE REVIEW`  
Business baseline: `BR-LY-001-V0.2-APPROVED`  
Domain baseline: `DOMAIN-LY-001`  

This document describes system shape and cross-cutting architecture. It does not define
feature-level tables, endpoint payloads, class structures, or implementation tasks. Those
belong to the Solution Designer after this document is approved.

## 1. Overall architecture requirements

- Support Learner and Instructor Flutter applications.
- Keep one shared Python FastAPI backend.
- Use PostgreSQL as the planned system of record.
- Preserve domain boundaries for Catalog, Learning Progress, Goals, Authoring, Enrollment,
  Credentialing, and Administration.
- Support versioned API contracts between Flutter and FastAPI.
- Keep the initial runtime simple: a modular monolith, not microservices.
- Allow future commerce and identity capabilities without making them MVP dependencies.

## 2. Suggested non-functional requirements

- **Maintainability:** domain boundaries must be visible in code and ownership.
- **Correctness:** progress, completion, and future entitlement operations must be durable.
- **Compatibility:** existing course-read APIs remain compatible during migration.
- **Reliability:** retryable client operations must be idempotent where duplicate effects are possible.
- **Performance:** course browsing and progress reads should be measurable with defined targets later.
- **Scalability:** scale the single backend and database vertically/horizontally before splitting services.
- **Availability:** define MVP availability and recovery targets before production release.
- **Testability:** contracts, domain services, migrations, and Flutter repositories are independently testable.
- **Observability:** requests, failures, migrations, and important business transitions are traceable.
- **Privacy:** defer detailed security requirements, but avoid exposing unnecessary personal data.

## 3. Business domains

### Core

- Learning Catalog
- Learning Progress
- Goals and Outcomes

### Supporting

- Course Authoring and Publishing
- Enrollment and Access
- Credentialing
- Platform Administration

### Deferred/generic

- Identity and Access
- Commerce and Payments
- Notifications and Reporting

The detailed definitions and boundaries are maintained in `learnerly-domain-boundaries-v1.md`.

## 4. Business domain boundaries

```text
Authoring ──published content──> Catalog ──course structure──> Learning Progress
Catalog ──skills──> Goals and Outcomes
Progress ──completion/activity facts──> Goals and Outcomes
Progress ──completion facts──> Credentialing
Future Commerce ──access request──> Enrollment and Access ──access state──> Progress
Administration ──policy decisions──> Authoring / Catalog / Credentialing
```

Each context owns its business state. Contexts communicate through explicit application
interfaces and published concepts, not shared mutable domain models.

## 5. High-level data architecture

PostgreSQL is the primary transactional store for server-side learning data. The high-level
data areas are:

```text
Catalog:       courses, sections, lessons, resources, categories, skills
Learning:      enrollments, progress, completion records
Goals:         career goals, certification goals, skill requirements, recommendations
Authoring:     drafts, submissions, review decisions
Credentials:   completion credentials and verification records
Administration: configuration, moderation, audit intent
Deferred:      identity, commerce, payments, notifications, reporting projections
```

The data model must follow bounded-context ownership. Tables, indexes, migrations, and
transaction boundaries belong in a later PostgreSQL solution design.

## 6. Technology stack

| Concern | Direction | Status |
|---|---|---|
| Learner client | Flutter | Existing/approved direction |
| Instructor client | Flutter | Planned direction; repository unavailable for inspection |
| Backend | Python + FastAPI | Existing shared backend |
| Database | PostgreSQL | Planned; not yet implemented |
| API contract | Versioned OpenAPI/HTTP | Required direction |
| Local client storage | Existing Flutter SQLite | Preserve during migration; synchronization needs design |
| Background processing | Not selected | Defer until a real need exists |
| Payments | Not selected | Deferred scope |

No additional runtime technology is required for the MVP architecture.

## 7. Technical architecture

```text
Flutter presentation
  → client repositories/services and local cache
  → versioned HTTP/OpenAPI contract
  → FastAPI routers
  → application services per bounded context
  → repositories/query modules
  → PostgreSQL
```

The backend remains one deployable modular monolith. Routers handle transport concerns;
application services handle business workflows; persistence modules handle database access.
The Flutter applications preserve their existing architecture and introduce boundaries at
feature/API integration points rather than through a broad rewrite.

## 8. Security architecture

Security requirements are deferred from the current MVP. At high level, future security
must provide identity, authentication, authorization, role separation, entitlement checks,
secure secrets, auditability, and protection of personal/purchase/progress data before
production or real payment integration. No security provider or RBAC implementation is
selected in this document.

## 9. Integration architecture

- Flutter clients integrate with FastAPI through versioned HTTP/OpenAPI contracts.
- Existing course-read endpoints remain the first compatibility surface.
- Client repositories isolate transport DTOs from Flutter domain models.
- PostgreSQL is accessed only by the FastAPI backend.
- Future payment, certification-provider, media, or notification integrations must enter
  through explicit adapters owned by the relevant bounded context.
- No direct Flutter-to-PostgreSQL or Flutter-to-payment-provider access.

## 10. Observability architecture

The MVP should establish a thin baseline:

- Structured backend logs with request correlation.
- Health and readiness visibility for the backend and database connection.
- Error counts by endpoint and bounded context.
- Business counters for course reads, progress updates, completions, and failed operations.
- Migration and startup failure visibility.

Distributed tracing, metrics platforms, alert thresholds, and log-retention policy are
deferred until operational targets are defined.

## 11. Infrastructure architecture

Infrastructure is deployment-neutral at this stage. The required logical components are:

```text
Flutter clients
      ↓
FastAPI application runtime
      ↓
PostgreSQL database
```

The architecture does not introduce Docker, Kubernetes, AWS, or another cloud/platform
technology. Environment configuration, secrets handling, backups, migration execution,
scaling, and recovery targets require a later infrastructure decision.

## 12. Architecture decisions and trade-offs

- **Modular monolith over microservices:** lower operational and team cognitive load now;
  gives up independent deployment and failure isolation. Evidence that could change this:
  separate owning teams, measured scaling isolation, or a compliance boundary.
- **PostgreSQL system of record:** strong transactional consistency and relational modeling;
  gives up some operational simplicity of the current in-memory prototype.
- **Explicit API boundary:** protects Flutter/backend evolution; requires contract discipline.
- **Deferred security and commerce:** keeps MVP scope focused; creates a mandatory pre-production
  design gate.

## 13. High-level approval gate

This HLA must be approved before the Solution Designer creates feature-level designs.
The Solution Designer may refine implementation details but may not change these domain
boundaries or introduce new infrastructure without an architecture revision.

Approval ID: `TBD`  
Approved by: `TBD`  
Approved date: `TBD`

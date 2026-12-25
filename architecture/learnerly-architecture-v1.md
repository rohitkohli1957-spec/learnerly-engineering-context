# Learnerly E-Learning Portal — Architecture Design

Document ID: `ARCH-LY-001`  
Version: `0.1`  
Status: `DRAFT — PENDING ARCHITECTURE APPROVAL`  
Business baseline: `BR-LY-001-V0.2-APPROVED`

## 1. Architecture overview

Learnerly should begin as a modular monolith: one shared FastAPI backend, one PostgreSQL
database, and Flutter clients for Learner and Instructor experiences. The modules are
separated by domain boundaries in code and data ownership, but remain one deployable
backend until measured scale, team ownership, or operational isolation creates a real
fracture plane.

```text
Learner Flutter app ─┐
                     ├── versioned HTTP/OpenAPI contract ── FastAPI modular monolith
Instructor Flutter ──┘                                      │
                                                            └── PostgreSQL
```

No LangGraph, Docker, Kubernetes, AWS, second backend, or product-runtime agent service
is part of this architecture.

## 2. Architecture characteristics

- **Correctness:** purchase/access, progress, and certificate eligibility must be durable
  and auditable.
- **Security:** authorization is enforced by the backend; clients never decide entitlement.
- **Maintainability:** domain modules own their rules and avoid a single giant `main.py`.
- **Compatibility:** existing course-read endpoints remain stable during migration.
- **Testability:** domain services, API contracts, migrations, and Flutter repositories are
  independently testable.
- **Recoverability:** PostgreSQL migrations and backups support safe data evolution.
- **Simplicity:** one backend and one primary database avoid premature distributed-system
  complexity.

## 3. Domain boundaries and ownership

| Module | Owns | Initial classification |
|---|---|---|
| Identity & Access | users, roles, authentication, authorization | Supporting |
| Catalog | courses, sections, lessons, resources, categories, skills | Core |
| Commerce / Entitlements | orders, payment state, course access | Supporting; production payment deferred |
| Learning | enrollments, lesson progress, course completion | Core |
| Goals | career goals, certification goals, skill gaps, recommendations | Core, recommendations initially rule-based |
| Credentials | completion records and internal certificates | Supporting |
| Authoring | instructor drafts, submissions, review state | Core for instructor MVP |
| Administration | moderation, publication, audit records, configuration | Supporting |
| Notifications / Reporting | notifications and read models for metrics | Deferred or thin MVP module |

Each module owns its write rules. Other modules use application services or explicit query
interfaces rather than reaching into another module's tables. Within the modular monolith,
cross-module calls are synchronous and transactional only where one business operation
requires atomicity.

## 4. Data architecture

PostgreSQL is the system of record. Initial aggregate roots are:

- `User`
- `Course`
- `Order`
- `Enrollment`
- `CareerGoal`
- `CertificationGoal`
- `Certificate`
- `CourseSubmission`

Initial relational areas:

```text
users / roles / user_roles
courses / course_sections / lessons / resources / categories / skills
course_skills / lesson_skills
orders / order_items / entitlements
enrollments / lesson_progress / course_completions
career_goals / goal_skills / goal_recommendations
certification_goals / certification_requirements
certificates / certificate_verifications
course_submissions / review_decisions
audit_events
```

The exact schema and migration sequence require a separate database implementation plan.
Progress writes should be idempotent. Commerce callbacks, when introduced, must be
idempotent by provider event ID. Certificates must retain a stable verification identifier.

## 5. Consistency and communication decisions

- Course publication, entitlement creation, enrollment creation, and progress updates use
  synchronous FastAPI-to-PostgreSQL transactions.
- A client retry must not duplicate an order, entitlement, progress event, or certificate.
- Read models and reporting may become eventually consistent later, but MVP reads should
  use the source-of-truth tables unless measurement proves a projection is needed.
- No message broker or distributed saga is justified by the current scope. If commerce,
  notifications, or external credentials later require asynchronous work, add an outbox
  only with an approved architecture revision.

## 6. Backend structure

```text
app/
  main.py
  core/                 # config, database session, errors, security primitives
  api/                  # versioned routers and shared API schemas
  identity/
  catalog/
  commerce/
  learning/
  goals/
  credentials/
  authoring/
  administration/
  notifications/        # initially optional/thin
  reporting/            # initially optional/thin
  migrations/           # approved migration tool location
tests/
```

Routers handle HTTP concerns. Application services hold business rules and transaction
boundaries. Repositories or query modules handle persistence. Response schemas are
explicit and are not raw ORM/database objects.

## 7. Flutter structure

Both Flutter applications should preserve their existing conventions while moving toward
feature-oriented boundaries:

```text
lib/
  core/                 # navigation, theme, API client, error handling
  data/                 # DTOs, services, repository implementations, local SQLite
  domain/               # domain models and use cases when complexity warrants them
  features/
    catalog/
    learning/
    goals/
    credentials/
    profile/
    authoring/          # Instructor app only
    administration/     # Admin experience only if included in a client
```

Flutter clients consume the API contract through repositories. Local SQLite may cache
profile/progress during migration, but backend ownership and synchronization rules must
be explicit before replacing existing local behavior.

## 8. API contract direction

Keep `/api/v1` and preserve the current read endpoints:

- `GET /health`
- `GET /api/v1/courses`
- `GET /api/v1/courses/{course_id}`

Future endpoint groups should be organized by domain:

```text
/api/v1/auth
/api/v1/catalog
/api/v1/orders
/api/v1/enrollments
/api/v1/progress
/api/v1/goals
/api/v1/certificates
/api/v1/instructor
/api/v1/admin
```

OpenAPI is the shared contract. Every write endpoint needs explicit request/response
schemas, stable error shapes, idempotency behavior where retries are possible, and client
impact review.

## 9. Security boundaries

- The backend, not Flutter, decides whether a learner owns course access.
- Instructor writes are scoped to owned draft courses.
- Administrator actions require explicit administrator authorization and audit events.
- Payment-provider callbacks must be authenticated and deduplicated.
- Sensitive fields are excluded from client response models by default.
- Authentication and RBAC are architectural dependencies but remain separate implementation
  decisions because the current backend has neither.

## 10. Delivery slices

1. **Foundation:** PostgreSQL connection, migration tooling, configuration, health/readiness,
   and catalog persistence while preserving current GET responses.
2. **Learning core:** users, enrollments/entitlements, lessons, progress, completion, and
   Flutter synchronization.
3. **Goals and credentials:** career goals, certification goals, skill mapping, and internal
   completion certificates.
4. **Authoring:** instructor drafts, lesson/resource management, submission, and review.
5. **Commerce hardening:** real payments, refunds, idempotent callbacks, and audit/reporting.

Slices are sequential for dependency reasons, not separate services.

## 11. Fitness functions and validation

- Existing course GET responses remain contract-compatible during catalog migration.
- Every module's writes have service-level tests and database integration tests.
- A repeated progress request does not duplicate or regress progress.
- A repeated payment event does not create duplicate entitlement records.
- Unauthorized users cannot retrieve another user's progress or certificate data.
- API schemas are generated and reviewed for every changed endpoint.
- Database migrations can upgrade an empty database and a representative existing database.
- Flutter repository tests cover loading, error, retry, cache, and synchronization paths.

## 12. Trade-offs and evidence that would change this design

The least-worst starting point is a modular monolith. It trades independent deployment
and failure isolation for lower operational complexity, simpler transactions, and a smaller
team cognitive load. Evidence that could justify a split later includes an independently
scaling workload, a compliance boundary, separate long-lived owning teams, or measured
failure/latency isolation requirements. No such evidence is currently available.

The team-ownership lens is not fully applied because team count and ownership model are
unknown. This design assumes one product team or a small number of closely collaborating
teams.

## 13. Open architecture decisions

1. Authentication mechanism and account recovery policy
2. RBAC model for learner, instructor, and administrator
3. PostgreSQL access layer and migration tool
4. Backend progress synchronization contract with local SQLite
5. Payment integration boundary when commerce enters scope
6. Instructor/admin client boundary and whether admin is Flutter or web
7. Media storage and video delivery provider
8. Availability, latency, retention, backup, and recovery targets

## 14. Approval

Architecture approval ID: `TBD`  
Approved by: `TBD`  
Approved date: `TBD`

Implementation must not begin until this architecture document and an implementation plan
are explicitly approved.

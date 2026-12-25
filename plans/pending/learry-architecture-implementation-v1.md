# Learnerly architecture implementation plan — v1

Plan ID: `learnerly-architecture-implementation-v1`  
Status: `PENDING_ARCHITECTURE_APPROVAL`  
Business baseline: `BR-LY-001-V0.2-APPROVED`  
Architecture document: `ARCH-LY-001`

## Scope

Design and prepare implementation of the approved Learnerly e-learning portal as a
modular monolith: Flutter clients, one shared FastAPI backend, and PostgreSQL.

## Work packages

1. **Architecture decisions** — resolve authentication, RBAC, persistence, synchronization,
   media, and operational targets.
2. **Backend foundation** — add PostgreSQL configuration, migration tooling, database session
   boundaries, and catalog persistence while preserving current course-read endpoints.
3. **Learning core** — implement users, entitlements/enrollments, lesson progress, completion,
   and API contracts.
4. **Goals and credentials** — implement career goals, certification goals, skill mappings,
   and internal completion records.
5. **Flutter integration** — add repository/API boundaries and synchronization without changing
   existing Flutter architecture unnecessarily.
6. **Authoring and administration** — implement draft courses, submission/review, and scoped
   administration after the learning core is stable.
7. **Verification** — API contract tests, PostgreSQL integration tests, Flutter tests,
   migration checks, and regression validation. Security authorization tests are deferred.

## Dependencies

Architecture decisions precede implementation. Backend foundation precedes learning core.
Learning core precedes goals, credentials, and authoring. Every slice requires an updated
API contract and tests.

## Constraints

No LangGraph, Docker, Kubernetes, AWS, second backend, or unrelated product-code changes.
Do not silently add production payment integration, subscriptions, offline learning, ratings,
external credentials, regional commerce policies, authentication, RBAC, or authorization;
those remain deferred scope.

## Approval gate

Do not delegate implementation or modify application code until the user explicitly approves
the exact plan ID `learnerly-architecture-implementation-v1` and resolves any architecture
decisions required for the selected first slice.

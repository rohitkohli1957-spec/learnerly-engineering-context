# LY-ELEARNING-PORTAL — Solution Architecture

Project ID: `LY-ELEARNING-PORTAL`
Status: Draft for approval
Depends on: approved MVP requirements and enterprise architecture

## 1. Solution shape

Use a modular monolith in the shared Python FastAPI backend. Each business domain is a separate module with its own application services, domain rules, repository interfaces, API schemas, and tests. Modules may share infrastructure adapters, but must not access another module’s persistence tables directly.

```text
Mobile/Web clients
        |
Versioned FastAPI API
        |
Application services
        |
Domain modules + explicit contracts
        |
PostgreSQL repositories / integration adapters
```

This preserves the approved boundaries while avoiding premature distributed-service complexity.

## 2. Backend module structure

- `identity`: users, roles, profiles, account state
- `catalog`: categories, published course projections, search filters
- `authoring`: instructor drafts, sections, lessons, content metadata
- `moderation`: administrator approval and review decisions
- `enrollment`: simulated purchase and learner course access
- `learning`: lesson access, progress updates, completion calculation
- `assessment`: quizzes, questions, attempts, recorded scores
- `certification`: completion eligibility and certificate issuance
- `goals`: career and certification goals
- `reviews`: ratings, written reviews, moderation state
- `analytics`: derived course and platform reporting models
- `administration`: cross-domain administrative use cases
- `shared`: authorization policy, transaction boundary, IDs, timestamps, events, errors

## 3. API boundary

All endpoints are versioned under `/api/v1`. API schemas are separate from database models.

| Area | Representative endpoints | Owner |
|---|---|---|
| Identity | `GET /me`, `PATCH /me` | identity |
| Catalog | `GET /courses`, `GET /courses/{course_id}` | catalog |
| Authoring | `POST /instructor/courses`, `PATCH /instructor/courses/{id}` | authoring |
| Moderation | `POST /admin/courses/{id}/approve`, `POST /admin/courses/{id}/reject` | moderation |
| Enrollment | `POST /courses/{id}/enroll`, `GET /me/enrollments` | enrollment |
| Learning | `GET /courses/{id}/content`, `PUT /courses/{id}/progress` | learning |
| Assessment | `POST /lessons/{id}/attempts`, `GET /lessons/{id}/attempts` | assessment |
| Certification | `GET /me/certificates`, `GET /courses/{id}/certificate` | certification |
| Goals | `GET /me/goals`, `POST /me/goals` | goals |
| Reviews | `POST /courses/{id}/reviews`, `GET /courses/{id}/reviews` | reviews |
| Analytics | `GET /instructor/courses/{id}/analytics`, `GET /admin/analytics` | analytics |

## 4. Core workflows

### Course publication

Instructor creates draft → adds sections, lessons, video/document/quiz metadata → submits for approval → administrator approves or rejects → approved course becomes visible in Catalog.

### Enrollment

Learner requests enrollment → enrollment module executes simulated purchase policy → enrollment is persisted → access is granted → `EnrollmentCreated` is recorded for analytics.

### Learning and completion

Learner opens enrolled content → client sends idempotent progress update → backend stores the latest progress → learning module calculates course completion → certification issues a certificate at 100% completion.

### Assessment

Learner submits quiz attempt → assessment stores answers and score → score is visible to the learner and analytics → no passing threshold blocks completion in the MVP.

## 5. Data ownership

PostgreSQL tables are grouped by module ownership. Foreign-key references may identify another aggregate, but write rules remain in the owning module.

- Identity: `users`, `roles`, `user_roles`, `profiles`
- Catalog: `categories`, `published_courses`, `course_search_projection`
- Authoring: `course_drafts`, `course_sections`, `lessons`, `content_items`
- Moderation: `course_submissions`, `moderation_decisions`
- Enrollment: `enrollments`, `enrollment_transactions`
- Learning: `lesson_progress`, `course_progress`
- Assessment: `quizzes`, `quiz_questions`, `assessment_attempts`, `assessment_answers`
- Certification: `certificates`
- Goals: `learner_goals`
- Reviews: `course_reviews`, `review_moderation`
- Analytics: derived facts and read models, never the source of transactional truth
- Shared: `outbox_events`, audit records, migration metadata

## 6. Synchronization design

Progress updates must include `course_id`, `lesson_id`, client event ID, client timestamp, current position or completion state, and an expected version. The backend validates enrollment, applies idempotency, and returns the server version. Conflicts are resolved by server authority with the latest valid progress event; completion is monotonic once recorded.

The client may queue updates while disconnected, then retry them. The API must safely accept duplicate client event IDs.

## 7. Contract and event rules

- Commands return the resulting resource or an explicit operation result.
- Errors use a stable code, human-readable message, correlation ID, and field details where relevant.
- Domain events are internal integration contracts, not direct client APIs.
- Events include event ID, aggregate ID, project ID, occurred-at timestamp, schema version, and actor type.
- Analytics consumes events asynchronously and must tolerate duplicate delivery.

Initial events: `CourseSubmittedForApproval`, `CourseApproved`, `EnrollmentCreated`, `ProgressUpdated`, `CourseCompleted`, `AssessmentAttemptRecorded`, `CertificateIssued`, `ReviewSubmitted`.

## 8. Authorization boundary

Authorization is enforced in application services, not only in the UI. Learners may access their own enrollments, progress, goals, attempts, and certificates. Instructors may manage their own drafts and view analytics for their approved courses. Administrators may moderate and manage platform resources. Detailed authentication technology remains a separate implementation decision.

## 9. Integration adapters

- Simulated enrollment adapter now; payment provider adapter later.
- Media storage adapter for video/document references.
- Notification adapter reserved for future email or push notifications.
- External credential adapter reserved for future credential integrations.

Adapters expose application-owned interfaces and translate provider failures into stable domain errors.

## 10. Testing strategy

- Unit tests for domain rules and completion invariants
- Application tests for approval, enrollment, synchronization, assessment, and certificate workflows
- API contract tests for versioned request/response schemas
- PostgreSQL integration tests for migrations and transaction behavior
- End-to-end tests for mobile/web critical journeys
- Analytics projection tests for duplicate and out-of-order events

## 11. Delivery increments

1. Backend foundation, identity, roles, PostgreSQL migrations, and API conventions
2. Course authoring, moderation, and published catalog
3. Simulated enrollment and learner access
4. Content delivery and synchronized progress
5. Assessments and certificates
6. Goals, reviews, and ratings
7. Course Analytics read models and reports
8. Web client integration after mobile-first flows stabilize

## 12. Risks and decisions required

- Authentication implementation and session/token model
- Exact media storage and upload mechanism
- Search implementation beyond basic PostgreSQL filtering
- Progress conflict policy for concurrent devices
- Certificate format and verification approach
- Quantitative performance, availability, and retention targets
- Whether analytics projections are refreshed synchronously for MVP or asynchronously

## Approval scope

This document proposes module boundaries, contracts, and implementation sequencing. It does not approve a detailed PostgreSQL schema, production infrastructure, authentication provider, or product-code changes. Those require separate solution-design approvals.

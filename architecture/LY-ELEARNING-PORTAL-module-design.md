# LY-ELEARNING-PORTAL — Individual Module Design

Project ID: `LY-ELEARNING-PORTAL`
Status: Draft for approval
Source: `architecture/LY-ELEARNING-PORTAL-solution-architecture.md`

## Module rules

Each module owns its business rules and application services. API routers call application services; application services call domain logic and repositories. Modules do not query another module’s tables directly. Cross-module behavior uses explicit interfaces or domain events.

## Module responsibilities

| Module | Owns | Exposes |
|---|---|---|
| Identity | users, roles, profiles | actor identity and role checks |
| Catalog | categories and published course view | browse, search, course details |
| Authoring | drafts, sections, lessons, content metadata | instructor authoring commands |
| Moderation | submissions and approval decisions | approve/reject publication |
| Enrollment | simulated purchase and access grants | enrollments and access checks |
| Learning | lesson progress and completion | progress commands and course completion |
| Assessment | quizzes, questions, attempts, scores | assessment commands and score queries |
| Certification | eligibility and certificates | certificate issuance and retrieval |
| Goals | learner career/certification goals | goal management |
| Reviews | ratings, reviews, moderation state | review submission and course feedback |
| Analytics | derived facts and read models | instructor/admin reports |
| Administration | cross-domain admin use cases | administrative orchestration |

## Module communication

- Catalog reads only published course projections produced by Authoring/Moderation.
- Enrollment asks Identity for actor context and Catalog for course eligibility; it owns access grants.
- Learning asks Enrollment whether access exists; it owns progress and emits completion.
- Certification consumes completion and reads course/user identity through stable interfaces.
- Reviews asks Enrollment whether the learner has access before accepting a review.
- Analytics consumes versioned events and never participates in the learner transaction.
- Administration invokes the owning module’s application service for moderation or management actions.

## API/application separation

Each module should have:

```text
module/
  api.py              # HTTP router and request/response mapping
  application.py      # use cases and transaction orchestration
  domain.py           # entities, value objects, invariants
  repository.py       # persistence interface
  postgres.py         # PostgreSQL implementation
  events.py           # published/consumed event contracts
  tests/
```

The exact package names may follow the existing backend conventions during implementation.

## Critical invariants

- Only approved courses appear in the published catalog.
- Only enrolled learners can access course learning content.
- Progress cannot be updated for another learner’s enrollment.
- Progress updates are idempotent by client event ID.
- Course completion is true only when all required learning items are complete.
- A certificate is issued only once and only at 100% completion.
- Assessment scores are recorded but do not block completion in the MVP.
- A learner may not create duplicate reviews for the same course unless an explicit edit policy is added.

## Primary use-case contracts

| Use case | Input | Result |
|---|---|---|
| Submit course | instructor, draft ID | submission ID and review state |
| Approve course | administrator, submission ID | published course ID |
| Enroll learner | learner, course ID, idempotency key | enrollment |
| Update progress | learner, lesson ID, client event ID, version | server progress version |
| Submit assessment | learner, quiz ID, answers | recorded score |
| Issue certificate | learner, course ID | certificate or not-eligible result |
| Submit review | learner, course ID, rating, text | review in moderation state |
| Query analytics | instructor/admin, scope, period | derived report |

## Failure and transaction rules

- Enrollment, progress, approval, and certificate issuance use a database transaction.
- Domain events are written to an outbox in the same transaction as their source change.
- Event consumers are idempotent and retryable.
- External provider failures are translated into stable application errors.
- Read-model or analytics failure must not roll back a learner’s core transaction.

## Approval scope

This defines module responsibilities and contracts. It does not authorize product-code implementation until the module design and database design are approved.

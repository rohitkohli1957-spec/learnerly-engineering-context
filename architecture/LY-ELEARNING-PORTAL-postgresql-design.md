# LY-ELEARNING-PORTAL — PostgreSQL Schema Baseline

Project ID: `LY-ELEARNING-PORTAL`
Status: High-level design approved; detailed schema draft
Approved by: User
Approval date: 2026-12-26
Source: `architecture/LY-ELEARNING-PORTAL-module-design.md`

## Schema organization

Use one PostgreSQL database with ownership-oriented schemas or clearly prefixed tables. The initial recommendation is one database with these logical schemas:

- `identity`
- `catalog`
- `authoring`
- `moderation`
- `enrollment`
- `learning`
- `assessment`
- `certification`
- `goals`
- `reviews`
- `analytics`
- `shared`

The deployment may begin with a single database user, but application code must respect schema ownership.

## Core tables and keys

| Schema | Tables | Important relationships |
|---|---|---|
| identity | `users`, `roles`, `user_roles`, `profiles` | user-to-role, one profile per user |
| catalog | `categories`, `published_courses`, `course_categories` | course-to-category |
| authoring | `course_drafts`, `course_sections`, `lessons`, `content_items` | draft → sections → lessons → content |
| moderation | `course_submissions`, `moderation_decisions` | draft submission and decision history |
| enrollment | `enrollments`, `enrollment_transactions` | unique learner/course enrollment |
| learning | `lesson_progress`, `course_progress` | learner enrollment and lesson state |
| assessment | `quizzes`, `quiz_questions`, `assessment_attempts`, `assessment_answers` | quiz and learner attempts |
| certification | `certificates` | unique learner/course certificate |
| goals | `learner_goals` | many goals per learner |
| reviews | `course_reviews`, `review_moderation` | one active review per learner/course initially |
| analytics | `course_metrics_daily`, `course_metrics_summary` | derived, rebuildable reporting data |
| shared | `outbox_events`, `audit_records` | event delivery and traceability |

## Required constraints

- UUID primary keys for externally referenced entities.
- `users.email` unique and case-normalized.
- `user_roles` unique on `(user_id, role_id)`.
- `enrollments` unique on `(learner_id, course_id)`.
- `lesson_progress` unique on `(enrollment_id, lesson_id)`.
- `certificates` unique on `(learner_id, course_id)`.
- Ratings constrained to an agreed range, initially 1–5.
- Progress percentage constrained from 0 to 100.
- All timestamps stored as `timestamptz` in UTC.
- State fields use controlled values or PostgreSQL enums only where migration changes are acceptable.
- Foreign keys use restrictive deletion by default; business-safe archival is preferred.
- Every mutable aggregate has `created_at` and `updated_at`.

## Important indexes

- `identity.users(lower(email))`
- `catalog.published_courses(status, published_at)`
- `catalog.published_courses(category_id, status)` where applicable
- `authoring.course_drafts(instructor_id, status)`
- `enrollment.enrollments(learner_id, status)`
- `enrollment.enrollments(course_id, status)`
- `learning.lesson_progress(enrollment_id, updated_at)`
- `assessment.assessment_attempts(learner_id, quiz_id, created_at)`
- `reviews.course_reviews(course_id, status, created_at)`
- `shared.outbox_events(status, occurred_at)`
- analytics query indexes by `(course_id, metric_date)` and `(instructor_id, metric_date)`

## Transaction boundaries

- Course approval and publication update moderation state and catalog visibility atomically.
- Enrollment and its simulated transaction record commit atomically with `EnrollmentCreated` in the outbox.
- Progress update and completion recalculation commit atomically with `ProgressUpdated` and, when applicable, `CourseCompleted`.
- Certificate issuance commits the certificate and `CertificateIssued` event atomically.
- Analytics projections are eventually consistent and never required for the source transaction to succeed.

## Migration strategy

Use ordered, reviewed migrations. Each migration must have an upgrade path, a verification query, and a rollback or forward-fix strategy. Destructive changes require a staged expand–migrate–contract process.

1. Create schemas, extensions, and shared identity types.
2. Create identity and catalog tables.
3. Add authoring and moderation tables.
4. Add enrollment, learning, assessment, and certification tables.
5. Add goals, reviews, analytics, and outbox tables.
6. Add non-blocking indexes after baseline data validation where needed.

## Data retention and deletion

The product must define retention rules before production. Until then, use soft archival for courses, moderation records, certificates, and reviews where auditability matters. Learner deletion behavior must be designed with certificate and reporting requirements before implementation.

## Schema diagram

See [`diagrams/06-postgresql-logical-model.puml`](diagrams/06-postgresql-logical-model.puml). This is a logical model, not an implementation-ready migration.

## Approval scope

This is a schema baseline. It does not authorize migrations or product-code changes until approved and refined into implementation-specific SQL.

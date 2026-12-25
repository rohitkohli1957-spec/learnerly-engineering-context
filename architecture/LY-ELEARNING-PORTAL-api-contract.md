# LY-ELEARNING-PORTAL — FastAPI API Contract

Project ID: `LY-ELEARNING-PORTAL`
Status: Approved
Approved by: User
Approval date: 2026-12-26
Owner: Backend Architect
Source: approved module and PostgreSQL designs

## API conventions

- Base path: `/api/v1`
- Format: JSON over HTTPS
- IDs: UUID strings
- Timestamps: ISO-8601 UTC
- List responses use `{items, page, page_size, total}`.
- Mutating requests return the resulting resource or an explicit operation result.
- API schemas are separate from PostgreSQL models.
- All mutating requests accept a correlation ID; enrollment and progress also require an idempotency/client event ID where specified.

## Standard error contract

```json
{
  "error": {
    "code": "ENROLLMENT_NOT_ALLOWED",
    "message": "The learner cannot enroll in this course.",
    "correlation_id": "uuid",
    "field_errors": []
  }
}
```

Common status codes: `200` successful query/update, `201` created, `202` accepted for asynchronous work, `400` invalid request, `401` unauthenticated, `403` forbidden, `404` not found, `409` conflict/idempotency mismatch, `422` validation failure, `500` unexpected server error.

## Identity and profile

### `GET /me`

Returns the current actor profile and roles. Owner: `identity`.

### `PATCH /me`

Updates permitted profile fields: `display_name`, `bio`, `avatar_url`, and `career_summary`. Returns `200 ProfileResponse`.

## Course catalog

### `GET /courses`

Query parameters: `query`, `category_id`, `instructor_id`, `page`, `page_size`, `sort`. Returns only published courses.

### `GET /courses/{course_id}`

Returns course details, instructor summary, sections/lesson summaries, categories, rating summary, and publication metadata. It must not expose private draft data.

## Instructor authoring

### `POST /instructor/courses`

Creates a draft. Body: `title`, `description`, optional `category_ids`. Returns `201 CourseDraftResponse`.

### `PATCH /instructor/courses/{draft_id}`

Updates an owned draft. Uses optimistic `version`; stale versions return `409 DRAFT_VERSION_CONFLICT`.

### `POST /instructor/courses/{draft_id}/sections`

Creates a course section. Body: `title`, `sort_order`.

### `POST /instructor/sections/{section_id}/lessons`

Creates a lesson. Body: `title`, `lesson_type`, `sort_order`, `is_required`.

### `PUT /instructor/lessons/{lesson_id}/content`

Upserts video, document, or quiz content metadata. Binary upload handling is behind the media adapter and is not defined by this contract.

### `POST /instructor/courses/{draft_id}/submit`

Submits a complete draft for administrator approval. Returns `202 SubmissionResponse`.

## Administration and moderation

### `GET /admin/course-submissions`

Lists submissions filtered by `status`, `submitted_from`, `submitted_to`, and pagination.

### `POST /admin/course-submissions/{submission_id}/approve`

Approves and publishes a valid course. Returns `200 PublishedCourseResponse` and records an audit event.

### `POST /admin/course-submissions/{submission_id}/reject`

Body: `{ "reason": "..." }`. Returns `200 ModerationDecisionResponse`.

### `GET /admin/users`, `GET /admin/categories`, `GET /admin/reviews`, `GET /admin/certificates`

Administrative list and management endpoints. Each operation enforces administrator authorization and audit logging.

## Enrollment

### `POST /courses/{course_id}/enroll`

Headers: `Idempotency-Key`. Body is empty for the simulated MVP flow. Returns `201 EnrollmentResponse`; repeated requests with the same key return the original result.

### `GET /me/enrollments`

Lists the current learner’s enrollments with status and progress summary.

### `GET /me/enrollments/{enrollment_id}`

Returns one enrollment and access status. Learners may access only their own enrollments.

## Learning and progress

### `GET /courses/{course_id}/content`

Returns learning content metadata only when the current learner has an active enrollment or the caller is the owning instructor/administrator.

### `PUT /me/enrollments/{enrollment_id}/lessons/{lesson_id}/progress`

Body:

```json
{
  "client_event_id": "uuid",
  "client_version": 12,
  "position_seconds": 240,
  "percent_complete": 65.5,
  "is_complete": false,
  "occurred_at": "2026-12-26T10:00:00Z"
}
```

The endpoint validates ownership and lesson membership, deduplicates `client_event_id`, applies monotonic completion, and returns the server version. Duplicate events are safe to retry.

## Assessments

### `GET /lessons/{lesson_id}/quiz`

Returns quiz questions without exposing answer keys.

### `POST /quizzes/{quiz_id}/attempts`

Body: answer selections and optional client attempt ID. Returns score and answer feedback according to product policy. Scores are recorded; no passing score blocks completion in the MVP.

### `GET /me/quizzes/{quiz_id}/attempts`

Returns the current learner’s attempts only.

## Certificates

### `GET /me/certificates`

Lists certificates issued to the current learner.

### `POST /courses/{course_id}/certificate`

Idempotently evaluates completion. Issues a certificate only when course progress is 100%; otherwise returns `409 CERTIFICATE_NOT_ELIGIBLE`.

### `GET /certificates/{certificate_number}`

Returns public verification metadata without exposing private learner profile information.

## Goals

### `GET /me/goals`, `POST /me/goals`, `PATCH /me/goals/{goal_id}`, `DELETE /me/goals/{goal_id}`

Learners may manage multiple career and certification goals. Deletion should archive the goal rather than remove audit history.

## Reviews and ratings

### `GET /courses/{course_id}/reviews`

Returns approved reviews with pagination and rating summary.

### `POST /courses/{course_id}/reviews`

Body: `{ "rating": 1, "review_text": "..." }`. Requires an enrollment. Initial MVP allows one review per learner/course and returns `409 REVIEW_ALREADY_EXISTS` for duplicates.

### `PATCH /me/reviews/{review_id}`

Allows the author to edit an existing review subject to moderation policy.

## Analytics

### `GET /instructor/courses/{course_id}/analytics`

Instructors may query only courses they own. Parameters: `from`, `to`, `granularity`. Returns views, enrollments, active learners, completion rate, assessment score distribution, certificates, rating average, and review counts.

### `GET /admin/analytics`

Administrators may query platform-level or course-level analytics with the same time filters.

Analytics responses are derived and may be eventually consistent. They must include `generated_at` and projection freshness metadata.

## Authorization matrix

| Resource | Learner | Instructor | Administrator |
|---|---:|---:|---:|
| Published catalog | read | read | read/write |
| Own profile | read/write | read/write | manage |
| Course drafts | none | own read/write | review |
| Course approval | none | submit only | approve/reject |
| Own enrollment/progress | read/write | none | support access |
| Assessment attempts | own | course summary only | manage/report |
| Certificates | own | course summary | manage/report |
| Reviews | own create/edit | read summary | moderate |
| Analytics | own learning summary | own courses | platform |

## Contract testing requirements

- Generate and review OpenAPI from route schemas.
- Test every endpoint for success, validation, unauthorized, forbidden, not found, and conflict cases.
- Test idempotency for enrollment, progress, and certificate issuance.
- Test pagination limits and stable ordering.
- Test that private draft data and quiz answer keys are never exposed.
- Test API contracts against the Flutter clients before integration release.

## Deferred API decisions

- Authentication and token mechanism
- Exact media upload/download endpoints
- Whether admin support access to learner data is read-only or operational
- Search relevance and filtering implementation
- Public certificate verification privacy policy

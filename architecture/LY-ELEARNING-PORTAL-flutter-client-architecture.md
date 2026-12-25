# LY-ELEARNING-PORTAL — Flutter Client Architecture

Project ID: `LY-ELEARNING-PORTAL`
Status: Draft for review
Source: approved API contract and solution architecture

## 1. Client strategy

Mobile is the first delivery target. Learner and instructor experiences should follow the existing Flutter application conventions. Web is a later delivery target using the same domain-oriented feature boundaries and API contracts where the Flutter project supports it.

The client is not the source of truth for enrollment, progress, certificates, or moderation. It presents server state and queues safe synchronization operations when connectivity is unavailable.

## 2. Feature modules

- `identity`: session state, profile, role-aware navigation
- `catalog`: course search, categories, course details
- `authoring`: instructor drafts, sections, lessons, content metadata
- `moderation`: administrator submission and decision screens
- `enrollment`: simulated enrollment and learner course list
- `learning`: course content, lesson player, progress state
- `assessment`: quiz presentation, attempts, scores
- `certification`: certificate list, detail, verification view
- `goals`: career and certification goals
- `reviews`: ratings and written reviews
- `analytics`: instructor/admin course reports

Each feature should separate presentation, state/application logic, repositories, API DTOs, and local persistence. Exact folder names should follow the existing mobile repository conventions.

## 3. Client layers

```text
Screens / widgets
        |
Feature state/controllers
        |
Use cases / feature services
        |
Repositories
        |------------- Remote API client
        |------------- Local SQLite/cache adapter
        |------------- Sync queue
```

UI widgets must not call HTTP or SQLite directly. Repositories translate API DTOs and local records into feature models. State controllers expose loading, data, empty, error, and retry states.

## 4. Screen-to-API mapping

| Client area | Main screens | API contract |
|---|---|---|
| Learner home | catalog, search, categories | `GET /courses` |
| Course details | overview, lessons, rating summary | `GET /courses/{course_id}` |
| Enrollment | enroll, my courses | `POST /courses/{id}/enroll`, `GET /me/enrollments` |
| Learning | course content, lesson progress | `GET /courses/{id}/content`, progress `PUT` |
| Assessment | quiz, result, attempts | quiz and attempt endpoints |
| Certificates | certificate list/detail | certificate endpoints |
| Goals | goal list/create/edit | goals endpoints |
| Reviews | review list/create/edit | review endpoints |
| Instructor | drafts, editor, submissions | instructor endpoints |
| Administrator | submissions, moderation, reports | admin endpoints |

## 5. State ownership

- Remote server state: courses, enrollments, progress, certificates, reviews, analytics.
- Session state: current user, roles, token/session status.
- Ephemeral UI state: selected tab, form validation, player controls.
- Local cache: recently viewed catalog, course metadata, learner progress snapshot.
- Sync queue: unsent progress events with idempotent client event IDs.

Cached data must show freshness or sync status where stale data could mislead the learner.

## 6. Progress synchronization

When a learner completes or advances a lesson:

1. Update the local UI optimistically.
2. Persist a progress event locally with `client_event_id` and `client_version`.
3. Send the event to the FastAPI progress endpoint.
4. On success, store the server version and remove the acknowledged queue item.
5. On timeout or offline state, retain the event and retry with backoff.
6. On conflict, refresh server progress, preserve server completion, and reconcile pending events.

Completion is monotonic: a client must not overwrite completed progress with an earlier incomplete state.

## 7. Offline and failure behavior

The MVP supports resilient synchronization, not unrestricted offline course delivery. The client may display cached course metadata and queued progress, but access to uncached media and server-authoritative operations requires connectivity.

Every feature needs explicit empty, loading, offline, unauthorized, forbidden, not-found, validation, and retry states. Error messages should use server error codes where possible and include the correlation ID for support diagnostics.

## 8. Role-aware navigation

- Learner: catalog, my learning, goals, certificates, profile.
- Instructor: course drafts, authoring, submissions, course analytics, profile.
- Administrator: moderation, users, categories, reviews, certificates, analytics.

Role checks must exist in navigation and presentation, but server authorization remains authoritative.

## 9. API client rules

- One shared API client handles base URL, serialization, correlation IDs, authentication/session headers, timeouts, and error conversion.
- Feature repositories call typed endpoint methods rather than building URLs in widgets.
- DTOs are versioned with the API contract and mapped to domain models.
- Mutating calls use idempotency keys or client event IDs as required by the API contract.
- Request cancellation should be supported for search and rapidly changing screens.

## 10. Testing strategy

- Widget tests for loading, empty, error, role, and accessibility states.
- Unit tests for controllers, repositories, DTO mapping, and sync conflict handling.
- API contract tests against the approved OpenAPI contract.
- SQLite/cache tests for queue durability and retry behavior.
- Integration tests for browse → enroll → learn → progress → certificate.
- Instructor tests for draft → submit → approval result.
- Administrator tests for moderation and reporting access.

## 11. Delivery increments

1. API client foundation, session/profile, shared error handling.
2. Learner catalog, course details, simulated enrollment.
3. Learning content and progress synchronization.
4. Assessments, certificates, goals, reviews.
5. Instructor authoring and submission workflow.
6. Administrator moderation and reports.
7. Instructor/admin analytics.
8. Web client adaptation after mobile journeys stabilize.

## 12. Decisions still required

- Existing state-management library and navigation approach to preserve.
- Exact SQLite schema and migration strategy for cache/sync queue.
- Authentication/session implementation.
- Whether video playback is native or provider-backed.
- Accessibility target and supported device ranges.
- Web delivery framework and shared-code strategy.

## Approval scope

This document defines client boundaries and behavior. It does not authorize Flutter product-code changes until approved and mapped to a specific repository and implementation plan.

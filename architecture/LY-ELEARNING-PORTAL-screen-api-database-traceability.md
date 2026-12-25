# LY-ELEARNING-PORTAL — Screen, API, and Database Traceability

Project ID: `LY-ELEARNING-PORTAL`
Status: Draft for review
Source screens: `Asset-Scrreens/stitch_learnerly_e_learning_mobile_app_ui`
Related designs: Flutter client architecture, approved API contract, detailed PostgreSQL schema

## Traceability model

```text
Stitch screen
    ↓
Flutter feature/screen state
    ↓
FastAPI endpoint and response schema
    ↓
PostgreSQL owner tables or derived read model
```

Flutter must not read PostgreSQL directly. FastAPI owns validation, authorization, transactions, and response composition.

## Screen mapping

| Stitch screen | Flutter feature | API calls | Database source |
|---|---|---|---|
| Home | `home` | `GET /me`, `GET /me/enrollments`, `GET /me/recommendations`, `GET /me/career-paths` | `identity.users`, `identity.profiles`, `enrollment.enrollments`, `learning.course_progress`, `analytics.course_metrics_daily`, career-path read model |
| Explore Courses | `catalog` | `GET /courses?query=&category_id=&level=&skill=&sort=` | `catalog.published_courses`, `catalog.categories`, proposed `catalog.skills`, `catalog.course_skills`, rating summary read model |
| Course Details | `catalog.course_details` | `GET /courses/{course_id}`, `GET /courses/{course_id}/reviews`, `GET /courses/{course_id}/related`, `GET /courses/{course_id}/preview` | published course projection, authoring lesson metadata, `identity.profiles`, reviews, proposed skills/outcomes/related-course tables |
| Add to Learning Confirmation | `enrollment` | `POST /courses/{course_id}/enroll` | `enrollment.enrollments`, `enrollment.enrollment_transactions`, `shared.outbox_events` |
| My Learning | `learning.library` | `GET /me/enrollments` | `enrollment.enrollments`, `learning.course_progress`, `learning.lesson_progress`, course read model |
| Course Learning Player | `learning.player` | `GET /courses/{course_id}/content`, `PUT /me/enrollments/{enrollment_id}/lessons/{lesson_id}/progress` | authoring lessons/content, `enrollment.enrollments`, `learning.lesson_progress`, `learning.course_progress`, `shared.outbox_events` |
| Career Development | `goals` | `GET /me/goals`, `POST /me/goals`, `PATCH /me/goals/{goal_id}`, `GET /me/goals/{goal_id}/courses` | `goals.learner_goals`, proposed career-path and goal-course read models |
| Profile | `identity.profile` | `GET /me`, `PATCH /me` | `identity.users`, `identity.profiles` |

## Home screen data contract

The Home screen should be composed by the client from explicit API responses or a dedicated dashboard endpoint. The initial recommended approach is separate calls so each domain remains clear:

- Current learner: `GET /me`
- Continue learning: `GET /me/enrollments?status=active&sort=last_activity`
- Recommended courses: `GET /me/recommendations`
- Career paths: `GET /me/career-paths`
- Recently added/trending: `GET /courses?sort=recent` or `sort=trending`

If mobile performance requires one request later, add `GET /me/home` as a composition endpoint. It must compose domain-owned services and must not create a new data owner.

## Explore/search contract

```http
GET /api/v1/courses
  ?query=python
  &category_id=uuid
  &level=intermediate
  &skill=fastapi
  &language=en
  &min_rating=4
  &sort=relevance
  &page=1
  &page_size=20
```

Response fields required by the Stitch course cards:

```text
course_id, title, subtitle, thumbnail_url, instructor_summary,
category, level, language, duration_minutes, lesson_count,
rating_average, review_count, enrollment_state, progress_percent
```

The backend owns filtering, sorting, pagination, published visibility, and learner-specific enrollment state. Flutter debounces text input and renders the result states.

## Course details contract

`GET /courses/{course_id}` should return:

- Course title, description, thumbnail, category, level, language
- Duration and lesson count
- Instructor summary and rating
- Skills and learning outcomes
- Preview lesson metadata
- Curriculum sections and lesson summaries
- Enrollment state and current progress for the authenticated learner
- Related course summaries

Private draft fields, quiz answer keys, and unauthorized learner data must not be included.

## Proposed database refinements from the screens

The approved baseline requires these additions or explicit read models:

| Need from screens | Proposed owner | Proposed structure |
|---|---|---|
| Skills chips | catalog | `skills`, `course_skills` |
| What you will learn | catalog/authoring | `course_learning_outcomes` |
| Save/bookmark control | catalog or learner preferences | `course_bookmarks` with unique `(learner_id, course_id)` |
| Preview lesson | authoring/catalog | `is_preview` on lesson or `course_preview_lessons` |
| Rating/review summary | reviews/catalog projection | `course_rating_summary` derived from approved reviews |
| Related courses | catalog | `course_related_courses` or derived recommendation projection |
| Career paths | goals/catalog | `career_paths`, `career_path_courses` |
| Goal course recommendations | goals/catalog | `learner_goal_courses` or derived read model |
| Trending/recent courses | analytics/catalog | course views and daily metric projection |
| Thumbnail and media | authoring/catalog | media reference fields, not binary content in transactional tables |

## State and synchronization mapping

| Screen state | Server authority | Client behavior |
|---|---|---|
| Enrollment confirmation | `enrollment.enrollments` | show server result; retry with idempotency key |
| Course progress | `learning.lesson_progress`, `learning.course_progress` | optimistic UI, SQLite queue, retry by client event ID |
| Certificate eligibility | `certification.certificates` and completion service | never calculate eligibility only in Flutter |
| Review submitted | `reviews.course_reviews` | show pending moderation state |
| Bookmark state | `course_bookmarks` | optimistic toggle with rollback on failure |
| Search results | catalog query/read model | cache recent results only |

## Missing screens required for complete MVP traceability

The current Stitch set does not cover:

- Login and session handling
- Assessment attempt and score result
- Certificate list/detail
- Review creation/editing
- Instructor authoring and submission
- Administrator moderation
- Empty, loading, offline, unauthorized, and error variants
- Web responsive layouts

These screens require the same mapping before their implementation is considered complete.

## Implementation order

1. Catalog read model and PostgreSQL course/content tables
2. Explore search and course details APIs
3. Enrollment and My Learning APIs
4. Progress synchronization and learning player APIs
5. Goals and career-path read models
6. Reviews, ratings, bookmarks, and certificates
7. Recommendations and analytics projections
8. Missing role-specific screens

## Approval boundary

This document is a traceability design. It identifies schema refinements and API additions but does not authorize migrations or Flutter/backend implementation until approved.

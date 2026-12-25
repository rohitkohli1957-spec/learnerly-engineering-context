# LY-ELEARNING-PORTAL — Stitch Screen Review

Project ID: `LY-ELEARNING-PORTAL`
Status: Reviewed design baseline
Source: `Asset-Scrreens/stitch_learnerly_e_learning_mobile_app_ui`

## Screens reviewed

| Stitch screen | Client feature | Primary API |
|---|---|---|
| Home | learner dashboard, continue learning, recommendations, career paths | `GET /me`, `GET /me/enrollments`, `GET /courses`, `GET /me/goals` |
| Explore Courses | search, category filters, level filters, sorting | `GET /courses` |
| Course Details | course metadata, preview, lessons, instructor, ratings, enrollment CTA | `GET /courses/{course_id}`, `GET /courses/{course_id}/reviews` |
| Add to Learning Confirmation | simulated enrollment confirmation | `POST /courses/{course_id}/enroll` |
| My Learning | active courses, progress, continue learning | `GET /me/enrollments` |
| Course Learning Player | lesson content and progress | `GET /courses/{course_id}/content`, progress `PUT` |
| Career Development | goals and learning paths | `GET /me/goals`, `POST /me/goals` |
| Profile | learner profile and account details | `GET /me`, `PATCH /me` |

## Design observations

- The design is mobile-first and aligns with the approved learner navigation: Home, Explore, My Learning, Career, and Profile.
- The visual design uses a consistent purple/indigo brand system, card-based course presentation, filter chips, progress indicators, and bottom navigation.
- Course cards require title, instructor, duration, lesson count, level, rating, review count, thumbnail, and enrollment state from the Catalog API.
- The home screen combines transactional learner state with derived recommendations and career-path data; the client should load these through separate repositories and compose the view model.
- The course details screen includes a preview lesson and expandable curriculum. Preview access must be explicitly represented by the backend rather than inferred from the client.
- The learning player needs progress queue and synchronization behavior defined in the Flutter client architecture.
- The “Cloud Architecture with AWS” course shown in the design is sample course content, not an architectural technology decision for Learnerly.

## Gaps before implementation

The current Stitch set does not yet cover:

- Login/session and role selection
- Instructor course authoring and submission
- Administrator course approval/rejection
- Assessment attempt and score screens
- Certificate issuance and certificate detail
- Review creation/editing and moderation states
- Search empty/error/offline states
- Progress conflict and synchronization feedback
- Learner goal creation/editing states
- Web responsive layouts

## Required design-to-API rules

1. Search and filtering remain backend-owned; Flutter sends debounced query/filter parameters.
2. Course cards must distinguish `published`, `enrolled`, and `completed` states from API data.
3. “Add to Learning” uses the simulated enrollment endpoint and must be idempotent.
4. Progress shown in My Learning and the player must come from the synchronized enrollment/progress model.
5. The client must not calculate certificate eligibility independently; it displays the Certification API result.
6. Ratings and review counts are catalog summaries; review details come from the Reviews API.
7. Career paths shown on Home are derived from learner goals and course relationships; the first implementation should treat them as API data, not hard-coded UI content.

## Recommended next design work

- Define loading, empty, error, offline, and unauthorized variants for every screen.
- Add the missing assessment, certificate, instructor, and administrator flows to Stitch.
- Define the responsive web variants after the mobile screen states are approved.
- Map the final visual tokens and image assets into the existing Flutter project without changing its architecture broadly.

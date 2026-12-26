# LY-ELEARNING-PORTAL Home Screen Requirements

## Purpose

Define the customer-facing Home screen behavior for the Padhai mobile application. The Stitch Home HTML and screen asset are the visual source of truth.

## Required Home sections

1. Dynamic greeting: `Welcome, {display_name}`.
2. Learner avatar.
3. Notification icon and unread indicator.
4. Course search bar: `What do you want to learn today?`.
5. Career promotion banner: `Build skills for your next career move.`.
6. Continue Learning section.
7. Recommended Courses horizontal carousel.
8. Trending Courses horizontal carousel.
9. Recently Added Courses horizontal carousel.
10. Five-tab navigation: Home, Explore, My Learning, Career, Profile.

## Continue Learning data

The section must be based on authenticated learner data and display:

- Enrolled course.
- Current or next lesson.
- Completed lesson count.
- Total lesson count.
- Progress percentage.
- Resume action.

## Course carousel requirements

Recommended, Trending, and Recently Added sections must use horizontally scrollable cards. Each card should show:

- Course thumbnail.
- Course title.
- Level.
- Rating when available.
- Instructor when available.
- Duration.
- View Course action.

The same reusable `CourseHorizontalCard` component must be used by all three sections. Do not duplicate card implementations in individual screens.

## Content ownership

Home must not hardcode categories, career paths, course lists, recommendations, or user names.

The Flutter client may compose multiple backend responses. A single Home aggregation endpoint is not required for the MVP.

## API mapping

| Home need | API | Status/notes |
|---|---|---|
| User greeting | `GET /api/v1/auth/me` | Uses `display_name`. |
| Continue Learning | `GET /api/v1/me/enrollments` | Uses enrollment and progress data. |
| Recommendations | `GET /api/v1/me/recommendations` | Authenticated learner data. |
| Trending courses | `GET /api/v1/courses?sort=trending` | Backend sorting required. |
| Recently added | `GET /api/v1/courses?sort=recent` | Uses publication date. |
| Search | `GET /api/v1/courses?query={text}` | Used by Explore/Search. |
| Categories | `GET /api/v1/categories` | Used by Explore/Search, not Home. |

## Loading behavior

- Initial application boot may use a centered spinner.
- Each Home section must load independently.
- Course sections must use skeleton cards while loading.
- Enrollment and resume actions must show button-level progress.
- Background progress synchronization must use an inline indicator.
- A failed section must show an inline retry state without blocking the rest of Home.

## Empty and error behavior

- No continue-learning course: show an empty learning-state card.
- No recommendations: show an empty recommendation state.
- No trending or recent courses: show an inline empty state.
- API failure: show a retry action for the affected section.

## Reusable components

Required shared components:

```text
AppLoading
LoadingButton
AppErrorState
AppEmptyState
CourseHorizontalCard
CategoryChip
SectionHeading
AppBottomNavigation
```

Screens must compose these components instead of defining duplicate visual or loading behavior.

## Acceptance criteria

- The greeting uses the authenticated user's display name.
- Home contains no hardcoded category list or course list.
- Recommended, Trending, and Recently Added are horizontally scrollable.
- Each carousel uses reusable course cards.
- Categories are shown on Explore/Search, not Home.
- All sections have loading, empty, error, and retry states.
- The five-tab footer is present and Career navigates to Career Growth.
- The screen is verified against the Stitch Home HTML and screenshot on a physical Android device.

# LY-ELEARNING-PORTAL Home Screen Implementation Status

Reference requirements:

- [Home screen requirements](../requirements/LY-ELEARNING-PORTAL-home-screen-requirements.md)
- Stitch Home HTML and assets under `Asset-Scrreens/stitch_learnerly_e_learning_mobile_app_ui/1._home/`

## Status legend

- `Not Started`: no implementation has been verified.
- `In Progress`: implementation has started but acceptance criteria are incomplete.
- `Blocked`: implementation cannot continue because of a dependency or decision.
- `Complete`: implementation and relevant validation are verified.

## Task status

| ID | Task | Repository | Status | Evidence / notes |
|---|---|---|---|---|
| H-01 | Read and baseline the Stitch Home HTML and screenshot | Context | Complete | HTML and screenshot reviewed. |
| H-02 | Define Home requirements and API mapping | Context | Complete | `requirements/LY-ELEARNING-PORTAL-home-screen-requirements.md`; commit `bf96506`. |
| H-03 | Verify authenticated user profile data | Backend/Mobile | Complete | `GET /api/v1/auth/me` returns `display_name`; Flutter stores profile data. |
| H-04 | Render `Welcome, {display_name}` on Home | Mobile | Complete | Profile is passed through `MainShell`; Home renders `display_name` with a safe fallback. Flutter analyzer/tests passed; widget coverage added. |
| H-05 | Verify learner enrollment and progress response | Backend/Mobile | Complete | Enrollment response now includes progress percent, completed/total lesson counts, and next lesson ID; Flutter handles the backend array response. Backend 6 tests and Flutter analyzer/tests passed. |
| H-06 | Render Continue Learning from enrollment/progress data | Mobile | Complete | Home selects the enrolled course and uses backend completed lesson count/current lesson ID with local fallback. Flutter analyzer/tests passed. |
| H-07 | Add categories API | Backend | Complete | `GET /api/v1/categories`; commit `af50ab7`. |
| H-08 | Load categories from backend on Explore/Search | Mobile | Not Started | Explore still has local category filter values. |
| H-09 | Add recent/trending course query support | Backend | Complete | `GET /api/v1/courses?sort=recent` and `sort=trending`; commit `af50ab7`. |
| H-10 | Load recommended courses from backend | Mobile | Not Started | Existing API client support is not yet wired into Home sections. |
| H-11 | Load trending courses from backend | Mobile | Not Started | Endpoint exists; Home still receives one general course list. |
| H-12 | Load recently added courses from backend | Mobile | Not Started | Endpoint exists; Home still receives one general course list. |
| H-13 | Render Recommended horizontal carousel | Mobile | Complete | Home receives recommendation IDs from `GET /api/v1/me/recommendations` and maps them to reusable horizontal course cards. |
| H-14 | Render Trending horizontal carousel | Mobile | Complete | Home receives courses from `GET /api/v1/courses?sort=trending` and uses reusable horizontal course cards. |
| H-15 | Render Recently Added horizontal carousel | Mobile | Complete | Home receives courses from `GET /api/v1/courses?sort=recent` and uses reusable horizontal course cards. |
| H-16 | Remove hardcoded categories from Home | Mobile | Not Started | Home still contains local category chips. |
| H-17 | Add shared loading components | Mobile | Complete | Shared `AppLoading` and `LoadingButton` are present and reused by the app’s loading/action flows. Flutter analyzer/tests passed. |
| H-18 | Add shared error and retry components | Mobile | Not Started | No common `AppErrorState` implementation verified. |
| H-19 | Add shared empty-state component | Mobile | Not Started | No common `AppEmptyState` implementation verified. |
| H-20 | Add five-tab footer | Mobile | Complete | Home, Explore, My Learning, Career, Profile; commit `892c96d`. |
| H-21 | Verify Home loading states | Mobile | Not Started | Requires section-level API loading integration. |
| H-22 | Verify Home empty and error states | Mobile | Not Started | Requires section-level API loading integration. |
| H-23 | Add Home widget tests | Mobile | Not Started | Existing widget tests cover basic dashboard navigation only. |
| H-24 | Verify backend tests | Backend | Complete | `pytest -q`: 5 passed after backend API changes. |
| H-25 | Verify Flutter analyzer and tests | Mobile | Complete | `flutter analyze`: no issues; `flutter test`: all tests passed after latest verified run. |
| H-26 | Build and inspect Home on physical Android device | Mobile | Not Started | APK builds have been performed, but final Stitch comparison is pending. |
| H-27 | Update this status document after every verified task batch | Context | Complete | Updated after the verified Home data batch. |

## Update protocol

After completing a task:

1. Change its status in this table.
2. Add the implementation commit or verification command to `Evidence / notes`.
3. Update the date and batch summary below.
4. Do not mark a task `Complete` based only on code creation; run the relevant test or device verification.

## Batch history

| Batch | Date | Completed tasks | Validation |
|---|---|---|---|
| Baseline and contract | 2026-12-26 | H-01, H-02, H-07, H-09, H-20, H-24, H-25 | Backend tests and Flutter analyzer/tests passed. |
| H-04 dynamic greeting | 2026-12-26 | H-04 | `flutter analyze` passed; `flutter test` passed (3 tests). Authenticated and fallback greeting widget coverage added. |
| H-05 enrollment contract | 2026-12-26 | H-05 | `python3 -m pytest -q` passed (6 tests); `flutter analyze` and `flutter test` passed. Backend/mobile enrollment response contract verified. |
| Home data batch | 2026-12-26 | H-06, H-13, H-14, H-15, H-17 | Flutter analyzer/tests passed; Home now uses enrollment progress and endpoint-specific course lists. |

## Current summary

- Complete: 16 tasks
- In Progress: 0 tasks
- Not Started: 11 tasks
- Blocked: 0 tasks

This summary must be recalculated whenever the task table changes.

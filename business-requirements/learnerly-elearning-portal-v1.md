# Learnerly E-Learning Portal — Business Requirements Draft

Document ID: `BR-LY-001`  
Version: `0.1`  
Status: `APPROVED FOR ARCHITECTURE`  
Date: `2026-12-26`

## 1. Product vision

Learnerly will be a multi-sided e-learning marketplace where learners discover and
purchase courses, complete lessons, track progress, pursue career goals, and work
toward certification goals. The experience should support a course marketplace similar
to Udemy while preserving Learnerly's own learning and career-planning identity.

## 2. Users and roles

### Learner

Browses courses, purchases access, studies lessons, tracks progress, sets career and
certification goals, and receives certificates when completion criteria are satisfied.

### Instructor

Creates courses, organizes lessons, submits courses for approval, maintains course
content, and views learner engagement metrics.

### Administrator

Manages users, categories, skills, course approvals, content moderation, purchases,
refund decisions, certificates, and platform reporting.

## 3. Goals and success measures

| Goal | Initial measure |
|---|---|
| Learners can find relevant learning | Course search and recommendation usage |
| Learners can complete learning | Enrollment-to-completion rate |
| Learners can see progress | Progress accuracy and resume success |
| Learners can pursue career outcomes | Goal creation and recommended-course engagement |
| Instructors can publish useful content | Approved courses and learner completion rate |
| Platform can operate safely | Successful purchase, refund, moderation, and certificate workflows |

Exact targets are open decisions and must be agreed before architecture finalization.

## 4. Functional requirements

### Learner and identity

- `LRN-001`: A learner can create and manage a profile.
- `LRN-002`: A learner can access only the courses and features allowed for their account.
- `LRN-003`: The platform must preserve the learner's existing profile and progress migration path.

### Course marketplace

- `COURSE-001`: Learners can browse published courses.
- `COURSE-002`: Learners can search and filter courses by category, level, price, duration,
  rating, and relevant skills when those fields exist.
- `COURSE-003`: A course detail page shows title, description, instructor, curriculum,
  preview content, price, and requirements.
- `COURSE-004`: Only approved and published courses appear in the marketplace.

### Purchase and access

- `PURCHASE-001`: A learner can purchase a course.
- `PURCHASE-002`: Access is granted only after a successful purchase is recorded.
- `PURCHASE-003`: A learner can view purchase history and purchased courses.
- `PURCHASE-004`: Refund rules must define whether access is revoked after a refund.

### Learning and progress

- `PROGRESS-001`: A course contains ordered sections and lessons.
- `PROGRESS-002`: A learner can start, pause, resume, and complete lessons.
- `PROGRESS-003`: The platform records lesson and course progress for the learner.
- `PROGRESS-004`: The learner can see course completion percentage and last learning position.
- `PROGRESS-005`: Course content updates must not corrupt historical learner progress.

### Career goals

- `CAREER-001`: A learner can select or define a target career goal.
- `CAREER-002`: A career goal can contain required or recommended skills.
- `CAREER-003`: The platform can recommend courses related to a career goal.
- `CAREER-004`: A learner can track progress toward the skills associated with a career goal.

### Certification goals and certificates

- `CERT-001`: A learner can define a certification goal.
- `CERT-002`: A certification goal can contain required learning areas or skills.
- `CERT-003`: The platform can recommend courses for a certification goal.
- `CERT-004`: A certificate is issued only when its defined completion criteria are met.
- `CERT-005`: Issued certificates remain verifiable after issuance.

### Instructor workflows

- `INST-001`: An instructor can create and edit a draft course.
- `INST-002`: An instructor can add sections, lessons, videos, and learning resources.
- `INST-003`: An instructor can set course metadata and pricing.
- `INST-004`: An instructor can submit a course for administrator review.
- `INST-005`: An instructor can view basic enrollment and completion metrics.

### Administration

- `ADMIN-001`: An administrator can approve, reject, publish, unpublish, and moderate courses.
- `ADMIN-002`: An administrator can manage categories, skills, users, certificates, and reports.
- `ADMIN-003`: The platform records important administrative and commerce actions for audit.

## 5. Non-functional requirements

- `NFR-001`: The mobile client and FastAPI backend must use explicit, versioned API contracts.
- `NFR-002`: Purchase, access, progress, and certificate data must be protected from unauthorized access.
- `NFR-003`: Progress updates should be durable and resilient to retries or intermittent connectivity.
- `NFR-004`: The platform must support clear error messages for purchase, access, and progress failures.
- `NFR-005`: The system must preserve existing repository conventions and avoid unnecessary rewrites.
- `NFR-006`: The initial architecture must keep the shared FastAPI backend as the only backend.

## 6. Business rules

- `RULE-001`: Unpublished courses cannot be purchased or displayed as marketplace offerings.
- `RULE-002`: Paid lesson content requires a valid entitlement or approved free preview rule.
- `RULE-003`: A learner's progress is scoped to that learner and course lesson.
- `RULE-004`: Certificate eligibility must be deterministic and auditable.
- `RULE-005`: Refund and entitlement behavior must be explicit before payment implementation.
- `RULE-006`: Learner, instructor, and administrator capabilities must be separated.

## 7. MVP boundary

### Included in the proposed MVP

- Learner profile
- Course catalogue and details
- Course purchase record
- Purchased-course access
- Sections, lessons, and progress tracking
- Course completion
- Basic internal certificates
- Instructor draft course creation
- Administrator course approval

### Deferred unless separately approved

- Subscriptions and memberships
- Coupons and promotions
- Instructor revenue sharing
- External certification-provider integrations
- Live classes and discussion forums
- Offline video downloads
- Advanced AI recommendations
- Multi-region tax and currency support

## 8. Assumptions

- The first client remains Flutter.
- The shared backend remains FastAPI.
- PostgreSQL is the planned server-side database, subject to architecture approval.
- Existing local SQLite data may need a migration or synchronization strategy.
- Payment-provider selection has not yet been made.
- The Instructor repository is not currently available for inspection.

## 9. Open decisions for review

1. Is the MVP one-time course purchase only, or does it include subscriptions?
2. Will payments be real in the MVP or initially simulated?
3. Will instructors receive revenue sharing?
4. Are certificates internal Learnerly certificates or external credentials?
5. Must every course receive administrator approval before publication?
6. Should progress synchronize between local SQLite and the backend?
7. Is offline learning required?
8. Can a learner have multiple career and certification goals?
9. Are ratings and reviews part of the MVP?
10. Which currencies, regions, tax, refund, and consumer-protection rules apply?

## 10. Review decision

This document is approved as the business baseline for architecture. Implementation still
requires a separately approved architecture and implementation plan.

Approval ID: `BR-LY-001-APPROVED`  
Approved by: `User`  
Approved date: `2026-12-26`

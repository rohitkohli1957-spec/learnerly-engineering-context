# Learnerly E-Learning Portal — Business Requirements Draft

Document ID: `BR-LY-001`  
Version: `0.3`  
Status: `DRAFT — SECURITY REQUIREMENTS DEFERRED`  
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
- `LRN-002`: Future scope: a learner can access only the courses and features allowed for their account.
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
- `NFR-002`: Future scope: purchase, access, progress, and certificate data must be protected from unauthorized access.
- `NFR-003`: Progress updates should be durable and resilient to retries or intermittent connectivity.
- `NFR-004`: The platform must support clear error messages for purchase, access, and progress failures.
- `NFR-005`: The system must preserve existing repository conventions and avoid unnecessary rewrites.
- `NFR-006`: The initial architecture must keep the shared FastAPI backend as the only backend.

## 6. Business rules

- `RULE-001`: Unpublished courses cannot be purchased or displayed as marketplace offerings.
- `RULE-002`: Future scope: paid lesson content requires a valid entitlement or approved free preview rule.
- `RULE-003`: A learner's progress is scoped to that learner and course lesson.
- `RULE-004`: Certificate eligibility must be deterministic and auditable.
- `RULE-005`: Refund and entitlement behavior must be explicit before payment implementation.
- `RULE-006`: Future scope: learner, instructor, and administrator capabilities must be separated.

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

## 8. Module-level business requirements

### 8.1 Identity and access

- `ID-001`: A person can register, sign in, sign out, and recover access.
- `ID-002`: Future scope: the platform distinguishes learner, instructor, and administrator capabilities.
- `ID-003`: A user can update profile, preferences, and notification settings.
- `ID-004`: Future scope: access to purchased learning content is evaluated server-side.
- `ID-005`: Future scope: account and authorization events are auditable.

### 8.2 Course catalog and discovery

- `CAT-001`: The catalog contains courses with title, description, level, category, price,
  instructor, skills, duration, and publication state.
- `CAT-002`: Learners can search, filter, sort, and view course details.
- `CAT-003`: A course can provide preview lessons before purchase.
- `CAT-004`: Only approved and published courses are discoverable as purchasable courses.
- `CAT-005`: Course changes preserve existing learner enrollments and progress.

### 8.3 Commerce and entitlement

- `COM-001`: A learner can place an order for an eligible course.
- `COM-002`: The platform records order status separately from payment-provider status.
- `COM-003`: A successful payment creates a course entitlement.
- `COM-004`: Duplicate payment callbacks do not create duplicate entitlements.
- `COM-005`: Learners can view order history, receipts, and refund status.
- `COM-006`: Refund and entitlement behavior is explicit and auditable.

### 8.4 Learning delivery and progress

- `LEARN-001`: A course contains ordered sections and lessons.
- `LEARN-002`: Lessons can contain video, text, downloadable resources, and completion rules.
- `LEARN-003`: A learner can resume from the last known position.
- `LEARN-004`: The platform records lesson started, lesson completed, and course completed states.
- `LEARN-005`: Progress updates are retry-safe and do not move backward accidentally.
- `LEARN-006`: Learners can view active, completed, and saved courses.

### 8.5 Career goals and skills

- `GOAL-001`: A learner can select or define one or more career goals.
- `GOAL-002`: A career goal maps to required and recommended skills.
- `GOAL-003`: A learner can record current skill confidence or evidence where supported.
- `GOAL-004`: The platform shows skill gaps between a learner's current state and goal.
- `GOAL-005`: The platform recommends courses connected to the missing skills.
- `GOAL-006`: A learner can track progress toward each career goal.

### 8.6 Certification goals and credentials

- `CRED-001`: A learner can create a certification goal with provider, name, and target date.
- `CRED-002`: A certification goal maps to required knowledge areas or skills.
- `CRED-003`: The platform recommends relevant courses for the certification goal.
- `CRED-004`: Internal certificates are issued only after defined completion criteria are met.
- `CRED-005`: Issued certificates have a unique verification identifier.
- `CRED-006`: A learner can view and share a verifiable certificate.

### 8.7 Instructor and course authoring

- `AUTHOR-001`: An instructor can create a draft course and manage its metadata.
- `AUTHOR-002`: An instructor can create, reorder, edit, and remove sections and lessons.
- `AUTHOR-003`: An instructor can attach approved media and learning resources.
- `AUTHOR-004`: An instructor can submit a draft for review and see review status.
- `AUTHOR-005`: An instructor cannot publish or alter administrator-owned publication state.
- `AUTHOR-006`: An instructor can view enrollment, progress, and completion metrics for owned courses.

### 8.8 Administration and moderation

- `ADMIN-004`: Administrators can manage users, roles, categories, skills, and course states.
- `ADMIN-005`: Administrators can approve, reject, request changes, publish, unpublish, or archive courses.
- `ADMIN-006`: Administrators can moderate reviews, reports, course content, and certificates.
- `ADMIN-007`: Administrators can inspect purchase, refund, entitlement, and audit records.
- `ADMIN-008`: Administrative actions require an identified administrator and are auditable.

### 8.9 Notifications and reporting

- `COMMS-001`: The platform can notify learners about purchase, progress, completion, and certificate events.
- `COMMS-002`: The platform can notify instructors about course review decisions.
- `COMMS-003`: Users can control non-essential notification preferences.
- `REPORT-001`: Administrators can view marketplace, learning, commerce, and completion metrics.
- `REPORT-002`: Future scope: reporting must not expose learner personal data beyond the administrator's authorization.

## 9. MVP scope clarification

The following items are not MVP feature scope. They are future product-policy or
commercial decisions and must not block the initial learning-portal architecture unless
the product owner later brings them into scope:

- Subscription plans
- Real payment-provider selection and production payment operations
- Instructor revenue sharing and payouts
- External certification-provider credentials
- Offline learning and downloadable video
- Ratings and reviews
- Multi-region currency, tax, refund, and consumer-protection policy

The MVP may use explicit development assumptions for course access, progress storage,
internal certificates, and administrator review so the core portal can be designed and
tested without implementing those future capabilities.

## 10. Decision log

The following are proposed product decisions. Only rows marked `Approved` are binding.

| ID | Decision | Proposed default | Status |
|---|---|---|---|
| `DEC-001` | Course access | Use an MVP entitlement/access placeholder; production commerce is later scope | Proposed |
| `DEC-002` | Instructor publication | Administrator approval is a future policy; MVP may use a controlled seed/admin workflow | Proposed |
| `DEC-003` | Progress ownership | Backend is the future source of truth; Flutter may cache locally for resilience | Proposed |
| `DEC-004` | Certificates | Internal Learnerly certificates are the future direction; MVP may use a completion record | Proposed |
| `DEC-005` | Goals | Multiple career and certification goals are supported in the product model, but advanced recommendations are later scope | Proposed |
| `DEC-006` | Platform backend | Keep one shared FastAPI backend with PostgreSQL persistence | Proposed |

## 11. Assumptions

- The first client remains Flutter.
- The shared backend remains FastAPI.
- PostgreSQL is the planned server-side database, subject to architecture approval.
- Existing local SQLite data may need a migration or synchronization strategy.
- Payment-provider selection has not yet been made.
- The Instructor repository is not currently available for inspection.

## 12. Deferred product decisions

1. Subscription versus one-time purchase model
2. Production payment provider and payment operations
3. Instructor revenue sharing and payout rules
4. Internal certificates versus external credentials
5. Formal administrator publication workflow
6. Local SQLite and backend synchronization policy
7. Offline learning and downloadable content
8. Ratings and reviews
9. Supported currencies, regions, tax, refunds, and consumer-protection rules

## 13. Review decision

Version 0.1 was approved as the business baseline. Version 0.2 added module-level
requirements and clarified the MVP boundary. Version 0.3 defers security requirements
from the current MVP and requires review before architecture proceeds.

Approval ID: `BR-LY-001-APPROVED` for version 0.1  
Approved by: `User`  
Approved date: `2026-12-26`  
Revision approval: `BR-LY-001-V0.2-APPROVED` for version 0.2  
Revision approved by: `User`  
Revision approved date: `2026-12-26`  
Version 0.3 approval: `TBD`

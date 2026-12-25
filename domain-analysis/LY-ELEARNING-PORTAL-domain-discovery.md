# LY-ELEARNING-PORTAL — Domain Discovery Baseline

Project ID: `LY-ELEARNING-PORTAL`
Source: `business-requirements/LY-ELEARNING-PORTAL-mvp.md`
Status: Approved
Approved by: User
Approval date: 2026-12-26

## Business capabilities

- Manage learner, instructor, and administrator identities
- Discover and manage courses
- Author and moderate course content
- Simulate course purchase and manage enrollment
- Deliver learning content and record progress
- Run assessments and record scores
- Issue completion certificates
- Manage learner goals
- Collect ratings and reviews
- Synchronize learner state across devices

## Proposed subdomains and boundaries

### Identity and Profile

Owns the profile and role-related information for learners, instructors, and administrators. It does not own course enrollment or learning progress.

### Course Catalog

Owns course metadata, categories, search visibility, publication state, and approved catalog representation. It does not own lesson progress or certificates.

### Course Authoring and Moderation

Owns instructor course creation, content organization, draft changes, and administrator approval decisions. It publishes approved course information to the Course Catalog.

### Enrollment

Owns simulated purchase intent, enrollment, and learner access to a course. It does not own payment processing or lesson completion details.

### Learning Delivery and Progress

Owns lessons, learning materials, learner activity, completion status, and synchronized progress. It consumes enrollment access and provides completion information to Certification.

### Assessment

Owns quizzes, questions, attempts, and recorded scores. Scores are recorded for visibility, but no qualifying score is required in the MVP.

### Certification

Owns certificate eligibility and issuance. A certificate is eligible only after 100% course completion.

### Goals

Owns learner career and certification goals. Goal recommendation and external credential integration are not part of the MVP baseline.

### Reviews and Ratings

Owns learner ratings, written reviews, moderation state, and course feedback. It requires an enrollment relationship before a learner can submit course feedback unless a later policy changes this.

### Administration

Owns administrative workflows and moderation decisions across users, courses, categories, certificates, and reviews. It should coordinate decisions without becoming the owner of domain data.

## Key relationships

1. Identity provides actors and roles to all domains.
2. Authoring and Moderation publishes approved courses to Course Catalog.
3. Enrollment grants access to Learning Delivery and Progress.
4. Learning Delivery and Progress reports completion to Certification.
5. Assessment records scores against learning activities and course attempts.
6. Enrollment enables Reviews and Ratings.
7. Administration coordinates approval and moderation actions.

## Initial domain events

- CourseDraftCreated
- CourseSubmittedForApproval
- CourseApproved
- CourseRejected
- CoursePublished
- EnrollmentCreated
- LearningProgressUpdated
- CourseCompleted
- AssessmentAttemptRecorded
- CertificateIssued
- ReviewSubmitted
- ReviewModerated
- LearnerGoalCreated

## Boundary decisions

- Course approval is separate from course authoring.
- Enrollment is separate from simulated payment behavior.
- Progress is separate from assessment scoring.
- Certificate issuance consumes completion rather than calculating lesson progress itself.
- Administration coordinates cross-domain actions but does not own all business data.

## Open decisions

- Whether one service/module owns both Course Catalog and Authoring in the first implementation.
- Whether administrators may edit instructor content or only approve/reject it.
- Whether reviews require enrollment and course completion, or only enrollment.
- Whether goals are private to the learner or visible to instructors/administrators.

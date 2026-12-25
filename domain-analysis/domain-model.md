# Domain model

## Candidate aggregates

- Course Catalog Entry
- Course Draft
- Learner Enrollment
- Learning Progress
- Career Goal
- Certification Goal
- Certificate

## Candidate entities and value objects

Entities include Course, Lesson, Learner, Instructor, Goal, and Certificate. Candidate
value objects include SkillReference, ProgressPercentage, CompletionCriteria, GoalTarget,
and CertificateVerificationCode. These remain conceptual until business rules are confirmed.

## Model caution

Database tables must not be treated as domain entities automatically. A domain entity has
identity, lifecycle, and business meaning; a persistence row may only support it.

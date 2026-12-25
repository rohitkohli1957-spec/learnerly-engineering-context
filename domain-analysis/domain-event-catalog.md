# Domain event catalog

| Event | Producer context | Consumers/candidates | Status |
|---|---|---|---|
| CourseDraftCreated | Authoring | Administration, Catalog | Proposed |
| CourseSubmittedForReview | Authoring | Administration | Proposed |
| CoursePublished | Catalog/Administration | Learning, Goals | Proposed |
| LessonStarted | Learning Progress | Reporting, Goals | Proposed |
| LessonCompleted | Learning Progress | Goals, Credentialing | Proposed |
| CourseCompleted | Learning Progress | Credentialing, Goals | Proposed |
| CareerGoalCreated | Goals | Recommendation capability | Proposed |
| CertificationGoalCreated | Goals | Recommendation capability | Proposed |
| CertificateIssued | Credentialing | Learner profile, reporting | Proposed |
| AccessGranted | Enrollment/Access | Learning Progress | Deferred commerce dependency |

These are domain candidates, not implementation instructions or a message-bus decision.

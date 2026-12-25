# Event Storming result

## Big-picture flow

```mermaid
flowchart LR
  Learner --> Browse[Browse course]
  Browse --> CourseViewed[Course viewed]
  Learner --> Start[Start lesson]
  Start --> LessonStarted[Lesson started]
  Learner --> Complete[Complete lesson]
  Complete --> LessonCompleted[Lesson completed]
  LessonCompleted --> CourseCompleted[Course completed]
  CourseCompleted --> Credential[Credential eligibility evaluated]
```

## Actors

- Learner
- Instructor
- Administrator
- Future payment provider
- Future certification provider

## Commands and policies

- Create/update course draft
- Submit course for review
- Approve or reject course
- Start lesson
- Complete lesson
- Set career goal
- Set certification goal
- Evaluate completion eligibility
- Issue certificate

## Hotspots and unknowns

- What exactly constitutes lesson completion?
- Can progress be corrected or reset?
- Who owns the skill taxonomy?
- Does a certificate represent course completion or assessment success?
- What creates access while commerce is deferred?

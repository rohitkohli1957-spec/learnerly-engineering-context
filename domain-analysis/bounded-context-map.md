# Bounded context map

```mermaid
flowchart LR
  Authoring[Course Authoring] -->|Published course language| Catalog[Learning Catalog]
  Catalog -->|Course and lesson structure| Progress[Learning Progress]
  Catalog -->|Skill associations| Goals[Goals and Outcomes]
  Progress -->|Completion/activity facts| Goals
  Progress -->|Completion facts| Credentials[Credentialing]
  Commerce[Commerce - deferred] -->|Access request| Access[Enrollment and Access]
  Access -->|Access state| Progress
  Admin[Platform Administration] -->|Policy decisions| Authoring
  Admin -->|Moderation/publication| Catalog
```

The map shows conceptual relationships, not deployment or database boundaries. A modular
monolith remains the default until evidence supports a separate deployable service.

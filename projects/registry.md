# Learnerly Project Registry

Every product requirement, domain analysis, architecture document, solution design, plan,
and implementation request must reference one registered Project ID. If the user does not
provide a Project ID, the Orchestrator must ask for it before starting the workflow.

## Project ID format

Use stable identifiers such as `LY-LEARNER`, `LY-INSTRUCTOR`, `LY-BACKEND`,
`LY-PLATFORM`, or `LY-<NEW-PROJECT-NAME>`.

## Registered projects

| Project ID | Name | Type | Repository/path | Purpose | Status | Owner | Notes |
|---|---|---|---|---|---|---|---|
| `LY-LEARNER` | Learner application | Existing | `learnerly-mobile` | Learner Flutter experience | Active | TBD | Repository available |
| `LY-BACKEND` | Shared backend | Existing | `ElearningBackend` | Shared Python/FastAPI backend | Active | TBD | PostgreSQL planned; current app is in-memory |
| `LY-INSTRUCTOR` | Instructor application | Planned | TBD | Instructor Flutter experience | Pending repository | TBD | Repository/path required |
| `LY-PLATFORM` | Learnerly platform | Product umbrella | Context-only | Cross-project product context | Active | TBD | Does not replace application Project IDs |

## Traceability rule

Every artifact must include Project ID, artifact ID/version, source request, related
projects, and approval status. Cross-project requirements must list one primary Project ID
and all impacted Project IDs.

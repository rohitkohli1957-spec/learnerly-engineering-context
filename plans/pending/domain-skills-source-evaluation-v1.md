# Learnerly Domain Skills — Source Evaluation and Installation Plan

Plan ID: `domain-skills-source-evaluation-v1`  
Status: `PENDING_USER_APPROVAL`  
Date: `2026-12-26`

## Scope

Establish reusable domain discovery and Domain-Driven Design skills in the centralized
skills repository, then produce a Learnerly domain-analysis report and proposed domain
boundaries. This plan is discovery and planning only. It does not modify application code,
create microservices, execute migrations, or change the existing application architecture.

## Source evaluation

| Capability | Source | Pinned commit | License observed | Evaluation |
|---|---|---:|---|---|
| End-to-end DDD | `aristorinjuang/ddd-agent-skill` | `36cfcd49777ef9217fab45a7fc0d85f13e73dc4f` | MIT | Strong end-to-end DDD lifecycle and worthiness gate. Import candidate with attribution. |
| Strategic DDD | `wondelai/skills/domain-driven-design` | `f9f09484667a71142e9d814a27b3656875c91e63` | MIT | Useful strategic DDD framework. Import only the requested skill, not the whole repository. |
| Domain analysis | `tech-leads-club/agent-skills` | `5f4930b79f6b9f2e7df76d4dc21376a88e95b5e0` | Skill files generally CC-BY-4.0; repository tooling MIT | Import requires attribution and preservation of applicable skill-file license. |
| Event Storming | `palazer/ddd-agent` | `51754795395121920503e33ff158b5bf32281747` | Dual license; files outside `kb/` and `research/` default MIT unless file says otherwise | Candidate event-storming skill appears importable, but inspect frontmatter and referenced files individually. |
| DDD Domain Designer | `full-stack-skills/ddd-skills` | `1e0f515bc5ae13945037c4ddadab6d40fcd8b20c` | Apache-2.0 | Import candidate with Apache notice and attribution. |
| Domain elicitation | `NickMoignard/okf-domain-elicit` | `861d1b483b209a9a705e3e6d9b4d077cd4bacfc6` | MIT | Strong structured/resumable elicitation and OKF output. Import candidate with attribution. |

The source repositories contain additional skills and supporting files. Only the exact
requested skill directories and references needed by those skills should be copied.
Unrelated repository content will not be imported.

## Proposed centralized skills

Create these Learnerly skill entry points:

- `domain-discovery`
- `domain-analysis`
- `domain-driven-design`
- `event-storming`
- `bounded-context-mapping`
- `domain-modeling`

Where upstream skills overlap, use one source as the primary implementation and create
Learnerly-owned routing/adaptation guidance rather than copying competing versions into
the registry. Proposed mapping:

- `domain-discovery`: adapted from OKF domain elicitation plus Learnerly context workflow
- `domain-analysis`: Tech Leads Club domain-analysis, with attribution
- `domain-driven-design`: Aristo end-to-end DDD plus Wondel strategic DDD, reconciled
- `event-storming`: Palazer event-storming, with file-level license review
- `bounded-context-mapping`: Palazer context mapping plus Learnerly-owned boundary checklist
- `domain-modeling`: Full Stack Skills DDD domain designer plus tactical DDD guidance

## Required methodology

The final skills will cover the six stages requested:

1. Business discovery
2. Domain and subdomain identification
3. Event Storming
4. Strategic DDD and context mapping
5. Tactical DDD modeling
6. Architecture mapping without automatic microservice decomposition

Each skill will include purpose, invocation conditions, inputs, methodology, outputs,
quality checks, related skills, and only the references needed for its workflow.

## Deliverables after approval

Create in `learnerly-engineering-context/domain-analysis/`:

- `domain-inventory.md`
- `business-capability-map.md`
- `ubiquitous-language-glossary.md`
- `domain-event-catalog.md`
- `event-storming.md`
- `subdomain-classification.md`
- `bounded-context-map.md`
- `domain-model.md`
- `aggregate-invariants.md`
- `domain-architecture.md`
- `domain-decisions.md`
- `open-business-questions.md`

These documents will distinguish confirmed facts, repository evidence, assumptions,
proposals, and unresolved questions. Mermaid diagrams will be used where they clarify
relationships or flows.

## Approval gate

Implementation of the six skills and creation of the Learnerly domain-analysis report
must not begin until the user explicitly approves exact plan ID:

`domain-skills-source-evaluation-v1`

Approval of this plan authorizes skill/context repository changes only. It does not
authorize application code changes, database changes, infrastructure changes, or
microservice creation.

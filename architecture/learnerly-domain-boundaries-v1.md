# Learnerly Domain Definition and Boundaries

Document ID: `DOMAIN-LY-001`  
Version: `0.1`  
Status: `DRAFT — DOMAIN REVIEW REQUIRED`  
Business baseline: `BR-LY-001-V0.2-APPROVED`

## 1. Purpose

This document defines the Learnerly business domains and bounded contexts before any
database tables, framework modules, deployment units, or API implementation are designed.
It answers: what business capabilities exist, what each context owns, and where the
boundaries between them belong.

## 2. Domain definition

Learnerly is an e-learning marketplace and learning-outcome platform. Its central
business purpose is:

> Connect learners with structured learning content and help them make measurable
> progress toward career and certification goals.

The core business value is not simply selling videos. It is the relationship between:

```text
Learning content → Learner activity → Skill progress → Career/certification outcomes
```

Commerce enables access to content, but learning outcomes are the primary domain focus.

## 3. Domain classification

### Core domains

These differentiate Learnerly and deserve the strongest product attention.

1. **Learning Progress** — how a learner consumes learning and demonstrates completion.
2. **Goals and Outcomes** — how learning maps to career and certification objectives.
3. **Learning Catalog** — how structured courses, lessons, and skills are created and presented.

### Supporting domains

These are important to operate the product but are not the primary differentiator.

4. **Course Authoring and Publishing** — how instructors create and submit content.
5. **Learner Enrollment and Access** — how a learner is associated with a course.
6. **Credentialing** — how Learnerly records and verifies completion credentials.
7. **Platform Administration** — how the platform manages moderation, configuration, and operations.

### Generic or deferred domains

These should not shape the first domain model more than necessary.

8. **Identity and Access** — account identity, authentication, and authorization; deferred for now.
9. **Commerce and Payments** — orders, payment providers, refunds, and payouts; production
   commerce is deferred, though a future entitlement boundary must be anticipated.
10. **Notifications and Reporting** — communication delivery and operational metrics.

## 4. Bounded contexts

### Context A — Learning Catalog

**Purpose:** Define and present the structure of learning content.

**Owns:**

- Course identity and metadata
- Course lifecycle state as a catalog offering
- Sections and lessons
- Learning resources
- Categories and skill taxonomy associations
- Course display and curriculum structure

**Does not own:**

- Learner progress
- Purchases or payments
- Career goal decisions
- Instructor identity and payout policy

**Language:** course, section, lesson, resource, category, skill, curriculum, published course.

### Context B — Course Authoring and Publishing

**Purpose:** Allow instructors to create, revise, submit, and maintain learning content.

**Owns:**

- Instructor draft content
- Course editing workflow
- Submission for review
- Review feedback and publication request
- Authoring version/history concepts

**Does not own:**

- The learner-facing catalog projection after publication
- Learner progress
- Orders or payment state

**Language:** draft, author, submission, review, requested changes, approved, rejected, published.

**Boundary note:** Authoring and Catalog are related but not identical. Authoring manages
content creation; Catalog manages the learner-facing published learning offering.

### Context C — Learning Progress

**Purpose:** Record and explain how learners engage with learning content.

**Owns:**

- Enrollment learning state
- Lesson started/completed state
- Position or resume state
- Course completion calculation
- Learning activity history needed for progress

**Does not own:**

- Course curriculum definition
- Purchase authorization
- Career goal definition
- Certificate presentation policy

**Language:** enrollment, activity, progress, lesson completion, course completion, resume position.

### Context D — Goals and Outcomes

**Purpose:** Connect a learner's desired career or certification outcome to skills and learning.

**Owns:**

- Career goal definition
- Certification goal definition
- Required and recommended skills for a goal
- Learner skill-gap view
- Goal progress interpretation
- Course recommendations based on goal relationships

**Does not own:**

- The course content itself
- Raw lesson completion events
- The official external certification provider record

**Language:** career goal, certification goal, target role, skill, requirement, gap, recommendation,
outcome.

### Context E — Enrollment and Access

**Purpose:** Represent the learner's right or association to learn a course.

**Owns:**

- Enrollment/access state
- Access source, such as free, entitlement, or administrative grant
- Access lifecycle and revocation decision

**Does not own:**

- Payment provider processing
- Course content
- Lesson progress

**Language:** enrollment, entitlement, access grant, access revoked, preview, eligible learner.

**Boundary note:** This context is intentionally separate from Commerce. A payment is not
the same thing as access; a successful payment may create an access grant, but access is
the concept consumed by Learning Progress.

### Context F — Credentialing

**Purpose:** Record and present Learnerly completion credentials.

**Owns:**

- Certificate eligibility decision based on approved completion rules
- Certificate issuance
- Certificate identity and verification state
- Credential presentation metadata

**Does not own:**

- Lesson progress facts
- External certification authority decisions
- Course content

**Language:** credential, certificate, eligibility, issuance, verification, achievement.

### Context G — Commerce and Payments (Deferred)

**Purpose:** Handle commercial transactions that may create or change access.

**Owns when in scope:**

- Product pricing
- Orders and order lifecycle
- Payment attempts and provider events
- Refunds
- Instructor revenue sharing and payouts

**Does not own:**

- Learning progress
- Course curriculum
- The learner's goal model

**Language:** offer, price, order, payment, refund, payout, transaction, provider event.

This context is not part of the current MVP architecture, but its future boundary must not
be mixed into Learning Progress or Catalog.

### Context H — Platform Administration (Supporting)

**Purpose:** Operate the platform and manage controlled workflows.

**Owns:**

- Moderation decisions
- Platform configuration
- Category/taxonomy administration
- Operational review queues
- Audit intent for administrative actions

**Does not own:**

- Domain facts that belong to Catalog, Learning, Goals, or Commerce

**Language:** moderation, review, configuration, policy, escalation, audit action.

## 5. Context relationships

```text
Course Authoring ──published course language──> Learning Catalog
Learning Catalog ──course/lesson structure──> Learning Progress
Enrollment & Access ──access grant──> Learning Progress
Learning Progress ──completion facts──> Credentialing
Learning Progress ──skill evidence──> Goals & Outcomes
Learning Catalog ──course skill associations──> Goals & Outcomes
Commerce ──future access grant request──> Enrollment & Access
Administration ──policy decisions──> Authoring / Catalog / Credentialing
```

The arrows describe published concepts or commands, not shared database ownership.
The receiving context owns its interpretation and state.

## 6. Boundary rules

1. No context directly edits another context's owned business state.
2. Course content is owned by Catalog/Authoring, never by Progress or Goals.
3. Progress records facts about learner activity; it does not decide career meaning.
4. Goals interprets skills and progress for outcomes; it does not rewrite progress facts.
5. Commerce may create an access request, but Enrollment & Access owns access state.
6. Credentialing consumes completion facts and owns credential issuance.
7. Administration makes policy decisions but does not become the owner of every domain entity.
8. Shared concepts such as user ID, course ID, lesson ID, and skill ID are identifiers, not
   permission to share mutable models across contexts.

## 7. MVP boundary

### In the MVP domain model

- Learning Catalog
- Learning Progress
- Goals and Outcomes
- Basic Enrollment and Access representation
- Basic Credentialing as completion records
- Minimal Course Authoring
- Minimal Platform Administration workflow

### Outside the MVP domain model

- Production Commerce and Payments
- Subscriptions and revenue sharing
- External certification-provider integration
- Full Identity and Access security model
- Advanced notifications and reporting
- Offline learning synchronization policy

## 8. Deferred technical design

This document intentionally does not decide:

- PostgreSQL tables
- ORM or migration tool
- FastAPI package structure
- Flutter folder structure
- API endpoint names
- Authentication provider
- Payment provider
- Deployment topology

Those decisions should be made only after the domain boundaries are accepted.

## 9. Review questions

1. Is **Learning Progress** the primary core domain, or should **Goals and Outcomes** be the primary differentiator?
2. Should Authoring and Catalog be separate contexts in the first implementation, or one modular context with a future split seam?
3. Is Enrollment & Access required in the first MVP, even while Commerce is deferred?
4. Should internal completion records be called certificates, achievements, or completion records initially?
5. Which business team or owner is responsible for the skill taxonomy?

## 10. Approval

Domain approval ID: `TBD`  
Approved by: `TBD`  
Approved date: `TBD`

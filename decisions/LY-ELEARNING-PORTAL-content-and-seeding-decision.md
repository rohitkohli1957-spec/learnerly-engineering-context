# LY-ELEARNING-PORTAL — Content Provider and Seed Data Decision

Project ID: `LY-ELEARNING-PORTAL`
Status: Approved implementation constraint
Decision date: 2026-12-26

## YouTube content provider

YouTube is the video-content provider for the current MVP. The platform does not upload, store, or stream video files itself.

PostgreSQL stores:

- `youtube_video_id`
- `youtube_url` or a derived canonical URL
- video title and duration metadata when available
- preview flag
- attribution/license notes where applicable

The Flutter learning player will reuse the existing YouTube integration pattern in `learnerly-mobile`. Backend APIs return the YouTube identifier and content type; Flutter is responsible for rendering the player.

The architecture remains unchanged: YouTube is behind the content/media integration boundary, and lesson metadata remains owned by the Authoring/Learning modules.

## Seed data

The PostgreSQL implementation will include a repeatable development seed command/migration with dummy data for:

- Learner, Instructor, and Administrator users
- Roles and profiles
- Course categories and skills
- Published courses and instructor drafts
- Sections, lessons, and content items
- YouTube lesson identifiers and preview lessons
- Simulated enrollment transactions
- Learner progress and course completion examples
- Quizzes, questions, attempts, and scores
- Certificates
- Career/certification goals and career paths
- Ratings, reviews, and moderation examples
- Analytics source events and derived sample metrics

Seed data must be clearly marked as development/demo data, repeatable, and safe to reset in non-production environments. It must never run automatically against production databases.

## Out of scope for this decision

- Video upload infrastructure
- Video transcoding
- Self-hosted media storage
- Real payment processing
- Production content licensing decisions

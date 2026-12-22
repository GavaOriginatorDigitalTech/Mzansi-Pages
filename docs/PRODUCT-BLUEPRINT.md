# Mzansi-Pages — Product Blueprint

**Tagline:** Your People. Your World. Your Pages.  
**Brand direction:** Modern African technology  
**Initial market:** South Africa, with room to expand  
**Current stage:** Static product preview; not a live social network

## Product purpose

Mzansi-Pages is a community-first platform concept for discovering people, sharing ideas, joining interest-based communities and finding useful opportunities. The product should feel welcoming, practical and locally relevant without relying on stereotypes or visual clichés.

## Product principles

1. **People first:** Make it easy to find useful conversations and shared interests.
2. **Useful by design:** Prioritise communities, learning, creativity and collaboration over engagement tricks.
3. **Privacy by default:** Collect as little information as possible and explain why anything is needed.
4. **Safety before scale:** Reporting, blocking, moderation and account security are launch requirements, not later polish.
5. **Accessible to use:** Responsive layouts, readable contrast, keyboard access and clear language.

## Core product areas

1. **Home:** Feed, text posts, reactions and comments.
2. **Discover:** People, topics, communities and events.
3. **Communities:** Public/private spaces, membership, discussions and moderation.
4. **Connections:** Follow and connection relationships with privacy controls.
5. **Messages:** Private and group conversations, only after access controls and abuse handling are ready.
6. **Opportunities:** Learning, collaboration, projects and organisation listings.
7. **Notifications:** Account and community activity with user controls.
8. **Profile:** Personal identity, interests, posts, skills and optional portfolio.

Any future age-restricted product area must be separately scoped, legally reviewed and unavailable until reliable eligibility checks and safety controls are in place. It is not part of the current preview or MVP.

## MVP scope — proposed

- Secure registration, authentication and account recovery.
- Defined audience and appropriate eligibility assurance.
- Profiles with privacy settings and account deletion/export.
- Create and view text posts.
- Reactions and comments with rate limits.
- Follow/connection relationships.
- Create and join communities.
- Report, block and mute.
- Moderation queue, admin roles, appeals and audit trail.
- Basic search with abuse and privacy protections.

Defer private messaging, advanced recommendations, live streaming, media-heavy features and any age-restricted matching product until the core platform has passed privacy, safety and security reviews.

## Current preview status

The current branch refresh provides:

- Responsive desktop and mobile layout.
- Home feed with clearly labelled sample content.
- Browser-local demo text posts.
- Temporary in-session likes.
- Copy post text action.
- Search across visible home-feed posts.
- Product-area screens for discovery, communities, connections, messages, opportunities, notifications and profile.
- Browser-local demo community joins.
- PWA manifest, service worker and offline shell.
- Preview privacy notice and draft community guidelines.

The preview does **not** provide accounts, shared data, a backend, database, photo storage, comments, private messages, real notifications, full-text server search, reporting or moderation enforcement. Do not use it to collect real personal information.

## Visual identity

- Midnight Navy: `#101D38`
- Electric Blue: `#2879D8`
- African Gold: `#E7B84B`
- Cloud White: `#F4F6FA`
- Violet: `#7654C7`

Use the geometric M monogram as the starting logo concept. Use colour, typography, thoughtful graphic details and authentic local stories to create identity. Avoid stereotyped decoration and unlicensed imagery.

## Technical direction — decision still required

The current preview is plain HTML, CSS and JavaScript on GitHub Pages. GitHub Pages is static hosting; it does not provide secure accounts, server-side authorization or a database.

Potential future architecture to evaluate:

- Web application: Next.js + TypeScript, or another supported framework.
- Backend and database: managed PostgreSQL service such as Supabase, subject to security and cost review.
- Authentication: established provider with secure recovery and session management.
- Media: private object storage with upload validation and access policies.
- Deployment: a host that supports server-side application features.
- Android: consider only after the web MVP is stable and validated.

These are options, not services currently configured. Compare total cost, vendor lock-in, data location, backups, access controls and operational responsibility before choosing.

## Data model to validate

Potential entities:

- profiles
- connections
- posts
- post_media
- comments
- reactions
- communities
- community_members
- notifications
- opportunities
- reports
- blocks
- moderation_actions
- audit_events

Do not build a messaging data model until the privacy, retention, reporting and access-control requirements are clear.

## Security and privacy requirements

- Enforce authorization on the server and database; never rely only on hidden buttons or browser-side checks.
- Apply least-privilege access and database Row Level Security where supported.
- Keep private profile fields private by default.
- Validate and limit user input and uploads.
- Add rate limits, spam controls and abuse detection.
- Protect secrets; never commit API keys or credentials.
- Provide account deletion and data export.
- Define retention, backups, incident response and access logging.
- Complete a POPIA assessment and obtain qualified legal/privacy advice before collecting personal information in South Africa.
- Conduct security testing before opening registration.

## Launch readiness checklist

- [ ] Product scope and responsible operating entity confirmed.
- [ ] Domain, hosting and deployment ownership confirmed.
- [ ] Backend and authentication selected and configured.
- [ ] Database permissions tested with separate user roles.
- [ ] Privacy notice and terms reviewed by qualified advisers.
- [ ] Reporting, blocking, moderation and appeals operational.
- [ ] Account deletion and data export tested.
- [ ] Accessibility and mobile testing completed.
- [ ] Backups, monitoring and incident response documented.
- [ ] Closed pilot completed before public launch.

## Success measures

Measure product usefulness and safety together:

- Weekly active users and 7-/30-day retention.
- Meaningful community participation.
- Posts and comments per active user.
- Community join-to-participation rate.
- Report response time and unresolved report volume.
- Abuse reports per 1,000 active users.
- Account security incidents and recovery outcomes.
- User feedback on privacy, accessibility and usefulness.

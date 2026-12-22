# Mzansi-Pages

**Your People. Your World. Your Pages.**

Mzansi-Pages is a community-first social platform concept with a responsive, installable web preview. It is designed around people, shared interests, useful conversations and opportunities.

## Open the preview

After GitHub Pages deployment completes:

**https://gavaoriginatordigitaltech.github.io/Mzansi-Pages/**

The repository is published through the GitHub Actions workflow in `.github/workflows/pages.yml`.

## What works in this preview

- Responsive desktop, tablet and mobile layouts.
- Home feed with sample community posts.
- Create short demo text posts.
- Save demo posts in the current browser.
- Like posts during the current session.
- Copy post text using the Share control.
- Browse Discover, Communities, Connections, Messages, Opportunities, Notifications and My Space screens.
- Save demo community joins in the current browser.
- Search text visible in the home feed.
- Installable Progressive Web App (PWA) shell.
- Offline fallback for previously cached pages.
- Privacy notice and draft community guidelines.

## What is still a prototype

This is a static front-end preview, not a live multi-user social network.

- There is no real registration, login or account recovery.
- Posts and community joins are local to one browser; they do not sync to other people or devices.
- Sample people and posts are demonstration content.
- Likes are temporary and are not saved to a shared service.
- Comments, messaging, notifications, image uploads and full search are not connected.
- There is no production moderation console or reporting workflow.
- The preview is not suitable for collecting personal, identity, contact or sensitive information.

Do not describe the current preview as a launched social network. A date-of-birth field or client-side screen would not, by itself, establish a person's age or secure access.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **GitHub Actions**.
3. Open the **Actions** tab and check the Pages deployment workflow.
4. Wait for the workflow to finish successfully.
5. Open the preview URL above.

Changes on a feature branch do not update the public site until they are merged into `main`. The first deployment or a new deployment can take a few minutes.

## Product direction

The product blueprint is in [docs/PRODUCT-BLUEPRINT.md](docs/PRODUCT-BLUEPRINT.md).

Suggested development sequence:

1. Confirm product scope, audience, governance and responsible operator.
2. Choose and configure a secure backend and authentication provider.
3. Design the database and enforce server-side authorization and Row Level Security.
4. Build profiles, privacy settings and account deletion/export.
5. Add posts, comments, reactions and media with validation and rate limits.
6. Add communities, membership controls, reporting, blocking and moderation tools.
7. Add notifications and messaging only after privacy and abuse controls are tested.
8. Complete security testing, accessibility checks and a South African POPIA review with qualified advice before public launch.

## Technology notes

- Current preview: HTML, CSS and vanilla JavaScript.
- Hosting: GitHub Pages.
- PWA: Web App Manifest and Service Worker.
- Future backend options in the product blueprint are proposals, not configured services.

## Brand

- Name: Mzansi-Pages
- Tagline: Your People. Your World. Your Pages.
- Direction: Modern African technology
- Midnight Navy: `#101D38`
- Electric Blue: `#2879D8`
- African Gold: `#E7B84B`
- Cloud White: `#F4F6FA`
- Violet: `#7654C7`

## Contributing and safe testing

Use fictional sample content while testing. Do not commit passwords, API keys, private user data, identity documents or real private conversations. Review every change before merging it into `main`.

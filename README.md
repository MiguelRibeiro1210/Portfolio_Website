# Folio

Folio is a portfolio platform for developers and students to showcase projects, credit teammates, and share a public profile and CV.

[Open Folio](https://folio-9g78.onrender.com)

![Folio's Discover page on desktop and mobile](FolioPromotionalPicture.png)

## Contents

- [Team and contributions](#team-and-contributions)
- [Features](#features)
- [Tech stack and architecture](#tech-stack-and-architecture)
- [Setup](#setup)
- [REST API endpoints](#rest-api-endpoints)
- [Database schema](#database-schema)
- [Security tests and CI](#security-tests-and-ci)
- [Known limitations](#known-limitations)
- [AI Tools Used](#ai-tools-used)

## Team and contributions

| Team member | Main contributions |
| --- | --- |
| [Pedro Pacheco](https://github.com/Pedro-P21) | Registration, password login, Google and GitHub sign-in, project editing and deletion, Profile & CV, public showrooms, team collaborators, frontend redesign, and dark mode. |
| [Miguel Ribeiro](https://github.com/MiguelRibeiro1210) | Initial frontend and navigation, PostgreSQL integration, project creation and uploads, Supabase project storage, Discover feed, database-backed search, technology tags, OAuth connection status, and GitHub Actions CI. |

## Features

- **Accounts and sessions.** Register and sign in with a password or with Google or GitHub when configured. Passwords are hashed with bcrypt. Short-lived bearer tokens and rotating, revocable refresh sessions protect authenticated requests.
- **Project Studio.** Create, edit, publish, and delete projects. Add technology tags, an ordered image or video gallery, technical details, an optional repository link, and one downloadable build. Revision checks protect against overwriting a newer edit.
- **Public showrooms.** Share a showroom or an individual published project with signed-out visitors. Drafts stay in Studio. Closed-source projects omit the repository URL from public responses. Public build downloads require a published project and an **All visitors** download setting.
- **Team collaborators.** Find Folio accounts by exact email and assign **Owner**, **Team Member**, or **Simple Participation**. A published project appears in every collaborator’s showroom. Owners can edit the shared project, while the creator controls who holds the Owner role and can delete it. Tagged members can leave. Public collaboration notes can credit contributors without an account.
- **Discover feed.** Browse a paginated feed of published projects and preview their cover media. Signed-in users can like projects and post comments. Visitors can read comments.
- **People and project search.** Find users by account or public profile name and published projects by title. Search ignores case and accents and ranks exact matches ahead of prefixes and substrings.
- **Profile & CV.** Share an About page with experience, education, skills, contact details, recent projects, and a full published-projects tab. Visitors can preview or download an attached PDF CV.
- **Appearance.** Switch between light and dark mode. The browser remembers the preference.

## Tech stack and architecture


| Layer | Technologies and responsibilities |
| --- | --- |
| Browser | HTML, CSS, and vanilla JavaScript for Studio, showrooms, profiles, and account pages. React powers the Discover feed and search interface. Vite builds the React assets. |
| Server | Node.js and Express serve the browser app and REST API. Multer handles multipart uploads. bcrypt hashes passwords, and JWTs authorize API requests. |
| Database | PostgreSQL, hosted on Supabase in production, stores accounts, sessions, project data, file metadata, profiles, and feed activity. The server uses the `pg` driver with parameterized queries. |
| File storage | Private Supabase Storage buckets hold project uploads and PDF CVs. Express checks access before serving objects. Local development can use disk storage for project uploads. |
| Testing and deployment | Node’s built-in test runner, PostgreSQL integration tests, Playwright desktop and mobile browser tests, GitHub Actions CI, and Render hosting. |

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express%20API-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Passwords](https://img.shields.io/badge/Passwords-bcrypt-informational?style=for-the-badge)

![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)

![Express](https://img.shields.io/badge/Express-REST%20API-000000?style=for-the-badge&logo=express&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcrypt-Passwords-475569?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-Access%20tokens-475569?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Storage-3FCF8E?style=for-the-badge&logo=supabase&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-Browser%20tests-2E7D32?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

![Render](https://img.shields.io/badge/Render-Hosting-000000?style=for-the-badge&logo=render&logoColor=white)

## Setup

Use Node.js **20.19+ on the 20.x line or 22.12+**. You’ll need npm and a PostgreSQL database. Run these commands from the repository root.

1. Install dependencies with `npm install`.
2. Create `.env` with `cp .env.example .env` if the file does not already exist. Set `DATABASE_URL` to a PostgreSQL connection string. For Supabase, use the **Session pooler** URL, URL-encode the database password, and keep TLS enabled. For local PostgreSQL without TLS, set `DATABASE_SSL=false`. Keep `.env` out of Git.
3. Run `npm run db:migrate`. The migration connection needs schema-owner access and permission to install the search extensions when they are absent. Set `MIGRATION_DATABASE_URL` when the application uses a restricted runtime database role.
4. Run `npm start` and open `http://localhost:3000`. The start command builds the React feed before launching Express. Set `PORT` to override the default port.

### Optional services and production

- **Storage.** For Supabase-backed uploads, set `SUPABASE_URL` and the server-side `SUPABASE_STORAGE_KEY`. Run `npm run storage:setup` to create or verify the private `project-files` bucket. Production defaults to Supabase project storage. Local development without Supabase settings defaults to disk, and `PROJECT_STORAGE_DRIVER=local` selects disk explicitly. PDF storage uses the private `cv-files` bucket.
- **OAuth.** Set `OAUTH_ORIGIN` and the matching `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` or `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET`. Register the callback URLs by appending `/api/oauth/google/callback` and `/api/oauth/github/callback` to the origin. Use `http://localhost:3000` for local development and the exact HTTPS origin in production. An existing account can link a provider in **Studio → Access & security**.
- **Deployment.** Set a random `JWT_SECRET` of at least 32 bytes, apply pending database migrations before starting the new version, and install development dependencies for the Vite build. Keep storage and OAuth secrets on the server.

## REST API endpoints

**Bearer** means `Authorization: Bearer <accessToken>`. **Owner** means the creator or a collaborator with the Owner role. **Creator** means the account that originally created the project.

| Method | Path | Auth needed | Purpose |
| --- | --- | --- | --- |
| POST | `/api/register` | No | Create an account. |
| POST | `/api/login` | No | Verify credentials and issue an access token and refresh cookie. |
| GET | `/api/me` | Bearer | Get the signed-in account and linked OAuth providers. |
| POST | `/api/refresh` | Refresh cookie | Rotate the refresh token and issue a new access token. |
| POST | `/api/logout` | Refresh cookie if present | Revoke the session when present and clear the cookie. |
| GET | `/api/oauth/:provider/start` | No | Start Google or GitHub sign-in. |
| POST | `/api/oauth/:provider/link` | Active refresh cookie and matching Origin | Start linking a provider to the signed-in account. |
| GET | `/api/oauth/:provider/callback` | OAuth transaction cookie and matching state | Complete the provider sign-in or link. |
| GET | `/api/projects` | Bearer | List projects the signed-in account can edit as an Owner. |
| POST | `/api/projects` | Bearer | Create a project from multipart data, including optional build and collaborators. |
| GET | `/api/projects/showroom` | Bearer | Return the signed-in account’s public showroom ID. |
| GET | `/api/projects/collaborations` | Bearer | List the signed-in account’s project memberships excluding projects they created. |
| POST | `/api/projects/collaborators/lookup` | Bearer | Find a Folio account by exact email for tagging. |
| DELETE | `/api/projects/:id/collaborators/me` | Bearer | Leave a project the signed-in collaborator did not create. |
| GET | `/api/projects/files/:id` | Bearer + Owner | Download a project file through the authenticated route. |
| GET | `/api/projects/:id` | Bearer + Owner | Get editor data and the current revision `ETag`. |
| PUT | `/api/projects/:id` | Bearer + Owner | Update project details, files, and collaborators with multipart data and `If-Match`. |
| DELETE | `/api/projects/:id` | Bearer + Creator | Delete a project with `If-Match`. |
| GET | `/api/showrooms/:showroomId/projects` | Public | List published projects in a showroom and return its linked public profile ID when available. |
| GET | `/api/showrooms/:showroomId/projects/:projectId` | Public | Read a published project that appears in the specified showroom. |
| GET | `/api/showrooms/:showroomId/projects/:projectId/files/:fileId` | Public | Serve published gallery media or a build that permits public downloads. |
| GET | `/api/profile/me` | Bearer | Load the signed-in user’s profile and CV metadata. |
| PUT | `/api/profile/me` | Bearer | Save profile fields and optionally replace or remove the PDF in one multipart request. |
| GET | `/api/profile/me/cv` | Bearer | Preview the signed-in user’s PDF or download it with `?download=1`. |
| GET | `/api/profiles/:publicId` | Public | Read a saved public profile. |
| GET | `/api/profiles/:publicId/cv` | Public | Preview the current PDF or download it with `?download=1`. |
| GET | `/api/feed` | Public, optional bearer | List published posts with cursor pagination via `cursor` and `limit`. Includes viewer like state when signed in. |
| GET | `/api/feed/posts/:postId/media` | Public, optional bearer | Serve the published cover image or video. Supports video byte ranges. |
| GET | `/api/feed/posts/:postId/comments` | Public, optional bearer | Read comments oldest first, using `cursor` for the next page. |
| POST | `/api/feed/posts/:postId/comments` | Bearer | Add a plain-text comment with JSON `{ "text": "…" }`. |
| PUT | `/api/feed/posts/:postId/like` | Bearer | Like a published project idempotently. |
| DELETE | `/api/feed/posts/:postId/like` | Bearer | Remove the signed-in user’s like idempotently. |
| GET | `/api/search/suggestions` | Public | Search account names, profile names, and published project titles with `q` and optional `limit`. |

The table lists explicit API handlers. Express also handles `HEAD` for the `GET` routes.

## Database schema

The application uses the `portfolio` schema. PostgreSQL stores file metadata and associations. The file contents live in the configured storage backend.

| Migration | Schema and relationships |
| --- | --- |
| [001 — Users](src/db/migrations/001_create_users.sql) | `users` stores one account per unique normalized email, with a name, password hash, and creation time. |
| [002 — Authentication](src/db/migrations/002_create_auth_tables.sql) | `sign_in_sessions` links multiple sessions to a user and stores refresh-token hashes and session timestamps. `provider_identities` links Google and GitHub identities to users. |
| [003 — Projects](src/db/migrations/003_create_projects.sql) | `projects` references the creator. `project_notes` holds optional project details. `project_files` holds ordered gallery metadata and at most one build per project. |
| [004 — Profiles and CVs](src/db/migrations/004_create_profiles.sql) | `profiles` stores optional public profile fields and a unique public ID per user. `cv_attachments` stores at most one PDF reference per profile. |
| [005 — Project revisions](src/db/migrations/005_add_project_revision.sql) | Adds the project revision used for `ETag` and `If-Match` checks. |
| [006 — Public showrooms](src/db/migrations/006_add_public_showrooms.sql) | Assigns each account a unique, stable public showroom ID. |
| [007 — Feed activity](src/db/migrations/007_create_feed_tables.sql) | `feed_posts` links at most one post to each project and backfills existing publications. `post_likes` allows one like per account per post. `post_comments` stores comments linked to the post and author. |
| [008 — Project collaborators](src/db/migrations/008_create_project_collaborators.sql) | `project_collaborators` links users and projects with one role per pair. Backfills creator memberships and adds collaboration notes to `projects`. |
| [009 — Search indexes](src/db/migrations/009_add_search_indexes.sql) | Installs `unaccent` and `pg_trgm` when needed and adds indexes for normalized account names, profile names, and project titles. |

The migration runner records applied files in `portfolio.schema_migrations`.

## Security tests and CI

Use a disposable PostgreSQL database whose name ends in `_test`. Keep it separate from the application database. The integration fixture refuses a test database that already contains a `portfolio` schema.

```bash
npm run test:integration
```

The integration suite covers registration, invalid credentials, session rotation and revocation, simulated OAuth providers, project ownership and collaborator access, public file permissions, profile/CV authorization, and feed and search behavior.

- Run `npm test` for the full Node test suite. Database integration tests require `TEST_DATABASE_URL`.
- Run `npx playwright install chromium` once, then `npm run test:e2e` for desktop and mobile browser tests. Set `TEST_DATABASE_URL` to enable real database workflows.
- Run `bash scripts/ci.sh` with the test database variables above to reproduce the CI checks. The [GitHub Actions workflow](.github/workflows/ci.yml) checks JavaScript syntax, builds the React feed, and runs the Node and browser suites. Failed browser runs include reports and traces.

## Known limitations

- Password reset and visitor approval for restricted downloads are unavailable. Owners can download files they manage through Studio.
- Default download preferences apply within the current workspace session. Saved project-level permissions persist in PostgreSQL.
- The About overview automatically shows the two newest published projects. The Projects tab lists all published projects, and manual pinning is unavailable.
- Public search suggestions display the account email to distinguish people with the same name. Search matches names and project titles. Email is display-only.
- Switching existing project uploads from local disk to Supabase Storage requires copying the original files. Local disk storage requires a persistent volume, and database records alone cannot restore missing files.
- Uploads can be constrained by hosting or storage limits. Folio accepts up to 10 gallery files at 20 MiB each, one build up to 100 MiB, and 300 MiB of combined file data.

## AI Tools Used

- Figma Agent contributed to the website design.
- Codex: CSS implementation from the design and project reviews.



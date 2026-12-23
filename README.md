# AAMS Hub

AAMS Hub is a multi-club school platform for sharing announcements, collecting student project proposals, organizing approved projects, and giving project members a place to communicate. It uses a plain HTML/CSS/JavaScript frontend, an Express API, and PostgreSQL for persistent data and sessions.

## What the platform does

### Students

- Create an account with a Gmail address and choose a club.
- Read news published by their own club.
- Submit project ideas and track whether each proposal is pending, accepted, or rejected.
- Browse approved projects, join or leave project groups, and see their memberships.
- Use a separate discussion thread for each project group.

### Club admins

- View club-level counts for pending ideas, news posts, and projects.
- Publish news updates and attach multiple images.
- Review student proposals. Accepting an idea creates a project and a join code; rejecting it closes the proposal.
- View project join codes and member counts, and regenerate codes when needed.
- Access project chat messages for projects in their own club.

### Master admin

- Review, approve, or reject student registrations.
- Promote a student to club admin or return an admin account to the student role.
- Create clubs and configure whether new members need approval.
- View platform-wide activity metrics and recent activity.
- Clear operational test content while keeping user accounts.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Backend | Node.js, Express 4 |
| Database | PostgreSQL with `pg` |
| Authentication | Express sessions, PostgreSQL session store, `bcrypt` |
| Request protection | `helmet`, `express-rate-limit`, `csurf`, parameterized SQL queries |
| Email | Nodemailer with SMTP configuration |
| Image handling | Browser Canvas/WebP compression; server-side file storage |

There is no frontend framework or build step. The browser loads the static pages and JavaScript directly from `public/`.

## Requirements

- Node.js 18 or later
- npm
- PostgreSQL 14 or later
- A PostgreSQL database and connection string

## Local setup

1. **Install dependencies.**

   ```bash
   npm install
   ```

2. **Create your environment file.**

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set at least `DATABASE_URL`, `SESSION_SECRET`, `MASTER_USERNAME`, and `MASTER_PASSWORD`. Replace the seed admin defaults before running the seed command.

   Example PostgreSQL connection string:

   ```env
   DATABASE_URL=postgresql://postgres:your-password@localhost:5432/aams_hub
   ```

3. **Create the database.**

   ```bash
   createdb aams_hub
   ```

   The database must be reachable using the `DATABASE_URL` in `.env`.

4. **Apply migrations and create development sample data.**

   ```bash
   npm run db:setup
   ```

   This runs the SQL migrations and then the seed script. The seed script creates an admin using the `SEED_ADMIN_*` environment variables, adds sample student accounts, and inserts example news, ideas, and a project. It is intended for local development.

5. **Start the server.**

   ```bash
   npm start
   ```

   Open [http://localhost:3000](http://localhost:3000), or the port configured with `PORT`.

For development with Node's watch mode:

```bash
npm run dev
```

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `NODE_ENV` | No | Set to `production` for production cookie behavior. The example file defaults to `development`. |
| `PORT` | No | HTTP port. Defaults to `3000`. |
| `DATABASE_URL` | Yes | PostgreSQL connection string. |
| `SESSION_SECRET` | Yes | Secret used to sign session cookies. Use a long, unique random value. |
| `GROUP_CODE_EXPIRY_DAYS` | No | Lifetime of newly created project codes. Defaults to `7` days. |
| `SEED_CLUB_SLUG` | No | Club to receive seed data. Defaults to `aams-science`. |
| `SEED_ADMIN_EMAIL` | No | Email for the development seed admin. |
| `SEED_ADMIN_PASSWORD` | No | Password for the development seed admin. Set your own value before seeding. |
| `SEED_ADMIN_NAME` | No | Display name for the development seed admin. |
| `MASTER_USERNAME` | Yes for master access | Username for the separate master-oversight login. |
| `MASTER_PASSWORD` | Yes for master access | Password for the separate master-oversight login. |
| `SMTP_HOST` | No | SMTP server host. Email delivery is skipped when SMTP is not configured. |
| `SMTP_PORT` | No | SMTP port. Defaults to `587`. Port `465` uses a secure SMTP connection. |
| `SMTP_USER` | No | SMTP account username. |
| `SMTP_PASS` | No | SMTP account password or app password. |
| `SMTP_FROM` | No | Optional sender address/name. Defaults to `SMTP_USER`. |
| `ALLOW_SEED` | No | Must be exactly `true` to allow the seed script to run when `NODE_ENV=production`. Avoid enabling this on a live database. |

The `.env` file is ignored by Git. Never commit real database credentials, SMTP credentials, or session/master passwords.

## Accounts and membership

- Student registration accepts Gmail addresses and requires a password of at least eight characters.
- Admin accounts are assigned by the club team; students cannot choose the admin role during registration.
- A Gmail address is unique across the platform and is locked to the club selected at registration. The database prevents changing a user's `club_id` later.
- Clubs can require approval for new registrations. The `requires_approval` setting defaults to `false` for newly created clubs, so registration is open unless a master admin changes that setting.
- A pending or rejected student cannot use the club features. Master admins can update a student's registration status.

The SQL migration seeds two initial clubs: **AAMS Science Club** and **AAS Space Science Club**. More clubs can be created from the master dashboard.

## Project workflow

1. A student submits an idea.
2. A club admin reviews the pending proposal.
3. Accepting the proposal creates a project and a randomly generated group code. The code expires after `GROUP_CODE_EXPIRY_DAYS` days (seven by default).
4. If SMTP is configured, the system emails the code to the student's Gmail address. Without SMTP, the project is still created and the admin must share the code manually.
5. Students can join projects from the project list. The backend also exposes a group-code join endpoint. Members can open that project's chat and leave the group later.

The current student interface provides a direct **Join** action on the project list. Group-code validation is also implemented in the API at `POST /api/projects/join`.

## Project chat and image uploads

### Chat

Chat messages are stored in PostgreSQL in the `project_messages` table. Access is restricted to members of that project and admins of the same club. Users can delete their own messages; a club admin can delete messages in their club. Message bodies are limited to 1,000 characters, and the send endpoint is rate-limited.

**The current chat is not WebSocket-based.** The browser requests the latest messages when a conversation opens and polls again every five seconds while the page is visible. The API returns up to the latest 50 messages for a project.

### News images

- The browser resizes images when necessary and converts them to WebP using Canvas before sending them to the server.
- Each compressed image must be no larger than 300 KB.
- The server accepts WebP or AVIF data URLs and saves up to eight images per news post.
- Image files are stored in `public/uploads/news/`; their paths and metadata are stored in PostgreSQL.

Back up the uploads directory as well as the database. On hosts with an ephemeral filesystem, configure persistent storage for `public/uploads/news/` or replace the local upload storage with an object-storage service.

## Database migrations

Migrations are SQL files in `db/migrations/`. `db/migrate.js` applies them in filename order and records completed migrations in `schema_migrations`. Each migration is run in a transaction.

| Migration | Main changes |
| --- | --- |
| `001_initial.sql` | Users, news, ideas, projects, project memberships, and PostgreSQL-backed sessions. |
| `002_features.sql` | News image metadata, activity logging, and project-code email status records. |
| `003_multi_club.sql` | Clubs, club-scoped records, member signup status, and immutable user-to-club assignment. |
| `004_project_chat.sql` | Project chat messages. |
| `005_club_open_join.sql` | Club-level registration approval setting. |

Useful database commands:

| Command | Effect |
| --- | --- |
| `npm run db:migrate` | Apply any migrations not yet recorded. |
| `npm run db:seed` | Insert development admin/student accounts and sample content. |
| `npm run db:setup` | Run migrations, then seed data. |
| `npm run db:flush-news` | **Destructive:** delete all news records and news image files. |
| `npm run db:purge-production` | **Destructive:** remove project-code email records, memberships, projects, ideas, news records, and news image files. User accounts are kept. |

Do not run the cleanup commands against a database containing data you need to keep. The seed script refuses to run when `NODE_ENV=production` unless `ALLOW_SEED=true` is explicitly set; this safeguard exists because the script creates known development accounts.

## Application routes

### Browser pages

| Page | Purpose |
| --- | --- |
| `/` | Public landing page with recent approved projects. |
| `/register.html` | Student registration and club selection. |
| `/login.html` | Student or club-admin sign in. |
| `/register-pending.html` | Registration approval status page. |
| `/master-login.html` | Separate master-oversight sign in. |
| `/student/news.html` | Club news board. |
| `/student/submit-idea.html` | Submit an idea and view personal submissions. |
| `/student/projects.html` | Browse projects and manage memberships. |
| `/student/chat.html` | Project group conversations. |
| `/admin/dashboard.html` | Club admin overview and news management. |
| `/admin/publish-news.html` | Publish a news item and upload images. |
| `/admin/review-queue.html` | Review ideas and manage project codes. |
| `/super/dashboard.html` | Master analytics, membership, and club management. |

Role-protected pages are checked by the Express server before the HTML file is sent. API routes also enforce authentication, role, approval status, and club scope where applicable.

### API groups

| Base path | Main responsibilities |
| --- | --- |
| `/api/auth` | Current session, CSRF token, student registration, user login, master login, logout. |
| `/api/clubs` | Public list of active clubs for the registration form. |
| `/api/news` | Club news feed, public news feed, image attachments, admin publishing and deletion. |
| `/api/ideas` | Student idea submissions and the student's own submission history. |
| `/api/projects` | Project listing, public project list, group joining, and membership management. |
| `/api/chat` | Project messages and message deletion. |
| `/api/admin` | Club statistics, idea review, project creation, and group-code regeneration. |
| `/api/super` | Platform analytics, member approvals and role changes, club management, and operational-data purge. |

Mutating API requests require a CSRF token. The shared browser helper in `public/js/app.js` fetches the token and sends it in the `CSRF-Token` header.

## Repository structure

```text
AAMS-Hub-main/
├── db/
│   ├── migrations/       # Ordered PostgreSQL schema migrations
│   ├── pool.js           # Shared PostgreSQL connection pool
│   ├── migrate.js        # Migration runner
│   ├── seed.js           # Development sample data
│   ├── groupCode.js      # Project join-code generation and expiry
│   ├── flush-news.js     # News cleanup utility
│   └── purge-production.js # Operational-data cleanup utility
├── lib/
│   ├── activity.js       # Activity events and daily-active tracking
│   ├── club.js           # Club lookup and session helpers
│   ├── mail.js           # Project-code email delivery
│   ├── newsImages.js     # News image validation and file storage
│   └── sanitize.js       # Input trimming and email validation
├── middleware/
│   ├── auth.js           # Authentication, role, approval, and club checks
│   ├── csrf.js           # CSRF protection
│   ├── refreshSession.js # Refresh session identity from the database
│   └── superAdmin.js     # Master access checks
├── public/
│   ├── admin/            # Club admin pages
│   ├── student/          # Student pages
│   ├── super/            # Master dashboard page
│   ├── css/              # Main and chat stylesheets
│   ├── js/               # Browser-side application scripts
│   ├── fonts/            # Optional local font files
│   └── uploads/news/     # Uploaded news images
├── routes/               # Express API route modules
├── .env.example
├── package.json
└── server.js             # Express application entry point
```

## Security and deployment notes

- Passwords are hashed with bcrypt (12 rounds).
- Sessions are stored in PostgreSQL and last eight hours. Cookies are HTTP-only and use `SameSite=Lax`; the `Secure` flag is enabled when `NODE_ENV=production`.
- Login, registration, project joining, and chat sending have rate limits.
- Helmet applies security headers and a Content Security Policy.
- Mutating API routes use CSRF protection, and SQL queries use parameterized values.
- Club data queries are scoped to the signed-in user's club. User club assignment is immutable after registration.
- Set a strong `SESSION_SECRET`, `MASTER_USERNAME`, and `MASTER_PASSWORD`; use HTTPS in production and configure the reverse proxy correctly.
- Configure SMTP if accepted project ideas should trigger email delivery.
- Keep `public/uploads/news/` persistent and backed up if the app is deployed to a host with temporary local storage.
- Review the Google Analytics tag included in the public HTML pages and replace or remove it if it does not belong to your deployment.
- Do not use the development seed accounts or default seed passwords in production.

## Current known issue

`public/js/config.js` currently has an SVG element after the closing `window.CLUB_CONFIG` object. That raw SVG is not valid JavaScript and causes a syntax error when the browser loads the file. Move the SVG markup into the `logoSvg` template string or remove the stray markup before relying on the configurable branding. The rest of the JavaScript files passed `node --check` during this repository review.

## Development status

There is no automated test script defined in `package.json` yet. The JavaScript syntax check used during this review can be run from the repository root with:

```bash
find . -name '*.js' -not -path './node_modules/*' -print0 \
  | xargs -0 -n1 node --check
```

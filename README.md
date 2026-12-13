# Nova Eko Events

Nova Eko Events is a React web application for discovering and managing events, selling tickets and merchandise, handling attendee check-in, and administering the platform. The repository also contains an Express API, Firebase Cloud Functions, and Firebase/Vercel deployment configuration.

> **Handoff note:** Confirm the current production services, account ownership, and deployment procedures with the project owner before changing production configuration. The repository contains a committed `.env.example` with credential-like values. Treat any private credentials in it as exposed: rotate them, replace the file contents with placeholders, and audit repository history and provider logs.

## Contents

- [Product areas](#product-areas)
- [Technology](#technology)
- [Repository map](#repository-map)
- [Local setup](#local-setup)
- [Environment configuration](#environment-configuration)
- [Run and build](#run-and-build)
- [Services and integrations](#services-and-integrations)
- [Routes](#routes)
- [Testing and release checks](#testing-and-release-checks)
- [Deployment notes](#deployment-notes)
- [Handoff checklist](#handoff-checklist)

## Product areas

The application includes:

- Public event discovery, event detail pages, legal pages, and public check-in.
- User registration and login, protected ticket history, and ticket checkout.
- Event host setup and a host portal for events, attendees, check-in, merchandise, wallet, and settings.
- Event creation/editing, image uploads, ticket and merchandise checkout, and QR/code-based check-in.
- An admin portal with dashboard, events, transactions, withdrawals, reports, ticket ledger, users, settings, and system logs.
- Payment, email/newsletter, image upload, and Firebase integrations.

See `TEST_CHECKLIST.md` for the existing manual smoke-test checklist.

## Technology

- **Frontend:** React 18, React Router 7, Vite 6, SWC, Bootstrap/React Bootstrap.
- **Client data and services:** Firebase 11 (Authentication, Realtime Database, Storage), TanStack Query.
- **Payments and checkout:** Paystack and Flutterwave client integrations; server-side Paystack endpoints and validation are also present.
- **Media and attendee tools:** Cloudinary, QR generation/scanning, CSV export, PDF/image generation.
- **Other services:** EmailJS in the client, Nodemailer in the server, Recharts, Vercel Analytics.
- **Backend:** Express 5 service in `server/`, Firebase Functions in `functions/`, plus Vercel-style handlers under `api/Checkin/`.

The root app and backend folders have separate package manifests and lockfiles. Install dependencies in each independently when working on that service.

## Repository map

| Path | Purpose |
| --- | --- |
| `src/App.jsx` | Client route definitions and route-level access wrappers. |
| `src/main.jsx` | React entry point, BrowserRouter, and TanStack Query provider. |
| `src/components/` | Shared UI and feature components for auth, events, layout, and tickets. |
| `src/pages/` | Public, host, admin, check-in, checkout, and legal pages. |
| `src/Routes/` | Protected-route helpers. |
| `src/firebase/` | Firebase app initialization and local emulator selection. |
| `src/Utils/` | API base, query client, admin utilities, uploads, and ticket matching. |
| `src/hooks/` | Admin summary, transaction, and sales trend hooks. |
| `server/server.js` | Express API service entry point. |
| `server/admin-routes.js` | Admin API routes. |
| `server/emailService.js` | Email and newsletter service implementation. |
| `server/paymentValidation.js` | Ticket charge calculation and payment amount/currency validation. |
| `functions/` | Firebase Cloud Functions, including Paystack bank/account helpers and admin functions. |
| `api/Checkin/` | Request handlers for check-in login and ticket validation/check-in. |
| `database.rules.json`, `storage.rules` | Firebase Realtime Database and Storage rules. |
| `firebase.json`, `.firebaserc` | Firebase CLI configuration and default project alias. |
| `vercel.json`, `vite.config.js` | Static hosting rewrites/cache headers and local API proxy configuration. |
| `TEST_CHECKLIST.md` | Manual release and regression checklist. |

## Local setup

Prerequisites: Git, Node.js/npm compatible with the project dependencies, and access to the required Firebase and third-party service projects.

```bash
git clone https://github.com/Emperor07-cyber/nova-eko-events.git
cd nova-eko-events
npm ci
```

Create a local `.env` (or Vite-supported `.env.local`) with the required values described below. **Do not copy the currently committed `.env.example` as-is.** Replace any committed credential-like values and use your own development credentials. Vite variables prefixed with `VITE_` are bundled into client code and must never contain private keys or server secrets.

Start the frontend:

```bash
npm run dev
```

The Vite development server proxies `/api/*` to the configured backend URL in `vite.config.js` (currently the Render URL). Check that target and your intended development API before relying on it.

To run the Express service locally in another terminal:

```bash
cd server
npm ci
npm start
```

The Express service uses `PORT` when provided and otherwise listens on port 5000. Configure the frontend's `VITE_API_URL` or Vite proxy for the local service as needed. The `server/` package currently has no meaningful `test` script.

## Environment configuration

Set values in your local environment or the hosting provider’s secret manager. Keep production values out of Git, logs, screenshots, and client-side variables. The variables below are based on the current application configuration; verify actual usage before removing any.

### Frontend (Vite; public in the built bundle)

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_DATABASE_URL`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MEASUREMENT_ID`
- `VITE_USE_FIREBASE_EMULATORS` — `true` or `false`; absent setting enables emulators on localhost during Vite development.
- `VITE_API_URL`
- `VITE_PAYSTACK_PUBLIC_KEY`
- `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY`
- `VITE_CLOUDINARY_CLOUD_NAME`, `VITE_CLOUDINARY_UPLOAD_PRESET`, `VITE_CLOUDINARY_UPLOAD_URL`
- `VITE_ADMIN_EMAIL`

Firebase client configuration has fallback values in `src/firebase/firebaseRuntime.js`. Confirm they point to the intended Firebase project and avoid relying on fallbacks for deployment configuration.

### Server-only secrets and settings

- Firebase Admin: `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_DATABASE_URL`.
- Paystack: `PAYSTACK_SECRET_KEY`; Cloud Functions also read the legacy Firebase Functions config key `paystack.secret`.
- SMTP/email: `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM`, `SUPPORT_EMAIL`, `EMAIL_DEFAULT_BRAND_NAME`, `EMAIL_DEFAULT_LOGO_URL`.
- Newsletter links: `UNSUBSCRIBE_SECRET`, `SERVER_PUBLIC_URL`.
- Service port: `PORT`.

Private values, including Firebase Admin credentials, Paystack secret keys, SMTP passwords, and unsubscribe signing secrets, must only exist in the server/deployment secret store. Never prefix these with `VITE_`.

## Run and build

Root `package.json` scripts:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite development server. |
| `npm run build` | Create the production frontend build in `dist/`. |
| `npm run preview` | Serve the built frontend locally for preview. |
| `npm run lint` | Run ESLint over the root project. |
| `npm test` | Run the listed Node test files. |
| `npm run smtp:check` | Verify SMTP connectivity using local `.env` or process environment. |

Firebase Functions use Node 22 per `functions/package.json`:

```bash
cd functions
npm ci
npm run serve       # local Functions emulator
npm run deploy      # deploy Functions
npm run logs        # inspect deployed Functions logs
```

The root `firebase.json` points to `functions/` and references the root database/storage rules. The default Firebase CLI project alias in `.firebaserc` is `novaekoevents`; verify the selected project with the project owner before deploying or changing rules.

## Services and integrations

- **Firebase:** Client auth, Realtime Database, Storage, emulator support, Admin SDK, and Cloud Functions. Review database and storage rules before any schema or access-control change.
- **Express API:** `server/server.js` exposes Paystack webhook handling, newsletter unsubscribe, bank listing, and account verification routes. Admin API routing and email handling are implemented in adjacent modules.
- **Check-in handlers:** `api/Checkin/login.js` authenticates scanner access codes and issues Firebase custom tokens. `api/Checkin/ticket.js` performs ticket/event validation and atomic check-in updates using Firebase Admin.
- **Payments:** Client integrations include Paystack and Flutterwave. The server contains Paystack webhook handling and payment validation; don't treat a browser-reported success as authoritative. Confirm webhook configuration, signing secret, callback URLs, and idempotency against the payment provider before release.
- **Cloudinary:** Event image uploads use configured Cloudinary settings. Verify upload preset permissions and allowed upload types.
- **Email:** EmailJS is configured for client-side email templates; Nodemailer handles server email. Run `npm run smtp:check` after setting server SMTP credentials.
- **Hosting:** `vercel.json` supplies SPA rewrites and cache headers. The Vite proxy currently targets the Render API service. Confirm the actual production hosting and backend ownership with the maintainer.

## Routes

The following routes are defined in `src/App.jsx` (route access also depends on auth/host/admin wrappers):

### Public and attendee

- `/` — home
- `/eventlist` — event list
- `/event/:eventId` and `/:slug` — event details
- `/privacy`, `/terms` — legal pages
- `/checkin` — public check-in entry
- `/checkout/tickets/:eventId`, `/checkout/merch/:eventId` — checkout
- `/login`, `/register`, `/host-setup` — account flows
- `/my-tickets` — authenticated attendee tickets

### Host portal

- `/host/dashboard`
- `/host/events`, `/host/events/:eventId`
- `/host/checkin`, `/host/attendees`, `/host/merch`
- `/host/wallet`, `/host/settings`

### Event management and admin

- `/event/new`, `/event/edit/:eventId` — protected event editing flows
- `/admin/dashboard`, `/admin/transactions`, `/admin/withdrawals`
- `/admin/events`, `/admin/reports`, `/admin/tickets-ledger`
- `/admin/users`, `/admin/settings`, `/admin/system-logs`
- `/admin/:section` — admin placeholder/fallback

## Testing and release checks

Automated frontend tests are invoked by `npm test` and currently cover Firebase runtime selection, admin access, admin data reset/transform behavior, and ticket/event matching. The server package does not currently define an automated test command; `server/paymentValidation.test.cjs` exists but is not included in the root test script.

Before a release, use the full manual flow checklist in `TEST_CHECKLIST.md`. At minimum, run:

```bash
npm run lint
npm test
npm run build
```

Also verify login, ticket purchase and payment confirmation, host/admin access boundaries, event image upload, scanner authorization, duplicate-ticket check-in rejection, email delivery, and deep-link refresh behavior in the intended environment. Use provider test/sandbox credentials for payment checks.

## Deployment notes

- **Frontend:** Build with `npm run build`; publish the generated `dist/` directory using the configured static host. Vercel rewrite rules send SPA paths to `index.html`.
- **Express API:** Deploy `server/` according to its hosting setup; provide server-only secrets and configure `VITE_API_URL`/the frontend proxy to the right URL.
- **Firebase:** Deploy Functions and rules only after selecting the intended Firebase project and reviewing changes. Functions specify Node.js 22.
- **Check-in API handlers:** `api/Checkin/` uses Firebase Admin credentials and expects the deployment platform to supply those variables. Confirm how these handlers are deployed and whether they are active; repository presence alone does not prove production routing.
- **Payment provider:** Verify webhook URL, secret, live/test mode, and callbacks in the provider dashboard. Never use production transactions for smoke testing.

Do not deploy directly from a developer machine until the project owner confirms the production project, target branch, hosting account, and rollback process.

## Handoff checklist

- [ ] Grant the incoming developer GitHub access and identify the active branch/release process.
- [ ] Share access to Firebase, hosting, payment, email, and Cloudinary consoles through their normal account invitation flows.
- [ ] Rotate exposed credentials and remove credential values from `.env.example`; review commit history for secrets.
- [ ] Provide fresh development secrets through an approved secret manager; verify production secrets separately.
- [ ] Confirm which payment providers and backend endpoints are active in production.
- [ ] Document current production URLs, monitoring/log access, database ownership, backups, and rollback procedure.
- [ ] Run the checks in [TEST_CHECKLIST.md](./TEST_CHECKLIST.md) after environment setup.

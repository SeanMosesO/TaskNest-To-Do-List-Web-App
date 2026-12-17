# TaskNest

TaskNest is a small, secure to-do list web app built for the warm-up exercise brief. Users can create an account, sign in, create private lists, and manage items with server-backed persistence.

## Live deployment

**Judge URL:** [https://tasknest-gsm6wuij.manus.space](https://tasknest-gsm6wuij.manus.space)

The production site is publicly accessible over HTTPS. It runs as a server-backed deployment with managed MySQL persistence; it is not a browser-only demo.

## Judge testing checklist

1. Open the live URL in a private/incognito browser window.
2. Use the dedicated test-account credentials supplied through the private submission channel. Credentials are intentionally not stored in this repository or README.
3. After signing in, open the **Launch Prep** list. It is pre-seeded with seven realistic tasks: four open items and three completed items. The list should show the open-item count and progress indicator.
4. Toggle an open item to done and back again. Completed items should move into the visibly distinct completed state.
5. Add a temporary item, refresh the page, and confirm it remains. You may delete the temporary item afterward.
6. Sign out, sign back in, and confirm the list and item state are still present.

The app does not require email verification, magic links, 2FA, or an IP allowlist for the dedicated test account. If a judge does not have the supplied test account, they can create a new account from the sign-up screen with any valid email address and a password of at least eight characters.

## Included MVP

- Email/password sign-up, login, logout, validation, duplicate-account and credential errors
- 30-day httpOnly session cookies with scrypt password hashes
- User-scoped lists and items; signed-out requests cannot access list data
- Create, rename, and delete lists with confirmation
- Add, edit, complete/uncomplete, and delete items
- Open-item counts per list and visibly distinct completed items
- Responsive Quiet Paper interface for desktop and mobile

## Stack

React, TypeScript, Tailwind CSS, Express, tRPC, Drizzle ORM, and managed MySQL through the Manus Webdev project.

## Run locally

1. Install Node.js and pnpm.
2. Provide a MySQL-compatible `DATABASE_URL` in the environment.
3. Install dependencies:

   ```bash
   pnpm install
   ```

4. Apply the checked-in migrations:

   ```bash
   pnpm db:migrate
   ```

5. Start the development server:

   ```bash
   pnpm dev
   ```

6. Open `http://localhost:3000`.

Useful checks:

```bash
pnpm check
pnpm build
```

The managed deployment provides `DATABASE_URL` at runtime. Do not commit secrets, passwords, API keys, or `.env` files. The unauthenticated health check is available at `/api/health`.

## Deployment notes

The project uses the included `Dockerfile` and honors the `PORT` environment variable. A production build is created with `pnpm build` and served with `pnpm start`. Database migrations are checked into `drizzle/` and should be applied before the application is used with a new database.

## Credential handling

Do not add the dedicated judge email or password to this README, source code, public issue, or public repository. Deliver test credentials only through the submission portal's private test-account field or the organizers' private judge channel.

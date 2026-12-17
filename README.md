# TaskNest

TaskNest is a small, secure to-do list web app built for the warm-up exercise brief. Users can create an account, sign in, create private lists, and manage items with server-backed persistence.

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
3. Install dependencies: `pnpm install`
4. Apply migrations: `pnpm db:migrate`
5. Start development: `pnpm dev`
6. Open `http://localhost:3000`.

Useful checks:

```bash
pnpm check
pnpm build
```

The managed deployment provides `DATABASE_URL` at runtime. Do not commit secrets or `.env` files.

## Test account

Create a test account directly from the sign-up screen with any email address and a password of at least 8 characters, then create a list and add a mix of open and completed items.

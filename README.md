# WorkAura

![React](https://img.shields.io/badge/React-23446c?style=flat-square) ![Express](https://img.shields.io/badge/Express-08776e?style=flat-square) ![Bun](https://img.shields.io/badge/Bun-75409a?style=flat-square)

A freelance marketplace with gig listings, user accounts and order management. The API uses MongoDB and Passport.

## Quick start

```sh
bun install --frozen-lockfile
bun run dev
```

Install Node.js 22+ and Bun. Before starting, configure `apps/backend/.env` with `DB_CONNECTION_URL`, `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `CALLBACK_URL`. Keep secrets local.

The development client expects `http://localhost:4040/api`. If you change `PORT`, update `VITE_API_URL` as well. Run `bun run check` for formatting and lint checks.

# FUUGSUB AI Verification Checklist

This checklist verifies the Prisma PostgreSQL migration and the authenticated MVP experience.

## Commands to Run

Run these commands from the project root:

```bash
cd /home/ubuntu/video-gen-ai
npm install
npx prisma generate
npx prisma migrate dev
npm run dev
```

The current workspace verification also passed with the project package manager commands:

```bash
pnpm exec prisma migrate dev --name init
pnpm run check
pnpm test
pnpm run build
```

## Manual URLs to Test

Use the active development preview URL as the base URL:

```text
https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer
```

| Test Area | URL | Expected Result |
|---|---|---|
| Landing page | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/` | The Phase 1 FUUGSUB AI landing page loads with the hero, navigation, pricing, FAQ, and approval-gated messaging. |
| Features section | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/#features` | The page scrolls to or displays the feature overview section. |
| Pricing section | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/#pricing` | The pricing section is reachable and readable. |
| FAQ section | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/#faq` | The FAQ section is reachable and readable. |
| Authentication state | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/` | When signed in, the header shows the signed-in user and a sign-out action; when signed out, the sign-in action should be available. |
| Logout flow | `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer/` | Clicking **Sign out** clears the session cookie and returns the page to a signed-out state. |

## Prisma Development Notes

Prisma is configured with PostgreSQL in `prisma/schema.prisma` using `DIRECT_URL`. Local development can use the linked Prisma Postgres `.env`, while deployment should use a managed raw PostgreSQL `DIRECT_URL` secret as documented in `PRISMA_ENVIRONMENT.md` and `POSTGRESQL_AND_AUTH_MIGRATION_STATUS.md`.

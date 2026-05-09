# Dependency Update Audit

The project uses **pnpm** as its package manager, as declared by `packageManager` in `package.json`, so the requested `npm install` package list should be applied with `pnpm add` to keep the lockfile and workspace install behavior consistent.

Several requested packages are already present in production dependencies: `@prisma/client`, `prisma`, `@hookform/resolvers`, `react-hook-form`, `zod`, and `@tanstack/react-query`. These should remain in production dependencies because the app builds Prisma Client during install/build, uses form validation patterns, and already relies on TanStack Query through tRPC.

The remaining requested packages to add are `@auth/prisma-adapter`, `@next-auth/prisma-adapter`, `next-auth`, `bcryptjs`, `openai`, `elevenlabs-node`, `pexels`, `@upstash/redis`, `@upstash/ratelimit`, `stripe`, and `@stripe/stripe-js`. Installing these packages does not configure authentication, payment processing, rate limiting, or real video generation by itself. The app currently uses Manus OAuth and mocked generation; any real integration should be implemented separately with secrets managed through the project environment workflow.

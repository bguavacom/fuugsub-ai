# FUUGSUB AI Delivery Notes

FUUGSUB AI has been implemented as a Manus-hosted React, Express, tRPC, Drizzle, and MySQL application using the initialized project scaffold. The current development preview is available through the Manus preview panel, and the latest checked URL during verification was `https://3000-ijty2yml0bwlo9rx97lot-36c1de15.us1.manus.computer`.

The application uses **Manus OAuth** through the scaffolded authentication flow. Protected dashboard routes depend on the existing `useAuth()` hook and authenticated tRPC context, so users must sign in through the Manus OAuth portal before accessing `/dashboard`, `/dashboard/generate`, `/dashboard/usage`, `/dashboard/account`, or project detail routes.

The database migration status is current. The `videoProjects` table was created through Drizzle-generated SQL and applied with the managed database execution workflow. A subsequent non-destructive migration added the `metadata` text column for persisted LLM output metadata. Project records store prompt, status, settings, duration, generated script, storyboard JSON, metadata JSON, errors, and output asset references.

Generated assets are stored via the scaffolded storage helper rather than local project media files. The current implementation saves a JSON manifest and SVG thumbnail reference for each generated concept, and the project detail page exposes those references as downloadable/openable assets. This keeps deployable source code free of large local media files.

Verification has been completed with `pnpm check`, `pnpm test`, and `pnpm build`. The Vitest suite covers Manus logout behavior, project procedure authentication, project usage behavior, LLM fallback generation, and storage reference persistence. The production build completed successfully, with only the standard Vite large chunk warning suggesting optional future code-splitting.

For local development, run `pnpm dev` from `/home/ubuntu/video-gen-ai`. For validation, run `pnpm check`, `pnpm test`, and `pnpm build`. Environment variables such as database credentials, Manus OAuth, storage, and LLM credentials are injected by the Manus project environment and should not be committed manually.

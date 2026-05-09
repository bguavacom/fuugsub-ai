# Vercel Deployment Guidance

Author: **Manus AI**

This note reconciles the proposed Vercel CLI deployment sequence with the current FUUGSUB AI project. The commands are valid Vercel concepts in general, but they should not be executed blindly from this workspace because the application is currently configured, verified, and checkpointed as a **Manus-hosted pnpm + Vite + Express + tRPC + Prisma PostgreSQL** application. Manus already provides built-in hosting with custom domain support, and the current deployment domain is `videogenai-9joculxo.manus.space`.

## Current recommendation

The safest path is to keep using Manus hosting unless there is a clear operational requirement for Vercel. The project depends on Manus-managed runtime behavior, including OAuth callback handling, built-in server-side secrets, development-preview infrastructure, and storage/notification helpers. Moving to Vercel would require a deliberate porting pass rather than only running `npm i -g vercel`, `vercel`, and `vercel env add` commands.

| Proposed command | General meaning | Current FUUGSUB AI decision | Reason |
|---|---|---|---|
| `npm i -g vercel` | Installs the Vercel CLI globally. | Not run from this task. | The project does not need a global Vercel install to remain deployable on Manus, and global installs are not part of the existing pnpm project lockfile. |
| `vercel` | Deploys a Vercel project from the project root, and Vercel documents `vercel` as the deploy command that can be run without a subcommand.[1] | Not run from this task. | Deploying is a sensitive external hosting operation and may require login, project linking, environment targeting, and runtime adaptation. |
| `vercel env add DATABASE_URL` | Adds an environment variable to a Vercel project. Vercel documents `vercel env` as the CLI for listing, adding, removing, exporting, and running with project environment variables.[2] | Use only if you intentionally proceed with Vercel. | Secrets must be entered through Vercel’s secure environment-variable workflow, never committed to source files or pasted into documentation. |
| `vercel env add OPENAI_API_KEY` | Adds the OpenAI API key to a Vercel environment. | Defer until real AI integration is activated. | The current app uses mock-safe generation helpers and does not require third-party AI keys to stay operational. |

## Compatibility considerations

A Vercel deployment is possible only after confirming the runtime model. This codebase builds a bundled Express server with `esbuild` and starts it with `node dist/index.js`, while Vercel commonly expects framework output, serverless functions, or explicitly configured build-output behavior. The repository currently has no `vercel.json`, no Vercel function entrypoints, and no Vercel-specific routing configuration. Therefore, a plain `vercel` command may not reproduce the current Manus-hosted behavior without additional configuration.

| Area | Current state | Vercel porting requirement |
|---|---|---|
| Package manager | The project uses `pnpm@10.4.1` and `pnpm-lock.yaml`. | Configure Vercel to install/build with pnpm rather than introducing a separate npm lockfile. |
| Build script | `pnpm run build` runs Prisma generation, Vite build, and Express server bundling. | Confirm Vercel can execute the same build and start the correct server output, or add Vercel-compatible routing/build configuration. |
| Server runtime | Express/tRPC runs through `server/_core/index.ts` in development and `dist/index.js` in production. | Decide whether to deploy as a Node server, convert to Vercel serverless functions, or keep Manus hosting. |
| Authentication | Manus OAuth and credentials auth are wired into the existing Express/tRPC stack. | Update OAuth callback URLs and verify cookie/session behavior under Vercel domains before production use. |
| Database | Prisma uses PostgreSQL through `DIRECT_URL`; managed Manus `DIRECT_URL` values still require hardening. | Add verified raw PostgreSQL URLs to Vercel environments and validate Prisma connectivity before deployment. |
| AI keys | OpenAI, ElevenLabs, and Pexels are installed but not required by the current mock-safe MVP. | Add real provider keys only when replacing mock-safe helpers with live provider calls. |

## Safe Vercel path if you still want external hosting

If you choose to proceed with Vercel despite the compatibility risk, use a staged approach. First, create or link a Vercel project without publishing production traffic. Next, configure environment variables in Vercel for **preview** and **production** separately, using Vercel’s secure environment UI or `vercel env add` with the correct target. Vercel’s documentation notes that environment variables can be pulled locally with `vercel env pull <file>` and commands can be run with fetched variables using `vercel env run -- <command>`.[2]

The minimum verification gate before production promotion should be `pnpm install`, `pnpm prisma validate`, `pnpm run db:generate`, `pnpm test`, and `pnpm run build` using the same environment values that Vercel will use. The current project should also be manually tested on a Vercel preview URL for login, dashboard access, project creation, project generation, project detail pages, and sign-out before any production promotion.

| Required secret | Purpose | Current guidance |
|---|---|---|
| `DIRECT_URL` or `DATABASE_URL` | Prisma PostgreSQL connection. | Use a verified raw PostgreSQL URL; do not use localhost placeholders. |
| `JWT_SECRET` | Session-cookie signing. | Use a strong generated secret and keep it environment-specific. |
| `VITE_APP_ID`, `OAUTH_SERVER_URL`, `VITE_OAUTH_PORTAL_URL` | Manus OAuth integration. | Confirm these are valid outside Manus hosting before relying on Vercel. |
| `OPENAI_API_KEY`, `ELEVENLABS_API_KEY`, `PEXELS_API_KEY` | Real provider integrations. | Add only when live provider calls are implemented server-side. |
| Stripe and storage credentials | Billing and file storage, if activated. | Add only after those integrations are intentionally enabled and tested. |

## References

[1]: https://vercel.com/docs/cli/deploy "Vercel CLI deploy"
[2]: https://vercel.com/docs/cli/env "Vercel CLI environment variables"

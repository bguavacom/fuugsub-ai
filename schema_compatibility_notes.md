# Prisma Schema Compatibility Notes

The user-provided schema is written for a Prisma datasource using `provider = "postgresql"` and includes PostgreSQL-style fields such as `String[]` and `@db.Text`. The current FUUGSUB AI project is running with a local Prisma SQLite datasource in `prisma/schema.prisma`, while the platform-provided `DATABASE_URL` scheme is MySQL. This means a direct replacement with `provider = "postgresql"` would not match the current runtime connection URL.

Prisma documentation confirms that valid datasource providers include `sqlite`, `postgresql`, `mysql`, `sqlserver`, `mongodb`, and `cockroachdb`, and that the provider must correspond to the connection URL type. Prisma documentation also states that scalar lists represented by `[]` are only available when the underlying database supports scalar lists, with the relational support called out for PostgreSQL and CockroachDB; therefore the proposed `keywords String[]` field is not portable to the current SQLite development schema.

Implementation implication: preserve the current SQLite-compatible development setup unless the user explicitly requests a database-provider migration. Integrate the proposed domain concepts by adding compatible models/fields such as `Project`, `Scene`, `Subscription`, credits, input/status/plan enums where feasible, and use JSON/text serialization for arrays if SQLite compatibility must remain.

References:

[1]: https://www.prisma.io/docs/orm/reference/prisma-schema-reference "Prisma Schema API"
[2]: https://www.prisma.io/docs/orm/prisma-client/special-fields-and-types/working-with-scalar-lists-arrays "Working with scalar lists/arrays"

## Auth.js / NextAuth Compatibility Notes

The user-provided authentication snippet uses the Auth.js/NextAuth export pattern `export const { handlers, auth, signIn, signOut } = NextAuth(...)`. Auth.js documentation presents this pattern for a framework-specific Auth.js configuration and, for Next.js, requires an App Router route handler at `/app/api/auth/[...nextauth]/route.ts` that exports `GET` and `POST` from `handlers`. This project is not a Next.js app; it is a Vite frontend with an Express/tRPC backend, so copying that file directly would not create the expected route handler or client routing behavior.

Auth.js PrismaAdapter also expects Auth.js-compatible Prisma models such as `Account`, `Session`, `User`, and `VerificationToken` when database-backed OAuth/session persistence is used. The current app already has Manus OAuth wired through the template and database helpers, so adding Auth.js would be a separate authentication system rather than a drop-in replacement. A compatible approach should either preserve Manus OAuth and add a project-local credentials flow, or intentionally migrate to a framework-supported Auth.js/Express integration with explicit schema, route, secret, and provider-credential changes.

References:

[3]: https://authjs.dev/getting-started/installation?framework=next-js "Auth.js Installation for Next.js"
[4]: https://authjs.dev/getting-started/adapters/prisma "Auth.js Prisma Adapter"

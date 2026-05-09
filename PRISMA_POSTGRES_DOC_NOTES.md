# Prisma Postgres Documentation Notes

Source reviewed: https://www.prisma.io/docs/llms-full.txt

The requested Prisma documentation describes Prisma Postgres as a managed PostgreSQL option integrated with Prisma ORM and Prisma Studio. The setup flow remains the same across Prisma-supported databases: define a database connection and data model in the Prisma schema, install Prisma CLI and Prisma Client, run `prisma generate`, then create or introspect the database before querying it from the application.

For this existing project, the relevant guidance is to add Prisma to an existing Prisma/PostgreSQL project rather than scaffold a new standalone app. The migration must preserve server-side-only Prisma usage, keep secrets out of committed files and user-visible logs, and validate the generated client and migration workflow before delivery.

References:

[1]: https://www.prisma.io/docs/llms-full.txt "Prisma Documentation - Full Content Feed"

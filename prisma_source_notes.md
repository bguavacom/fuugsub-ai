# Prisma Source Notes

Official Prisma documentation confirms that Prisma ORM supports SQLite and SQLite-compatible databases, including local SQLite files, and that the SQLite provider is configured in the Prisma schema with `provider = "sqlite"`. It also documents local SQLite connection URLs in the `file:./path/to/database.db` format and notes that local SQLite is best suited for development and small applications.

Official Prisma CLI documentation confirms that `prisma migrate dev` creates a migration from Prisma schema changes, applies it to the development database, and is intended for development environments. The same page includes the `npx prisma migrate dev` command used in the user-facing verification checklist.

Sources:

1. Prisma SQLite database connector documentation: https://www.prisma.io/docs/orm/core-concepts/supported-databases/sqlite
2. Prisma `migrate dev` CLI documentation: https://www.prisma.io/docs/cli/migrate/dev

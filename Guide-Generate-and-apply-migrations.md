# Generate and apply migrations

Generate the schema first. The default CLI migration command uses the paths shown in section 2.

```bash
# POSIX shell; set the equivalent environment variable in Windows
export NEST_INFRA_DB_SCHEMA=example_app
npx nest-create-migration create-migration initial
```

Windows CMD: set NEST_INFRA_DB_SCHEMA=example_app before running the same command.

The command compares generated schema against the stored migration snapshot and emits migration SQL, rollback information and history trigger changes. Review the generated migration folder and commit it together with descriptors and schema. For custom paths use NestInfraPrismaTools.createMigration(name) or makeCreateMigrationCommand(projectDir, schema, schemasDir, schemaFile).

Apply only reviewed SQL from a dedicated deployment/migration job:

```ts
// scripts/migrate.ts
import { applyMigrations } from '@nest-infra/prisma-generator';

async function main() {
  const url = process.env.DATABASE_URL;
  if (!url) throw new Error('DATABASE_URL is required');
  await applyMigrations(process.cwd(), url, 'example_app');
}
main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The executor creates the selected schema if missing, sets search_path, walks prisma/migrations in order, applies each migration.sql inside a transaction, and records checksums in _prisma_migrations. Already applied SQL is skipped; edits after application fail by default. Restore the original or create a new migration. Do not enable the legacy checksum re-stamp switch as normal deployment behavior. Do not run multiple migration jobs concurrently; this executor does not supply a distributed migration lock. Use one migration system consistently rather than mixing native Prisma migration bookkeeping with this custom executor without a tested migration strategy.

Rollback SQL must be reviewed and tested on a disposable database before execution. executeSqlFile executes trusted SQL explicitly; it is not a full migration-state rollback coordinator. Destructive migrations need backup/restore and a deployment plan.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

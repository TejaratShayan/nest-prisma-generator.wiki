# Prisma implementation scenarios and acceptance tests

## Scenario A: simple entity without history

```ts
import { defineEntity } from '@nest-infra/prisma-generator';
export default defineEntity({
  name: 'Document',
  table: 'documents',
  fields: [
    { name: 'id', type: 'uuid', primary: true, default: 'uuid' },
    { name: 'title', type: 'string', length: 200 },
    { name: 'createdAt', type: 'datetime', default: 'now' },
  ],
});
```

Put this trusted file in tools/schemas/document.entity.ts. Run the schema generator and consumer Prisma generate command in the [generation guide](Guide-Generate-the-Prisma-schema-and-client). Generate the migration and inspect SQL, including default values and names. Apply to a disposable database before deployment. An ordinary Prisma delegate can create the document because history is not enabled.

## Scenario B: composite/conditional uniqueness

```ts
import { defineEntity } from '@nest-infra/prisma-generator';
export default defineEntity({
  name: 'Label',
  table: 'labels',
  fields: [
    { name: 'id', type: 'uuid', primary: true, default: 'uuid' },
    { name: 'key', type: 'string', length: 100 },
    { name: 'deletedAt', type: 'datetime', nullable: true },
  ],
  uniqueWhere: [{ fields: ['key'], where: '"deletedAt" IS NULL' }],
});
```

This is a PostgreSQL partial unique index, not a Prisma findUnique input. Generate the actual SQL and assert that two live rows with the same key conflict; a deleted row can coexist with a new live row if the predicate matches the intended column mapping. Verify index name and constraint-specific error mapping using isUniqueViolationOn. Do not catch all database failures as duplicate-key errors.

## Scenario C: versioned entity and repository

Add options.history=true and the required version/business fields to a descriptor. Generate the main and history models; inspect the history template and emitted trigger SQL. Implement a subclass with entityModel and historyModel getters using this.db.<generated delegate>, entityIdField matching the generated history foreign key, and typed domain conversion methods. Call protected createHistoryEntity with the full intended state, entity ID, operation and optional actor.

For a new entity, assert the first history version and the projected current row; add an update and assert a second version. Test delete behavior against the actual generated projection rules. Attempt a direct main-table write; the standard generated history triggers should refuse it. Test parallel writes to the same entity and duplicate requests. A test that only calls createHistoryEntity with a fake delegate cannot establish trigger correctness.

## Scenario D: transaction-aware writes

Use the [combined integration guide](https://github.com/TejaratShayan/nest-workflow/blob/main/docs/integration.md) to register the Prisma module, pinned pool and Workflow transaction manager. Ensure every repository's db getter uses the identical exported transactionContext. Test a workflow with a write followed by a deliberate failure in the same group, then query the main database from an independent connection. The row should not exist. Test nested scopes, CommitBefore and NoTransaction separately; these boundaries can commit prior groups.

## Scenario E: migration drift and recovery

1. Generate initial schema and migration; inspect and apply it to a disposable database.
2. Run applyMigrations again; previously applied checksum-matching migrations should be skipped.
3. Add a nullable field to the descriptor, regenerate and create a second migration. Inspect the diff and UP SQL; apply it to a database containing existing rows.
4. Edit a copy of the first migration after it was applied. Verify the migration executor refuses the checksum mismatch. Restore the original and create a new correction migration.
5. Introduce a failure in a disposable migration; verify its transaction rolls back and the tracking row is not committed.
6. Review commented rollback SQL and separately test backup restoration. Reversing a dropped column cannot recover its lost data.

Never run destructive experiments against production. The snapshot-based differ does not detect arbitrary database changes outside the migration history.

## Scenario F: seeding

Use createSeeder to generate a template and provide a separate client factory. Implement deterministic, idempotent insertion. Run the same deployment seed operation twice and inspect tracking rows and data. For versioned data, verify the expected history/projection and required fields. Test partial failure and recovery; verify clients disconnect. Do not rely on seeder names or checksums as a substitute for application data integrity.

## Production acceptance matrix

| Area | Verify on actual infrastructure |
|---|---|
| Schema | Correct PostgreSQL schema, generated client, mappings and data types. |
| Relations | Foreign keys, nullable behavior and referential actions. |
| Indexes | Unique and partial unique constraints under concurrent operations. |
| Migrations | Fresh database, upgrades with existing data, failure and restoration. |
| History | Projection, version uniqueness, delete semantics, trigger refusal of direct writes. |
| Repository | Correct selected client in nested execution scopes. |
| Time | UTC conversion and round trip of date/timestamptz values. |
| Connections | Main + pinned connection budgets, saturation, concurrent acquire and shutdown. |
| Seeders | Repeatability, tracking, safe failure, proper disconnect. |

Package tests and the independent Nest smoke test cover schema generation and basic integration; they do not certify every PostgreSQL migration, trigger or concurrency case. Use disposable databases and environment-specific acceptance tests.

[Home](Home) · [API index](API-Index)

# Prisma Generator architecture and internals

## 1. Three distinct pipelines

```mermaid
flowchart TD
  A[Trusted descriptor files] --> B[Parser and entity schema]
  B --> C[PrismaGenerator and templates]
  C --> D[Generated schema.prisma]
  D --> E[Prisma CLI: generated client]
  D --> F[PrismaSchemaParser: schema IR]
  G[Latest migration snapshot] --> H[DatabaseDiffer]
  F --> H
  H --> I[Typed migration operations]
  I --> J[PostgreSQL SQL and rollback generator]
  B --> K[History trigger generator]
  J --> L[Migration directory and snapshot]
  K --> L
  L --> M[Single migration job]
  E --> N[Nest Prisma runtime and repositories]
  M --> O[(PostgreSQL)]
  N --> O
```

Schema rendering and migration generation do not connect to a database. Migration application and runtime access do. The generated Prisma client belongs to the consuming application, not this package. The package does not automatically migrate or seed a database at application startup.

## 2. Descriptor contract and model generation

EntitySchema requires name, table and fields. Each field specifies name/type and optional primary, unique, nullable, default, length, precision, scale, enumName and index. Read the [exact descriptor declarations](API-Entity-and-Schema) before using advanced features. Do not copy Prisma schema syntax directly into the descriptor type.

| Field type | Intent |
|---|---|
| string / text | Bounded or unbounded textual value; use length where applicable. |
| boolean | Boolean value. |
| int / bigint | Integer types; do not convert BigInt blindly to JS Number. |
| float / decimal | Approximate vs exact numeric storage; define precision/scale for decimal. |
| uuid | Identifier; use default uuid if generated IDs are desired. |
| date / datetime | Calendar date vs date/time; test the runtime adapter's UTC handling. |
| json | JSON data. |
| enum | Supply enumName and matching enum definition. |

EntityRelation supports one-to-one, one-to-many, many-to-one and many-to-many; foreignKey, foreignKeyType, mappedBy, inversedBy and referential actions determine relation generation. Define both sides consistently and validate generated Prisma schema. Cascade, Restrict, NoAction, SetNull and SetDefault are the accepted relation actions; nullability and default values must support the action.

Composite unique declarations and options.uniqueFields are lists of field arrays. uniqueWhere describes a partial unique index with fields, a trusted raw SQL predicate using actual database column names, and an optional index name. It is rendered into migration metadata and SQL, not a Prisma compound findUnique selector. Handle conflicts by known constraint name and test concurrent inserts.

The descriptor parser loads top-level .json and .entity.ts files. It executes TS descriptors through the registered loader, prefers TS over JSON for duplicate model names, and skips hidden files. Only minimal structural checks occur; do not accept executable descriptors from untrusted users. The generator renders a schema using Handlebars and writes the configured path. Model and schema templates are shipped with the package.

## 3. Migration engine internals

PrismaSchemaParser transforms the generated schema into an intermediate representation (IR): DatabaseSchema, Schema, Table, Column, DatabaseEnum, PrimaryKey, ForeignKey, UniqueConstraint, Index and associated value models. The TypeMapper/FieldMapper/AttributeMapper translate Prisma types and metadata into this IR.

The command compares the new parsed IR to the **latest saved migration snapshot**, or EMPTY_SCHEMA for the first migration. It is not a live PostgreSQL drift detector. The differ emits typed changes; TableDiffer, ConstraintDiffer and EnumDiffer participate in the comparison. PostgresSqlGenerator renders operations into SQL; the RollbackGenerator reverses them where implemented. A type being exported does not prove that automatic diff detection or SQL generation supports every possible variation. Inspect the emitted migration for renames, destructive changes, unsupported constraints and data transformations.

MigrationTriggerGenerator derives history trigger changes from descriptor files and changed table names. If the schema diff returns no operations, CreateMigrationCommand returns hasChanges=false before trigger generation. A trigger-only change may require an explicit reviewed migration. Do not expect changes to generator templates or trigger logic alone to automatically produce a migration.

A created migration directory contains migration.sql (UP SQL plus commented ROLLBACK), a snapshot, and triggers.sql when generated. The executable UP section already includes generated trigger SQL. Do not apply triggers.sql a second time blindly. Rollback text is commented out and not executed by applyMigrations. Reversing DDL does not restore deleted or truncated data. Test backups and recovery.

## 4. Applying migrations

applyMigrations(projectDir, dbUri, schema) checks the schema name, connects via pg, creates the schema if absent, sets search_path, and creates the tracking table _prisma_migrations. It reads sorted migration directories and skips folders without migration.sql.

For each nonempty, unapplied migration it begins a transaction, runs the SQL and inserts its tracking row, then commits. On failure it rolls back that migration and propagates the error. Previously committed migrations remain committed. Checksums are SHA-256 over trimmed, newline-normalized content; an older raw-line-ending checksum can be updated when it matches the same SQL. An edited applied migration fails by default. Never use the compatibility checksum override as routine recovery.

Use a dedicated migration credential and one controlled migration job per schema. This executor does not take a distributed migration lock; concurrent runners are not safe to assume. There is no live-database drift reconciliation or automatic rollback tracking. executeSqlFile runs trusted SQL, not a coordinated migration rollback.

## 5. History tables and projections

When options.history is true, the generator emits a history model alongside the main model. A standard .base-history.json template controls history fields and behavior (inspect loadBaseHistoryConfig and the exact generated result). The usual generated history table includes entityId, historyId, version, operation, audit fields and business fields. A unique constraint covers entityId/version.

The standard trigger contract makes history the write source and the main table the current projection. Direct main-table writes are refused. History insertion derives version and updates the projected main row through trigger logic. Do not enable history and keep an ordinary main-delegate create/update implementation unchanged. Generate and review both schema and trigger SQL. Apply the migration before calling repositories that write history.

Use a history row with the complete fields required by your generated model, rather than assuming a partial patch is enough. Determine deletion semantics from the generated schema and trigger SQL. HistoryOperation can be INSERT, UPDATE or DELETE; explicitly supply operation when inference from deletedAt is not your intended behavior. Verify current projection and historical versions after every write.

BaseRepository uses the shared transaction context in its protected db getter. The abstract entityModel/historyModel getters must use this.db, not this.prisma directly. findById uses id; findAll(activeOnly) applies an active field only when an argument is passed (the model must actually contain active); findHistory filters the configured history foreign-key name and orders by version ascending.

createHistoryEntity reads the latest history version (0 if absent), computes a deterministic UUIDv5 from top-level sorted data, entityId and next version, obtains funcName/operation from historyAuditFields, and creates a history row with updatedAt and optional createdBy. Top-level BigInt values are converted to strings for key generation. It is not canonical deep JSON serialization, a locking protocol or a universal idempotency guarantee. The trigger and database constraints must handle actual concurrent version writes; exercise races on the real schema.

historyAuditFields uses an active workflow/step reference as workflowKey/stepKey, otherwise the supplied fallback function name. If no operation is passed: previousVersion 0 means INSERT; otherwise non-null data.deletedAt means DELETE; otherwise UPDATE.

## 6. Runtime and connection affinity

NestInfraPrismaModule is global. Its forRoot options include schema, connectionString and createClient. It exposes the main client token, shared transaction context, pinned pool and NestInfraPrismaTools. The createClient callback receives the package-configured adapter, so use the generated PrismaClient for the host schema. The generated Prisma model schema is static; setting search_path does not rewrite generated @@schema mappings.

The runtime adapter includes time-zone/parameter handling. Consult the exported adapter functions and test Date, timestamptz, offset values and precision against the actual PostgreSQL version. Keep your application and database time convention explicit.

PinnedPrismaClientPool creates reusable clients with a single pg connection each. A free lease is returned from the idle list; otherwise a new client is created or the caller waits. Default max is 10, acquireTimeoutMs 10000 and maxWaiting 4*max. Pool exhaustion yields 503. release gives a lease to the next waiter or returns it idle; discard removes a poisoned connection, disconnects it and can create a replacement for a waiting caller. Shutdown disconnects known clients.

**Known limitation:** the current create path adds a client to the tracked pool only after asynchronous connect; simultaneous acquire calls may exceed max. Treat max as a configuration target, not a hard concurrency guarantee. Test with real load and budget database connections before production. Also test shutdown while requests are active. Never reuse a connection with uncertain transaction state.

## 7. Seeder internals

createSeeder generates a timestamped folder with seed.ts; it expects a consumer-owned prisma-client factory in the parent folder. BaseSeeder.seed connects its own client, invokes run, logs outcome, disconnects in finally. runSeeders also manages its supplied tracking client. Do not use the main live application client for maintenance.

BaseSeeder.insertHistory validates SQL table and field identifiers, sets base history metadata and uses parameter placeholders for values. Its business fields can override some generated metadata; pass only intended fields compatible with your schema. It uses an initial version value that the history trigger is expected to resolve. Do not use this helper without the matching trigger contract. Seeder UUID keys are deterministic for the supplied top-level data/entity/version; stable entity IDs and database uniqueness remain necessary.

Review tracked seeder names and content checksums; use idempotent data insertion and separate credentials. A seeder failure must be visible to the deployment process.

## 8. Extension points and source map

The [migration IR](API-Migration-Models), [migration operations](API-Migration-Operations), [SQL generators](API-Migration-SQL-Generators), [migration pipeline](API-Migration-Engine), [runtime and repository](API-Prisma-Runtime) and [seeders](API-Seeders) pages include exact public declarations. Advanced consumers can call the components directly, but should prefer the high-level generation/maintenance APIs unless custom behavior is required. No extra abstraction is required for ordinary CRUD without history.

# Migration Engine | API reference

Schema parsers, differ, SQL generator, snapshot, filesystem, triggers and migration executor.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 23 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [applyMigrations](#applymigrations) (function)
- [AttributeMapper](#attributemapper) (class)
- [ConstraintDiffer](#constraintdiffer) (class)
- [createParser](#createparser) (function)
- [createSqlGenerator](#createsqlgenerator) (function)
- [DatabaseDiffer](#databasediffer) (class)
- [EnumDiffer](#enumdiffer) (class)
- [executeSqlFile](#executesqlfile) (function)
- [FieldMapper](#fieldmapper) (class)
- [FileSnapshotRepository](#filesnapshotrepository) (class)
- [LocalFilesystem](#localfilesystem) (class)
- [makeCreateMigrationCommand](#makecreatemigrationcommand) (function)
- [MigrationFileBuilder](#migrationfilebuilder) (class)
- [MigrationFilesystem](#migrationfilesystem) (interface)
- [MigrationTriggerGenerator](#migrationtriggergenerator) (class)
- [PrismaSchemaParser](#prismaschemaparser) (class)
- [RollbackGenerator](#rollbackgenerator) (class)
- [SchemaDiffer](#schemadiffer) (interface)
- [SchemaParser](#schemaparser) (interface)
- [SnapshotRepository](#snapshotrepository) (interface)
- [TableDiffer](#tablediffer) (class)
- [TriggerOutput](#triggeroutput) (interface)
- [TypeMapper](#typemapper) (class)

## applyMigrations

Applies unapplied migration.sql files sequentially using PostgreSQL transactions and stored checksums. No distributed migration lock; run a single job.

```ts
export declare function applyMigrations(projectDir: string, dbUri: string, schema: string): Promise<void>;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/pg-executor.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AttributeMapper

Converts the corresponding source representation into the migration or log-search model.

```ts
export declare class AttributeMapper {
    extractDefault(field: any): DefaultValue | undefined;
    isIdentity(field: any): boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/parser/attribute-mapper.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ConstraintDiffer

Compares the corresponding old and new schema representations and emits migration operations.

```ts
export declare class ConstraintDiffer {
    diffPrimaryKeys(oldTable: Table | undefined, newTable: Table, schemaName?: string): MigrationOperation[];
    diffForeignKeys(oldTable: Table | undefined, newTable: Table, schemaName?: string): MigrationOperation[];
    diffUniqueConstraints(oldTable: Table | undefined, newTable: Table, schemaName?: string): MigrationOperation[];
    diffIndexes(oldTable: Table | undefined, newTable: Table, schemaName?: string): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/differ/constraint-differ.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## createParser

Export from engine.factory. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function createParser(defaultSchema: string): PrismaSchemaParser;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/services/engine.factory.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## createSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare function createSqlGenerator(): PostgresSqlGenerator;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/services/engine.factory.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DatabaseDiffer

Compares the corresponding old and new schema representations and emits migration operations.

```ts
export declare class DatabaseDiffer implements SchemaDiffer {
    constructor(enumDiffer?: EnumDiffer, tableDiffer?: TableDiffer, constraintDiffer?: ConstraintDiffer);
    diff(oldSchema: DatabaseSchema, newSchema: DatabaseSchema): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/differ/database-differ.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EnumDiffer

Compares the corresponding old and new schema representations and emits migration operations.

```ts
export declare class EnumDiffer {
    diff(oldEnums: readonly DatabaseEnum[], newEnums: readonly DatabaseEnum[]): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/differ/enum-differ.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## executeSqlFile

Executes a trusted SQL file against the selected schema. Does not manage rollback tracking or a migration graph.

```ts
export declare function executeSqlFile(filePath: string, connectionString: string, schema: string): Promise<void>;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/pg-executor.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## FieldMapper

Converts the corresponding source representation into the migration or log-search model.

```ts
export declare class FieldMapper {
    constructor(typeMapper?: TypeMapper, attributeMapper?: AttributeMapper);
    mapScalarField(field: any, enums: Set<string>): Column;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/parser/field-mapper.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## FileSnapshotRepository

Export from file-snapshot-repository. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class FileSnapshotRepository implements SnapshotRepository {
    constructor(filesystem: MigrationFilesystem, serializer?: SchemaSerializer);
    findLatest(): Promise<DatabaseSchema | null>;
    save(migrationDir: string, schema: DatabaseSchema): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/repositories/file-snapshot-repository.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## LocalFilesystem

Export from local-filesystem. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class LocalFilesystem implements MigrationFilesystem {
    constructor(migrationsDir: string);
    createMigrationDir(name: string): string;
    writeFile(dir: string, filename: string, content: string): void;
    readFile(dir: string, filename: string): string | null;
    getMigrationDirs(): string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/filesystem/local-filesystem.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## makeCreateMigrationCommand

Constructs the migration pipeline from project paths, schema, parser, differ, SQL generator, rollback generator, snapshots and trigger generator.

```ts
export declare function makeCreateMigrationCommand(projectDir: string | undefined, schema: string, schemasDir?: string, schemaFile?: string): CreateMigrationCommand;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/services/dependency-container.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## MigrationFileBuilder

Export from migration-file-builder. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class MigrationFileBuilder {
    build(upSql: string, rollbackSql: string): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/builders/migration-file-builder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## MigrationFilesystem

TypeScript contract used by local-filesystem. Import as a type when no runtime value is needed.

```ts
export interface MigrationFilesystem {
    createMigrationDir(name: string): string;
    writeFile(dir: string, filename: string, content: string): void;
    readFile(dir: string, filename: string): string | null;
    getMigrationDirs(): string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/filesystem/local-filesystem.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## MigrationTriggerGenerator

Export from trigger-generator. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class MigrationTriggerGenerator {
    constructor(schemasDir: string | undefined, schema: string);
    generate(changedTables: string[]): TriggerOutput;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/services/trigger-generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrismaSchemaParser

Export from prisma-schema-parser. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class PrismaSchemaParser implements SchemaParser {
    constructor(opts?: {
        fieldMapper?: FieldMapper;
        typeMapper?: TypeMapper;
        defaultSchema?: string;
    });
    parse(schemaPath: string): Promise<DatabaseSchema>;
    parseContent(content: string): Promise<DatabaseSchema>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/parser/prisma-schema-parser.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## RollbackGenerator

Export from rollback-generator. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class RollbackGenerator {
    reverse(operations: MigrationOperation[]): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/rollback/rollback-generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SchemaDiffer

TypeScript contract used by schema-differ. Import as a type when no runtime value is needed.

```ts
export interface SchemaDiffer {
    diff(oldSchema: DatabaseSchema, newSchema: DatabaseSchema): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/differ/schema-differ.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SchemaParser

TypeScript contract used by prisma-schema-parser. Import as a type when no runtime value is needed.

```ts
export interface SchemaParser {
    parse(schemaPath: string): Promise<DatabaseSchema>;
    parseContent(content: string): Promise<DatabaseSchema>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/parser/prisma-schema-parser.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SnapshotRepository

TypeScript contract used by file-snapshot-repository. Import as a type when no runtime value is needed.

```ts
export interface SnapshotRepository {
    findLatest(): Promise<DatabaseSchema | null>;
    save(migrationDir: string, schema: DatabaseSchema): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/repositories/file-snapshot-repository.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TableDiffer

Compares the corresponding old and new schema representations and emits migration operations.

```ts
export declare class TableDiffer {
    diffColumns(oldTable: Table | undefined, newTable: Table, schemaName?: string): MigrationOperation[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/differ/table-differ.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TriggerOutput

TypeScript contract used by trigger-generator. Import as a type when no runtime value is needed.

```ts
export interface TriggerOutput {
    upSql: string;
    rollbackSql: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/services/trigger-generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TypeMapper

Converts the corresponding source representation into the migration or log-search model.

```ts
export declare class TypeMapper {
    prismaTypeToScalar(prismaType: string): ColumnType;
    nativeTypeToColumnType(nativeType: [
        string,
        ...unknown[]
    ]): ColumnType;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/parser/type-mapper.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

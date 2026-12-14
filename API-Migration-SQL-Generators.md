# Migration SQL Generators | API reference

Individual PostgreSQL operation renderers and type rendering.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 21 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [AddColumnSqlGenerator](#addcolumnsqlgenerator) (class)
- [AlterColumnDefaultSqlGenerator](#altercolumndefaultsqlgenerator) (class)
- [AlterColumnNullabilitySqlGenerator](#altercolumnnullabilitysqlgenerator) (class)
- [AlterColumnTypeSqlGenerator](#altercolumntypesqlgenerator) (class)
- [AlterEnumAddValueSqlGenerator](#alterenumaddvaluesqlgenerator) (class)
- [CreateEnumSqlGenerator](#createenumsqlgenerator) (class)
- [CreateForeignKeySqlGenerator](#createforeignkeysqlgenerator) (class)
- [CreateIndexSqlGenerator](#createindexsqlgenerator) (class)
- [CreatePrimaryKeySqlGenerator](#createprimarykeysqlgenerator) (class)
- [CreateTableSqlGenerator](#createtablesqlgenerator) (class)
- [CreateUniqueConstraintSqlGenerator](#createuniqueconstraintsqlgenerator) (class)
- [DropColumnSqlGenerator](#dropcolumnsqlgenerator) (class)
- [DropEnumSqlGenerator](#dropenumsqlgenerator) (class)
- [DropForeignKeySqlGenerator](#dropforeignkeysqlgenerator) (class)
- [DropIndexSqlGenerator](#dropindexsqlgenerator) (class)
- [DropPrimaryKeySqlGenerator](#dropprimarykeysqlgenerator) (class)
- [DropTableSqlGenerator](#droptablesqlgenerator) (class)
- [DropUniqueConstraintSqlGenerator](#dropuniqueconstraintsqlgenerator) (class)
- [PostgresSqlGenerator](#postgressqlgenerator) (class)
- [SqlGenerator](#sqlgenerator) (interface)
- [TypeRenderer](#typerenderer) (class)

## AddColumnSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class AddColumnSqlGenerator implements SqlGenerator<AddColumnOperation> {
    generate(op: AddColumnOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/column-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnDefaultSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class AlterColumnDefaultSqlGenerator implements SqlGenerator<AlterColumnDefaultOperation> {
    generate(op: AlterColumnDefaultOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/column-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnNullabilitySqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class AlterColumnNullabilitySqlGenerator implements SqlGenerator<AlterColumnNullabilityOperation> {
    generate(op: AlterColumnNullabilityOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/column-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnTypeSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class AlterColumnTypeSqlGenerator implements SqlGenerator<AlterColumnTypeOperation> {
    generate(op: AlterColumnTypeOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/column-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterEnumAddValueSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class AlterEnumAddValueSqlGenerator implements SqlGenerator<AlterEnumAddValueOperation> {
    generate(op: AlterEnumAddValueOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/enum-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateEnumSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreateEnumSqlGenerator implements SqlGenerator<CreateEnumOperation> {
    generate(op: CreateEnumOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/enum-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateForeignKeySqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreateForeignKeySqlGenerator implements SqlGenerator<CreateForeignKeyOperation> {
    generate(op: CreateForeignKeyOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateIndexSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreateIndexSqlGenerator implements SqlGenerator<CreateIndexOperation> {
    generate(op: CreateIndexOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/index-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreatePrimaryKeySqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreatePrimaryKeySqlGenerator implements SqlGenerator<CreatePrimaryKeyOperation> {
    generate(op: CreatePrimaryKeyOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateTableSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreateTableSqlGenerator implements SqlGenerator<CreateTableOperation> {
    generate(op: CreateTableOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/table-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateUniqueConstraintSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class CreateUniqueConstraintSqlGenerator implements SqlGenerator<CreateUniqueConstraintOperation> {
    generate(op: CreateUniqueConstraintOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropColumnSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropColumnSqlGenerator implements SqlGenerator<DropColumnOperation> {
    generate(op: DropColumnOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/column-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropEnumSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropEnumSqlGenerator implements SqlGenerator<DropEnumOperation> {
    generate(op: DropEnumOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/enum-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropForeignKeySqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropForeignKeySqlGenerator implements SqlGenerator<DropForeignKeyOperation> {
    generate(op: DropForeignKeyOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropIndexSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropIndexSqlGenerator implements SqlGenerator<DropIndexOperation> {
    generate(op: DropIndexOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/index-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropPrimaryKeySqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropPrimaryKeySqlGenerator implements SqlGenerator<DropPrimaryKeyOperation> {
    generate(op: DropPrimaryKeyOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropTableSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropTableSqlGenerator implements SqlGenerator<DropTableOperation> {
    generate(op: DropTableOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/table-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropUniqueConstraintSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class DropUniqueConstraintSqlGenerator implements SqlGenerator<DropUniqueConstraintOperation> {
    generate(op: DropUniqueConstraintOperation): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/constraint-generators.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PostgresSqlGenerator

Renders PostgreSQL SQL for the corresponding migration operation. Inspect the generated statement and apply it through a reviewed migration.

```ts
export declare class PostgresSqlGenerator {
    register(kind: string, generator: SqlGenerator<any>): void;
    generateUp(operations: MigrationOperation[]): string;
    generateDown(operations: MigrationOperation[]): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/postgres-sql-generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SqlGenerator

TypeScript contract used by sql-generator.interface. Import as a type when no runtime value is needed.

```ts
export interface SqlGenerator<T extends MigrationOperation> {
    generate(op: T): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/sql-generator.interface.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TypeRenderer

Export from type-renderer. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class TypeRenderer {
    render(columnType: ColumnType): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/generators/type-renderer.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

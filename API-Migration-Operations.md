# Migration Operations | API reference

Typed changes consumed by migration SQL and rollback generators.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 21 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [AddColumnOperation](#addcolumnoperation) (class)
- [AlterColumnDefaultOperation](#altercolumndefaultoperation) (class)
- [AlterColumnNullabilityOperation](#altercolumnnullabilityoperation) (class)
- [AlterColumnTypeOperation](#altercolumntypeoperation) (class)
- [AlterEnumAddValueOperation](#alterenumaddvalueoperation) (class)
- [CreateEnumOperation](#createenumoperation) (class)
- [CreateForeignKeyOperation](#createforeignkeyoperation) (class)
- [CreateIndexOperation](#createindexoperation) (class)
- [CreatePrimaryKeyOperation](#createprimarykeyoperation) (class)
- [CreateTableOperation](#createtableoperation) (class)
- [CreateUniqueConstraintOperation](#createuniqueconstraintoperation) (class)
- [DropColumnOperation](#dropcolumnoperation) (class)
- [DropEnumOperation](#dropenumoperation) (class)
- [DropForeignKeyOperation](#dropforeignkeyoperation) (class)
- [DropIndexOperation](#dropindexoperation) (class)
- [DropPrimaryKeyOperation](#dropprimarykeyoperation) (class)
- [DropTableOperation](#droptableoperation) (class)
- [DropUniqueConstraintOperation](#dropuniqueconstraintoperation) (class)
- [MigrationOperation](#migrationoperation) (interface)
- [RenameColumnOperation](#renamecolumnoperation) (class)
- [RenameTableOperation](#renametableoperation) (class)

## AddColumnOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class AddColumnOperation implements MigrationOperation {
    readonly tableName: string;
    readonly column: Column;
    readonly schemaName?: string | undefined;
    readonly kind = "add_column";
    constructor(tableName: string, column: Column, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnDefaultOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class AlterColumnDefaultOperation implements MigrationOperation {
    readonly tableName: string;
    readonly columnName: string;
    readonly newDefault: DefaultValue | undefined;
    readonly oldDefault: DefaultValue | undefined;
    readonly schemaName?: string | undefined;
    readonly kind = "alter_column_default";
    constructor(tableName: string, columnName: string, newDefault: DefaultValue | undefined, oldDefault: DefaultValue | undefined, schemaName?: string | undefined);
    get isDropDefault(): boolean;
    get isSetDefault(): boolean;
    get isChangeDefault(): boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnNullabilityOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class AlterColumnNullabilityOperation implements MigrationOperation {
    readonly tableName: string;
    readonly columnName: string;
    readonly setNotNull: boolean;
    readonly schemaName?: string | undefined;
    readonly kind = "alter_column_nullability";
    constructor(tableName: string, columnName: string, setNotNull: boolean, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterColumnTypeOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class AlterColumnTypeOperation implements MigrationOperation {
    readonly tableName: string;
    readonly columnName: string;
    readonly newType: ColumnType;
    readonly oldType: ColumnType;
    readonly schemaName?: string | undefined;
    readonly kind = "alter_column_type";
    constructor(tableName: string, columnName: string, newType: ColumnType, oldType: ColumnType, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## AlterEnumAddValueOperation

Export from enum-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class AlterEnumAddValueOperation implements MigrationOperation {
    readonly enumName: string;
    readonly value: string;
    readonly schemaName?: string | undefined;
    readonly kind = "alter_enum_add_value";
    constructor(enumName: string, value: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/enum-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateEnumOperation

Export from enum-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreateEnumOperation implements MigrationOperation {
    readonly enumDef: DatabaseEnum;
    readonly kind = "create_enum";
    constructor(enumDef: DatabaseEnum);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/enum-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateForeignKeyOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreateForeignKeyOperation implements MigrationOperation {
    readonly tableName: string;
    readonly foreignKey: ForeignKey;
    readonly schemaName?: string | undefined;
    readonly kind = "create_foreign_key";
    constructor(tableName: string, foreignKey: ForeignKey, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateIndexOperation

Export from index-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreateIndexOperation implements MigrationOperation {
    readonly tableName: string;
    readonly index: Index;
    readonly schemaName?: string | undefined;
    readonly kind = "create_index";
    constructor(tableName: string, index: Index, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/index-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreatePrimaryKeyOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreatePrimaryKeyOperation implements MigrationOperation {
    readonly tableName: string;
    readonly primaryKey: PrimaryKey;
    readonly schemaName?: string | undefined;
    readonly kind = "create_primary_key";
    constructor(tableName: string, primaryKey: PrimaryKey, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateTableOperation

Export from table-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreateTableOperation implements MigrationOperation {
    readonly table: Table;
    readonly kind = "create_table";
    constructor(table: Table);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/table-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CreateUniqueConstraintOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class CreateUniqueConstraintOperation implements MigrationOperation {
    readonly tableName: string;
    readonly constraint: UniqueConstraint;
    readonly schemaName?: string | undefined;
    readonly kind = "create_unique_constraint";
    constructor(tableName: string, constraint: UniqueConstraint, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropColumnOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropColumnOperation implements MigrationOperation {
    readonly tableName: string;
    readonly columnName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_column";
    constructor(tableName: string, columnName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropEnumOperation

Export from enum-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropEnumOperation implements MigrationOperation {
    readonly enumName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_enum";
    constructor(enumName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/enum-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropForeignKeyOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropForeignKeyOperation implements MigrationOperation {
    readonly tableName: string;
    readonly constraintName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_foreign_key";
    constructor(tableName: string, constraintName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropIndexOperation

Export from index-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropIndexOperation implements MigrationOperation {
    readonly indexName: string;
    readonly tableName?: string | undefined;
    readonly schemaName?: string | undefined;
    readonly index?: Index | undefined;
    readonly kind = "drop_index";
    constructor(indexName: string, tableName?: string | undefined, schemaName?: string | undefined, index?: Index | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/index-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropPrimaryKeyOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropPrimaryKeyOperation implements MigrationOperation {
    readonly tableName: string;
    readonly constraintName?: string | undefined;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_primary_key";
    constructor(tableName: string, constraintName?: string | undefined, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropTableOperation

Export from table-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropTableOperation implements MigrationOperation {
    readonly tableName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_table";
    constructor(tableName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/table-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DropUniqueConstraintOperation

Export from constraint-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class DropUniqueConstraintOperation implements MigrationOperation {
    readonly tableName: string;
    readonly constraintName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "drop_unique_constraint";
    constructor(tableName: string, constraintName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/constraint-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## MigrationOperation

Typed migration operation representing a schema change. Consumed by the SQL and rollback pipeline; not a database command by itself.

```ts
export interface MigrationOperation {
    readonly kind: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/migration-operation.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## RenameColumnOperation

Export from column-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class RenameColumnOperation implements MigrationOperation {
    readonly tableName: string;
    readonly oldName: string;
    readonly newName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "rename_column";
    constructor(tableName: string, oldName: string, newName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/column-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## RenameTableOperation

Export from table-operations. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare class RenameTableOperation implements MigrationOperation {
    readonly oldName: string;
    readonly newName: string;
    readonly schemaName?: string | undefined;
    readonly kind = "rename_table";
    constructor(oldName: string, newName: string, schemaName?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/operations/table-operations.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

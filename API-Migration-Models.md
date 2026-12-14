# Migration Models | API reference

Intermediate database schema models, column types, defaults, indexes and constraints.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 39 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [arrayType](#arraytype) (function)
- [ArrayType](#arraytype) (interface)
- [autoincrementDefault](#autoincrementdefault) (function)
- [CheckConstraint](#checkconstraint) (class)
- [Column](#column) (class)
- [ColumnProperties](#columnproperties) (interface)
- [ColumnType](#columntype) (type)
- [columnTypeEquals](#columntypeequals) (function)
- [DatabaseEnum](#databaseenum) (class)
- [DatabaseEnumProperties](#databaseenumproperties) (interface)
- [DatabaseSchema](#databaseschema) (class)
- [DatabaseSchemaProperties](#databaseschemaproperties) (interface)
- [defaultEquals](#defaultequals) (function)
- [EMPTY_SCHEMA](#empty_schema) (constant)
- [enumType](#enumtype) (function)
- [EnumType](#enumtype) (interface)
- [EnumValue](#enumvalue) (class)
- [EnumValueProperties](#enumvalueproperties) (interface)
- [expressionDefault](#expressiondefault) (function)
- [ForeignKey](#foreignkey) (class)
- [ForeignKeyAction](#foreignkeyaction) (enum)
- [ForeignKeyProperties](#foreignkeyproperties) (interface)
- [Index](#index) (class)
- [indexEquals](#indexequals) (function)
- [IndexProperties](#indexproperties) (interface)
- [literalDefault](#literaldefault) (function)
- [MigrationDefaultValue](#migrationdefaultvalue) (type)
- [PrimaryKey](#primarykey) (class)
- [PrimaryKeyProperties](#primarykeyproperties) (interface)
- [scalar](#scalar) (function)
- [ScalarType](#scalartype) (interface)
- [ScalarTypeName](#scalartypename) (enum)
- [Schema](#schema) (class)
- [SchemaProperties](#schemaproperties) (interface)
- [Table](#table) (class)
- [TableProperties](#tableproperties) (interface)
- [UniqueConstraint](#uniqueconstraint) (class)
- [uniqueConstraintName](#uniqueconstraintname) (function)
- [UniqueConstraintProperties](#uniqueconstraintproperties) (interface)

## arrayType

Export from column-type. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function arrayType(elementType: ColumnType): ArrayType;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ArrayType

TypeScript contract used by column-type. Import as a type when no runtime value is needed.

```ts
export interface ArrayType {
    kind: 'array';
    elementType: ColumnType;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## autoincrementDefault

Export from default-value. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function autoincrementDefault(): DefaultValue;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/default-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## CheckConstraint

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class CheckConstraint {
    readonly name?: string | undefined;
    readonly expression?: string | undefined;
    constructor(name?: string | undefined, expression?: string | undefined);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/check-constraint.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Column

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class Column {
    readonly name: string;
    readonly columnType: ColumnType;
    readonly isNullable: boolean;
    readonly defaultValue?: DefaultValue;
    readonly isIdentity: boolean;
    readonly isArray: boolean;
    constructor(props: ColumnProperties);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ColumnProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface ColumnProperties {
    name: string;
    columnType: ColumnType;
    isNullable: boolean;
    defaultValue?: DefaultValue;
    isIdentity: boolean;
    isArray: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ColumnType

TypeScript contract used by column-type. Import as a type when no runtime value is needed.

```ts
export type ColumnType = ScalarType | EnumType | ArrayType;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## columnTypeEquals

Export from column-type. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function columnTypeEquals(a: ColumnType, b: ColumnType): boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DatabaseEnum

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class DatabaseEnum {
    readonly name: string;
    readonly values: readonly EnumValue[];
    readonly schemaName?: string;
    constructor(props: DatabaseEnumProperties);
    get valueNames(): readonly string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/database-enum.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DatabaseEnumProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface DatabaseEnumProperties {
    name: string;
    values: EnumValue[];
    schemaName?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/database-enum.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DatabaseSchema

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class DatabaseSchema {
    readonly schemas: ReadonlyMap<string, Schema>;
    constructor(props?: DatabaseSchemaProperties);
    get schemaList(): readonly Schema[];
    get allTables(): readonly {
        schema: Schema;
        table: import('./table').Table;
    }[];
    getSchema(name: string): Schema | undefined;
    getDefaultSchema(): Schema | undefined;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/database-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DatabaseSchemaProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface DatabaseSchemaProperties {
    schemas?: Schema[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/database-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## defaultEquals

Export from default-value. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function defaultEquals(a?: DefaultValue, b?: DefaultValue): boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/default-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EMPTY_SCHEMA

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const EMPTY_SCHEMA: DatabaseSchema;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/database-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## enumType

Export from column-type. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function enumType(enumName: string): EnumType;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EnumType

TypeScript contract used by column-type. Import as a type when no runtime value is needed.

```ts
export interface EnumType {
    kind: 'enum';
    enumName: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EnumValue

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class EnumValue {
    readonly name: string;
    constructor(props: EnumValueProperties);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/enum-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EnumValueProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface EnumValueProperties {
    name: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/enum-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## expressionDefault

Export from default-value. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function expressionDefault(value: string): DefaultValue;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/default-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ForeignKey

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class ForeignKey {
    readonly columnNames: readonly string[];
    readonly referencedTable: string;
    readonly referencedColumns: readonly string[];
    readonly onDelete: ForeignKeyAction;
    readonly onUpdate: ForeignKeyAction;
    readonly constraintName?: string;
    readonly schemaName?: string;
    constructor(props: ForeignKeyProperties);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/foreign-key.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ForeignKeyAction

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum ForeignKeyAction {
    CASCADE = "CASCADE",
    RESTRICT = "RESTRICT",
    NO_ACTION = "NO ACTION",
    SET_NULL = "SET NULL",
    SET_DEFAULT = "SET DEFAULT"
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/foreign-key.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ForeignKeyProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface ForeignKeyProperties {
    columnNames: string[];
    referencedTable: string;
    referencedColumns: string[];
    onDelete: ForeignKeyAction;
    onUpdate: ForeignKeyAction;
    constraintName?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/foreign-key.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Index

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class Index {
    readonly columnNames: readonly string[];
    readonly isUnique: boolean;
    readonly indexName?: string;
    readonly where?: string;
    constructor(props: IndexProperties);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/table-index.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## indexEquals

Export from table-index. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function indexEquals(a: Index, b: Index): boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/table-index.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## IndexProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface IndexProperties {
    columnNames: string[];
    isUnique: boolean;
    indexName?: string;
    where?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/table-index.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## literalDefault

Export from default-value. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function literalDefault(value: string | number | boolean | null): DefaultValue;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/default-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## MigrationDefaultValue

TypeScript contract used by default-value. Import as a type when no runtime value is needed.

Alias of `DefaultValue`.

```ts
export type DefaultValue = {
    kind: 'literal';
    value: string | number | boolean | null;
} | {
    kind: 'expression';
    value: string;
} | {
    kind: 'autoincrement';
};
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/default-value.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrimaryKey

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class PrimaryKey {
    readonly columnNames: readonly string[];
    readonly constraintName?: string;
    constructor(props: PrimaryKeyProperties);
    get isComposite(): boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/primary-key.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrimaryKeyProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface PrimaryKeyProperties {
    columnNames: string[];
    constraintName?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/primary-key.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## scalar

Export from column-type. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function scalar(name: ScalarTypeName, opts?: {
    length?: number;
    precision?: number;
    scale?: number;
}): ScalarType;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ScalarType

TypeScript contract used by column-type. Import as a type when no runtime value is needed.

```ts
export interface ScalarType {
    kind: 'scalar';
    name: ScalarTypeName;
    length?: number;
    precision?: number;
    scale?: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## ScalarTypeName

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum ScalarTypeName {
    TEXT = "TEXT",
    VARCHAR = "VARCHAR",
    INTEGER = "INTEGER",
    BIGINT = "BIGINT",
    BOOLEAN = "BOOLEAN",
    FLOAT = "FLOAT",
    DOUBLE_PRECISION = "DOUBLE_PRECISION",
    DECIMAL = "DECIMAL",
    TIMESTAMPTZ = "TIMESTAMPTZ",
    DATE = "DATE",
    JSONB = "JSONB",
    UUID = "UUID",
    SERIAL = "SERIAL",
    BIGSERIAL = "BIGSERIAL"
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/column-type.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Schema

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class Schema {
    readonly name: string;
    readonly tables: ReadonlyMap<string, Table>;
    readonly enums: ReadonlyMap<string, DatabaseEnum>;
    constructor(props: SchemaProperties);
    get tableList(): readonly Table[];
    get enumList(): readonly DatabaseEnum[];
    getTable(name: string): Table | undefined;
    hasTable(name: string): boolean;
    getEnum(name: string): DatabaseEnum | undefined;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SchemaProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface SchemaProperties {
    name: string;
    tables?: Table[];
    enums?: DatabaseEnum[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Table

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class Table {
    readonly name: string;
    readonly logicalName: string;
    readonly schemaName?: string;
    readonly columns: ReadonlyMap<string, Column>;
    readonly primaryKey?: PrimaryKey;
    readonly foreignKeys: readonly ForeignKey[];
    readonly uniqueConstraints: readonly UniqueConstraint[];
    readonly indexes: readonly Index[];
    constructor(props: TableProperties);
    get columnList(): readonly Column[];
    getColumn(name: string): Column | undefined;
    hasColumn(name: string): boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/table.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TableProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface TableProperties {
    name: string;
    logicalName: string;
    schemaName?: string;
    columns: Column[];
    primaryKey?: PrimaryKey;
    foreignKeys?: ForeignKey[];
    uniqueConstraints?: UniqueConstraint[];
    indexes?: Index[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/table.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## UniqueConstraint

Intermediate-representation database model. Used by schema parsing, comparison and SQL generation; does not query a live database.

```ts
export declare class UniqueConstraint {
    readonly columnNames: readonly string[];
    readonly constraintName?: string;
    constructor(props: UniqueConstraintProperties);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/unique-constraint.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## uniqueConstraintName

Export from unique-constraint. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function uniqueConstraintName(tableName: string, constraint: UniqueConstraint): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/unique-constraint.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## UniqueConstraintProperties

Construction properties for the corresponding migration intermediate-representation model.

```ts
export interface UniqueConstraintProperties {
    columnNames: string[];
    constraintName?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/migration-engine/domain/models/unique-constraint.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

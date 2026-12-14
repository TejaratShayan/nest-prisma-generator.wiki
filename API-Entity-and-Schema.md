# Entity and Schema | API reference

Descriptor contracts, parser, template engine, model and trigger generation.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 25 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [BaseHistoryConfig](#basehistoryconfig) (interface)
- [DefaultValue](#defaultvalue) (type)
- [defineEntity](#defineentity) (function)
- [EntityEnum](#entityenum) (interface)
- [EntityField](#entityfield) (interface)
- [EntityOptions](#entityoptions) (interface)
- [EntityPartialUnique](#entitypartialunique) (interface)
- [EntityRelation](#entityrelation) (interface)
- [EntitySchema](#entityschema) (interface)
- [FieldType](#fieldtype) (type)
- [generateSchema](#generateschema) (function)
- [GenerateSchemaOptions](#generateschemaoptions) (interface)
- [HistoryOperation](#historyoperation) (type)
- [INDEX_DOC_TAG](#index_doc_tag) (constant)
- [LEGACY_MIGRATION_SETTING](#legacy_migration_setting) (constant)
- [loadEntities](#loadentities) (function)
- [Parser](#parser) (class)
- [PrismaField](#prismafield) (interface)
- [PrismaGenerator](#prismagenerator) (class)
- [PrismaGeneratorOptions](#prismageneratoroptions) (interface)
- [PrismaModel](#prismamodel) (interface)
- [RelationAction](#relationaction) (type)
- [RelationType](#relationtype) (type)
- [TemplateEngine](#templateengine) (class)
- [UNIQUE_WHERE_DOC_TAG](#unique_where_doc_tag) (constant)

## BaseHistoryConfig

TypeScript contract used by prisma.generator. Import as a type when no runtime value is needed.

```ts
export interface BaseHistoryConfig {
    tableSuffix: string;
    fields: EntitySchema['fields'];
    modelAttributes: string[];
    triggers: {
        preventDirectWrite: boolean;
        autoVersion: boolean;
        upsert: boolean;
        deferrableFk: boolean;
    };
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## DefaultValue

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export type DefaultValue = 'uuid' | 'now' | 'autoincrement' | string | number | boolean;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## defineEntity

Typed identity helper for descriptor authoring; does not validate at runtime.

```ts
export declare function defineEntity(schema: EntitySchema): EntitySchema;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/entity-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntityEnum

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface EntityEnum {
    name: string;
    values: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntityField

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface EntityField {
    name: string;
    type: FieldType;
    enumName?: string;
    primary?: boolean;
    unique?: boolean;
    nullable?: boolean;
    default?: DefaultValue;
    length?: number;
    precision?: number;
    scale?: number;
    index?: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntityOptions

Configuration contract for Entity. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface EntityOptions {
    timestamps?: boolean;
    softDelete?: boolean;
    history?: boolean;
    schema?: string;
    uniqueFields?: string[][];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntityPartialUnique

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface EntityPartialUnique {
    fields: string[];
    where: string;
    name?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntityRelation

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface EntityRelation {
    name: string;
    type: RelationType;
    target: string;
    foreignKey?: string;
    foreignKeyType?: FieldType;
    mappedBy?: string;
    inversedBy?: string;
    onDelete?: RelationAction;
    onUpdate?: RelationAction;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## EntitySchema

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export interface EntitySchema {
    name: string;
    table: string;
    enums?: EntityEnum[];
    fields: EntityField[];
    relations?: EntityRelation[];
    unique?: string[][];
    uniqueWhere?: EntityPartialUnique[];
    options?: EntityOptions;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## FieldType

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export type FieldType = 'string' | 'text' | 'boolean' | 'int' | 'bigint' | 'float' | 'decimal' | 'uuid' | 'date' | 'datetime' | 'json' | 'enum';
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## generateSchema

Loads descriptors, generates models/enums/history and renders the schema to the configured path.

```ts
export declare function generateSchema(options: GenerateSchemaOptions): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/generate-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## GenerateSchemaOptions

Configuration contract for GenerateSchema. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface GenerateSchemaOptions extends PrismaGeneratorOptions {
    schemasDir: string;
    output: string;
    templatesDir?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/generate-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## HistoryOperation

Typed migration operation representing a schema change. Consumed by the SQL and rollback pipeline; not a database command by itself.

```ts
export type HistoryOperation = 'INSERT' | 'UPDATE' | 'DELETE';
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## INDEX_DOC_TAG

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const INDEX_DOC_TAG = "@index";
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## LEGACY_MIGRATION_SETTING

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LEGACY_MIGRATION_SETTING = "gateway.legacy_migration";
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## loadEntities

Loads trusted top-level JSON and .entity.ts descriptors. TypeScript wins for duplicate names; hidden files are skipped.

```ts
export declare function loadEntities(schemasDir: string): EntitySchema[];
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/generate-schema.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Parser

Loads JSON or trusted TS descriptor modules. Checks required entity name, table and fields, not every semantic constraint.

```ts
export declare class Parser {
    parse(filePath: string): EntitySchema;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/parser.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrismaField

TypeScript contract used by prisma.generator. Import as a type when no runtime value is needed.

```ts
export interface PrismaField {
    name: string;
    type: string;
    attributes: string[];
    attributesString: string;
    nullable: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrismaGenerator

Converts descriptors into Prisma model data, enum declarations and PostgreSQL history trigger SQL. Review generated SQL and field mappings.

```ts
export declare class PrismaGenerator {
    readonly schema: string;
    readonly legacyMigrationSetting: string;
    constructor(options: PrismaGeneratorOptions);
    generate(entity: EntitySchema, allEntities: EntitySchema[]): PrismaModel;
    generateHistoryModel(entity: EntitySchema, allEntities: EntitySchema[]): PrismaModel | null;
    loadBaseHistoryConfig(): BaseHistoryConfig;
    generateEnums(entities: EntitySchema[]): string;
    generateTriggers(entity: EntitySchema): string;
    generateAllTriggers(entities: EntitySchema[]): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrismaGeneratorOptions

Configuration contract for PrismaGenerator. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface PrismaGeneratorOptions {
    schema: string;
    schemasDir?: string;
    legacyMigrationSetting?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PrismaModel

TypeScript contract used by prisma.generator. Import as a type when no runtime value is needed.

```ts
export interface PrismaModel {
    name: string;
    table: string;
    schema: string;
    fields: PrismaField[];
    modelAttributes: string[];
    documentation: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## RelationAction

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export type RelationAction = 'Cascade' | 'Restrict' | 'NoAction' | 'SetNull' | 'SetDefault';
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## RelationType

TypeScript contract used by types. Import as a type when no runtime value is needed.

```ts
export type RelationType = 'one-to-one' | 'one-to-many' | 'many-to-one' | 'many-to-many';
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/types.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## TemplateEngine

Renders Handlebars templates using generated model data.

```ts
export declare class TemplateEngine {
    render(templatePath: string, data: unknown): string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/template.engin.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## UNIQUE_WHERE_DOC_TAG

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const UNIQUE_WHERE_DOC_TAG = "@uniqueWhere";
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma.generator.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

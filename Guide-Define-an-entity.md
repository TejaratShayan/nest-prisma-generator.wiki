# Define an entity

```ts
// tools/schemas/document.entity.ts
import { defineEntity } from '@nest-infra/prisma-generator';

export default defineEntity({
  name: 'Document',
  table: 'documents',
  fields: [
    { name: 'id', type: 'uuid', primary: true, default: 'uuid' },
    { name: 'version', type: 'int' },
    { name: 'title', type: 'string', length: 200 },
    { name: 'amount', type: 'decimal', precision: 18, scale: 4 },
    { name: 'deletedAt', type: 'datetime', nullable: true },
  ],
  options: { history: true },
  uniqueWhere: [{
    fields: ['title'],
    where: '"deletedAt" IS NULL',
  }],
});
```

JSON descriptors with the same object structure also work. The loader reads top-level .json and .entity.ts files (TS wins for a duplicate entity name); dot-prefixed files are excluded from normal entity loading. Use trusted descriptor files: TS descriptors execute as code. The loader checks name, table and fields; it is not an exhaustive schema validator.

### Descriptor reference

| Property | Meaning |
|---|---|
| name, table, fields | Required model name, SQL table name and field list. |
| fields[].name/type | string, text, boolean, int, bigint, float, decimal, uuid, date, datetime, json, enum. |
| primary, unique, nullable, index | Field constraints. |
| default | uuid, now, autoincrement, literal string/number/boolean; inspect generated schema. |
| length, precision, scale, enumName | Type-specific arguments. |
| enums | Array of {name, values}. |
| relations | name, target, type (one-to-one, one-to-many, many-to-one, many-to-many), optional foreignKey, foreignKeyType, mappedBy, inversedBy, onDelete/onUpdate. |
| unique, options.uniqueFields | Composite unique field arrays. |
| uniqueWhere | Partial unique index descriptors with fields, raw SQL where, optional name. |
| options | timestamps, softDelete, history, schema, uniqueFields. |

A partial unique index is created by the migration engine, not exposed as a Prisma findUnique selector. Predicates are trusted SQL using database column names; never concatenate untrusted input. Inspect names and field mappings, particularly for relations and custom indexes. PostgreSQL identifiers must be valid; the configured schema is a lower-case SQL identifier of at most 63 characters.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

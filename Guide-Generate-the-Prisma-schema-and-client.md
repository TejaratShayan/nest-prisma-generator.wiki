# Generate the Prisma schema and client

```bash
npx nest-prisma-generator tools/schemas src/infrastructure/prisma/schema.prisma example_app
npx prisma generate --schema=src/infrastructure/prisma/schema.prisma
```

The generator emits PostgreSQL datasource schemas and model @@schema mappings, enums and history models when enabled. The consumer's Prisma CLI config supplies its database URL; keep credentials in the environment. For Prisma 7, a typical config is:

```ts
// prisma.config.ts (consumer-owned)
import { defineConfig, env } from 'prisma/config';

export default defineConfig({
  schema: 'src/infrastructure/prisma/schema.prisma',
  datasource: { url: env('DATABASE_URL') },
});
```

Set DATABASE_URL before invoking Prisma commands. The generated schema uses prisma-client-js; import the generated PrismaClient from @prisma/client. Always generate for the same PostgreSQL schema you use in Nest. The runtime cannot change compiled @@schema mappings.

Programmatic generation:

```ts
import { generateSchema } from '@nest-infra/prisma-generator';

generateSchema({
  schema: 'example_app',
  schemasDir: 'tools/schemas',
  output: 'src/infrastructure/prisma/schema.prisma',
});
```

For programmatic loading of TS descriptors register tsx/cjs or run the script with tsx. The package CLI already registers its loader.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

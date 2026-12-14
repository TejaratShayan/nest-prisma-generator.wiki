# Seeders and maintenance

Create a template using the exported createSeeder(seedersDir, name, schema) or NestInfraPrismaTools.createSeeder(name). It generates seed.ts importing a consumer-owned prisma/seeder/prisma-client.ts factory. Implement that factory using createConfiguredPrismaAdapter and the generated client. Implement run() in a BaseSeeder subclass, using parameterized SQL for values or Prisma delegates.

```ts
import { BaseSeeder, createConfiguredPrismaAdapter } from '@nest-infra/prisma-generator';
import { PrismaClient } from '@prisma/client';

export function createPrismaClient() {
  return new PrismaClient({
    adapter: createConfiguredPrismaAdapter({
      schema: 'example_app',
      connectionString: process.env.DATABASE_URL!,
    }),
  });
}

// Illustrative seeder; choose deterministic data and idempotent writes.
export class ExampleSeeder extends BaseSeeder<PrismaClient> {
  constructor() { super(createPrismaClient(), 'example_app'); }
  async run(): Promise<void> {
    await this.prisma.$queryRawUnsafe('SELECT 1');
  }
}
```

Run seeders using runSeeders(client, seedersDir, schema, requested?) or the injected NestInfraPrismaTools.runSeeders(client, requested?). Supply a separate client (the runner manages its connection), not a live shared application client. A seeder must export a suitable Seeder class. The runner tracks names/checksums and reports failures; design seeder data to be replay-safe.

NestInfraPrismaTools exposes generateSchema(), generator(), createMigration(name?), applyMigrations(), executeSqlFile(file), createSeeder(name), and runSeeders(client, requested?). CLI commands are for generation; execution is an explicit application/deployment decision.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

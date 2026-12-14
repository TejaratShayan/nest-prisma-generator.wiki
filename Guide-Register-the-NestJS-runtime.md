# Register the NestJS runtime

```ts
import { Module } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';
import { NestInfraPrismaModule } from '@nest-infra/prisma-generator';

@Module({
  imports: [NestInfraPrismaModule.forRoot({
    schema: 'example_app',
    connectionString: process.env.DATABASE_URL!,
    createClient: adapter => new PrismaClient({ adapter }),
    poolMax: 10,
    pinnedPool: { max: 5, maxWaiting: 20, acquireTimeoutMs: 10000 },
  })],
})
export class DatabaseModule {}
```

Validate environment variables at startup. Register once: the module is global and the shared transaction context is not intended for multiple independent database registrations. For ConfigService or secret-manager injection use forRootAsync({ imports, inject, useFactory }) returning the same options. The module connects the main client and disconnects on shutdown; it never creates migrations, generates files or seeds data during application bootstrap.

Options: schema, connectionString and createClient are required; projectDir, schemasDir, schemaFile and seedersDir set maintenance paths; poolMax controls the main adapter; pinnedPool configures separate single-connection leases. Each pinned client uses one PostgreSQL connection. Default pinned max is 10, acquireTimeoutMs 10000, maxWaiting four times max.

### Inject the client and participate in workflow transactions

```ts
import { Inject, Injectable } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';
import {
  NEST_INFRA_PRISMA_CLIENT, transactionContext,
} from '@nest-infra/prisma-generator';

@Injectable()
export class DocumentRepository {
  constructor(
    @Inject(NEST_INFRA_PRISMA_CLIENT)
    private readonly prisma: PrismaClient,
  ) {}

  private get db(): PrismaClient {
    return (transactionContext.getStore() as PrismaClient | undefined)
      ?? this.prisma;
  }

  findById(id: string) {
    return this.db.document.findUnique({ where: { id } });
  }
}
```

Do not access the primary client directly from within a workflow transaction. Use the same context in every participating repository, and do not cache db outside the execution scope.

BaseRepository<TEntity, THistoryEntity, TClient> provides findById, findAll(activeOnly?), findHistory(entityId), and protected history creation/version helpers. Subclasses supply entityModel, historyModel, entityIdField, toDomain and toDomainHistory using the actual generated Prisma delegates. findAll(activeOnly) assumes an active column when a boolean is passed. Never assume a model has that field. Use the repository's db getter for transaction affinity. Inspect generated models before implementing custom mapping.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

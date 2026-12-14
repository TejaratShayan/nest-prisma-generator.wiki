# Prisma Runtime | API reference

Module options, client tokens, adapter, transaction context, repository, history helpers, pool and unique constraint errors.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 24 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [BaseRepository](#baserepository) (class)
- [configureHistoryStepResolver](#configurehistorystepresolver) (function)
- [createConfiguredPrismaAdapter](#createconfiguredprismaadapter) (function)
- [dropOffsetSeconds](#dropoffsetseconds) (function)
- [historyAuditFields](#historyauditfields) (function)
- [isUniqueViolationOn](#isuniqueviolationon) (function)
- [NEST_INFRA_PRISMA_CLIENT](#nest_infra_prisma_client) (constant)
- [NEST_INFRA_PRISMA_OPTIONS](#nest_infra_prisma_options) (constant)
- [NEST_INFRA_TRANSACTION_CONTEXT](#nest_infra_transaction_context) (constant)
- [nestInfraPrismaAdapter](#nestinfraprismaadapter) (function)
- [NestInfraPrismaModule](#nestinfraprismamodule) (class)
- [NestInfraPrismaModuleAsyncOptions](#nestinfraprismamoduleasyncoptions) (interface)
- [NestInfraPrismaModuleOptions](#nestinfraprismamoduleoptions) (interface)
- [NestInfraPrismaTools](#nestinfraprismatools) (class)
- [PinnedClient](#pinnedclient) (interface)
- [PinnedPoolExhaustedException](#pinnedpoolexhaustedexception) (class)
- [PinnedPoolOptions](#pinnedpooloptions) (interface)
- [PinnedPrismaClient](#pinnedprismaclient) (interface)
- [PinnedPrismaClientPool](#pinnedprismaclientpool) (class)
- [repairTimestamptzOf](#repairtimestamptzof) (function)
- [toUtcParameter](#toutcparameter) (function)
- [toUtcWallClock](#toutcwallclock) (function)
- [transactionContext](#transactioncontext) (constant)
- [uniqueViolationNamesOf](#uniqueviolationnamesof) (function)

## BaseRepository

Extension base for main/history model access, transaction-aware db selection and versioned record helpers. Subclasses supply generated delegates and mappings.

```ts
export declare abstract class BaseRepository<TEntity, THistoryEntity, TClient = any> {
    protected readonly prisma: TClient;
    protected constructor(prisma: TClient);
    protected get db(): typeof this.prisma;
    protected abstract get entityModel(): any;
    protected abstract get historyModel(): any;
    protected abstract get entityIdField(): string;
    findById(id: string): Promise<TEntity | null>;
    findAll(activeOnly?: boolean): Promise<TEntity[]>;
    findHistory(entityId: string): Promise<THistoryEntity[]>;
    protected abstract toDomain(row: any): TEntity;
    protected abstract toDomainHistory(row: any): THistoryEntity;
    protected getLatestVersion(entityId: string): Promise<number>;
    protected createHistoryEntity(data: Record<string, unknown>, entityId: string, operation?: 'INSERT' | 'UPDATE' | 'DELETE', createdBy?: string | null): Promise<THistoryEntity>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/base.repository.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## configureHistoryStepResolver

Configures optional workflow-step lookup for history audit fields.

```ts
export declare function configureHistoryStepResolver(resolver: typeof currentWorkflowStep): void;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/history-audit.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## createConfiguredPrismaAdapter

Creates the PostgreSQL adapter for the chosen connection string and schema, including UTC and search_path behavior.

```ts
export declare function createConfiguredPrismaAdapter(options: Pick<NestInfraPrismaModuleOptions, 'schema' | 'connectionString'>, max?: number): PrismaPg;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## dropOffsetSeconds

Export from prisma-adapter. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function dropOffsetSeconds(value: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## historyAuditFields

Builds history audit metadata using the current workflow/step or the supplied fallback.

```ts
export declare function historyAuditFields(input: HistoryAuditInput): HistoryAuditResult;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/history-audit.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## isUniqueViolationOn

Tests a unique violation against expected constraint names; do not treat unrelated database errors as conflicts.

```ts
export declare function isUniqueViolationOn(error: unknown, name: string): error is PrismaClientKnownRequestError;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-unique-violation.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NEST_INFRA_PRISMA_CLIENT

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const NEST_INFRA_PRISMA_CLIENT: unique symbol;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NEST_INFRA_PRISMA_OPTIONS

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const NEST_INFRA_PRISMA_OPTIONS: unique symbol;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NEST_INFRA_TRANSACTION_CONTEXT

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const NEST_INFRA_TRANSACTION_CONTEXT: unique symbol;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## nestInfraPrismaAdapter

Export from prisma-adapter. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function nestInfraPrismaAdapter(config: PoolConfig, schema?: string): PrismaPg;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NestInfraPrismaModule

Global Nest dynamic module exposing the main client, pinned pool, tools and shared transaction context. Requires a consumer-generated PrismaClient factory.

```ts
export declare class NestInfraPrismaModule {
    static forRoot<T extends PinnedClient>(options: NestInfraPrismaModuleOptions<T>): DynamicModule;
    static forRootAsync<T extends PinnedClient>(options: NestInfraPrismaModuleAsyncOptions<T>): DynamicModule;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NestInfraPrismaModuleAsyncOptions

Configuration contract for NestInfraPrismaModuleAsync. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface NestInfraPrismaModuleAsyncOptions<T extends PinnedClient = PinnedClient> {
    imports?: ModuleMetadata['imports'];
    inject?: any[];
    useFactory: (...args: any[]) => NestInfraPrismaModuleOptions<T> | Promise<NestInfraPrismaModuleOptions<T>>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NestInfraPrismaModuleOptions

Configuration contract for NestInfraPrismaModule. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface NestInfraPrismaModuleOptions<T extends PinnedClient = PinnedClient> {
    schema: string;
    connectionString: string;
    createClient: (adapter: PrismaPg) => T;
    projectDir?: string;
    schemasDir?: string;
    schemaFile?: string;
    seedersDir?: string;
    poolMax?: number;
    pinnedPool?: Omit<PinnedPoolOptions<T>, 'createClient'>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## NestInfraPrismaTools

Maintenance facade for schema generation, migration creation/application, SQL files and seeders. Operations are explicit; startup does not apply migrations.

```ts
export declare class NestInfraPrismaTools {
    readonly projectDir: string;
    readonly schemasDir: string;
    readonly schemaFile: string;
    readonly seedersDir: string;
    constructor(options: NestInfraPrismaModuleOptions);
    get schema(): string;
    generateSchema(): string;
    generator(): PrismaGenerator;
    createMigration(name?: string): Promise<{
        hasChanges: boolean;
        migrationDir?: string;
    }>;
    applyMigrations(): Promise<void>;
    executeSqlFile(file: string): Promise<void>;
    createSeeder(name: string): string;
    runSeeders(client: SeederRunnerClient, requested?: string[]): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma.module.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PinnedClient

TypeScript contract used by pinned-prisma-client.pool. Import as a type when no runtime value is needed.

```ts
export interface PinnedClient {
    $connect(): Promise<void>;
    $disconnect(): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/pinned-prisma-client.pool.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PinnedPoolExhaustedException

503 capacity error for exhausted pinned pool waiting limits or acquire timeout.

```ts
export declare class PinnedPoolExhaustedException extends ServiceUnavailableException {
    constructor(reason: string);
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/pinned-prisma-client.pool.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PinnedPoolOptions

Configuration contract for PinnedPool. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface PinnedPoolOptions<T extends PinnedClient> {
    createClient: () => T;
    max?: number;
    acquireTimeoutMs?: number;
    maxWaiting?: number;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/pinned-prisma-client.pool.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PinnedPrismaClient

TypeScript contract used by pinned-prisma-client.pool. Import as a type when no runtime value is needed.

```ts
export interface PinnedPrismaClient<T extends PinnedClient> {
    readonly client: T;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/pinned-prisma-client.pool.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## PinnedPrismaClientPool

Leases reusable one-connection clients. Bounded waiting and acquire timeout; concurrent client creation can exceed max in this version.

```ts
export declare class PinnedPrismaClientPool<T extends PinnedClient> implements OnModuleDestroy {
    constructor(options: PinnedPoolOptions<T>);
    acquire(): Promise<PinnedPrismaClient<T>>;
    release(leased: PinnedPrismaClient<T>): void;
    discard(leased: PinnedPrismaClient<T>): void;
    onModuleDestroy(): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/pinned-prisma-client.pool.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## repairTimestamptzOf

Export from prisma-adapter. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function repairTimestamptzOf(client: PoolClient): void;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## toUtcParameter

Export from prisma-adapter. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function toUtcParameter(value: unknown): unknown;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## toUtcWallClock

Export from prisma-adapter. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function toUtcWallClock(value: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-adapter.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## transactionContext

Export from transaction-context. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare const transactionContext: AsyncLocalStorage<unknown>;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/transaction-context.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## uniqueViolationNamesOf

Extracts constraint/index names from supported Prisma or PostgreSQL unique-violation error shapes.

```ts
export declare function uniqueViolationNamesOf(error: PrismaClientKnownRequestError): string[];
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/prisma/prisma-unique-violation.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

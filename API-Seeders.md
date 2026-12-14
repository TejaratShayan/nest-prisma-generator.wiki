# Seeders | API reference

Seeder construction, discovery, execution and client contracts.

**Source version:** `@nest-infra/prisma-generator@0.1.2`. 8 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## Symbols

- [BaseSeeder](#baseseeder) (class)
- [createSeeder](#createseeder) (function)
- [findSeederClass](#findseederclass) (function)
- [runSeeders](#runseeders) (function)
- [SeederClass](#seederclass) (type)
- [seederClassName](#seederclassname) (function)
- [SeederClient](#seederclient) (interface)
- [SeederRunnerClient](#seederrunnerclient) (interface)

## BaseSeeder

Abstract seeder base with database and history helpers. Implement run; use the generated model contract.

```ts
export declare abstract class BaseSeeder<TClient extends SeederClient> {
    protected readonly prisma: TClient;
    constructor(prisma: TClient, schema: string);
    abstract run(): Promise<void>;
    seed(): Promise<void>;
    protected insertHistory(table: string, data: Record<string, unknown>): Promise<string>;
    protected idempotencyKey(data: Record<string, unknown>, entityId: string, version: number): string;
    protected log(message: string, detail?: unknown): void;
    protected execute(sql: string, ...params: unknown[]): Promise<number>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/base.seeder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## createSeeder

Creates a timestamped seeder directory and seed.ts template with an application-owned Prisma client factory.

```ts
export declare function createSeeder(seedersDir: string, name: string, schema: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/create-seeder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## findSeederClass

Export from seeder-class. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function findSeederClass(mod: Record<string, unknown>): SeederClass;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/seeder-class.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## runSeeders

Discovers and executes selected seeders with tracking records. Owns the supplied client lifecycle; inspect failures and make writes replay-safe.

```ts
export declare function runSeeders(prisma: SeederRunnerClient, seedersDir: string, schema: string, requested?: string[]): Promise<void>;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/run-seeder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SeederClass

TypeScript contract used by seeder-class. Import as a type when no runtime value is needed.

```ts
export type SeederClass = new () => {
    seed(): Promise<void>;
};
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/seeder-class.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## seederClassName

Export from seeder-class. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function seederClassName(name: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/seeder-class.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SeederClient

TypeScript contract used by base.seeder. Import as a type when no runtime value is needed.

```ts
export interface SeederClient {
    $connect(): Promise<void>;
    $disconnect(): Promise<void>;
    $executeRawUnsafe(sql: string, ...params: any[]): Promise<number>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/base.seeder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

## SeederRunnerClient

TypeScript contract used by run-seeder. Import as a type when no runtime value is needed.

```ts
export interface SeederRunnerClient {
    $connect(): Promise<void>;
    $disconnect(): Promise<void>;
    $executeRawUnsafe(sql: string, ...args: any[]): Promise<number>;
    $queryRawUnsafe<T>(sql: string, ...args: any[]): Promise<T>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-prisma-generator/blob/v0.1.2/src/seeder/run-seeder.ts) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

# Production checklist and limitations

- Use one selected schema consistently, separate least-privilege app and migration roles, parameterize values, and review raw SQL.
- Verify generated schemas with the Prisma CLI; review SQL for partial indexes, foreign keys, history, precision and rollback.
- Test migrations on a disposable PostgreSQL instance; test existing-data upgrades, concurrency and backup restoration.
- Budget primary + pinned connections across every replica. The current pinned pool has a known concurrent-acquire limitation: simultaneous client creation may exceed the configured max. Do not treat max as a hard server-side connection cap until this is addressed; verify under load.
- Use explicit transactions and shared transaction context, and never hold a transaction across a long external call.
- Do not use partial unique constraints as Prisma findUnique inputs.
- This release passed 212 package tests, including descriptor/trigger generation. Real production PostgreSQL migrations, rollback and transaction concurrency are not certified by these tests.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

# Recommended project layout

```text
tools/schemas/
  document.entity.ts
src/infrastructure/prisma/
  schema.prisma          # generated
prisma/
  migrations/            # generated SQL + snapshots; version control
  seeder/
    prisma-client.ts     # consumer-owned client factory
    <timestamp>_Example/
      seed.ts
prisma.config.ts         # consumer-owned CLI configuration
```

The descriptors are the source of truth. Do not edit the generated schema manually and then expect those edits to survive regeneration.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

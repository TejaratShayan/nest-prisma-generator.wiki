# Development

```bash
npm ci --legacy-peer-deps --ignore-scripts
npm run type-check
npm test
npm run build
npm pack
```

See [descriptor types](https://github.com/TejaratShayan/nest-prisma-generator/blob/main/src/types.ts), [Prisma module](https://github.com/TejaratShayan/nest-prisma-generator/blob/main/src/prisma/prisma.module.ts), [migration engine](https://github.com/TejaratShayan/nest-prisma-generator/tree/main/src/migration-engine/) and [tests](https://github.com/TejaratShayan/nest-prisma-generator/tree/main/test/). MIT [LICENSE](https://github.com/TejaratShayan/nest-prisma-generator/blob/main/LICENSE). CI and npm publication are separate workflows.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

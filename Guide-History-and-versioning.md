# History and versioning

Enable options.history on the descriptor and ensure the required id/version and business fields are defined. Generate main/history models, review the trigger SQL and apply migrations. The package includes history audit helpers, deterministic idempotency keys and a configurable .base-history.json template.

For workflow-aware history:

```ts
import { configureHistoryStepResolver } from '@nest-infra/prisma-generator';
import { currentWorkflowStep } from '@nest-infra/workflow';

configureHistoryStepResolver(currentWorkflowStep);
```

Without a step context, historyAuditFields uses the repository/seeder fallback name. History operations are INSERT, UPDATE and DELETE. For the standard generated history triggers, the history table is the write source and the main table is the current projection; direct main-table writes are refused by the trigger. Insert a complete history record through a repository/seeder that matches the generated schema. Inspect the migration SQL and use the exact generated model fields. Do not write both independently. Verify versions and concurrent updates. The helper is not a general financial idempotency or audit ledger guarantee.

---
[Home](https://github.com/TejaratShayan/nest-prisma-generator/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-prisma-generator/wiki/API-Index)

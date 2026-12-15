# Review an update-only operation

> 我把按配置编码修改写成了 `query.one()` 加 `config.save()`，这样够简单吗？

On the synchronous 2.0.x path the two calls can change the contract. A first match hides duplicates. On the rich model backed by `AggregateCrudRepository`, `save()` permits insert or update.

For a unique business key, validate the code and trusted tenant, use an unpaged `findExactlyOne()`, handle absence, change the model and call `update()` in the same transaction. Treat a missing update result as failure. Keep a tenant-aware uniqueness constraint. Do not add another DAO or make the repository issue a second insert.

Check the [configuration example](../references/workflow.md#configuration) and [scoped wiring](../references/new-project.md). Exercise a deleted row, a duplicate result and a row made invisible before the update. The last case must leave the row count unchanged. Review under R01, R02, R05 and R07.

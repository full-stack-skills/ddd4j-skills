# Review a move to R2DBC

> 把同步订单服务搬到 Vert.x，能否直接在 `Mono` 里面调用充血查询和更新？

Keep the payment decision on `TradeOrder`. Use the [reactive repository](../references/adapters.md#reactive) and compose the lock, update and event handling. The synchronous model lookup and a global mapper cannot supply the subscription's connection. Avoid `block()`, a nested `subscribe()` or a second transaction around the child write.

Review under R05, R07 and R08. Subscribe concurrently for two tenants, cancel one write before completion and read both outcomes from new transactions. The cancelled operation must roll back, the other must retain its own scope, and connections must be released. `R2dbcCatalogTest.cancellationRollsBackParentAndSkuAndKeepsQueryScope` covers cancellation during goods creation. Add payment-specific evidence before claiming that payment cancellation was verified.

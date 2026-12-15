# Choose and bind one adapter

## Start with project evidence

Read the consuming module and its parent, BOM and dependency scopes. Look for `io.ddd4j` artifacts and the runtime's actual bootstrap or providers. A test fixture or dependency management entry alone cannot identify production wiring. If starting from an empty directory, use the requested host and JDK. For unknowns that affect compatibility, identify the decision before generating a POM.

The DDD4J framework lines pair 1.0.x with JDK 8 and Spring 5.3 when used, 2.0.x with JDK 17 and Spring 6, and 3.0.x with JDK 21 and Spring 7. Use the target wrapper and dependencies. A Boot, Quarkus or Cloud integration branch can have its own numbering. Verify its resolved DDD4J version. Never upgrade the platform just to reuse an example.

All types below describe the DDD4J `feature/2.0.x` working source. If available, start at `ddd4j-samples/AGENTS.md` sections `rows`, `repositories`, `registry`, `hosts` and `runtime-entries`. Otherwise inspect the matching source JAR or compiled signatures and installed starter. Do not copy unverified coordinates or depend on an application having sample modules.

## Entity, interface and implementation

Use the framework's `io.ddd4j:ddd4j-data-<suffix>` module. Under `io.ddd4j.data.<suffix>`, inspect `entity`, `repository` and `repository.impl.BaseRepositoryImpl`. Bind the same type arguments on the technology contract and its implementation. Here M is the aggregate, P the row, Q a query of M, ID the domain key, and MP the main row mapper. The ID strategy, including any database composite key, must fit the existing schema.

| Suffix and contract | Order example | Who supplies resources |
|---|---|---|
| `jpa` · `JpaAggregateRepository<M,P,Q,ID>` | `TradeOrderEntity extends AuditEntityBase` uses an IDENTITY column and an immutable tenant mapping. JPA `TenantAwareEntity` uses `TenantAwareId` and snowflake IDs. Check the schema before selecting it. | In the active transaction call `BaseRepositoryImpl.bind(JpaTradeOrderRepositoryImpl.class, manager, tenant)`. Bind the current EntityManager. |
| `mybatis` · `MybatisAggregateRepository<MP,M,P,Q,ID>` | `TradeOrderPO extends TenantAwareEntity`. `TradeOrderMapper extends MybatisCrudMapper<TradeOrderPO>`. Provide real SQL, tenant predicates, active rows and generated key handling. | Use mappers from the same SqlSession or transaction-aware proxies. Check mapper SQL and its binding before assuming inherited queries are sufficient. |
| `mybatisplus` · `MybatisAggregateRepository<MP,M,P,Q,ID>` | `TradeOrderPO extends TenantAwareEntity`. The mapper extends `BaseMapper<TradeOrderPO>`. Verify `@TableId`, logical deletion, tenant interceptor and audit handler. | Bind via `setBaseMapper`. Prefer inherited CRUD and Lambda operations. Use XML for complex SQL or locks. Keep JdbcTemplate out of this path. |
| `panache` · `PanacheAggregateRepository<M,P,Q,ID>` | `TradeOrderEntity extends TenantAwareEntity` defines the generated ID. Use the managed row repository `TradeOrderRows`. | Pass the CDI-managed rows and tenant to `bind` inside JTA. Do not create a parallel transaction for details. |
| `r2dbc` · `R2dbcAggregateRepository<M,P,Q,ID>` | `TradeOrderPO extends TenantAwareEntity`. Confirm the table, column annotations and ID generation against the driver. | Call `bind` with the transaction's Connection and tenant per subscription. Preserve Mono and Flux. |

The four synchronous order interfaces extend the domain's `TradeOrderRepository` alongside the adapter contract. `R2dbcTradeOrderRepository` extends the reactive contract alone and declares `Mono<TradeOrder>` reads. Share `TradeOrder` and its decisions without forcing it through a synchronous port.

One aggregate uses one adapter per persistence path. Native MyBatis and Plus have distinct package roots. Their similarly named interfaces and mappers cannot be interchanged. `ddd4j-sample-order-jdbc` shares schema and row conversion. It does not define a sixth business repository. The current Event Store and MQ Store families also use these five suffixes. They have dedicated append, claim or deduplication protocols and are optional for ordinary CRUD.

Store `createdBy`, `createdTime`, `updatedBy`, `updatedTime` and `deleted` once. Keep creation metadata on update. Set the tenant from the trusted transaction or request scope, never a writable payload. Include tenant and active-row criteria in every relevant lookup, parent or child write, lock, projection and count. Verify native SQL separately from interceptor-generated SQL.

## What registration actually provides

The synchronous contracts combine `AggregateCrudRepository<M, ID>` and `DomainObjectMapper<M, P>`. The reactive contract exposes its own publisher-based API. All five implementations use Core's `AbstractAggregateRepository` for generic resolution and `registerToRegistry()`. Preserve typed declarations and the adapter's resource initialization order. Avoid reflection helpers or duplicate registration in business subclasses.

- Type mappings (`MODEL_NAME`, `MODEL_QUERY`, `MODEL_PO`) describe classes. A bare `Query<M>` works for CRUD without registering a concrete query type. If several concrete queries map to one model, the host selects the default through `RepositoryRegistry.registerDefaultQuery` before creating the repositories. Prefer one query class for variants of the same filter.
- A stable synchronous repository backed by transaction-aware proxies can use `GLOBAL`. A fixed tenant, short-lived SqlSession, bound EntityManager or reactive Connection must not escape to that scope.
- With `SCOPED`, bind resources first. Inside a synchronous transaction, use `repo.withRepository(() -> ...)` for rich calls. `CatalogDatabase.inSession` nests goods and order bindings and restores the previous values on exit. Explicitly passed ports also work without static lookup.
- Reserve `STORAGE` for the dedicated event and messaging protocols. It cannot authorize normal business updates. Business domain classes should not import `RepositoryRegistry` directly. The Clean rules explicitly check this.

<a id="reactive"></a>

## Reactive resource ownership

The order example's `R2dbcTradeSession.execute` delegates to `R2dbcTransactions.execute`. Bind both repositories to the same connection, defer the work and supply Reactor Context with `contextWrite(orders::withRepository)` and `contextWrite(goods::withRepository)`. Prefer using the supplied repository directly. For reverse lookup inside that same subscription, the following expression uses actual order types.

```java
Mono<TradeOrder> current = transactions.execute(tenant, (goods, orders) ->
        R2dbcAggregateRepository.repositoryForQuery(
                TradeOrderQuery.class, R2dbcTradeOrderRepository.class)
                .flatMap(repo -> repo.findByOrderNo(orderNo)));
```

Here `transactions` is the sample's `R2dbcTradeSession`. Use `repo.findFirst(query)`, `repo.findList(query)`, `repo.page(query)` and `repo.updateById(model)` inside the chain. Map empty results according to the use case. Never use synchronous `Query.list()`, `model.update()`, `block()` or a detached `subscribe()`. Chain the asynchronous `fill` result. Commit before publishing the result, roll back failures and cancellation, and release the connection. Test cancellation while a write is in flight.

## Actual sample wiring

Trace the host POM through its start code to a concrete transaction owner. These choices in `scripts/verify-sample-persistence.py` describe the shipped sample sources, not an exhaustive compatibility matrix.

| Runtime | Order path |
|---|---|
| Spring | Default MVC selects JPA. The default WebFlux path selects R2DBC. Spring CQRS, Sa-Token and Shiro examples select JPA. Inspect the actual path even when both dependencies are present. |
| Guice | Javalin supplies HTTP routes. Its synchronous order samples use MyBatis-Plus. |
| Quarkus | Panache, CDI-managed row access and JTA. |
| Micronaut | Native MyBatis and synchronous session. |
| Helidon | JPA and a transaction-local EntityManager. |
| Vert.x | Reactive service, R2DBC transaction and Reactor Context. |
| Dropwizard | Native MyBatis and synchronous session. |

For synchronous samples, check the `CatalogDatabase.Adapter` service provider and classpath selection. Keep R2DBC off that synchronous SPI. Reuse the model and command when moving a service. Preserve its errors and observables while changing the handler, resource binding and cleanup.

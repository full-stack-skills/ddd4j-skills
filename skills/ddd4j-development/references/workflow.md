# Three business paths in DDD4J 2.0.x

Follow the smallest example that matches the requirement. Names refer to DDD4J source symbols, not required application class names. Check [adapter selection](adapters.md) before copying a signature.

<a id="configuration"></a>

## Update configuration by code

In `ddd4j-data/ddd4j-data-mybatisplus`, read `WorkorderQueryContractTest.emptyConfigRepositoryAndPagedTechnicianAppointments`. The simple table has a Long primary key and a logical delete flag. The query and model carry no persistence annotations. These are nested declarations adapted from the test. Imports and the enclosing class are omitted.

```java
@Getter
@Setter
static class Config extends AggregateRoot<Long> {
    private Long id;
    private String configCode;
    private String configValue;

    @Override
    public Long id() {
        return id;
    }
}

@Getter
@Setter
static final class ConfigQuery extends Query<Config> {
    private String configCode;
}

@Getter
@Setter
@TableName("work_config")
static class ConfigRow {
    @TableId
    private Long id;
    private String configCode;
    private String configValue;
    @TableLogic
    private Integer deleted;
}

interface ConfigMapper extends BaseMapper<ConfigRow> {
}

static final class Configurations
        extends BaseRepositoryImpl<ConfigMapper, Config, ConfigRow, ConfigQuery, Long> {
}
```

The Core imports are `io.ddd4j.core.ddd.model.AggregateRoot` and `io.ddd4j.core.cqrs.query.Query`. Use the Plus `io.ddd4j.data.mybatisplus.repository.impl.BaseRepositoryImpl`, MyBatis-Plus annotations and BaseMapper, and Lombok accessors. This small test row omits standard audit columns. For the full tenant table use the appropriate entity base and configure the tenant interceptor and audit handler.

Bind the mapper, tenant and transaction before this synchronous service fragment. The fixture uses `configs.setBaseMapper(session.getMapper(ConfigMapper.class))` and verifies lookup fails before binding. Its global registration is isolated and cleaned up. For a short-lived session follow the scoped order example below.

```java
ConfigQuery query = new ConfigQuery();
query.setConfigCode("dispatch");
Config config = query.firstOpt().orElseThrow(NoSuchElementException::new);
config.setConfigValue("changed");
Config updated = config.update();
if (Objects.isNull(updated)) {
    throw new NoSuchElementException("Configuration no longer visible");
}
```

Import `java.util.NoSuchElementException` and `java.util.Objects` for this adaptation. The fixture uses `first()` and asserts ID 3. Here the missing-row policy is explicit. Adapt that error to the existing application contract.

- The populated `configCode` field becomes a condition. `Query.first()` delegates to `one()` and the current repository's `findFirst`. It allows several matches. If uniqueness matters, use an untruncated `findExactlyOne()` plus the actual business unique constraint. Zero matches give an empty Optional and multiple matches throw `IllegalStateException`.
- `config.update()` resolves the model's repository and calls `updateById`. A missing or deleted target must not become an insert. The fixture rereads the changed value, changes tenants and sees `foreign`, then verifies `retired` is invisible.
- For ordinary aggregate CRUD use `repository.save` to insert, `getById` to read, `updateById` to update and `removeById` to remove. For batches start with `saveBatch`, `listByIds`, `updateBatchById` and `removeByIds`. Keep writes in the caller's transaction. On a synchronous AggregateCrudRepository, the model's `save()` delegates to `saveOrUpdate`. It is unsuitable for update-only requests.
- Use default property mapping for compatible beans. For renamed fields try mapping metadata. For immutable values or special transformations, use the existing `DomainObjectMapper` methods. Do not add a second mapper facade.

<a id="technicians"></a>

## Page technicians and load appointments only on demand

In the same test, `TechnicianQuery` supplies the shop filter and page. Order by ID before paging. Shop 8, page 2 and size 2 produce technician IDs 4 and 6 from a total of 4.

1. Without a request for appointments there should be no appointment read.
2. With `query.fills("appointment")`, the repository's `fill(Query<Technician> query, List<Technician> rows)` collects distinct appointment IDs from this page. It performs one mapper call for 44 and 66 and attaches results by key. Keep order and totals unchanged.
3. The sample also accepts `includeAppointments`. In a business project define how missing optional rows are represented and retain tenant and deletion filters in the child lookup.
4. In R2DBC return and compose `Mono<Void>` from `fill`. See `OrderR2dbcTest.technicianPageFillsAppointmentsOnceForVisiblePageOnly`. Never subscribe inside the hook.

<a id="payment"></a>

## Restore an order and confirm payment

The modules below share the prefix `ddd4j-samples/ddd4j-sample-order-`. Read the public business port in `domain`, the command and transaction owner in `application`, and one concrete implementation. The immutable `TradeOrder` must already have its required items when returned. Loading them on demand as a view decoration would expose an incomplete aggregate.

The Plus implementation uses this inheritance shape. The interface is in infrastructure. `TradeOrderRepository` is a technology-independent business port. The implementation adds domain reads, conversion, insert and state update.

```java
public interface MybatisPlusTradeOrderRepository extends TradeOrderRepository,
        MybatisAggregateRepository<TradeOrderMapper, TradeOrder, TradeOrderPO, TradeOrderQuery, Long> {
}
```

The concrete `MybatisPlusTradeOrderRepositoryImpl` extends `BaseRepositoryImpl<TradeOrderMapper, TradeOrder, TradeOrderPO, TradeOrderQuery, Long>` and implements that interface. Its constructor calls `super(Scope.SCOPED)`, keeps the detail mapper and tenant, then calls `setBaseMapper(mapper)`. Read the header and group all matching items before `restore`. For creation, insert the header first and use its generated key for every item in the same transaction. Failure of an item rolls back the header.

```mermaid
sequenceDiagram
    participant H as HTTP and command handler
    participant S as CatalogService
    participant T as Tenant transaction
    participant A as TradeOrder
    H->>S: confirmPayment(command)
    S->>T: execute and lockByOrderNo
    T->>A: confirmPayment(amountCent, paidAt)
    alt Invalid state or amount
        A-->>T: TradeOrderStateConflict
        T-->>S: Roll back
    else Already confirmed at the same amount
        A-->>T: Same instance
        T-->>S: No update or new event
    else Valid transition
        A-->>T: Confirmed order with event
        T->>T: updateById and collect events
        T-->>S: Return after commit
        S->>S: Publish local events
    end
```

Follow `CatalogEndpoints`, `CatalogApi`, `ConfirmTradePaymentCmd`, `CatalogCommands`, `CatalogService.confirmPayment` and its private `change`. The Javalin CQRS sample enters through `POST /orders/catalog/orders/{orderNo}/payment`. Its host wires the bus. `CatalogDatabase.inSession` scopes the synchronous repositories. `MybatisPlusTradeSession` owns the SqlSession. The aggregate checks the payable amount in cents after the merchant discount.

A publication failure after commit leaves the database changed. A retry returning the same aggregate does not republish. The optional reliable `place` path appends an integration event in the write transaction when explicitly wired. Do not promise an Outbox write on every payment. A CQRS projected read may still need an explicit projection refresh.

In `r2dbc`, `ReactiveCatalogService.confirmPayment` reuses `CatalogService.payment` and the same aggregate. `R2dbcTradeSession` binds the connection and repositories. Chain the lock, transition, update and post-commit publication. Inspect the [reactive example](adapters.md#reactive) for lookup inside the subscription.

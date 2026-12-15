# Storage selection

Start with the consuming POM, the host's transaction owner and the actual query shape. The five business adapters in DDD4J `feature/2.0.x` share a domain model. Choose one for a given operation.

| Suffix | Order example | Resource and customization |
|---|---|---|
| `jpa` | Spring MVC or Helidon | Bind the transaction's EntityManager. Map the generated key and tenant according to the table. |
| `mybatis` | Micronaut or Dropwizard | Use a native Mapper on the same SqlSession. Supply the [required SQL](mybatis.md). |
| `mybatisplus` | Guice with Javalin HTTP | Use BaseMapper, default CRUD and Lambda queries. Verify tenant interception and logical deletion. |
| `panache` | Quarkus | Bind the CDI-managed row repository and tenant inside JTA. |
| `r2dbc` | Vert.x or Spring WebFlux | Bind the same Connection and tenant per subscription. Return the publisher through commit, rollback or cancellation and cleanup. |

- Use `ddd4j-data-<suffix>` for business state. The sample's `ddd4j-sample-order-jdbc` provides shared schema and conversion support. JDBC alone does not select a business repository.
- Add `ddd4j-data-event-store-<suffix>` when authoritative event history requires append, version checks and replay. A local domain event alone does not require an event store.
- Add `ddd4j-data-mq-store-<suffix>` for transactional Outbox or Inbox. The write must share the business transaction to be atomic. Broker delivery has its own acknowledgement and retry lifecycle.
- For an older deployment, inventory actual artifacts, stored data and offsets before replacing any [retired adapter](../examples/01-jdbi-event-store.md). Confirm the selected line supports the required migration.

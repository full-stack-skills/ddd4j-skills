# EventStore

> DDD4J feature/2.0.x, 2026-12-15.

**Ports**: `EventStore` / `AsyncEventStore`, `StoredEvent`, `AggregateVersionConflictException`.

Choose the `ddd4j-data-event-store-` artifact for JPA, MyBatis, MyBatis-Plus, Panache or R2DBC. The R2DBC path uses the asynchronous contract. Check the resource owner before claiming transaction participation. See [the Jdbi migration case](../examples/01-jdbi-event-store.md). No native ESDB adapter is shipped on this line. Stream revisions and global cursor positions need an explicit migration plan.

`append` must validate the expected version; multi-event batches must be atomic; serialization uses explicit event types. Tests must cover conflicts, rollback, concurrency, ordering, and corrupted payloads.

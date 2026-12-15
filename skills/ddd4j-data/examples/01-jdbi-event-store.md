# Example 1 — Migrating a Jdbi event store request

## Prompt

> We want inventory event sourcing on DDD4J 2.0.x and PostgreSQL. Can we use the old Jdbi example?

## What the skill should do

1. Inspect the actual line and POM. The current 2.0.x sources have five [storage families](../references/storage-selection.md). Jdbi is retired. Establish whether this is a new project or a migration with existing streams and checkpoints.
2. Choose a supported adapter that can join the business transaction. For a MyBatis-Plus host use `ddd4j-data-event-store-mybatisplus`. Keep the domain independent of the session.
3. For existing streams, reconcile tenant, aggregate ID, event type, payload, versions, order and projection progress before switching. Native ESDB revisions and global cursors cannot be copied into relational row positions. Plan a verified replay or an explicit mapping. Keep the generic Relay when publishing from stored events.

## Expected output

Follow `MybatisPlusEventStoreTest.rollbackAndCommitWithTheBusinessMapper` to explain the transaction boundary.

- Open a non-autocommit SqlSession. Obtain the business `PaymentMapper` and pass that mapper to both `MybatisPlusEventStore` and `MybatisPlusProjectionPositionRepository`.
- Write the payment, append an event at expected version zero and save a position. A separate reader sees no pending event. Roll back and check all three writes disappeared.
- Repeat with two events, commit and verify version two and the saved checkpoint. A further append at expected version zero throws `AggregateVersionConflictException`. Reload and re-evaluate the business command before any retry.

This fixture uses H2. Verify PostgreSQL separately with concurrent writers, atomic batch failure, tenant isolation, ordered replay and unreadable payloads. Report which checks actually ran.

## Failure the skill must avoid

Recommending a removed artifact or opening an independent writer for the append can leave business state and event history inconsistent. A checkpoint in this fixture demonstrates resource sharing. A production projection must advance only after its view changes succeed.

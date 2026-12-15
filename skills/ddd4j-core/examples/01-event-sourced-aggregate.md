# Example 1 — Event-sourced aggregate

## Prompt

> We need an order aggregate where the full state history matters for audit. Using ddd4j 2.0.x on Java 17, show me how to build it and how to persist it.

## What the skill should do

1. Confirm the line is `2.0.x` (Java 17, Maven 3, POM 4.0) before quoting any API.
2. Read the current `AggregateRoot`, `DomainEvent`, and `Repository` source in that line.
3. Model the aggregate with Active Record **or** Event Sourcing — here Event Sourcing, because history is required.
4. Apply each transition with `apply(event)` and a matching handler. `registerEvent` alone only queues an event.
5. Use `DefaultEventSourcingRepository.add` or `update`. Preserve pending events on failed append.

## Expected output

The following methods come from the `TestOrder` fixture in `DefaultEventSourcingRepositoryMustTest`. It extends `AggregateRoot<String>` and implements `id()`. In an actual payment model use a payment event and check the payable amount before applying it.

```java
void rename(String name) {
    apply(new OrderRenamed(new TestOrderId(id), name));
}

private void onOrderRenamed(OrderRenamed event) {
    this.status = event.getName();
}
```

Plus a statement of the evidence tier: source read (which files), tests run (event replay), and the remaining gap (no real-database verification yet).

## Failure the skill must avoid

Calling `pullDomainEvents()` before the event-sourcing repository inspects `domainEvents()` loses the pending batch. See `failedInitialAppendMustKeepPendingEventsForRetry`.

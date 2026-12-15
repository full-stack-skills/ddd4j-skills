# Workflow — Implementing a Domain Aggregate

A canonical end-to-end flow for building or reviewing a ddd4j aggregate.

## Step 1 — Confirm the maintenance line

- Identify the current branch (`1.0.x`, `2.0.x`, or `3.0.x`).
- Read the active `AggregateRoot`, `Command`, `Query`, `Repository`, and `DomainEvent` source.
- Note the JDK, Maven, and POM Model for the line.

## Step 2 — Choose the persistence mode

- Active Record: snapshot persistence with explicit `save()`.
- Event sourcing delegates to the event-sourcing repository. Preserve pending events until append succeeds. Replay with `loadFromHistory`.
- Identify the authoritative state for each aggregate. A snapshot can still emit a notification.

## Step 3 — Model the aggregate

- Extend `AggregateRoot<ID>`; the identifier implements `Serializable`.
- Keep all mutations inside the aggregate body; never mutate state from outside.
- When a handler drives the transition call `apply(event)`. Calling `registerEvent` alone only adds to the pending list.
- Check construction and serialization against the selected event codec.

## Step 4 — Wire the contract

- Define a `Command` interface and a `CommandExecutor` for write paths.
- Declare filters on `Query<M>`. Use `withPO(P.class)` only in code that already owns the row type on 2.0.x.
- Match `M`, `P`, `Q` and `ID` on the adapter. `AbstractAggregateRepository` resolves generics. Check the scope and resource binding before testing reverse lookup through `RepositoryRegistry`.

## Step 5 — Test the chain

- Aggregate invariant tests (state transitions, error paths).
- Event replay tests (`loadFromHistory` produces the same state).
- Command result tests (success, business failure, infrastructure failure).
- Context cleanup tests (`ThreadContext` released on success, exception, and async completion).
- Cross-line build test for the same code on at least one other maintenance line.

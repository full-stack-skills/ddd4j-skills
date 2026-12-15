# Anti-Patterns

> Collection date: 2026-09-11.

1. **Legacy CRUD base classes masquerading as core** — Using `io.hiwepy.boot BaseEntity`. Model against the current `AggregateRoot` / `Repository` instead.
2. **Mixed persistence tracks** — Do not use both snapshot writes and replayable event history as independent sources of truth. A snapshot command publishing a notification after commit is valid. Do not drain pending events before the event-sourcing repository appends them.
3. **Domain depending on frameworks** — Domain imports Spring, MyBatis, or Javalin. Isolate via the core SPI.
4. **Context leakage** — Subject is bound but never closed. Use a scope or `finally` block.
5. **False-green default methods** — Uncovered `Repository` operations assumed to work. Test the actual adapter and handle `UnsupportedOperationException`.

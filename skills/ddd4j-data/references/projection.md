# Projection

> DDD4J feature/2.0.x, 2026-12-15.

**Core**: `ProjectionRunner`, `ProjectionPositionRepository`, `ProjectionService`, `ProjectionMetrics`.

Inspect the selected runtime and the matching JPA, MyBatis, MyBatis-Plus, Panache or R2DBC Event Store module. Javalin uses Guice wiring. A plain checkpoint save does not protect against competing writers. Require the actual transaction and conditional commit path before claiming atomic view-and-position updates. Keep reactive work on the supplied connection.

# ddd4j-development Specification

## Purpose

Guide agents from a new or existing DDD4J business request to the smallest implementation compatible with the actual project, with evidence to review the result.

## Requirements

### Requirement: Standalone project guidance

The package SHALL offer an independently usable development skill covering the eight DDD4J principles and ten review questions. It MUST distinguish explicit requests to create a DDD4J project from unrelated Java work.

#### Scenario: New project without framework checkout
- **WHEN** a developer asks for a DDD4J configuration lookup and update
- **THEN** the skill guides selection of the version, host and persistence adapter, reuse of the model, query and repository APIs, wiring, handling missing updates, and verification without sibling skills or private paths.

### Requirement: Technical boundaries

The development and specialist guides SHALL distinguish the current five persistence families from retired options and align business semantics across the supported sample hosts.

#### Scenario: Optional relationships and mandatory details
- **WHEN** a technician page requests appointments or a payment needs order details
- **THEN** the guidance distinguishes optional batch filling from restoring a complete aggregate, including tenant restrictions, transaction ownership and the failure path.

#### Scenario: Reactive persistence
- **WHEN** the selected order path uses reactive persistence
- **THEN** lookup, tenant binding, completion, rollback and cancellation stay reactive without synchronous model calls or a blocking bridge.

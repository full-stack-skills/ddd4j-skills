---
name: ddd4j-development
description: Use when starting a DDD4J project, implementing or reviewing a business use case on io.ddd4j, or changing the framework's developer experience. Covers aggregate and Query declarations, empty repositories, scoped rich APIs, relationships, transactions and host changes. 新建 DDD4J 项目、充血模型与查询、仓储继承、租户隔离、响应式持久化、业务代码审查。
license: Apache-2.0
---

# ddd4j-development

## Overview

Start with the code the business developer should have to write. A single-table repository can have an empty body. Additional code should explain a business invariant, mapping difference, query cost or resource boundary. Keep the same rules when the host changes.

## When to Use

Apply this skill when the user selects DDD4J, the project uses its framework or starters, or the task concerns DDD4J itself. A new project can qualify before it has a POM.

## When NOT to Use

Do not use this skill to introduce DDD4J into an unrelated Java project. A generic DDD discussion, a MyBatis-Plus dependency or an unused BOM entry alone is insufficient. Before changing an existing service, identify a request for DDD4J or an actual consuming module.

## Quick Start

- “用 DDD4J 新建配置管理，按 configCode 查到后修改。” Start with [the model and query](references/workflow.md#configuration) and [tenant-aware wiring](references/new-project.md).
- “技师分页，点开才需要预约。” Compare [optional batch loading](references/workflow.md#technicians) with required aggregate details.
- “把订单确认接到 Vert.x，保留租户边界。” Follow [payment](references/workflow.md#payment) and [reactive binding](references/adapters.md#reactive).
- “这个新仓储抽象值得保留吗？” Apply the [ten review questions](references/review.md), especially R09 and R10.

## Input Contract

1. Identify the target module and the task boundary. A design or review request stays read-only. For a new application, use the requested JDK, host, database access style and acceptance behavior. Do not require a pre-existing checkout or invent a starter.
2. In existing work, inspect project instructions, the consuming POM, parent and resolved dependencies, actual source or dependency signatures, and one nearby business flow. BOM entries alone do not activate an adapter. Check the source line before copying any example.
3. Find the business key, required invariants, table keys, tenant source, write owner and expected absence or conflict behavior. Resolve routine details from the project. Ask only about choices that materially change the contract.

## Core Rules

Use these eight principles from the DDD4J root guide. Before delivery read the [ten checks](references/review.md) and apply the ones relevant to the change. The examples reflect `feature/2.0.x` and do not certify other lines.

| ID | Decision |
|---|---|
| DDD4J-01 | Extend `AggregateRoot<ID>` and implement `id()` for the aggregate root. Put business decisions and state transitions there. Keep detail rows, DTOs and value objects distinct. |
| DDD4J-02 | Extend `Query<M>` for domain filters. Declare matching fields first. Choose first match, strict uniqueness, page or projection according to the caller's contract. |
| DDD4J-03 | Select the existing row base by ID generation, tenant key, audit and logical deletion. Keep ORM types out of the domain. |
| DDD4J-04 | Match the adapter's `*AggregateRepository` generics to its `BaseRepositoryImpl`. When a technology interface is needed, implement it on the concrete subclass. Keep the business port technology independent. |
| DDD4J-05 | Let the adapter and `RepositoryRegistry` provide rich model and query lookup. Bind resources before use. Keep transaction-local instances inside their callback or subscription. |
| DDD4J-06 | Start with inherited CRUD and default mapping. Add only necessary SQL, mapping or behavior. An update that misses a row must not create it. |
| DDD4J-07 | Batch optional relationships in `fill`. Restore mandatory children before returning the aggregate. Scope reads, locks, writes, rollback and cleanup to the same tenant and transaction. |
| DDD4J-08 | Reuse the model, commands, rules, error semantics and observable outcomes. Change host wiring and resource management. Preserve reactive APIs end to end on R2DBC. |

## Workflow

### Step 1 — Pick a real consumer

Find one command or query and describe what must succeed and what must be rejected. In a blank project choose one business path and verify the dependencies before adding a host. Record the choices in [project instructions](examples/01-project-instructions.md) when scaffolding is in scope.

### Step 2 — Start with the public call

Write the model decision or query first. Find the corresponding row and repository bases. For a simple operation, check whether [an inherited update](examples/02-update-review.md) meets the contract. Add custom code only for the part that cannot be inherited.

### Step 3 — Trace the resource owner

Name who binds the repository, obtains the tenant and commits. Follow a failure through rollback and cleanup. For a list, inspect [actual associated reads](examples/03-page-review.md). For payments trace [a rejected transition and a retry](examples/04-retry-review.md).

### Step 4 — Validate what changed

Use the [review questions](references/review.md) on the actual change. For a switch to reactive persistence check [cancellation and isolation](examples/05-reactive-review.md). Retain the host's existing gates and report unresolved differences.

## Quick Matrix

| Starting point | Next action |
|---|---|
| New service | Confirm the version family and one actual host/adapter combination in [adapter selection](references/adapters.md). Build the smallest vertical use case. |
| Existing CRUD | Prove whether the default repository and field mapping are sufficient before adding a mapper method, conversion layer or service wrapper. |
| Complex aggregate | Trace one successful operation and one rejected operation through persistence and commit. Distinguish domain events, durable history, projections and reliable delivery. |
| Framework change | Compare the caller before and after. Identify a concrete step removed or correctness guarantee gained. Preserve existing acceptance gates. |

## Output Format

| Field | Content |
|---|---|
| Choice | Target line, module, adapter, host, evidence for the selected types and resource owner. |
| Business path | Changed or proposed call sites, inherited behavior, necessary custom code and failure path. |
| Evidence | Relevant R01–R10 findings with source or test names. Distinguish executed, skipped and unverified behavior. |

## Scope and Boundaries

### ✅ Strong At

- Carrying a DDD4J feature from its aggregate and query to a small, correctly scoped adapter.
- Reviewing real consumers for duplicate CRUD, tenant leaks, missing rollback or unnecessary abstractions.

### ⚠️ Needs Input

- Confirm the ID strategy and transaction model before choosing an incompatible entity base. When dependencies are unavailable, label the signature unverified and continue with independent design decisions.

### ❌ Out of Scope

- Imposing DDD4J on unrelated Java services, changing foundational modules to fit an example, installing packages, or publishing without authorization.

## Gotchas

1. A mapped class does not establish a live repository. Check registration time and scope before changing generic resolution.
2. Treating `one()` as a uniqueness check or replacing a failed update with a save changes behavior.
3. Requiring a separate mapper facade or a second registry for each business feature duplicates existing work.
4. Moving a blocking call to another thread does not implement R2DBC. Keep errors, cancellation and connection cleanup on the returned publisher.

## Validation

In a fresh session, start from the project instructions and the selected use case. A developer should be able to locate the real dependency, find the binding and tell who owns rollback. Use a successful request and a failure to validate the selected path. For a read-only review, trace these to existing assertions and state what remains untested. A project with only generic ORM dependencies and no DDD4J request should follow its own conventions.

## Deep Reference

- [Adapters, bindings and actual sample hosts](references/adapters.md)
- [New service dependencies, tenant interceptor and scoped update](references/new-project.md)
- [Configuration, technician paging and payment workflows](references/workflow.md)
- [Review and evidence by scenario](references/review.md)

## Privacy and Security

Use synthetic examples. Do not log credentials, sensitive tenant data or full message payloads. This skill does not transmit data or grant deployment permission.

## Audience and Customization

For a project scaffold, record the selected version, host, adapter, transaction and test entry points in its project instructions when documentation is in scope. Use project-relative paths. For a review, report only relevant findings and missing evidence. For an implementation, finish the authorized changes and applicable checks.

## FAQ

1. **Is the DDD4J source checkout required?** No. Use resolved sources or class signatures and local consumers. File names in the references identify the reference implementation when available.
2. **Must every service test five adapters and seven hosts?** A service tests the combinations it uses. Framework changes must account for all affected consumers.
3. **What if an example differs from this project?** Preserve the target version's actual API and the agreed business contract. Explain any material gap before changing either.

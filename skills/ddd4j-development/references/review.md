# Review DDD4J changes using observable behavior

Use these checks before handing off work. Apply all relevant questions to the actual diff. Explain exceptions and any unverified risk. A read-only review does not authorize edits or test execution.

| ID | Question | Evidence to request or inspect |
|---|---|---|
| R01 | Can a simple repository remain empty? | Show where inherited insert, read, update and delete are used. Separate mapper SQL required by the adapter from duplicate methods in a subclass. |
| R02 | Do declared Query fields actually filter? | Trace one populated field to the executed query. Check no match, multiple matches, count, sort and stable pagination. |
| R03 | Does the aggregate express the decision? | Reject a wrong payment amount and retry an already confirmed payment. The host must not independently implement these decisions. |
| R04 | Do entity and repository bases fit? | Compare table key and audit columns to the actual supertype, mapper and generic order. Verify generated IDs, creation metadata and logical deletion. |
| R05 | Are mapping, discovery and registration reused? | Check the model and concrete Query reach the right instance, scope restoration on error, and isolation between subscriptions. Reject duplicate generic reflection and manual global registration of short-lived resources. |
| R06 | Are associations loaded only as needed and in batches? | Measure zero optional reads for a plain page, one batched read for the requested page, and a complete order before evaluating an invariant. |
| R07 | Are failure, transaction and tenant semantics preserved? | Try a second tenant and a deleted key, interrupt a child insert, force post-commit publication failure and cancel a reactive write. Inspect the resulting data and cleanup. |
| R08 | Can the host or persistence choice change without rewriting rules? | Trace the same command on affected paths. Compare state, errors and events. Check resource acquisition, commit and teardown separately. |
| R09 | What does each new abstraction save downstream? | Show one caller before and after. If the only difference is another interface, forwarding method, registration or configuration, reuse the existing path. |
| R10 | Can a new developer follow the example independently? | Start with only the selected version and technology. Find dependencies, declarations, resource binding, a negative case and a repeatable verification step without hidden setup. |

## Reference evidence on feature/2.0.x

- Start at `AGENTS.md` sections `design-principles` and `design-review` in a DDD4J checkout. Follow `ddd4j-samples/AGENTS.md` into one module's own guide. Use the current consumer's package conventions and build when working elsewhere.
- For a simple update and optional relations, inspect `WorkorderQueryContractTest.emptyConfigRepositoryAndPagedTechnicianAppointments` under `ddd4j-data-mybatisplus`. Check both `Query` and `AggregateRoot` lookup against `AbstractAggregateRepository.registerToRegistry` and `RepositoryRegistry.withRepository`.
- For transaction behavior, inspect `CatalogTradeTest.paymentRetryAfterPostCommitPublicationFailureDoesNotPublishTwice` in `ddd4j-sample-order-start` and `R2dbcCatalogTest.cancellationRollsBackParentAndSkuAndKeepsQueryScope` in `ddd4j-sample-order-r2dbc`.
- For layering, check which Clean or COLA rules the consumer actually executes. `CatalogArchitectureTest` imports the sample's compiled classes and checks selected COLA rules. An architecture pass alone cannot prove rollback or query behavior.

For framework changes use the target line's wrapper and applicable gates. For this 2.0.x checkout, `python3 scripts/verify-sample-persistence.py` checks the sample dependency and SPI choices. The `--reports` mode also needs current compiled classes and the named Surefire suites for all required samples. It rejects missing, skipped and failing cases. A focused build alone does not establish that gate. An application outside this repository uses its own build and tests for the chosen stack.

Report an unexpected result with the call site, observed consequence and smallest correction. State exactly which checks ran and what remains unverified. Source inspection, running tests, remote CI and deployment are separate evidence.

# Example 1 — Registering core ports in a Guice runtime

## Prompt

> Our DDD4J 2.0.x service uses Guice. How do commands, the current subject and rich queries reach the correct implementations?

## What the skill should do

1. Trace the actual entry point. For a Guice injector, `GuiceDddModule.basic()` installs `GuiceCoreModule`, provides the event bus and installs `GuiceCommandModule`. The core module binds `DomainEventPublisher`, `SubjectProvider` and `I18nProvider` and initializes `Ddd4jGuiceRuntime`. Check how the command module discovers the application's executor bindings.
2. Distinguish that injector path from the order sample. `JavalinCqrsApplication.startCatalog` supplies `GuiceDomainEventPublisher` and constructs a command bus with `CatalogCqrs.executor(api)`. This entry point explicitly assembles the executor. A dependency alone cannot prove discovery.
3. Identify the actual resource owner. `CatalogDatabase.open` selects a single synchronous adapter. `MybatisPlusTradeSession` obtains the goods and order mappers from one non-autocommit SqlSession. `CatalogDatabase.inSession` nests their `withRepository` callbacks for the business work.
4. Keep authentication and request cleanup with the host. Establish the trusted tenant before the transaction, restore the previous context on success or exception, and close owned resources on shutdown.

## Expected output

Show the path from a command to its executor and the transaction-scoped repository. Show the result after commit and the rollback path on failure. Check subject isolation, duplicate executor handling, nested scope restoration and shutdown against the actual host. Identify executed checks separately from source inspection.

## Failure the skill must avoid

Binding a transaction-local repository as a global singleton can leak a tenant or a closed session into another request. A generic Guice binding alone does not establish `RepositoryRegistry` reverse lookup by model and concrete query type.

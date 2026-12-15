# First tenant-scoped update in a new service

This example adapts the configuration test to a regular tenant table. It assumes JDK 17, DDD4J 2.0.x, MyBatis-Plus and an application-managed SqlSession. Use it only when the host owns these resources. A Spring-managed transaction already owns its connection and commit. Reuse its mapper proxies and transaction boundary instead of opening another session.

## Start from the project template when it matches

For an authorized new JDK 17 and MyBatis-Plus project, check whether the DDD4J `feature/2.0.x` checkout contains `scripts/create-project.py` and `templates/project`. Confirm the dependencies below are resolvable. From that checkout, use the requested coordinates and a new output directory. For example, to build a configuration module, run the following commands.

```sh
python3 scripts/create-project.py ../config-demo --group-id org.example --artifact-id config-demo
cd ../config-demo
python3 scripts/verify.py
```

The generated module has its own Wrapper, AGENTS.md, review template and CI. Read its `ConfigSession.execute`, `ConfigService.changeValue` and `ConfigContractTest` together. Keep the eight principles and R01–R10 tied to local paths when replacing the example. Verify the named tests and review the actual caller and onboarding steps for R09 and R10. The H2 tests exercise a synchronous module. Verify the target host and database separately.

If the checkout is unavailable, the project already exists or the requested adapter differs, use the matching dependencies and binding below or the [adapter guide](adapters.md). Preserve existing project files. Record the same standards, local evidence and CI entry point when creating a new project.

## Resolve dependencies before generating code

The source POM on `feature/2.0.x` declares `2.0.x.20260630-SNAPSHOT`. That value identifies the checkout. Confirm the consumption version exists in the project's authorized repository. The local reactor's `revision` is not automatically available to external applications.

In a project with no existing DDD4J version management, import `io.ddd4j:ddd4j-bom` in the parent with a verified version through `type=pom`, `scope=import`. If the platform already manages it, keep that owner. Check the effective dependencies. This excerpt shows module dependencies under that BOM.

```xml
<dependencies>
    <dependency>
        <groupId>io.ddd4j</groupId>
        <artifactId>ddd4j-core</artifactId>
    </dependency>
    <dependency>
        <groupId>io.ddd4j</groupId>
        <artifactId>ddd4j-data-mybatisplus</artifactId>
    </dependency>
</dependencies>
```

In a split application only the infrastructure module needs the Plus adapter. Provide the host's DataSource, JDBC driver and Lombok annotation processing as appropriate. Test dependencies in the framework do not provide a driver for the application. No dependency on a sample module is required.

## Reuse the model and replace only the row and binding

Keep `Config`, `ConfigQuery` and `ConfigMapper` from the [configuration example](workflow.md#configuration). Use the declarations below **in place of** the fixture's `ConfigRow` and global `Configurations`. This example requires a table with an auto-increment ID, tenant, code, value, the five audit columns and an appropriate uniqueness constraint. Verify the actual table first. The fixture's minimal schema is different.

```java
@Getter
@Setter
@TableName("work_config")
static class ConfigRow extends TenantAwareEntity {
    @TableId(type = IdType.AUTO)
    private Long id;
    private String configCode;
    private String configValue;
}

static final class Configurations
        extends BaseRepositoryImpl<ConfigMapper, Config, ConfigRow, ConfigQuery, Long> {
    Configurations(ConfigMapper mapper) {
        super(Scope.SCOPED);
        setBaseMapper(mapper);
    }
}
```

The constructor is the only custom repository code for this short-lived mapper. A managed transaction-aware mapper can use the empty subclass from the fixture with the appropriate host binding. Read the ORM mappings under `io.ddd4j.data.mybatisplus.entity`. Do not redeclare `tenantId` or `deleted`. The sample audit handler supplies timestamps. Bind actor IDs according to the actual authenticated-user policy.

## Assemble once and execute once per request

These fragments follow `MybatisPlusTradeSession.transactions` and `WorkorderQueryContractTest.configuration`. Register the interceptor and handler only once. Here every accessed table is tenant scoped. Supply the trusted tenant and a validated, nonblank code before invoking the method. A blank query must never become a broad update.

```java
static SqlSessionFactory configure(DataSource source) {
    MybatisConfiguration config = new MybatisConfiguration();
    config.setEnvironment(new Environment("work", new JdbcTransactionFactory(), source));
    config.setMapUnderscoreToCamelCase(true);
    config.addInterceptor(new Ddd4jMybatisConfigurer().tenant("tenant_id", table -> false).build());
    GlobalConfigUtils.getGlobalConfig(config).setMetaObjectHandler(new AuditMetaObjectHandler());
    config.addMapper(ConfigMapper.class);
    return new MybatisSqlSessionFactoryBuilder().build(config);
}

static Config changeValue(SqlSessionFactory factory, String tenant, String code, String value) {
    try (Ddd4jTenantContext.Scope ignored = new Ddd4jTenantContext().open(tenant);
         SqlSession session = factory.openSession(false)) {
        Configurations configs = new Configurations(session.getMapper(ConfigMapper.class));
        Config updated = configs.withRepository(() -> {
            ConfigQuery query = new ConfigQuery();
            query.setConfigCode(code);
            Config current = query.findExactlyOne().orElseThrow(NoSuchElementException::new);
            current.setConfigValue(value);
            Config saved = current.update();
            if (Objects.isNull(saved)) {
                throw new NoSuchElementException("Configuration no longer visible");
            }
            return saved;
        });
        session.commit();
        return updated;
    }
}
```

The DDD4J imports under `io.ddd4j.data.mybatisplus` are `entity.TenantAwareEntity`, `repository.impl.BaseRepositoryImpl`, `context.Ddd4jTenantContext`, `config.Ddd4jMybatisConfigurer` and `plugins.handler.AuditMetaObjectHandler`. Use MyBatis-Plus core and annotation types, MyBatis `Environment`, `JdbcTransactionFactory` and session types, `javax.sql.DataSource`, `java.util.Objects` and `java.util.NoSuchElementException`.

The Core signature is `public Optional<M> findExactlyOne()` on `Query<M>`. This unpaged `ConfigQuery` returns `Optional<Config>`. Multiple rows fail with `IllegalStateException`. A missing target never becomes an insert. With a non-autocommit session, an exception before commit leaves the write uncommitted and closing the session rolls it back. The repository callback restores prior lookup bindings and closing the tenant scope restores the outer tenant.

Verify by reading back in a new transaction, switching tenants with the same code, trying a deleted target, and injecting failure after update before commit. Check the stored result and the next request's context. This path promises tenant and existence checks. For lost-update protection verify an actual version predicate or use the business lock required by the application.

## Reproduce the failure cases

For a small isolated check, seed tenant A and tenant B with code `dispatch` and different values. Give tenant A a second, logically deleted code `retired`. Use a uniqueness constraint on the tenant and code. Start from an outer tenant scope and close it after the checks.

| Operation | What to observe |
|---|---|
| Change A's `dispatch` | A fresh read sees the new value only for A. B retains its original value. |
| Try A's `retired`, then a missing code | Both calls signal absence. Row count and stored values stay unchanged. |
| Force a failure between update and commit | Read the intermediate value inside the transaction. After the exception, a separate connection still sees the previously committed value. |
| Leave each scope | The previous tenant is restored. Closing the outermost scope leaves no tenant for the next request. |

An in-memory database can exercise this wiring. Use the project's target database for locking, isolation and dialect guarantees.

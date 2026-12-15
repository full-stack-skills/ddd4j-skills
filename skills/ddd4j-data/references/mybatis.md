# MyBatis and MyBatis-Plus

Both adapters use `MybatisAggregateRepository<MP,M,P,Q,ID>` and `repository.impl.BaseRepositoryImpl<MP,M,P,Q,ID>` under their own package roots on `feature/2.0.x`. Here MP is the main Mapper type, followed by the model, row, query and ID. Use the same types on both declarations.

## Native MyBatis

Under `io.ddd4j.data.mybatis.repository`, `MybatisCrudMapper<P>` extends `EnhanceMapper<P>` and declares `deleteById(Serializable id)`. The order sample's `TradeOrderMapper` supplies SQL for its operations, including generated ID handling and an update marking the row deleted. Check tenant and active-row predicates on reads, updates, deletion and locks. Use existing XML or annotated statements as appropriate.

## MyBatis-Plus

Under `io.ddd4j.data.mybatisplus.repository`, use a Mapper extending `BaseMapper<P>`. Prefer inherited CRUD, declared query fields and Lambda conditions. Use XML for complex SQL. Verify tenant interception, ID mapping, audit filling and logical deletion on the actual session factory. Check custom SQL independently. Do not add JdbcTemplate to this path.

## Both paths

Start with the inherited mapping and CRUD. Bind the appropriate mapper before rich calls. Use the same session for parent and required children, scope transaction-bound repositories to the callback, and test rollback. Verify that an update missing the row changes zero records. An empty repository subclass does not supply missing Mapper SQL or host bindings.

# Leave useful instructions for the next session

> 用 DDD4J 做一个按配置编码查询、修改配置的小服务。下一位开发者不要依赖我的聊天记录。

For a new project, record decisions that a later session cannot infer from a model alone. Adapt the following paragraph to the actual files and commands when project documentation is authorized. Keep unrelated project instructions. Avoid absolute paths, personal skill directories and any assumption that the framework source is checked out.

## Example project note

> This service uses DDD4J 2.0.x, JDK 17 and MyBatis-Plus. Resolve the exact version from the parent POM. Start with `ConfigQuery.configCode` and `Config.update()`. The host owns a non-autocommit SqlSession and the authenticated tenant. `Configurations` attaches the session mapper for the callback. Preserve the inherited CRUD methods. A missing, deleted or other-tenant target must leave the database unchanged. A duplicate match is an error. Verify by reading back in a separate transaction. Follow the DDD4J development guide for any change to registration, transactions or mapping.

In a real project link the actual POM, query, binding and focused test, and name the verified build command. Omit any component the project does not have. For Spring-managed transactions, name the actual transactional service and mapper proxy. See [the scoped setup](../references/new-project.md) for the application-managed variant.

**Fresh-session check.** Given only this note and the consuming project, trace one business key to the guarded update and its rollback boundary. A generic request to add a MyBatis-Plus service with no DDD4J choice should not create this structure.

# Persistence for the construction contract workspace

**Proposed · Project Owner decision required before S00**

## Context

The repository instructions list Spring Data JPA and Hibernate. The architecture and S00 were drafted for Spring JDBC. The repository has no application source or persistence dependency manifest, so aligning the documents now avoids foundation rework. [Repository stack](../../../AGENTS.md#3-approved-technical-stack) · [Architecture](../architecture.md#technology-and-deployment)

## Recommendation

Use Spring JDBC with `JdbcClient` as the application persistence stack. Keep PostgreSQL and Flyway. Use one runtime `DataSource` and one `JdbcTransactionManager`. Keep prepared, named-parameter SQL and result mapping in module repositories. The schema and database privileges remain Flyway-managed. [Spring JDBC core](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html) · [Spring JDBC transaction manager](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/support/JdbcTransactionManager.html)

The highest-risk paths already depend on precise SQL behavior. Register and report queries apply project scope before counts and aggregates. Approval and closure commands take row locks in a specified order. Command receipts use `INSERT ... ON CONFLICT DO NOTHING`, and conditional writes check affected-row counts. Evidence reads retrieve binary content on the authorized download path. `JdbcClient` lets reviewers inspect the SQL that enforces these rules next to the code that checks the result. The repository tests still need to prove the predicates, lock order and rollback behavior. [Transaction design](../architecture.md#consistency-and-command-processing) · [PostgreSQL row locking](https://www.postgresql.org/docs/18/explicit-locking.html) · [PostgreSQL conflict handling](https://www.postgresql.org/docs/18/sql-insert.html)

## Alternatives and costs

| Option | Fit for this project |
|---|---|
| Spring JDBC | Repositories own SQL and row mapping. Routine CRUD takes more explicit code. The safety-critical paths and read projections use the same persistence style. |
| Spring Data JPA with Hibernate | Entity mappings and repositories reduce routine CRUD code. JPA supports locking and projections. The current design would still benefit from explicit PostgreSQL SQL for receipt reservations and several complex reads, with extra care around entity flushing and SQL execution order. Retain this option if JPA is a project or team standard the owner intends to enforce. [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) |
| Separate JPA and Spring JDBC repository stacks | Supports entity-oriented CRUD and SQL-oriented workflows. Mixing the two across one business transaction adds persistence-context synchronization and flush-order decisions. The MVP has no demonstrated need for both. |

## S00 decision and handoff

1. Record the Project Owner's selection and approval date in this ADR before S00 begins. If JDBC is selected, change the persistence row in `AGENTS.md` to `Spring JDBC (JdbcClient)` and finalize the architecture and S00 wording to match. If JPA is selected, align the architecture and S00 with JPA and specify the native queries and flush semantics needed to preserve the transaction design.
2. For the JDBC option, S00 uses `spring-boot-starter-jdbc` and `org.postgresql:postgresql` with the existing Flyway migration service and separate migration credentials. Keep Spring Data JPA, Hibernate ORM and Spring Data JDBC repository starters out of the runtime dependencies. [Spring Boot SQL database support](https://docs.spring.io/spring-boot/4.1/reference/data/sql.html)
3. Verify the selected dependency graph in S00. Run a PostgreSQL integration check with the application role that proves writes roll back through the selected transaction manager and that the runtime role cannot run DDL. Verify scoped reads, concurrency and idempotency in the slices that introduce them. [S00](../../design/implementation-slices.md#s00-boot-and-docker-runtime)

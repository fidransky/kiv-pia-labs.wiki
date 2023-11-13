**TOTD:**

- learn about Java database access basics
- implement repositories using plain JDBC and Spring's `JdbcTemplate`
- introduce database migration engine to the project

## Terms and theory

There are generally two ways of accessing data in a relational database from any app:

1. plain database access
2. object-relational mapping (ORM)

### Plain database access

Plain database access in Java is usually covered by JDBC (Java DataBase Connectivity) which is an ancient Java standard for accessing relational databases.

With JDBC, you can run queries using standard SQL and retrieve data as collections of objects. There is some basic support for data conversions between DB columns and their corresponding Java types.

It is good to know about JDBC because ORM frameworks usually use it as their base layer.

### Object-Relational Mapping (ORM)

ORM is in the Java world represented by the Java Persistence API (JPA) standard, and provides developers with a way of persisting entire Java objects and/or collections. It provides powerful tools for manipulating and querying the stored data.

As many other Java standards, JPA is just an API specification. There are a few implementations of which the most widely known open source implementation is probably Hibernate. Except for JDBC drivers for specific databases, Hibernate introduces dialects which are used as a bridge between the varying SQL implementations and the unified [Java Persistence Query Language (JPQL)](https://docs.oracle.com/javaee/6/tutorial/doc/bnbrg.html).

### Database driver

To access a database engine using JDBC, you need an appropriate driver. Most of the currently available databases provide such drivers and there are even some pretty obscure "databases" accessible this way like MS Excel, DBF and many other.

### Transactional services

Before starting to play with DB access, we need to make our services run their read/write queries in transactions. This is especially important for operations altering data in multiple DB tables - when one query fails, all queries fail.

Spring behaves so that when there's an exception thrown from a service method, it automatically rollbacks the DB transaction (configurable). Spring does so with the help of bean proxies as we've seen [in a previous lab](https://github.com/fidransky/kiv-pia-labs/wiki/IoC,-DI,-Spring#proxy-objects).

### Database migrations

Typically, as application evolves, database schema (i.e. database tables, their structure and relations) evolves with it. To make schema changes easier to manage, we usually introduce a database migration engine to our apps.

Generally, database migration engines store all applied migration scripts _somewhere_ (e.g. in a database table). When the migration engine is started, it first looks into its store to decide which migration scripts to run, executes and saves them back to its store for future reference. The engine can be started either at the start of the app or before that.

In Java, two migrations engines are commonly used:

- [Liquibase](https://www.liquibase.org/)
- [**Flyway**](https://flywaydb.org/)

## Practice

The chat rooms app only stores its data in memory. Today, we're going to swap all repository implementations so that relational database (here, MySQL) is used instead.

### 1. Run MySQL in Docker

Use [the official Docker image for MySQL](https://hub.docker.com/_/mysql) to run MySQL in Docker:

```sh
docker run -it --rm --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=bikesharing -e MYSQL_USER=admin -e MYSQL_PASSWORD=admin mysql:8
```

Connect to the container's terminal, open MySQL client and see the DB contents:

```sh
mysql --user=admin --password=admin --database=bikesharing
```

### 2. Make services `@Transactional`

As a rule of thumb:

1. whole service class should be annotated with `@Transactional(readOnly = true)`
2. _read_ methods inherit the annotation from the class
3. _write_ methods should be annotated with `@Transactional` - i.e. shorthand for `@Transactional(readOnly = false)`

Update `DefaultBikeService` to run methods in transactions.

### 3. Prepare database access

#### 3.1 Create JDBC submodule

Create _bikesharing-repository-jdbctemplate_ submodule.

Make it depend on _bikesharing-core_ so that it gains access to repository interfaces.

Add `org.springframework.boot:spring-boot-starter-jdbc` dependency for JDBC access.

#### 3.2 Configure JDBC connection properties

Create `application.properties` file in _bikesharing-rest-api_ submodule's `src/main/resources/` and configure following JDBC connection properties there:

* `spring.datasource.url`
* `spring.datasource.username`
* `spring.datasource.password`

#### 3.3 Populate the database

Explore `init.sql` file and download it to _bikesharing-core_ submodule's `src/main/resources/`.

Load the file as a classpath `Resource` in `JdbcConfiguration`:

```java
@Value("classpath:init.sql")
private Resource initializerScript;
```

Define `org.springframework.jdbc.datasource.init.DataSourceInitializer` bean in `JdbcConfiguration`:

```java
var databaseInitializer = new ResourceDatabasePopulator(initializerScript);
databaseInitializer.setContinueOnError(true);

var initializer = new DataSourceInitializer();
initializer.setDataSource(dataSource);
initializer.setDatabasePopulator(databaseInitializer);
return initializer;
```

Run the app, then open MySQL client and see the DB contents again.

### 4. Implement repositories using JDBC

#### 4.1 Plain JDBC

Create a new `StandRepository` implementation in JDBC module, using plain JDBC's `DataSource` and `PreparedStatement` for DB access. Don't forget to annotate it as `@Repository`.

Implement Spring's `org.springframework.jdbc.core.RowMapper` to map DB rows into Java objects.

#### 4.2 Spring `JdbcTemplate`

Create another `StandRepository` implementation in JDBC module, using Spring's `JdbcTemplate` as a lightweight abstraction layer on top of plain JDBC. Re-use the original mapper.

Create a new implementation of `StandRepository` interface using `JdbcTemplate` yourself.

### 5. Use JDBC submodule

Add _bikesharing-repository-jdbctemplate_ as a dependency of _bikesharing-rest-api_ submodule.

Add `com.mysql:mysql-connector-j:8.0.31` dependency for [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/).

When you run the app now, Spring will complain that there are two implementations of repositories available - the original in-memory ones and JDBC ones. Make JDBC `@Repository` implementations `@Primary` and run the app again.

### 6. Add database migration engine

#### 6.1 Add dependencies

Add `org.flywaydb:flyway-core` and `org.flywaydb:flyway-mysql` dependencies to _bikesharing-core_ submodule.

#### 6.2 Configure Flyway

Create a new `@Configuration` class called `FlywayConfiguration` in the _bikesharing-core_ submodule.

Use externalized JDBC connection properties from `application.properties` file to define `org.flywaydb.core.Flyway` bean:

```java
return Flyway.configure()
		.dataSource(dataSourceUrl, dataSourceUsername, dataSourcePassword)
		.load();
```

Set the bean to run Flyway's `migrate` method on initialization using `@Bean` annotation's `initMethod` property.

#### 6.3 Make database initializers depend on Flyway bean

Use `@DependsOn` annotation to make database initializer beans in `JdbcConfig` and `R2dbcConfig` run only after Flyway migration is finished.

Run the application to verify that everything is set up correctly. The app starts up as usual but in the database, a new table `flyway_schema_history` is created. Since we haven't created any database migration scripts yet, the table is empty.

### 7. Move DDL SQL scripts from database init script to migration script

Create a new database migration script called `V1__Base.sql` in _bikesharing-core_ submodule's `src/main/resources/db/migration/` folder.

Move `CREATE TABLE` statements from `init.sql` script to the newly create migration script.

Build and run the app again. Now, the `flyway_schema_history` table contains one row corresponding with the migration script.

## Sources

- https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth
- https://www.baeldung.com/spring-jdbc-jdbctemplate
- https://technology.amis.nl/software-development/performance-and-tuning/spring-blocking-vs-non-blocking-r2dbc-vs-jdbc-and-webflux-vs-web-mvc/
- https://hantsy.github.io/spring-r2dbc-sample/database-client.html
- https://medium.com/swlh/working-with-relational-database-using-r2dbc-databaseclient-d61a60ebc67f
- https://flywaydb.org/documentation/usage/api/

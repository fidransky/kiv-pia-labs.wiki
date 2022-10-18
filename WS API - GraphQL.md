**TOTD:**

- learn about REST API and GraphQL API differences and use cases
- create API specs as GraphQL Schema
- implement GraphQL API using API-first approach

## Terms and theory

As we've touched on in the last lab, WS API is not just REST. One of the most acclaimed WS API frameworks in the recent years is called GraphQL.

### GraphQL

Similar to REST, GraphQL is not a piece of code but rather a query language for your API, and a server-side runtime for executing queries using a type system you define for your data. GraphQL isn't tied to any specific database or storage engine and is instead backed by your existing code and data.

A GraphQL service is created by defining types and fields on those types, then providing functions for each field on each type.

> With GraphQL, you model your business domain as a graph

While REST API model is built on top of HTTP methods, headers etc., GraphQL takes a different approach and doesn't use HTTP basics at all:

- Instead of having multiple URIs designed around resources, GraphQL uses a single endpoint (usually `/graphql`) for everything.
- Instead of taking advantage of HTTP verbs for different purposes, GraphQL uses `POST` for everything, making (not only) caching difficult.
- Instead of making use of HTTP status codes to report request results, GraphQL responds with `200 OK` at all times, adding eventual error description to response body - therefore, you always have to read and parse the response body.

Even though GraphQL makes some things unnecesarilly more difficult, it comes in handy in certain situations:

![diagram showing three centered circles representing usages in which GraphQL is the best fit](sweetspot_graphql.jpg "GraphQL sweet spot contexts")

In GraphQL, there are always three operations:

1. Query - The most frequently used operation, serves all **read** requests. It corresponds `GET` HTTP method in REST.
2. Mutation - Operation type backing **create**, **update** and **delete** requests. Resembles `POST`, `PUT` `PATCH` and `DELETE` methods used in REST.
3. Subscription - Allows subscribing to a stream of events. As new data arrives, a GraphQL query is applied over that data and the results are passed on. Can be implemented using any streaming protocol: SSE, WebSocket, RSocket etc.

#### Tools

As with REST, there's [many tools](https://graphql.org/code/) to make GraphQL API development easier:

- [GraphQL Java Generator](https://graphql-maven-plugin-project.graphql-java-generator.com/graphql-maven-plugin/project-info.html) - Code generator that allows to quickly develop GraphQL clients and GraphQL servers in Java, based on a GraphQL schema.
- [GraphiQL](https://github.com/graphql/graphiql) - A graphical interactive in-browser GraphQL IDE.
- [SpectaQL](https://github.com/anvilco/spectaql) - A Node.js library that generates static documentation for a GraphQL schema

## Practice

In today's lab, we're going to design and implement the same WS API we did in the previous lab focused on REST APIs - this time as GraphQL API.

Once again, the API needs to support following features of our simple chat rooms web app:

- chat rooms management - create, search, view details, join
- user registration and login (lab 9)
- real-time message sending and receiving (lab 8)
- permanent storage in relational database (lab 10 and 11)

### 1. Inspect and extend GraphQL schema

Open [`src/main/resources/graphql/api.graphqls` file](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/resources/graphql/api.graphqls) from _pia-labs-web_ submodule in a text editor of your choice and read its contents carefully.  
Note that there are no separate queries for getting lists of chat room messages or users. This is the graph in action - in GraphQL, we query such child resources as a part of their parent. In our case, we query chat room messages together with the chat room.

Download and add the `api.graphqls` file to your project's `src/main/resources/graphql/` folder.

Add specs for a GraphQL query returning random numbers using schema-first approach i.e. add a new query to the `api.graphqls` file.

### 2. Configure GraphQL Java Generator Maven plugin

As usual, Spring provides first-class support for building GraphQL APIs. We're going to use [Spring for GraphQL project](https://spring.io/projects/spring-graphql) here, backed by [GraphQL Java library](https://www.graphql-java.com/).

GraphQL Java Generator project provides a Maven plugin generating code based on GraphQL Java library. The plugin may be used to generate full server or client code but we're only going to use it to generate POJOs.

Add Spring for GraphQL to the `dependencies` section of your `pom.xml` file in the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>org.springframework.graphql</groupId>
	<artifactId>spring-graphql</artifactId>
	<version>1.0.2</version>
</dependency>
```

Next, add GraphQL Java common runtime dependency - a shared library used in generated code for both server and client. Add `dependency` to the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>com.graphql-java-generator</groupId>
	<artifactId>graphql-java-common-runtime</artifactId>
	<version>1.18.7</version>
</dependency>
```

Finally, configure the Maven plugin to the `build > plugins` section:

```xml
<plugin>
	<groupId>com.graphql-java-generator</groupId>
	<artifactId>graphql-maven-plugin</artifactId>
	<version>1.18.7</version>
	<configuration>
		<mode>server</mode>
		<packageName>cz.zcu.kiv.pia.labs.chat.graphql</packageName>
		<schemaFileFolder>${project.basedir}/src/main/resources/graphql</schemaFileFolder>
		<!-- The parameters below change the 1.x default behavior. They are set to respect the behavior of the future 2.x versions -->
		<copyRuntimeSources>false</copyRuntimeSources>
		<generateBatchLoaderEnvironment>true</generateBatchLoaderEnvironment>
		<separateUtilityClasses>true</separateUtilityClasses>
		<skipGenerationIfSchemaHasNotChanged>true</skipGenerationIfSchemaHasNotChanged>
	</configuration>
	<executions>
		<execution>
			<phase>generate-sources</phase>
			<goals>
				<goal>generatePojo</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

### 3. Configure custom scalars

By default, GraphQL Java doesn't understand our custom `DateTime` scalar. Add `graphql-java-extended-scalars` dependency to the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>com.graphql-java</groupId>
	<artifactId>graphql-java-extended-scalars</artifactId>
	<version>18.1</version>
</dependency>
```

Next, configure the Maven plugin to use the dependency. Add `customScalars` to the plugin's `configuration` section:

```xml
<customScalars>
	<customScalar>
		<graphQLTypeName>DateTime</graphQLTypeName>
		<javaType>java.time.OffsetDateTime</javaType>
		<graphQLScalarTypeStaticField>graphql.scalars.ExtendedScalars.DateTime</graphQLScalarTypeStaticField>
	</customScalar>
</customScalars>
```

Now, our custom `DateTime` scalar is mapped to Java `java.time.OffsetDateTime` objects.

### 4. Configure Spring for GraphQL

Create a new `GraphQLConfig` class annotated with `@Configuration` in `cz.zcu.kiv.pia.labs` package of the _pia-labs-web_ submodule:

```java
package cz.zcu.kiv.pia.labs;

import org.springframework.context.annotation.Configuration;

@Configuration
public class GraphQLConfig {
}
```

Define some beans using classes provided by Spring. Copy the configuration class' contents [from GitHub](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/java/cz/zcu/kiv/pia/labs/GraphQLConfig.java) (implemented using Spring WebFlux, ask for help if you're using Spring MVC).

### 5. Generate POJOs

With the plugin configured, let's run it to generate some POJOs (*plain old Java objects*). The plugin is configured to execute in `generate-sources` phase of Maven lifecycle. Run `mvn compile` in _pia-labs_ module to execute it.

Then, open `target/generated-sources/graphql-maven-plugin/` folder in _pia-labs-web_ submodule to see what it generated.

### 6. Implement the operations

We used the plugin to only generate POJOs, leaving the implementation of GraphQL operations to us completely.

To start with the implementation, create a new `GraphQLController` class annotated with `@Controller` in `cz.zcu.kiv.pia.labs.chat.controller` package of the _pia-labs-web_ submodule:

```java
package cz.zcu.kiv.pia.labs.chat.controller;

import org.springframework.stereotype.Controller;

@Controller
public class GraphQLController {
}
```

With Spring for GraphQL, GraphQL operations are implemented as controller methods annotated with one of `SchemaMapping` meta-annotations:

- `@QueryMapping` for GraphQL queries
- `@MutationMapping` for mutations
- `@SubscriptionMapping` for subscriptions

Operation names need to match their respective name in the schema (but they can be also set using the `name` property on the annotation). Operation attributes are mapped to method parameters annotated with `@Argument`. Just like with operations, attribute names must match the name in the schema (but again, can be set using the `name` property).

#### 6.1 Implement `listRooms` query

As an example, let's implement the `listRooms` query now. Add a new `listRooms` method to the `GraphQLController` class, annotate the method with `@QueryMapping` and make it accept `name` parameter annotated with `@Argument` (implemented using Spring WebFlux, return `List<RoomVO>` if you're using Spring MVC):

```java
@QueryMapping
public Flux<RoomVO> listRooms(@Argument String name) {
	throw new UnsupportedOperationException();
}
```

Next, implement the method body. Use dependency injection to autowire `RoomService` to the controller. Then, call `RoomService#searchRooms` method to retrieve chat rooms, optionally filtered by name:

```java
return roomService.searchRooms(name);
```

As expected, this doesn't work: the `RoomService#searchRooms` method returns a collection of `cz.zcu.kiv.pia.labs.chat.domain.Room` while we need to return the generated GraphQL POJO. Once again, Spring's `ConversionService` to the rescue. Implement Spring converter mapping `Room` to `RoomVO`:

```java
package cz.zcu.kiv.pia.labs.chat.converter.graphql;

import cz.zcu.kiv.pia.labs.chat.domain.Room;
import cz.zcu.kiv.pia.labs.chat.graphql.RoomVO;
import org.springframework.core.convert.converter.Converter;

public class RoomToRoomVOConverter implements Converter<Room, RoomVO> {
	@Override
	public RoomVO convert(Room source) {
		return RoomVO.builder()
				.withId(source.getId())
				.withName(source.getName())
				.build();
	}
}
```

Next, configure `ConversionService` to use the newly created converter (implemented using Spring WebFlux, implement `WebMvcConfigurer` if you're using Spring MVC):

```java
package cz.zcu.kiv.pia.labs.chat.converter;

import cz.zcu.kiv.pia.labs.chat.converter.graphql.RoomToRoomVOConverter;
import org.springframework.context.annotation.Configuration;
import org.springframework.format.FormatterRegistry;
import org.springframework.web.reactive.config.WebFluxConfigurer;

@Configuration
public class GraphQLConverterConfig implements WebFluxConfigurer {
	@Override
	public void addFormatters(FormatterRegistry registry) {
		registry.addConverter(new RoomToRoomVOConverter());
	}
}
```

Finally, autowire `ConversionService` to the controller and use it to map the collection of `Room`s to `RoomVO`s:

```java
return roomService.searchRooms(name)
		.map(room -> conversionService.convert(room, RoomVO.class));
```

#### 6.2 Call the query using GraphiQL

Open [http://localhost:8080/pia-labs/spring/graphiql] in your browser, browse through generated documentation and try to run some queries.

#### 6.3 Explore the implementation of other operations

In [`GraphQLController` at GitHub](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/java/cz/zcu/kiv/pia/labs/chat/controller/GraphQLController.java), all GraphQL queries and mutations are implemented. See how it's done and replicate it in your project.

Additionally, there are a few `@BatchMapping` methods which help with overfetching problem. Often, you query GraphQL API resources together with their children, grandchildren etc. However, this is not always the case - sometimes, fetching only the resource without all the (grand)children is sufficient and therefore, it doesn't make sense to load all the (grand)children at all times. Spring only calls `@BatchMapping` methods (note its `typeName` and `value` properties) when the (grand)children are actually queried.

## Sources

- https://productionreadygraphql.com/blog/2020-05-14-sweetspot
- https://graphql.org/learn/

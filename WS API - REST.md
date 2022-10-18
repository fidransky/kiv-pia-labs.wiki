**TOTD:**

- learn about web service (WS) APIs in general
- create API specs in OpenAPI
- implement RESTful API using API-first approach

## Terms and theory

### WS API

Web service APIs in general are application APIs callable from other applications (also client) using web facilities. Various protocols may be used on the web: HTTP and SSE, WebSocket, RSocket, gRPC etc. Additionally, different data formats may be used within a protocol: JSON, XML, YAML - you name it. It's all WS APIs.

As with any API, what makes a good WS API is not only its implementation but (just as importantly) its documentation. Without an up-to-date, exhaustive and precise documentation, clients are forced to try what works and fail repeatedly, rather than implement an optimal solution on the first(-ish) try.

### API-first vs. code-first approach

In **API-first** approach, solution architects design the API first and test it in the wild, without implementing a single line of code. Only then, programmers grab the API specs and start implementing the API - possibly the server- and client-side at the same time. Ideally, the API specs are used to generate some baseline code, making the code generation a part of the development process. That way, the API is guaranteed to remain in sync with the documentation.

In **code-first** approach, the API is implemented first and later, the API documentation is extracted from the code. Until the code is finished and annotated, API documentation is non-existent, meaning that parallel development of WS API server and clients is not possible. While suboptimal, this approach may still be used in cases where API is already implemented - you just sprinkle the code with annotations and generate the docs.

### REST API

[REST API](https://restfulapi.net/) evolved from the HTTP protocol and it led to some enhancements to the protocol itself, mainly introduction of new methods and status codes.

The important thing to remember about REST is that:

> REST is an Architecture, Not a Standard

It means you can come accross many different (often wrong) ways of implementing it while still being called REST API. Nevertheless, there are a few guidelines and best practices that should make your APIs readable, understandable and maintainable.

Please, read [this short summary](https://stoplight.io/blog/rest-api-standards-do-they-even-exist/)
on REST API to understand the basics, namely:

- HTTP methods and their usage
- HTTP status codes and their meaning
- Resource naming aka URI assembly

Additionally, take a look at [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html) where steps toward REST API are described using four hierarchy levels.

![diagram showing four levels of Richardson's REST maturity model](richardson-maturity-model.png "Richardson Maturity Model")

#### JSON, XML, YAML or what?

REST API does not force use of any specific data format but you're most likely going to see it paired with JSON.

The important thing to remember is that the actual format is also a part of the API contract - server and its clients must agree on at least one data format to be able to work together. This negotiation is usually performed using `Accept` and `Content-Type` HTTP headers.

#### Swagger & OpenAPI

Historically, there have been many tools whose goal it is to assist developers in the API creation, documentation, implementation and testing:

- JSON Schema
- API Blueprint (by Apiary)
- RAML
- Swagger

We are covering [OpenAPI](https://swagger.io/specification/) (evolved from Swagger) here. While not without a fair share of flaws, it proved to be the API specification wars winner. Nowadays, there's a multitude of tools and integrations based on OpenAPI. To pick a few:

- [OpenAPI Generator](https://openapi-generator.tech/) - Generator of client and server source code, documentation and more.
- [Swagger Editor](https://editor.swagger.io/) - Online OpenAPI specs editor with syntax highlighting and linting. Not necessarily useful since OpenAPI specs are just a simple YAML file, easily editable in any text editor.
- [Redoc](https://github.com/Redocly/redoc) - Amazing API documentation generator.
- [Prism](https://github.com/stoplightio/prism) - Mock server and contract testing tool.
- [Postman](https://www.postman.com/) - Desktop app for using WS APIs with a possibility to import OpenAPI specs.

## Practice

### 1. Convert current Maven project to multimodule project

Create two Maven submodules under _pia-labs_ module:

- _pia-labs-core_ - this is where our domain classes, services and repositories will live
- _pia-labs-web_ - this is where our web layer will be implemented

In IntelliJ IDEA:

1. open _File > New > Module..._ dialog
2. set submodule name
3. uncheck _Add sample code_
4. leave parent _pia-labs_

Move things around:

1. In _pia-labs_ `pom.xml` file (parent pom), wrap `dependencies` in `dependencyManagement` section to make Maven use same versions of dependencies in all submodules
2. Copy `dependencies` from parent pom `dependencyManagement` section to _pia-labs-web_ `dependencies` section and remove all `version` tags (they're already specified in the parent pom)
3. Move `build` section from parent pom to _pia-labs-web_ submodule
4. Move parent module's `src/` folder to _pia-labs-web_ submodule
5. Update absolute paths in `WebApp` to start with `pia-labs-web/`
6. Make sure everything works at this point
7. Make _pia-labs-web_ depend on _pia-labs-core_ by adding it to its `dependencies` section
8. Create `cz.zcu.kiv.pia.labs` package in _pia-labs-core/src/main/java_
9. Add `org.springframework:spring-context` dependency to the _pia-labs-core_ submodule
10. Move `cz.zcu.kiv.pia.labs.number` package to _pia-labs-core_ submodule
11. Make sure everything works at this point

What we did here was to make sure that the app core is not dependent on the transport layer (here, HTTP) and therefore our app follows the _Clean/Onion Architecture_ principles.

![diagram showing four centered circles representing multiple layers in Clean Architecture](clean-architecture.png "Clean Architecture")

### 2. Go through chat rooms core implementation

Starting with today's lab, we're going to gradually implement a simple chat rooms web app implementing following features:

- chat rooms management - create, search, view details, join
- user registration and login (lab 9)
- real-time message sending and receiving (lab 8)
- permanent storage in relational database (lab 10 and 11)

In [commit `e963d22`](https://github.com/fidransky/kiv-pia-labs/commit/e963d227e5cd6dba9c9b13d33b60046a1846c295), there's an initial implementation of core domain classes, services and in-memory repositories for the app. It's currently implemented to return `Mono` and `Flux` generic types of [Project Reactor](https://projectreactor.io/) - a library backing Spring WebFlux implementation of non-blocking I/O.

Go through the code to get a grasp of how the code is structured, what the individual methods do and how they work together. Feel free to opt out of the Reactor implementation in favor of the more traditional approach.

### 3. Inspect and extend OpenAPI specs

Open [`src/main/resources/api.yaml` file](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/resources/api.yaml) from _pia-labs-web_ submodule in a text editor of your choice and read its contents carefully.

Download and add the `api.yaml` file to your project's `src/main/resources/` folder.

Document your existing endpoints in the OpenAPI specs file. In my case, I have implemented the following endpoints in `HelloWorldController`:

- `GET /hello?from={from}` where `from` is a query parameter, returns `400 Bad Request` when `from` parameter is not set
- `GET /greet/{name}` where `name` is a path parameter
- `GET /number` returning random numbers

### 4. Configure OpenAPI generator Maven plugin

OpenAPI generator provides an extensively configurable Maven plugin which can be used to generate both server- and client-side source code baseline. It comes with many different generators, one of which is [_spring server generator_](https://openapi-generator.tech/docs/generators/spring/).

Add OpenAPI annotations to the `dependencies` section of your `pom.xml` file in the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>io.swagger.core.v3</groupId>
	<artifactId>swagger-annotations</artifactId>
	<version>2.2.2</version>
</dependency>
```

Add Jackson (JSON serializer) to the `dependencies` section of your `pom.xml` file in the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>com.fasterxml.jackson.core</groupId>
	<artifactId>jackson-databind</artifactId>
	<version>2.13.4</version>
</dependency>
```

Next, add OpenAPI generator plugin to the `build > plugins` section, copying the configuration from [Github](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/pom.xml#L84-L108):

```xml
<plugin>
	<groupId>org.openapitools</groupId>
	<artifactId>openapi-generator-maven-plugin</artifactId>
	<version>6.2.0</version>
	<configuration>
		<!-- copy the configuration from GitHub -->
	</configuration>
	<executions>
		<execution>
			<phase>generate-sources</phase>
			<goals>
				<goal>generate</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

### 5. Generate the baseline code

With the OpenAPI generator Maven plugin configured, let's use it to generate some source code. The plugin is configured to execute in `generate-sources` phase of Maven lifecycle. Run `mvn compile` in _pia-labs_ module to execute it.

Then, open `target/generated-sources/openapi/src/main/java/` folder in _pia-labs-web_ submodule to see what it generated.

### 6. Implement the generated interfaces

The plugin is configured to only generate interfaces (note the `interfaceOnly` setting), leaving their implementation up to the developer (i.e. you).

Implement the following interfaces as Spring `@RestController`s using core services (never directly repositories!) from `cz.zcu.kiv.pia.labs.chat.service` package:

- `RoomsApi`
- `UsersApi`
- `MessagesApi`

#### 6.1 Implement `RoomsApi` interface

Add a new `RoomController` class implementing `RoomsApi` interface, annotated with `@RestController` in `cz.zcu.kiv.pia.labs.chat.controller` package of the _pia-labs-web_ submodule:

```java
package cz.zcu.kiv.pia.labs.chat.controller;

import cz.zcu.kiv.pia.labs.chat.rest.api.RoomsApi;
import org.springframework.stereotype.Controller;

@Controller
public class RoomController implements RoomsApi {
}
```

Use IDE to bootstrap methods of the interface - for example, by pressing _Alt+Shift+Enter_.

As an example, let's implement the `listRooms` endpoint now. Use dependency injection to autowire `RoomService` to the controller. Then, call `RoomService#searchRooms` method to retrieve chat rooms, optionally filtered by name:

```java
var result = roomService.searchRooms(name);

return ResponseEntity.ok(result);
```

As expected, this doesn't work: the `RoomService#searchRooms` method returns a collection of `cz.zcu.kiv.pia.labs.chat.domain.Room` while we need to return the generated model class. We need to map `Room` to `RoomVO`.

There's many ways how to map one object to another: libraries such as Dozer or MapStruct serve exactly this purpose. Here, to keep things simple, we're going to use Spring's built-in `ConversionService`.

To map custom objects, Spring's `ConversionService` uses converters. Implement one such converter mapping `Room` to `RoomVO`:

```java
package cz.zcu.kiv.pia.labs.chat.converter.rest;

import cz.zcu.kiv.pia.labs.chat.domain.Room;
import cz.zcu.kiv.pia.labs.chat.rest.model.RoomVO;
import org.springframework.core.convert.converter.Converter;

public class RoomToRoomVOConverter implements Converter<Room, RoomVO> {
	@Override
	public RoomVO convert(Room source) {
		return new RoomVO()
				.id(source.getId())
				.name(source.getName());
	}
}
```

Next, configure `ConversionService` to use the newly created converter (implemented using Spring WebFlux, implement `WebMvcConfigurer` if you're using Spring MVC):

```java
package cz.zcu.kiv.pia.labs.chat.converter;

import cz.zcu.kiv.pia.labs.chat.converter.rest.RoomToRoomVOConverter;
import org.springframework.context.annotation.Configuration;
import org.springframework.format.FormatterRegistry;
import org.springframework.web.reactive.config.WebFluxConfigurer;

@Configuration
public class RestConverterConfig implements WebFluxConfigurer {
	@Override
	public void addFormatters(FormatterRegistry registry) {
		registry.addConverter(new RoomToRoomVOConverter());
	}
}
```

Finally, autowire `ConversionService` to the controller and use it to map the collection of `Room`s to `RoomVO`s:

```java
var result = roomService.searchRooms(name)
		.map(room -> conversionService.convert(room, RoomVO.class))
		.collectList()
		.block();

return ResponseEntity.ok(result);
```

#### 6.2 Explore the implementation of other endpoints

In [`cz.zcu.kiv.pia.labs.chat.controller` package at GitHub](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/java/cz/zcu/kiv/pia/labs/chat/controller/), all REST endpoints are implemented. See how it's done and replicate it in your project.

## Sources

- https://dev.to/barrymcauley/onion-architecture-3fgl
- https://dev.to/rubemfsv/clean-architecture-the-concept-behind-the-code-52do
- https://martinfowler.com/articles/richardsonMaturityModel.html
- https://www.rfc-editor.org/rfc/rfc7807

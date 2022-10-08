**TOTD:**

- learn about IoC, DI and its practical application
- turn our Servlet API app into a Spring (Boot) app

## Terms and theory

### Inversion of Control

In traditional environments, the programmer has a complete control over the flow of the program from start to end.

In IoC, there is a framework or encapsulating container responsible for the flow. Even the Servlet Container introduced to you in the previous lecture is an IoC container. You might have noticed that there was no main method implemented in the application. The container was responsible for accepting requests and for calling filters and servlets.

IoC is popularly called the Hollywood principle - “Don’t call us, we’ll call you”.

### Dependency Injection

Dependency injection is one of the IoC implementations. Traditionally, the programmer is responsible for resource allocation, object creation and so on. In DI, you just ask the framework or container to provide a dependency.

![tree graph of various IoC implementations: service locator, events, delegates, DI](ioc.png "IoC implementations")

## Spring Framework

Spring is a huge framework covering almost any area of programming but at its core, there is an IoC and DI implementation[^1].

Spring Framework provides a unified API for many tasks (messaging, persistence, caching) and its ubiqitous use of DI allows you to switch between underlying technologies easily - often just by configuration, with no changes to the source code.

> Spring makes the process of integrating with a library seamless and takes away the pain of dependency management, configuration and lets you focus on building out the features of your application.

**Spring vs. Spring Boot**

Spring Boot, built on top of Spring Framework, is one of the modern Java web app frameworks focused on developer experience and development speed.

Set of features quoted from the [official web](https://spring.io/projects/spring-boot):

> - create stand-alone Spring applications
> - embed Tomcat, Jetty or Undertow directly (no need to deploy WAR files)
> - provide opinionated 'starter' dependencies to simplify your build configuration
> - automatically configure Spring and 3rd party libraries whenever possible
> - provide production-ready features such as metrics, health checks, and externalized configuration
> - absolutely no code generation and no requirement for XML configuration

### Bean

_Usually_ a singleton object managed by Spring and injected as a dependency. Beans can be defined using `@Component`-like class annotations or created in a `@Configuration` class.

By default, beans are created only once during application context creation and then used for the whole application run (i.e. context scoped beans). However, beans may also be re-created for each request, session and more[^2].

**Define bean using `@Component`-like class annotations:**

Defining beans using class annotations is the most straightforward, yet not always viable option. You just annotate your classes with one of following annotations:

- `@Component` - generic type of bean, use `@Service`, `@Repository` etc. meta-annotations instead
- `@Service` - bean containing some logic
- `@Repository` - bean providing data access
- `@Controller` - bean providing web layer I/O
- `@Configuration` - class configuring beans in case they cannot be created automatically

```java
@Service
public class RandomNumberService implements NumberService {
	private final Random random;

	public RandomNumberService(Random random) {
		this.random = random;
	}

	@Override
	public Number getNumber() {
		// ...
	}
}
```

**Create bean in a `@Configuration` class:**

External libraries often don't use class annotations on their services. In order to integrate such libraries with Spring, one must create a `@Configuration` bean and create library beans manually.

```java
@Configuration
public class NumberConfiguration {
	@Bean
	public NumberService randomNumberService(RandomGenerator randomGenerator) {
		return new RandomNumberService(randomGenerator);
	}
}
```

### Proxy objects

Proxy objects are an integral part of Spring and it's necessary to understand some of their limitations.

When you ask Spring to inject a dependency to a bean, you don't get the instance of the class you expect but a proxy object. This object wraps the methods of the original object so any additional processing (based on annotations or XML configuration) is possible. This means, however, that calling methods within the same class lack this possibility, as the calls are passed directly without the proxy object.

The most frequent case when it causes problems is database transaction handling:

```java
@Transactional
public void saveUser(User user) {
	// ...
}

public void saveUsers(List<User> users) {
	users.stream.forEach(this::saveUser);
}
```

In this case, when calling `saveUser()` from some other bean, the transaction is created as expected. However, when calling `saveUsers()` (which in turn calls `saveUser()`), no transaction is created.

There are three ways to handle this problem:
1. add `@Transactional` to the `saveUsers()` method, if saving all users in one transaction is a viable option,
2. add another layer - a separate service containing only the `saveUser()` method and another one using the service as a dependency and providing single and multiple save possibilities,
3. programmatically retrieve the proxy for `this` and use it to call the transactional method.

## Practice

### 1. Add some convenience features

First, let's add some niceties to the last lab's Maven project in order to make further development easier.

### 1.1 Add logger

Logging everything into the standard output using `System.out.println()` is not ideal for multiple reasons:

- logs cannot be easily written to multiple outputs
- log files cannot be easily rotated
- there are no log levels
- ...

SLF4J (Simple Logging Facade for Java) is a de-facto standard logging interface, implemented by multiple libraries (infamous Log4j, Logback, Apache Commons Logging and more).

![diagram showing hierarchy of SLF4J log levels, from lowest to highest: TRACE, DEBUG, INFO, WARN, ERROR](slf4j-log-levels.png "SLF4J log levels")

Add SLF4J dependencies to the `dependencies` section of your `pom.xml` file:

```xml
<!-- common SLF4J interface -->
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-api</artifactId>
	<version>2.0.0</version>
</dependency>
<!-- simple, non production-ready SLF4J implementation -->
<dependency>
	<groupId>org.slf4j</groupId>
	<artifactId>slf4j-simple</artifactId>
	<version>2.0.0</version>
</dependency>
```

Use SLF4J logger wherever you need to log something:

```java
import static org.slf4j.LoggerFactory.getLogger;

@WebFilter(urlPatterns = "/*", dispatcherTypes = DispatcherType.ERROR)
public class ErrorFilter extends HttpFilter {
	private static final Logger LOG = getLogger(ErrorFilter.class);

	@Override
	protected void doFilter(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws IOException, ServletException {
		// ...

		LOG.error(exception.getMessage(), exception);

		// ...
	}
```

### 1.1 Add embedded Tomcat

The whole round of `mvn package` and undeploy/deploy in Tomcat Manager after each change becomes repetitive quickly. We'll embed Tomcat into the app and use it to run the app from now on.

Add Tomcat dependencies to the `dependencies` section of your `pom.xml` file:

```xml
<dependency>
	<groupId>org.apache.tomcat.embed</groupId>
	<artifactId>tomcat-embed-core</artifactId>
	<version>9.0.67</version>
</dependency>
<dependency>
	<groupId>org.apache.tomcat.embed</groupId>
	<artifactId>tomcat-embed-jasper</artifactId>
	<version>9.0.67</version>
</dependency>
```

Create a `WebApp` class with a static main method which starts the embedded Tomcat:

```java
package cz.zcu.kiv.pia.labs;

import org.apache.catalina.Context;
import org.apache.catalina.WebResourceRoot;
import org.apache.catalina.startup.Tomcat;
import org.apache.catalina.webresources.DirResourceSet;
import org.apache.catalina.webresources.StandardRoot;

import java.io.File;

public class WebApp {
	public static void main(String[] args) throws Exception {
		Tomcat tomcat = new Tomcat();
		tomcat.setPort(8080); // start Tomcat on port 8080
		tomcat.getConnector(); // create the default connector

		// create "pia-labs" servlet context
		Context context = tomcat.addWebapp("/pia-labs", new File("src/main/webapp/").getAbsolutePath());

		// make Tomcat use compiled classes
		WebResourceRoot resources = new StandardRoot(context);
		resources.addPreResources(new DirResourceSet(resources, "/WEB-INF/classes", new File("target/classes").getAbsolutePath(), "/"));
		context.setResources(resources);

		tomcat.start();
		tomcat.getServer().await();
	}
}
```

### 2. Add Spring

Spring Framework is split into many independent (more or less) packages. The IoC implementation part is in `org.springframework:spring-context` package while the blocking web I/O part is in `org.springframework:spring-webmvc` package. Add both to your `pom.xml`:

```xml
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-context</artifactId>
	<version>5.3.22</version>
</dependency>
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-webmvc</artifactId>
	<version>5.3.22</version>
</dependency>
```

Next, create a new `WebAppInitializer` class which creates a new Spring application context and registers Spring `DispatcherServlet`:

```java
package cz.zcu.kiv.pia.labs;

import org.springframework.web.WebApplicationInitializer;
import org.springframework.web.context.ContextLoaderListener;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.servlet.DispatcherServlet;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.ServletRegistration;
import java.nio.charset.StandardCharsets;

public class WebAppInitializer implements WebApplicationInitializer {
	@Override
	public void onStartup(ServletContext servletContext) throws ServletException {
		// create the 'root' Spring application context
		AnnotationConfigWebApplicationContext rootContext = new AnnotationConfigWebApplicationContext();
		rootContext.register(WebAppConfig.class);
		rootContext.setServletContext(servletContext);

		// manage the lifecycle of the root application context
		servletContext.addListener(new ContextLoaderListener(rootContext));

		// set default request/response encoding
		servletContext.setRequestCharacterEncoding(StandardCharsets.UTF_8.name());
		servletContext.setResponseCharacterEncoding(StandardCharsets.UTF_8.name());

		// register and map the dispatcher servlet
		DispatcherServlet servlet = new DispatcherServlet(rootContext);

		ServletRegistration.Dynamic servletRegistration = servletContext.addServlet("dispatcher", servlet);
		servletRegistration.addMapping("/spring/*");
		servletRegistration.setLoadOnStartup(1);
	}
}
```

Finally, create a `WebAppConfig` configuration class which enables Spring MVC and tells Spring where to look for beans:

```java
package cz.zcu.kiv.pia.labs;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "cz.zcu.kiv.pia.labs")
public class WebAppConfig implements WebMvcConfigurer {
}
```

Optionally, make `WebAppConfig` log all beans defined in the current Spring application context:

```java
private static final Logger LOG = getLogger(WebAppConfig.class);

@EventListener
public void onContextStarted(ContextStartedEvent cse) {
	LOG.info("*************** APPLICATION CONTEXT STARTED ***************");

	for (String beanName : cse.getApplicationContext().getBeanDefinitionNames()) {
		LOG.info(beanName);
	}
}
```

### 3. Reimplement the servlet as a Spring `@Controller`

Create a new `HelloWorldController` class, annotate it with Spring `@Controller` and make it say hello - just like [the last lab's `HelloWorldServlet`](https://github.com/fidransky/kiv-pia-labs/wiki/Servlets#41-servlet).

<details>
<summary>Reveal solution</summary>

```java
package cz.zcu.kiv.pia.labs;

import org.springframework.http.MediaType;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
@ResponseBody
public class HelloWorldController {
	@GetMapping(path = "/hello", produces = MediaType.TEXT_HTML_VALUE + "; charset=utf-8")
	public String sayHello(@RequestParam String from) {
		var builder = new StringBuilder("Hello World");
		if (from != null) {
			builder.append(" from ").append(from);
		}
		builder.append("!");

		return "<h1>" + builder + "</h1>";
	}
}
```

Access the newly created endpoint at http://localhost:8080/pia-labs/spring/hello.

Note the differences:
- HTTP method set using `@GetMapping` meta-annotation
- path set via `path` attribute
- content type and encoding set via `produces` attribute
- query parameter bound using `@RequestParam` annotation, the parameter name equals the argument name by default
- query parameters are required by default - to make them optional, set `required` attribute to `false`

Also, note that the whole controller class is annotated with `@ResponseBody` annotation. Without it, controllers take method return value and pass it to _a template resolver_ to try and find a matching template to be rendered.
</details>

### 4. Make the controller return random numbers

Extend the controller to return random numbers when accessing `GET /pia-labs/spring/number` endpoint.

#### 4.1 Implement `NumberService`

Define `NumberService` interface so that the controller doesn't depend on one specific implementation - i.e. use the so-called _interface injection_.

<details>
<summary>Reveal solution</summary>

```java
package cz.zcu.kiv.pia.labs.number;

public interface NumberService {
	/**
	 * @return a single number, either random or constant
	 */
	Number getNumber();
}
```
</details>

Next, implement the interface using `java.util.random.RandomGenerator` to generate random numbers.

<details>
<summary>Reveal solution</summary>

```java
package cz.zcu.kiv.pia.labs.number;

import java.util.random.RandomGenerator;

/**
 * Implementation of {@link NumberService} returning random numbers.
 */
public class RandomNumberService implements NumberService {
	private final RandomGenerator randomGenerator;

	public RandomNumberService(RandomGenerator randomGenerator) {
		this.randomGenerator = randomGenerator;
	}

	@Override
	public Number getNumber() {
		return randomGenerator.nextLong();
	}
}
```
</details>

#### 4.2 Define `NumberService` bean

Now, defined a bean called `randomNumberService`. First, using `@Service` class-level meta-annotation:

```java
@Service("randomNumberService")
```

Alternatively, using `@Configuration` class:

```java
@Bean
public NumberService randomNumberService(RandomGenerator randomGenerator) {
	return new RandomNumberService(randomGenerator);
}
```

#### 4.3 Inject the bean into the controller

Inject the defined `randomNumberService` bean into the controller. There are three autowiring strategies:

1. constructor-based injection (preferred)
2. setter-based injection
3. field-based injection

**constructor-based injection:**

```java
private final NumberService numberService;

public HelloWorldController(NumberService numberService) {
	this.numberService = numberService;
}
```

**setter-based injection:**

```java
private NumberService numberService;

@Autowired
public void setNumberService(NumberService numberService) {
	this.numberService = numberService;
}
```

**field-based injection:**

```java
@Autowired
private NumberService numberService;
```

By default, Spring falls back to using autowiring by type. As a result, autowiring works even though our `NumberService` bean is named `randomNumberService` (rather than `numberService`).

#### 4.4 Add `GET /number` endpoint returning random numbers

Finally, add a `getRandomNumber` controller method and use the injected `randomNumberService` to return random numbers.

```java
@GetMapping("/number")
public String getRandomNumber() {
	return numberService.getNumber().toString();
}
```

Now, accessing `GET /pia-labs/spring/number` endpoint returns random numbers 🎉

#### 4.5 Implement `NumberService` once again

Let's create one more `NumberService` implementation: `ConstantNumberService` which returns constant number set by constructor. Then, register it as a bean called `constantNumberService`.

<details>
<summary>Reveal solution</summary>

```java
package cz.zcu.kiv.pia.labs.number;

import org.springframework.stereotype.Service;

/**
 * Implementation of {@link NumberService} returning a constant number set by constructor.
 */
@Service("constantNumberService")
public class ConstantNumberService implements NumberService {
	private final Number number;

	public ConstantNumberService(Number number) {
		this.number = number;
	}

	@Override
	public Number getNumber() {
		return number;
	}
}
```
</details>

Now, we have two beans implementing `NumberService` in the Spring application context. You might be asking: how does Spring know which one to inject?

It doesn't. We have to tell Spring which one we want to use. There are multiple ways to do so:

1. use autowiring by name - rename the constructor parameter / setter parameter / field to match the bean name
2. make one bean primary - use the `@Primary` annotation to make Spring use that one, unless it's told otherwise
3. use qualifier (preferred) - use the `@Qualifier` annotation with value set to bean name

#### 4.6 Use `@RequestScope` to re-create bean for each request

With the `ConstantNumberService` implemented, use it to play with scoped beans. We can tell Spring to recreate given bean before each request using the `@RequestScope` annotation. This way, we can force the `ConstantNumberService` implementation to actually return random numbers, just by defining the bean differently:

```java
@Bean
@RequestScope
public NumberService constantNumberService(RandomGenerator randomGenerator) {
	return new ConstantNumberService(randomGenerator.nextLong());
}
```

### 5. (optional) Substitute Spring MVC for Spring WebFlux

Spring provides two separate projects for web app development:

1. [Spring MVC](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#spring-web) - web apps on servlet stack (blocking I/O)
2. [Spring WebFlux](https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html#spring-webflux) - web apps on reactive stack (non-blocking I/O)

See the differences of using Spring WebFlux in contrast to Spring MVC (which we used throughout this lab) in [commit 9b997b5](https://github.com/fidransky/kiv-pia-labs/commit/9b997b5062a1577538723db5fb5b942ecc4536f6).

## Sources

- https://www.codeproject.com/Articles/592372/Dependency-Injection-DI-vs-Inversion-of-Control-IO
- https://www.baeldung.com/inversion-control-and-dependency-injection-in-spring
- https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#mvc-container-config
- https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html#webflux-httphandler


[^1]: https://docs.spring.io/spring-framework/docs/current/reference/html/index.html
[^2]: https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans-factory-scopes
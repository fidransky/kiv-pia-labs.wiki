**TOTD:**

- learn how rendering works in Spring
- implement basic server-side rendered UI for our bikesharing app

## Terms and theory

In order to create server-side UI which doesn't end up as the infamous _spaghetti code_, every server-side framework uses several techniques to make UI authoring easier and better maintainable.

### Templates

There are many template engines one can use to create server-side web apps in Java including JSP, JSF, Wicket, Thymeleaf, Freemarker, Velocity and others. They allow composition of HTML pages with possibilities of data access and business logic. To achieve this, each of them uses some implementation of an expression language (EL).

### Expression language

Expression languages are rather powerful, yet limited languages. In Spring, we use the power of Spring Expression Language (SpEL), by default in the following form:

```
${an expression}
```

Within a Thymeleaf template, various forms are used ([source](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#standard-expression-syntax)):

```
${an expression} // variable expressions
*{an expression} // selection variable expressions
#{an expression} // message expressions
@{an expression} // link url expressions
~{an expression} // fragment expressions
```

## Practice

In this lab, we're going to create a simple UI for our bikesharing app using server-side rendering. To do that, we're going to configure our Spring app to use [Thymeleaf](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html) as the template engine.

### 1. Add Thymeleaf

Add Thymeleaf Spring Boot starter to _bikesharing-ui_ module:

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

### 2. Implement `HelloWorldController` using Thymeleaf to render greeting

With Thymeleaf added, use it to render greeting returned by `sayHello` method of `HelloWorldController` instead of returning HTML directly. To do that:

1. copy `HelloWorldController` from _bikesharing-rest-api_ module
2. remove `@ResponseBody` annotation from the controller - we're going to return view name to be rendered instead of actual HTML
3. add `Model` argument to the `sayHello` method (instance is injected automatically by Spring)
4. add `from` parameter as an attribute to the `Model` using its `addAttribute` method
5. make the `sayHello` method return view name (such as `hello`) rather than HTML

Next, create a new `hello.html` file in `src/main/resources/templates/` folder of the _bikesharing-ui_ module. Note that the filename matches the view name returned from the controller method. Code some basic HTML and use Thymeleaf EL to inject greeting set to the `Model`.

### 3. Add Thymeleaf layout dialect

[Thymeleaf layout dialect](https://ultraq.github.io/thymeleaf-layout-dialect/) enables layout composition so that you don't have to repeat shared parts in each template. Add `nz.net.ultraq.thymeleaf:thymeleaf-layout-dialect` dependency to the _bikesharing-ui_ module. Since it's added to classpath now, Spring is going pick it up and configure automatically.

### 4. Implement base layout and use it for _home_ page listing bike stands

**base layout:**

Use [Thymeleaf layout dialect](https://ultraq.github.io/thymeleaf-layout-dialect/) to [implement base layout](https://ultraq.github.io/thymeleaf-layout-dialect/processors/decorate/) of the bikesharing app. Optionally, add [Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/introduction/) to make styling easier.

**bike stands listing:**

Next, create a new `HomeController` controller class in `cz.kiv.pia.bikesharing.controller` package of the _bikesharing-ui_ module and implement its `home` method serving HTML content at root path.

Autowire `StandService` to the controller and use it to load a list of all bike stands.

Add the loaded list to `Model` and make the method return view name (e.g. `home`).

Create an HTML template with filename matching the returned view name in `src/main/resources/templates/` folder of the _bikesharing-ui_ module.

Render the list of bike stands in the template as HTML unordered list.

Access the resulting page at http://localhost:8080/.

### 5. Improve _home_ screen to show bike stands on a map

Try it yourself 😎

## Sources

- https://spring.io/guides/gs/serving-web-content/
- https://www.baeldung.com/thymeleaf-in-spring-mvc
- https://www.baeldung.com/spring-mvc-static-resources
- https://www.thymeleaf.org/doc/tutorials/3.0/thymeleafspring.html
- https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html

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

Within a Thymeleaf template, various forms are used:

```
${an expression} // variable expressions
*{an expression} // selection variable expressions
#{an expression} // message expressions
@{an expression} // link url expressions
~{an expression} // fragment expressions
```

## Practice

In this lab, we're going to create a simple UI for our bikesharing app using server-side rendering. To do that, we're going to configure our Spring app to use [Thymeleaf](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html) as the template engine.

### 1. Configure Thymeleaf

Add Thymeleaf dependency to the _pia-labs-web_ submodule:

```xml
<dependency>
	<groupId>org.thymeleaf</groupId>
	<artifactId>thymeleaf-spring5</artifactId>
	<version>3.0.15.RELEASE</version>
</dependency>
```

Next, create a new `ThymeleafConfig` configuration class in `cz.zcu.kiv.pia.labs` package of the _pia-labs-web_ submodule:

```java
package cz.zcu.kiv.pia.labs;

import org.springframework.context.annotation.Configuration;

@Configuration
public class ThymeleafConfig implements WebFluxConfigurer {
	// TODO: Copy bean definition from GitHub

	@Override
	public void configureViewResolvers(ViewResolverRegistry registry) {
		registry.viewResolver(viewResolver());
	}

	@Override
	public void addResourceHandlers(ResourceHandlerRegistry registry) {
		// Map static resources loaded under root path to src/main/resources/static/ directory
		registry
				.addResourceHandler("/**")
				.addResourceLocations("classpath:/static/");
	}
}
```

Define some beans used by Spring to:

- lookup HTML templates based on view name returned from controller methods (`templateResolver`)
- fill view with variables and actually render HTML (`templateEngine`)
- put it together - lookup HTML template by view name and render it into a `View` (`viewResolver`)

Copy the bean definitions [from GitHub](https://github.com/fidransky/kiv-pia-labs/blob/54136841684ce0b607b876064567ad49d4f2ae4f/pia-labs-web/src/main/java/cz/zcu/kiv/pia/labs/ThymeleafConfig.java) (implemented using Spring WebFlux, see WARNINGs if you're using Spring MVC).

### 2. Make `HelloWorldController` use Thymeleaf to render greeting

With Thymeleaf configured, use it to render greeting returned by `sayHello` method of `HelloWorldController` instead of returning HTML directly. To do that:

1. remove `@ResponseBody` annotation from the controller - we're going to return view name to be rendered instead of actual HTML
2. add `Model` argument to the `sayHello` method
3. add the built greeting as an attribute to the `Model` using its `addAttribute` method
4. make the `sayHello` method return view name (such as `greeting`) rather than HTML

(see desired result [here](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/java/cz/zcu/kiv/pia/labs/HelloWorldController.java))

Next, create a new `greeting.html` file in `src/main/resources/templates/` folder of the _pia-labs-web_ submodule. Note that the filename matches the view name returned from the controller method. Code some basic HTML and use Thymeleaf EL to inject greeting set to the `Model`.

(see desired result [here](https://github.com/fidransky/kiv-pia-labs/blob/master/pia-labs-web/src/main/resources/templates/greeting.html))

### 3. Add Thymeleaf utilities

In order to make further development easier, let's add and configure two Thymeleaf utilities now.

#### 3.1 Thymeleaf layout dialect

[Thymeleaf layout dialect](https://ultraq.github.io/thymeleaf-layout-dialect/) enables layout composition so that you don't have to repeat shared parts in each template. Add `nz.net.ultraq.thymeleaf:thymeleaf-layout-dialect:3.1.0` dependency to the _pia-labs-web_ submodule and enable it in `templateEngine` bean definition inside `ThymeleafConfig`:

```java
SpringWebFluxTemplateEngine templateEngine = new SpringWebFluxTemplateEngine();
// ...
templateEngine.addDialect(new LayoutDialect()); // add the ability to decorate templates
```

#### 3.2 Thymeleaf temporals extras

[Thymeleaf temporals extras](https://github.com/thymeleaf/thymeleaf-extras-java8time) enables datetime formatting using `#temporals` utility object. Add `org.thymeleaf.extras:thymeleaf-extras-java8time:3.0.4.RELEASE` dependency to the _pia-labs-web_ submodule and enable it in `templateEngine` bean definition inside `ThymeleafConfig`:

```java
SpringWebFluxTemplateEngine templateEngine = new SpringWebFluxTemplateEngine();
// ...
templateEngine.addDialect(new Java8TimeDialect()); // enable access to the #temporals utility object in your templates
```

### 4. Implement base layout and use it for _index_ page listing available chat rooms

**base layout:**

Use [Thymeleaf layout dialect](https://ultraq.github.io/thymeleaf-layout-dialect/) to [implement base layout](https://ultraq.github.io/thymeleaf-layout-dialect/processors/decorate/) of the chat rooms app. Optionally, add [Bootstrap](https://getbootstrap.com/docs/5.2/getting-started/introduction/) to make styling easier.

**chat rooms listing:**

Next, create a new `IndexController` controller class in `cz.zcu.kiv.pia.labs.chat.ui.controller` package of the _pia-labs-web_ submodule and implement its `index` method serving HTML content at root path.

Autowire `RoomService` to the controller and use it to load a list of created chat rooms.

Add the loaded list to `Model` and make the method return view name (e.g. `index`).

Create an HTML template with filename matching the returned view name in `src/main/resources/templates/` folder of the _pia-labs-web_ submodule.

Render the list of chat rooms in the template as HTML links pointing to `/room/{roomId}` page created in the next step.

Access the resulting page at http://localhost:8080/pia-labs/spring/.

(see example result [here](https://github.com/fidransky/kiv-pia-labs/commit/f40478f6e8579f4468cf2d3c04a4a97d2fff043b))

### 5. Implement _view room_ page showing sent messages and allowing users to send a new message

**message listing:**

Create a new `ViewRoomController` class and implement its `viewRoom` method serving content at `/room/{roomId}` path.

Use `RoomService` to load chat room details and sent messages and pass them to view using `Model`.

Create an HTML template and make it show chat room name and list sent messages.

**message submission:**

Create a new `MessageVO` class with only `text` property in `cz.zcu.kiv.pia.labs.chat.ui.vo` package to be used for sending new messages to the chat room.

Construct a new `MessageVO` object and pass it to `Model` so that it can be used to collect message text from an HTML form in a template.

Implement `sendMessage` method at `/room/{roomId}/messages` path, make it accept `MessageVO` submitted from the HTML form using `@ModelAttribute` annotation.

Store the newly created message using `RoomService`.

Redirect back to `/room/{roomId}` path.

Extend the HTML template to include the HTML form used for new message submissions, using `MessageVO` as the binding object.

Access the resulting page using a link at the _index_ page.

(see example result [here](https://github.com/fidransky/kiv-pia-labs/commit/c7741e9781416d272bbd9c36f7a6978d46cee116))

### 6. Implement _create room_ page allowing users to create a new chat room

Try it yourself 😎

(see example result [here](https://github.com/fidransky/kiv-pia-labs/commit/0c7b29e9b8f1081208a4095d9287a56cfb564551))

## Sources

- https://www.baeldung.com/thymeleaf-in-spring-mvc
- https://www.baeldung.com/spring-mvc-static-resources
- https://www.thymeleaf.org/doc/tutorials/3.0/thymeleafspring.html
- https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html

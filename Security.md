**TOTD:**

- authentication vs. authorization
- explore common security vulnerabilities
- secure a web app using Spring Security

## Terms and theory

Security in general is a broad problem but an integral part of every web application. When creating a web application, all of its parts must be secured. It's not enough to secure e.g. the front-end/HTML part and leave the server open to public.

Rather than trying to solve each known security vulnerability separately, it's better to first define a problem and then find ways to prevent it.

### Authentication

Authentication is the act of validating that users are whom they claim to be. This is the first step in any security process. 

Complete an authentication process with:

- passwords
- one-time pins (OTP)
- authentication apps
- biometrics

In some instances, systems require the successful verification of more than one factor before granting access. This multi-factor authentication (MFA) requirement is often deployed to increase security beyond what passwords alone can provide.

### Authorization

Authorization in system security is the process of giving the user permission to access a specific resource or function. This term is often used interchangeably with access control or client privilege.

![comparison of authentication vs. authorization - authentication confirms users are who they say they are while authorization gives users permission to access a resource](authn.png "Authentication vs. authorization")

## Practice

Currently, our chat rooms web app is not secured in any way (almost). We'll see why it's a problem, then fix it.

### 1. Explore common vulnerabilities

#### 1.1 Cross Site Scripting (XSS)

Cross-Site Scripting (XSS) attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user. Flaws that allow these attacks to succeed are quite widespread and occur anywhere a web application uses input from a user within the output it generates without validating or encoding it.

There are two types of XSS attacks:

- Reflected or Nonpersistent XSS
- Stored or Persistent XSS

**Reflected XSS**

In Reflected or Nonpersistent XSS, untrusted user data is submitted to a web application, which is immediately returned in the response, adding untrustworthy content to the page. The web browser assumes the code came from the web server and executes it. This might allow a hacker to send you a link that, when followed, causes your browser to retrieve your private data from a site you use and then make your browser forward it to the hacker's server.

```
http://localhost:8080/pia-labs/spring/?q=<script>alert('Reflected XSS');</script>
```

**Stored XSS**

In Stored or Persistent XSS, the attacker's input is stored by the webserver. Subsequently, any future visitors may execute that malicious code.

```html
<script>window.addEventListener('DOMContentLoaded', () => { document.querySelector('#messageText').value = 'Stored XSS'; document.forms[1].submit(); });</script>
```

#### 1.2 Cross Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they’re currently authenticated. With a little help of social engineering (such as sending a link via email or chat), an attacker may trick the users of a web application into executing actions of the attacker’s choosing. If the victim is a normal user, a successful CSRF attack can force the user to perform state changing requests like transferring funds, changing their email address, and so forth. If the victim is an administrative account, CSRF can compromise the entire web application.

```
https://jsbin.com/kugawaqeji/edit?html,js,output
```

### 2. Implement authentication

Add Spring Security BOM (Bill of Materials) dependency to the _pia-labs_ parent module:

```xml
<groupId>org.springframework.security</groupId>
<artifactId>spring-security-bom</artifactId>
<version>5.7.5</version>
```

**NOTE:** If you're using Spring WebFlux, make sure to use release candidate (RC) version `5.8.0-RC1` of Spring Security because of [a bug](https://github.com/spring-projects/spring-security/issues/11716) impacting our chat rooms app.  
To use RC versions, you'll also need to [configure Spring milestone repository](https://docs.spring.io/spring-security/reference/getting-spring-security.html#maven-repositories) so that Maven downloads the dependencies from there.

Further differences between Spring MVC and Spring WebFlux are noted below.

#### 2.1 Add Spring Security dependencies

Add `org.springframework.security:spring-security-core` dependency to _pia-labs-core_ submodule.

Add `org.springframework.security:spring-security-config` and `org.springframework.security:spring-security-web` dependencies to _pia-labs-web_ submodule.

#### 2.2 Implement authentication in core

Spring Security authentication consists of implementing two interfaces in custom application classes:

1. in `User` domain class, implement `org.springframework.security.core.userdetails.UserDetails`
2. in `UserService` service class, implement:
    - `org.springframework.security.core.userdetails.ReactiveUserDetailsService` (Spring WebFlux)
    - `org.springframework.security.core.userdetails.UserDetailsService` (Spring MVC)

Additionally, you'll need to extend `UserRepository` and its implementation so that `UserService` can actually retrieve the stored user data from its `findByUsername` method.

Finally, implement `getCurrentUser` method in `UserService` to retrieve the currently authenticated user from security context (Spring WebFlux):

```java
public Mono<User> getCurrentUser() {
	return ReactiveSecurityContextHolder.getContext()
			.map(securityContext -> (User) securityContext.getAuthentication().getPrincipal());

	// use SecurityContextHolder in Spring MVC
}
```

#### 2.3 Configure web security

Create a new `@Configuration` `SecurityConfig` class in _pia-labs_web_ submodule.

Define a `SecurityWebFilterChain` bean using `ServerHttpSecurity` as its dependency (Spring WebFlux):

```java
@Bean
public SecurityWebFilterChain filterChain(ServerHttpSecurity http) throws Exception {
	return http
			.authorizeExchange()
				.anyExchange().authenticated() // secure all controller endpoints
				.and()
			.httpBasic().and() // enable HTTP-basic authentication
			.formLogin().and() // enable Spring Security form-based authentication
			.logout().and() // enable Spring Security-generated logout page
			.build();
}
```

#### 2.4 Use currently authenticated user in UI controllers

Update UI controllers' implementation to use `UserService` to retrieve the currently authenticated user wherever needed, replacing all usages of static `UserService.DEFAULT_USER` field.

### 3. Add authentication to server-side rendered UI

With the authentication now implemented in core and web layer, we'll continue by printing the current user's username in the server-side rendered UI.

Additionally, we'll add a logout button leading to the Spring Security-generated logout page.

#### 3.1 Add [Thymeleaf Spring Security integration modules](https://github.com/thymeleaf/thymeleaf-extras-springsecurity)

Add `org.thymeleaf.extras:thymeleaf-extras-springsecurity5:3.0.4.RELEASE` dependency to _pia-labs-web_ submodule.

Extend `ThymeleafConfig` to add Spring Security dialect to the template engine bean.

#### 3.2 Show authenticated user's username and logout button in navbar

In `layout.html`:

1. Add security XML namespace to the HTML tag: `xmlns:sec="http://www.thymeleaf.org/extras/spring-security"`
2. Print current user's username in navbar: `<span class="navbar-text ms-4 me-2" sec:authentication="name"></span>`
3. Add logout button to navbar: `<a th:href="@{/logout}" class="btn btn-outline-danger">Log out</a>`

## Sources

- https://www.okta.com/identity-101/authentication-vs-authorization/
- https://www.baeldung.com/spring-prevent-xss
- https://owasp.org/www-community/attacks/csrf
- https://spring.io/blog/2022/02/21/spring-security-without-the-websecurityconfigureradapter
- https://docs.spring.io/spring-security/reference/reactive/getting-started.html
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection#browser_compatibility

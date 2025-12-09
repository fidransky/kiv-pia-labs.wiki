**TOTD:**

- learn about test pyramid and different test types
- implement unit, integration and e2e tests of the project

## Terms and theory

### Automated vs. manual tests

Generally, testing is repetitive, boring and prone to false-positives/false-negatives when done manually. To make testing more manageable, tests are (ideally fully) automated.

### Test pyramid

> The test pyramid is a way of thinking about how different kinds of automated tests should be used to create a balanced portfolio.

![the test pyramid is a way of thinking about how different kinds of automated tests should be used to create a balanced portfolio](test-pyramid.png "Test pyramid")

#### Unit tests

Unit tests are fast to write and quick to execute, therefore cheap.

In Java, following test libraries are commonly used:

- [**JUnit**](https://junit.org/junit5/docs/current/user-guide/)
- TestNG
- KoTest

In unit tests (as their name suggests), we test individual _units_ of code. When given unit depends on other unit(s), those dependencies are typically mocked and tested separately.

In Java, following mock libraries are commonly used:

- [**Mockito**](https://site.mockito.org/)
- EasyMock

#### Integration tests (ITs)

In integration tests, we test how individual _units_ work together. Here, _integration_ often has different meanings to different teams.

- Are tests which require DI container unit or integration tests?
- Are user interface tests with mocked database integration tests or end-to-end tests?
- ...

Integration tests are slower to author and to execute. As a result, there shouldn't be as many integration tests in your app as there are unit tests.

In Java, following integration test libraries are commonly used:

- [**Spring TestContext Framework**](https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html)
- [**Testcontainers**](https://www.testcontainers.org/)

#### End-to-end tests (e2e tests)

End-to-end tests run similar scenarios as real clients, either using actual browsers or API calls. In both cases, a whole app is typically running and serving test requests.

Following e2e testing tools are commonly used for testing web user interfaces (not only in Java):

- [**Playwright**](https://playwright.dev/)
- [Robot Framework](https://robotframework.org/)
- [Cypress](https://www.cypress.io/)
- [Selenium](https://www.selenium.dev/)
- [Appium](https://appium.io/)
- [Webdriver.io](https://webdriver.io/)
- [Puppeteer](https://pptr.dev/)

Following apps are used for testing webservice APIs (again, not only in Java):

- [**Bruno**](https://docs.usebruno.com)
- [Postman](https://www.postman.com/)
- [Insomnia](https://insomnia.rest/)
- [SoapUI](https://www.soapui.org/)
- [JMeter](https://jmeter.apache.org/)

## Practice

### 1. Configure environment

Add maven-surefire-plugin and maven-failsafe-plugin to _pia-labs-core_ and _pia-labs-repository-jdbcclient_ submodules. Learn about their differences [here](https://www.baeldung.com/maven-surefire-vs-failsafe).

### 2. Implement core unit tests

Use JUnit Jupiter and Mockito to implement unit tests of core services.

Add `org.springframework.boot:spring-boot-starter-test` dependency to _core_ and implement unit tests of _ProjectService_ using Mockito to mock and inject _ProjectRepository_.

### 3. Implement JDBC integration tests

Use Spring TestContext Framework and Testcontainers to implement integration tests of JDBC implementation of repository interfaces.

Add `org.springframework.boot:spring-boot-starter-test` dependency together with [Testcontainers dependencies](https://www.testcontainers.org/test_framework_integration/junit_5/) to _pia-labs-repository-jdbcclient_ submodule.

Use Testcontainers to start MySQL container in Docker prior to running integration tests of _JdbcClientProjectRepository_ implementation.

### 4. Implement web end-to-end tests

Use Playwright to implement e2e tests of the web user interface.

In the `src/test/playwright/` folder of the _pia-labs-ui__ submodule, initialize Playwright test environment:

```sh
npm init playwright@latest
```

Then, start the app and run the following command to start Playwright Codegen:

```sh
npx playwright codegen http://localhost:8080
```

Copy the generated Playwright code to initialized `tests/example.spec.ts` file, edit it to actual do some [assertions](https://playwright.dev/docs/test-assertions) and execute the tests:

```sh
npx playwright test
```

## Sources

- https://martinfowler.com/bliki/TestPyramid.html
- https://spring.io/guides/gs/testing-web

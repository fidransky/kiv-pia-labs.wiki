We'll implement a naive web app connecting language translators with customers who need their documents translated.


## Business Analysis

### Actors

- Customer
- Translator
- Administrator


### Functional Requirements

- Customer submits translation projects to the service
- Service finds suitable translator for given project, assigns the project and notifies the translator
- Translator submits the result, service notifies the customer
- Customer approves/rejects the result
- Administrator resolves customer complaints


### Non-Functional Requirements

- Service provides web UI (server-side or client-side, we'll discuss both during the labs)
- Service provides API (REST or GraphQL, we'll discuss both during the labs) described by API documentation
- Web UI is translated to English and one more language, it allows switching languages easily
- Users can log in using two authentication methods (username/password, passkeys, OAuth, Kerberos, WebAuthn, OTP, ...)
- Service can be started with one command, preferably using Docker Compose


## Technical Analysis

### Entities

**User:**
- id: uuid
- name: alphanumeric string
- emailAddress: alphanumeric string; unique
- role: enum<CUSTOMER, TRANSLATOR, ADMINISTRATOR>

**TranslatorLanguage:**
- translatorId: uuid
- languageCode: ISO 639-1 two-letter alpha-2 language code

**Project:**
- customerId: uuid
- translatorId: uuid, nullable
- languageCode: ISO 639-1 two-letter alpha-2 language code
- originalFile: blob
- translatedFile: blob
- state: enum<CREATED, ASSIGNED, COMPLETED, CLOSED>
- createdAt: datetime


### Data Hierarchy

- Translator -> TranslatorLanguage (1:N) - One translator can work with several languages.
- Customer -> Project (1:N) - One customer can submit many projects.
- Translator -> Project (1:N) - One translator can work on many project at the same time.


### Authorization

Each user role is authorized to do a different set of tasks.

**Anonymous:**
- register as a customer
- register as a translator
- log in

**Customer:**
- create new projects
- see a list of own projects
- accept/reject own projects

**Translator:**
- see a list of assigned projects
- download original project file
- submit translated file to assigned projects

**Administrator:**
- see a list of all projects
- send a message to customers/translators


## Allowed Technology

_If I've heard of it, it's allowed._

For dynamically typed languages with optional type system, using types is mandatory. That is: Node.js with Typescript, PHP with type declarations etc.

Preferred stack: JDK 21, Maven, Spring Boot 3, MySQL, JavaScript


## Implementation Requirements

- Correct implementation of selected architecture
- Correct separation of application layers
- Reasonably long methods (typically 50-100 lines, exceptions allowed)
- Well-commented methods/functions, data models, attributes
- Logs written where appropriate and structured (log levels, common format)
- Damage management module covered with automated tests (unit, integration)
- Configurations must be read from property files, environment variables etc.


## Evaluation

50 points maximum, subtracting points for any violation of requirements.


## Submission

Submit your semester projects to Courseware, due date is 18 January 2026.
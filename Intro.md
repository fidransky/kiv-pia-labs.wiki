**Target of the day:**

- about instructor, subject objectives, labs plan and semester project
- install all necessary tools
- Docker quick start

## Why to learn web app development in the age of AI?

AI tools are really good at spitting out prototypes fast but they can't support long-term enterprise-scale development - at least not yet. Additionally, experienced and knowledgeable engineers are still necessary for checking quality of resulting code and dealing with performance, security or scalability problems.

## Why Java?

We know that Java isn't exactly an exciting language to learn - it's old, it's verbose, it may not be very performant. 
However, while Java may not be as fast as Go, as popular as JavaScript or as ubiquitous as PHP, it's [the 4th most popular programming language](https://www.tiobe.com/tiobe-index/) in the world and [it's not going anywhere](https://github.com/readme/featured/java-programming-language).
For a good reason - Java is very stable and there's a library for _everything_ so you don't have to reinvent the wheel but focus on your project's unique features.

## Tools

### [IntelliJ IDEA](https://www.jetbrains.com/idea/download/?section=windows)

IntelliJ IDEA by JetBrains is a popular IDE (integrated development environment) for Java development.

**Alternatives:** Eclipse, Netbeans, VS Code etc.

### [JDK 21](https://adoptium.net/temurin/releases/?os=windows&arch=x64&package=jdk)

JDK 21 is the current long term support Java Development Kit version.
Adoptium (successor of AdoptOpenJDK) is a working group providing an open-source JDK distribution to the public.
Eclipse Temurin is the open-source Java SE build based upon OpenJDK.

**Alternatives:** Oracle OpenJDK, Amazon Corretto, GraalVM etc.

### [Apache Maven](https://maven.apache.org/download.cgi)

> Maven is a build automation tool used primarily for Java projects.

Maven is a dependency manager and task runner based on the concept of a project object model (_POM_). 
Maven is extensible with _plugins_. Every plugin has _goals_ which run at specified _phase_ of the Maven _lifecycle_.
Maven uses a well-defined project structure with a specific folder for all project files.
Maven allows projects to consist of many submodules and transparent dependency management.

**Alternatives:** Gradle, ~~Ant~~

### [Docker](https://docs.docker.com/desktop/install/windows-install/)

Docker lets you build and run containerized applications without the hassle of setting up local dev environment.
You'll learn more about Docker during the next semester in KIV/CICD subject.

We're going to use Docker to run accompanying tools without having to install them locally.

**Related:** Docker Compose

**Alternatives:** Podman

### [Apache Tomcat](https://github.com/fidransky/tomcat/pkgs/container/tomcat)

Tomcat is an open-source web server and servlet container. It implements [Jakarta Servlet](https://projects.eclipse.org/projects/ee4j.servlet), [Jakarta Server Pages](https://projects.eclipse.org/projects/ee4j.jsp), [Jakarta Expression Language](https://projects.eclipse.org/projects/ee4j.el), [Jakarta WebSocket](https://projects.eclipse.org/projects/ee4j.websocket), [Jakarta Annotations](https://projects.eclipse.org/projects/ee4j.ca) and [Jakarta Authentication](https://projects.eclipse.org/projects/ee4j.authentication) specifications.

**Alternatives:** Jetty, Netty, Undertow etc.

### [Node.js and npm](https://nodejs.org/en/download/)

**Alternatives:** Yarn

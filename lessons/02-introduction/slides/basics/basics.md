---
layout: cover
background: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1920
---

# Why SpringBoot?
<br />
<br />
<br />

Easy to create **stand-alone**,

**production-grade applications**

[that you can "just run"!]{.text-[var(--slidev-theme-primary)]} 

---
layout: center
title: Spring Boot Elements
---
![SpringBoot-Elements](/excalidraw/SpringBoot-Elements.svg){width=800px}

---
layout: image-right
image: /excalidraw/Spring and SpringBoot.svg
backgroundSize: 20em 80%
---

# Spring and SpringBoot
<br />
<br />
<br />

- preconfigured set of frameworks
- no XML configuration required
- out-of-the-box app configuration

---
layout: center
class: text-[var(--slidev-theme-primary)]
title: Difference Spring vs. SpringBoot
---

> # "**While you can do everything in Spring** _without_ SpringBoot, SpringBoot helps you **_get things done faster._**"

— [What is the difference between SpringBoot and the Spring Framework](https://www.quora.com/What-is-the-difference-between-Spring-Boot-and-the-Spring-framework)

<style>
blockquote {
  --uno: 'text-[var(--slidev-theme-primary)]';
}
</style>

---
layout: center
title: Opinionated
---

# An opinionated set of   
# *preconfigured libraries* for a   
# **<u>specific task</u>**...

---
layout: center
title: Technology agnostic
---

# ...but also  
# **<u>technology-agnostic</u>!**

---
layout: center
title: Convention over Configuration
---

# CONVENTION OVER{.text-[var(--slidev-theme-primary)]}  
# CONFIGURATION{.text-[var(--slidev-theme-primary)]}

---

# What is Convention over Configuration  
# in Spring?
<br />
<br />
<br />

- Get rid of too much boilerplate configuration in XML files
- Speed up your teams because there is a given convention for everyone
- "Break out" of convention if needed  

---
layout: center
title: Why Convention over Configuration
---

# Write *less configuration*  
# do more and do it faster{.text-[var(--slidev-theme-primary)]}
# **with known conventions**

---
layout: center
title: Dependency Injection
---

# DEPENDENCY INJECTION{.text-[var(--slidev-theme-primary)]}  

---
title: Dependency Injection - Example step 1
---

# Dependency Injection Example
<br />
<br />

<div class="grid grid-cols-2 gap-4">
<div>
```java
class ApplicationLogin {
  
  login(Styring username) {}

}
```
</div>

<div class="grid grid-rows-2 gap-4">
<div>
```java
class GoogleLogin {}
```
</div>
<div>
```java
class FacebookLogin {}
```
</div>
</div>
</div>

<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> A login class that potentially can use different types of login providers.
</div>

---
transition: view-transition
title: Dependency Injection - Example step 2
---

# Dependency Injection Example
<br />
<br />

<div class="grid grid-cols-2 gap-4">

<div>

```java
class ApplicationLogin {

  void login(String username) {
    var facebookLogin = new FacebookLogin();
    facebookLogin.loginWithName(username)
  }

}
```
</div>

<div>

```java
class FacebookLogin {

  void loginWithName(String name) {
    //...
  }
  
}
```
</div>

</div>

---
title: Dependency Injection - Example step 3
---

# Dependency Injection Example
<br />
<br />
<div class="grid grid-cols-2 gap-4">

<div>

```java
class ApplicationLogin {

  void login(String username) {
    var googleLogin = new GoogleLogin();
    googleLogin.loginWithName(username)
  }

}
```
</div>

<div>

```java
class GoogleLogin {

  void loginWithName(String name) {
    //...
  }
  
}
```
</div>

</div>

<!--
### What’s the problem with this approach?

Hardwired dependency, can’t neither be easily changed nor tested.  
Loads ApplicationLogin class with logic that’s extraneous to it.
-->

---
title: Dependency Injection - Example step 4
---

# Dependency Injection Example
<br />
<br />

<div class="grid grid-cols-2 gap-4">
<div>
<ul>
<li>Same interface</li>
<li>Both are instances of LoginMethod</li>
</ul>
</div>

<div>
<div class="grid grid-rows-2 gap-4">
<div>
```java
class FacebookLogin implements LoginMethod {
  void loginWithName(String name) {
    // ...
  }
}
```
</div>
<div>
```java
class GoogleLogin implements LoginMethod {
  void loginWithName(String name) {
    // ...
  }
}
```
</div>
</div>
</div>
</div>

<!--
Both could implement the same interface however and therefore could be used interchangeably.  
Who can explain the **Liskov Substitution Principle**?  
An interface can be exchanged for an implementing sub-type without the code behaving any differently.

S — Single responsibility principle  
O — Open-closed principle  
L — Liskov substitution principle  
I — Interface segregation principle: Design interfaces in a way that allows clients to use them independently so they don’t have to use or implement interface they don’t need.  
D — Dependency Inversion principle
-->

---
title: Dependency Injection - Example step 5
---

# Dependency Injection Example
<br />
<br />

<div class="grid grid-cols-2 gap-4">
<div>

```java
class ApplicationLogin {
  private LoginMethod loginMethod = new GoogleLogin();

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```
</div>

<div>
<div class="grid grid-rows-2 gap-4">
<div>
```java
class FacebookLogin implements LoginMethod {
  void loginWithName(String name) {
    // ...
  }
}
```
</div>
<div>
```java
class GoogleLogin implements LoginMethod {
  void loginWithName(String username) {
    // ...
  }
}
```
</div>
</div>
</div>
</div>

<!--
Extracted login method from actual login method.
Better.
However still specified in application directly.
-->

---
title: Dependency Injection - Example step 6
---

# Dependency Injection Example
## Inversion of Control
<br />

<div class="grid grid-cols-2 gap-4">
<div class="grid grid-rows gap-4">
<div>
```java
class Injector {
  setUpApplication () {
    LoginMethod loginMethod = new GoogleLogin();
    ApplicationLogin app = 
      new ApplicationLogin(loginMethod);
  }
}
```
</div>
<div>

```java
class ApplicationLogin {
  private final LoginMethod loginMethod;

  ApplicationLogin(LoginMethod loginMethod) {
    this.loginMethod = loginMethod;
  }

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```
</div>
</div>

<div>
<div class="grid grid-rows gap-4">
<div>

```java
class FacebookLogin implements LoginMethod {
  void loginWithName(String name) {
    // ...
  }
}
```
</div>
<div>

```java
class GoogleLogin implements LoginMethod {
  void loginWithName(String name) {
    // ...
  }
}
```
</div>
</div>
</div>
</div>

<!--
Even better: Have an injector inject dependencies.  
The application doesn’t need to know about the actual implementation
-->

---

# Inversion of Control
<br />
<br />

<div class="grid grid-cols-2 gap-4">
<div>
<ul>
<li>ApplicationLogin does not create a specific login</li>
<li>Injector is in control</li>
</ul>
</div>

<div>

```java
class ApplicationLogin {
  private final LoginMethod loginMethod;

  ApplicationLogin(LoginMethod loginMethod) {
    this.loginMethod = loginMethod;
  }

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```
</div>
</div>

<!--
Inversion of control: Makes apps agnostic to implementation details and hence more maintainable and more easily changeable.  
DI is an implementation of the IoC pattern.  
What are other examples? Event loop (JavaScript), callbacks, template method pattern, strategy pattern: 
<https://refactoring.guru/design-patterns/template-method>  
<https://refactoring.guru/design-patterns/strategy>

Event loop & IoC: <https://stackoverflow.com/questions/3058/what-is-inversion-of-control>

Inversion of control is a very general principle:
- Separate **what-to-do** part from **when-to-do** part.  
- Ensure that when part knows as little as possible about what part; and vice versa.
-->

---

# Dependency Injection - Test
<br />
<br />

<div class="grid grid-cols-2 gap-4">
<div>
<ul>
<li>Easy to switch the method</li>
<li>Perfect for running your tests</li>
<li>Use mocks or stubs for unit testing</li>
</ul>
</div>

<div>

```java
class Injector {
  setUpApplication () {
    LoginMethod loginMethod = new GoogleLogin();
    ApplicationLogin app = 
        new ApplicationLogin(loginMethod);
  }
}
```
</div>
</div>
<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡 Key aspect: </strong> Testing. With Dependency Injection I can remove side effects from my tests (like external component behaviour).
</div>

---
layout: image-right
image: /excalidraw/Dependency-Injection.svg
backgroundSize: 20em 80%
---

# Dependency Injection

- Service instances created by the injector and used by other services
- Injector calculates the creation order
- Watch out for dependency cycles!
<br />
<br />
<br />
service ['S1']{.text-[var(--slidev-theme-primary)]}, (S2, S5, S6)<br />
service ['S2']{.text-[var(--slidev-theme-primary)]}, (S3, S4, S5)<br />
service ['S3']{.text-[var(--slidev-theme-primary)]}, (S6)<br />
service ['S4']{.text-[var(--slidev-theme-primary)]}, (S3, S5)<br />
service ['S5']{.text-[var(--slidev-theme-primary)]}, ()<br />
service ['S6']{.text-[var(--slidev-theme-primary)]}, ()<br />

<!--
Order in which dependencies need to be created.

Dependency cycles: When entities depend on each other and hence one cannot be created before the other.
-->

---
layout: center
---

# DEPENDENCY INJECTION{.text-[var(--slidev-theme-primary)]}
# IN SPRING{.text-[var(--slidev-theme-primary)]}

---
transition: view-transition
---

# DI in Spring - @Component

[@Component]{.text-[var(--slidev-theme-primary)]} has the class autodetected and created via Injector.
<br />
<br />
<br />

```java {1,2}
@Component
class ApplicationLogin {
  @Autowired
  private LoginMethod loginMethod;

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```

---
transition: view-transition
---

# DI in Spring - @Autowired

[@Autowired]{.text-[var(--slidev-theme-primary)]} sets a member automatically via **"field injection"** - (useful in tests).
<br />
<br />
<br />

```java {3,4}
@Component
class ApplicationLogin {
  @Autowired
  private LoginMethod loginMethod;

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```
---

# DI in Spring - @Autowired

[@Autowired]{.text-[var(--slidev-theme-primary)]} sets a member automatically via **"constructor injection"** - [(preferred)]{.text-[var(--slidev-theme-primary)]}.
<br />
<br />
<br />

```java {3-6}
@Component
class ApplicationLogin {
  private final LoginMethod loginMethod;

  @Autowired
  ApplicationLogin(LoginMethod loginMethod) {
    this.loginMethod = loginMethod
  }

  void login(String username) {
    loginMethod.loginWithName(username);
  }
}
```
<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> If a bean has only one constructor, you can omit @Autowired
</div>

<!--
Autowiring works on member type (LoginMethod in this case) and both on the member directly and via the constructor. The latter is the preferred method nowadays.

Question at this point: What’s a Bean? Why is this relevant to the way Spring handles dependency injection?
<https://en.wikipedia.org/wiki/JavaBeans>

Lombok’s @RequiredArgsConstructor annotation allows us to have that constructor generated for us.

@Inject is a Java standard annotation that’s synonymous with @Autowired (see: <https://www.baeldung.com/spring-annotations-resource-inject-autowire> )
-->
---

# DI in Spring - @Component

The GoogleLogin Component with the LoginMethod interface.
<br />
<br />

```java {1,2}
@Component
class FacebookLogin implements LoginMethod {

  void loginWithName(String name) {
    // ...
  }
}
```
<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> FacebookLogin must be marked as a bean (here with @Component) in order to be detectable for Dependency Injection. Otherwise it cannot be "autowired" to the ApplicationLogin class.
</div>
<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> If there are more than one possible candidates for "autowiring", you have to mark your preferences or make your choice explicit (<a href="https://www.baeldung.com/spring-qualifier-annotation">https://www.baeldung.com/spring-qualifier-annotation</a>).
</div>
---
layout: center
title: Stereotypes
---

# STEREOTYPES IN{.text-[var(--slidev-theme-primary)]}  
# SPRING BOOT{.text-[var(--slidev-theme-primary)]}

<!--
Stereotypes are roles within an application. Two key aspects.

On the next slides:

- allow Spring to recognise and add specific functionality according to a code entity’s role
- allow developers to communicate their intent:
Code means communication!
Not least likely with your future self!
Who doesn’t know this situation that after a few months you revisit your own code and don’t know anymore what you could have possibly meant by that?
Stereotypes alleviate a tiny fraction of that problem by clearly communicating what the code in question is about.
-->

---
layout: center
title: Functionality of Stereotype 
---

# Allow Spring to **recognise**  
# **and add specific functionality**
# *according to the code entity's role.*

---

# Stereotypes in Spring Boot  
<br />
<br />
<br />

- Stereotypes are roles within an application
- Allow developers to communicate their intent
- Implemented as annotations

<!--
Allow developers to communicate their intent:
Code means communication! Not least likely with your future self!

Who doesn’t know this situation that after a few months you revisit your own code and don’t know anymore what you could have possibly meant by that?
Stereotypes alleviate a tiny fraction of that problem by clearly communicating what the code in question is about.
-->

---
layout: image-right
image: /excalidraw/Stereotypes.svg
backgroundSize: 90%
---

# Stereotypes in Spring Boot

- **@Component** is a generic stereotype
- **@Repository, @Service, @Configuration** and **@Controller** are specializations
- **@RestController** is a specialized @Controller
- Class-Annotations
<br />
<br />

````md magic-move
```java {1,2,3}
// A generic stereotype
// for any Spring-Managed component.
@Component
class ContactResource {
  // ...
}
```
```java {1,2,3}
// A stereotype for the
// presentation/view layer.
@RestController
class CompanyController {
  // ...
}
```
```java {1,2,3}
// Your business logic should be
// contained iin @Service classes.
@Service
class CompanyService {
  // ...
}
```
```java {1,2,3}
// All your database access logic
// should be in repository/DAO classes.
@Service
class CompanyService {
  // ...
}
```
```java {1,2,3}
// Application configurations should
// should be in @Configuration classes.
@Configuration
class SecurityConfiguration {
  // ...
}
```
````

---
layout: center
title: '@SpringBootApplication annotation'
---

# @SpringBootApplication{.text-[var(--slidev-theme-primary)]}

<!--
Bootstraps your application.

Subsumes:

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration: <https://www.baeldung.com/springbootconfiguration-annotation> 
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
		@Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
-->

---
class: center text-center
title: Spring Boot Initializr
---

### [https://start.spring.io](https://start.spring.io/#!type=maven-project&language=java&platformVersion=4.0.1&packaging=jar&configurationFileFormat=yaml&jvmVersion=25&groupId=de.workshops&artifactId=ticketeer&name=ticketeer&description=Sample%20solution%20implementing%20a%20ticket%20sales%20use%20case%20for%20the%20Spring%20Boot%20workshop&packageName=de.workshops.ticketeer&dependencies=)

<LightOrDark class="block mx-auto max-w-[80%]">
  <template #dark="props">
    <img src="/SpringInitializr_dark.png" v-bind="props"/>
  </template>
  <template #light="props">
    <img src="/SpringInitializr_light.png" v-bind="props"/>
  </template>
</LightOrDark>

Another way to initialize a project is to use the Spring Initializr from your IDE (if supported) 

---
title: spring-boot-starter-parent
---
# spring-boot-starter-parent{.text-[var(--slidev-theme-primary)]}
<br />

```xml {5-10}
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.0.1</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>de.workshops</groupId>
	<artifactId>ticketeer</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<name>Ticketeer</name>
...
</project>  
```

<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> If you use Maven as build tool.
</div>

---
layout: two-cols
title: spring-boot-starter-parent Defaults
---
# Sensible defaults
<br />
<br />
<br />

- Java 17 as a default compiler level (as of Spring Boot 3)
- UTF-8 source encoding
- a dependency management section
- Resource filtering
- Plugin configuration

:: right ::

``` xml
<properties>
  <java.version>17</java.version>
  <resource.delimiter>@</resource.delimiter>
  <maven.compiler.release>${java.version}</maven.compiler.release>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
</properties>
...
<resource>
  <directory>${basedir}/src/main/resources</directory>
  <filtering>true</filtering>
  <includes>
    <include>**/application*.yml</include>
    <include>**/application*.yaml</include>
    <include>**/application*.properties</include>
  </includes>
</resource>
...
<pluginManagement>
  <plugins>
    <plugin>
      <!-- i.e. maven-compiler-plugin, maven-jar-plugin,
      spring-boot-maven-plugin, ... -->
    </plugin>
  </plugins>
</pluginManagement>    
```

<style>
.two-columns {
  grid-template-columns: 35% 65% !important;
  padding: 2.0rem;
}
</style>

<!--
Convention over configuration

Java 17 as the default compiler level.
UTF-8 source encoding.
A dependency management section, allowing you to omit <version> tags for common dependencies, inherited from the spring-boot-dependencies POM.
Sensible resource filtering.
Sensible plugin configuration (exec plugin, surefire, Git commit ID, Shade, “fat” or “uber” JAR : https://maven.apache.org/plugins/maven-shade-plugin/ )
Sensible resource filtering for application.properties and application.yml including profile-specific files (e.g. application-foo.properties and application-foo.yml)

What’s resource filtering? Interpolated variables
-->

---
title: spring-boot-dependencies
---

# spring-boot-dependencies{.text-[var(--slidev-theme-primary)]}
<br />

```xml {4-8}
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-dependencies</artifactId>
    <version>4.0.1</version>
  </parent>
  <artifactId>spring-boot-starter-parent</artifactId>
  <packaging>pom</packaging>
  <name>spring-boot-starter-parent</name>
...
</project>  
```

<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> If you use Maven as build tool.
</div>

---
layout: two-cols
---
# Version definition and Dependency Management
<br />

- Defines Version properties for dependencies to work with this version of Spring Boot
- Defines dependencies
- Version properties can easily be overwritten in application POM
- Dependencies can be uses in application POM without version definition 

:: right ::

``` xml
  <properties>
    <activemq.version>6.1.8</activemq.version>
    <angus-mail.version>2.0.5</angus-mail.version>
    <artemis.version>2.43.0</artemis.version>
    <aspectj.version>1.9.25.1</aspectj.version>
    <assertj.version>3.27.6</assertj.version>
    <awaitility.version>4.3.0</awaitility.version>
    ... many more
</properties>
...
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.activemq</groupId>
      <artifactId>activemq-console</artifactId>
      <version>${activemq.version}</version>
    </dependency>
    <dependency>
      <groupId>org.apache.activemq</groupId>
      <artifactId>activemq-spring</artifactId>
      <version>${activemq.version}</version>
    </dependency>
    ... many more
  </dependencies>
</dependencyManagement>
```

---
layout: two-cols
title: spring-boot-dependencies BOM
---
# Enterprise pom.xml

Import Spring Boot BOM.

- in case you need to use a company internal parent POM
- you will no longer benefit from plugin management delivered by spring-boot starter-parent

:: right ::
<br />
<br />
<br />
```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>4.0.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

---
layout: two-cols
class: p-5
title: Structuring code
---

# Structuring [your code]{.text-[var(--slidev-theme-primary)]}
<br />
<br />

- Put your main application class (the class containg the `main` method) in a root package above other classes.
- Using the "default package" **must** be ~~avoided~~.
- Component scanning starts at the package level of the class annotated with [@SpringBootApplication]{.text-[var(--slidev-theme-primary)]} (which is normally the class containing the `main` method) and from there on down through all sub-packages.
- if you use Spring Initializr the code stucture will be as shown.

:: right ::
<br />
<br />
<br />

<LightOrDark>
  <template #dark>
    <img src="/CodeStructure_dark.png"/>
  </template>
  <template #light>
    <img src="/CodeStructure_light.png"/>
  </template>
</LightOrDark>

<style>
.two-columns {
  grid-template-columns: 65% 35% !important;
  padding: 2.0rem;
}
</style>

---
layout: center
class: text-[var(--slidev-theme-primary)]
---

# LOGGING

---
layout: center
title: Logging
---

# **Spring Boot projects**
# use the [Apache Commons Logging API]{.text-[var(--slidev-theme-primary)]}
# and bring default configurations for
# [java.util.logging, Log4j 2, Logback and SLF4J]{.text-[var(--slidev-theme-primary)]}
<br />
<br />
<br />
<div class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">
  <strong>💡</strong> Default: Logback
</div>

---
title: Customise logging
---
# Customize [your logging]{.text-[var(--slidev-theme-primary)]}

<br />
<br />

- When using Logback
  - Create a `logback.xml` or `logback-spring.xml` file inside `src/main/resources` directory
  - Follow the [Documentation](https://docs.spring.io/spring-boot/how-to/logging.html#howto.logging.logback)
- Configure logging in `application.properties` resp. `application.yaml` file
- If you do both, then configurations in `application.[properties|yaml]` have precedence.

<br />
<br />

::code-group

```properties [application.properties]
logging.level.org.springframework.web=debug
logging.level.org.hibernate=error
```

```yaml [application.yaml]
logging:
  level:
    org.springframework.web: "debug"
    org.hibernate: "error"
```

::
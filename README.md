# Social Media Web App

A server-rendered Spring Boot application for a small social feed. Users can register, sign in, publish and edit posts, search the feed, and interact through likes and replies.

## Stack

- Java 22 and Maven
- Spring Boot, Spring MVC, Spring Security, and Thymeleaf
- Spring Data JPA and MySQL

## Local Setup

Use JDK 22, Maven, and a local MySQL instance. The Maven module is in [`socialWeb`](socialWeb/pom.xml).

1. Create an empty MySQL database named `socialweb` and give a local development user access to it. Hibernate is configured to update the schema on startup.
2. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` in your shell using your local development settings. Use a URL such as `jdbc:mysql://localhost:3306/socialweb` for a local instance.
3. From the repository root, run:

   ```sh
   cd socialWeb
   mvn spring-boot:run
   ```

4. Open [the registration page on port 8080](http://localhost:8080/register), create a demo account, and sign in.

The current POM uses the `3.3.0-SNAPSHOT` Spring Boot parent. Maven needs access to a repository that still serves that snapshot. Use a disposable database and local credentials for the demo.

## Code Tour

| Area | Source |
| --- | --- |
| Registration, feed, search, likes, and replies | [HomeController](socialWeb/src/main/java/com/example/socialWeb/cotroller/HomeController.java) |
| Form login and authentication rules | [WebSecurityConfig](socialWeb/src/main/java/com/example/socialWeb/config/WebSecurityConfig.java) |
| View templates | [Thymeleaf templates](socialWeb/src/main/resources/templates) |
| JPA-backed data access | [Repository interfaces](socialWeb/src/main/java/com/example/socialWeb/reoasitory) |

## Tests

The repository includes a [Spring application-context smoke test](socialWeb/src/test/java/com/example/socialWeb/SocialWebApplicationTests.java). Run `mvn test` from `socialWeb` with the local database settings in place.

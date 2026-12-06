# Library REST API

Course project in DAT152 at HVL, autumn 2025, built on a starter project from the course. A REST API for a library with authors, books, users and orders, written in Java with Spring Boot and Spring Data JPA.

The repository has two versions of the API:

- `library-spring-ws-rest/` without security
- `library-spring-ws-rest-security-oauth/` secured with JWT and OAuth2 through Keycloak, with different permissions for admins and regular users

The original assignment text, including how to set up Keycloak, is in [ASSIGNMENT.md](ASSIGNMENT.md).

## Running it

Start Keycloak as described in the assignment, then:

```bash
cd library-spring-ws-rest-security-oauth
mvn spring-boot:run
```

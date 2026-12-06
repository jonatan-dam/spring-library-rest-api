# Library REST API

Course project in DAT152 at HVL, autumn 2025, built on a starter project from the course. A REST API for a library system with authors, books, users and book orders, written in Java with Spring Boot, Spring Data JPA and Spring Security.

## What it does

The API has endpoints for creating, reading, updating and deleting authors, books, users and orders. Users can have orders for books, orders have an expiry date, and orders can be listed by expiry date with pagination. Responses include HATEOAS links to related resources. Missing resources and failed updates are handled by a shared exception handler that returns proper HTTP error responses.

The repository has two versions of the application:

- `library-spring-ws-rest/` is the plain REST API without security.
- `library-spring-ws-rest-security-oauth/` adds security. Requests must carry a JWT, which is checked by a request filter, and the tokens are issued by Keycloak through OAuth2. Access is role-based, and admin-only endpoints are marked with `@PreAuthorize`.

Both versions have integration tests for the author, book, order and user endpoints, and the plain version also has repository tests.

## Running it

You need Java 17 and Maven. The secured version also needs a running Keycloak server with the realm and test users from `library-spring-ws-rest-security-oauth/keycloak/imports/`. The setup steps are in the original assignment text, [ASSIGNMENT.md](ASSIGNMENT.md).

```bash
cd library-spring-ws-rest-security-oauth
mvn spring-boot:run
```

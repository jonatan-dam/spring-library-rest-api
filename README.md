# Library REST API with JWT & OAuth2 security

A RESTful API for an e-library (authors, books, users, orders) built with Spring Boot and secured with JWT and OAuth2 using Keycloak. University group assignment (DAT152 Web Frameworks and Services, HVL, autumn 2025), built on a starter project from the course.

## What I implemented
- CRUD endpoints for authors, books, users and orders with Spring Data JPA, with HATEOAS links on responses
- Endpoint security with Spring Security: JWT validation and **role-based access control** (`@PreAuthorize`, admin vs. user)
- OAuth2 resource server setup against a Keycloak realm (realm and user imports included)
- Integration tests for the book, order and user endpoints

## Tech
Java 17 · Spring Boot · Spring Security · Spring Data JPA · Spring HATEOAS · jjwt · Keycloak · H2 · JUnit · Maven

## Project structure
| Folder | Contents |
|---|---|
| `library-spring-ws-rest/` | The REST API without security (task 1) |
| `library-spring-ws-rest-security-oauth/` | Same API secured with JWT/OAuth2 through Keycloak, with role-based access |

## Running
```bash
cd library-spring-ws-rest-security-oauth
# start Keycloak and import keycloak/imports/*.json first
./mvnw spring-boot:run
```

_Starter code and assignment by Tosin D. Oyetoyan (HVL). The original assignment text is in [ASSIGNMENT.md](ASSIGNMENT.md)._

# MovieInfo Backend

A Spring Boot movie management application with REST endpoints and a server-rendered web interface.

## Overview

MovieInfo manages movie, actor and director information. The application provides public browsing and authenticated workflows for managing records.

## Technology stack

- Java 17 and Spring Boot 3.4.2
- Spring MVC, Spring Security and Spring Data JPA
- PostgreSQL
- Thymeleaf and MapStruct
- Gradle, Node.js and Webpack
- Docker Compose for local databases

## Key features

- Movie, actor and director management
- REST endpoints for listing, searching and updating movie records
- Login and registration
- Role- and ownership-based authorization
- Server-rendered pages for browsing and managing records

## Architecture

API controllers expose HTTP endpoints while MVC controllers render web pages. The application uses domain entities and JPA persistence, with MapStruct for object mapping.

## Local setup

### Prerequisites

- JDK 17
- Docker with Docker Compose
- Node.js and npm for the frontend assets

Start the local database services from the repository root

```bash
docker compose up -d
```

Review `src/main/resources/application.properties` for database and application settings. Configure local credentials without committing them.

## Run

```bash
npm ci
./gradlew bootRun
```

The Gradle build invokes the npm build during resource processing. The npm build runs Webpack. The default application port in the checked-in properties is 8081.

On Windows, use `gradlew.bat bootRun`.

## Testing

```bash
./gradlew test
```

Review `src/test/resources/application-test.properties` and the Compose test database settings before running integration tests.

## Project structure

```text
src/main/java/       Application code and API/MVC controllers
src/main/resources/  Templates, static assets and configuration
src/test/            Tests and test configuration
build.gradle.kts     Gradle build and frontend build integration
package.json         Frontend scripts and dependencies
docker-compose.yml   Local PostgreSQL services
```

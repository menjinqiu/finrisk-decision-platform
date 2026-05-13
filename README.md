# FinRisk Decision Platform

A Java-based credit risk decision and data quality platform for SME lending.

This project simulates a backend platform for SME lending scenarios, focusing on credit risk decisioning, data quality validation, auditability and explainable rule-based workflows.
## Tech Stack

- Java 21
- Spring Boot 3.3.x
- Maven
- Spring Web
- Spring Validation
- Spring Data JPA
- PostgreSQL 16
- Flyway
- Lombok
- springdoc-openapi / Swagger UI
- JUnit 5

## Module Layout
The project currently follows a modular monolith structure to keep the architecture simple, maintainable and suitable for iterative backend development.

```text
com.jinqiu.finrisk
├── common
│   ├── api
│   ├── exception
│   └── validation
├── loan
│   ├── controller
│   ├── application
│   ├── domain
│   ├── infrastructure
│   └── dto
├── quality
├── risk
├── decision
└── audit
```

## Required Environment

- JDK 21
- Maven 3.9+
- Docker Desktop or Docker Engine with Docker Compose

## Start PostgreSQL

```bash
docker compose up -d
```

The local database uses:

- Host: `localhost`
- Port: `5432`
- Database: `finrisk`
- Username: `finrisk`
- Password: `finrisk`

## Run the Application

```bash
mvn spring-boot:run
```

Run the application with the local profile enabled:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

## Test the Health Endpoint

```bash
curl http://localhost:8080/api/health
```

Expected response:

```json
{"status":"OK"}
```

## Swagger UI

After the application starts, open:

```text
http://localhost:8080/swagger-ui/index.html
```

## Build and Test

```bash
mvn clean test
```

```bash
mvn clean package
```
The project currently contains a basic application context loading test to verify the Spring Boot initialization.


## Current Status

The current version focuses on project foundation setup, including Spring Boot initialization, PostgreSQL integration, Flyway configuration, Docker Compose setup and basic application health verification.

Business modules such as loan application processing, data quality validation and risk decisioning will be implemented incrementally in later iterations.

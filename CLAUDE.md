# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Multi-module Maven project for patient management. Java 21, Spring Boot 4.0.3.

## Architecture

- **Root POM** (`pom.xml`): Parent aggregator with `pom` packaging. Declares modules.
- **patient-service**: Spring Boot microservice module — REST API with JPA persistence and validation.
  - Base package: `com.pm.patient_service` (note: underscore, not hyphen)
  - Database: H2 (dev/test) and PostgreSQL (runtime) via Spring Data JPA
  - Entry point: `PatientServiceApplication.java`

## Build Commands

```bash
# Build entire project from root
./patient-service/mvnw clean install

# Build skipping tests
./patient-service/mvnw clean install -DskipTests

# Run patient-service
./patient-service/mvnw -pl patient-service spring-boot:run

# Run all tests
./patient-service/mvnw test

# Run a single test class
./patient-service/mvnw -pl patient-service test -Dtest=PatientServiceApplicationTests

# Run a single test method
./patient-service/mvnw -pl patient-service test -Dtest="PatientServiceApplicationTests#contextLoads"
```

Note: The Maven wrapper (`mvnw`/`mvnw.cmd`) lives inside `patient-service/`. Run from the repo root using the paths above, or `cd patient-service` and use `./mvnw` directly.

## Key Dependencies

- spring-boot-starter-webmvc (REST controllers)
- spring-boot-starter-data-jpa (JPA repositories)
- spring-boot-starter-validation (bean validation)
- spring-boot-h2console (H2 web console for dev)
- spring-boot-devtools (live reload)

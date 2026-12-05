<div align="center">

<img src="assets/banner.svg" alt="ShelfFlow — Book Catalogue REST API" width="100%">

![Type](https://img.shields.io/badge/Type-REST_API-FACC15?style=for-the-badge&labelColor=111111)
![Stack](https://img.shields.io/badge/Stack-Java_25_%7C_Spring_Boot_4.2-FACC15?style=for-the-badge&labelColor=111111)
![Status](https://img.shields.io/badge/Status-In_Development-FACC15?style=for-the-badge&labelColor=111111)

</div>

<img src="assets/divider.svg" alt="" width="100%">

## Overview

ShelfFlow is a guided backend learning project focused on building a small Spring Boot REST API for managing a book catalogue. Its purpose is to understand the complete request-response lifecycle, persistence and software delivery by implementing a narrow domain from the ground up.

The project is part of a structured backend training programme. Progress depends on demonstrated understanding and verified implementation, not elapsed time.

## Table of Contents

- [Overview](#overview)
- [Learning objectives](#learning-objectives)
- [Planned functionality](#planned-functionality)
- [Architecture](#architecture)
- [Target technology stack](#target-technology-stack)
- [Development and delivery](#development-and-delivery)
- [Project status](#project-status)

<img src="assets/divider.svg" alt="" width="100%">

## Learning objectives

- Understand HTTP contracts, request validation, response DTOs and error semantics.
- Explain Spring IoC, dependency injection and the responsibilities of each application layer.
- Implement business rules, JPA mappings, PostgreSQL persistence and reproducible schema migrations.
- Practise test-driven development through RED → GREEN → REFACTOR, including negative cases and integration tests against real PostgreSQL.
- Work with Git branches, issues, pull requests, code review and continuous integration.
- Package, secure and deploy the API, then verify its behaviour in a real cloud environment.

Production code and tests are written by the learner. Guidance supports understanding and review rather than supplying a complete implementation.

<img src="assets/divider.svg" alt="" width="100%">

## Planned functionality

The catalogue will manage books with a server-assigned ID, title, author, optional unique ISBN, optional publication year and availability status.

| Method | Endpoint | Intended behaviour |
| --- | --- | --- |
| POST | `/api/books` | Create a book; return 201 and a Location header. |
| GET | `/api/books/{id}` | Retrieve a book; return 404 if missing. |
| GET | `/api/books` | List books with pagination and deterministic sorting. |
| PUT | `/api/books/{id}` | Replace a book record. |
| DELETE | `/api/books/{id}` | Delete a book; return 204 on success. |

Invalid payloads will return 400 with safe error details; duplicate ISBN values will return 409. The scope excludes borrowing history, user management, payments, frontend development and microservices.

<img src="assets/divider.svg" alt="" width="100%">

## Architecture

The planned application uses a conventional layered design with explicit boundaries between the HTTP contract, domain logic and persistence.

```text
HTTP request
    ↓
Controller / Request DTO
    ↓
Mapper / Service
    ↓
Repository / JPA Entity
    ↓
PostgreSQL

Entity → Mapper → Response DTO → HTTP response
```

The public API will not expose persistence entities directly. Constructor injection, explicit mapping, input validation and database constraints will be used where appropriate.

## Target technology stack

| Area | Planned technology |
| --- | --- |
| Language and framework | Java 25, Spring Boot 4.2 |
| Web and persistence | Spring MVC, Spring Data JPA, Validation |
| Database and migrations | PostgreSQL, Flyway |
| Build | Maven Wrapper |
| Testing | JUnit, AssertJ, Mockito, Testcontainers |
| Delivery | Docker, Docker Compose, GitHub Actions |

Optional tooling, including OpenAPI documentation and static analysis, will be introduced only when justified and compatible.

<img src="assets/divider.svg" alt="" width="100%">

## Development and delivery

The project follows a sequence of evidence-based milestones:

1. Repository and application bootstrap, externalized configuration and database connectivity.
2. HTTP contract, DTOs and initial create/read behaviour.
3. Persistence invariants, Flyway migrations and PostgreSQL integration tests.
4. Update, delete, pagination and error semantics.
5. Docker packaging, CI, review and a verified zero-cost cloud deployment.
6. Independent change exercise and architecture review.

The cloud release is a required learning objective. Before exposure to the internet, the application must use HTTPS, externalized secrets, synthetic data and appropriate access controls for write operations. Deployment verification includes remote smoke tests, unauthorized-write tests, migration checks and redeployment or rollback.

<img src="assets/divider.svg" alt="" width="100%">

## Project status

**In development.** This README describes the intended learning scope, not a completed release. The endpoints, technology stack and cloud deployment listed above are targets; their implementation and verification will be documented as the project progresses.

Installation instructions, reproducible usage examples and deployment links will be added when they have been verified.

<div align="center">

**ShelfFlow** · Learn · Build · Verify

</div>

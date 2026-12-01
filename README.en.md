<div align="center">

# Industrial Production Optimizer

**Industrial production planning with Java and Angular**

[Português](README.md) | [English](README.en.md)

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.0-6DB33F?logo=springboot)
![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)

</div>

## Overview

A full-stack application for managing raw materials, products and product compositions, and calculating production plans that maximize total sales value within available inventory constraints.

## Features

- Raw material and product CRUD.
- Product composition management and business validation.
- Production plan calculation, total sales value and remaining inventory.
- Angular dashboard and REST API integration.

## Technology stack

| Backend | Frontend |
| --- | --- |
| Java 21, Spring Boot 4.1.0 | Angular 21, TypeScript 5.9 |
| Spring MVC, Spring Data JPA, Bean Validation | Angular Router, Reactive Forms, HTTP Client, RxJS |
| PostgreSQL, Flyway | Angular CLI, Vitest |
| Maven, SpringDoc OpenAPI 3.0.3, JUnit, Mockito | npm |

## Architecture

```mermaid
flowchart LR
    U[User] --> F[Angular]
    F -->|HTTP / JSON| C[Spring MVC Controllers]
    C --> S[Services]
    S --> R[Spring Data JPA]
    R --> D[(PostgreSQL)]
    M[Flyway] --> D
```

The API separates controllers, services, DTOs, entities and repositories. The frontend has routes for the dashboard, raw materials, products and production planning.

## Optimization strategy

The `ProductionOptimizationService` uses recursive enumeration of integer quantities with feasibility pruning. It calculates individual product bounds, rejects partial combinations exceeding stock, and compares total sales values using `BigDecimal`. Ties favor the greater number of units. The calculation runs in a read-only transaction and does not change stock.

For example, with 10 units of wood, a product priced at BRL 1,000 requires 10 units while a product priced at BRL 600 requires 5. The existing unit test expects two units of the second product, yielding BRL 1,200.

The search space can grow rapidly with product counts and quantity bounds. No scalability benchmark was performed for this documentation. The objective is sales value, not net profit.

## Project structure

```text
industrial-production-optimizer/
├── backend/      # Spring Boot REST API
├── frontend/     # Angular application
├── README.md
└── README.en.md
```

## Local setup

Prerequisites: Java 21, PostgreSQL, Maven wrapper, Node.js compatible with Angular 21 (package declares >=20.19.0), and npm.

Create a PostgreSQL database named `industrial_production_optimizer`. Configure the ignored local file `backend/src/main/resources/application-local.properties` with your own development credentials:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/industrial_production_optimizer
spring.datasource.username=postgres
spring.datasource.password=YOUR_LOCAL_PASSWORD
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
server.port=8080
```

Never commit real credentials.

Backend (Linux/macOS):

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell, use ` .\\mvnw.cmd spring-boot:run` from the backend directory.

Frontend (separate terminal):

```bash
cd frontend
npm ci
npm start
```

- Frontend: http://localhost:4200
- API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI: http://localhost:8080/v3/api-docs

## REST API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET / POST | /api/raw-materials | List / create raw materials |
| GET / PUT / DELETE | /api/raw-materials/{id} | Read / update / delete raw material |
| GET / POST | /api/products | List / create products |
| GET / PUT / DELETE | /api/products/{id} | Read / update / delete product |
| POST | /api/production-plans/calculate | Calculate plan (no request body) |

See the [Portuguese README](README.md#exemplo-de-produto) for sample JSON payloads. Raw materials linked to products cannot be deleted, according to the existing project documentation.

## Testing

From the backend directory, run `./mvnw test` (Windows: ` .\\mvnw.cmd test`).

The inspected `ProductionOptimizationServiceTest` contains four scenarios: successful calculation, highest sales value, no products and insufficient stock. These tests were inspected but not executed during this documentation review.

Frontend commands from the frontend directory:

```bash
npm ci
npm run build
npm test -- --watch=false
```

Validate these commands in your local environment.

## Limitations and next steps

- Production planning is a simulation, not inventory execution.
- Authentication and production readiness have not been verified.
- Proposed improvements: CI for builds and tests, optimization benchmarks, security review and actual interface screenshots.
- Use synthetic data and local credentials for demonstrations.

## Author

[Wastênio da Silva Rocha](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)

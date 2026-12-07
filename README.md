# 🏠 Home Insurance Company (`insurance-company`)

> DDD & CQRS Spring Boot REST API for a home insurance company with fraud detection and full GitHub Actions CI/CD pipelines.

[![PR: Build, Test & Analysis](https://github.com/marcosDLCS/urjc-mca-ci-delivery/actions/workflows/pull-request.yaml/badge.svg)](https://github.com/marcosDLCS/urjc-mca-ci-delivery/actions/workflows/pull-request.yaml)
[![Java](https://img.shields.io/badge/Java-27-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Version](https://img.shields.io/badge/version-16.0.0-blue.svg)](pom.xml)
[![Build](https://img.shields.io/badge/Build-Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Code Style: Google Java Format](https://img.shields.io/badge/Code%20Style-Google%20Java%20Format-4285F4?style=flat)](https://github.com/google/google-java-format)

`insurance-company` is a Spring Boot REST service originally built for **Module IV (Continuous Integration & Delivery)** of the **URJC Master in Cloud Apps**. It models a home insurance company following **Domain-Driven Design (DDD)** and **CQRS** principles, paired with automated GitHub Actions pipelines for pull-request verification, nightly quality & security analysis, and release packaging.

📚 **Project Resources:** [CI/CD Documentation (PDF)](resources/docs/DOCUMENTATION.pdf) · [Postman Collection](resources/api/api.postman_collection) · [GitHub Workflows](.github/workflows)

---

## ✨ Key Features

- **🧱 DDD & CQRS Architecture:** Cleanly separates write commands and read queries across three bounded modules (`clients`, `insurances`, and `incidences`) with domain entities, value objects, MapStruct mappers, and PostgreSQL persistence.
- **🕵️ Fraud Detection Engine:** Evaluates incoming claims using a pluggable strategy (`BasicIncidenceStatusCalculator`) that detects potential fraud based on prior claim history and policy coverages.
- **🔄 Automated CI/CD Pipelines:** Includes dedicated GitHub Actions workflows for PR fast feedback (unit & slice tests + JaCoCo), nightly full verification (Testcontainers, OWASP Dependency-Check, PIT mutation testing), and release packaging.
- **🐳 Testcontainers E2E Testing:** Runs end-to-end integration tests against ephemeral PostgreSQL containers using Testcontainers and REST Assured.
- **📖 OpenAPI & Postman Support:** Exposes interactive Swagger UI documentation via `springdoc-openapi` and ships a ready-to-import Postman collection (`resources/api/api.postman_collection`).
- **🛡️ Code Quality & Security Tooling:** Enforces Spotless formatting (`google-java-format`), JaCoCo coverage reporting, OWASP vulnerability scanning, and PITest mutation coverage.

---

## 🏛️ Domain & Business Rules

The application manages **clients**, their **home insurance policies** with selected **coverages**, and reported **incidences** (claims).

### Coverages & Supported Incidence Types

| Coverage | Covered Incidence Types |
| :--- | :--- |
| `WINDOWS_COVERAGE` | `FLOOD`, `EARTHQUAKE` |
| `ELECTRONIC_DEVICES_COVERAGE` | `DEEP_ASTEROID_IMPACT`, `TSUNAMI` |
| `FACADE_COVERAGE` | `TORNADO`, `ACCIDENT` |

### Fraud Detection & Incidence Statuses

Every newly reported incidence is automatically assigned one of three `IncidenceStatus` values:

1. **`SUSPICION_OF_FRAUD`:** Flagged when the associated insurance already has **at least 2 prior incidences** whose combined cost **exceeds 1,000** (amounts are summed directly without currency conversion), allowing the insurer to assign a senior adjuster.
2. **`NOT_COVERED`:** Assigned when the policy does not include a coverage matching the reported `IncidenceType`.
3. **`ACCEPTED`:** Assigned when fraud is not suspected and the policy covers the reported `IncidenceType`.

### Validation & Error Handling

- **Unique House Registry:** Creating multiple insurance policies for a house with the same registry identifier is rejected.
- **Domain Error Responses:** Invalid commands or violated domain invariants return **`400 Bad Request`** with the conflict reason; missing resources return **`404 Not Found`**.
- **No Auth Layer:** Authentication and role separation (client vs. admin) are intentionally omitted per the domain specification.

---

## ⚡ Quick Start

### 1. Prerequisites
- **Java 27** (Temurin recommended)
- **Apache Maven**
- **PostgreSQL** (for running the application locally)
- **Docker** (for Testcontainers integration tests)

### 2. Clone & Build
```bash
git clone https://github.com/marcosDLCS/urjc-mca-ci-delivery.git
cd urjc-mca-ci-delivery
mvn clean package -Dtest='es.urjc.cloudapps.insurancecompany.unit.**'
```

### 3. Run Locally
Start a PostgreSQL instance matching `src/main/resources/application.properties` (database `insurance_company`, user `urjc`, password `12345678`) and initialize the schema and seed data from [`src/test/resources/schema.sql`](src/test/resources/schema.sql):

```bash
docker run -d --name insurance-postgres \
  -e POSTGRES_DB=insurance_company \
  -e POSTGRES_USER=urjc \
  -e POSTGRES_PASSWORD=12345678 \
  -p 5432:5432 \
  postgres:latest

psql postgresql://urjc:12345678@localhost:5432/insurance_company -f src/test/resources/schema.sql

mvn spring-boot:run
```

### 4. Explore the API
Once running, interact with the service via:
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`
- **Postman:** Import [`resources/api/api.postman_collection`](resources/api/api.postman_collection)

> **Note:** Create resources in order: **1) Clients → 2) Insurances → 3) Incidences**.

---

## 📡 REST API Endpoints

| Resource | Method | Path | Description | Status Codes |
| :--- | :--- | :--- | :--- | :--- |
| **Clients** | `POST` | `/clients` | Create a new client | `202 Accepted`, `400 Bad Request` |
| **Clients** | `GET` | `/clients` | List all clients | `200 OK` |
| **Clients** | `GET` | `/clients/{id}` | Retrieve a client by ID | `200 OK`, `404 Not Found` |
| **Insurances** | `POST` | `/insurances` | Create a home insurance policy | `202 Accepted`, `400 Bad Request` |
| **Insurances** | `GET` | `/insurances` | List all insurance policies | `200 OK` |
| **Insurances** | `GET` | `/insurances/{id}` | Retrieve an insurance policy by ID | `200 OK`, `404 Not Found` |
| **Incidences** | `POST` | `/incidences` | Report an incidence and compute status | `202 Accepted`, `400 Bad Request` |
| **Incidences** | `GET` | `/incidences` | List all incidences | `200 OK` |
| **Incidences** | `GET` | `/incidences/{id}` | Retrieve an incidence by ID | `200 OK`, `404 Not Found` |

---

## 🔄 CI/CD Pipelines

| Workflow | File | Trigger | Tasks & Artifacts |
| :--- | :--- | :--- | :--- |
| **PR: Build, Test & Analysis** | [`pull-request.yaml`](.github/workflows/pull-request.yaml) | `pull_request` | Builds with Maven, runs unit & slice tests (`unit.**`), uploads `jacoco.exec` and `jacoco.xml` |
| **Nightly** | [`nightly.yaml`](.github/workflows/nightly.yaml) | Daily cron (`03:01 UTC`) | Sets `<version>.<sha>-SNAPSHOT`, runs `mvn clean verify` (all tests), OWASP Dependency-Check, and PIT mutation testing; uploads JaCoCo, OWASP HTML, and PIT XML reports |
| **Release** | [`release.yaml`](.github/workflows/release.yaml) | Published GitHub Release (`master`) | Sets `<version>-RELEASE`, runs `mvn clean verify` (all tests), uploads JaCoCo reports |

---

## 🧪 Testing & Code Quality

```bash
# Run fast unit and slice tests (same command as the PR workflow)
mvn -B clean package -f pom.xml -Dtest='es.urjc.cloudapps.insurancecompany.unit.**'

# Run all unit and Testcontainers PostgreSQL integration tests
mvn -B clean verify -f pom.xml

# Check or apply Spotless (Google Java Format) code style
mvn spotless:check
mvn spotless:apply

# Run OWASP Dependency-Check vulnerability scan
mvn -B dependency-check:check -f pom.xml

# Run PIT mutation testing
mvn -B org.pitest:pitest-maven:mutationCoverage -f pom.xml
```

---

## 📁 Project Structure

```text
.
├── .github/workflows/          # PR, Nightly, and Release GitHub Actions workflows
├── resources/
│   ├── api/                    # Postman collection (api.postman_collection)
│   └── docs/                   # CI/CD practice documentation (DOCUMENTATION.pdf)
├── src/
│   ├── main/java/es/urjc/cloudapps/insurancecompany/
│   │   ├── clients/            # Client domain, CQRS handlers, HTTP controllers, JPA adapters
│   │   ├── insurances/         # Insurance & coverage domain, CQRS handlers, HTTP/JPA layers
│   │   ├── incidences/         # Incidence domain, fraud detection strategy, HTTP/JPA layers
│   │   └── shared/             # Shared value objects (Address, Uuid) & exception handler
│   ├── main/resources/         # Application properties
│   ├── test/java/es/urjc/cloudapps/insurancecompany/
│   │   ├── unit/               # Domain & WebMvc slice unit tests
│   │   └── integration/        # End-to-end REST Assured + Testcontainers tests
│   └── test/resources/         # Test properties & PostgreSQL schema/seed script
└── pom.xml                     # Maven build, dependencies, and quality plugins
```

---

## 🎓 Academic Context

This repository implements the **Continuous Integration & Delivery** assignment for the **URJC Master in Cloud Apps** (Module IV). The goal was to design and document a branching model and automated CI/CD pipeline for an existing software project with unit tests, end-to-end system tests, and an external database, covering:

- Frequent execution of unit and slice tests on every pull request
- Daily execution of full system/integration tests and security/mutation checks
- Nightly development snapshot builds and artifact archival
- Stable release packaging on published releases

The full architectural and workflow documentation (branching assumptions, job triggers, diagrams, and configuration details) is available in [`resources/docs/DOCUMENTATION.pdf`](resources/docs/DOCUMENTATION.pdf).

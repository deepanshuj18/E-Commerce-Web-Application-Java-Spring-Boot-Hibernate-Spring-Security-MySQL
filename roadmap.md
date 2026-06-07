# Project Roadmap

Purpose:
- Make the project production-minded and follow industry best practices.
- Serve as a practical demonstration of real-world backend engineering and system design.

Status model:
- Planned: approved idea, not started.
- In Progress: active work.
- Completed: implemented and documented.

---

## North Star

By the end of this roadmap, this repository should be:
- Easy to run locally in minutes.
- Structured like a professional Java backend project.
- Feature-complete enough to demonstrate full e-commerce workflows.
- Rich in system design and scalability concepts for learning and interviews.

---

## Guiding Principles

- Keep the current stack direction: Spring Boot + server-rendered views (JSP).
- Prefer incremental modernization over big-bang rewrites.
- Every feature must include test coverage and docs updates.
- Optimize for maintainability and clean code practices.

---

## What We Will Not Do

- Rewrite to another backend framework (for example Quarkus or Micronaut).
- Replace the current JSP-based UI with a React/Vue rewrite as part of this roadmap.

Reason:
- The goal is to evolve this codebase, not restart from scratch.

---

## Phase 1 - Solid Foundation

Goal: Make this a trustworthy, runnable, and maintainable project.

### 1.1 Correctness and Stability

- Triage and fix high-impact bugs.
- Standardize error handling for controller and service layers.
- Remove dead code and inconsistent naming in core modules.

### 1.2 Developer Experience and Setup

- Docker Compose local setup (app + MySQL) with one command startup.
- GitHub Actions pipeline running `mvn clean verify` on every push.
- Add Checkstyle and enforce it in build and CI.
- Add profiles for dev, test, prod with clean configuration split.

### 1.3 Platform Modernization

- Upgrade to Java 17 and Spring Boot 3.x.
- Migrate `javax.*` imports to `jakarta.*` as required.
- Verify Hibernate, security, and plugin compatibility post-migration.

### 1.4 Testing and Quality Gates

- Unit tests for all service classes using JUnit 5 + Mockito.
- Controller integration tests using `@WebMvcTest`.
- Add JaCoCo report and README coverage badge.
- DAO tests with Testcontainers MySQL for CI portability.

### 1.5 Phase 1 Definition of Done

- App can be run locally with docs and docker-compose.
- Automated build and test checks execute successfully.
- Core modules have meaningful baseline unit/integration coverage.

---

## Phase 2 - Complete E-Commerce Domain

Goal: Move from a skeleton to a complete and coherent e-commerce flow.

### 2.1 Cart and Checkout

- Complete cart lifecycle (add, update, remove, clear).
- Implement checkout flow with order placement and confirmation.
- Introduce order states (created, paid, failed, shipped, delivered, canceled).

### 2.2 Architecture Improvements

- Global exception handler for API and controller exceptions.
- Pagination and sorting for product and customer listings.
- Database migrations with Flyway.
- Structured logging with SLF4J and consistent log levels.

### 2.3 Product Enhancements

- Real image upload (multipart) with local storage abstraction and cloud-ready design.
- Product search by name and category (DB-level first).
- Stock status and disabled add-to-cart for quantity 0.

### 2.4 User and Security Enhancements

- Password reset with time-bound token.
- Email verification on registration.
- Remember-me login support.
- Multiple addresses per user and delivery selection.

### 2.5 API Documentation

- OpenAPI 3 / Swagger UI integration and endpoint docs generation.

### 2.6 Phase 2 Definition of Done

- End-to-end purchase flow works from product browse to order creation.
- Error handling and pagination are implemented in major flows.
- Migrations are source-controlled and repeatable.

---

## Phase 3 - Industry Standards and Scalability Patterns

Goal: Implement production-grade concepts used in large-scale Java systems.

### 3.1 Performance and Caching

- Add key DB indexes and document query plans for hot paths.
- Introduce Redis caching for read-heavy endpoints.
- Tune connection pool and benchmark critical endpoints.

### 3.2 Concurrency Control

- Optimistic locking for inventory update races.
- Pessimistic locking demo and tradeoff documentation.

### 3.3 Search and Filtering

- Integrate Elasticsearch for full-text product search.
- Keep SQL search as fallback mode for local environments.

### 3.4 Probabilistic Filtering

- Bloom filter for fast existence pre-checks (user/product scenarios).

### 3.5 Design Patterns in Real Features

- Strategy pattern for payment options (COD, mock card, mock UPI).
- Factory pattern for discount and coupon calculations.

### 3.6 Observability and Operations

- Spring Boot Actuator endpoints (health, metrics, info).
- Prometheus + Grafana setup with docker-compose profile and sample dashboard.
- JSON structured logging with Logback.

### 3.7 Phase 3 Definition of Done

- At least one documented concurrency strategy in inventory path.
- Search supports both database fallback and Elasticsearch mode.
- Operational metrics are available and graphable.

---

## Phase 4 - Microservices and System Design Evolution

Goal: Explain and prototype decomposition paths without breaking the monolith learning path.

### 4.1 Service Decomposition Guide

- Write a decomposition plan for user, product, order, notification services.
- Document tradeoffs between monolith and microservices.

### 4.2 Event-Driven Flows

- Introduce Kafka-based order events and subscribers.
- Demonstrate eventual consistency and retry patterns.

### 4.3 Phase 4 Definition of Done

- Architecture docs clearly show boundaries and communication patterns.
- At least one event-driven business workflow is implemented and tested.

---

## Current Active Priorities

Top priorities right now:
1. Docker Compose local setup.
2. GitHub Actions CI pipeline.
3. Baseline tests for services and controllers.
4. Spring Boot 3 / Java 17 migration plan and spike.

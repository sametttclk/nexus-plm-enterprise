# Nexus PLM Enterprise (`nexus-plm-enterprise`)

> **Status:** Phase 0 — Pre-Coding Architecture & Engineering Specification  
> **Domain:** Aerospace, Defense, and Automotive Product Lifecycle Management (PLM)  
> **Core Capabilities:** Multi-Level EBOM/MBOM Management, State-Machine-Governed ECR/ECO/ECN Workflows, 3D CAD Revision Visualization, and Hybrid REST + Legacy SOAP/WSDL ERP Integration.

---

## 1. Engineering Overview

**Nexus PLM Enterprise** is a mission-critical Product Lifecycle Management platform engineered for regulated manufacturing environments (AS9100 / ISO 10007 / CMII aligned). It establishes a single authoritative source of truth across the digital thread—from initial engineering design (*as-designed* **EBOM**) through plant-specific manufacturing planning (*as-planned* **MBOM**), governed by deterministic change control (**ECR → ECO → ECN**) and synchronized reliably with legacy enterprise resource planning (**ERP**) systems.

### Key Architectural Highlights
* **Pure Hexagonal Core (Java 21):** Framework-agnostic domain model leveraging Java 21 `record`s, `sealed interface`s, and exhaustive Pattern Matching to enforce PLM invariants (DAG cycle prevention, immutable `RELEASED` revisions, and change-order gating) at compile and runtime.
* **Deterministic Change Control:** **Spring State Machine** governs the full ECR/ECO/ECN lifecycle with formal Guards, Change Control Board (CCB) quorum enforcement, and auditable transition history.
* **High-Performance Tree Traversal & Caching:** Multi-level BOM explosion and where-used queries run in a single round-trip via **PostgreSQL 16 Recursive CTEs** with built-in cycle guards, accelerated by **Redis** cache-aside trees with event-driven invalidation.
* **Hybrid Enterprise Integration:** **OpenAPI 3.0** REST APIs serve modern web portals and downstream microservices, while **Apache CXF** provides contract-first **SOAP 1.2 / WSDL / WS-Security** integration with legacy ERP platforms backed by a Transactional Outbox and fault-compensation pipeline.
* **Interactive 3D CAD Portal:** **React 18 + TypeScript + Three.js / React Three Fiber** renders lightweight GLTF/STEP-derived 3D assemblies with BOM-node synchronization and real-time exploded views.

---

## 2. High-Level System Architecture

```mermaid
flowchart LR
    subgraph Clients["Presentation & Consumers"]
        Portal["PLM Web Portal<br/>(React 18, TS, R3F 3D Viewer)"]
        ExtAPI["External Engineering Tools<br/>(CAD / PDM Clients)"]
    end

    subgraph Backend["Nexus PLM Backend (Java 21 / Spring Boot 3.x)"]
        direction TB
        RestAdapter["plm-adapters-rest<br/>(OpenAPI 3.0, JWT/RBAC)"]
        AppLayer["plm-application<br/>(Use Cases, Spring State Machine, Outbox)"]
        DomainCore["plm-domain<br/>(Pure Java 21 Aggregates & Ports)"]
        PersistAdapter["plm-adapters-persistence<br/>(PostgreSQL 16 CTE, Liquibase, Redis)"]
        SoapAdapter["plm-adapters-soap<br/>(Apache CXF, WSDL, WS-Security)"]

        RestAdapter --> AppLayer
        AppLayer --> DomainCore
        AppLayer --> PersistAdapter
        AppLayer --> SoapAdapter
        PersistAdapter -. implements .-> DomainCore
        SoapAdapter -. implements .-> DomainCore
    end

    subgraph Infra["Data & Enterprise Ecosystem"]
        PG[("PostgreSQL 16<br/>Recursive CTE BOM & Audit")]
        Redis[("Redis 7<br/>BOM Tree TTL Cache")]
        LegacyERP["Legacy ERP System<br/>(SOAP / WSDL / WS-Security)"]
    end

    Portal -->|HTTPS / REST JSON| RestAdapter
    ExtAPI -->|HTTPS / REST JSON| RestAdapter
    PersistAdapter --> PG
    PersistAdapter --> Redis
    SoapAdapter -->|SOAP + WS-Security| LegacyERP
```

---

## 3. EBOM to MBOM Transformation & ERP Release Flow

Engineering teams design by functional subsystems (**EBOM**), whereas manufacturing plants assemble by workstation sequence, phantom kits, and make/buy boundaries (**MBOM**). Nexus PLM enforces strict ECO gating and full node-level traceability throughout this transformation:

```mermaid
flowchart TD
    E1["EBOM (As-Designed)<br/>Part Rev A [RELEASED]"] --> E2["Create ECR<br/>(Engineering Change Request)"]
    E2 --> E3{"CCB Impact &<br/>Approval Gate<br/>(Spring State Machine)"}
    E3 -->|Rejected| E4["ECO REJECTED<br/>(No MBOM Mutation Allowed)"]
    E3 -->|Approved -> ECO APPROVED| E5["EBOM -> MBOM Transformation<br/>(Re-group Assemblies, Phantom Kits,<br/>Plant Routing & Effectivity)"]
    E5 --> E6{"DAG Cycle &<br/>Reconciliation Check"}
    E6 -->|Cycle / Unconsumed EBOM Part| E7["Validation Blocked<br/>(RFC 7807 ProblemDetail)"]
    E6 -->|Valid & Reconciled| E8["MBOM Rev B [RELEASED]<br/>+ ECN Broadcast"]
    E8 --> E9["Redis BOM Cache Invalidation<br/>+ Transactional Outbox Write"]
    E9 --> E10["Apache CXF SOAP Client<br/>PublishMbomRelease (WS-Security)"]
    E10 -->|ACK| E11["ERP Sync CONFIRMED"]
    E10 -->|SOAP Fault / Timeout| E12["Retry / Circuit Breaker /<br/>Compensation Workflow"]
```

---

## 4. Technology Stack & Architectural Rationale

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Core Language** | **Java 21 (LTS)** | `record`s, `sealed interface`s, and Pattern Matching express strict PLM state algebraic types cleanly with high throughput and long-term enterprise support. |
| **Application Framework** | **Spring Boot 3.x** | Mature enterprise ecosystem, native RFC 7807 `ProblemDetail` support, observability (Micrometer/Actuator), and seamless integration with Security and State Machine. |
| **Architecture Pattern** | **Hexagonal Architecture (Ports & Adapters)** | Isolates core BOM/ECO domain logic (`plm-domain`) from persistence, REST, and legacy SOAP protocols, ensuring high testability and adapter substitutability. |
| **Workflow Engine** | **Spring State Machine** | Guarantees deterministic ECR/ECO/ECN transitions with explicit Guards, Actions, and persisted audit trails required in AS9100/defense manufacturing. |
| **Legacy ERP Integration** | **Apache CXF (SOAP / WSDL / WS-Security)** | Industry-standard JAX-WS/WSS4J stack for contract-first WSDL code generation, WS-Security (`Timestamp`, `UsernameToken`, X.509 signatures), and interceptors. |
| **REST API Contract** | **OpenAPI 3.0 / Swagger** | Enables machine-readable API contracts, interactive documentation, and automated TypeScript client generation for `plm-portal`. |
| **Primary Database** | **PostgreSQL 16 (Recursive CTE)** | Native `WITH RECURSIVE` with `CYCLE` detection solves deep multi-level BOM explosions and where-used traversals accurately in a single SQL query. |
| **Schema Governance** | **Liquibase** | Versioned, auditable, rollback-capable DDL/DML migrations with checksum verification across dev, CI, and regulated production environments. |
| **Distributed Cache** | **Redis 7** | Sub-millisecond TTL caching of hot exploded BOM trees and revision graphs, paired with domain-event-driven cache invalidation. |
| **Frontend Portal** | **React 18, TypeScript, Tailwind CSS** | Strongly typed component architecture for complex split-tree EBOM/MBOM comparisons and change-order dashboards. |
| **3D CAD Visualization** | **Three.js / React Three Fiber** | Declarative WebGL rendering of GLTF/STEP-converted assemblies supporting mesh highlighting, cross-sectioning, and dynamic exploded views. |
| **Testing & Quality** | **JUnit 5, Mockito, Testcontainers, JaCoCo, SonarQube** | Real PostgreSQL 16 and Redis containers validate Recursive CTEs and caching; JaCoCo and SonarQube enforce strict quality gates ($\ge 85\%$ line coverage, 0 critical issues). |
| **Container Runtime** | **Docker Compose** | Reproducible one-command local environment bundling PostgreSQL 16, Redis, Mock Legacy ERP SOAP service, SonarQube, Backend, and Frontend. |

---

## 5. Docker Compose Quick Start

> **Phase 0 Notice:** This repository currently contains the Phase 0 engineering specifications only. Implementation files under `backend/`, `frontend/`, and `infra/` will be delivered incrementally across Phases 1–5 as defined in [PROJECT.md](PROJECT.md).

Once Phase 1+ services are bootstrapped under `infra/docker-compose.yml`, the full stack starts with:

```bash
# 1. Clone the repository
git clone https://github.com/sametttclk/nexus-plm-enterprise.git
cd nexus-plm-enterprise

# 2. Configure local environment variables
cp infra/.env.example infra/.env

# 3. Start core infrastructure (PostgreSQL 16, Redis 7, Mock ERP SOAP, SonarQube)
docker compose -f infra/docker-compose.yml up -d postgres redis mock-erp-soap

# 4. (Optional) Start the full stack including Backend API and 3D PLM Portal
docker compose -f infra/docker-compose.yml --profile full up -d --build
```

### Planned Local Service Endpoints

| Service | URL / Port | Purpose |
| :--- | :--- | :--- |
| **PLM Web Portal (3D CAD & BOM UI)** | `http://localhost:3000` | React 18 + React Three Fiber UI |
| **PLM Backend REST API** | `http://localhost:8080/api/v1` | Core PLM REST endpoints |
| **OpenAPI / Swagger UI** | `http://localhost:8080/swagger-ui.html` | Interactive OpenAPI 3.0 contract |
| **Apache CXF SOAP Endpoint (WSDL)** | `http://localhost:8080/ws/erp-mbom-sync?wsdl` | Published WSDL service descriptor |
| **Mock Legacy ERP (SOAP Simulator)** | `http://localhost:8095/erp/ErpMbomSyncService?wsdl` | Fault-injectable legacy ERP test double |
| **PostgreSQL 16** | `localhost:5432` (`nexus_plm`) | Primary relational BOM & ECO store |
| **Redis 7** | `localhost:6379` | BOM tree & revision cache |
| **SonarQube Quality Gate** | `http://localhost:9000` | Static analysis & JaCoCo coverage |

### Verification Commands (Planned)

```bash
# Run unit tests + Testcontainers integration tests + JaCoCo coverage
mvn -f backend/pom.xml clean verify

# Run SonarQube quality gate analysis
mvn -f backend/pom.xml sonar:sonar -Dsonar.host.url=http://localhost:9000

# Run frontend typecheck and unit tests
npm --prefix frontend/plm-portal run test
```

---

## 6. Specification & Architecture Documentation

| Document | Description |
| :--- | :--- |
| [PROJECT.md](PROJECT.md) | AI Agent engineering guardrails, monorepo structure, and Phases 1–5 delivery roadmap. |
| [ARCHITECTURE.md](ARCHITECTURE.md) | C4 diagrams, Hexagonal dependency rules, BOM/ECO State Machine, PostgreSQL/Liquibase schema, Redis caching, and REST/SOAP WSDL contracts. |
| [V_MODEL_TEST_PLAN.md](V_MODEL_TEST_PLAN.md) | System requirements (`SYS-REQ-01..10`), Requirements Traceability Matrix (RTM), critical test scenarios, and SonarQube/JaCoCo quality gates. |

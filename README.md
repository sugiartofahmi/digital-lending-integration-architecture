# Digital Lending Integration Architecture

Architecture notes, engineering spec, ADRs, and OpenAPI 3.1 contract for integrating a digital lending platform with a Core Banking System.

The main constraint here is keeping client channels (mobile, web, or partner apps) decoupled from Core Banking. Core Banking systems usually run on strict throughput limits and older protocols like SOAP or XML, so letting clients hit them directly creates tight coupling and makes it easy for a core slowdown to take down customer-facing flows.

Instead of a single monolith, the integration layer follows a Service-Oriented Architecture (SOA) split into:

- An Edge WAF and API Gateway in front of all client traffic, routing requests by path.
- Four focused backend services (Customer & Verification, Product & Eligibility, Loan Application, and Disbursement) serving fast client responses from local storage and cache.
- A Service Worker backed by a Transactional Outbox and RabbitMQ connecting all domain services to Core Banking asynchronously. Since Core Banking owns the master data and ledger, syncing profiles, product rates, verification checks, and disbursements happens in the background rather than blocking client requests.
- Kibana for centralized log tracing (`X-Correlation-ID`) and Jenkins to validate OpenAPI contracts before deployment.

## Architecture Overview

```mermaid
flowchart TB
    Clients["Clients (Mobile / Web / Partner)"] --> Edge["Edge WAF & Bot Protection"]
    Edge --> Gateway["Ingress & API Gateway"]

    subgraph SOA["SOA Integration Layer (People · Platform · Process · Practice)"]
        direction TB
        subgraph DomainServices["Backend Domain Services"]
            direction LR
            Customer["Customer & Verification Service"]
            Product["Product & Eligibility Service"]
            Application["Loan Application Service"]
            Disbursement["Disbursement Service"]
        end

        subgraph AsyncLayer["Async Processing"]
            direction LR
            Outbox["Transactional Outbox"]
            MQ["RabbitMQ"]
            Worker["Service Worker"]
            Outbox --> MQ --> Worker
        end

        DomainServices -->|"Outbox Events"| Outbox
        Worker -->|"Payout & Inquiry"| Disbursement
        Worker -.->|"Update Status"| DomainServices
    end

    Gateway -->|"/customers/*"| Customer
    Gateway -->|"/loans/simulations"| Product
    Gateway -->|"/loans/applications"| Application
    Gateway -->|"/disbursements/callback"| Disbursement
    Disbursement -->|"mTLS + Protocol Translation"| Core["Core Banking System"]

    subgraph PlatformGov["Platform & Governance"]
        direction LR
        OpenAPI["OpenAPI 3.1 Contract"]
        Kibana["Kibana (Logs & Audit)"]
        Jenkins["Jenkins (CI/CD Gates)"]
    end

    OpenAPI -.->|"validates"| Gateway
    SOA -.->|"X-Correlation-ID logs"| Kibana
    Jenkins -.->|"lint, test & deploy"| SOA
```

## Documents

| File | Description |
| :--- | :--- |
| [`docs/engineering-spec.md`](docs/engineering-spec.md) | System architecture, sync/async flows, data mapping, error handling, and operations |
| [`docs/web-protection.md`](docs/web-protection.md) | Perimeter security, Ingress vs API Gateway, rate limiting, and request signing |
| [`docs/adr/`](docs/adr/README.md) | Architecture Decision Records covering key technical trade-offs |
| [`specs/openapi.yaml`](specs/openapi.yaml) | OpenAPI 3.1.0 contract for simulation, application intake, status check, and disbursement callback |
| [`examples/`](examples/) | Sample JSON requests, responses, callbacks, and error payloads |

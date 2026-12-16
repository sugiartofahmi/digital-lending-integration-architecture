# Architecture Decision Records

Format: [MADR](https://adr.github.io/madr/) lite. One file per decision, never edit history; supersede via a new ADR.

## Filename convention

`NNNN-kebab-case-title.md` where `NNNN` is a 4-digit zero-padded monotonic counter.

## Status lifecycle

`Proposed` -> `Accepted` -> `Deprecated` | `Superseded by ADR-NNNN`

## Index

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [0001](0001-soa-domain-services-and-route-based-gateway.md) | SOA domain services and route-based API Gateway | Accepted | 2026-12-16 |
| [0002](0002-async-disbursement-with-outbox-rabbitmq-and-inquiry-first.md) | Async disbursement with Transactional Outbox, RabbitMQ, and Inquiry-First | Accepted | 2026-12-16 |
| [0003](0003-contract-first-openapi-3-1-and-perimeter-security.md) | Contract-first OpenAPI 3.1 and layered perimeter security | Accepted | 2026-12-16 |

## Template

See [`_template.md`](_template.md).

# 0002. Async disbursement with Transactional Outbox, RabbitMQ, and Inquiry-First

- **Date:** 2026-12-16
- **Status:** Accepted
- **Deciders:** Mohammad Nurfahmi Sugiarto
- **Related:** [`docs/engineering-spec.md`](../engineering-spec.md), ADR-0001

## Context

When a client submits a loan application, running identity verification, loan booking, and fund disbursement synchronously inside the HTTP request creates two major risks: client requests time out when Core Banking is slow, and blind retries after a network blip or read timeout can disburse funds twice. In addition, saving to the application database and publishing to RabbitMQ as two separate steps introduces a dual-write gap if the broker is temporarily unreachable.

## Decision

Return `202 Accepted` immediately after committing the loan application and an outbox event in a single PostgreSQL transaction, process verification and disbursement asynchronously via RabbitMQ and a Service Worker, and enforce Idempotency Keys plus Status Inquiry before any timeout retry.

- `Loan Application Service` persists the application and writes `loan.application.submitted` to `outbox_events` in one ACID transaction.
- `Service Worker` consumes messages with Manual ACK, exponential backoff (`5s -> 15s -> 45s`, max 3 attempts) for transient errors, and a Dead Letter Queue (`loan.disbursement.dlq`).
- Every submission requires `X-Idempotency-Key` (24-hour window), and every payout uses a deterministic `transaction_reference_id`.
- On a Core Banking read timeout (`504`), `Service Worker` must call Core Status Inquiry first via `Disbursement Service` before deciding whether to mark `DISBURSED` or retry.

## Alternatives considered

- **Synchronous end-to-end disbursement:** blocks client connections during Core Banking processing and increases timeout failures under load.
- **Direct DB commit + RabbitMQ publish without Outbox:** risks orphaned `SUBMITTED` applications that never reach RabbitMQ if a crash happens between DB commit and broker publish.
- **Blind retry on Core Banking timeout:** risks double payout if Core Banking actually processed the first request before the connection timed out.

## Consequences

- **Positive:** zero dual-write data loss, fast `202 Accepted` intake latency, safe retries, and protection against double disbursement.
- **Negative:** clients must poll `GET /api/v1/loans/applications/{application_id}` or listen to the disbursement webhook callback instead of getting final payout status in the initial POST response.
- **Follow-ups:** configure Kibana alerts for any message entering `loan.disbursement.dlq` and run a scheduled reconciliation job for `DISBURSEMENT_PENDING` records.

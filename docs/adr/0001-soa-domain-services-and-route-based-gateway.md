# 0001. SOA domain services and route-based API Gateway

- **Date:** 2026-12-16
- **Status:** Accepted
- **Deciders:** Mohammad Nurfahmi Sugiarto
- **Related:** [`docs/engineering-spec.md`](../engineering-spec.md)

## Context

Digital lending traffic is uneven: loan simulations and status checks are frequent and latency-sensitive, while loan submissions and payouts carry financial risk and depend on a Core Banking System with tighter throughput limits and legacy protocols (SOAP/XML). Connecting clients directly to Core Banking or putting everything inside a single monolith causes tight coupling and cascading outages whenever Core Banking slows down.

## Decision

Adopt a framework-agnostic SOA integration layer with four focused domain services (`Customer & Verification`, `Product & Eligibility`, `Loan Application`, `Disbursement`) behind a route-based API Gateway, where the `Disbursement Service` handles Core Banking communication directly without a separate pass-through bridge service.

- The API Gateway routes incoming requests directly by path (`/customers/*`, `/loans/simulations`, `/loans/applications`, `/disbursements/callback`) instead of funneling all traffic through one orchestration service.
- `Product & Eligibility` serves fast simulation reads from local storage synced asynchronously from Core Banking, isolating read spikes from application intake and disbursement.
- Core Banking protocol translation, timeouts, and circuit breaking live directly inside `Disbursement Service` because it is the primary transactional boundary to Core Banking.

## Alternatives considered

- **Single monolith service:** simpler deployment at first, but simulation traffic spikes and Core Banking latency share the same thread pool and failure domain.
- **RPA UI automation:** useful only when a legacy system has no APIs at all, but too slow and fragile for real-time lending traffic.
- **Separate Core Banking bridge service:** adds an extra network hop and deployment unit without clear benefit when only disbursement executes direct core payouts.

## Consequences

- **Positive:** clear service boundaries, independent scaling for simulations, no unnecessary network hop, and freedom to implement each service in the best-fit stack.
- **Negative:** requires cross-service correlation IDs and distributed log tracing in Kibana to debug end-to-end requests.
- **Follow-ups:** if a future phase requires multiple services to call Core Banking synchronously, extract a shared core client library or dedicated service then.

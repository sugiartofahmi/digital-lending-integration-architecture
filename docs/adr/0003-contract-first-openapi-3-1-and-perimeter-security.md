# 0003. Contract-first OpenAPI 3.1 and layered perimeter security

- **Date:** 2026-12-16
- **Status:** Accepted
- **Deciders:** Mohammad Nurfahmi Sugiarto
- **Related:** [`specs/openapi.yaml`](../../specs/openapi.yaml), [`docs/web-protection.md`](../web-protection.md)

## Context

Client channels (mobile, web, partner apps), backend teams, and QA need a single source of truth for request/response payloads before writing code, while unvalidated breaking changes can break live clients. At the same time, public lending endpoints (especially simulations and application intake) face automated scraping, bursts, and replay attacks, and Core Banking requires strict mutual trust and PII protection.

## Decision

Enforce contract-first API governance using OpenAPI 3.1.0 with `snake_case` naming and a flat response envelope, backed by Jenkins breaking-change gates and a layered perimeter (`Edge WAF -> Ingress -> API Gateway -> mTLS`).

- All API payloads use descriptive `snake_case` names without abbreviations, explicit string enums, and a flat response envelope (`success`, `status_code`, `message`, `correlation_id`, `timestamp`, `data`, `errors`).
- Jenkins runs OpenAPI 3.1 linting and schema diff checks on every change to block unversioned breaking changes before SIT/UAT.
- Edge WAF and API Gateway handle OWASP API rules, bot/rate-limit controls, OAuth 2.0 JWT verification, `X-Timestamp` (+/- 5 minute replay window), and `X-Signature` checks.
- Internal service-to-service and Core Banking connections use mTLS, and sensitive PII (`national_identity_number`, `account_number`) is masked before entering Kibana logs.

## Alternatives considered

- **Code-first API docs:** documentation drifts from actual behavior and blocks parallel client/backend development.
- **Ingress-only routing without API Gateway:** handles TLS and path routing, but lacks JWT validation, payload signing checks, per-client rate limiting, and OpenAPI schema enforcement.

## Consequences

- **Positive:** predictable contracts across all client channels, early detection of breaking schema changes in CI, and strong protection against automated abuse and replay attacks.
- **Negative:** slightly higher upfront effort to maintain `specs/openapi.yaml` alongside service changes and manage internal mTLS certificates.
- **Follow-ups:** keep `examples/*.json` synchronized with `specs/openapi.yaml` on every contract update.

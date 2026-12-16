# Web & API Protection Reference

| Field | Value |
| :--- | :--- |
| Author | Mohammad Nurfahmi Sugiarto |
| Version | v1.0 |
| Status | Draft |
| Date | 2026-12-16 |

## 1. Why Perimeter Protection Matters Here

Loan simulation endpoints get scraped or flooded easily, and application intake endpoints are targets for replay attacks or automated abuse. If those requests hit backend services or Core Banking directly, they burn thread pools and Core throughput quota. Everything passes through an Edge WAF, Ingress, and API Gateway before reaching application code.

```mermaid
flowchart TB
    Clients["Clients (Mobile / Web / Partner)"] -->|"TLS 1.3"| WAF["Edge WAF & Bot Management"]
    WAF -->|"Filtered Traffic"| Ingress["Ingress / Load Balancer"]
    Ingress -->|"TLS Termination & Routing"| Gateway["API Gateway"]
    Gateway -->|"JWT + X-Signature + OpenAPI Check"| Services["Backend Domain Services"]
    Services -->|"RabbitMQ"| Disb["Disbursement Service"]
    Disb -->|"mTLS"| Core["Core Banking System"]
```

## 2. Ingress vs API Gateway

They sit in the same path but do different jobs:

| Layer | Examples | What It Handles |
| :--- | :--- | :--- |
| Ingress / Load Balancer | NGINX Ingress, F5, Cloud ALB | TLS termination, host/path routing, basic connection limits |
| API Gateway | Kong, IBM API Connect, APISIX | OAuth 2.0 / JWT validation, signature checks, per-client rate limits, OpenAPI schema validation, `X-Correlation-ID` generation |

In a bank environment, the standard setup is `Edge WAF → NGINX/F5 Ingress → API Gateway → Backend Services`. On Kubernetes, Kong Ingress Controller can also handle both Ingress and Gateway policies in one hop.

## 3. Edge WAF & Bot Controls

At the edge (before cluster compute):
- **OWASP API Rules:** Block SQL injection, XSS, malformed JSON, and oversized payloads early.
- **TLS & Behavioral Checks:** Flag automated clients with mismatched TLS fingerprints or abnormal request bursts on `/simulations` and `/applications`. Suspicious traffic gets a step-up challenge or temporary block instead of reaching backend services.
- **IP & Geo Filtering:** Restrict partner/admin routes to allowlisted IPs and block known abusive exit nodes.

## 4. Rate Limiting

Rate limits at the API Gateway keep simulation bursts from starving Core Banking:

| Scope | Key | Policy | On Limit |
| :--- | :--- | :--- | :--- |
| Simulation / Public | IP + Device ID | 30 req/min | `429 Too Many Requests` + `Retry-After` |
| Application Intake | `customer_id` | 5 req/min | `429 Too Many Requests` |
| Partner Channel | `client_id` | Tiered TPS quota | `429 Too Many Requests` |

## 5. Auth, Request Integrity & Log Masking

- **Transport:** TLS 1.3 from Clients to Edge; **mTLS** (mutual TLS, where both client and server verify certificates) internally between Gateway, Backend Services, Disbursement Service, and Core Banking.
- **Tokens & Signing:** Short-lived OAuth 2.0 JWTs validated at the Gateway. Mutation endpoints (`POST /applications`, callbacks) also verify `X-Timestamp` (±5-minute window to block replays) and `X-Signature` (HMAC/RSA-SHA256 over method, path, timestamp, and body hash).
- **PII Handling:** `national_identity_number` and `account_number` are encrypted at rest (AES-256) and masked before hitting Kibana logs (`3273********0001`, `******6543`). `Authorization` and `X-Signature` headers are never logged.

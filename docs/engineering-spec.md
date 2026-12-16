# Digital Lending Core Integration - Engineering Specification

| Field | Value |
| :--- | :--- |
| Author | Mohammad Nurfahmi Sugiarto |
| Version | v1.0 |
| Status | Draft |
| Date | 2026-12-16 |
| Scope | Client-to-Core Banking Integration (Loan Origination & Disbursement) |

## 1. Overview & Scope

This spec covers the integration layer between lending **Clients** (mobile, web, or partner channels) and a **Core Banking System** for loan simulation, application intake, status tracking, and fund disbursement.

Lending traffic is uneven. Users run lots of loan simulations and status checks, while actual disbursements happen less often but carry real financial risk. If everything goes straight to Core Banking synchronously:
- A Core Banking slowdown stalls client requests and exhausts app threads.
- Blindly retrying a timed-out disbursement request can pay out a loan twice.
- Any Core Banking field or protocol change breaks every client channel.

Out of scope for v1: Core Banking internal accounting setup, client UI, and loan repayment/collections.

## 2. Tech Stack

| Layer | Choice | Purpose |
| :--- | :--- | :--- |
| API Contract | OpenAPI 3.1.0 | Shared contract across Clients, Backend, QA, and Integration |
| Edge & Routing | Edge WAF + Ingress + API Gateway | TLS termination, bot filtering, JWT/signature verification, rate limiting |
| Domain Services | Modular Backend Services | Customer & Verification, Product & Eligibility, Loan Application, Disbursement |
| Async & Queue | Service Worker + RabbitMQ + PostgreSQL | Outbox relay, background disbursement, external checks, retries, DLQ |
| System of Record | Core Banking System | Customer records, account validation, loan booking, disbursement |
| Logging & CI/CD | Kibana (ELK) & Jenkins | Correlation tracing, alerting, contract checks, deployment |

## 3. System Architecture

### 3.1 SOA and Its Four Pillars

SOA here is the architectural style, not a single box you install. It is language-agnostic and implemented through the API Gateway, modular backend services, RabbitMQ, and OpenAPI contracts, organized around four pillars:

- **People:** Clear split between Client teams, Integration Analysts (contracts and field mappings), Backend Engineers (services and workers), and Core Banking Ops.
- **Platform:** The runtime stack (Gateway, backend services, RabbitMQ, ELK, Jenkins).
- **Process:** How a loan moves end-to-end (simulation, eligibility, intake, verification, disbursement, notification).
- **Practice:** Contract-first OpenAPI specs, idempotency on writes, correlation IDs in every log, and automated CI checks.

Unlike RPA, where bots mimic UI clicks on legacy screens and break whenever a layout shifts, SOA integrates system-to-system over stable APIs and message queues, which is what real-time lending needs.

### 3.2 Backend Domain Services

Because Core Banking owns the master customer records, product rules, and ledger, each domain service serves fast synchronous responses from local databases/caches while relying on the async layer to stay in sync with Core Banking:

1. **Customer & Verification Service:** Manages local customer profile data and identity verification status, syncing updates asynchronously with Core Banking.
2. **Product & Eligibility Service:** Owns loan product rules (interest, tenor, limits), runs simulation math, and checks applicant eligibility from cached/local product tables kept in sync with Core Banking via background jobs.
3. **Loan Application Service:** Receives loan submissions, enforces `X-Idempotency-Key`, manages application status, and writes events into the Transactional Outbox.
4. **Disbursement Service:** Coordinates fund payout, status inquiry, and webhook callbacks, translating modern JSON into Core Banking formats (SOAP/XML), enforcing timeouts, and tripping a circuit breaker if Core slows down.

### 3.3 Service Worker

Because every domain service depends on Core Banking as the source of truth, the Service Worker bridges all four services to Core Banking asynchronously:

- **RabbitMQ consumers** pick up outbox events across services: syncing customer verification checks, triggering loan booking and payout via the Disbursement Service, and sending notifications. Failed transient calls retry with exponential backoff before landing in a Dead Letter Queue (DLQ).
- **Scheduled jobs** keep local product/rate tables synced with Core Banking, check transactions stuck in `DISBURSEMENT_PENDING`, and run daily sync checks against Core Banking reports.

## 4. Integration Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as Clients
    participant GW as API Gateway
    participant App as Loan Application Service
    participant Prod as Product & Eligibility Service
    participant DB as Lending DB + Outbox
    participant MQ as RabbitMQ
    participant Worker as Service Worker
    participant Disb as Disbursement Service
    participant Core as Core Banking System

    Note over Client,Prod: 1. Loan Simulation (Sync)
    Client->>GW: POST /api/v1/loans/simulations
    GW->>Prod: Route by path (JWT + X-Correlation-ID)
    Prod-->>Client: 200 OK (Installment & fee breakdown)

    Note over Client,DB: 2. Application Intake (Sync)
    Client->>GW: POST /api/v1/loans/applications (X-Idempotency-Key)
    GW->>App: Route by path (JWT, signature & OpenAPI schema)
    App->>DB: BEGIN TX -> Insert application + outbox_events -> COMMIT
    App-->>Client: 202 Accepted (application_id, status: SUBMITTED)

    Note over DB,Core: 3. Disbursement (Async via Outbox + Worker)
    DB-->>MQ: Outbox relay publishes loan.application.submitted
    MQ->>Worker: Deliver message (Manual ACK)
    Worker->>Disb: Request loan booking & payout (transaction_reference_id)
    Disb->>Core: Translated Core request (mTLS)

    alt Core Responds Success
        Core-->>Disb: Approved (loan_account_number, disbursement_reference)
        Disb-->>Worker: Normalized success
        Worker->>DB: Update status = DISBURSED
        Worker->>MQ: ACK + trigger notification / callback
    else Read Timeout (Ambiguous Outcome)
        Core--xDisb: Timeout
        Disb-->>Worker: 504 Core Timeout
        Worker->>Disb: Status Inquiry by transaction_reference_id (before any retry)
        Disb->>Core: Core Status Inquiry
        Core-->>Disb: Actual transaction state
        Disb-->>Worker: Reconcile (mark DISBURSED or safe retry / DLQ)
    end
```

Three rules keep this flow reliable in production:
1. **Transactional Outbox:** Loan data and the outbox event commit in the same PostgreSQL transaction. This avoids the dual-write gap where the DB saves an application but RabbitMQ never receives the message.
2. **Idempotency:** Every submission carries `X-Idempotency-Key`, and every Core Banking call uses a deterministic `transaction_reference_id` so duplicate requests or redelivered queue messages cannot disburse funds twice.
3. **Inquiry Before Retry:** If Core Banking times out on a disbursement call, we do not know whether the transfer went through. The worker must call Core Status Inquiry first before deciding to retry.

## 5. Data & Error Mapping

### 5.1 Field Mapping (API Contract → Core Banking)

All API fields use descriptive `snake_case` names without abbreviations. Legacy abbreviations remain isolated inside the Disbursement Service when talking to Core Banking.

| API Field (OpenAPI 3.1) | Type / Constraint | Core Banking Field | Transformation | PII |
| :--- | :--- | :--- | :--- | :--- |
| `customer.customer_id` | `string` (max 20) | `CUST_ID` | Trim; verify active customer in Core | Yes |
| `customer.national_identity_number` | `string` (16 digits) | `NAT_ID_NO` | Numeric check; mask in logs (`3273********0001`) | Yes |
| `customer.full_name` | `string` (2–100 chars) | `CUST_NAME` | Uppercase & trim for Core Banking | Yes |
| `customer.phone_number` | `string` (E.164, e.g. `+62...`) | `CUST_PHONE` | Normalize to `+62` prefix; mask in logs | Yes |
| `customer.monthly_income` | `integer` (IDR, min 1000000) | `MTH_INCOME_AMT` | Format integer IDR to decimal string | No |
| `customer.employment_type` | `string` (enum) | `EMP_TYPE_CD` | Map enum to Core employment code | No |
| `loan.product_code` | `string` (enum) | `LN_PROD_CD` | Map code (e.g., `PERSONAL_CASH_LOAN` → `PL01`) | No |
| `loan.principal_amount` | `integer` (IDR, min 1000000) | `AMT_PRINCIPAL` | Format integer IDR to decimal string (`"10000000.00"`) | No |
| `loan.tenor_months` | `integer` (3–36) | `TERM_MONTHS` | Validate against active product tenor | No |
| `loan.purpose` | `string` (enum) | `LN_PURPOSE_CD` | Map enum to Core purpose code | No |
| `disbursement.bank_code` | `string` (3 digits) | `DEST_BANK_CD` | Validate 3-digit destination bank code (e.g., `008`) | No |
| `disbursement.account_number` | `string` (8–20 digits) | `DEST_ACCT_NO` | Numeric only; mask in logs (`******6543`) | Yes |
| `disbursement.account_holder_name` | `string` (2–100 chars) | `DEST_ACCT_NAME` | Verify name match against destination account | Yes |
| `X-Idempotency-Key` (Header) | `string` (UUID v4) | `EXT_REF_NO` | Unique per client (24h); deterministic Core ref | No |
| `X-Correlation-ID` (Header) | `string` (UUID v4) | `TRACE_ID` | Generated at Gateway if missing; sent to MQ & Kibana | No |

### 5.2 Enum Definitions

| Enum Field | Type | Allowed Values |
| :--- | :--- | :--- |
| `employment_type` | `string` | `PERMANENT_EMPLOYEE`, `CONTRACT_EMPLOYEE`, `SELF_EMPLOYED`, `CIVIL_SERVANT` |
| `product_code` | `string` | `PERSONAL_CASH_LOAN`, `PAYDAY_LOAN`, `WORKING_CAPITAL_LOAN` |
| `purpose` | `string` | `HOME_RENOVATION`, `EDUCATION`, `MEDICAL`, `BUSINESS_CAPITAL`, `OTHER` |
| `status` | `string` | `SUBMITTED`, `VERIFYING`, `APPROVED`, `REJECTED`, `DISBURSEMENT_PENDING`, `DISBURSED`, `DISBURSEMENT_FAILED` |
| `currency` | `string` | `IDR` |

### 5.3 Response Envelope & Error Mapping

Every endpoint returns a flat response envelope (`success`, `status_code`, `message`, `correlation_id`, `timestamp`, `data`, and `errors` on failure). `X-Correlation-ID` is also returned in HTTP response headers.

Success response (`202 Accepted`):

```json
{
  "success": true,
  "status_code": 202,
  "message": "Loan application accepted for processing.",
  "correlation_id": "9f1c2e7a-4b8d-4d6e-9a1b-3c5e7f8a9b0c",
  "timestamp": "2026-12-16T06:00:00Z",
  "data": {
    "application_id": "LN-20261216-000142",
    "status": "SUBMITTED",
    "submitted_at": "2026-12-16T06:00:00Z"
  }
}
```

Error response (`422 Unprocessable Entity`):

```json
{
  "success": false,
  "status_code": 422,
  "message": "Customer does not meet product eligibility requirements.",
  "correlation_id": "9f1c2e7a-4b8d-4d6e-9a1b-3c5e7f8a9b0c",
  "timestamp": "2026-12-16T06:00:05Z",
  "data": null,
  "errors": [
    {
      "field": "customer.monthly_income",
      "reason": "Minimum monthly income for PERSONAL_CASH_LOAN is 5000000 IDR."
    }
  ]
}
```

| Condition | Core Code | HTTP `status_code` | `success` | Action |
| :--- | :--- | :--- | :--- | :--- |
| Bad payload or missing required field | N/A | `400` | `false` | Fix request fields listed in `errors`; do not retry |
| Expired JWT or invalid signature | N/A | `401` | `false` | Refresh token or re-sign request |
| Reused `X-Idempotency-Key` with different body | N/A | `409` | `false` | Do not retry; inspect original request |
| Inactive customer or failed eligibility | `CB-402` | `422` | `false` | Terminal rejection; notify user |
| Gateway rate limit hit | N/A | `429` | `false` | Back off per `Retry-After` header |
| Core Banking down / Circuit Open | `CB-503` | `503` | `false` | Worker retries with exponential backoff |
| Core Banking read timeout | `CB-504` | `504` | `false` | Run Status Inquiry before any retry |

## 6. API Contract & Reliability Rules

The OpenAPI 3.1.0 spec lives in [`specs/openapi.yaml`](../specs/openapi.yaml) with sample payloads in [`examples/`](../examples/).

| Endpoint | Method | Mode | Purpose |
| :--- | :--- | :--- | :--- |
| `/api/v1/loans/simulations` | `POST` | Sync (`200`) | Calculate installment, interest, admin fee, and total repayment |
| `/api/v1/loans/applications` | `POST` | Sync Intake (`202`) | Validate input, enforce idempotency, save application + outbox event |
| `/api/v1/loans/applications/{application_id}` | `GET` | Sync (`200`) | Check current application and disbursement status |
| `/api/v1/loans/disbursements/callback` | `POST` | Async Webhook | Push final disbursement result to registered client/partner |

Operational guardrails:
- **Idempotency window:** `X-Idempotency-Key` + payload hash stored for 24 hours. Same key + same hash returns the saved response; different hash returns `409 Conflict`.
- **Worker retries:** Exponential backoff (`5s → 15s → 45s`, max 3 attempts) only for transient errors (`503`, connection reset). Failed messages move to `loan.disbursement.dlq` and alert operations.
- **Circuit breaker:** The Disbursement Service trips a circuit breaker if Core Banking error rates spike, failing fast instead of piling up blocked threads.

## 7. Security Summary

Full perimeter controls are in [`docs/web-protection.md`](web-protection.md). At a high level:
- Edge WAF + API Gateway filter bad traffic, rate-limit bursts, and verify OAuth 2.0 / JWT tokens.
- Mutation endpoints require `X-Signature` (HMAC/RSA-SHA256) and `X-Timestamp` (±5-minute window) to prevent tampering and replay.
- Internal services and Core Banking communicate over mTLS (two-way certificate verification).
- `national_identity_number` and `account_number` are encrypted at rest (AES-256) and masked before hitting logs.

## 8. Observability & CI/CD

### 8.1 Kibana Logging
Every service logs structured JSON to Elasticsearch with `X-Correlation-ID` and masked PII:

```json
{
  "timestamp": "2026-12-16T05:30:12.418Z",
  "level": "INFO",
  "service": "loan-application-service",
  "correlation_id": "9f1c2e7a-4b8d-4d6e-9a1b-3c5e7f8a9b0c",
  "idempotency_key": "c7a84e21-2f10-4c9a-9e21-88a12b34c56d",
  "event": "LOAN_APPLICATION_ACCEPTED",
  "application_id": "LN-20261216-000142",
  "masked_customer_id": "CUST-****8174",
  "status_code": 202,
  "latency_ms": 84
}
```

Alerts are configured in Kibana for Core Banking P95 latency spikes, `5xx` error rates above `1%`, circuit breaker trips, and any message landing in `loan.disbursement.dlq`.

### 8.2 Jenkins Pipeline

```mermaid
flowchart LR
    Checkout["Git Checkout"] --> Lint["OpenAPI 3.1 Lint & Diff"]
    Lint --> Build["Build & Unit Tests"]
    Build --> Scan["Security & Dependency Scan"]
    Scan --> Contract["Integration & Contract Tests"]
    Contract --> Deploy["Deploy: DEV -> SIT -> UAT -> PROD"]
```

If a change in `specs/openapi.yaml` introduces an unversioned breaking change, Jenkins blocks the build before it reaches SIT/UAT.

## 9. Assumptions & Risks

- **Assumption:** Core Banking exposes a Status Inquiry endpoint keyed by our `EXT_REF_NO`. Without it, automated timeout recovery cannot run safely.
- **Risk (Core Timeout):** Handled via Inquiry-First before any disbursement retry.
- **Risk (Simulation Traffic Spikes):** Handled by isolating Product & Eligibility from Loan Application and enforcing Gateway rate limits.
- **Follow-up:** Key architectural trade-offs are recorded in [`docs/adr/`](adr/README.md).

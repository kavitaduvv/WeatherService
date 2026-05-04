# BFF Solution Design: Customer & Agent Portals

**Document Type:** Architecture & Solution Design  
**Version:** 1.0  
**Date:** May 2026  
**Status:** Proposed

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Context](#2-system-context)
3. [Architecture Design](#3-architecture-design)
4. [Assumed Microservice APIs](#4-assumed-microservice-apis)
5. [BFF API Surface](#5-bff-api-surface)
6. [Technology Stack](#6-technology-stack)
7. [Data Consistency & Integrity](#7-data-consistency--integrity)
8. [Security Strategy](#8-security-strategy)
9. [Observability Strategy](#9-observability-strategy)
10. [Deployment Strategy](#10-deployment-strategy)
11. [Architecture Diagram](#11-architecture-diagram)
12. [Trade-offs & Assumptions](#12-trade-offs--assumptions)

---

## 1. Executive Summary

This document describes the design of two Backend-for-Frontend (BFF) services — one for the **Customer Portal** and one for the **Agent Portal** — that integrate with existing Quotation and Payment microservices.

The BFF pattern is chosen because the two portals have fundamentally different interaction models:

| Concern | Customer Portal | Agent Portal |
|---|---|---|
| User | End-customer (self-service) | Licensed insurance agent |
| Scope | Own policies only | All assigned customers |
| Data richness | Simplified, consumer-friendly | Rich, tabular, portfolio-level |
| Auth model | OAuth 2.0 + PKCE (B2C) | OAuth 2.0 + Client Credentials (corporate IdP) |
| Compliance | PCI-DSS, GDPR/PII | PCI-DSS, GDPR/PII + agent audit trail |

Each BFF owns its API surface, shapes responses for its client, and enforces its own authorization rules — avoiding a single generic API gateway that must serve incompatible consumers.

---

## 2. System Context

```
┌─────────────────────────────────────────────────────────────────────┐
│                        External Users                               │
│   [Customer: self-service]          [Agent: on-behalf-of customer]  │
└─────────┬───────────────────────────────────────┬───────────────────┘
          │                                       │
   ┌──────▼──────┐                        ┌───────▼──────┐
   │  Customer   │                        │    Agent     │
   │   Portal    │                        │    Portal    │
   │ React/Next  │                        │ React/Next   │
   └──────┬──────┘                        └───────┬──────┘
          │  HTTPS + JWT                          │  HTTPS + JWT
   ┌──────▼────────────────────────────────────────▼──────┐
   │               API Gateway (Azure APIM)               │
   │      WAF · Rate Limit · TLS Termination · Routing    │
   └──────┬────────────────────────────────────────┬──────┘
          │                                        │
   ┌──────▼──────┐                        ┌────────▼─────┐
   │ Customer BFF│                        │  Agent BFF   │
   │ (ASP.NET 10)│                        │ (ASP.NET 10) │
   └──────┬──────┘                        └──────┬───────┘
          │                                      │
   ┌──────▼──────────────────────────────────────▼───────┐
   │                 Internal Service Mesh                │
   │         (mTLS · Service Discovery · Retries)        │
   ├──────────────────┬──────────────────┬───────────────┤
   │  Quotation Svc   │   Payment Svc    │ Customer Svc  │
   └──────────────────┴──────────────────┴───────────────┘
```

---

## 3. Architecture Design

### 3.1 BFF Design Principles

1. **One BFF per client type** — Customer BFF and Agent BFF are independently deployed services. This avoids "API sprawl" and ensures each BFF only exposes what its client needs.
2. **BFFs orchestrate, not compute** — Business logic lives in the microservices. BFFs perform request composition, response shaping, and protocol translation only.
3. **BFFs own their schema** — Each BFF defines its own DTOs optimised for its client (fewer round-trips, no over/under-fetching).
4. **No direct DB access** — BFFs call only microservice APIs; they never own persistent state beyond short-lived caches.
5. **BFFs are the single auth enforcement point** for their portal — token validation, role checks, and data scoping happen here.

### 3.2 Request Flow: Customer Purchasing a Policy

```
Customer Portal
    │  POST /api/v1/quotes/{id}/purchase
    ▼
Customer BFF
    ├─ 1. Validate JWT, extract customerId
    ├─ 2. GET Quotation Svc /quotes/{id}  ──► verify quote.customerId == jwt.sub
    ├─ 3. POST Quotation Svc /quotes/{id}/bind
    ├─ 4. POST Payment Svc /payments/sessions (amount, quoteId, returnUrl)
    └─ 5. Return {checkoutUrl} to browser ──► redirect to payment gateway hosted page
                                              (no card data passes through BFF)
Payment Gateway
    └─ Webhook ──► Payment Svc /webhooks/payment-gateway
                        ├─ Verify HMAC signature
                        ├─ Update payment status
                        └─ Publish PaymentCompleted event ──► Service Bus
                                                                    ├─ Notification Svc (email)
                                                                    └─ Policy Svc (issue policy)
```

### 3.3 Request Flow: Agent Binding a Policy on Behalf of Customer

```
Agent Portal
    │  POST /api/v1/customers/{customerId}/quotes/{quoteId}/bind
    ▼
Agent BFF
    ├─ 1. Validate JWT, extract agentId + roles
    ├─ 2. Verify agent is authorised for this customer (Customer Svc)
    ├─ 3. POST Quotation Svc /quotes/{quoteId}/bind (with agentId header)
    ├─ 4. POST Payment Svc /payments/sessions (agentInitiated=true)
    ├─ 5. Log audit event: AgentActionAuditLog {agentId, customerId, quoteId, action, timestamp}
    └─ 6. Return payment session to agent portal
```

---

## 4. Assumed Microservice APIs

### 4.1 Quotation Service

| Method | Path | Description |
|---|---|---|
| POST | `/v1/quotes` | Create a new quote |
| GET | `/v1/quotes/{quoteId}` | Retrieve quote details |
| PUT | `/v1/quotes/{quoteId}` | Update quote (e.g. change coverage) |
| DELETE | `/v1/quotes/{quoteId}` | Abandon/delete a draft quote |
| POST | `/v1/quotes/{quoteId}/bind` | Bind the quote (locks premium, creates policy stub) |
| POST | `/v1/quotes/{quoteId}/premium/recalculate` | Recalculate premium after edits |
| GET | `/v1/quotes?customerId=&status=&page=&size=` | List quotes (paginated) |
| GET | `/v1/quotes/{quoteId}/documents` | Get quote documents (PDF) |

### 4.2 Payment Service

| Method | Path | Description |
|---|---|---|
| POST | `/v1/payments/sessions` | Create hosted payment session (returns checkoutUrl) |
| GET | `/v1/payments/{paymentId}` | Get payment status |
| POST | `/v1/payments/{paymentId}/capture` | Capture a pre-authorised payment |
| POST | `/v1/payments/{paymentId}/void` | Void a pre-auth |
| POST | `/v1/payments/{paymentId}/refund` | Issue full or partial refund |
| GET | `/v1/payments?customerId=&page=&size=` | Payment history |
| POST | `/v1/webhooks/payment-gateway` | Inbound webhook from payment gateway |

---

## 5. BFF API Surface

### 5.1 Customer BFF (`/api/v1/`)

All endpoints require a valid Customer JWT (`sub` = customerId). Data is automatically scoped to the authenticated customer — customers cannot access other customers' data.

| Method | Path | Downstream calls | Notes |
|---|---|---|---|
| POST | `/quotes` | Quotation: POST /quotes | Creates draft quote |
| GET | `/quotes` | Quotation: GET /quotes?customerId={sub} | Own quotes only |
| GET | `/quotes/{id}` | Quotation: GET /quotes/{id} | 403 if not owner |
| PUT | `/quotes/{id}` | Quotation: PUT /quotes/{id} | 403 if not owner |
| POST | `/quotes/{id}/purchase` | Quotation: bind → Payment: session | Orchestrates bind + checkout |
| GET | `/quotes/{id}/payment-status` | Payment: GET /payments/{paymentId} | Polls payment outcome |
| GET | `/quotes/{id}/documents` | Quotation: GET /quotes/{id}/documents | Streams PDF |
| GET | `/payments` | Payment: GET /payments?customerId={sub} | Payment history |

**Response shaping example** — `/quotes/{id}` for customer:

```json
{
  "id": "q_abc123",
  "status": "DRAFT",
  "product": "Home Insurance",
  "coverStartDate": "2026-06-01",
  "premium": { "monthly": 42.50, "annual": 490.00, "currency": "GBP" },
  "expiresAt": "2026-05-12T00:00:00Z"
}
```
*(internal fields like underwritingScore, agentId, riskBand are stripped)*

---

### 5.2 Agent BFF (`/api/v1/`)

Requires Agent JWT with at minimum `role: agent`. Agent-specific operations require the `agentId` claim. All mutating actions are audit-logged.

| Method | Path | Downstream calls | Notes |
|---|---|---|---|
| GET | `/customers` | Customer Svc: search | Search by name, email, DOB |
| GET | `/customers/{customerId}` | Customer Svc: GET /customers/{id} | Full profile (PII masking in logs) |
| GET | `/customers/{customerId}/quotes` | Quotation: GET /quotes?customerId= | All customer quotes |
| POST | `/customers/{customerId}/quotes` | Quotation: POST /quotes | Create on behalf |
| GET | `/quotes` | Quotation: GET /quotes?agentId= | Agent's portfolio |
| GET | `/quotes/{id}` | Quotation: GET /quotes/{id} | Richer response (includes risk fields) |
| PUT | `/quotes/{id}` | Quotation: PUT /quotes/{id} | Update + audit log |
| POST | `/quotes/{id}/bind` | Quotation: bind → Payment: session | Bind on behalf + audit log |
| GET | `/dashboard` | Quotation + Payment (parallel) | Aggregated agent metrics |

**Response shaping example** — `/quotes/{id}` for agent includes additional fields:

```json
{
  "id": "q_abc123",
  "status": "BOUND",
  "customer": { "id": "c_xyz", "name": "Jane Smith", "email": "j***@example.com" },
  "product": "Home Insurance",
  "riskBand": "LOW",
  "underwritingScore": 82,
  "premium": { "monthly": 42.50, "annual": 490.00, "currency": "GBP" },
  "agentNotes": "Customer requested high contents cover",
  "lastModifiedBy": "agent_456",
  "auditTrail": [ ... ]
}
```

---

## 6. Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| BFF runtime | ASP.NET Core 10 (minimal API) | High performance, native OpenTelemetry, AOT-compatible |
| API Gateway | Azure API Management (APIM) | TLS termination, WAF, rate limiting, JWT validation, routing |
| Identity (Customer) | Azure AD B2C | Social login, MFA, OIDC/OAuth 2.0 + PKCE |
| Identity (Agent) | Azure AD (Entra ID) | Corporate SSO, Conditional Access, MFA enforcement |
| Service-to-service auth | Azure Managed Identity + OAuth 2.0 Client Credentials | No secrets in code |
| Service mesh | Dapr (sidecar) | mTLS, service discovery, retries, circuit breakers |
| Cache | Azure Cache for Redis | Short-lived quote/session caching, token caching |
| Event bus | Azure Service Bus | Reliable async messaging (PaymentCompleted, PolicyIssued) |
| Secret management | Azure Key Vault | Encryption keys, payment gateway API keys, DB passwords |
| Container orchestration | Azure Kubernetes Service (AKS) | Independent scaling per BFF |
| Observability | OpenTelemetry → Azure Monitor + Application Insights | Traces, metrics, logs in one pane |

---

## 7. Data Consistency & Integrity

### 7.1 The Bind-then-Pay Problem

Quote binding and payment capture are operations on two different microservices. A distributed transaction is required.

**Strategy: Saga Pattern (Choreography)**

```
Customer BFF
    │ POST /quotes/{id}/purchase
    ▼
Quotation Service
    ├─ Binds quote (status → BOUND_PENDING_PAYMENT)
    └─ Publishes QuoteBound event ──► Service Bus
                                            │
                                     Payment Service
                                            ├─ Creates payment intent
                                            └─ Publishes PaymentInitiated event

Payment Gateway
    └─ POST /webhooks/payment-gateway
            │
     Payment Service
            ├─ SUCCESS: publishes PaymentCaptured
            │               └─► Quotation Svc: status → BOUND_CONFIRMED
            │               └─► Policy Svc: issue policy
            │               └─► Notification Svc: send confirmation
            └─ FAILURE: publishes PaymentFailed
                            └─► Quotation Svc: status → DRAFT (compensate/unbind)
                            └─► Notification Svc: notify customer
```

**Idempotency:** All payment webhook handlers are idempotent (deduplication key = `paymentGatewayEventId`). The Payment Service stores processed event IDs to prevent double-processing.

**Outbox Pattern:** Microservices use the Transactional Outbox pattern — events are written atomically with the DB transaction, then a relay process publishes to Service Bus. This prevents event loss if the service crashes between DB write and publish.

### 7.2 Data Integrity at Rest

| Data type | Encryption | Key management |
|---|---|---|
| Payment records | AES-256 at column level (payment tokens only — no raw card data stored) | Azure Key Vault CMK |
| PII (name, email, DOB, address) | AES-256 column encryption | Azure Key Vault CMK |
| Quote data | TDE (Transparent Data Encryption) at DB level | Azure-managed |
| Audit logs | WORM storage (immutable) | Azure Immutable Blob Storage |
| Backups | Encrypted at rest, geo-redundant | Azure Backup Vault |

**No raw card data is stored anywhere in the system.** Payment tokenisation is handled entirely by the payment gateway (e.g. Stripe/Adyen). The Payment Service stores only the gateway-issued `paymentIntentId` and a status flag.

### 7.3 Data Integrity in Transit

- All external traffic: TLS 1.3 minimum, enforced at APIM
- All internal traffic: mTLS via Dapr sidecar (certificate rotation automated by cert-manager)
- Webhook payloads: HMAC-SHA256 signature verification (shared secret stored in Key Vault)
- Service-to-service calls: mutual OAuth 2.0 with short-lived access tokens (15-min TTL)

### 7.4 PII Compliance (GDPR)

| Control | Implementation |
|---|---|
| Data minimisation | BFF strips PII fields not needed by the client (e.g. full DOB not returned to agent list view) |
| Email masking | `j***@example.com` in all logs and audit trails |
| Right to erasure | Customer Service owns PII; `DELETE /customers/{id}` triggers anonymisation cascade via Service Bus |
| Data residency | All resources deployed in UK South / West Europe (configurable per market) |
| Consent tracking | Consent Service (out of scope) linked to Customer BFF quote creation |
| Audit log retention | 7 years (financial regulation), then auto-delete |

---

## 8. Security Strategy

### 8.1 Authentication

```
Customer Portal                          Agent Portal
      │                                       │
      │ OIDC Authorization Code + PKCE        │ OIDC Authorization Code
      ▼                                       ▼
 Azure AD B2C                           Azure AD (Entra)
 (MFA optional, enforced               (MFA enforced via
  for high-value transactions)          Conditional Access)
      │                                       │
      │ JWT (RS256, 15-min TTL)               │ JWT (RS256, 15-min TTL)
      ▼                                       ▼
   APIM (validates signature, iss, aud)    APIM
      │                                       │
  Customer BFF                           Agent BFF
  (validates scopes, extracts claims)    (validates roles, agentId)
```

**JWT claims used:**
- Customer: `sub` (customerId), `email`, `scope`
- Agent: `sub` (agentId), `roles` (`["agent", "senior_agent"]`), `tid` (tenant)

### 8.2 Authorization

**Customer BFF — Resource-level ownership check:**
```
Every request to /quotes/{id} or /payments/{id}:
  1. Extract customerId from JWT sub claim
  2. Fetch resource from downstream service
  3. Verify resource.customerId == jwt.sub → else 403 Forbidden
  Never rely on the client passing their own customerId in the request body/query.
```

**Agent BFF — Role-based + relationship-based:**
```
Role: agent       → can view/create quotes for assigned customers
Role: senior_agent → can bind quotes and approve discounts
Role: admin        → full portfolio access, refund processing

Agent-customer relationship verified via Customer Service before any write operation.
```

### 8.3 PCI-DSS Controls

| Requirement | Implementation |
|---|---|
| No cardholder data | Hosted payment page (Stripe/Adyen) — BFF never sees card numbers |
| Network segmentation | Payment Service in isolated AKS namespace, NSP restricts ingress |
| Key rotation | Payment gateway API keys rotated quarterly via Key Vault auto-rotation |
| Audit logging | All payment events immutably logged (WORM) |
| Penetration testing | Annual PCI pen test + APIM OWASP rule set enabled |

### 8.4 Additional Security Controls

| Control | Detail |
|---|---|
| OWASP Top 10 | APIM WAF policy (Azure Application Gateway + OWASP CRS 3.2) |
| Rate limiting | APIM: 100 req/min per customer, 500 req/min per agent |
| Input validation | Model validation at BFF boundary; downstream services re-validate |
| SQL injection | Parameterised queries in all microservices; ORM (EF Core) enforced |
| SSRF prevention | BFF whitelist of downstream URLs; no user-controlled redirect targets |
| Secret scanning | GitHub Advanced Security in CI pipeline |
| Dependency scanning | Dependabot + NuGet audit in CI |
| Container scanning | Trivy in Docker build pipeline; no critical CVEs allowed to deploy |
| Secrets in transit | All secrets sourced from Key Vault at runtime; never in environment variables or config files |

---

## 9. Observability Strategy

### 9.1 Three Pillars

#### Traces (Distributed Tracing)
OpenTelemetry SDK instrumented in all BFFs and microservices. Every request carries a `traceparent` header (W3C Trace Context). A single trace spans:

```
[Customer BFF] → [Quotation Svc] → [Payment Svc] → [Payment Gateway webhook]
  span: http.server    span: http.client    span: db.query
```

Traces exported to **Azure Application Insights** for end-to-end correlation.

**Key trace attributes tagged:**
- `customer.id` (hashed/pseudonymised — never raw PII in traces)
- `quote.id`, `payment.id`
- `bff.type` = `customer` | `agent`
- `saga.step` for multi-step flows

#### Metrics

| Metric | Source | Alert threshold |
|---|---|---|
| `bff.request.duration_ms` (p50/p95/p99) | BFF | p99 > 2000ms |
| `bff.error.rate` | BFF | > 1% over 5 min |
| `quotation.bind.success_rate` | Quotation Svc | < 99% over 5 min |
| `payment.capture.success_rate` | Payment Svc | < 98% over 5 min |
| `payment.webhook.processing_latency_ms` | Payment Svc | p95 > 500ms |
| `saga.compensation.count` | Service Bus consumer | > 0 per minute |
| `cache.hit_rate` | Redis | < 60% (indicates cache misconfiguration) |
| `circuit_breaker.open.count` | Dapr | > 0 (any open circuit) |

Metrics exported to **Azure Monitor** → dashboards in **Azure Managed Grafana**.

#### Logs

Structured JSON logs (Serilog) with:
- Correlation ID (matches trace ID)
- `userId` (hashed), `agentId`, `quoteId`, `paymentId`
- Log level, timestamp, service name, environment
- **PII fields masked or excluded** (email → `j***@example.com`, no names, no DOB)

Log pipeline: Application → Azure Monitor Logs (Log Analytics) → 90-day hot retention, 7-year cold archive.

### 9.2 Alerting Strategy

```
Severity 1 (PagerDuty — immediate):
  - Payment capture failure rate > 2% for 5 minutes
  - BFF error rate > 5% for 2 minutes
  - Any saga compensation event (rollback)
  - Key Vault access denied (potential breach indicator)

Severity 2 (Teams channel — 30-min SLA):
  - p99 latency > 3s for 10 minutes
  - Circuit breaker open > 2 minutes
  - Redis cache miss rate > 80%

Severity 3 (Daily digest):
  - Dependency vulnerability detected
  - Certificate expiry < 30 days
  - Failed login attempts spike
```

### 9.3 Health Checks

Each BFF exposes:
- `GET /health/live` — Kubernetes liveness probe (is the process alive?)
- `GET /health/ready` — Kubernetes readiness probe (are dependencies reachable?)
  - Checks: Quotation Svc reachable, Payment Svc reachable, Redis reachable, Key Vault reachable

Downstream microservices check DB connectivity via `/health`.

### 9.4 Dashboards

| Dashboard | Audience | Key panels |
|---|---|---|
| BFF Operations | Platform SRE | Request rate, error rate, latency (p50/p95/p99), circuit breaker state |
| Payment Flow | Finance + SRE | Payment success rate, failed payments, refunds, saga compensations |
| Agent Productivity | Business | Quotes created per agent, bind rate, portfolio value |
| Security | Security team | Failed auth attempts, WAF blocks, anomalous access patterns |

---

## 10. Deployment Strategy

### 10.1 Container Architecture (AKS)

```
AKS Cluster
├── Namespace: customer-bff
│   ├── Deployment: customer-bff (3 replicas min, HPA to 10)
│   ├── Service: customer-bff-svc (ClusterIP)
│   └── HorizontalPodAutoscaler (CPU > 60%)
│
├── Namespace: agent-bff
│   ├── Deployment: agent-bff (2 replicas min, HPA to 8)
│   ├── Service: agent-bff-svc (ClusterIP)
│   └── HorizontalPodAutoscaler (CPU > 60%)
│
├── Namespace: quotation-svc
├── Namespace: payment-svc (isolated network policy)
├── Namespace: dapr-system (Dapr control plane)
└── Namespace: monitoring (OTel collector, Grafana)
```

### 10.2 CI/CD Pipeline (GitHub Actions)

```
PR raised
  │
  ├── Unit + Integration tests
  ├── SAST (CodeQL)
  ├── Dependency audit (dotnet list package --vulnerable)
  ├── Container scan (Trivy — fail on CRITICAL)
  └── Build Docker image + push to ACR (tagged with git SHA)

Merge to main
  │
  ├── Deploy to DEV (automatic)
  ├── Smoke tests
  ├── Deploy to SIT (automatic)
  ├── Integration tests
  └── Deploy to UAT (manual approval)

Release tag
  └── Deploy to PROD (manual approval + change ticket)
       ├── Blue/green deployment (APIM routes 10% → 50% → 100%)
       ├── Monitor error rate for 10 min at each step
       └── Automatic rollback if error rate > 1%
```

### 10.3 Environment Configuration

| Config type | Storage | Injection |
|---|---|---|
| Non-sensitive config | Azure App Configuration | Mounted as env vars at pod start |
| Secrets (DB passwords, API keys) | Azure Key Vault | Kubernetes CSI Secret Store driver |
| Feature flags | Azure App Configuration | Dynamic refresh (no restart required) |
| TLS certificates | cert-manager + Let's Encrypt | Auto-rotated, mounted as K8s secrets |

---

## 11. Architecture Diagram

```
                        ┌─────────────────────────────────────────────────────┐
                        │               IDENTITY PROVIDERS                    │
                        │  ┌──────────────────┐    ┌──────────────────────┐  │
                        │  │  Azure AD B2C    │    │  Azure AD (Entra)    │  │
                        │  │  (Customer OIDC) │    │  (Agent OIDC + MFA)  │  │
                        │  └──────────────────┘    └──────────────────────┘  │
                        └─────────────────────────────────────────────────────┘
                                     ▲                         ▲
                              OIDC flow                  OIDC flow
                                     │                         │
         ┌───────────────────────────┤                         ├───────────────────────────┐
         │                           │                         │                           │
┌────────▼────────┐                  │                         │                ┌──────────▼────────┐
│ Customer Portal │                  │                         │                │   Agent Portal    │
│  React / Next   │                  │                         │                │  React / Next     │
└────────┬────────┘                  │                         │                └──────────┬────────┘
         │ HTTPS + Bearer JWT        │                         │              HTTPS + JWT  │
         │                           │                         │                           │
         └──────────────┐            │                         │            ┌──────────────┘
                        │            │                         │            │
                        ▼            │                         │            ▼
             ┌──────────────────────────────────────────────────────────────────────┐
             │                   AZURE API MANAGEMENT (APIM)                       │
             │  WAF (OWASP CRS 3.2) · TLS 1.3 · Rate Limiting · JWT Validation    │
             │  DDoS Protection · IP Allowlisting (Agent) · API Versioning         │
             └───────────────────┬──────────────────────────┬─────────────────────┘
                                 │                          │
                                 │                          │
              ┌──────────────────▼──────┐     ┌────────────▼──────────────┐
              │      CUSTOMER BFF       │     │        AGENT BFF          │
              │     ASP.NET Core 10     │     │      ASP.NET Core 10      │
              │  ┌───────────────────┐  │     │  ┌─────────────────────┐  │
              │  │ Auth Middleware   │  │     │  │  Auth Middleware     │  │
              │  │ (JWT + ownership) │  │     │  │  (JWT + RBAC)        │  │
              │  ├───────────────────┤  │     │  ├─────────────────────┤  │
              │  │ Request Composer  │  │     │  │  Request Composer   │  │
              │  ├───────────────────┤  │     │  ├─────────────────────┤  │
              │  │ Response Shaper   │  │     │  │  Response Shaper +  │  │
              │  ├───────────────────┤  │     │  │  Audit Logger        │  │
              │  │ Redis Cache       │  │     │  ├─────────────────────┤  │
              │  └───────────────────┘  │     │  │  Redis Cache        │  │
              └──────────────┬──────────┘     └──────────┬────────────┘  │
                             │                            │               │
                             └──────────────┬─────────────┘
                                            │
                    ┌───────────────────────┼───────────────────────────┐
                    │    INTERNAL SERVICE MESH (Dapr · mTLS · Retries)  │
                    ├────────────────────────────────────────────────────┤
                    │                       │                            │
         ┌──────────▼──────────┐  ┌────────▼────────┐  ┌───────────────▼─────┐
         │   QUOTATION SERVICE │  │  PAYMENT SERVICE │  │  CUSTOMER SERVICE   │
         │  ┌───────────────┐  │  │ ┌─────────────┐ │  │  ┌───────────────┐  │
         │  │  Quote CRUD   │  │  │ │ Payment Svc │ │  │  │  Profile CRUD │  │
         │  │  Premium Calc │  │  │ │ Webhook Rcvr│ │  │  │  PII Store    │  │
         │  │  Bind Logic   │  │  │ │ Saga Handler│ │  │  │  Consent Mgmt │  │
         │  └───────┬───────┘  │  │ └──────┬──────┘ │  │  └───────────────┘  │
         │  ┌───────▼───────┐  │  │ ┌──────▼──────┐ │  └─────────────────────┘
         │  │  PostgreSQL   │  │  │ │ PostgreSQL  │ │
         │  │  (Quotes DB)  │  │  │ │(Payments DB)│ │
         │  │  TDE + CMK    │  │  │ │TDE+ColumnEnc│ │
         │  └───────────────┘  │  │ └──────┬──────┘ │
         └─────────┬───────────┘  └────────│─────────┘
                   │                        │
                   │     OUTBOX             │ mTLS / OAuth2
                   │                        ▼
         ┌─────────▼────────────────────────────────────────┐
         │            AZURE SERVICE BUS                      │
         │  Topics: QuoteBound · PaymentCaptured ·          │
         │          PaymentFailed · PolicyIssued ·           │
         │          AgentAction (audit)                      │
         └──────────┬───────────────────┬────────────────────┘
                    │                   │
         ┌──────────▼──────┐  ┌─────────▼──────────┐
         │  NOTIFICATION   │  │   POLICY SERVICE   │
         │    SERVICE      │  │   (out of scope)   │
         │ (Email / SMS)   │  └────────────────────┘
         └─────────────────┘
                    │
         ┌──────────▼──────────────────────────────────────┐
         │           PAYMENT GATEWAY (External)            │
         │         Stripe / Adyen (PCI-DSS Level 1)        │
         │  Hosted payment page · Tokenisation · 3DS2      │
         └─────────────────────────────────────────────────┘

         ┌─────────────────────────────────────────────────┐
         │              OBSERVABILITY PLANE                │
         │  OTel Collector → Azure Monitor + App Insights  │
         │  Azure Managed Grafana · PagerDuty Alerting     │
         │  Log Analytics (WORM for audit/payment logs)    │
         └─────────────────────────────────────────────────┘

         ┌─────────────────────────────────────────────────┐
         │               SECRETS & CONFIG                  │
         │  Azure Key Vault (CMK, API keys, certs)         │
         │  Azure App Configuration (feature flags, config)│
         │  cert-manager (mTLS cert rotation)              │
         └─────────────────────────────────────────────────┘
```

---

## 12. Trade-offs & Assumptions

### Assumptions

1. Quotation and Payment microservices expose synchronous REST APIs internally.
2. The Payment Gateway (e.g. Stripe/Adyen) supports hosted payment pages — no card data flows through any system component.
3. An existing Customer Service manages customer profiles and agent-customer relationships.
4. A Policy Service (out of scope) handles policy issuance downstream of a successful payment.
5. All services are containerised and deployable to AKS.
6. The platform operates in a regulated insurance market (UK/EU) — GDPR and FCA compliance applies.

### Key Trade-offs

| Decision | Alternative considered | Rationale |
|---|---|---|
| Two separate BFFs | Single BFF with client-type routing | Avoids a growing "God BFF"; independent deployability and scaling; clear ownership boundaries |
| Saga choreography | Saga orchestration (central coordinator) | Lower coupling; avoids a single point of failure; suits event-driven architecture; more complex to trace (mitigated by distributed tracing) |
| Hosted payment page | iframe / client-side tokenisation | Removes system from PCI-DSS scope entirely; simpler security posture; slight UX trade-off acceptable |
| Dapr service mesh | Istio / Linkerd | Lower operational complexity; built-in state management and pub/sub abstractions; tighter Azure integration |
| Azure AD B2C (customer IdP) | Auth0 / Okta | Native Azure integration; cost-effective at scale; strong GDPR compliance posture |
| Async webhook processing | Synchronous payment confirmation | Payment gateways cannot guarantee synchronous capture; webhooks are the industry standard; idempotency handles retries |

### Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Saga compensation failure (partial rollback) | Low | High | Dead-letter queue monitoring + manual remediation runbook; compensating transaction retry with exponential backoff |
| Payment gateway outage | Low | High | Circuit breaker; fallback to queued processing; customer notification; SLA monitoring |
| PII data breach | Very Low | Critical | Column encryption, access logging, Key Vault CMK, data minimisation, WORM audit logs |
| BFF becomes a bottleneck | Medium | Medium | HPA + Redis caching; BFFs are stateless and horizontally scalable; load test at 2x peak capacity |
| JWT token theft | Low | High | Short TTL (15 min) + refresh tokens; refresh token rotation; anomaly detection on token reuse from different IP |

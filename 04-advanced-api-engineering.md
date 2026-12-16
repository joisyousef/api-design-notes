# 04 --- Advanced API Engineering

> These topics extend the source article. They are additional
> engineering guidance grounded in HTTP standards, OpenAPI, Google API
> design guidance, and OWASP.

## 1. Idempotency keys for retry-safe creation

HTTP defines PUT and DELETE as idempotent, but POST is not guaranteed to
be. Real systems still need safe retries for operations such as creating
an order or initiating a payment.

Problem: 1. Client sends `POST /payments`. 2. Server creates the
payment. 3. Network drops before the client receives the response. 4.
Client cannot tell whether the payment was created. 5. Retrying naively
might create a second payment.

An **idempotency key** lets the client identify retries of the same
logical operation:

``` http
POST /payments
Idempotency-Key: 4a62f9f2-...
Content-Type: application/json

{
  "orderId": "order_123",
  "amount": 2500,
  "currency": "EGP"
}
```

Typical server design:

-   Scope the key to the authenticated principal/tenant and operation.
-   Persist the key, request fingerprint, processing state, and result.
-   Enforce uniqueness atomically.
-   Same key + same request → return the original result (or current
    operation state).
-   Same key + different request → reject with a conflict.
-   Define key retention/expiry and concurrent duplicate behavior.

An idempotency key is an application-level contract, not a magic HTTP
header standardized for every API. Document it and test it under
concurrency.

## 2. Optimistic concurrency: ETag and If-Match

Imagine two support agents load the same ticket:

-   Agent A sees version 7.
-   Agent B sees version 7.
-   Agent A updates it to version 8.
-   Agent B submits an old representation and accidentally overwrites
    A's work.

Use an entity tag (ETag) as a representation validator:

``` http
GET /tickets/ticket_123
```

``` http
HTTP/1.1 200 OK
ETag: "ticket-v7"
```

Client updates only if the resource still matches that version:

``` http
PATCH /tickets/ticket_123
If-Match: "ticket-v7"
Content-Type: application/merge-patch+json

{ "status": "resolved" }
```

If the version has changed, reject the update with:

``` http
HTTP/1.1 412 Precondition Failed
```

This prevents lost updates. The server must check the precondition and
apply the update atomically; a separate read then write without
concurrency control still has a race.

ETags can also support cache validation with `If-None-Match` and
`304 Not Modified`. See [RFC
9110](https://www.rfc-editor.org/rfc/rfc9110.html).

## 3. Standardized error responses: RFC 9457

Do not make every endpoint invent a different error format. RFC 9457
defines Problem Details for HTTP APIs, commonly using
`application/problem+json`.

Example:

``` http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
```

``` json
{
  "type": "https://api.example.com/problems/ticket-already-closed",
  "title": "Ticket cannot be modified",
  "status": 409,
  "detail": "The ticket is already closed.",
  "instance": "/tickets/ticket_123",
  "code": "TICKET_ALREADY_CLOSED"
}
```

Core members include:

-   `type`: identifier for the problem type.
-   `title`: short human-readable summary.
-   `status`: HTTP status code (the actual HTTP status remains
    authoritative).
-   `detail`: occurrence-specific explanation safe for the client.
-   `instance`: identifier for this occurrence.

You may add extension members such as a stable application error code or
validation errors.

**Security:** never return stack traces, SQL queries, internal
hostnames, secrets, tokens, or sensitive implementation details. Problem
Details is an API error contract, not a debugging dump.

Specification: [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html).
It obsoletes RFC 7807.

## 4. Caching

Caching reduces latency, bandwidth, and backend load, but incorrect
caching can leak private data or serve stale data.

Useful response headers:

``` http
Cache-Control: public, max-age=60
ETag: "tickets-page-v12"
```

For user-specific data, a safer starting point is often:

``` http
Cache-Control: private, no-cache
```

For highly sensitive data, consider `no-store` according to the threat
model and requirements.

Important concepts:

-   `max-age`: freshness lifetime.
-   `no-cache`: may store, but must revalidate before reuse.
-   `no-store`: do not store the response.
-   `private`: shared caches must not store it.
-   `Vary`: identifies request headers that affect representation
    selection.
-   `ETag` / `If-None-Match`: validate a cached representation.
-   `304 Not Modified`: reuse the cached body because it remains valid.

Never assume a cache key includes every header that affects
authorization or tenant selection. Configure `Vary`/cache policy
correctly or do not shared-cache that response.

Reference: [RFC 9111 --- HTTP
Caching](https://www.rfc-editor.org/rfc/rfc9111.html).

## 5. Rate limiting and resource protection

Rate limiting protects availability and fairness. Limits may be applied
per user, API key, tenant, IP, endpoint, or a combination.

A rate-limited response commonly uses:

``` http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/problem+json
```

Design decisions:

-   Define what is counted (requests, cost units, concurrent jobs,
    bytes).
-   Apply stricter limits to expensive operations.
-   Enforce request body, upload, page-size, and execution-time limits.
-   Use quotas for longer-term consumption where appropriate.
-   Return clear retry guidance.
-   Avoid leaking whether a sensitive account or resource exists through
    limit behavior.

Do not treat rate limiting as the only defense against resource
exhaustion. Bound expensive queries, payload sizes, concurrency, and
downstream calls too.

## 6. Authentication vs authorization

-   **Authentication:** who is making the request?
-   **Authorization:** what is this identity allowed to do?

For each endpoint, enforce:

1.  Function-level permission: may this caller perform this operation?
2.  Object-level permission: may this caller access this specific
    ticket/order?
3.  Property-level permission: may this caller read or modify these
    fields?

Example: knowing `/orders/order_123` must not let a user read another
customer's order. Do not rely on unguessable IDs alone.

Also: - Validate JWT signature, issuer, audience, expiry, and allowed
algorithms. - Use least privilege and short-lived credentials where
appropriate. - Do not trust user IDs or tenant IDs in request bodies
without binding them to the authenticated identity. - Avoid mass
assignment: map allowed request fields explicitly rather than copying
arbitrary JSON into a database model. - Protect sensitive business flows
(e.g. password reset, ticket creation, payment initiation) against
automation and abuse. - Keep secrets out of URLs and logs.

Use OWASP API Security Top 10 as a threat checklist, especially BOLA
(broken object-level authorization), broken authentication,
property-level authorization, unrestricted resource consumption, and
broken function-level authorization.

Reference: [OWASP API Security Top
10](https://owasp.org/www-project-api-security/).

## 7. Retries, timeouts, and resilience

A retry policy can improve reliability or amplify an outage.

Rules of thumb:

-   Set timeouts for every network dependency.
-   Retry only transient failures.
-   Respect idempotency semantics; use idempotency keys for retryable
    POST workflows.
-   Use exponential backoff with jitter.
-   Bound the number of attempts and total elapsed time.
-   Do not retry permanent client errors such as most `4xx` responses.
-   Respect `Retry-After` when appropriate.
-   Avoid retries at every layer simultaneously; retry multiplication
    can overload a failing service.

Example backoff schedule (illustrative): 200 ms, 400 ms, 800 ms, each
with random jitter, capped by a maximum attempt/time budget.

For distributed workflows, use durable queues, outbox/inbox patterns,
and explicit state transitions rather than assuming a synchronous HTTP
request can guarantee end-to-end completion.

## 8. API contracts and OpenAPI

OpenAPI is a language-agnostic description of an HTTP API. It can
describe:

-   Paths and methods.
-   Parameters and request bodies.
-   Response schemas and status codes.
-   Authentication schemes.
-   Media types.
-   Examples and reusable components.

A **contract-first** workflow:

1.  Agree on the resource model and behavior.
2.  Write the OpenAPI contract.
3.  Review it with API consumers.
4.  Validate/lint the contract in CI.
5.  Generate docs and, where useful, client/server scaffolding.
6.  Implement the service.
7.  Test implementation against the contract.

The contract is not just documentation. It is an integration boundary
and a reviewable artifact.

Official specification: [OpenAPI
Specification](https://spec.openapis.org/oas/latest.html).

## 9. API observability and operational readiness

Measure API behavior from the caller's perspective.

Useful signals:

-   Request rate (traffic).
-   Error rate (4xx and 5xx, separated).
-   Latency percentiles (p50, p95, p99).
-   Saturation (CPU, memory, connection pools, queue depth).
-   Dependency latency and failure rates.
-   Async operation age and completion/failure counts.

Log structured metadata such as route template, method, status,
duration, trace ID, and service name. Avoid logging authorization
headers, credentials, payment data, or unnecessary personal information.

A healthy API is not just one that returns correct JSON; it is one that
can be operated, debugged, secured, and evolved.

## 10. API design decisions that need explicit answers

Before shipping an endpoint, decide:

-   What resource or domain operation does it represent?
-   Who owns the resource and its lifecycle?
-   What are the request/response schemas?
-   Which fields are writable, readable, immutable, or server-generated?
-   What are the success and failure status codes?
-   Is the operation safe/idempotent? Can it be retried?
-   How are duplicate submissions handled?
-   How is concurrent modification handled?
-   How is pagination ordered and continued?
-   What are the cache rules?
-   What authorization is required at function, object, and property
    levels?
-   What are the rate/body/time limits?
-   How will the endpoint be versioned and deprecated?
-   How will it be traced, monitored, and tested?

## Quick recall

-   **Idempotency key:** makes a logical POST retry safe when
    implemented and persisted correctly.
-   **ETag + If-Match:** prevents lost updates.
-   **RFC 9457:** consistent machine-readable HTTP errors.
-   **Cache-Control + ETag:** manage freshness and revalidation.
-   **429 + Retry-After:** communicate rate limiting.
-   **AuthN:** identity; **AuthZ:** permission.
-   **OpenAPI:** executable-quality contract/documentation foundation.
-   **Retries need timeouts, backoff, jitter, and idempotency.**

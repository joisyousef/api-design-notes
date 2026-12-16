# 03 --- Production API Design

This file collects the production-focused topics in the Microsoft
article and translates them into implementation decisions.

## 1. Long-running operations: asynchronous request-reply

Some operations take too long for a normal synchronous HTTP request:
generating a report, processing a bulk import, provisioning
infrastructure, or completing a complex workflow.

Do not keep the connection open indefinitely. Accept the work and expose
its progress.

### Flow

1.  Client submits the operation.
2.  Server validates and accepts it.
3.  Server returns `202 Accepted` and a status-resource URI in
    `Location`.
4.  Client polls the status resource (or uses a callback/webhook where
    appropriate).
5.  When complete, the status resource can direct the client to the
    result.

``` http
POST /reports
Content-Type: application/json

{ "period": "monthly" }
```

``` http
HTTP/1.1 202 Accepted
Location: /operations/op_789
Retry-After: 3
```

Poll:

``` http
GET /operations/op_789
```

``` json
{
  "id": "op_789",
  "status": "running",
  "createdAt": "2026-12-16T10:00:00Z"
}
```

After completion, the status endpoint can return a redirect such as
`303 See Other` with `Location: /reports/report_456`, or return a
completed operation representation that links to the result.

### Production considerations

-   Persist operation state; do not keep it only in process memory.
-   Define states such as `queued`, `running`, `succeeded`, `failed`,
    and `cancelled`.
-   Define retry, timeout, expiration, and cancellation behavior.
-   Make operation IDs unguessable enough and still enforce
    authorization.
-   Avoid clients polling too aggressively; document polling intervals
    and consider `Retry-After`.
-   Ensure duplicate submissions do not accidentally create duplicate
    business effects.

## 2. Pagination

Pagination prevents an API from returning an unbounded collection in one
response.

### Offset pagination

``` http
GET /tickets?limit=25&offset=50
```

-   `limit`: maximum number of records requested.
-   `offset`: number of records to skip.
-   Set a default and enforce a maximum page size.
-   Validate negative, malformed, and excessively large values.

Example response:

``` json
{
  "items": [],
  "limit": 25,
  "offset": 50,
  "total": 137
}
```

**Trade-off:** offset pagination is easy to understand, but deep offsets
can be expensive and concurrent inserts/deletes can cause duplicates or
skipped records between pages.

### Cursor/keyset pagination (advanced)

``` http
GET /tickets?limit=25&cursor=eyJjcmVhdGVkQXQiOi...
```

The cursor represents a stable position, often based on an ordered
unique key such as `(createdAt, id)`. It is generally better for large,
frequently changing collections.

A cursor should be opaque to clients. The API should define ordering and
whether the cursor is bound to the applied filters.

Example response:

``` json
{
  "items": [],
  "nextCursor": "opaque-token",
  "hasMore": true
}
```

## 3. Filtering, sorting, and field selection

Filtering narrows the collection:

``` http
GET /orders?status=shipped&minCost=100
```

Sorting orders results:

``` http
GET /tickets?sort=-createdAt
```

Field selection reduces payload size:

``` http
GET /orders?fields=id,status,total
```

Production rules:

-   Allowlist filterable and sortable fields.
-   Validate sort direction and operators.
-   Never interpolate untrusted query values into SQL or database
    expressions.
-   Apply authorization before returning results, including when fields
    are selected.
-   Do not expose internal fields such as password hashes, payment
    provider secrets, or internal risk scores.
-   Define stable default ordering; pagination without deterministic
    ordering is unreliable.
-   Consider cache behavior: query parameters often form part of a cache
    key.

## 4. Partial responses and binary resources

For large files/images, support byte ranges when clients need resumable
or partial downloads.

-   `HEAD` obtains metadata without the representation body.
-   `Accept-Ranges: bytes` advertises range support.
-   `Range: bytes=0-2499` requests a portion.
-   `206 Partial Content` indicates a partial response.
-   `Content-Range` explains which bytes were returned.

Do not confuse this with a `fields` query parameter. Field projection
chooses JSON properties; byte ranges choose a segment of a
representation.

## 5. Versioning and compatibility

An API evolves while clients may not. A breaking change can break a
mobile app or partner integration that cannot be upgraded immediately.

### What is usually additive?

Often non-breaking, if clients tolerate unknown fields:

-   Add an optional response property.
-   Add a new endpoint.
-   Add a new optional query parameter with a safe default.

Potentially breaking:

-   Remove or rename a property.
-   Change a property's type or meaning.
-   Make an optional request field required.
-   Change an existing status code or error contract.
-   Change authorization behavior unexpectedly.
-   Change ordering or pagination semantics clients rely on.

### Common versioning strategies

  -------------------------------------------------------------------------------------------
  Strategy                Example                                     Main trade-off
  ----------------------- ------------------------------------------- -----------------------
  URI                     `/v2/tickets/123`                           Easy to
                                                                      see/route/cache;
                                                                      version appears in
                                                                      links

  Query                   `/tickets/123?api-version=2`                Same path; query
                                                                      parsing and cache-key
                                                                      implications

  Custom header           `API-Version: 2`                            Clean URI; caches must
                                                                      vary correctly

  Media type              `Accept: application/vnd.example.v2+json`   Explicit representation
                                                                      negotiation; more
                                                                      complex tooling
  -------------------------------------------------------------------------------------------

There is no universally correct strategy. Pick one, document it, and
define a deprecation/support policy.

### Practical compatibility rules

-   Prefer additive evolution.
-   Do not change the meaning of an existing field.
-   Keep old versions available for a published support window.
-   Announce deprecations and provide migration documentation.
-   Measure usage before removing a version.
-   Test contract compatibility in CI.

## 6. Multitenancy

A multitenant API serves multiple organizations/tenants. Tenant
isolation must be enforced on every relevant read and write.

Common tenant identification mechanisms:

1.  **Subdomain/domain:** `https://acme.api.example.com/orders`
2.  **Header:** `X-Tenant-ID: acme`
3.  **JWT claim:** authenticated token carries a tenant claim.
4.  **Path:** `/tenants/acme/orders`

Each has trade-offs for routing, caching, and API design. The key rule
is that tenant context must be trusted and authorized, not blindly
accepted from a client-supplied value.

### Security warning

A client sending `X-Tenant-ID: acme` does not prove it belongs to tenant
`acme`. Resolve tenant context through authenticated identity and
enforce membership/permissions server-side.

Cache keys must vary by tenant context when the response is
tenant-specific. Otherwise, a shared cache could serve one tenant's data
to another.

## 7. Distributed tracing and correlation

In microservices, a single request can cross an API gateway, auth
service, orders service, payments service, message broker, and database.

A correlation/trace context helps connect the events.

Example:

``` http
GET /orders/order_123
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

Use W3C Trace Context (`traceparent`, and optionally `tracestate`) where
possible rather than inventing a new tracing format. A correlation ID
can still be useful as an application-level identifier.

Good observability includes:

-   Trace/span IDs in logs.
-   Request duration and outcome metrics.
-   Dependency spans for downstream calls.
-   No secrets or sensitive personal data in trace attributes.
-   Propagation across asynchronous message boundaries where supported.

A trace ID is not an authorization token and should not be trusted as
identity.

## Quick recall

-   **Long operation:** return `202`, expose operation status, then
    link/redirect to result.
-   **Pagination:** bound collection size; cursor pagination helps with
    large/changing datasets.
-   **Filtering/sorting:** validate and allowlist fields.
-   **Versioning:** protect existing clients; additive changes are
    safer.
-   **Multitenancy:** resolve and authorize tenant context on every
    request.
-   **Tracing:** propagate trace context across service boundaries.

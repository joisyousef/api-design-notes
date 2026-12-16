# API Design --- Study Notes

A practical study guide for designing understandable, evolvable, secure,
and reliable HTTP APIs.

> **Learning rule:** Learn the HTTP semantics first, then design
> resources and contracts, then add production concerns. Do not memorize
> endpoint examples without understanding the guarantees behind them.

## Contents

1.  [REST foundations and resource
    design](01-rest-foundations-and-resources.md)
2.  [HTTP methods, representations, and status
    codes](02-http-methods-and-representations.md)
3.  [Production API design](03-production-api-design.md)
4.  [Advanced API engineering](04-advanced-api-engineering.md)
5.  [Revision checklist](05-revision-checklist.md)

## Source and scope

-   **Article-derived core:** Microsoft's *Web API Design Best
    Practices* (REST concepts, resource URIs, methods, async requests,
    pagination/filtering, partial responses, HATEOAS, versioning,
    multitenancy, tracing, Richardson Maturity Model, OpenAPI).
-   **Advanced extensions:** Additional engineering guidance from IETF
    RFCs, the OpenAPI specification, Google Cloud API Design Guide, and
    OWASP API Security guidance. These are explicitly marked as advanced
    material rather than being attributed to the Microsoft article.

## Suggested study order

1.  Read files 01 and 02. Be able to explain every HTTP method without
    looking.
2.  Read file 03 and apply its checklist to a real API.
3.  Read file 04 slowly; implement the ideas in a small service.
4.  Use file 05 for spaced revision and interview preparation.

## Running example

Examples use a ticketing system:

-   `tickets` are resources.
-   `orders` represent purchase attempts or orders.
-   `payments` represent payment records.
-   A user can only access resources they are authorized to access.

This is illustrative; the correct API contract depends on the business
rules.

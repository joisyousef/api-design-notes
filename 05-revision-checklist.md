# 05 --- API Design Revision Checklist

Use this as a spaced-repetition sheet. Try to answer each prompt before
opening the detailed notes.

## Fundamentals

-   [ ] Define REST in your own words. Is every JSON-over-HTTP API
    RESTful?
-   [ ] Explain resource vs URI vs representation.
-   [ ] Why should paths usually use nouns and plural collection names?
-   [ ] Explain why an API should not expose its database schema.
-   [ ] Explain statelessness without saying "the server stores no
    data."
-   [ ] What is HATEOAS?
-   [ ] Name the four Richardson Maturity Model levels.

## HTTP semantics

-   [ ] Explain GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS.
-   [ ] Define safe and idempotent. Give examples.
-   [ ] When do you return 200, 201, 202, and 204?
-   [ ] Difference between 401 and 403?
-   [ ] Difference between 409 and 412?
-   [ ] Difference between Content-Type and Accept?
-   [ ] Explain JSON Merge Patch vs JSON Patch.
-   [ ] What does 206 Partial Content mean?

## Production design

-   [ ] Design an asynchronous request-reply workflow.
-   [ ] Compare offset and cursor pagination.
-   [ ] Why must sort/filter fields be allowlisted?
-   [ ] Name breaking and non-breaking API changes.
-   [ ] Compare URI, query, header, and media-type versioning.
-   [ ] Explain how tenant context is resolved and authorized.
-   [ ] Explain how trace context crosses microservices.

## Advanced engineering

-   [ ] How does an idempotency key prevent duplicate payment creation?
-   [ ] How do ETag and If-Match prevent lost updates?
-   [ ] What is RFC 9457 Problem Details?
-   [ ] Explain Cache-Control, ETag, and 304.
-   [ ] When should an API return 429?
-   [ ] Explain authentication vs function/object/property
    authorization.
-   [ ] Why can retries worsen an outage?
-   [ ] What belongs in an OpenAPI contract?
-   [ ] What are the four golden signals commonly used in service
    monitoring?

## Design exercise: Ticketing API

Design an API for these use cases:

1.  Create a ticket.
2.  List the caller's tickets with filtering and pagination.
3.  Retrieve a ticket.
4.  Update ticket title/description.
5.  Change ticket status.
6.  Assign a ticket to an agent.
7.  Add a comment.
8.  Close a ticket.
9.  Export a large ticket report asynchronously.

For each operation, write:

-   HTTP method and URI.
-   Authentication and authorization rules.
-   Request and response examples.
-   Success and error status codes.
-   Idempotency/retry behavior.
-   Pagination/concurrency/cache implications.
-   OpenAPI operation definition.

### Example starting point

  Use case                            Method   URI
  ----------------------------------- -------- ---------------------------------
  Create ticket                       POST     `/tickets`
  List tickets                        GET      `/tickets?status=open&limit=25`
  Get ticket                          GET      `/tickets/{ticketId}`
  Replace ticket                      PUT      `/tickets/{ticketId}`
  Partially update ticket             PATCH    `/tickets/{ticketId}`
  Delete ticket (if domain permits)   DELETE   `/tickets/{ticketId}`
  Add comment                         POST     `/tickets/{ticketId}/comments`
  Start export                        POST     `/ticket-exports`
  Check export                        GET      `/operations/{operationId}`

These are starting conventions, not a substitute for domain analysis.
For example, closing a ticket may be better modeled as a domain
transition than a generic field update if the workflow has business
rules.

## References

### Main article

-   [Microsoft --- Web API Design Best
    Practices](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)

### Standards and advanced references

-   [RFC 9110 --- HTTP
    Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
-   [RFC 9111 --- HTTP
    Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
-   [RFC 9457 --- Problem Details for HTTP
    APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
-   [RFC 5789 --- PATCH
    Method](https://www.rfc-editor.org/rfc/rfc5789.html)
-   [RFC 7396 --- JSON Merge
    Patch](https://www.rfc-editor.org/rfc/rfc7396.html)
-   [RFC 6902 --- JSON
    Patch](https://www.rfc-editor.org/rfc/rfc6902.html)
-   [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
-   [Google Cloud API Design
    Guide](https://cloud.google.com/apis/design)
-   [OWASP API Security
    Project](https://owasp.org/www-project-api-security/)

## One-minute summary

A strong API exposes **business resources**, uses **HTTP semantics
correctly**, returns **consistent representations and errors**, supports
**bounded and predictable collection access**, protects **identity,
objects, and fields**, handles **retries and concurrency**, and is
documented as a **versioned contract** that can be observed and operated
in production.

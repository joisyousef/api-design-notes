# 01 --- REST Foundations and Resource Design

## 1. What is a RESTful API?

A RESTful HTTP API applies REST architectural constraints to expose
resources through a uniform interface.

The important goals are:

-   **Platform independence:** a client can use the API without knowing
    the server's programming language, framework, or database.
-   **Loose coupling:** clients and servers can evolve independently
    when they honor a stable public contract.
-   **Stateless communication:** each request contains the context
    needed to process it; the server does not depend on hidden
    conversational state from a previous request.
-   **Uniform interface:** clients interact with resources using
    consistent identifiers, representations, and HTTP semantics.

### Remember

**REST is not CRUD with JSON.** It is an architectural style. A JSON API
that uses HTTP can still ignore important REST constraints.

## 2. Resource, URI, and representation

A **resource** is a business concept or thing exposed by the API: a
ticket, order, customer, payment, or collection of tickets.

A **URI** identifies the resource:

``` http
GET /api/v1/tickets/ticket_123
```

A **representation** is the data returned for that resource, commonly
JSON:

``` json
{
  "id": "ticket_123",
  "title": "Cannot sign in",
  "status": "open",
  "createdAt": "2026-12-16T10:00:00Z"
}
```

Do not confuse the resource with its representation:

-   Resource: the ticket as a domain concept.
-   URI: its identifier on the API.
-   Representation: the JSON (or another media type) sent over HTTP.

The public representation does not have to mirror a database document or
table.

## 3. Design resource-oriented URIs

Prefer **nouns** over action verbs. HTTP methods express the action.

  Prefer                  Avoid
  ----------------------- ---------------------------
  `POST /tickets`         `POST /create-ticket`
  `GET /tickets/123`      `GET /get-ticket/123`
  `DELETE /tickets/123`   `POST /delete-ticket/123`

Use plural collection names consistently:

-   `/tickets` --- collection
-   `/tickets/123` --- one ticket
-   `/users/42/orders` --- orders associated with user 42

A collection and an individual item are different resources.

### Keep URI hierarchies shallow

A relationship can be represented as:

``` http
GET /customers/42/orders
GET /orders/900/products
```

Avoid deeply nested paths such as:

``` text
/customers/42/orders/900/products/7/reviews
```

Deep paths couple the API to the current relationship structure. Once a
client knows an order ID, it should generally be possible to address
`/orders/900` directly.

**Rule of thumb:** keep paths around `collection/item/collection`; use
links or direct resource identifiers for further navigation.

## 4. Model business resources, not database tables

The API is a boundary around the domain, not a remote database browser.

Bad design exposes persistence details:

``` text
GET /ticket_documents
GET /user_ticket_join_table
```

Better design exposes business concepts:

``` text
GET /tickets
GET /users/42/tickets
```

Why this matters:

-   Database schema changes do not automatically become API breaking
    changes.
-   Internal fields are less likely to leak.
-   Authorization can be expressed in business terms.
-   The API can aggregate data from multiple services or tables.

Use a mapping layer (DTOs, serializers, presenters, or equivalent)
between internal models and public representations.

## 5. Avoid chatty APIs --- but do not over-fetch

A **chatty API** forces clients to make many small requests to assemble
one screen or workflow.

Example:

1.  Fetch an order.
2.  Fetch its customer.
3.  Fetch each order item.
4.  Fetch each product separately.

Possible improvements include a purpose-built representation, embedding
selected related data, or a batch/read endpoint.

But avoid returning huge objects that contain data the client does not
need. This is the trade-off:

-   Too many tiny requests → latency, network overhead, load.
-   One enormous response → over-fetching, bandwidth, serialization
    cost, expensive queries.

Design around common client use cases while keeping resource boundaries
meaningful.

## 6. Non-resource operations

Not every business operation maps naturally to CRUD on a resource. The
article permits carefully chosen function-like endpoints for such cases.

Example:

``` http
GET /calculator/add?operand1=99&operand2=1
```

Use action-style endpoints sparingly. For domain operations, consider
whether the action creates or changes a meaningful resource:

``` http
POST /orders/123/cancellation
```

or model a command/resource explicitly when that better expresses the
domain. Do not force every workflow into CRUD.

## 7. Statelessness

Every request should carry the information required to process it, such
as:

-   Authentication credentials/token.
-   Resource identifier.
-   Request body and query parameters.
-   Relevant conditional headers.
-   Correlation/trace context where applicable.

A server may store durable business state (orders, tickets, payment
records). **Stateless does not mean the application stores no data.** It
means the server does not rely on hidden per-client session state to
understand the next request.

Example: do not require a request to reach the same application instance
because that instance remembers an in-memory shopping-cart conversation.
Persist the cart as a resource or carry the required state in the
request.

## 8. Hypermedia and HATEOAS

HATEOAS means **Hypermedia as the Engine of Application State**. A
response can include links describing related resources and available
transitions.

Illustrative response:

``` json
{
  "id": "order_123",
  "status": "pending",
  "links": [
    { "rel": "self", "href": "/orders/order_123" },
    { "rel": "payment", "href": "/orders/order_123/payment" },
    { "rel": "cancel", "href": "/orders/order_123/cancellation" }
  ]
}
```

The links offered can vary with resource state. A paid order might not
expose a cancellation link.

Important distinction:

-   A link tells a client where a related resource or transition can be
    found.
-   The server must still authenticate and authorize every operation.
-   A link is not a security control.

The Microsoft article notes that there is no single general-purpose
HATEOAS representation standard; the example format is illustrative.

## 9. Richardson Maturity Model

  Level   What the API does
  ------- ------------------------------------------------------------------
  0       One endpoint/URI; operations are commonly tunneled through POST.
  1       Separate URIs identify resources.
  2       Uses HTTP methods and status codes according to their semantics.
  3       Adds hypermedia controls (HATEOAS).

Many practical HTTP APIs operate around Level 2. Level 3 is the model's
highest REST maturity level.

Do not confuse the model with a universal quality score. A well-designed
API still needs security, reliability, clear contracts, and good
operations.

## Quick recall

-   **Resource** = business thing.
-   **URI** = resource identifier.
-   **Representation** = serialized view of the resource.
-   **Nouns in paths; HTTP verbs in methods.**
-   **Stateless** = each request carries its processing context, not
    that the system has no persistence.
-   **HATEOAS** = responses can guide clients through available
    transitions.
-   **Do not expose database structure as your public contract.**

## Self-test

1.  What is the difference between a resource and its representation?
2.  Why is `POST /create-ticket` usually weaker than `POST /tickets`?
3.  Why can deeply nested URIs become difficult to maintain?
4.  Does statelessness mean the server cannot store orders?
5.  What does HATEOAS add beyond ordinary resource links?

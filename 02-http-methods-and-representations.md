# 02 --- HTTP Methods, Representations, and Status Codes

## 1. Think in HTTP semantics

HTTP methods are not arbitrary labels. They communicate the intended
semantics of a request to clients, servers, proxies, caches, and other
intermediaries.

### Common methods

  --------------------------------------------------------------------------
  Method          Typical intent                  Safe?          Idempotent?
  --------------- ---------------- -------------------- --------------------
  `GET`           Retrieve a                        Yes                  Yes
                  representation                        

  `HEAD`          Retrieve headers                  Yes                  Yes
                  as for GET,                           
                  without response                      
                  body                                  

  `POST`          Submit data for                    No       Not guaranteed
                  processing;                           
                  commonly create                       
                  under a                               
                  collection                            

  `PUT`           Create/replace                     No                  Yes
                  the state of the                      
                  target resource                       

  `PATCH`         Apply partial                      No       Not guaranteed
                  modifications                         

  `DELETE`        Remove the                         No                  Yes
                  target resource                       

  `OPTIONS`       Discover                          Yes                  Yes
                  communication                         
                  options                               
  --------------------------------------------------------------------------

**Safe** means the client does not request a state change.
**Idempotent** means repeating the same request has the same intended
effect as performing it once. Idempotency does not mean the response
must be byte-for-byte identical, nor does it prohibit logging or
metrics.

The HTTP standard defines PUT, DELETE, and safe methods as idempotent.
Do not assume every PATCH or POST is idempotent. See [RFC
9110](https://www.rfc-editor.org/rfc/rfc9110.html).

## 2. GET --- read

``` http
GET /tickets/ticket_123
```

-   Retrieves a representation.
-   Must not be used to perform a business state change.
-   Responses are generally cacheable unless cache directives or other
    rules say otherwise.
-   Common outcomes: `200 OK`, `404 Not Found`.

For a collection with no matching records, a common API convention is
`200 OK` with an empty array:

``` json
{ "items": [], "total": 0 }
```

The source article also lists `204 No Content` as a possible empty
response. Choose one consistent contract; an empty collection is often
easier for clients to consume as `200 []`.

## 3. POST --- submit/create/process

Create a ticket by posting to the collection:

``` http
POST /tickets
Content-Type: application/json

{
  "title": "Cannot sign in",
  "description": "Password reset is not working"
}
```

The server usually assigns the new resource ID and URI.

Successful creation:

``` http
HTTP/1.1 201 Created
Location: /tickets/ticket_123
Content-Type: application/json
```

``` json
{
  "id": "ticket_123",
  "title": "Cannot sign in",
  "status": "open"
}
```

Common status codes:

-   `201 Created` --- resource created; provide its URI in `Location`.
-   `200 OK` --- processing succeeded and a representation/result is
    returned, but no new resource was created.
-   `204 No Content` --- processing succeeded and there is no response
    body.
-   `400 Bad Request` --- request is invalid.
-   `405 Method Not Allowed` --- method is not supported for this target
    resource.

POST is also useful for operations whose semantics are defined by the
target resource, not only creation.

## 4. PUT --- replace

``` http
PUT /tickets/ticket_123
Content-Type: application/json

{
  "title": "Cannot sign in",
  "description": "Updated details",
  "status": "open"
}
```

PUT targets a known resource URI and supplies its desired complete
representation. If the resource exists, its state is replaced; the
server may support creation at that URI if it is absent.

-   Use POST when the server chooses the new resource URI.
-   Use PUT when the client knows the target URI and wants to
    create/replace that resource.
-   PUT is idempotent by HTTP semantics.
-   Do not casually treat a partial body as a full replacement; define
    the contract clearly.

Possible success responses: `200`, `201`, or `204`. A state conflict can
be represented by `409 Conflict` when appropriate.

## 5. PATCH --- partial modification

PATCH applies a set of changes to an existing resource:

``` http
PATCH /tickets/ticket_123
Content-Type: application/merge-patch+json

{
  "status": "resolved"
}
```

Only the specified fields are changed. PATCH semantics depend on the
patch document media type.

### JSON Merge Patch

Media type: `application/merge-patch+json`

-   Object members describe fields to add or replace.
-   A member set to `null` means remove that member.
-   This makes Merge Patch unsuitable when explicit `null` must be
    distinguishable from deletion.

### JSON Patch

Media type: `application/json-patch+json`

JSON Patch is an ordered list of operations such as `add`, `remove`,
`replace`, `move`, `copy`, and `test`.

``` json
[
  { "op": "replace", "path": "/status", "value": "resolved" },
  { "op": "test", "path": "/priority", "value": "high" }
]
```

Specifications: - [RFC 5789 --- PATCH
Method](https://www.rfc-editor.org/rfc/rfc5789.html) - [RFC 7396 ---
JSON Merge Patch](https://www.rfc-editor.org/rfc/rfc7396.html) - [RFC
6902 --- JSON Patch](https://www.rfc-editor.org/rfc/rfc6902.html)

Possible outcomes: `200`, `204`, `400` (malformed patch), `409` (cannot
apply in current state), `415` (unsupported patch media type).

**Important:** PATCH is not automatically idempotent. A patch that sets
`status` to `resolved` may be repeatable in effect; a patch that
increments a counter is not. Define and test the semantics.

## 6. DELETE --- remove

``` http
DELETE /tickets/ticket_123
```

Common outcomes:

-   `204 No Content` --- deletion succeeded; no response body.
-   `200 OK` --- deletion succeeded and a response representation is
    returned.
-   `404 Not Found` --- target does not exist (some APIs intentionally
    return the same response for absent and already-deleted resources).

DELETE is idempotent in intended effect: deleting the same resource
repeatedly does not make it "more deleted." The response can differ
between the first and later request.

## 7. Status codes: choose the meaning, not the number you remember

  -----------------------------------------------------------------------
  Code                    Meaning                 Typical API use
  ----------------------- ----------------------- -----------------------
  `200`                   OK                      Successful read or
                                                  operation with response
                                                  body

  `201`                   Created                 New resource created

  `202`                   Accepted                Work accepted but not
                                                  completed

  `204`                   No Content              Success with no
                                                  response body

  `206`                   Partial Content         Requested range of a
                                                  representation

  `301/302/303/307/308`   Redirection             Resource/operation has
                                                  another location or
                                                  retrieval target

  `304`                   Not Modified            Conditional GET says
                                                  cached representation
                                                  is still valid

  `400`                   Bad Request             Malformed/invalid
                                                  request

  `401`                   Unauthorized            Missing/invalid
                                                  authentication
                                                  credentials

  `403`                   Forbidden               Authenticated (or
                                                  identified) caller
                                                  lacks permission

  `404`                   Not Found               Resource absent or
                                                  intentionally concealed

  `405`                   Method Not Allowed      Method unsupported for
                                                  target; include `Allow`
                                                  where applicable

  `406`                   Not Acceptable          No acceptable response
                                                  representation

  `409`                   Conflict                Request conflicts with
                                                  current resource/domain
                                                  state

  `412`                   Precondition Failed     Conditional request
                                                  precondition failed

  `415`                   Unsupported Media Type  Request content
                                                  type/patch format
                                                  unsupported

  `422`                   Unprocessable Content   Syntax understood but
                                                  instructions/content
                                                  cannot be processed
                                                  (use consistently)

  `429`                   Too Many Requests       Rate limit exceeded

  `500`                   Internal Server Error   Unexpected server
                                                  failure

  `502`                   Bad Gateway             Gateway received
                                                  invalid upstream
                                                  response

  `503`                   Service Unavailable     Temporarily unable to
                                                  handle request

  `504`                   Gateway Timeout         Gateway did not receive
                                                  timely upstream
                                                  response
  -----------------------------------------------------------------------

Remember: `401` is about authentication; `403` is about permission.
Avoid returning `200` for every outcome and burying failures in a custom
JSON field.

## 8. Content negotiation and media types

A media type describes the format of the representation.

Request `Content-Type` tells the server what format the request body
uses:

``` http
POST /tickets
Content-Type: application/json
```

Request `Accept` tells the server which response formats the client can
accept:

``` http
GET /tickets/123
Accept: application/json
```

Typical media types:

-   `application/json`
-   `application/xml`
-   `application/merge-patch+json`
-   `application/json-patch+json`
-   `application/problem+json` for standardized problem details

If the request body format is unsupported, return
`415 Unsupported Media Type`. If none of the requested response formats
can be produced, return `406 Not Acceptable`.

## 9. HEAD and partial content

`HEAD` behaves like GET for response metadata but omits the body. It can
help a client inspect metadata before downloading a large resource.

For large binary resources, byte ranges can avoid downloading the whole
file:

``` http
GET /files/file_123
Range: bytes=0-2499
```

A partial response uses `206 Partial Content` and can include:

``` http
Accept-Ranges: bytes
Content-Range: bytes 0-2499/4580
```

Use range support when the resource and infrastructure genuinely benefit
from resumable or partial downloads.

## Quick recall

-   **POST:** server commonly chooses the new resource URI.
-   **PUT:** client targets a known URI and replaces its state;
    idempotent.
-   **PATCH:** applies a defined partial-change document.
-   **DELETE:** idempotent intended effect.
-   **Content-Type:** what I am sending.
-   **Accept:** what I can receive.
-   **201 + Location:** resource created.
-   **202:** accepted, not finished.
-   **401:** authenticate; **403:** not allowed.
-   **409:** state conflict; **412:** failed HTTP precondition.

## Self-test

1.  Why should a client not blindly retry every POST?
2.  What is the difference between PUT and PATCH?
3.  What does idempotency guarantee --- and what does it not guarantee?
4.  Which header identifies the request body's media type?
5.  When should an API return `202 Accepted`?

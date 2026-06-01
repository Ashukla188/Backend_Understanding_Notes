# HTTP Protocol and Backend Communication Fundamentals

## What is HTTP?

HTTP (HyperText Transfer Protocol) is the application-layer protocol used for communication between clients and servers on the web.

Examples:

- Browser → Backend API
- Mobile App → Backend API
- Frontend SPA → Microservices
- Service A → Service B

HTTP defines:

1. How requests are sent
2. How responses are returned
3. Message structure
4. Metadata (headers)
5. Status codes
6. Content formats

---

# Why HTTP Matters for Backend Engineers

Almost every backend application exposes or consumes HTTP APIs.

Understanding HTTP helps with:

- API Design
- Authentication
- Authorization
- Caching
- Performance Optimization
- Security
- Debugging Production Issues
- Load Balancing
- Reverse Proxies
- Microservice Communication

---

# HTTP Architecture

## Client-Server Model

HTTP follows a Client-Server architecture.

### Client

Initiates requests.

Examples:

- Browser
- Mobile App
- CLI Tool
- Another Backend Service

### Server

Processes requests and returns responses.

Examples:

- Node.js Server
- Spring Boot API
- Django Backend
- Go API Service

Example:

```text
Browser
   |
HTTP Request
   |
Backend Server
   |
HTTP Response
   |
Browser
```

---

# Stateless Nature of HTTP

HTTP is stateless.

Meaning:

Each request is independent.

The server does not automatically remember previous requests.

Example:

```http
GET /profile
```

The server does not know:

- Who sent it
- What previous requests were made

unless information is provided again.

Therefore requests usually contain:

- JWT Tokens
- Session IDs
- Cookies
- API Keys

---

## Benefits of Statelessness

### Simpler Servers

No need to maintain client memory.

### Better Scalability

Any server instance can process any request.

### Easier Load Balancing

Requests can be distributed across servers.

### Fault Tolerance

If one server crashes, another can handle the next request.

---

# HTTP vs HTTPS

## HTTP

Data is transmitted in plain text.

```text
Client ---- Data ---- Server
```

Anyone intercepting traffic can read it.

---

## HTTPS

HTTPS = HTTP + TLS

Data is encrypted before transmission.

```text
Client ==Encrypted Data== Server
```

Benefits:

- Confidentiality
- Integrity
- Authentication

Modern applications should always use HTTPS.

---

# Where HTTP Fits in the Network Stack

## OSI Model

```text
7 Application    <- HTTP
6 Presentation
5 Session
4 Transport      <- TCP / UDP
3 Network        <- IP
2 Data Link
1 Physical
```

HTTP operates at Layer 7 (Application Layer).

---

# HTTP and Transport Protocols

HTTP itself does not transfer packets.

It relies on transport protocols.

## TCP

Characteristics:

- Reliable
- Ordered delivery
- Connection-oriented
- Error checking

Most HTTP traffic historically uses TCP.

---

## UDP

Characteristics:

- Faster
- Connectionless
- No delivery guarantees

HTTP/3 uses UDP through QUIC.

---

# Evolution of HTTP Versions

| Version | Transport | Features |
|----------|-----------|-----------|
| HTTP/1.0 | TCP | New connection per request |
| HTTP/1.1 | TCP | Persistent connections |
| HTTP/2 | TCP | Multiplexing, header compression |
| HTTP/3 | UDP (QUIC) | Faster setup, better latency |

---

## HTTP/1.0

Every request creates a new TCP connection.

```text
Request 1 -> New TCP Connection
Request 2 -> New TCP Connection
Request 3 -> New TCP Connection
```

Very inefficient.

---

## HTTP/1.1

Introduced persistent connections.

```text
One TCP Connection
 ├─ Request 1
 ├─ Request 2
 ├─ Request 3
```

Benefits:

- Reduced latency
- Reduced connection overhead

---

## HTTP/2

Major improvements:

### Multiplexing

Multiple requests can be sent simultaneously over one connection.

```text
Connection
 ├─ Request A
 ├─ Request B
 ├─ Request C
```

### Header Compression

Reduces repetitive header transmission.

### Binary Framing

More efficient than plain text framing.

---

## HTTP/3

Built on QUIC over UDP.

Benefits:

- Faster connection establishment
- Better handling of packet loss
- Reduced latency
- Improved mobile network performance

---

# HTTP Message Structure

Every HTTP communication consists of:

1. Request
2. Response

---

# HTTP Request Structure

```http
GET /users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer token

<Request Body>
```

Components:

- Method
- URL
- Headers
- Body

---

# HTTP Response Structure

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 123
}
```

Components:

- Status Code
- Headers
- Body

---

# HTTP Headers

Headers are metadata sent alongside requests and responses.

Format:

```http
Header-Name: Value
```

Example:

```http
Content-Type: application/json
```

---

# Categories of Headers

## Request Headers

Provide information about the client.

Examples:

```http
Authorization: Bearer token
User-Agent: Chrome
Accept: application/json
```

---

## General Headers

Control message behavior.

Examples:

```http
Date
Connection
Cache-Control
```

---

## Representation Headers

Describe the resource body.

Examples:

```http
Content-Type
Content-Length
ETag
```

---

## Security Headers

Control browser security behavior.

Examples:

```http
Strict-Transport-Security
Content-Security-Policy
X-Frame-Options
```

---

# Important Headers Every Backend Engineer Should Know

## Authorization

```http
Authorization: Bearer JWT_TOKEN
```

Used for authentication.

---

## Content-Type

Specifies body format.

```http
Content-Type: application/json
```

Other examples:

```http
text/html
application/xml
multipart/form-data
```

---

## Accept

Specifies formats accepted by client.

```http
Accept: application/json
```

---

## User-Agent

Identifies client application.

```http
User-Agent: Chrome
```

---

## Content-Length

Specifies body size in bytes.

```http
Content-Length: 2048
```

---

# HTTP Methods

Methods define the action to perform.

---

## GET

Fetch data.

```http
GET /users/1
```

Characteristics:

- Safe
- Idempotent
- No body (by convention)

---

## POST

Create resources.

```http
POST /users
```

Characteristics:

- Has body
- Not idempotent

Calling twice may create two records.

---

## PUT

Replace an entire resource.

```http
PUT /users/1
```

Characteristics:

- Idempotent
- Full replacement

Example:

```json
{
  "name": "John",
  "email": "john@test.com"
}
```

---

## PATCH

Partially update a resource.

```http
PATCH /users/1
```

Example:

```json
{
  "email": "new@test.com"
}
```

### Important Note

PATCH is often treated as idempotent in practice but is **not guaranteed to be idempotent by specification**. It depends on implementation.

Example:

```json
{
  "email": "new@test.com"
}
```

Idempotent.

But:

```json
{
  "incrementCounter": true
}
```

Not idempotent.

---

## DELETE

Remove a resource.

```http
DELETE /users/1
```

Generally idempotent.

Deleting an already deleted resource should ideally leave the system in the same state.

---

## OPTIONS

Returns supported methods and capabilities.

Commonly used during CORS preflight.

---

# Idempotency

An operation is idempotent if executing it multiple times produces the same final state.

Examples:

### Idempotent

```http
GET
PUT
DELETE
```

### Non-Idempotent

```http
POST
```

---

# Safe vs Idempotent

### Safe Methods

Do not modify server state.

Examples:

```http
GET
HEAD
OPTIONS
```

### Idempotent Methods

May modify state but repeated execution results in the same final state.

Examples:

```http
PUT
DELETE
```

---

# CORS (Cross-Origin Resource Sharing)

## Same-Origin Policy

Browsers block requests across different origins by default.

Origin consists of:

```text
Protocol + Domain + Port
```

Example:

```text
https://app.com
https://api.app.com
```

Different origins.

---

# Simple Requests

Allowed directly.

Examples:

```http
GET
POST
HEAD
```

Browser sends:

```http
Origin: https://app.com
```

---

# Preflight Requests

For:

- PUT
- PATCH
- DELETE
- Custom headers

Browser first sends:

```http
OPTIONS
```

Example:

```http
OPTIONS /users
Origin: https://app.com
```

Server responds:

```http
Access-Control-Allow-Origin: https://app.com
Access-Control-Allow-Methods: PUT,DELETE
```

If approved, browser sends actual request.

---

# Common CORS Headers

```http
Access-Control-Allow-Origin
Access-Control-Allow-Methods
Access-Control-Allow-Headers
Access-Control-Allow-Credentials
```

---

# HTTP Status Codes

Status codes communicate request results.

---

## 1xx Informational

Examples:

```http
100 Continue
101 Switching Protocols
```

---

## 2xx Success

```http
200 OK
201 Created
204 No Content
```

---

## 3xx Redirection

```http
301 Moved Permanently
302 Found
304 Not Modified
```

---

## 4xx Client Errors

```http
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
405 Method Not Allowed
409 Conflict
429 Too Many Requests
```

### Difference Between 401 and 403

401:

```text
You are not authenticated.
```

403:

```text
You are authenticated but not authorized.
```

---

## 5xx Server Errors

```http
500 Internal Server Error
501 Not Implemented
502 Bad Gateway
503 Service Unavailable
504 Gateway Timeout
```

---

# HTTP Caching

Caching reduces:

- Latency
- Bandwidth
- Server load

---

# Cache-Control

Example:

```http
Cache-Control: max-age=60
```

Response remains valid for 60 seconds.

---

# ETag

Entity Tag uniquely identifies content version.

```http
ETag: "abc123"
```

---

# Conditional Requests

Client:

```http
If-None-Match: "abc123"
```

Server checks.

If unchanged:

```http
304 Not Modified
```

No body sent.

Huge bandwidth savings.

---

# Last-Modified

```http
Last-Modified: Wed, 01 Jan 2025 10:00:00 GMT
```

Client later sends:

```http
If-Modified-Since
```

---

# Content Negotiation

Clients can request preferred representations.

---

## Media Type

```http
Accept: application/json
```

---

## Language

```http
Accept-Language: en-US
```

---

## Compression

```http
Accept-Encoding: gzip
```

Server may respond:

```http
Content-Encoding: gzip
```

---

# Compression

Common algorithms:

- Gzip
- Brotli
- Deflate

Brotli often compresses better than Gzip for web traffic.

Benefits:

- Smaller payloads
- Faster transfers
- Lower bandwidth usage

---

# Persistent Connections

HTTP/1.1 introduced Keep-Alive.

```http
Connection: keep-alive
```

Benefits:

- Reduced TCP handshakes
- Lower latency
- Better throughput

---

# Large File Uploads

Typically use:

```http
multipart/form-data
```

Example:

```http
POST /upload
Content-Type: multipart/form-data
```

Body contains multiple parts separated by boundaries.

---

# Chunked Transfer Encoding

Useful when response size is unknown.

Example:

```http
Transfer-Encoding: chunked
```

Server streams chunks progressively.

Benefits:

- Lower memory usage
- Faster perceived response time

---

# Streaming Responses

Examples:

- Video streaming
- Log streaming
- AI responses
- Real-time events

Often implemented using:

- Chunked Transfer Encoding
- Server-Sent Events (SSE)
- WebSockets (different protocol)

---

# Security: TLS and HTTPS

## SSL

Older protocol.

Deprecated due to vulnerabilities.

---

## TLS

Modern replacement for SSL.

Provides:

- Encryption
- Authentication
- Integrity

---

# TLS Handshake (High-Level)

Before data exchange:

1. Client contacts server
2. Server sends certificate
3. Client validates certificate
4. Encryption keys established
5. Secure communication begins

---

# Critical Security Headers

## HSTS

```http
Strict-Transport-Security
```

Forces HTTPS.

---

## CSP

```http
Content-Security-Policy
```

Mitigates XSS attacks.

---

## X-Frame-Options

```http
X-Frame-Options: DENY
```

Prevents clickjacking.

---

## HttpOnly Cookies

```http
Set-Cookie: session=abc; HttpOnly
```

JavaScript cannot access cookie.

Reduces XSS risk.

---

# Backend Engineering Interview Notes

### Remember

- HTTP is stateless.
- HTTPS = HTTP + TLS.
- GET is safe and idempotent.
- POST is not idempotent.
- PUT replaces entire resource.
- PATCH partially updates resource.
- 401 = Unauthenticated.
- 403 = Unauthorized.
- 304 = Cache hit.
- ETag enables efficient caching.
- HTTP/2 introduces multiplexing.
- HTTP/3 uses QUIC over UDP.
- CORS is enforced by browsers, not servers.
- Compression improves performance.
- Keep-Alive reduces connection overhead.
- TLS secures communication.

---

# Mental Model

```text
Client
   |
   | HTTP Request
   v
Server
   |
   | Status Code
   | Headers
   | Body
   v
Client

+ Security (TLS)
+ Caching (ETag)
+ Compression (Gzip/Brotli)
+ CORS
+ Authentication
```

This model covers ~90% of the HTTP knowledge required for day-to-day backend development, REST API design, debugging production systems, and backend interviews.
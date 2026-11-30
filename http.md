# HTTP for Backend Engineers: Notes

Scope: the HTTP topics used in ~90% of codebases. Network-level details (TCP, TLS, OSI) are only touched briefly.

---

## 1. HTTP Basics

HTTP is how browsers (clients) talk to servers. Two core ideas:

### Statelessness

- The server keeps **no memory** of past requests.
- Every request must be **self-contained**: it carries auth tokens, cookies, headers, method and URL.
- **Benefits:**
  - _Simplicity_: no session storage on the server.
  - _Scalability_: any server can handle any request, and a crash doesn't lose session state.
- State is layered on top using **cookies, sessions, tokens** (logins, shopping carts).

### Client-Server Model

- **Client** (browser/app) always **initiates**; **server** hosts resources and responds (HTML, JSON, errors, files).
- HTTP and HTTPS are treated as interchangeable here. HTTPS = HTTP + TLS encryption.

### Transport

- HTTP needs a **reliable** transport, so it uses **TCP** (connection-based, 3-way handshake) rather than UDP.
- Backend engineers work mostly at **OSI Layer 7 (application layer)**.

---

## 2. Evolution of HTTP

| Version | Key features                                                                                                                                    |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **1.0** | New connection for every request, which is inefficient                                                                                          |
| **1.1** | Persistent connections (reuse TCP), chunked transfer encoding, better caching. Most used.                                                       |
| **2.0** | Multiplexing over one connection, binary framing, header compression (HPACK), server push                                                       |
| **3.0** | Built on **QUIC** over **UDP**, faster connection setup, lower latency, better packet-loss handling, multiplexing without head-of-line blocking |

Takeaway: client and server establish a network connection and exchange messages.

---

## 3. HTTP Messages

**Request:** `Method + URL + HTTP version` → `Headers` → blank line → `Body`

**Response:** `HTTP version + Status code` → `Headers` → blank line → `Body`

The blank line marks the end of the headers.

---

## 4. HTTP Headers

- **Key-value pairs** carrying metadata about the request/response.
- **Why not put it in the URL or body?** Parcel analogy: the address is written on the outside so handlers don't have to open the package each time. Intermediaries can read metadata without parsing the body.

### Types of Headers

| Category           | Purpose                               | Examples                                                                                                            |
| ------------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Request**        | Info about the client/request         | `User-Agent`, `Authorization`, `Accept`                                                                             |
| **General**        | Apply to both request and response    | `Date`, `Cache-Control`, `Connection`                                                                               |
| **Representation** | Describe the body                     | `Content-Type`, `Content-Length`, `Content-Encoding`, `ETag`                                                        |
| **Security**       | Harden the browser/server interaction | `HSTS`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, cookie flags (`HttpOnly`, `Secure`) |

**Security headers explained:**

- **HSTS**: forces HTTPS, prevents downgrade attacks.
- **CSP**: restricts content sources, helps prevent XSS.
- **X-Frame-Options**: blocks iframe embedding, prevents clickjacking.
- **X-Content-Type-Options**: stops MIME sniffing.
- **HttpOnly / Secure cookies**: JS can't read them, and they are sent only over HTTPS.

### Two Big Ideas

1. **Extensibility**: new headers can be added (including custom `X-...` headers) without changing the protocol.
2. **Remote control**: headers let the client steer server behavior (content negotiation, caching control, authentication).

---

## 5. HTTP Methods

Methods define the **intent** of a request.

| Method      | Purpose                                          | Has body?  |
| ----------- | ------------------------------------------------ | ---------- |
| **GET**     | Fetch data, must not modify anything             | No         |
| **POST**    | Create data                                      | Yes        |
| **PATCH**   | Partial update (selective replacement)           | Yes        |
| **PUT**     | Full replacement of the resource                 | Yes        |
| **DELETE**  | Remove a resource                                | Usually no |
| **OPTIONS** | Ask server capabilities (used in CORS preflight) | No         |

**Rule of thumb:** use **PATCH** unless you specifically need a full replacement (**PUT**).

### Idempotent vs Non-Idempotent

Idempotent means repeating the call gives the same result.

- **Idempotent:** GET, PUT, DELETE
  - GET: same data every time.
  - PUT: replacing with the same data gives the same state.
  - DELETE: a resource can only be deleted once.
- **Non-idempotent:** **POST**. Submitting twice creates two resources.

---

## 6. CORS (Cross-Origin Resource Sharing)

### Background

- **Same-Origin Policy:** browsers block web pages from requesting a different origin (domain/port) by default.
- **CORS** lets servers declare who may access them.
- Example: frontend `example.com` calling `api.anotherexample.com` is cross-origin. Different ports on localhost also count (`:5173` → `:3000`).

### Simple Request Flow

1. Browser adds the `Origin` header automatically.
2. Server checks the origin against its CORS policy.
3. If allowed, the response includes `Access-Control-Allow-Origin` (the client's origin or `*`).
4. Browser checks for that header. If it is **missing or mismatched, the browser blocks the response** and shows a CORS error in the console.

Simple methods: `GET`, `POST`, `HEAD`.

### Preflight Request Flow

A cross-origin request needs a preflight if **any** of these is true:

1. Method is not GET/POST/HEAD (e.g. PUT, DELETE).
2. It has non-simple headers (e.g. `Authorization`, custom headers).
3. `Content-Type` is not `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`. **JSON triggers a preflight**, so most API calls do.

**Preflight = an `OPTIONS` request sent before the real one.**

Preflight request headers:

- `Origin`
- `Access-Control-Request-Method` (e.g. PUT)
- `Access-Control-Request-Headers` (e.g. authorization, content-type)
- No body.

Preflight response (typically `204 No Content`):

- `Access-Control-Allow-Origin`: allowed origin or `*`
- `Access-Control-Allow-Methods`: e.g. GET, POST, PUT, DELETE
- `Access-Control-Allow-Headers`: e.g. Content-Type, Authorization
- `Access-Control-Max-Age`: how long the browser can cache the preflight result (e.g. 24h), saving bandwidth

If every check passes, the browser sends the **actual request**.

### Demo takeaways (Burp Suite)

- Removing `Access-Control-Allow-Origin` from the server makes the browser block the response.
- The preflight `OPTIONS` call appears in the network tab before the real call.
- Max-Age was set to 0 in the demo for testing.

---

## 7. Response Status Codes

Status codes communicate the result in a **standardized, language-agnostic** way. Clients can act on them directly (e.g. 401 → log the user out, 400 → ask the user to fix the form).

| Range   | Meaning       |
| ------- | ------------- |
| **1xx** | Informational |
| **2xx** | Success       |
| **3xx** | Redirection   |
| **4xx** | Client error  |
| **5xx** | Server error  |

### 1xx

- **100 Continue**: headers accepted, client may send the body (large uploads).
- **101 Switching Protocols**: e.g. HTTP → WebSocket.

### 2xx

- **200 OK**: general success.
- **201 Created**: new resource created (POST).
- **204 No Content**: success with nothing to return (preflight responses, DELETE).

### 3xx

- **301 Moved Permanently**: use the new URL from now on (e.g. `/user` → `/person`).
- **302 Found (Temporary Redirect)**: temporary, keep using the original URL (campaigns).
- **304 Not Modified**: the cached copy is still valid (used with ETag / conditional GET).

### 4xx

- **400 Bad Request**: invalid or malformed data.
- **401 Unauthorized**: missing, invalid or expired credentials.
- **403 Forbidden**: authenticated but lacks permission (user A deleting user B's resource).
- **404 Not Found**: resource or URL doesn't exist.
- **405 Method Not Allowed**: wrong HTTP method for the route.
- **409 Conflict**: e.g. duplicate folder name.
- **429 Too Many Requests**: rate limiting.

### 5xx

- **500 Internal Server Error**: unexpected unhandled failure (details hidden from the client for security).
- **501 Not Implemented**: feature or method not supported yet.
- **502 Bad Gateway**: proxy got an invalid response from upstream (Nginx, load balancers).
- **503 Service Unavailable**: down or overloaded, try again later.
- **504 Gateway Timeout**: upstream didn't respond in time.

---

## 8. HTTP Caching

Store copies of responses to reduce load time, bandwidth and server load.

### Key Headers

- **`Cache-Control`**: how long to cache (e.g. `max-age=10`).
- **`ETag`**: a hash/identifier of the response version.
- **`Last-Modified`**: when the resource last changed.

### Conditional Request Flow

1. **First GET**: server returns `200` + body + `Cache-Control`, `ETag`, `Last-Modified`.
2. **Next GET**: client sends `If-None-Match` (the ETag) and `If-Modified-Since`.
3. If unchanged → server returns **`304 Not Modified`** (no body) and the client uses its cache.
4. If the resource was updated → server returns **`200`** with the new body and a **new ETag**.

### Caveats

- Servers must manually manage ETags. Forgetting to update one means clients keep **stale data**.
- Modern alternative: client-side caching libraries like **React Query** give the client full control over when to refetch.
- HTTP caching is still fine for simple use cases.

---

## 9. Content Negotiation

Client and server agree on the best representation of the data.

| Type           | Request header    | Example                       |
| -------------- | ----------------- | ----------------------------- |
| **Media type** | `Accept`          | `application/json`, XML, HTML |
| **Language**   | `Accept-Language` | English, Spanish              |
| **Encoding**   | `Accept-Encoding` | gzip, deflate, br, zstd       |

Demo: changing `Accept-Language` to Spanish returned Spanish content, and changing `Accept` to XML returned XML.

---

## 10. HTTP Compression

- Falls under content negotiation (`Accept-Encoding` → response `Content-Encoding: gzip`).
- Demo with an 11,000-entry JSON file:
  - **With gzip: ~3.8 MB**
  - **Without compression: ~26 MB**
- The server compresses, the browser decompresses automatically. This saves a lot of bandwidth for large responses.

---

## 11. Persistent Connections & Keep-Alive

- **HTTP/1.0**: one TCP connection per request, which is slow and resource-heavy.
- **HTTP/1.1**: connections are **persistent by default** and reused for multiple requests.
- **`Connection: keep-alive`**: can explicitly request this, with optional `timeout` and `max` parameters.
- **`Connection: close`**: closes the connection after the response (the 1.0 default behavior).
- Good to know, but the defaults work fine and you rarely touch it.

---

## 12. Large Requests & Responses

### Multipart Requests (uploads)

- Used for **files** (images, video, audio).
- `Content-Type: multipart/form-data; boundary=...`
- The **boundary** is a delimiter that separates the parts of the binary body.
- Use multipart whenever sending large files to the server.

### Chunked / Streaming Responses

- The server streams a large response in chunks.
- Headers: `Content-Type: text/event-stream` and `Connection: keep-alive`.
- The client appends the chunks as they arrive until the transfer is complete.

---

## 13. SSL, TLS and HTTPS

- **SSL**: original encryption protocol, now **outdated** (vulnerabilities).
- **TLS**: modern, secure replacement. It encrypts data in transit and uses **certificates** to authenticate the server. It prevents eavesdropping and tampering.
- **HTTPS** = HTTP running over TLS. It protects credentials and sensitive data from interception.
- Not something you work with directly at the application level.

---

## Quick Revision Cheatsheet

- HTTP is **stateless** and **client-initiated**, and runs over **TCP** (HTTP/3 uses QUIC/UDP).
- Headers = metadata (request / general / representation / security).
- Methods carry intent. PUT, DELETE and GET are idempotent, POST is not. Prefer PATCH over PUT.
- **JSON + Authorization header ⇒ CORS preflight (`OPTIONS`)**.
- Browsers **block** cross-origin responses lacking `Access-Control-Allow-Origin`.
- Status codes: 2xx ok, 3xx redirect, 4xx client fault, 5xx server fault. Know 200/201/204, 301/302/304, 400/401/403/404/405/409/429, 500/502/503/504.
- Caching: `Cache-Control` + `ETag` + `Last-Modified` → conditional GET → `304`.
- Negotiation: `Accept`, `Accept-Language`, `Accept-Encoding`.
- gzip can cut payload size dramatically (26 MB → 3.8 MB in the demo).
- Uploads → **multipart**. Large responses → **chunked / event-stream**.
- HTTPS = HTTP + **TLS**.

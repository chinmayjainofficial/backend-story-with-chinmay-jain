# Backend Error Handling & Fault-Tolerant Systems: Detailed Notes

> Source: video transcript (~1h 9m). The video is about the **mindset** of fault tolerance. It covers no specific tools, frameworks or code snippets.

---

## Table of Contents

1. [The Reality of Backend Errors](#1-the-reality-of-backend-errors)
2. [Types of Errors](#2-types-of-errors)
   - [Logic errors](#21-logic-errors)
   - [Database errors](#22-database-errors)
   - [External service errors](#23-external-service-errors)
   - [Input validation errors](#24-input-validation-errors)
   - [Configuration errors](#25-configuration-errors)
3. [Proactive Error Detection](#3-proactive-error-detection)
4. [Monitoring & Observability](#4-monitoring--observability)
5. [Handling Errors Gracefully (Philosophies)](#5-handling-errors-gracefully)
6. [Global Error Handling (Final Safety Net)](#6-global-error-handling-the-final-safety-net)
7. [Security Implications of Error Handling](#7-security-implications-of-error-handling)
8. [Quick Reference Cheat Sheet](#8-quick-reference-cheat-sheet)

---

## 1. The Reality of Backend Errors

- Errors are a **normal part** of building applications, not just problems to solve.
- The question is **not whether** errors will happen, but **how you handle them when they do**.
- Things that will inevitably go wrong:
  - Database queries will sometimes fail.
  - External APIs will sometimes time out.
  - Users will send bad data that breaks your APIs if you aren't ready.
  - Business logic will hit unexpected edge cases.
- You need a **fault-tolerant mindset**: be ready to **detect** errors, **fix** them, and **prevent** them.
- This applies to startups, big enterprises and open-source projects alike.
- Backend engineers are responsible for core business logic, so every transaction and user activity must go through seamlessly.

---

## 2. Types of Errors

### 2.1 Logic Errors

**The most common and most dangerous type.**

- They are the "sneaky" ones: they **don't crash** the app, they make it **do the wrong thing**.
- The code runs fine but the results are incorrect or unexpected.
- They are hard to detect and fix.

**Example:** An e-commerce store accidentally applies a discount twice, producing **negative shipping costs**.

- The app doesn't crash.
- The platform loses money on every order.
- It can go unnoticed for **weeks or months** if there is no monitoring and users don't report it.

**Common causes**

| Cause                              | Explanation                                                                                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Misunderstanding requirements      | Confusing client/PM discussions lead to wrong requirements being noted and implemented. With little testing, they reach production and users. |
| Incorrect algorithm implementation | A complex algorithm (e.g. discount codes based on user behavior and purchase history) has one slight miscalculation.                          |
| Unconsidered edge cases            | Unexpected user behavior in payment or discount workflows.                                                                                    |

**Why they're dangerous:** In payments, money and security, they can **corrupt data** and **produce wrong business results over time** without being detected.

---

### 2.2 Database Errors

Can bring the **entire system down**, since most backends rely heavily on the database. They range from simple connection problems to deadlocks and transaction issues.

#### a) Connection errors

- The app cannot talk to the database.
- Symptoms: the backend throws **500 errors** and the frontend shows empty screens.
- Causes:
  - Network is down.
  - Database server is overloaded.
  - **Connection pool exhausted.**
- **Connection pooling:** the backend keeps several open TCP connections to the DB so it doesn't redo the TCP handshake on every request. It is an optimization against setup cost, but it can itself cause errors.

#### b) Constraint violations

Operations that break database rules.

- **Unique constraint:** creating a user with an email that already exists.
  - If unhandled, the error bubbles up and becomes a **500** instead of a friendly message.
- **Foreign key constraint:** inserting into `orders` with a `customer_id` that doesn't exist in `customers`.
- **Root cause:** usually a weak **validation layer** (frontend and backend).
- **Key insight:**
  - Some violations can be prevented with stronger validation.
  - **Unique key errors cannot be fully avoided**, because only the database knows whether a value is unique.
  - So focus on **error formatting**: send user-friendly messages like "This email already exists, try a different one."

#### c) Query errors

- Malformed SQL, e.g. a typo in a table name (`select * from customrs`).
- Queries too complex that **time out**.

#### d) Deadlocks

- Multiple DB operations wait on each other, creating a **circular dependency**.
- Particularly tricky.

---

### 2.3 External Service Errors

Modern SaaS apps depend on external services: payment processors, email providers, object storage (S3), Redis, auth providers (Auth0, Clerk), AI APIs (OpenAI).

- Each dependency is a **point of failure you don't control**.
- You can't avoid dependencies (too impractical to build everything from scratch), so **expect them to fail and plan for it**.

#### Reasons for failure

1. **Network issues**
   - Connection timeouts, DNS failures, network partitions, routing problems.
   - The internet isn't perfect; plan for it.

2. **Authentication errors**
   - Bad credentials, expired tokens, insufficient permissions.
   - Using an external auth provider **doesn't make you automatically secure**. Your own backend can still cause issues (e.g. leaking sensitive user info in logs).

3. **Rate limiting**
   - Providers (OpenAI, Resend, etc.) limit requests to prevent abuse.
   - Your platform may trigger it through heavy usage or a logic bug.
   - You get **HTTP 429 (Too Many Requests)**.
   - **Strategy: Exponential backoff**
     - On 429: wait 1 min, retry; still 429: wait 2 min, retry; then 4 min, and so on.
     - The wait **doubles** each time until you get a successful response.

4. **Service outages**
   - Inevitable (e.g. major GCP/AWS incidents). Causes: unexpected incidents or maintenance.
   - **Strategy: Fallbacks**
     - Example: if Redis goes down, have **in-memory caching** or a **second Redis node**.
     - Handle it gracefully without affecting critical functionality like **payments or order processing**.

---

### 2.4 Input Validation Errors

- Caused by **users/consumers** sending bad data.
- The validation layer is the **first line of defense** against bad or malicious input, at the entry point of the backend.

**Types of validation**

| Type               | Examples                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **Format**         | Valid email, phone number, date. Be explicit about the exact format expected, even for custom data, and accept only that. |
| **Range**          | Numeric min/max; string too long/short; array has at least 3 or more than 100 items.                                      |
| **Required field** | Mandatory fields are present; otherwise throw an error.                                                                   |

- Typically returns **400 Bad Request**.
- These are the **easiest errors to expect and handle**, because you already know the data requirements.
- Takeaway: **build a very robust validation layer** regardless of the backend app.

---

### 2.5 Configuration Errors

- Can **prevent the app from starting** (desirable if designed right) or make production **behave unexpectedly**.
- Typically occur when moving between **development, staging, and production**.

**Scenario:** You add `OPENAI_API_KEY` to your `.env`, merge the PR, and forget to add it to the production environment (manual setup or AWS Parameter Store, etc.). Deployment succeeds.

| Case                                                    | Outcome                                                                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Best case:** app validates required config at startup | App **fails to start**. With **blue-green deployment**, the old deployment keeps running, so the app is **not down**.             |
| **Worst case:** no startup validation                   | The app starts, then fails at **runtime** when a user hits the endpoint that needs the missing variable. The user gets a **500**. |

**Rule:** _Crash at startup, before serving real users._

**Advice:**

- Validate all **required (non-optional)** config variables **before the server starts**.
- If any are missing or corrupt, **fail the app right there**.
- (A follow-up video in the series covers configuration management in depth.)

---

## 3. Proactive Error Detection

> **Key principle: The best error handling starts before the error happens.**

Find errors the moment they happen, before they cause damage. This applies to frontend, backend and infrastructure alike.

### Health checks

**1. Basic health endpoint**

- Expose `/health` or `/status`.
- The **response code** matters, not the body: **200 = running**, **4xx/5xx = something is wrong**.
- External tools can ping it continuously.
- **Not enough on its own**: it only tells you the server is running, not that it's doing its job.

**2. Database health checks**

- Test **connectivity**.
- Test **query performance**. If a query that took 500 ms suddenly takes 4–5 s, something is wrong.
- Check **data integrity**.
- Run a **representative query** and check results and timing (average and current).

**3. External service health checks**

- **Payment processors:** run test transactions. If one succeeded 5 minutes ago, real transactions are likely fine.
- **Email services:** send test messages to internal addresses.
- **Auth services:** generate test tokens and validate them against the provider's validation endpoint.

**4. Core functionality checks**

- Configuration loaded correctly (required variables present at startup, with a meaningful message for the operator).
- Default/production caches are populated.
- Internal data structures are consistent (config, external service state).

---

## 4. Monitoring & Observability

_(A huge topic with its own future video. Only the high level is covered here.)_

**Goal:** detect errors quickly, while they are happening, with enough context to debug.

### Key points

- **Don't just track error rates**. Also track **performance metrics**, because degrading performance is an **early warning sign** of failure.
- Monitor errors across **all parts** of the app:
  - HTTP errors
  - Database errors
  - External service failures
  - Business logic errors
- **Performance metrics to track:** response times, resource usage, throughput.
- **Business metrics to track:** e.g. a sudden drop in successful transactions or authentications.
  - These can reveal technical problems **even when error rates look normal**.

### Logging best practices

- Use **structured logging** (e.g. **JSON logs**): easily parsed, and metadata can be added.
- Use log aggregation tools like **Grafana / Loki** to parse logs, build dashboards, search, and store externally.

---

## 5. Handling Errors Gracefully

### 5.1 Immediate Error Response

Your immediate response determines whether it stays a minor issue or becomes a major failure. The strategy depends on **error type and context**.

| Error kind          | Example                                                                                                              | Strategy                                                                                                                                                             |
| ------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Recoverable**     | Email send failed (delay is acceptable), network errors, temporary resource exhaustion, DB connection pool exhausted | **Retries / exponential backoff**                                                                                                                                    |
| **Non-recoverable** | Persistent failures                                                                                                  | **Containment & graceful degradation**: serve cached data, disable non-essential features, provide alternative functionality / fallback, contain the scope of damage |

> ⚠️ **Caution:** Retry logic must **not add more stress** to an already stressed system.

### 5.2 Error Recovery Strategies

Depends on error nature and functionality criticality.

- **Automatic recovery** (no human needed):
  - Automatically **restart** unresponsive services/processes.
  - **Clean up** corrupted caches.
  - **Switch to backup systems.**
  - ⚠️ Design carefully, because these can sometimes **make problems worse**. Use trial and error and find what works for each service.
- **Manual recovery** (needs human judgment):
  - **Document** the processes so team members and new hires know what to do during incidents.
  - **Test** them so you know they work and can be executed quickly under stress.

### 5.3 Data Recovery Strategies

- **Data is the most important part of your application.** Code and services are replaceable; user data, transactions and orders are the tangible asset.
- **Data integrity should be a top priority.**
- Techniques:
  - **Backups** at key moments, and **restoring** from them.
  - **Replaying transaction logs.**
  - Specialized recovery tools.

### 5.4 Propagation Control

- Not all errors should be handled at the point they occur. Sometimes they should **bubble up** to a level with **more context**.
- Keep the bubbling workflow **under your control**, or errors may spread to other services or take down the main service.
- Use **exception handling hierarchies** (try/catch in JS/Python):
  - Catch low-level exceptions.
  - **Wrap them with context.**
  - Bubble up to higher levels with **business context** to log appropriate data, send a meaningful message to the frontend, or trigger a recovery strategy.
- This pattern leads to **global error handling** (next section).

### 5.5 Error Boundaries

- The last point where errors are stopped from propagating further.
- In service architecture, boundaries **prevent errors in one service from affecting others**.
- Practices:
  - Use **separate processes.**
  - Implement **timeouts** to protect service boundaries.
  - Use **message queues** (e.g. RabbitMQ) for **asynchronous communication**, so a bug in one service doesn't cause another to fail.

---

## 6. Global Error Handling: The Final Safety Net

The author's favorite mechanism. It is a **one-time effort** with big immediate payoff; afterwards you only tweak it or add conditions.

### Typical backend architecture

```
Request → Router → Handler → Service → Repository → Database
                                 ↑
                         (orchestrator)
```

| Layer             | Responsibility                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| **Routing layer** | Entry point; decides which handler takes the request.                                                      |
| **Handler**       | Extracts data from the payload; deserialization, validation, binding; then calls a service method.         |
| **Service**       | **Orchestrator** that may call one or more repository methods (e.g. fetch a user, then fetch their posts). |
| **Repository**    | **Leaf nodes**: unit-level, one kind of DB operation each (e.g. `getUserById`).                            |

### The core pattern

- **No matter which layer** an error occurs in, **bubble it up** to a **global error handler middleware**.
- Middleware is the right place because it has access to **all incoming requests and outgoing responses**.
- In exception-based languages (JavaScript, Python): **throw** and catch in the middleware.
- In languages like **Go** (errors as return values): keep **returning** the error up through repository → service → handler → middleware.
- Use **custom error types** so the middleware can identify what kind of error it is.
  - Repository layer → database errors
  - Service layer → internal/business errors
  - Handler layer → validation errors
- The middleware **reads the error, decides what to do, and returns the right response**.

### Worked example: Book management platform

**Endpoint 1: Create a new book** (`name` required, `description` optional)

| Error                                                | Where it occurs              | Global handler response                             |
| ---------------------------------------------------- | ---------------------------- | --------------------------------------------------- |
| Name exceeds 500 chars (700 sent)                    | Handler / validation         | **400 Bad Request** + validation messages           |
| Duplicate book name, **unique constraint violation** | Repository (`insertNewBook`) | **400 Bad Request**, message: "Book already exists" |

**Endpoint 2: Get single book** (`GET /books/123`)

| Error                                     | Where it occurs                                   | Global handler response                                       |
| ----------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| **No rows** returned (book doesn't exist) | Repository (`SELECT * FROM books WHERE id = 123`) | **404 Not Found**, message: "Book with ID 123 does not exist" |

**Endpoint 3: Create a book with an author** (payload includes `author_id`)

| Error                                               | Where it occurs     | Global handler response                                |
| --------------------------------------------------- | ------------------- | ------------------------------------------------------ |
| **Foreign key violation** (author ID doesn't exist) | Repository (INSERT) | **404 Not Found**, message: "Author ID does not exist" |

### HTTP error structure

Typically contains:

- `code`: HTTP status code (e.g. 400)
- `message`: human-readable message
- Optional **field-level errors**: an array of objects/JSON

### Advantages

1. **More robust & secure**
   - There's no way to "forget" a condition in some repository method.
   - Without it, an unhandled DB error becomes a generic **500** and the user gets "something went wrong" instead of "book already exists."
2. **Reduced redundancy**
   - Without a central handler, every repository method needs the same "is it unique violation? foreign key violation?" checks.
   - Centralizing removes the duplication and the bugs that come with it.

---

## 7. Security Implications of Error Handling

> Compromising your **users'** security is **worse** than compromising your platform's, because it destroys goodwill and market trust.

### 7.1 Don't leak internal details in error messages

- Raw DB errors can expose **table names, index names, constraint names** and other internals.
- Malicious users can use these details for more **advanced SQL injection** and other targeted attacks.
- **Practices:**
  - Control your error messages; understand the error and generate a **user-oriented message**.
  - In the **default / fallback case**, return **500** with a **generic message** ("Something went wrong" / "Internal server error"), **never** the bubbled-up internal message.
  - If you reach the default case, you've already checked all known error types and don't know what this is, so it likely contains internal details.

### 7.2 Authentication endpoints: avoid user enumeration

Authentication is one of the **most targeted modules**.

**Bad (detailed messages):**

- "User with this email does not exist"
- "Password is incorrect"

**Attack:** The attacker tries many emails with one password.

1. Gets "user does not exist" repeatedly.
2. Eventually gets "password is incorrect", which confirms **the email is registered**.
3. Then brute-forces common passwords against that known account.

**Good:** Always return a single generic message: **"Invalid email or password."**

**Resource:** the **OWASP Cheat Sheet Series** has good advice for authentication and other workflows.

### 7.3 Logging: don't log sensitive data

- Don't log: **emails, passwords, API keys, credit card numbers**.
- Logs often are **not confined to your servers**:
  - Large companies generate **hundreds of GB of logs daily**.
  - They use multiple external services for storage, analysis and observability.
  - In major breaches, the logs get leaked, and any sensitive data in them goes with them.
- **Best practice:** log the **user ID** (not email) and a **correlation ID** for context.

---

## 8. Quick Reference Cheat Sheet

### Error types & first-line defenses

| Error type       | Main risk                         | Defense                                                                     |
| ---------------- | --------------------------------- | --------------------------------------------------------------------------- |
| Logic            | Silent wrong behavior; money loss | Testing, clear requirements, business-metric monitoring                     |
| Database         | System-wide outage                | Pool management, strong validation, formatted error messages, health checks |
| External service | Out of your control               | Retries + exponential backoff, fallbacks, timeouts, health checks           |
| Input validation | Bad/malicious data                | Robust validation layer at the entry point (400s)                           |
| Configuration    | Runtime failures after deploy     | Validate required config **at startup** and fail fast                       |

### Status code mapping (from the examples)

| Situation                                           | Status                           |
| --------------------------------------------------- | -------------------------------- |
| Validation failure                                  | **400**                          |
| Unique constraint violation                         | **400**                          |
| Resource not found (no rows)                        | **404**                          |
| Foreign key violation (referenced resource missing) | **404**                          |
| Rate limited by external service                    | **429** (received from provider) |
| Unknown / unhandled error                           | **500** + generic message        |

### Core principles to remember

1. **Errors will happen.** Be ready to detect, fix and prevent them.
2. **The best error handling starts before the error happens** (health checks, monitoring).
3. **Fail fast at startup** on missing or invalid configuration.
4. **Recoverable errors:** retry with exponential backoff, without overwhelming the system.
5. **Non-recoverable errors:** contain damage and degrade gracefully.
6. **Protect your data.** Backups and integrity are top priority.
7. **Centralize error handling** in a global error handler middleware.
8. **Never leak internals:** generic 500 messages, generic auth errors, no sensitive data in logs.
9. **Decouple services** with timeouts, separate processes and message queues.
10. **Document and test** manual recovery procedures before you need them.

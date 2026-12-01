# Authentication & Authorization for Backend Engineers: Detailed Notes

> Source: video transcript (~1h 36m). Covers the history of authentication, sessions, JWTs, cookies, stateful vs stateless vs API key vs OAuth 2.0/OIDC, RBAC authorization, and two security practices (generic error messages, timing attacks).

---

## Table of Contents

1. [Core Definitions](#1-core-definitions)
2. [Historical Context of Authentication](#2-historical-context-of-authentication)
   - [Pre-industrial: implicit trust](#21-pre-industrial-societies-implicit-trust)
   - [Medieval: seals](#22-medieval-period-seals)
   - [Industrial era: pass phrases](#23-industrial-revolution-pass-phrases--shared-secrets)
   - [Digital era origins](#24-digital-era-origins)
   - [Multi-factor authentication](#25-1990s-multi-factor-authentication-mfa)
   - [Modern & future](#26-21st-century-and-the-future)
3. [Three Building Blocks: Sessions, JWTs, Cookies](#3-three-building-blocks-sessions-jwts-cookies)
   - [Sessions](#31-sessions)
   - [JWT](#32-jwt-json-web-token)
   - [Hybrid approach](#33-hybrid-approach-jwt--blacklist)
   - [Cookies](#34-cookies)
4. [Authentication Types Compared](#4-authentication-types-compared)
   - [Stateful](#41-stateful-authentication)
   - [Stateless](#42-stateless-authentication)
   - [Stateful vs stateless](#43-stateful-vs-stateless-pros--cons)
   - [API key](#44-api-key-based-authentication)
   - [OAuth 2.0](#45-oauth-20)
   - [OpenID Connect](#46-openid-connect-oidc)
   - [When to use which](#47-when-to-use-which)
5. [Authorization & RBAC](#5-authorization--rbac)
6. [Security Best Practices](#6-security-best-practices)
7. [Quick Reference Cheat Sheet](#7-quick-reference-cheat-sheet)

---

## 1. Core Definitions

Two questions that separate the concepts:

| Concept | Question it answers | Meaning |
| --- | --- | --- |
| **Authentication (AuthN)** | **Who are you?** | A mechanism to assign an **identity** to a subject in a given context (platform, OS, phone, etc.). |
| **Authorization (AuthZ)** | **What can you do?** | Determining a subject's **permissions / capabilities** in that context. |

- Both are everyday experiences: login screens, sign-ups.
- Authentication comes first (identity), then authorization (permissions).

---

## 2. Historical Context of Authentication

### 2.1 Pre-industrial societies: implicit trust

- Authentication was **intrinsic / implicit**: identity = the subject's recognition in the community.
- A respected person (e.g. a village elder) could **vouch** for someone. Deals were sealed with a **handshake**.
- Basis: **human contextual trust**.
- **Problem:** it **doesn't scale**. An elder trusted in one village isn't trusted across countries or continents.
- This led to the search for **explicit authentication**: proofs of identity that work **independently of personal acquaintance**.

### 2.2 Medieval period: seals

- Society needed a system that scaled beyond personal reputation.
- **Wax seals** with a unique pattern were attached to letters and agreements, acting like signatures.
- An early **cryptographic mechanism** and the first widely adopted **authentication tokens**.
- Principle: **something you HAVE** (possession). If you hold the seal, you're authenticated.
- **Weakness:** **forgery**, the first recorded **authentication bypass attack** (skipping authentication with malicious intent).
- Response: more sophisticated mechanisms such as **watermarks** and **encrypted codes** in trade documentation, which laid the foundation for cryptographic thinking.

### 2.3 Industrial Revolution: pass phrases & shared secrets

- Communication systems evolved; the **telegraph** became critical infrastructure and needed **secure message validation**.
- Operators used **pre-agreed pass phrases**, an early form of **shared secrets**.
- These were like **static passwords**: one fixed string, not dynamic.
- Principle shift: from **something you possess** (seal) to **something you KNOW** (in your head, written or verbal). Better security, and the ancestor of the modern password.

### 2.4 Digital era origins

**Mainframes (mid-20th century)**

- **1961, MIT Project MAC**, with **CTSS (Compatible Time-Sharing System)**: introduced **passwords for multi-user systems** so users on one computer didn't see each other's data.
- Passwords were stored in **plain text**, a critical vulnerability. It came to light when someone **printed the password file**.
- This incident was the **genesis of secure password storage**: passwords must **not** be stored in plain text.

**Hashing**

- A hash algorithm turns a plain-text string into a **fixed-length** string (3 characters or 100 characters give the same output length for a given algorithm).
- **Deterministic:** the same input always gives the same output.
- Irreversible. Authentication began to align with **CIA** (Confidentiality, Integrity, Availability).

**1970s: cryptographic explosion**

- **Whitfield Diffie & Martin Hellman**: the **Diffie-Hellman key exchange** introduced **asymmetric cryptography**, letting two parties establish a **shared secret over an untrusted medium**.
- Asymmetric key cryptography (PKI, public key infrastructure) became the **backbone of modern authentication protocols**.
- **Kerberos**: **ticket-based authentication** using a **trusted third party** to issue tickets verifying both the user and the service. A **precursor to token-based authentication**.

### 2.5 1990s: Multi-Factor Authentication (MFA)

- Internet growth demanded scalable auth. Username and password alone were too weak against **brute-force** and **dictionary attacks**.
- **MFA** combines factors:

| Factor | Examples |
| --- | --- |
| **Something you know** | Passwords, PINs |
| **Something you have** | Smart cards, OTP generators |
| **Something you are** | Biometrics (fingerprint, retina scan) |

- **Biometrics** use pattern recognition and statistical models on unique physical traits.
- **Challenges:** false positives, false negatives, **template security**. Not a one-step solution.

### 2.6 21st century and the future

- Cloud computing, mobile devices and API-based architectures demanded **advanced frameworks**:
  - **OAuth 2.0**
  - **JWTs**
  - **Zero Trust architecture**
  - **Passwordless authentication**, e.g. **WebAuthn**: removes passwords, using **public/private keys stored in hardware devices**
- **Future candidates (as of recording):**
  - **Decentralized identity** (e.g. blockchain-based): robust, early stage, promising.
  - **Behavioral biometrics.**
  - **Post-quantum cryptography:** once quantum computers are common, they could break algorithms like **RSA** and other public/private key schemes that are hard to break with today's hardware. Post-quantum techniques are designed to stay secure against quantum computers (some algorithms already exist).

---

## 3. Three Building Blocks: Sessions, JWTs, Cookies

These recur throughout all auth flows.

### 3.1 Sessions

**Why they exist**

- **HTTP is stateless by design**: every request is isolated, with no memory of past requests. Each request carries everything the server needs.
- This was fine for the early web (static pages, images, read-only data), where nobody needed continuity.
- As the web became **dynamic and interactive**, statelessness became a bottleneck:
  - E-commerce: remember **cart items**.
  - Keep a user **logged in** across pages.
- So **sessions** were introduced: **temporary server-side context** per user, i.e. memory about the user.

**How a session works**

1. **Session creation:** on login, the server creates a unique **session ID** and stores it with the relevant user data (role, name, cart items, authenticated flag, etc.) in a **persistent store** (database or **Redis**, an in-memory store).
2. **Session ID sent to client:** as a **cookie** in the browser. Every later request automatically includes the cookie. The server uses the ID to fetch the data from the store.
3. **Expiry:** sessions are **short-lived** (e.g. 15 minutes). After expiry the server creates a new one and repeats the process.

**Evolution of session storage**

| Stage | Storage | Notes |
| --- | --- | --- |
| Early | **File-based** on the server | Simple but didn't scale with users. |
| Next | **Database-backed** | Faster lookups, persists across server restarts. |
| Modern | **Distributed in-memory** (**Redis**, **Memcached**) | Stored in RAM, faster than DB lookups. |

Sessions are still used today for the same purpose.

### 3.2 JWT (JSON Web Token)

**Why they emerged (mid-2000s onward)**

- Web apps became **globally distributed**; stateful systems became a bottleneck:
  1. **Memory/cost:** holding session data for millions or billions of users is a large overhead.
  2. **Replication:** synchronizing session data across servers and regions adds **latency** and **consistency challenges**.
- Developers wanted to **offload state from the server** while keeping security and integrity.
- Result: **JWT**, formalized in **2015**: a **stateless** mechanism for transferring **claims** between parties.
- Key innovation: **self-contained tokens** holding user data (ID, role, etc.) plus a **cryptographic signature**, **Base64-encoded**. (jwt.io shows what one looks like.)

**Structure: 3 parts**

| Part | Contents |
| --- | --- |
| **Header** | Metadata, e.g. the **signing algorithm** used. |
| **Payload** | The data. Common fields: **`sub`** (subject, usually user ID, from any context: DB, auth provider, etc.), **`iat`** (issued at), plus optional fields such as name and **role** (admin, member, editor, viewer, writer). |
| **Signature** | Verifies the token was issued by you and **not tampered with**, using a **secret key** only you hold. If anyone changes the JWT, verification with the secret fails. |

> Verification needs **no storage lookup**: the whole mechanism is stateless, lightweight and runs on every request.

**Advantages**

1. **Statelessness:** no server-side storage cost.
2. **Scalability:** works well with **microservices / distributed architectures**. A cookie from one server can't be used by a server on another domain, but a client can send the same JWT to many servers. All servers share the secret key and verify independently, so many instances can authenticate users at once.
3. **Portability:** lightweight, URL-friendly, Base64 string. It can go in headers, cookies, URLs, limited-space storage, and local storage (**though you shouldn't** store it there).

**Disadvantages**

1. **Token theft / impersonation:** if someone gets your JWT they can act as you. There's no server-side mechanism to invalidate it before it expires, except **changing the secret**, which logs out **all** users.
2. **Revocation:** you can't revoke a specific user's access because you can't track a token's status until it expires.

### 3.3 Hybrid approach (JWT + blacklist)

1. User logs in; the server sends a JWT.
2. User sends the JWT with every request (Authorization header, cookie, etc.).
3. Server **verifies the JWT with its secret** (stateless step).
4. **Then** the server checks a **blacklist of JWTs** in persistent storage (DB, Redis or Memcached). This lets you **temporarily block / revoke** users (hacked account, malicious activity).

**The obvious question:** if you do a storage lookup anyway, why not just use stateful sessions? The speaker raises it as a frequent industry debate. Stateful is considered more secure.

**Speaker's advice**

- Don't agonize over strategies. In production, for a **medium to large complex system**, **use an auth provider** (e.g. **Auth0**, **Clerk**). Hashing, salting and algorithm choice become their problem.
- If you're **learning backend**, implement your own auth to understand the parts and trade-offs.
- In production, use a provider **unless you're very confident** in your auth workflows.

### 3.4 Cookies

- A cookie is a way to **store a piece of information (any string)** in the **user's browser**, **from the server side**.
- Via the HTTP flow, a server sets a cookie, and under certain conditions **only that server can access it**. A server cannot see other servers' cookies (a browser security feature).
- The browser **automatically sends** the cookie on **all subsequent requests** to that server.

**Role in authentication**

1. Client authenticates with username and password.
2. If successful, the server **sets a cookie** holding the token (a **JWT** or **session ID**, depending on the implementation).
3. On every later request the browser (Chrome, Firefox, etc.) sends that cookie.
4. The server validates it, identifies the user, and authorizes.

> Cookies automate the server→client→server token cycle, all driven from the server side.

---

## 4. Authentication Types Compared

Four major types: **stateful, stateless, API key, OAuth 2.0 / OpenID Connect**.

### 4.1 Stateful authentication

Flow (client = browser, server):

1. Client sends **username/email + password**.
2. Server validates credentials.
3. If valid, server **generates a session ID**, bundles it with **user data**, and stores it in **Redis** (or a DB). Redis is preferred for **fast read/access time**.
4. Server sends the session ID to the client in an **HTTP-only cookie**. HTTP-only means **JavaScript cannot read it**.
5. All later requests carry the cookie. The server checks that the session ID **exists in Redis**, is **unexpired**, reads the user data, then identifies and authorizes the user.

> The session ID can be any cryptographically random string (or even a JWT), depending on implementation.

### 4.2 Stateless authentication

1. Client sends email and password.
2. Server verifies. If correct, it generates a **signed JWT** using its **secret key** (stored securely; used to both sign and verify). The JWT contains user ID, role, etc.
3. Server sends the JWT to the client.
4. Client sends the JWT on later requests, **standard: `Authorization` header**.
5. Server extracts the token and **verifies with the secret key**, then reads the user ID.
6. Success gives a normal API response; failure gives **unauthorized / forbidden**.

**Why "stateless":** no persistent-store lookup is needed. All required user info lives **in the signed token**, and the secret key proves authenticity. It's self-contained.

### 4.3 Stateful vs stateless: pros & cons

| | **Stateful** | **Stateless** |
| --- | --- | --- |
| **Pros** | **Centralized control** over sessions; **real-time view** of active sessions; **easy revocation / logout**; suits apps with modest traffic and strict session requirements | **Scalable**; **no session store dependency**; ideal for **distributed architectures**; **mobile-friendly** (where cookies aren't a thing) |
| **Cons** | **Limited scalability**; higher **operational complexity** in distributed systems (multi-server, multi-region, latency) | **Token revocation is complex**: once issued, a token is valid until expiry. A compromised account can't be cut off except by **changing the secret**, which logs out everyone. |

**Speaker's opinion:** most applications should go **stateful** because of security, easy revocation and real-time access visibility.

**Hybrid recommendation**

- **Browser web apps → stateful.**
- **Mobile apps / third-party integrations / server-to-server API clients → stateless** (scalability and simplicity).

### 4.4 API key-based authentication

**What it is:** from the platform's UI you click **"Generate API key"** and get a **cryptographically random string**. You use it to gain **programmatic access to the platform's servers** (not its UI).

**Example: ChatGPT / OpenAI**

- UI users type into a search bar and read responses.
- Behind the UI, many servers produce the response.
- OpenAI offers **API keys** for people who want **programmatic access** to the models (GPT-4, GPT-3.5, etc.), for example to build their own UI or call the model from their own server.
- Keys can be issued with **specific permissions** and **expiry dates**. You attach the key (usually in a header, depending on the server) to requests.
- The server identifies your identity, plan and **remaining quota** from the key.

**Advantages**

1. **Easy to generate** (click a button).
2. **Ideal for machine-to-machine (M2M) communication.**

**Client-to-server vs machine-to-machine**

- **Client-to-server:** a human interacts via a UI. Login forms, token saving and similar steps need human involvement.
- **Machine-to-machine:** no UI or human. Example: your server (behind your own UI) calls the ChatGPT server to **summarize a paragraph** and returns the result to your user. Your server authenticates with the **API key**, stored in an **environment variable or secure storage**, and sent with every request.
- API keys avoid the username, password and token workflow, which suits **programmatic / M2M** use.

### 4.5 OAuth 2.0

**Problems with plain password-based auth**

1. **Security risk:** people reused passwords (e.g. "12345", "password") across platforms, so a single breach compromised many accounts. (Today password managers help.)
2. **Fatigue:** too many accounts and credentials to manage.

**The delegation problem**

- One platform needs access to another platform's **resources** on the user's behalf. Examples:
  - A travel or booking app needs your **Gmail** to scan flight tickets.
  - A social media app wants to **import your contacts** from another platform (e.g. Google Contacts).
- **Initial (disastrous) solution: sharing passwords.**
  - Gives **full access** to everything, with no way to limit permissions.
  - **Revoking access** required changing your password **everywhere**, since people reused the same password.

**OAuth 1.0 (born ~2007)**

- "**Open Authorization**." Engineers from companies like **Google and Twitter** standardized a way to share access **without sharing passwords**.
- Idea: **share tokens instead of passwords**. A token carries **specific, limited permissions** (e.g. read-only access to contacts, no delete or add), whereas a password gives everything.

**Four roles**

| Role | Meaning | Example |
| --- | --- | --- |
| **Resource owner** | The user who owns the data | You |
| **Client** | App requesting access | Facebook |
| **Resource server** | Holds the data | Google's server (contacts) |
| **Authorization server** | Authenticates the user and **issues the token** | Google's auth server |

**OAuth 1.0 flow**

1. Client **redirects** the user to the authorization server.
2. User **authenticates and grants permission** ("Yes, allow").
3. Authorization server **sends a token to the client**.
4. Client uses the token to **access resources** (e.g. contacts) on the resource server.

**OAuth 2.0 (~2010)**

OAuth 1.0's limitations: **complex** for developers to implement, and its **cryptographic signatures were error-prone**.

OAuth 2.0 changes:

- Introduced **Bearer tokens**: much **simpler**, though more vulnerable.
- Allows **different flows per app/device type**:

| Flow | Used for |
| --- | --- |
| **Authorization Code flow** | **Server-side apps** |
| **Implicit flow** | Browser-based apps (**now discouraged** due to security risks) |
| **Client Credentials flow** | **Machine-to-machine** (two servers, no user or browser) |
| **Device Code flow** | **Limited-input devices** (no keyboard or mouse), e.g. **Smart TVs** |

> **Gap:** OAuth 2.0 is great for **authorization** (delegation) but **doesn't solve authentication** (who the user is).

### 4.6 OpenID Connect (OIDC)

- Created ~**2014**, built **on top of OAuth 2.0** to fill the authentication gap.
- Introduces the **ID token**, typically a **JWT** containing: user ID, when they logged in (**issued at**), the **issuing authority**, name, email, etc.
- This powers **"Sign in with Google / Facebook / Discord"**: the platform takes your **identity** (email, name, profile picture) from the provider, so it needs no authentication system of its own.

**OIDC flow (example: a note-taking app, "Sign in with Google")**

1. User clicks **Sign in with Google**; the client (notes app) **redirects** to Google's **authorization server**.
2. User logs in **on Google's server** (not the client's) and grants the requested permissions (read email, name, picture, or Google Keep notes).
3. Authorization server sends the client an **authorization code** (and optionally an **ID token**).
4. Client **exchanges the authorization code** for an **access token** (plus an **ID token** if not received earlier).
5. Client uses the **access token** to perform allowed operations on the resource server on the user's behalf (e.g. fetch Google Keep notes), and the **ID token (JWT)** to learn who the user is.

> The client can only do what the user **granted permission** for.

**Summary:** OAuth 2.0 + OIDC are "security guards / key makers of the digital age." They ensure no user or platform gets more access than requested, and they turned password-sharing chaos into a secure, interconnected system.

### 4.7 When to use which

| Type | Best for |
| --- | --- |
| **Stateful** (session ID or JWT + persistent store) | Typical **web app** auth; **SaaS**-style apps with user-specific session data on the server |
| **Stateless** (JWT) | **APIs** and **scalable, distributed systems** where tokens carry user info |
| **OAuth / OIDC** | **Third-party integrations**; **login via external providers** (Google, Facebook, Discord) |
| **API key** | **Server-to-server / machine-to-machine**; single-purpose client access to APIs |

> In the speaker's experience, you'll use **stateful and stateless** most often when building APIs.

---

## 5. Authorization & RBAC

**Why authorization is needed (example: notes platform)**

- Users log in (authenticated) and can create, update and delete notes.
- Deleted notes move to a **trash**; after **30 days** they move to a "**Dead Zone**" (hidden from users but not permanently deleted from the DB).
- As creator/admin you want an **admin UI** with special permissions (e.g. viewing Dead Zone notes) that regular users lack.

**Naive solution: a secret "god-mode" string sent with API calls**

- **Security flaw:** if someone intercepts it, they could wipe the DB or mess with other users' data.
- **Scaling issue:** to give friends or maintainers the same access you'd share the string or create more strings and add server support. It gets complicated, hard to manage and more prone to flaws.

**Core idea:** not all users have the same access. Some have more, some fewer, some a completely different set of capabilities. In **multi-tenant** architectures (organizations whose admins assign read or write permissions to members), this is essential.

### RBAC: Role-Based Access Control

- Define **roles** (user, admin, moderator, custom roles), each with a set of **permissions on different resources**.

Example:

| Role | Permissions (illustrative) |
| --- | --- |
| **user** | read |
| **admin** | read + write |
| **moderator** | read + write |

- Granularity is up to you per resource, e.g. notes: users get read, write and delete, but **Dead Zone notes: admin only**.

**Typical RBAC workflow**

1. User registers or signs up; the server **assigns a role** (user, admin, etc.).
2. On later requests the user sends their **token** (session ID for stateful, or JWT for stateless).
3. The server **determines the role**, from the token itself or via a **DB lookup**, **early in the request cycle**.
4. The role is passed along to later **middleware / logic**, which checks access.
5. If the role isn't allowed (e.g. role = user accessing Dead Zone notes), the server returns **403 Forbidden** (not enough permission).

> The middleware chain is covered in a future video.

---

## 6. Security Best Practices

### 6.1 Send generic error messages in authentication flows

- Helpful messages like **"User not found"**, **"Incorrect password"** and **"Account locked due to too many failed attempts"** help attackers.
  - "User not found" → attacker moves on to another email.
  - "Incorrect password" → attacker now knows the **username is valid** and only needs to brute-force or dictionary-attack the password, so their **attack surface narrows**.
- **Rule:** keep **all authentication-related messages generic**, e.g. **"Authentication failed"**, for all failure cases.
- User-friendly messages are fine in **other** workflows (validation, other APIs), just **not in authentication**.

### 6.2 Timing attacks

Typical login steps:

1. **Find the user** by email/username.
2. **Check if the account is locked/suspended** (many servers lock accounts for minutes or a day after too many failures).
3. **Compare the password**: hash the provided password and compare with the stored hash.
   - Passwords are **never stored in plain text**; they're hashed, and the server can only hash the provided password and compare.

**The leak**

- Invalid username → fails at step 1 → **fast response**.
- Valid username but wrong password → reaches step 3 (hashing takes longer) → **slower response** (e.g. ~200 ms more).
- An attacker measures this difference to learn **whether the username exists**, then focuses on the right target.

**Defenses**

1. **Constant-time operations:** use cryptographically secure **constant-time comparison functions** for password hashes, so execution time doesn't vary with input similarity.
2. **Simulate a response delay:** e.g. `setTimeout` in Node or `time.Sleep` in Go. Even when the username doesn't match, wait about the same time (e.g. 200 ms) before responding, so attackers can't tell the cases apart.

> The video notes timing attacks are **rare** but worth knowing.

---

## 7. Quick Reference Cheat Sheet

### Evolution of authentication

| Era | Mechanism | Principle |
| --- | --- | --- |
| Pre-industrial | Handshake / elder's word | Human trust (implicit) |
| Medieval | Wax seals | Something you **have** |
| Industrial / telegraph | Pass phrases | Something you **know** |
| 1961 (CTSS) | Passwords on mainframes | Plain-text lesson → hashing |
| 1970s | Diffie-Hellman, PKI, Kerberos | Asymmetric crypto, tickets |
| 1990s | MFA, biometrics | Know + Have + Are |
| 21st century | OAuth 2.0, JWT, OIDC, Zero Trust, WebAuthn | Delegation, tokens, passwordless |
| Future | Decentralized ID, behavioral biometrics, post-quantum crypto | |

### Sessions vs JWT

| | Session | JWT |
| --- | --- | --- |
| State | Server-side (stateful) | In the token (stateless) |
| Storage lookup per request | Yes (Redis/DB) | No (just verify the signature) |
| Revocation | Easy | Hard (needs blacklist or secret rotation) |
| Scaling across regions | Harder | Easier |

### OAuth 2.0 flows

| Flow | Use case |
| --- | --- |
| Authorization Code | Server-side apps |
| Implicit | Browser apps (discouraged) |
| Client Credentials | Machine-to-machine |
| Device Code | Smart TVs / limited-input devices |

### Status codes mentioned

| Situation | Code |
| --- | --- |
| Not authorized / authentication failed | **Unauthorized / forbidden** (convention-dependent) |
| Authenticated but lacking permission (RBAC) | **403 Forbidden** |

### Key principles to remember

1. **AuthN = who are you; AuthZ = what can you do.**
2. **Never store passwords in plain text**: hash them.
3. HTTP is **stateless**; sessions add memory, and JWTs move that state into the token.
4. **Stateful = easier control and revocation; stateless = easier scaling.** A hybrid (stateful for browsers, stateless for mobile and third parties) combines both.
5. Store session cookies as **HTTP-only** so JavaScript can't read them.
6. **Don't share passwords for delegation**: use OAuth tokens with limited scopes.
7. **OAuth 2.0 = authorization; OIDC (ID token) = authentication** on top of it.
8. **API keys** suit machine-to-machine access.
9. **RBAC**: assign roles with specific permissions, and check them early in the request cycle.
10. **Generic auth error messages** and **equalized response times** to defeat enumeration and timing attacks.
11. In production, prefer an **external auth provider** (Auth0, Clerk) unless you're very confident in your own implementation.
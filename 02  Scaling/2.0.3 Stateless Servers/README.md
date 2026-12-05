# 2.0.3 - Stateless Servers

> [!NOTE]
> **State** is information the application needs to remember between requests, such as a login session, a shopping cart, or an uploaded file. A server is **stateless** when it does not rely on its own memory or disk as the only place that information lives.

## 1. The problem: a user's next request may go elsewhere

Alice signs in and adds two items to her cart. Suppose server A keeps her session in its memory, while her browser keeps a cookie containing the session ID. If the load balancer sends her next request to B, B has never seen that session. Alice may appear signed out or lose her cart.

With multiple servers, any request may reach any healthy server. If one server alone knows a user's state, the other servers cannot handle that request correctly.

## 2. Sticky sessions: a quick workaround

The load balancer can use a cookie to keep Alice on server A. This is called a **sticky session** (or session affinity). It can work without changing application code, but it has tradeoffs:

- Traffic can become uneven: A may be overloaded while B and C are idle.
- If A fails and the session existed only in A's memory, Alice's session is lost when she moves to another server.
- Scaling in or deploying servers becomes harder because users are tied to particular instances.

> [!WARNING]
> Sticky sessions hide server-local state; they do not make it shared or durable. A crash can lose every in-memory session on that server.

## 3. Put shared session state in a store

Instead, keep session data in a shared session store, often a fast key-value store such as Redis. The browser sends its session ID; whichever application server receives the request reads the session from the shared store. Now A, B, or C can serve Alice.

This adds a network call and a dependency that must be operated reliably. The added delay depends on the network and store; it is not always exactly 1 ms. Configure the store for the session's durability and availability needs, and protect session IDs like credentials.

> [!TIP]
> **Intuition:** Application servers can be interchangeable when they all read shared state from the same source of truth.

## 4. Carry small state in a signed token

Another option is a signed token, often a JSON Web Token (JWT), that carries claims such as a user's identity and expiry. Any server with the signing key can verify that the token was issued by a trusted party without looking up a session on every request.

| Benefit | Tradeoff |
|---|---|
| No session-store lookup for the claims in the token | Tokens travel with requests, so keep them small |
| Any server can verify the signature | A signature protects integrity; it does **not** encrypt the contents |
| Useful for short-lived identity claims | Immediate revocation or changing claims is difficult without a shared check or denylist |

Use short expirations, keep secrets out of token claims, and use a shared store for data that is large, changes often, or must be revoked quickly. For example, identity can be in a short-lived token while a cart remains in a database or shared store.

## 5. Store files outside application servers

If Alice uploads `avatar.png` to server A's local disk, a later request routed to B may not find it. Local disk is unique to that instance and may disappear when the instance is replaced.

Store durable uploads in **object storage**, which is designed to hold files and make them available to multiple servers. A **content delivery network (CDN)** can cache popular files at edge locations closer to users. On a cache hit, the browser gets the file from a nearby edge; on a miss, the CDN fetches it from the object storage origin and may cache it for later requests.

The browser can often fetch images directly from the CDN, reducing both application-server work and long-distance transfer from the origin.

## 6. Where should state go?

| Data | Common home | Why |
|---|---|---|
| Login session | Shared session store, or a short-lived signed token for suitable claims | Any app server can authenticate the request |
| Shopping cart / orders | Database or shared store, based on durability needs | Business data should not disappear with one app server |
| Uploaded files | Object storage; CDN for frequently read files | Durable and accessible from any server or user |
| Temporary cache | Local or shared cache | Safe only if it can be rebuilt and is not the sole copy |

> [!IMPORTANT]
> Stateless does not mean an application uses no state. It means state that must survive a request or server replacement lives in an appropriate shared system, rather than only in one app server's memory or disk.

## Quick recap

- Server-local sessions make users depend on one instance; sticky sessions only pin them there.
- A shared session store lets any server handle the next request, with an extra dependency and network hop.
- Signed tokens avoid a lookup for their claims, but are not encrypted and are harder to revoke immediately.
- Keep durable files in object storage; a CDN caches them closer to users.
- Stateless application servers can be added, removed, or replaced more safely, provided their shared dependencies are reliable too.

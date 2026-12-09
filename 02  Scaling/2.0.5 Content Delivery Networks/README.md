# 2.0.5 - Content Delivery Networks (CDNs)

> [!NOTE]
> A **content delivery network (CDN)** caches content on servers around the world so users can fetch it from a nearby network location instead of always reaching one distant origin.

## 1. The problem: distance adds latency

Suppose the application origin is in Virginia. A user in London might see about **75 ms per round trip (RTT)**; a user in Sydney might see around **200 ms**. These are examples, not guarantees: network routes vary. If a page has sequential network dependencies, their round trips add up, although browsers can fetch many assets in parallel and HTTP/2 or HTTP/3 can multiplex requests.

You cannot make light travel faster. For reusable content, bring a copy closer to the user. Images, scripts, stylesheets, and videos are often identical for many users and can make up a large share of a page's bytes.

## 2. Put copies at the edge

A CDN operates **edge locations** in many regions. Network routing sends a user to a suitable edge, usually close by in network terms. The edge serves a cached copy when it has one; a miss fetches the object from an upstream cache or the origin, stores it according to its cache rules, and returns it.

```mermaid
flowchart LR
    U[User] --> E[Nearby CDN edge]
    E -->|Cache hit| U
    E -->|Cache miss| S[Origin shield or upstream cache]
    S -->|Cache miss| O[Origin]
    O --> S
    S --> E
```

The first request at a cold edge may take longer. Other edges may already have the file, and a tiered cache can sometimes serve a miss without going all the way to the origin. Examples of CDN providers include Cloudflare, Fastly, Akamai, and Amazon CloudFront; teams generally use the provider's network rather than operating every edge server themselves.

> [!TIP]
> A CDN is a distributed cache, much like cache-aside from the previous lesson, with copies placed near users. It speeds up cacheable content; dynamic or uncached requests can still travel to the origin.

## 3. Version files so long caching stays safe

Suppose `logo.png` is cached at an edge for a day. Replacing the origin file with a new logo does not automatically replace copies already cached at edges or in browsers. A CDN purge can help, but it may not clear a user's browser cache.

Instead, give each changed file a new, content-hashed name, such as `logo.3f9a2.png`. A build tool can generate these names. Then the old URL still means the old bytes, and the new version gets a new URL. Hashed assets can use a long cache lifetime, for example:

```http
Cache-Control: public, max-age=31536000, immutable
```

That allows caching for a year. Keep the HTML shorter-lived or revalidate it so browsers discover the latest asset names. Upload new assets before publishing HTML that refers to them.

## 4. Keep private pages out of shared caches

Never let a shared CDN cache a personalized page as if it were public. If a cache key ignores the user or session, Alice could receive Bob's cart or account page.

| Directive | Meaning |
|---|---|
| `Cache-Control: private` | A shared cache such as a CDN must not store the response; a user's browser may still cache it. |
| `Cache-Control: no-store` | Caches should not store the response. Use for sensitive content or when storage is not appropriate. |

Configure the CDN to respect the origin's cache policy, and test authenticated responses. `private` does not mean “never cached anywhere.”

> [!WARNING]
> A caching-rule mistake can expose one user's response to another. Default personalized or account content to private, and use `no-store` when even browser caching is not acceptable.

## 5. Protect the origin during spikes

For popular, cacheable files, a CDN can serve many requests from edge locations, so a traffic spike does not send every request to the origin. It can also reduce origin bandwidth and help absorb some abusive traffic. Uncached or dynamic requests may still reach the origin, so a CDN alone does not guarantee DDoS protection; origin access and security controls still matter.

With many edge locations, several edges may miss on the same object. An **origin shield** is an additional shared cache between edges and the origin. Edges ask the shield first; it can serve a cached object or fetch it upstream, reducing duplicate origin traffic. It helps consolidate cache fills, but does not guarantee an object is fetched only once forever: expiry, eviction, cache keys, and configuration still matter. Choose a shield region with a good network path to the origin.

## Quick recap

- Distance adds network latency; a CDN serves cacheable content from a nearby edge.
- Edges use pull-through caching: a miss fetches from an upstream cache or origin.
- Content-hashed filenames let static assets be cached for a long time while new versions get new URLs.
- Use `private` to keep responses out of shared caches; use `no-store` when they should not be stored.
- CDNs can reduce origin load and absorb some spikes; origin shields consolidate many edge misses.

## Further reading

- [Cache-Control header (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [CloudFront request collapsing (AWS)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorCustomOrigin.html)
- [CloudFront Origin Shield (AWS)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html)

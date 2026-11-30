# 2.0.2 - Load Balancing

> [!NOTE]
> Scaling out adds servers; a **load balancer** makes them usable as one service. Clients connect to a stable public address, and the balancer forwards traffic to healthy servers in its **pool** (also called a target group).

## 1. Why put a load balancer in front?

If users connect directly to server B, servers A and C may sit idle. A load balancer provides one front door, distributes incoming connections or requests across the pool, and relays responses. Servers can be added, removed, or replaced without changing the address clients use.

## 2. How does it choose a server?

| Strategy | How it works | Best fit / caveat |
|---|---|---|
| **Round robin** | Sends each new connection or request to the next server: A, B, C, A... | Simple and fair by count when servers and request costs are similar. It does not measure how much work a request takes. |
| **Weighted round robin** | Sends traffic in configured proportions, such as A:B:C = 2:1:1 | Useful when servers have different capacities; weights must be tuned. |
| **Least connections** | Prefers the server with the fewest active connections | Can help when connections last different lengths. Connection count is only a rough proxy for work; HTTP/2 may carry many requests over one connection. |
| **Least response time / least outstanding requests** | Prefers a server with lower observed latency or fewer unfinished requests | Adapts to load, but measurements and policies vary by balancer. |
| **IP hash** | Maps a client's IP address consistently to a server | Can provide affinity, but may distribute unevenly when many users share an IP. |
| **Power of two choices** | Picks two servers at random and chooses the less busy one | A simple way to make better choices using a load signal. |

> [!TIP]
> Imagine page reads take 5 ms but report exports take 5 seconds. Round robin counts assignments, not the effort behind them. If heavy requests line up with one server's turns, that server can get overloaded while others are underused. A load-aware strategy can help, but no single strategy fits every workload.

## 3. Health checks route around trouble

The balancer periodically checks whether each server is healthy, often by calling a health endpoint such as `GET /health`. After a configured number of failed checks, it stops sending new traffic there; after successful checks, it can add the server back.

If server C fails, the balancer can send new traffic to A and B. **A health check does not create a replacement server.** An orchestrator or autoscaler can start a replacement, while spare capacity lets the remaining servers handle the extra load. Without enough headroom, users may still see slower responses or errors.

## 4. The load balancer needs redundancy too

A single self-managed load balancer could itself become a single point of failure. Common designs run redundant balancers, such as active/passive with a shared virtual IP address (VIP), or use a managed, distributed load-balancing service. The exact failover design depends on the environment.

In active/passive failover, a standby detects that the active balancer has failed and takes over the service address. Detection and recovery take time, and connections already in progress may break. Clients or services should retry safe requests with backoff; writes need care to avoid doing the same operation twice.

## 5. Layer 4 and Layer 7 routing

| Type | What it can inspect | Example |
|---|---|---|
| **Layer 4 (L4)** | Network addresses and transport ports; forwards TCP or UDP traffic | Send a connection to a server pool |
| **Layer 7 (L7)** | Application request details such as HTTP host, path, headers, or cookies | Route `/api` to API servers and `/images` to an image service |

L7 routing can let services scale and deploy independently. Depending on the product and configuration, an L7 balancer may also terminate Transport Layer Security (TLS), cache responses, or compress content.

## 6. Use the balancer during deployments

- **Rolling deployment:** Mark one server as unavailable for new traffic (drain it), let in-flight requests finish within a grace period, update it, wait for its health check, then return it to the pool. Repeat for the other servers. This reduces disruption, but does not guarantee zero errors; long-lived requests and failed instances need handling.
- **Blue-green deployment:** Run a complete new version (green) alongside the current one (blue), then switch traffic. If the new version has problems, switch back. This makes rollback easier, but needs extra capacity and compatible data changes.

## Quick recap

- A load balancer gives a server pool one stable entry point.
- Round robin balances by count; least connections or other load-aware methods can adapt to uneven work.
- Health checks stop new traffic to unhealthy servers; separate capacity management replaces them.
- The load balancer also needs a highly available design.
- L4 forwards network connections; L7 can route using HTTP details.
- Draining and health checks support safer rolling deployments; blue-green makes traffic switching and rollback clearer.

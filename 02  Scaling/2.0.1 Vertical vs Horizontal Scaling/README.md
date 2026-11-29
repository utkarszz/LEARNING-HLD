# 2.0.1 - Vertical vs Horizontal Scaling

> [!NOTE]
> A server has a finite budget of **CPU, memory, disk, and network**. Its capacity is how much work it can handle while meeting the system's performance goals.

## 1. When one server is no longer enough

Every page view or photo upload sends requests from a user's device to your service. With light traffic, one machine may barely notice the work. If traffic suddenly grows 120x, a server rated for **400 requests per second (RPS)** cannot keep up with **480 RPS**:

- CPU can reach 100%, while requests wait in a queue.
- **Latency** is the time one request takes to get a response. As the queue grows, latency rises; eventually some users time out.

Watch for CPU or another resource reaching its limit, growing queues, rising latency, and timeouts. There are two main ways to add capacity.

## 2. Scale up: use a bigger machine

**Vertical scaling** (scaling up) means replacing a machine with one that has more CPU, memory, or faster storage. The application can often keep the same design, so this is a simple first step.

For example, if a 4-vCPU machine handles 400 RPS at full CPU, a 16-vCPU machine might handle roughly four times as much for the same workload. At 480 RPS, that is about 30% of its estimated capacity. If the smaller machine costs $150/month, the larger one might cost around $600/month. These are illustrative numbers; real performance and cloud pricing vary.

**Limits:** machines have a maximum size, and larger machines may cost more per unit of capacity. Applications also may not use many cores efficiently because of shared locks, memory, or storage. Resizing can require a restart or migration. And if the entire service depends on one machine, that machine is a **single point of failure (SPOF)**: its failure can take the service offline.

## 3. Scale out: add more machines

**Horizontal scaling** (scaling out) means running multiple machines with the same application. When more capacity is needed, add instances. Their combined capacity can grow substantially, provided the application and its dependencies can share the work.

Requests need a common entry point that directs them to healthy instances. A **load balancer** does this and can stop sending traffic to an unhealthy server. If one of four servers fails, the service can continue on the other three **only if** they have enough spare capacity. Plan for a failure, rather than assuming every server will always be available.

Scaling out usually needs more design work than scaling up: application instances should be interchangeable, and shared state often belongs in a database, cache, or other shared service. Adding servers is not unlimited; databases, networks, and other dependencies can become the next bottleneck.

## 4. Autoscaling follows demand

Traffic often changes through the day. If evening traffic is ten times higher than overnight traffic, keeping peak capacity running all night can waste money. An **autoscaler** adds instances as demand rises and removes them when it falls. CPU around 50% could be one scaling target; queues, request rate, or latency may be better signals for some services.

Autoscaling works best when application instances are interchangeable, sit behind a load balancer, and can start quickly. Keep a minimum number for availability and enough headroom while new instances start.

> [!WARNING]
> Autoscaling reacts after it sees demand; a new server may take minutes to boot and warm up. During a flash sale or launch, traffic can exceed current capacity before new servers are ready. For known events, scale ahead of time. Keep spare capacity for unexpected spikes.

## 5. Compare the approaches

| | Scale up (vertical) | Scale out (horizontal) |
|---|---|---|
| **How** | Use a larger machine | Add more machines |
| **Application changes** | Often few or none | Often needs shared state and load balancing |
| **Growth limit** | Limited by the largest machine | Can grow further, subject to system bottlenecks |
| **Failure impact** | One machine may be a SPOF | A node failure can be tolerated if remaining capacity is sufficient |
| **Cost** | Larger machines can become expensive | Often grows roughly with instance count, plus coordination and shared-service costs |
| **Operations** | Resize; may involve restart or migration | Add/remove instances; requires health checks and coordination |

## Quick recap

- **Scale up:** make one machine bigger. It is simple, but has a hardware ceiling and may leave a single point of failure.
- **Scale out:** add machines. It supports more growth and resilience, but needs load balancing and careful handling of shared state and capacity.
- **Autoscaling** adjusts instance count to demand, but cannot replace warm-up time or capacity headroom.

> [!TIP]
> **Intuition:** Start with the simplest capacity increase that meets the need. As one machine's limits or failure risk become a problem, distribute work across multiple machines and design the service to handle a node going away.

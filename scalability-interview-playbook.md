📈 1. Scalability Fundamentals

Q1: The Sudden Spike (Vertical vs. Horizontal)
**Scenario:** A single large instance is hit by 10x traffic. Why is horizontal scaling better, and what are the warm-up challenges?
- **Vertical Scaling:** Limited by hardware (CPU/RAM).
- **Horizontal Scaling:** Theoretically infinite; provides high availability.
- **Warm-up Challenges:** JIT compilation lag, Cache warming (cold starts), and Connection pooling surges.

```mermaid
graph LR
    subgraph Vertical
    V[Single Big Server]
    end
    subgraph Horizontal
    H1[Server 1]
    H2[Server 2]
    H3[Server 3]
    end
    User((User)) -->|Load Balancer| Horizontal
```


### Q2: State Management

**Scenario:** Users get logged out randomly after scaling horizontally.

* **Root Cause:** Session data is stored in the local RAM of Server A; Server B doesn't know the user.
* **Gold Standard:** **Stateless Architecture**. Move sessions to a distributed store like **Redis**.

```mermaid
graph TD
    User((User)) --> LB[Load Balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    S1 --> Redis[(Redis Session Store)]
    S2 --> Redis

```

---

## 🗄️ 2. Database Scaling

### Q3: Database Bottlenecks (Cache vs. Replicas)

**Scenario:** Read-heavy application is slowing down.

* **Caching:** Lowest latency, but introduces "Cache Invalidation" issues.
* **Read Replicas:** Native DB scaling, but introduces "Replication Lag".

### Q4: Cost-Efficiency (Build vs. Buy)

**Scenario:** When to Shard vs. Vertical Scaling?

* **SDE 2 Rule:** Scale vertically until you hit ~80% of the largest available cloud instance. Sharding adds significant engineering overhead (application code changes).

### Q5: The Single Point of Failure

**Scenario:** Master DB goes down.

* **Design:** Use **Graceful Degradation**. Enable a "Read-Only" mode so users can still browse content while writes are disabled or queued.

### Q6: The "Hot Key" (Ronaldo) Problem

**Scenario:** Shard #5 crashes because of a celebrity user.

* **Solution:** **Salting**. Append a random number to the Shard Key (e.g., `Ronaldo_1`, `Ronaldo_2`) to split the celebrity's data across multiple shards.

### Q7: Consistent Hashing

**Scenario:** Adding a node without re-shuffling 100% of data.

* **Algorithm:** **Consistent Hashing**. Data and nodes are placed on a ring. Adding a node only impacts $1/N$ of the data.

```mermaid
graph TD
    subgraph HashRing
    A[Node A] --- B[Node B]
    B --- C[Node C]
    C --- A
    end

```

### Q8: Scaling NoSQL vs. SQL

**Scenario:** Why is NoSQL "natively" more scalable?

* **NoSQL:** Uses **Denormalization** and avoids distributed joins. Designed for partitioning across clusters.

### Q9: Global Scaling (Latency)

**Scenario:** Tokyo vs. NY latency.

* **Strategy:** **Multi-Region Replication**. Read locally from Tokyo; write to the Global Master (usually US). Use **Vector Clocks** to resolve conflicts.

### Q10: Write-Heavy Scaling (Message Queues)

**Scenario:** 10M sensors sending logs per second.

* **Design:** Use **Kafka/RabbitMQ** as a buffer. This protects the DB from spikes (Load Leveling) and allows for **Batch Inserts**.

```mermaid
graph LR
    Sensors((Sensors)) --> Kafka{Kafka Queue}
    Kafka --> DB_Worker[DB Consumer]
    DB_Worker --> DB[(Database)]

```

---

## 🛠️ 3. Advanced Scalability Challenges

### Q11: The Thundering Herd

**Scenario:** A hot cache key expires, and 10k requests hit the DB at once.

* **Fix:** **Distributed Locking**. Only the first request updates the cache; others wait or use stale data.

### Q12: Microservices Granularity

**Scenario:** Scaling only the "heavy" part of the app.

* **Benefit:** Independent scaling. You can allocate high-CPU machines specifically for the "Video Transcoding" service without scaling the entire monolith.

### Q13: Auto-scaling Latency

**Scenario:** Scaling takes 3 minutes, but the spike hits in 10s.

* **Fix:** **Over-provisioning** (keep a 30% headroom) and **Predictive Scaling** (scaling based on historical time patterns).

### Q14: Database Migration (Double Writes)

**Scenario:** Moving to shards with zero downtime.

* **Steps:** 1. Double Write (Old + New) -> 2. Backfill Old Data -> 3. Verify -> 4. Cutover.

### Q15: The "N+1" Scalability Killer

**Scenario:** Loop makes 100 DB calls for 100 items.

* **Fix:** **Batch Fetching**. Use `SELECT * FROM users WHERE id IN (...)` to reduce 100 network trips to 1.

---

## 🛡️ 4. Reliability at Scale

### Q16: Smart Health Checks

**Scenario:** Server is "Up" but DB connection is dead.

* **Check:** Implement "Deep Health Checks" that verify downstream dependencies, not just a simple Ping.

### Q17: Circuit Breakers

**Scenario:** One slow service crashes the whole system.

* **Fix:** Trip the "Circuit" after $N$ failures to prevent **Cascading Failures**.

### Q18: Scaling the Load Balancer

**Scenario:** LB becomes the bottleneck.

* **Fix:** **DNS Round Robin** or **Anycast IP** to distribute traffic across multiple Load Balancers.

### Q19: Elasticity vs. Scalability

* **Scalability:** The *capacity* to handle more.
* **Elasticity:** The *automation* to scale up/down based on demand.

### Q20: Observability (Tracing)

**Scenario:** Tracking a request across 10 microservices.

* **Fix:** **Correlation IDs**. A unique ID injected into the request header to stitch logs together in tools like Jaeger.

```mermaid
sequenceDiagram
    User->>Gateway: Request (ID: 123)
    Gateway->>OrderService: Fetch (ID: 123)
    OrderService->>Inventory: Check (ID: 123)
    Inventory-->>User: Response (ID: 123)

```

---

*Created by Pritika Sharma for the Community.*

```

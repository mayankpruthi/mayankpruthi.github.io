# SQL Databases Compared: PostgreSQL vs MySQL vs SQL Server vs CockroachDB vs TimescaleDB

You know you need a SQL database. But which one?

Every SQL database speaks the same language (mostly), yet they differ wildly in how they store data, handle concurrency, scale, and perform under pressure. Picking the wrong one early means painful migrations later.

In this article, I'll compare the major SQL databases with real-world use cases — vehicle tracking, audit logs, e-commerce, analytics — so you can make an informed choice from day one.

---

## The Contenders

| Database | Type | Origin | License |
|----------|------|--------|---------|
| **PostgreSQL** | General purpose RDBMS | Open source | PostgreSQL License (free) |
| **MySQL** | General purpose RDBMS | Oracle (open source) | GPL / Commercial |
| **SQL Server** | Enterprise RDBMS | Microsoft | Commercial |
| **CockroachDB** | Distributed SQL | Cockroach Labs | BSL / Enterprise |
| **TimescaleDB** | Time-series (on PostgreSQL) | Timescale Inc | Apache 2.0 / TSL |

---

## How Data is Stored and Structured

This is where databases truly differ — and it impacts everything from read speed to write throughput.

### PostgreSQL — Heap Storage + MVCC

```
Table "users"
┌─────────────────────────────────────────────┐
│ Heap File (unordered rows on disk)          │
├─────────────────────────────────────────────┤
│ Page 0: [tuple1, tuple2, tuple3, ...]       │
│ Page 1: [tuple4, tuple5, tuple6, ...]       │
│ ...                                         │
└─────────────────────────────────────────────┘
         ↕
┌─────────────────────────────────────────────┐
│ B-tree Index (ordered pointers to heap)     │
│ Points to: (page_number, offset)            │
└─────────────────────────────────────────────┘
```

- **Storage:** Rows are stored in a **heap** (unordered). Indexes point back to the heap.
- **MVCC:** Every `UPDATE` creates a new row version. Old versions stay until `VACUUM` cleans them up.
- **Implication:** Reads may need to check visibility of each tuple. Writes are fast (append new version), but table bloat happens without regular vacuuming.

### MySQL (InnoDB) — Clustered Index

```
Table "users" (Primary Key: id)
┌─────────────────────────────────────────────┐
│ Clustered B+ Tree (data IS the index)       │
├─────────────────────────────────────────────┤
│ Leaf nodes contain FULL ROW DATA            │
│ Ordered by PRIMARY KEY                      │
└─────────────────────────────────────────────┘
         ↕
┌─────────────────────────────────────────────┐
│ Secondary Index (B+ tree)                   │
│ Leaf nodes contain: (indexed_col → PK)      │
│ Requires "double lookup" to get full row    │
└─────────────────────────────────────────────┘
```

- **Storage:** Data is physically ordered by the primary key (clustered index). The table IS a B+ tree.
- **Secondary indexes** store the primary key as a pointer, so lookups need two tree traversals.
- **Implication:** Sequential primary key reads are extremely fast (data locality). But secondary index reads are slower than PostgreSQL's direct heap pointer.

### SQL Server — Clustered + Columnstore

```
┌────────────────────────────────┐
│ Row Store (default)            │
│ Clustered index = data order   │
│ Similar to InnoDB              │
└────────────────────────────────┘

┌────────────────────────────────┐
│ Columnstore Index (optional)   │
│ Data stored column-by-column   │
│ Compressed, batch-mode reads   │
│ Great for analytics            │
└────────────────────────────────┘
```

- Offers both row-based and column-based storage in the same engine.
- **Columnstore** compresses data 10x and accelerates aggregation queries.

### CockroachDB — Distributed Key-Value (LSM Tree)

```
┌────────────────────────────────────────────┐
│ SQL Layer (parses, plans, optimizes)       │
├────────────────────────────────────────────┤
│ KV Layer (distributed key-value store)     │
│ Uses Pebble (LSM-tree based, like RocksDB)│
├────────────────────────────────────────────┤
│ Raft Consensus (replication across nodes)  │
└────────────────────────────────────────────┘

Data split into "Ranges" (~512MB each)
Each range replicated 3x across nodes
```

- Rows are serialized into key-value pairs and stored in an LSM tree.
- Automatically shards and replicates data across nodes.
- **Implication:** Writes go through consensus (slower per-write), but you get global distribution out of the box.

### TimescaleDB — Hypertables (Chunked Time Partitions)

```
Hypertable "vehicle_events"
┌────────────────────────────────────────────┐
│ Chunk 1: 2024-01-01 to 2024-01-07         │
│ Chunk 2: 2024-01-08 to 2024-01-14         │
│ Chunk 3: 2024-01-15 to 2024-01-21         │
│ ...                                        │
└────────────────────────────────────────────┘
Each chunk = separate PostgreSQL table
Queries automatically route to relevant chunks
Old chunks can be compressed or dropped
```

- Built on PostgreSQL but auto-partitions by time.
- Recent data stays uncompressed (fast writes). Old data gets compressed 90%+.
- **Implication:** Perfect for append-heavy, time-ordered data. Poor for random updates.

---

## Indexing: How to Add and When to Use

### B-Tree Index (Default in all SQL databases)

The workhorse. Best for equality and range queries.

```sql
-- PostgreSQL / MySQL / SQL Server
CREATE INDEX idx_users_email ON users(email);

-- Composite index (left-to-right order matters!)
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);
```

**Use when:** `WHERE email = ?`, `WHERE user_id = ? AND created_at > ?`

**Rule of thumb:** The column you filter on most goes first. The column you sort by goes last.

### Hash Index

O(1) lookups but no range support.

```sql
-- PostgreSQL only
CREATE INDEX idx_sessions_token ON sessions USING HASH(token);
```

**Use when:** Exact match only (`WHERE token = ?`). Never for `>`, `<`, `BETWEEN`.

### GIN Index (Generalized Inverted Index)

For JSONB, arrays, full-text search.

```sql
-- PostgreSQL
CREATE INDEX idx_events_payload ON events USING GIN(payload jsonb_path_ops);

-- Now this is fast:
SELECT * FROM events WHERE payload @> '{"action": "click"}';
```

**Use when:** Searching inside JSON documents, arrays, or full-text.

### Partial Index

Index only the rows that matter.

```sql
-- PostgreSQL
CREATE INDEX idx_orders_pending ON orders(created_at)
  WHERE status = 'pending';

-- Only indexes pending orders = smaller, faster index
```

**Use when:** You always filter by a condition. Why index rows you never query?

### Columnstore Index

For analytical workloads.

```sql
-- SQL Server
CREATE NONCLUSTERED COLUMNSTORE INDEX idx_events_analytics
  ON events(event_type, user_id, created_at, amount);

-- TimescaleDB (via compression)
ALTER TABLE events SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'vehicle_id',
  timescaledb.compress_orderby = 'timestamp DESC'
);
```

**Use when:** Running `SUM`, `COUNT`, `AVG` over millions of rows.

### Index Strategy Cheat Sheet

| Query Pattern | Best Index | Example |
|---------------|-----------|---------|
| `WHERE id = ?` | Primary Key (clustered) | Default |
| `WHERE email = ?` | B-tree on email | `CREATE INDEX ... ON users(email)` |
| `WHERE status = ? AND date > ?` | Composite B-tree | `CREATE INDEX ... ON orders(status, date)` |
| `WHERE payload->>'key' = ?` | GIN | `CREATE INDEX ... USING GIN(payload)` |
| `WHERE ST_DWithin(...)` | GiST / SPATIAL | `CREATE INDEX ... USING GIST(location)` |
| `GROUP BY month, SUM(amount)` | Columnstore | See above |
| `WHERE token = ?` (exact only) | Hash | `CREATE INDEX ... USING HASH(token)` |

---

## Read-Heavy vs Write-Heavy: Which Database Wins?

### When Reads Dominate (90% reads, 10% writes)

**Examples:** Product catalog, user profiles, content sites

| Database | Why It Works |
|----------|-------------|
| **MySQL (InnoDB)** | Clustered index gives excellent read locality. Read replicas scale linearly. Proven at Facebook scale. |
| **PostgreSQL** | Powerful query planner, partial indexes, materialized views for caching complex queries. |
| **SQL Server** | Columnstore indexes for mixed OLTP + analytics on same data. |

**Scaling approach:**

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Primary │────▶│ Replica 1│     │ Replica 2│
│  (writes)│     │ (reads)  │     │ (reads)  │
└──────────┘     └──────────┘     └──────────┘
                        ↑               ↑
                   App routes reads to replicas
```

```sql
-- MySQL: Create read replica
-- (typically done at infrastructure level, e.g., AWS RDS)

-- Application-level routing (pseudo-code)
if (query.isReadOnly()) {
  connection = replicaPool.getConnection();
} else {
  connection = primaryPool.getConnection();
}
```

### When Writes Dominate (70%+ writes)

**Examples:** Event logging, IoT telemetry, vehicle tracking, audit trails

| Database | Why It Works |
|----------|-------------|
| **TimescaleDB** | Hypertable chunking = append-only writes never contend. Compression for old data. |
| **CockroachDB** | Distributes write load across nodes. LSM tree is write-optimized. |
| **PostgreSQL** | With proper partitioning and `UNLOGGED` tables for non-critical data. |

**Scaling approach:**

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Node 1  │  │  Node 2  │  │  Node 3  │
│ Range A-M│  │ Range N-Z│  │  Range #  │
└──────────┘  └──────────┘  └──────────┘
      ↑             ↑             ↑
   Writes automatically routed to owning node
   (CockroachDB / distributed approach)
```

```sql
-- PostgreSQL: Partition by time for write-heavy event tables
CREATE TABLE events (
    id BIGSERIAL,
    event_type TEXT,
    payload JSONB,
    created_at TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE events_2024_01 PARTITION OF events
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE events_2024_02 PARTITION OF events
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

---

## Real-World Use Cases: Which Database for What?

### 1. Vehicle Tracking System (GPS events, millions per hour)

**The challenge:** 100K vehicles sending GPS coordinates every 5 seconds = 20M events/hour. Need to query latest position + historical routes.

**Winner: TimescaleDB**

```sql
-- Schema
CREATE TABLE vehicle_events (
    vehicle_id   UUID NOT NULL,
    timestamp    TIMESTAMPTZ NOT NULL,
    latitude     DOUBLE PRECISION,
    longitude    DOUBLE PRECISION,
    speed_kmh    SMALLINT,
    fuel_level   SMALLINT,
    engine_status TEXT
);

-- Convert to hypertable (auto-partitions by time)
SELECT create_hypertable('vehicle_events', 'timestamp');

-- Add space partitioning for parallel writes
SELECT add_dimension('vehicle_events', 'vehicle_id', number_partitions => 16);

-- Index for "latest position of vehicle X"
CREATE INDEX idx_vehicle_latest ON vehicle_events(vehicle_id, timestamp DESC);

-- Query: Get last known position of each vehicle
SELECT DISTINCT ON (vehicle_id)
    vehicle_id, timestamp, latitude, longitude, speed_kmh
FROM vehicle_events
ORDER BY vehicle_id, timestamp DESC;

-- Query: Route of vehicle X in last 24 hours
SELECT timestamp, latitude, longitude, speed_kmh
FROM vehicle_events
WHERE vehicle_id = 'abc-123'
  AND timestamp > NOW() - INTERVAL '24 hours'
ORDER BY timestamp;
```

**Why TimescaleDB:**
- 100K+ inserts/sec on modest hardware
- Auto-partitioning means no manual partition management
- Compression reduces storage 90%+ for old data
- Continuous aggregates for real-time dashboards
- Retention policies auto-delete data older than X days

**Why NOT MySQL/PostgreSQL (vanilla):**
- At 20M rows/hour, a single table becomes unmanageable
- Manual partitioning is tedious and error-prone
- No built-in compression or retention policies

---

### 2. Audit Database (Compliance, immutable event log)

**The challenge:** Every user action must be logged immutably. Regulators may query years of history. Data must never be deleted or modified.

**Winner: PostgreSQL (with partitioning) or CockroachDB (if multi-region)**

```sql
-- PostgreSQL approach
CREATE TABLE audit_log (
    id          BIGSERIAL,
    actor_id    UUID NOT NULL,
    action      TEXT NOT NULL,
    resource    TEXT NOT NULL,
    resource_id TEXT,
    changes     JSONB,
    ip_address  INET,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Prevent any modifications
CREATE RULE no_update AS ON UPDATE TO audit_log DO INSTEAD NOTHING;
CREATE RULE no_delete AS ON DELETE TO audit_log DO INSTEAD NOTHING;

-- Indexes for common audit queries
CREATE INDEX idx_audit_actor ON audit_log(actor_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource, resource_id, created_at DESC);
CREATE INDEX idx_audit_changes ON audit_log USING GIN(changes);

-- Query: What did user X do last month?
SELECT action, resource, resource_id, changes, created_at
FROM audit_log
WHERE actor_id = 'user-uuid-here'
  AND created_at BETWEEN '2024-06-01' AND '2024-07-01'
ORDER BY created_at DESC;

-- Query: Who modified record Y?
SELECT actor_id, action, changes, created_at
FROM audit_log
WHERE resource = 'orders' AND resource_id = 'order-12345'
ORDER BY created_at DESC;
```

**Why PostgreSQL:**
- GIN indexes make JSONB `changes` field searchable
- Rules prevent accidental mutation
- Partitioning handles growth (drop old partitions when legally allowed)
- Proven compliance story (HIPAA, SOX, GDPR)

**Why CockroachDB (multi-region audit):**
- If you need audit logs across geographic regions with local read latency
- Built-in geo-partitioning: US data stays in US, EU data stays in EU
- Strongly consistent — no "I wrote it but can't read it" issues

---

### 3. E-Commerce (Orders, Products, Inventory)

**The challenge:** Mixed read/write workload. Product reads are 10x more than order writes. Need transactions for checkout, eventual consistency OK for product browsing.

**Winner: MySQL or PostgreSQL**

```sql
-- MySQL is particularly strong here due to:
-- 1. Clustered index = fast PK lookups for product pages
-- 2. Read replicas for product catalog
-- 3. Proven at Shopify, Airbnb, GitHub scale

-- Product table
CREATE TABLE products (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(255) UNIQUE,
    price_cents INT NOT NULL,
    stock       INT NOT NULL DEFAULT 0,
    category_id INT,
    attributes  JSON,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_category (category_id),
    INDEX idx_slug (slug)
) ENGINE=InnoDB;

-- Order with transaction safety
START TRANSACTION;

-- Decrement stock (with lock)
UPDATE products SET stock = stock - 1
WHERE id = 42 AND stock > 0;

-- Check if update succeeded
-- (if 0 rows affected, item is out of stock)

INSERT INTO orders (user_id, total_cents, status)
VALUES (123, 2999, 'confirmed');

INSERT INTO order_items (order_id, product_id, quantity, price_cents)
VALUES (LAST_INSERT_ID(), 42, 1, 2999);

COMMIT;
```

**Why MySQL:**
- InnoDB clustered index = product lookups by ID are a single disk seek
- Battle-tested at massive e-commerce scale (Shopify runs on MySQL)
- Read replicas are trivial to set up
- Simple to operate compared to PostgreSQL's vacuum overhead

**Why PostgreSQL instead:**
- If you need JSONB for flexible product attributes
- If you want PostGIS for store locators
- If you need advanced constraints (exclusion constraints for scheduling)

---

### 4. Real-Time Analytics Dashboard

**The challenge:** 500M rows of event data. Dashboard needs sub-second aggregations with filters.

**Winner: SQL Server (Columnstore) or TimescaleDB (Continuous Aggregates)**

```sql
-- SQL Server with Columnstore
CREATE TABLE page_events (
    event_id    BIGINT IDENTITY PRIMARY KEY,
    user_id     INT,
    page_url    NVARCHAR(500),
    event_type  NVARCHAR(50),
    duration_ms INT,
    created_at  DATETIME2
);

-- Add columnstore for analytics
CREATE NONCLUSTERED COLUMNSTORE INDEX idx_events_cs
ON page_events(user_id, page_url, event_type, duration_ms, created_at);

-- This query scans 500M rows in <1 second with columnstore
SELECT
    page_url,
    COUNT(*) as views,
    AVG(duration_ms) as avg_duration,
    COUNT(DISTINCT user_id) as unique_users
FROM page_events
WHERE created_at > DATEADD(day, -7, GETDATE())
GROUP BY page_url
ORDER BY views DESC;
```

```sql
-- TimescaleDB with Continuous Aggregates
CREATE MATERIALIZED VIEW hourly_page_stats
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', created_at) AS hour,
    page_url,
    COUNT(*) as views,
    AVG(duration_ms) as avg_duration,
    COUNT(DISTINCT user_id) as unique_users
FROM page_events
GROUP BY hour, page_url;

-- Auto-refresh every 5 minutes
SELECT add_continuous_aggregate_policy('hourly_page_stats',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '5 minutes'
);

-- Dashboard query (hits materialized view, instant)
SELECT * FROM hourly_page_stats
WHERE hour > NOW() - INTERVAL '7 days'
ORDER BY views DESC
LIMIT 20;
```

---

### 5. Multi-Tenant SaaS Application

**The challenge:** 10,000 tenants sharing one database. Need isolation, per-tenant performance, and easy onboarding.

**Winner: PostgreSQL (Row-Level Security) or CockroachDB (geo-distributed)**

```sql
-- PostgreSQL: Row-Level Security for tenant isolation
CREATE TABLE documents (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id  UUID NOT NULL,
    title      TEXT,
    content    TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Partition by tenant for large deployments
CREATE INDEX idx_docs_tenant ON documents(tenant_id, created_at DESC);

-- Enable RLS
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see their tenant's data
CREATE POLICY tenant_isolation ON documents
    USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- In application code, set tenant context per request:
-- SET app.current_tenant = 'tenant-uuid-here';

-- Query (RLS automatically filters)
SELECT * FROM documents ORDER BY created_at DESC LIMIT 20;
-- Only returns current tenant's documents, guaranteed at DB level
```

---

## Scaling Approaches Compared

### Vertical Scaling (Scale Up)

All SQL databases support this. Bigger machine = more performance.

| Database | Practical Vertical Limit |
|----------|-------------------------|
| PostgreSQL | 64-128 cores, 1TB RAM, NVMe SSDs |
| MySQL | Similar to PostgreSQL |
| SQL Server | 128+ cores (Enterprise), in-memory OLTP |
| TimescaleDB | Same as PostgreSQL (it's an extension) |

### Horizontal Scaling (Scale Out)

This is where they differ significantly:

```
                    Scaling Spectrum
   ◄──────────────────────────────────────────────►
   Single Node              →              Global Distribution

   MySQL          PostgreSQL        CockroachDB
   (replicas)     (Citus/partitions) (native distribution)
```

| Strategy | Database | How |
|----------|----------|-----|
| **Read replicas** | MySQL, PostgreSQL | Replicate writes to read-only copies. App routes reads to replicas. |
| **Sharding (manual)** | MySQL, PostgreSQL | Split data by tenant/region. App knows which shard to query. |
| **Sharding (automatic)** | CockroachDB, Citus (PG) | Database handles shard routing transparently. |
| **Partitioning** | All | Split one table into smaller physical chunks (by time, range, hash). |
| **Federation** | MySQL | Different databases for different features (users DB, orders DB). |

### Read Replica Setup (MySQL example)

```sql
-- Primary: enable binary logging (my.cnf)
-- server-id=1
-- log-bin=mysql-bin

-- Replica: point to primary
CHANGE MASTER TO
    MASTER_HOST='primary-host',
    MASTER_USER='repl_user',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=0;

START SLAVE;
```

### Sharding with Citus (PostgreSQL)

```sql
-- Distribute table across nodes by tenant_id
SELECT create_distributed_table('events', 'tenant_id');

-- Queries automatically route to correct shard
SELECT * FROM events WHERE tenant_id = 'abc';
-- → Only hits the node containing tenant 'abc'
```

---

## The Decision Matrix

| Use Case | Best Choice | Runner-Up | Why |
|----------|-------------|-----------|-----|
| **Vehicle/IoT tracking** | TimescaleDB | PostgreSQL (partitioned) | Time-partitioning, compression, retention built-in |
| **Audit / compliance log** | PostgreSQL | CockroachDB (multi-region) | GIN indexes on JSONB, immutability rules, proven compliance |
| **E-commerce** | MySQL | PostgreSQL | Clustered index reads, simple replication, battle-tested |
| **Real-time analytics** | TimescaleDB / SQL Server | ClickHouse (if pure analytics) | Continuous aggregates / columnstore indexes |
| **Multi-tenant SaaS** | PostgreSQL | CockroachDB | Row-Level Security, Citus for sharding |
| **Global distribution** | CockroachDB | Spanner (GCP only) | Native geo-distribution, no manual sharding |
| **Simple CRUD app** | MySQL | PostgreSQL | Easy to operate, huge ecosystem, fast reads |
| **Complex domain model** | PostgreSQL | SQL Server | Advanced types, constraints, extensions |

---

## Quick Reference: When Read-Heavy vs Write-Heavy

```
READ-HEAVY ARCHITECTURE:
┌──────────┐    writes    ┌──────────┐
│   App    │─────────────▶│ Primary  │
│  Server  │              └──────────┘
│          │    reads      ┌──────────┐
│          │──────────────▶│ Replica  │ (scale by adding more)
└──────────┘              └──────────┘
Best: MySQL, PostgreSQL + replicas
Cache layer: Redis for hot data

WRITE-HEAVY ARCHITECTURE:
┌──────────┐   writes     ┌──────────────────────┐
│   App    │─────────────▶│ Partitioned/Distributed│
│  Server  │              │ (time or hash based)   │
└──────────┘              └──────────────────────┘
Best: TimescaleDB, CockroachDB, PostgreSQL (partitioned)
Pattern: Append-only, batch inserts, async processing
```

---

## Final Verdict

### Start with PostgreSQL if:

- You don't know your exact workload yet
- You need flexibility (JSON, geo, full-text, arrays — it does everything)
- You want the richest ecosystem of extensions
- Your team values correctness over raw speed

### Pick MySQL if:

- Read performance is your top priority
- You're building e-commerce or content platforms
- You want the simplest operational story
- Your team already knows it (migration cost is real)

### Pick TimescaleDB if:

- Your data is time-ordered (events, metrics, IoT, logs)
- Write volume is your biggest challenge
- You need both real-time queries AND historical analysis
- You want compression and retention without manual work

### Pick CockroachDB if:

- You need multi-region with strong consistency
- You can't afford downtime (survives node/region failures)
- You want horizontal scaling without manual sharding
- You accept the latency tradeoff of consensus writes

### Pick SQL Server if:

- You're in the Microsoft ecosystem
- You need mixed OLTP + OLAP (columnstore + row store)
- Enterprise support and tooling matter
- Budget isn't a primary constraint

---

## TL;DR

> **Don't know what you need?** Start with **PostgreSQL**. It handles 90% of use cases well.
>
> **Tracking vehicles/IoT?** Use **TimescaleDB** — it's PostgreSQL with superpowers for time-series.
>
> **Pure e-commerce with heavy reads?** **MySQL** with read replicas is the proven path.
>
> **Going global?** **CockroachDB** gives you distributed SQL without the distributed headache.

The best database is boring. Pick the one your team can operate confidently at 3am when the pager goes off.

---

*If you found this useful, follow for more system design breakdowns.*

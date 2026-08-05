# Change Data Capture with AWS DMS: Cross-Region Replication POC

At Deutsche Telekom Digital Labs, we ran a POC to solve a common problem in distributed systems: **how do you keep data consistent across multiple AWS regions without coupling your services?**

We had 3 microservices spread across EU (Frankfurt) and APAC (Mumbai) regions. Each needed access to shared reference data (user profiles, subscription plans, device registry), but cross-region database calls added 150-200ms latency to every request.

The solution: **Change Data Capture (CDC) using AWS DMS** to replicate data across regions in near real-time.

This post walks through the full POC — architecture, setup, gotchas, and results.

---

## The Problem

```
Service A (Frankfurt)                     Service B (Mumbai)
        │                                         │
        │  SELECT * FROM users WHERE id = ?       │
        │                                         │
        ▼                                         ▼
┌──────────────────┐                    ┌──────────────────┐
│  RDS PostgreSQL  │                    │  Need this data  │
│  (eu-central-1)  │◄───── 150ms+ ─────│  but DB is in EU │
└──────────────────┘     per query      └──────────────────┘
```

**Options we considered:**

| Approach | Problem |
|----------|---------|
| Cross-region DB calls | 150-200ms latency per query. Unacceptable for p99. |
| Read replicas (RDS) | Works for same-engine only. Tightly coupled. No transformation. |
| Application-level sync | Every service must publish changes. Easy to miss. Fragile. |
| **CDC with DMS** | Captures ALL changes at DB level. Decoupled. Near real-time. |

CDC won because it's transparent to the application. Services write to their local DB normally. DMS captures the changes from the write-ahead log and replicates them wherever you need.

---

## What is Change Data Capture?

CDC reads the database's transaction log (WAL in PostgreSQL, binlog in MySQL) and streams every INSERT, UPDATE, DELETE as an event — without impacting the source database performance.

```
┌─────────────┐     WAL/Binlog      ┌─────────────┐     Apply changes    ┌─────────────┐
│   Source DB  │───────────────────▶│   AWS DMS    │──────────────────────▶│  Target DB   │
│  (writes)    │   (read-only tap)  │  (replication│                      │  (replica)   │
│              │                    │   instance)  │                      │              │
└─────────────┘                    └─────────────┘                      └─────────────┘
```

**Key property:** The source application doesn't know or care that CDC is happening. Zero code changes.

---

## Architecture: The POC Setup

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          eu-central-1 (Frankfurt)                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┐         ┌──────────────────────┐                 │
│  │  Source RDS       │         │  DMS Replication     │                 │
│  │  PostgreSQL 14    │────────▶│  Instance (r5.large) │                 │
│  │                   │   CDC   │                      │                 │
│  │  Tables:          │         │  - Source Endpoint   │                 │
│  │  - users          │         │  - Task: full-load   │                 │
│  │  - subscriptions  │         │    + CDC             │                 │
│  │  - devices        │         │                      │                 │
│  └──────────────────┘         └──────────┬───────────┘                 │
│                                           │                             │
└───────────────────────────────────────────┼─────────────────────────────┘
                                            │
                                            │ Replicates over AWS backbone
                                            │ (encrypted, private)
                                            │
┌───────────────────────────────────────────┼─────────────────────────────┐
│                          ap-south-1 (Mumbai)                            │
├───────────────────────────────────────────┼─────────────────────────────┤
│                                           │                             │
│                                           ▼                             │
│                               ┌──────────────────────┐                 │
│                               │  DMS Target Endpoint  │                 │
│                               └──────────┬───────────┘                 │
│                                          │                              │
│                                          ▼                              │
│  ┌──────────────────┐         ┌──────────────────┐                     │
│  │  Service B        │────────▶│  Target RDS       │                     │
│  │  Service C        │  reads  │  PostgreSQL 14    │                     │
│  │  (local reads     │ (< 5ms) │                   │                     │
│  │   now!)           │         │  Tables:           │                     │
│  └──────────────────┘         │  - users (replica) │                     │
│                                │  - subscriptions   │                     │
│                                │  - devices         │                     │
│                                └──────────────────┘                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step Implementation

### Step 1: Prepare the Source Database

CDC requires logical replication to be enabled on PostgreSQL.

```sql
-- On source RDS (eu-central-1)
-- Set parameter group: rds.logical_replication = 1
-- Requires reboot

-- Verify it's enabled
SHOW wal_level;  -- Should return 'logical'

-- Create a replication user for DMS
CREATE USER dms_user WITH PASSWORD 'secure-password-here';
GRANT rds_replication TO dms_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dms_user;

-- Ensure tables have primary keys (DMS needs them for CDC)
-- Check for tables without PK:
SELECT table_name
FROM information_schema.tables t
WHERE table_schema = 'public'
  AND NOT EXISTS (
    SELECT 1 FROM information_schema.table_constraints tc
    WHERE tc.table_name = t.table_name
      AND tc.constraint_type = 'PRIMARY KEY'
  );
```

### Step 2: Create DMS Resources (Terraform)

```hcl
# DMS Replication Instance
resource "aws_dms_replication_instance" "cross_region_replicator" {
  replication_instance_id     = "eu-to-apac-replicator"
  replication_instance_class  = "dms.r5.large"
  allocated_storage           = 100
  vpc_security_group_ids      = [aws_security_group.dms_sg.id]
  replication_subnet_group_id = aws_dms_replication_subnet_group.dms_subnet.id
  multi_az                    = true
  publicly_accessible         = false

  tags = {
    Name        = "eu-to-apac-cdc"
    Environment = "poc"
  }
}

# Source Endpoint (Frankfurt PostgreSQL)
resource "aws_dms_endpoint" "source_frankfurt" {
  endpoint_id   = "source-postgres-frankfurt"
  endpoint_type = "source"
  engine_name   = "postgres"

  server_name   = aws_db_instance.source_db.address
  port          = 5432
  database_name = "telecom_platform"
  username      = "dms_user"
  password      = var.dms_source_password
  ssl_mode      = "require"

  extra_connection_attributes = "PluginName=pglogical"
}

# Target Endpoint (Mumbai PostgreSQL)
resource "aws_dms_endpoint" "target_mumbai" {
  endpoint_id   = "target-postgres-mumbai"
  endpoint_type = "target"
  engine_name   = "postgres"

  server_name   = aws_db_instance.target_db.address
  port          = 5432
  database_name = "telecom_platform"
  username      = "dms_user"
  password      = var.dms_target_password
  ssl_mode      = "require"
}

# Replication Task
resource "aws_dms_replication_task" "cdc_task" {
  replication_task_id      = "eu-to-apac-cdc-task"
  replication_instance_arn = aws_dms_replication_instance.cross_region_replicator.replication_instance_arn
  source_endpoint_arn      = aws_dms_endpoint.source_frankfurt.endpoint_arn
  target_endpoint_arn      = aws_dms_endpoint.target_mumbai.endpoint_arn
  migration_type           = "full-load-and-cdc"

  table_mappings = jsonencode({
    rules = [
      {
        rule-type = "selection"
        rule-id   = "1"
        rule-name = "select-tables"
        object-locator = {
          schema-name = "public"
          table-name  = "%"  # All tables
        }
        rule-action = "include"
      },
      {
        rule-type = "selection"
        rule-id   = "2"
        rule-name = "exclude-logs"
        object-locator = {
          schema-name = "public"
          table-name  = "audit_logs"  # Skip large log tables
        }
        rule-action = "exclude"
      }
    ]
  })

  replication_task_settings = jsonencode({
    TargetMetadata = {
      TargetSchema         = "public"
      SupportLobs          = true
      LimitedSizeLobMode   = true
      LobMaxSize           = 32
    }
    FullLoadSettings = {
      TargetTablePrepMode = "TRUNCATE_BEFORE_LOAD"
      MaxFullLoadSubTasks = 8
    }
    Logging = {
      EnableLogging = true
      LogComponents = [
        { Id = "SOURCE_UNLOAD", Severity = "LOGGER_SEVERITY_DEFAULT" },
        { Id = "TARGET_LOAD", Severity = "LOGGER_SEVERITY_DEFAULT" },
        { Id = "SOURCE_CAPTURE", Severity = "LOGGER_SEVERITY_DEFAULT" },
        { Id = "TARGET_APPLY", Severity = "LOGGER_SEVERITY_DEFAULT" }
      ]
    }
    ChangeProcessingTuning = {
      BatchApplyEnabled         = true
      BatchApplyPreserveTransaction = true
      MinTransactionSize        = 1000
      CommitTimeout             = 1
    }
  })

  tags = {
    Name = "cross-region-cdc"
  }
}
```

### Step 3: Create Target Database Schema

DMS can create tables automatically, but for production you want control:

```sql
-- On target RDS (ap-south-1)
-- Mirror the schema (without sequences — DMS handles IDs)

CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    subscription_tier VARCHAR(50),
    region VARCHAR(50),
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    plan_name VARCHAR(100),
    status VARCHAR(50),
    started_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ
);

CREATE TABLE devices (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    device_type VARCHAR(100),
    imei VARCHAR(20),
    status VARCHAR(50),
    last_seen_at TIMESTAMPTZ
);

-- Indexes for read queries (services in Mumbai read from this)
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_region ON users(region);
CREATE INDEX idx_subscriptions_user ON subscriptions(user_id, status);
CREATE INDEX idx_devices_user ON devices(user_id);
CREATE INDEX idx_devices_imei ON devices(imei);
```

### Step 4: Start Replication and Monitor

```bash
# Start the replication task
aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:eu-central-1:123456789:task:XXXXX \
  --start-replication-task-type start-replication

# Monitor progress
aws dms describe-replication-tasks \
  --filters Name=replication-task-arn,Values=arn:aws:dms:eu-central-1:123456789:task:XXXXX \
  --query 'ReplicationTasks[0].{Status:Status,Progress:ReplicationTaskStats}'
```

### Step 5: Monitoring and Alerting

```hcl
# CloudWatch alarms for CDC lag
resource "aws_cloudwatch_metric_alarm" "cdc_latency" {
  alarm_name          = "dms-cdc-latency-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 3
  metric_name         = "CDCLatencyTarget"
  namespace           = "AWS/DMS"
  period              = 60
  statistic           = "Average"
  threshold           = 30  # Alert if lag > 30 seconds

  dimensions = {
    ReplicationInstanceIdentifier = "eu-to-apac-replicator"
    ReplicationTaskIdentifier     = "eu-to-apac-cdc-task"
  }

  alarm_actions = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "cdc_errors" {
  alarm_name          = "dms-cdc-errors"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "CDCChangesMemoryTarget"
  namespace           = "AWS/DMS"
  period              = 300
  statistic           = "Maximum"
  threshold           = 1073741824  # 1GB memory pressure

  dimensions = {
    ReplicationInstanceIdentifier = "eu-to-apac-replicator"
  }

  alarm_actions = [aws_sns_topic.alerts.arn]
}
```

---

## Validation: Proving It Works

We wrote a simple validation script that ran during the POC:

```python
# validation/verify_replication.py
import psycopg2
import time
import uuid

SOURCE_DSN = "host=source-frankfurt.rds.amazonaws.com dbname=telecom_platform user=app password=xxx"
TARGET_DSN = "host=target-mumbai.rds.amazonaws.com dbname=telecom_platform user=app password=xxx"

def test_replication_latency():
    """Insert a record in source, measure time until it appears in target."""

    source_conn = psycopg2.connect(SOURCE_DSN)
    target_conn = psycopg2.connect(TARGET_DSN)

    test_id = str(uuid.uuid4())
    test_email = f"cdc-test-{test_id[:8]}@test.com"

    # Insert in source (Frankfurt)
    with source_conn.cursor() as cur:
        cur.execute(
            "INSERT INTO users (id, email, name, region, created_at, updated_at) "
            "VALUES (%s, %s, %s, %s, NOW(), NOW())",
            (test_id, test_email, "CDC Test User", "eu-central-1")
        )
        source_conn.commit()
        insert_time = time.time()

    print(f"Inserted in source: {test_id}")

    # Poll target (Mumbai) until it appears
    max_wait = 60  # seconds
    poll_interval = 0.5

    while time.time() - insert_time < max_wait:
        with target_conn.cursor() as cur:
            cur.execute("SELECT id FROM users WHERE id = %s", (test_id,))
            result = cur.fetchone()

            if result:
                latency = time.time() - insert_time
                print(f"Replicated in {latency:.2f} seconds")

                # Cleanup
                with source_conn.cursor() as cleanup:
                    cleanup.execute("DELETE FROM users WHERE id = %s", (test_id,))
                    source_conn.commit()

                return latency

        time.sleep(poll_interval)

    print(f"FAILED: Record not replicated within {max_wait}s")
    return None


def test_update_propagation():
    """Update a record in source, verify change appears in target."""

    source_conn = psycopg2.connect(SOURCE_DSN)
    target_conn = psycopg2.connect(TARGET_DSN)

    # Pick an existing user
    with source_conn.cursor() as cur:
        cur.execute("SELECT id FROM users LIMIT 1")
        user_id = cur.fetchone()[0]

    # Update in source
    new_name = f"Updated-{int(time.time())}"
    with source_conn.cursor() as cur:
        cur.execute("UPDATE users SET name = %s, updated_at = NOW() WHERE id = %s",
                    (new_name, user_id))
        source_conn.commit()
        update_time = time.time()

    # Poll target
    while time.time() - update_time < 30:
        with target_conn.cursor() as cur:
            cur.execute("SELECT name FROM users WHERE id = %s", (user_id,))
            result = cur.fetchone()
            if result and result[0] == new_name:
                latency = time.time() - update_time
                print(f"Update replicated in {latency:.2f} seconds")
                return latency

        time.sleep(0.5)

    print("FAILED: Update not replicated")
    return None


if __name__ == "__main__":
    print("=" * 50)
    print("CDC Replication Validation")
    print("=" * 50)

    # Run 10 iterations
    latencies = []
    for i in range(10):
        print(f"\nTest {i+1}/10:")
        latency = test_replication_latency()
        if latency:
            latencies.append(latency)
        time.sleep(2)

    print(f"\n{'=' * 50}")
    print(f"Results:")
    print(f"  Avg latency: {sum(latencies)/len(latencies):.2f}s")
    print(f"  P50 latency: {sorted(latencies)[len(latencies)//2]:.2f}s")
    print(f"  P99 latency: {sorted(latencies)[-1]:.2f}s")
    print(f"  Success rate: {len(latencies)}/10")
```

---

## POC Results

| Metric | Before (cross-region query) | After (CDC + local read) |
|--------|---------------------------|--------------------------|
| Read latency (p50) | 160ms | 3ms |
| Read latency (p99) | 280ms | 12ms |
| CDC replication lag | N/A | 2-5 seconds (avg) |
| Data freshness | Real-time | Near real-time (< 10s) |
| Source DB CPU impact | N/A | < 3% increase |
| Cross-region bandwidth | Per-request | Continuous but efficient |

**The headline: 60% reduction in cross-region read latency** (actually more like 98% for individual queries — from 160ms to 3ms).

---

## Gotchas We Hit

### 1. Tables Without Primary Keys

DMS can't do CDC on tables without a primary key. It can't identify which row to update/delete.

**Fix:** Added primary keys to the 2 tables that were missing them. Broke nothing.

### 2. Large Object (LOB) Columns

Columns with large JSON blobs slowed replication significantly. DMS handles LOBs differently — it reads them in a separate pass.

**Fix:** Set `LimitedSizeLobMode = true` with `LobMaxSize = 32` (KB). Anything larger gets truncated. Our JSON columns were all < 32KB so this was fine.

### 3. Schema Changes Don't Auto-Replicate

If you `ALTER TABLE ADD COLUMN` on source, DMS doesn't automatically apply it to target.

**Fix:** We built a deployment process: apply schema change to target FIRST, then source, then DMS catches up. For the POC, we just handled it manually.

### 4. Sequence/Auto-increment Gaps

DMS replicates the actual values, not the sequences. Target sequences get out of sync.

**Fix:** Use UUIDs as primary keys (we already did). If using sequences, periodically sync them:

```sql
-- Sync target sequence after full load
SELECT setval('users_id_seq', (SELECT MAX(id) FROM users) + 1);
```

### 5. DELETE Propagation and Foreign Keys

If target has FK constraints and the parent record DELETE arrives before child DELETEs, it fails.

**Fix:** Disable FK constraints on target (it's a read replica anyway) or use `BatchApplyPreserveTransaction = true`.

---

## When to Use CDC vs Alternatives

| Approach | Best When | Latency | Complexity |
|----------|-----------|---------|-----------|
| **AWS DMS (CDC)** | Cross-region replication, DB migration, heterogeneous DBs | 2-10s | Medium |
| **RDS Read Replicas** | Same engine, same region or cross-region | 1-5s | Low |
| **Kafka Connect + Debezium** | Need event stream for multiple consumers | 1-5s | High |
| **Application-level events** | Already have event bus, need transformations | Varies | Medium |
| **Aurora Global Database** | AWS Aurora only, need < 1s replication | < 1s | Low |

### Choose DMS CDC when:

- You need cross-region replication without changing application code
- Source and target can be different engines (PostgreSQL → MySQL, etc.)
- You want AWS-managed service (no Kafka/Debezium to operate)
- Replication lag of 2-10 seconds is acceptable

### Don't use DMS CDC when:

- You need sub-second replication (use Aurora Global or active-active)
- You need to transform data significantly (use Kafka + custom consumers)
- You have 50+ tables with complex FK relationships (gets messy)
- Schema changes frequently (DMS doesn't handle DDL well)

---

## Production Recommendations (Beyond POC)

If you're taking this to production:

1. **Multi-AZ replication instance** — DMS instance failure = replication stops. Multi-AZ gives you failover.
2. **Separate replication tasks per table group** — One failing table shouldn't block others.
3. **CloudWatch dashboards** — Monitor `CDCLatencySource`, `CDCLatencyTarget`, `CDCThroughputRows`.
4. **Automated validation** — Run the verification script continuously as a canary.
5. **Runbook for re-sync** — When things go wrong (and they will), have a documented process to restart full-load + CDC.

---

## TL;DR

> AWS DMS with CDC reads the database transaction log and replicates changes to another region in near real-time. No application code changes needed.
>
> We reduced cross-region read latency from 160ms to 3ms by replicating data from Frankfurt to Mumbai. Services read locally instead of crossing continents.
>
> The tradeoff: 2-5 seconds of staleness. For our use case (user profiles, subscription data), that was perfectly acceptable.

---

*Follow for more practical infrastructure deep dives.*

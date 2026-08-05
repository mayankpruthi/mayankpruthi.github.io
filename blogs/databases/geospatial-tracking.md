# MongoDB Geo vs Redis Geo: Which One Should You Use for Location-Based Features?

If you're building anything location-aware — ride-sharing, food delivery, nearby friends, store locators — you'll eventually face this question:

**Should I use MongoDB's geospatial queries or Redis's GEO commands?**

Both can answer "find users within 2km of me," but they work very differently under the hood. In this article, I'll break down both with real examples, compare them at scale, and give you a clear verdict on which to pick (and when).

---

## How GeoJSON Works (Quick Primer)

Both MongoDB and Redis work with geographic coordinates, but they handle the format differently.

**GeoJSON** is a standard format for encoding geographic data. It looks like this:

```json
{
  "type": "Point",
  "coordinates": [77.2090, 28.6139]
}
```

> **Important:** GeoJSON uses `[longitude, latitude]` order — the opposite of what Google Maps shows you. This trips up everyone at least once.

---

## MongoDB Geospatial: The Full-Featured Option

MongoDB natively supports GeoJSON objects and provides a `2dsphere` index for geospatial queries on a sphere (Earth).

### Setting Up

```javascript
// Create a collection with a GeoJSON location field
db.users.insertMany([
  {
    name: "Alice",
    location: {
      type: "Point",
      coordinates: [77.2090, 28.6139] // Delhi
    },
    updatedAt: new Date()
  },
  {
    name: "Bob",
    location: {
      type: "Point",
      coordinates: [77.2110, 28.6150] // ~200m from Alice
    },
    updatedAt: new Date()
  },
  {
    name: "Charlie",
    location: {
      type: "Point",
      coordinates: [77.3500, 28.6500] // ~15km away
    },
    updatedAt: new Date()
  }
]);

// Create the geospatial index
db.users.createIndex({ location: "2dsphere" });
```

### Searching Users Within 2km Radius

```javascript
db.users.find({
  location: {
    $nearSphere: {
      $geometry: {
        type: "Point",
        coordinates: [77.2090, 28.6139] // My current location
      },
      $maxDistance: 2000 // 2km in meters
    }
  }
});
```

This returns Alice and Bob (both within 2km) but **not** Charlie (15km away). Results come **sorted by distance** automatically.

### Want Distance in the Result?

```javascript
db.users.aggregate([
  {
    $geoNear: {
      near: { type: "Point", coordinates: [77.2090, 28.6139] },
      distanceField: "distance", // adds distance in meters
      maxDistance: 2000,
      spherical: true
    }
  }
]);

// Result:
// { name: "Alice", distance: 0, ... }
// { name: "Bob", distance: 198.5, ... }
```

### What MongoDB Supports

- **Point, LineString, Polygon** — full GeoJSON spec
- **$near, $geoWithin, $geoIntersects** — rich query operators
- **Compound indexes** — combine geo with other fields (e.g., `{ location: "2dsphere", category: 1 }`)
- **Aggregation pipeline** — geo queries within complex pipelines

---

## Redis GEO: The Speed-First Option

Redis stores geospatial data using a **Sorted Set** internally. It uses the [Geohash](https://en.wikipedia.org/wiki/Geohash) algorithm to convert lat/lng into a single score, making lookups blazing fast.

### Setting Up

```bash
# Add users with their coordinates
# GEOADD key longitude latitude member
GEOADD users:locations 77.2090 28.6139 "alice"
GEOADD users:locations 77.2110 28.6150 "bob"
GEOADD users:locations 77.3500 28.6500 "charlie"
```

In a Node.js app with `ioredis`:

```javascript
const Redis = require("ioredis");
const redis = new Redis();

// Add locations
await redis.geoadd("users:locations", 77.2090, 28.6139, "alice");
await redis.geoadd("users:locations", 77.2110, 28.6150, "bob");
await redis.geoadd("users:locations", 77.3500, 28.6500, "charlie");
```

### Searching Users Within 2km Radius

```bash
# GEOSEARCH key FROMLONLAT lon lat BYRADIUS distance unit ASC|DESC
GEOSEARCH users:locations FROMLONLAT 77.2090 28.6139 BYRADIUS 2 km ASC WITHCOORD WITHDIST
```

In Node.js:

```javascript
const nearbyUsers = await redis.call(
  "GEOSEARCH", "users:locations",
  "FROMLONLAT", 77.2090, 28.6139,
  "BYRADIUS", 2, "km",
  "ASC",
  "WITHCOORD",
  "WITHDIST"
);

// Result:
// [
//   ["alice", "0.0000", ["77.20900", "28.61390"]],
//   ["bob", "0.1985", ["77.21100", "28.61500"]]
// ]
```

### What Redis GEO Supports

- **Points only** — no polygons, no lines
- **Radius search & bounding box search** (`BYRADIUS`, `BYBOX`)
- **Distance calculation** between two members (`GEODIST`)
- **Geohash retrieval** (`GEOHASH`)
- **No native GeoJSON** — you pass raw `longitude latitude` values

### Redis GEO Limitations

- No support for complex shapes (polygons, multi-points)
- No compound queries (can't filter by "within 2km AND category=restaurant")
- Data is purely in-memory — bounded by RAM
- A member can only have ONE position per key (updating = overwriting)

---

## Head-to-Head Comparison

| Feature | MongoDB Geo | Redis Geo |
|---------|-------------|-----------|
| **Data Format** | Native GeoJSON | Raw lon/lat (no GeoJSON) |
| **Index Type** | 2dsphere (B-tree variant) | Sorted Set (Geohash) |
| **Supported Shapes** | Point, Line, Polygon | Point only |
| **Query Types** | near, within, intersects | radius, box |
| **Compound Queries** | Yes (combine with any field) | No (geo only) |
| **Sorting by Distance** | Built-in | Built-in |
| **Latency (p99)** | 5-20ms | < 1ms |
| **Persistence** | Disk (durable) | Memory (volatile by default) |
| **Scalability** | Sharding with geo-aware chunks | Cluster mode (slot-based) |
| **Write Throughput** | ~10K-50K ops/sec | ~100K-500K ops/sec |
| **Best For** | Complex geo queries + business logic | Real-time location tracking |

---

## At Scale: Which One Handles Millions of Users?

### MongoDB at Scale

- **Sharding:** You can shard on a hashed `_id` or zone-based shard keys. Geo queries work across shards but `$nearSphere` requires a scatter-gather approach (query hits all shards).
- **Workaround:** Use `$geoWithin` instead of `$near` for sharded collections — it's more shard-friendly.
- **Reality:** At 10M+ documents with a `2dsphere` index, expect 10-50ms query times. Perfectly fine for most apps.

### Redis at Scale

- **Cluster Mode:** Redis Cluster distributes keys across slots. All members of a GEO key live on one node (a single sorted set = single slot).
- **Problem:** If you have 50M users in one GEO key, that's one node holding all the data.
- **Workaround:** Partition by region — `users:locations:delhi`, `users:locations:mumbai` — so different keys land on different nodes.
- **Reality:** Sub-millisecond reads even at millions of members per key, but you need a sharding strategy at 10M+ members.

### The Hybrid Approach (What Most Companies Actually Do)

```
[User moves] → Update Redis GEO (real-time position)
                    ↓ (async, every 30s)
              Sync to MongoDB (persistent storage + complex queries)
```

- **Redis** handles the hot path: "Who's near me right now?"
- **MongoDB** handles everything else: trip history, geo-fencing, polygon-based zones, analytics.

---

## Alternatives Worth Considering

### 1. PostgreSQL + PostGIS

The most powerful open-source geospatial database. Period.

```sql
-- Create table with geometry column
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT,
  location GEOGRAPHY(Point, 4326)
);

-- Insert users
INSERT INTO users (name, location) VALUES
  ('Alice', ST_MakePoint(77.2090, 28.6139)::geography),
  ('Bob', ST_MakePoint(77.2110, 28.6150)::geography);

-- Create spatial index
CREATE INDEX idx_users_location ON users USING GIST(location);

-- Find users within 2km
SELECT name,
       ST_Distance(location, ST_MakePoint(77.2090, 28.6139)::geography) AS distance_meters
FROM users
WHERE ST_DWithin(location, ST_MakePoint(77.2090, 28.6139)::geography, 2000)
ORDER BY distance_meters;
```

**Why consider it:**

- Full SQL power combined with geospatial
- Supports every geometry type imaginable
- Handles complex spatial operations (intersections, unions, buffers)
- Battle-tested at Uber (H3 + PostGIS), Airbnb, and many others
- Scales well with read replicas and partitioning

**Best for:** If your app is already on PostgreSQL or you need advanced spatial analytics.

---

### 2. Elasticsearch

```json
// Index mapping
PUT /users
{
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "location": { "type": "geo_point" }
    }
  }
}

// Search within 2km
GET /users/_search
{
  "query": {
    "geo_distance": {
      "distance": "2km",
      "location": { "lat": 28.6139, "lon": 77.2090 }
    }
  },
  "sort": [
    {
      "_geo_distance": {
        "location": { "lat": 28.6139, "lon": 77.2090 },
        "order": "asc"
      }
    }
  ]
}
```

**Why consider it:**

- Combines full-text search with geospatial (e.g., "pizza restaurants within 2km")
- Great for search-heavy use cases
- Horizontally scalable with sharding built-in
- Supports geo_shape for polygons

**Best for:** Marketplace/discovery apps where you combine location + text/filter search.

---

### 3. Tile38

A niche but purpose-built geospatial database.

```bash
# Set a point
SET fleet truck1 POINT 28.6139 77.2090

# Search within 2km radius
NEARBY fleet POINT 28.6139 77.2090 2000

# Geofencing (real-time!)
SETHOOK warehouse http://localhost:8080/webhook WITHIN fleet BOUNDS 28.60 77.20 28.62 77.22
```

**Why consider it:**

- Real-time geofencing with webhooks
- Built specifically for fleet tracking
- In-memory with disk persistence
- Supports complex geofences natively

**Best for:** Fleet management, real-time geofencing, IoT tracking.

---

## Summary Table: All Options

| Database | Latency | Scale | Geo Complexity | Persistence | Best Use Case |
|----------|---------|-------|----------------|-------------|---------------|
| **Redis Geo** | < 1ms | High (with sharding) | Low (points only) | Volatile | Real-time proximity |
| **MongoDB** | 5-20ms | High (sharding) | Medium | Durable | General geo + business logic |
| **PostGIS** | 5-30ms | High (replicas) | Very High | Durable | Advanced spatial analytics |
| **Elasticsearch** | 10-50ms | Very High | Medium | Durable | Search + location combo |
| **Tile38** | 1-5ms | Medium | High | Durable | Real-time geofencing |

---

## Final Verdict

Here's my decision framework:

### Use Redis Geo if:

- You need **sub-millisecond** proximity lookups
- Your data is points (not polygons)
- You're tracking **live/moving** entities (drivers, delivery agents)
- You can tolerate eventual consistency with a persistent store

### Use MongoDB Geo if:

- You need geospatial **combined** with business logic queries
- You need to store and query **polygons** (delivery zones, service areas)
- You want **one database** for both geo and application data
- You need durable, consistent storage

### Use PostGIS if:

- You need the **most powerful** spatial operations
- Your team already uses PostgreSQL
- You're doing spatial analytics or complex geometry operations
- You want SQL joins with spatial data

### Use the Hybrid (Redis + MongoDB/PostGIS) if:

- You're building at **serious scale** (millions of active users)
- You need both real-time proximity AND complex geo queries
- This is what Uber, Ola, Swiggy-style apps typically do

---

## TL;DR for the Impatient

> For most startups building a location feature: **start with MongoDB**. It's simple, durable, and handles both geo and business data.
>
> When you hit scale and need real-time tracking: **add Redis Geo** as a caching layer for live positions.
>
> If you're already on PostgreSQL: **use PostGIS** — it's arguably the best geospatial engine available.

The "best" database is the one that fits your current scale and team expertise. You can always add a layer later.

---

*If you found this helpful, follow for more system design deep dives.*

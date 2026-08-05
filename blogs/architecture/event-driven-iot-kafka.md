# Event-Driven Architecture for IoT: How We Built a Real-Time Vehicle Tracking Platform with Kafka

At Carot (Minda iConnect), we built a connected vehicle platform that ingested telemetry from thousands of vehicles in real-time — GPS, speed, fuel level, engine diagnostics — and processed 100K+ events per day with sub-second latency.

This post breaks down the architecture, why we chose event-driven over request-response, and how Kafka Streams powered everything from trip detection to real-time driving scores.

---

## The Problem

A connected car generates a lot of data:

- GPS coordinates every 3-5 seconds
- Engine parameters (RPM, temperature, fuel) every 10 seconds
- Event triggers (hard brake, rapid acceleration, ignition on/off)
- OBD-II diagnostic codes on fault detection

Multiply that by thousands of vehicles, and you get:

- **~100K+ events/day** at launch
- Bursty traffic (morning/evening commute peaks)
- Events must be processed in **< 1 second** (for real-time alerts)
- Data must be durable (trip history, compliance, insurance scoring)

A traditional REST API polling approach would never work here. You can't have thousands of vehicles hitting an HTTP endpoint every 3 seconds and expect low latency, ordering guarantees, and fault tolerance.

---

## Why Event-Driven Architecture?

| Requirement | REST/Polling | Event-Driven (Kafka) |
|-------------|-------------|---------------------|
| Handle 100K+ events/day | Struggles under load | Built for this |
| Sub-second processing | No guarantees | Stream processing in real-time |
| Event ordering per vehicle | No guarantee | Partition by vehicle_id |
| Fault tolerance | Lost if server crashes | Persisted in Kafka |
| Decouple producers/consumers | Tightly coupled | Fully decoupled |
| Replay historical events | Not possible | Kafka retains events |

Event-driven was the obvious choice. Kafka was the backbone.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         VEHICLE LAYER                                │
├─────────────────────────────────────────────────────────────────────┤
│  [Vehicle 1]   [Vehicle 2]   [Vehicle 3]  ...  [Vehicle N]         │
│      │              │              │                  │              │
│      └──────────────┴──────────────┴──────────────────┘              │
│                          │                                           │
│                    OBD-II Dongle                                      │
│                    (BLE → Mobile App → MQTT/HTTP)                     │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      INGESTION LAYER                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────┐         ┌─────────────────────────────┐       │
│  │  MQTT Broker     │────────▶│  Ingestion Service (Java)    │       │
│  │  (EMQX/Mosquitto)│         │  - Validates payload          │       │
│  └─────────────────┘         │  - Enriches with metadata      │       │
│                               │  - Produces to Kafka           │       │
│                               └───────────────┬───────────────┘       │
│                                               │                       │
└───────────────────────────────────────────────┼───────────────────────┘
                                                │
                                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       KAFKA CLUSTER                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Topic: vehicle-events-raw        (partitioned by vehicle_id)        │
│  Topic: vehicle-trips             (trip start/end events)            │
│  Topic: vehicle-alerts            (speeding, geofence breach, etc.)  │
│  Topic: driving-scores            (computed scores per trip)         │
│  Topic: notifications             (outbound alerts)                  │
│                                                                      │
└────┬──────────────┬────────────────┬──────────────┬─────────────────┘
     │              │                │              │
     ▼              ▼                ▼              ▼
┌─────────┐  ┌───────────┐  ┌────────────┐  ┌───────────────┐
│ Trip     │  │ Driving    │  │ Alert      │  │ Notification  │
│ Detector │  │ Score      │  │ Engine     │  │ Engine        │
│ (Kafka   │  │ Calculator │  │ (Kafka     │  │ (Email/SMS/   │
│ Streams) │  │ (Kafka     │  │ Streams)   │  │  Push/WA)     │
│          │  │ Streams)   │  │            │  │               │
└────┬─────┘  └─────┬─────┘  └─────┬──────┘  └───────┬───────┘
     │              │               │                  │
     ▼              ▼               ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       DATA LAYER                                     │
├─────────────────────────────────────────────────────────────────────┤
│  PostgreSQL (trips, user data)                                       │
│  MongoDB (raw telemetry, flexible schema)                            │
│  Redis (last known position, real-time state)                        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Deep Dive: Key Components

### 1. Ingestion Service

Vehicles connect via OBD-II dongles that send data through the mobile app to an MQTT broker. The ingestion service subscribes to MQTT topics and produces to Kafka.

```java
@Service
public class VehicleEventIngestionService {

    private final KafkaTemplate<String, VehicleEvent> kafkaTemplate;
    private static final String TOPIC = "vehicle-events-raw";

    @MqttListener(topic = "vehicles/+/telemetry")
    public void onTelemetryReceived(String vehicleId, byte[] payload) {

        // 1. Deserialize and validate
        VehicleEvent event = deserialize(payload);
        if (!isValid(event)) {
            log.warn("Invalid event from vehicle: {}", vehicleId);
            return;
        }

        // 2. Enrich with server timestamp and metadata
        event.setServerTimestamp(Instant.now());
        event.setVehicleId(vehicleId);

        // 3. Produce to Kafka (partitioned by vehicleId for ordering)
        kafkaTemplate.send(TOPIC, vehicleId, event);
    }

    private boolean isValid(VehicleEvent event) {
        return event.getLatitude() != 0.0
            && event.getLongitude() != 0.0
            && event.getTimestamp() != null
            && Math.abs(Duration.between(event.getTimestamp(), Instant.now()).toHours()) < 24;
    }
}
```

**Key decision: Partition by `vehicleId`**

This ensures all events from a single vehicle land on the same Kafka partition, guaranteeing ordering. Trip detection relies on seeing events in chronological order.

### 2. Trip Detection (Kafka Streams)

The trip detector watches for ignition ON/OFF patterns and gaps in telemetry to determine trip boundaries.

```java
@Component
public class TripDetectorTopology {

    private static final Duration TRIP_GAP_THRESHOLD = Duration.ofMinutes(5);

    @Bean
    public KStream<String, VehicleEvent> tripDetectionStream(StreamsBuilder builder) {

        KStream<String, VehicleEvent> events = builder.stream("vehicle-events-raw");

        // Group by vehicle, window by session gaps
        KStream<String, TripEvent> trips = events
            .groupByKey()
            .windowedBy(SessionWindows.ofInactivityGapWithNoGrace(TRIP_GAP_THRESHOLD))
            .aggregate(
                TripAggregator::new,
                (vehicleId, event, aggregator) -> aggregator.addEvent(event),
                (vehicleId, left, right) -> left.merge(right),
                Materialized.with(Serdes.String(), tripAggregatorSerde)
            )
            .toStream()
            .map((windowedKey, aggregator) -> {
                TripEvent trip = TripEvent.builder()
                    .vehicleId(windowedKey.key())
                    .startTime(aggregator.getStartTime())
                    .endTime(aggregator.getEndTime())
                    .startLocation(aggregator.getStartLocation())
                    .endLocation(aggregator.getEndLocation())
                    .distanceKm(aggregator.getTotalDistance())
                    .maxSpeedKmh(aggregator.getMaxSpeed())
                    .eventCount(aggregator.getEventCount())
                    .build();

                return KeyValue.pair(windowedKey.key(), trip);
            });

        // Output to trips topic
        trips.to("vehicle-trips");

        return events;
    }
}
```

**How session windows work here:**

```
Vehicle events timeline:
─────────────────────────────────────────────────────

[GPS][GPS][GPS][GPS][GPS]....5 min gap....[GPS][GPS][GPS][GPS]
|___________ Trip 1 _________|           |_____ Trip 2 _____|

Session window closes when no event arrives for 5 minutes.
```

### 3. Driving Score Calculator

For the Ford Racing Challenge, we computed real-time driving scores based on acceleration patterns, braking behavior, speeding, and cornering.

```java
@Component
public class DrivingScoreTopology {

    @Bean
    public KStream<String, DrivingScore> scoringStream(StreamsBuilder builder) {

        KStream<String, TripEvent> trips = builder.stream("vehicle-trips");

        KStream<String, DrivingScore> scores = trips.mapValues(trip -> {
            double score = 100.0;

            // Penalize hard braking events
            score -= trip.getHardBrakeCount() * 5.0;

            // Penalize rapid acceleration
            score -= trip.getRapidAccelCount() * 3.0;

            // Penalize over-speeding (% of trip over limit)
            double speedingRatio = trip.getOverSpeedDuration().toSeconds()
                / (double) trip.getDuration().toSeconds();
            score -= speedingRatio * 30.0;

            // Penalize sharp cornering
            score -= trip.getSharpCornerCount() * 4.0;

            // Clamp to 0-100
            score = Math.max(0, Math.min(100, score));

            return DrivingScore.builder()
                .vehicleId(trip.getVehicleId())
                .tripId(trip.getTripId())
                .score(score)
                .breakdown(Map.of(
                    "braking", trip.getHardBrakeCount(),
                    "acceleration", trip.getRapidAccelCount(),
                    "speeding", speedingRatio,
                    "cornering", trip.getSharpCornerCount()
                ))
                .calculatedAt(Instant.now())
                .build();
        });

        scores.to("driving-scores");
        return scores;
    }
}
```

### 4. Alert Engine

Processes raw events for immediate alerts — geofence breaches, speeding, towing detection.

```java
@Component
public class AlertEngineTopology {

    @Bean
    public KStream<String, Alert> alertStream(StreamsBuilder builder) {

        KStream<String, VehicleEvent> events = builder.stream("vehicle-events-raw");

        // Speeding alert
        KStream<String, Alert> speedAlerts = events
            .filter((vehicleId, event) -> event.getSpeedKmh() > getSpeedLimit(vehicleId))
            .mapValues(event -> Alert.builder()
                .type(AlertType.SPEEDING)
                .vehicleId(event.getVehicleId())
                .message(String.format("Vehicle exceeding speed limit: %d km/h", event.getSpeedKmh()))
                .location(event.getLocation())
                .timestamp(event.getTimestamp())
                .build()
            );

        // Geofence breach
        KStream<String, Alert> geofenceAlerts = events
            .filter((vehicleId, event) -> isOutsideGeofence(vehicleId, event.getLocation()))
            .mapValues(event -> Alert.builder()
                .type(AlertType.GEOFENCE_BREACH)
                .vehicleId(event.getVehicleId())
                .message("Vehicle left designated area")
                .location(event.getLocation())
                .timestamp(event.getTimestamp())
                .build()
            );

        // Merge all alert streams
        KStream<String, Alert> allAlerts = speedAlerts.merge(geofenceAlerts);
        allAlerts.to("vehicle-alerts");

        // Also push to notification topic for immediate delivery
        allAlerts
            .filter((k, alert) -> alert.getSeverity() == Severity.CRITICAL)
            .to("notifications");

        return allAlerts;
    }
}
```

### 5. Notification Engine

Consumes from the `notifications` topic and dispatches across 4 channels.

```java
@Service
public class NotificationConsumer {

    @KafkaListener(topics = "notifications", groupId = "notification-engine")
    public void processNotification(Alert alert) {

        User owner = userService.getVehicleOwner(alert.getVehicleId());
        NotificationPreference prefs = owner.getNotificationPreferences();

        // Dispatch to all enabled channels in parallel
        CompletableFuture.allOf(
            prefs.isEmailEnabled()
                ? CompletableFuture.runAsync(() -> emailService.send(owner, alert))
                : CompletableFuture.completedFuture(null),

            prefs.isSmsEnabled()
                ? CompletableFuture.runAsync(() -> smsService.send(owner, alert))
                : CompletableFuture.completedFuture(null),

            prefs.isPushEnabled()
                ? CompletableFuture.runAsync(() -> pushService.send(owner, alert))
                : CompletableFuture.completedFuture(null),

            prefs.isWhatsappEnabled()
                ? CompletableFuture.runAsync(() -> whatsappService.send(owner, alert))
                : CompletableFuture.completedFuture(null)
        ).join();
    }
}
```

This engine dispatched **1M+ notifications per month** across Email, SMS, Push, and WhatsApp.

---

## Kafka Topic Design

```
vehicle-events-raw
├── Partitions: 12 (keyed by vehicleId)
├── Retention: 7 days
├── Replication: 3
└── Cleanup: delete

vehicle-trips
├── Partitions: 6
├── Retention: 30 days
├── Replication: 3
└── Cleanup: compact

vehicle-alerts
├── Partitions: 6
├── Retention: 14 days
└── Replication: 3

driving-scores
├── Partitions: 6
├── Retention: 90 days
├── Cleanup: compact (latest score per vehicle)
└── Replication: 3

notifications
├── Partitions: 6
├── Retention: 3 days
└── Replication: 3
```

**Why 12 partitions for raw events?**

Rule of thumb: partitions >= number of consumer instances you want. With 12 partitions, we could scale to 12 parallel consumers for the trip detector, alert engine, etc.

---

## Data Storage Strategy

| Data | Store | Why |
|------|-------|-----|
| Raw telemetry | MongoDB | Flexible schema, high write throughput, TTL for auto-expiry |
| Trips, users, vehicles | PostgreSQL | Relational, ACID transactions, complex queries |
| Last known position | Redis | Sub-ms reads for "where's my car now?" |
| Driving scores | PostgreSQL | Historical trends, leaderboards |

```java
// Redis: Always store latest position (updated on every event)
@KafkaListener(topics = "vehicle-events-raw", groupId = "position-updater")
public void updateLastPosition(VehicleEvent event) {
    String key = "vehicle:position:" + event.getVehicleId();
    redisTemplate.opsForHash().putAll(key, Map.of(
        "lat", String.valueOf(event.getLatitude()),
        "lng", String.valueOf(event.getLongitude()),
        "speed", String.valueOf(event.getSpeedKmh()),
        "timestamp", event.getTimestamp().toString()
    ));
    redisTemplate.expire(key, Duration.ofHours(24));
}
```

---

## Lessons Learned

### 1. Ordering matters more than you think

Without partition-by-vehicle, trip detection was a mess. Events arriving out of order caused phantom trips and incorrect scores.

### 2. Backpressure is real

When the scoring service went down for 5 minutes, Kafka buffered everything. When it came back, it processed the backlog without losing a single event. Try that with REST.

### 3. Schema evolution is critical

We used Avro with a Schema Registry. When vehicles got new sensors (tire pressure, cabin temperature), we added fields without breaking existing consumers.

### 4. Dead Letter Queues save you

Malformed events (GPS 0,0 from tunnel loss, corrupted OBD packets) went to a DLQ instead of crashing the pipeline. We processed ~2% of events through DLQ retry logic.

### 5. Monitor consumer lag religiously

If a consumer starts lagging, you know before your users do. We alerted at > 1000 messages lag.

---

## Results

- **Processing latency:** < 1 second from vehicle event to alert delivery
- **Throughput:** 100K+ events/day processed with room to 10x
- **Uptime:** Zero data loss during consumer failures (Kafka retention)
- **Scale path:** Add partitions + consumers to handle 10x vehicles without redesign
- **Ford Racing Challenge:** Real-time leaderboard powered by driving scores computed on the fly

---

## When to Use This Pattern

**Use event-driven + Kafka when:**
- Data arrives continuously from many sources
- You need real-time processing (< 1s)
- Event ordering within an entity matters
- Multiple services need the same events (fan-out)
- You can't afford to lose data

**Don't bother when:**
- Simple CRUD with < 100 req/sec
- Strict request-response is fine
- You don't need event replay or audit trail
- Team doesn't have Kafka operational expertise

---

*Follow for more real-world architecture breakdowns.*

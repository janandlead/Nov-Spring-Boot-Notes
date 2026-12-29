# Kafka Consumer — Complete Detailed Notes

**Module 04 | Consumer Groups, Partitions, Polling, Offsets, Rebalancing, Lag & Spring Boot**

> Expanded from `4_Kafka_Consumer_Detailed_Notes.docx`. This module continues the Kafka training series after Cluster, Broker and Producer. Examples focus on conventional Kafka consumer groups and Spring Boot 3.3.5 / Spring Kafka 3.x as a classroom baseline; newer group protocols and framework versions may have different options.

## Table of Contents

1. Kafka Consumer introduction
2. Why consumers are needed
3. Consumer architecture and responsibilities
4. Bootstrap servers and metadata
5. Topic subscription and direct assignment
6. Consumer groups
7. Partition parallelism
8. Same group vs different groups
9. Partition assignment strategies
10. Polling and fetching
11. Deserialization
12. Business processing
13. Offsets, positions and retention
14. Offset commits
15. Automatic vs controlled commits
16. Consumer failures and recovery
17. Consumer rebalancing
18. Coordinators, heartbeats and timeouts
19. Offset reset and replay
20. Consumer lag and performance
21. Error handling, retries and DLT
22. Duplicate processing, idempotency and delivery semantics
23. Consumer configuration properties
24. Native Java consumer
25. Spring Boot Consumer demo
26. Spring Kafka acknowledgements and error handling
27. Complete microservices use case and execution flow
28. CLI practical lab
29. Producer vs Consumer
30. Production best practices and troubleshooting
31. Interview questions and answers
32. Quick revision and exercises

---

## 1. Kafka Consumer introduction

A **Kafka Consumer** is a client application that reads records from Kafka, converts them into application data, performs business processing and tracks progress using offsets.

```text
Producer ---> Kafka Broker / Topic ---> Consumer
   Sends             Stores                Reads
```

Examples of consumers:

- Payment Service reading order events.
- Inventory Service reading stock reservation requests.
- Notification Service reading completed order events.
- Analytics Service reading customer activity.
- Data integration application writing records into a warehouse.

A consumer is not necessarily a separate microservice. It can be a component within an application, a connector or a command-line client.

### Simple analogy

Imagine a newspaper archive. A publisher adds new editions, the archive retains them, and each reader has a bookmark representing the next edition to read. Different readers can progress independently.

Kafka partitions correspond to ordered archive sections; a group's committed offsets work like its bookmarks.

---

## 2. Why consumers are needed

Kafka allows producers and consumers to operate independently. A producer can publish an event without waiting for every downstream system to finish its task.

```text
Order Service
      |
      | OrderCreated
      v
Kafka: orders
  |--------------|---------------|
  v              v               v
Payment        Inventory       Notification
```

Benefits:

- **Loose coupling:** producers do not directly call every consumer.
- **Asynchronous processing:** slow operations can happen outside the original request.
- **Scalability:** consumers in a group share partition workloads.
- **Fault recovery:** committed offsets allow processing to resume.
- **Independent subscriptions:** many applications can consume the same retained events.
- **Replay:** retained records can be read again when appropriate.

A Kafka acknowledgement confirms a producer write according to its configuration. It does not mean a consumer has completed the business operation.

---

## 3. Consumer architecture and responsibilities

```text
                   Kafka brokers
                   /    |    \\
                 P0     P1    P2
                   \\    |    /
               Kafka Consumer Client
                       |
              Fetch / local buffer
                       |
                   poll()
                       |
                  Deserialize
                       |
                  Business logic
                       |
                  Commit offsets
                       |
                    Repeat

     Group coordinator <--> group membership / heartbeats
```

The diagram is conceptual: deserialization is normally performed by the Kafka client before records are returned to application code.

| Component | Responsibility |
|---|---|
| Consumer API | Subscription, polling, offset operations |
| Metadata | Discovers brokers, topics and partition leaders |
| Group management | Coordinates membership and assignment |
| Fetch handling | Retrieves record batches |
| Deserializer | Converts key/value bytes |
| Application logic | Validates and handles business events |
| Offset management | Records processing progress |

Native Java KafkaConsumer instances are not generally thread-safe. Do not call them concurrently from arbitrary worker threads. Spring Kafka listener containers manage consumer instances and polling.

---

## 4. Bootstrap servers and metadata

```properties
bootstrap.servers=localhost:9092,localhost:9093,localhost:9094
```

Bootstrap servers are initial addresses used to discover Kafka cluster metadata. After successfully connecting, consumers can communicate with brokers responsible for their assigned partitions.

```text
Consumer -> Bootstrap broker -> Cluster metadata
                   |
                   +-> group coordinator
                   +-> partition leaders / fetch replicas
```

The advertised broker addresses must be reachable by the consumer. A Docker application may connect successfully to bootstrap but fail when metadata advertises an unreachable localhost endpoint.

---

## 5. Topic subscription and direct assignment

Consumers can subscribe to one or more named topics.

```java
consumer.subscribe(List.of("orders", "payments"));
```

### Spring Kafka subscription

```java
@KafkaListener(topics = "orders", groupId = "payment-group")
public void consume(String event) {
    System.out.println(event);
}
```

### Subscribe vs assign

| subscribe() | assign() |
|---|---|
| Group-managed partition assignment | Explicit partition ownership selected by the application |
| Rebalancing redistributes subscribed work | No automatic group-managed reassignment |
| Typical service consumption | Specialized replay and inspection tools |

```java
consumer.assign(List.of(new TopicPartition("orders", 0)));
```

Do not mix the two assignment modes on the same consumer. For direct assignment, the application must manage partition ownership and offset behavior deliberately.

---

## 6. Consumer groups

A **Consumer Group** is a collection of consumers cooperating to process partitions.

```text
orders topic                 payment-group
Partition 0 ---------------> Consumer 1
Partition 1 ---------------> Consumer 2
Partition 2 ---------------> Consumer 3
```

Within a conventional consumer group, a partition is assigned to at most one consumer at a time.

A consumer may own multiple partitions. An idle member can receive work after an assignment change.

```properties
group.id=payment-group
```

Each group has its own committed offsets. A group ID is a workload identity, not necessarily a unique process identity.

---

## 7. Partition parallelism

Assume a topic contains three partitions.

| Consumers in one group | Possible assignment |
|---:|---|
| 1 | C1 owns P0, P1, P2 |
| 2 | C1 owns P0 and P1, C2 owns P2 |
| 3 | One partition per consumer |
| 5 | Three active owners, two idle for this topic |

```text
P0 -> C1     P1 -> C2     P2 -> C3
C4 -> idle   C5 -> idle
```

Increasing consumer instances above the total available partitions does not increase partition ownership parallelism for that topic.

### Scaling example

A service processes 200 records per second per consumer under an assumed balanced workload. With three partitions and three consumers, theoretical capacity is 600 records/second. If the producer supplies 900 records/second persistently, lag grows by approximately 300 records/second.

Actual capacity depends on skew, downstream dependencies, record size and processing complexity.

---

## 8. Same group vs different groups

### Same group: workload sharing

```text
orders
  P0 -> Payment instance A
  P1 -> Payment instance B
  P2 -> Payment instance C
        All use payment-group
```

### Different groups: independent event consumption

```text
                        orders topic
                  /          |           \\
           payment-group inventory-group notification-group
                  |          |           |
              Payment      Inventory   Notification
```

| Requirement | Group strategy |
|---|---|
| Scale multiple instances of the same service | Same group ID |
| Let each distinct service process the event | Different group IDs |
| Replay for analytics without affecting payment offsets | A separate analytics/replay group |
| Restart an existing workload and retain progress | Keep the same group ID |

Independent groups can read all retained records from their appropriate starting positions. This does not mean every individual instance in a group receives every record.

---

## 9. Partition assignment strategies

Kafka distributes partitions across active group members. Actual assignments depend on the group protocol and configured assignor.

For conventional classic group management, common strategies include:

| Strategy | Behavior |
|---|---|
| RangeAssignor | Assigns ordered partition ranges per topic |
| RoundRobinAssignor | Distributes partitions across members in rotation |
| StickyAssignor | Tries to balance while preserving existing assignments |
| CooperativeStickyAssignor | Uses incremental/cooperative reassignment when supported and configured |

```text
4 partitions / 2 consumers
C1: P0, P1
C2: P2, P3
```

On adding another consumer, the final assignment might become:

```text
C1: P0, P1
C2: P2
C3: P3
```

These are illustrative assignments, not guaranteed output for every strategy.

Cooperative rebalancing can reduce unnecessary partition revocations. Group members must be configured compatibly. Newer Kafka consumer-group protocols can use broker-side assignment; check version-specific settings.

---

## 10. Polling and fetching

Kafka uses a **pull-based consumption model**.

```text
Consumer --> Fetch request --> Broker
Consumer <-- Record batches -- Broker
```

The application calls poll() repeatedly. The Kafka client may prefetch data and buffer it locally; a single poll is not necessarily a single network fetch request.

```java
ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

for (ConsumerRecord<String, String> record : records) {
    System.out.println(record.value());
}
```

### Poll-related settings

- max.poll.records limits records returned by one poll, not the total amount fetched or buffered internally.
- fetch.min.bytes controls the minimum data amount sought by an applicable fetch response.
- fetch.max.wait.ms bounds waiting for the fetch minimum condition.
- fetch.max.bytes and max.partition.fetch.bytes control response-size expectations, with exceptions to allow progress on large batches.

### Slow processing

Suppose one poll returns 100 records and each takes 100 ms to process sequentially. Processing takes about 10 seconds before the next poll, excluding additional overhead.

Tune poll size and interval based on worst-case processing, not just its average. Spring listener containers manage the poll loop but slow listener methods can still cause poll interval problems.

---

## 11. Deserialization

Kafka transmits keys and values as bytes. Deserializers turn these bytes into application data.

```text
Producer object -> Serializer -> Kafka bytes
Kafka bytes -> Deserializer -> Consumer object
```

| Data type | Deserializer |
|---|---|
| String | StringDeserializer |
| Integer | IntegerDeserializer |
| Long | LongDeserializer |
| Binary | ByteArrayDeserializer |
| JSON object | Spring Kafka JsonDeserializer (3.x) |
| Schema-based binary | Compatible Avro or Protobuf deserializer |

```properties
key.deserializer=org.apache.kafka.common.serialization.StringDeserializer
value.deserializer=org.apache.kafka.common.serialization.StringDeserializer
```

A JSON producer can be consumed using StringDeserializer and parsed in the application, or using a compatible JSON object deserializer.

### Deserialization failure

Malformed payloads or incompatible schemas may cause deserialization to fail before the listener receives a normal record. Spring Kafka provides ErrorHandlingDeserializer for container-level handling of such failures.

Use trusted target types and avoid trusting arbitrary class names or untrusted type headers.

---

## 12. Business processing

A consumer can:

- Validate the business event.
- Reserve inventory.
- Initiate or verify payment.
- Update a database projection.
- Trigger an approved notification.
- Publish outcome events.

```text
OrderCreated --> Validate --> Business logic --> DB / API
                                  |
                                  +--> Success: track progress
                                  +--> Failure: error strategy
```

Do not swallow a processing exception and return normally if it should trigger a retry. Returning normally can signal successful processing to a listener container.

A business rejection, such as insufficient inventory, may be a valid handled outcome rather than a technical error. Record and publish that outcome according to workflow requirements.

---

## 13. Offsets, positions and retention

An offset identifies a record's position within a partition.

```text
orders-0:
   offset 0 -> Order101
   offset 1 -> Order102
   offset 2 -> Order103
   offset 3 -> Order104
   offset 4 -> next position
```

Offsets are scoped to a partition; there is no single global topic offset.

### Important distinctions

| Term | Meaning |
|---|---|
| Record offset | Position of a particular record |
| Consumer position | Next position the consumer will fetch/read |
| Committed offset | Group's saved next position |
| Log-start offset | Earliest currently available position |
| Log-end offset | Position after the last appended record |

After processing records 0 through 3, commit offset 4, not 3.

The consumer's current position advances when records are returned, even before business processing completes. Therefore current position and committed progress can differ.

### Retention

Records are not deleted simply because a consumer reads them. Retention and compaction policies govern cleanup. If a group's committed offset points to removed data, offset reset behavior becomes relevant.

Offsets can have gaps, and log-end-based lag is therefore an approximation of outstanding readable business events.

---

## 14. Offset commits

Kafka stores consumer-group offset information in the internal topic `__consumer_offsets`.

```text
Poll -> Process -> Success -> Commit next offset -> Poll again
```

### Explicit commit example

```java
TopicPartition tp = new TopicPartition(record.topic(), record.partition());

consumer.commitSync(Map.of(
        tp, new OffsetAndMetadata(record.offset() + 1)
));
```

This commits the next position for the specified partition. Never commit beyond unprocessed records from that partition.

### commitSync vs commitAsync

| commitSync() | commitAsync() |
|---|---|
| Blocks until completion or error | Returns without waiting for completion |
| Easier to reason about in a basic lab | Can improve throughput |
| Commit errors are reported to caller | Must handle callback failures and ordering concerns |

A common strategy is batch processing followed by synchronous commit for a learning example. In larger systems, carefully track contiguous completed offsets by partition.

### Commit timing example

```text
Process offset 10
Commit offset 11
Restart -> resume at 11
```

If the application fails before the commit, offset 10 may be replayed.

---

## 15. Automatic vs controlled commits

### Automatic client commits

```properties
enable.auto.commit=true
auto.commit.interval.ms=5000
```

The consumer client periodically commits its progress according to client behavior. It does not independently know whether an external business operation finished successfully.

If records are dispatched asynchronously before processing completes, committing their positions too early can cause skipped business effects after a crash.

Auto commit can be used carefully when a straightforward poll loop finishes all returned records before continuing. Do not confuse polling progress with completed business work.

### Controlled commits

```properties
enable.auto.commit=false
```

The application or Spring listener container controls commits. Disable automatic client commits when using a deliberate container acknowledgement mode.

| Auto commit | Controlled commit |
|---|---|
| Simpler client configuration | More explicit control over processing progress |
| Must understand poll timing | Commit after successful business processing |
| Risk when combined with unmanaged asynchronous work | Still may redeliver after failure before commit |

Controlled commits do not magically make an external database operation and Kafka offset commit atomic.

---

## 16. Consumer failures and recovery

Before failure:

```text
P0 -> C1
P1 -> C2
P2 -> C3
```

After C2 fails, a possible assignment is:

```text
P0, P1 -> C1
P2     -> C3
```

The group detects the failure and redistributes partitions. The new owner uses the committed group offsets, unless those offsets are missing or invalid.

### Crash scenario

```text
Offset 20 fetched
Database update succeeds
Consumer crashes before offset 21 is committed
New consumer resumes from offset 20
```

Offset 20 can be delivered again. If the database update deducts stock or charges money, repeated processing may repeat the business effect unless idempotency has been implemented.

A graceful shutdown allows the client/container to close and release its assignments; abrupt failures rely on detection and recovery.

---

## 17. Consumer rebalancing

Rebalancing redistributes partition assignments in a consumer group.

Common triggers:

- New consumer joins.
- Existing consumer leaves or fails.
- Applicable session or poll timeout expires.
- Subscription changes.
- Relevant partition count or metadata changes.

```text
Membership change
      |
Group coordination / reassignment
      |
Release affected partitions
      |
Assign new owners
      |
Resume from correct offsets
```

Eager rebalancing may revoke all relevant assignments before assigning them again. Cooperative approaches allow fewer partitions to move at a time.

### Why frequent rebalances are undesirable

- Can interrupt processing.
- Increase coordination overhead.
- May lead to offset commit errors when ownership changes.
- Can contribute to growing lag.

Spring Kafka and native Java clients offer assignment/revocation hooks. Avoid performing uncontrolled long-running work in these callbacks.

---

## 18. Coordinators, heartbeats and timeouts

A broker acts as the group coordinator for a particular consumer group. It helps manage membership and committed offset operations.

```text
C1 ---+
C2 ---+--> Group coordinator --> membership and offset state
C3 ---+
```

### Classic consumer group settings

| Property | Purpose |
|---|---|
| heartbeat.interval.ms | Interval for client heartbeats |
| session.timeout.ms | Failure detection when heartbeats are missing |
| max.poll.interval.ms | Maximum permitted interval between polls |
| max.poll.records | Limit of records returned per poll |
| group.instance.id | Optional unique static member identity |

In newer consumer group protocols, heartbeat/session timing and assignment may be broker-managed rather than controlled by the classic client properties.

### Two types of failure

- **Heartbeat/session failure:** the client disappears or cannot maintain communication.
- **Poll progress failure:** the client may still send heartbeats but is not returning to poll within the permitted interval.

Example classic settings:

```properties
heartbeat.interval.ms=3000
session.timeout.ms=30000
max.poll.interval.ms=300000
max.poll.records=100
```

These are example values; broker restrictions and client versions matter. Static membership can reduce rebalances from short restarts, but can delay reassignment in some failure cases. Assign a unique static identity to each instance.

---

## 19. Offset reset and replay

auto.offset.reset applies when a consumer group has **no valid committed offset**, such as a new group or data removed by retention.

| Setting | Behavior |
|---|---|
| earliest | Start at earliest available data |
| latest | Start at end and receive newly arriving data |
| none | Fail if no valid offset is available |

Newer clients may support additional policies such as by_duration. Check the deployed client version.

### Example

A topic contains offsets 0 through 99.

- New group with earliest: starts at the earliest retained position.
- New group with latest: starts at the end, normally waiting for new records.
- Existing group with committed offset 70: resumes at 70 even if auto.offset.reset is earliest.

### Replay approaches

1. Use a new group ID for an independent replay.
2. Explicitly seek when using a deliberate native consumer workflow.
3. Administratively reset an inactive group's offsets after approval.

Do not use a production payment consumer group for experimentation. Replaying previously handled events can repeat external actions.

---

## 20. Consumer lag and performance

Consumer lag estimates how far committed group progress is behind the end of the log.

```text
Approximate offset lag = Log-end offset - Committed offset
```

| Partition | Log-end offset | Committed offset | Lag |
|---|---:|---:|---:|
| 0 | 1000 | 950 | 50 |
| 1 | 800 | 700 | 100 |
| 2 | 500 | 500 | 0 |
| Total | | | 150 |

Lag is measured in offset positions, not necessarily exact unread business record count. Transaction visibility, offset gaps and commit timing can affect interpretation.

### Causes of growing lag

- Producer rate exceeds sustainable consumer capacity.
- Slow database queries or external API calls.
- Heavy CPU work or memory/GC pressure.
- Hot partitions.
- Insufficient consumers within partition limits.
- Repeated processing errors or frequent rebalances.
- Slow broker/network fetch performance.

### Illustrative capacity calculation

If lag is 15,000 offsets and effective consumer processing exceeds new arrivals by 500 offsets/second, estimated catch-up time is 30 seconds, assuming stable rates and no skew or failures.

### Optimization sequence

1. Measure lag per partition, processing rate and downstream latency.
2. Identify whether one partition is overloaded or all are slow.
3. Optimize database/API bottlenecks.
4. Adjust poll size and timeouts based on actual processing.
5. Scale consumers up to available partition parallelism.
6. Consider partition changes only after evaluating key ordering and capacity.
7. Monitor results and avoid treating larger timeouts as a cure for slow processing.

---

## 21. Error handling, retries and DLT

Not all failures should be handled in the same way.

| Failure | Typical strategy |
|---|---|
| Temporary database or API failure | Bounded retry with backoff |
| Invalid event schema | Handle as non-retryable where appropriate |
| Missing required business field | Reject or route for investigation |
| Insufficient stock | Record valid business rejection, not endless retry |
| Repeatedly failing record | Recover to dead-letter topic if appropriate |

```text
orders -> Consumer -> Processing fails
                         |
                        Retry
                         |
             +-----------+-----------+
             |                       |
          Success                 Exhausted
             |                       |
        Commit progress          orders.DLT
```

A DLT is an application-managed recovery stream. It should preserve enough origin and failure information for diagnosis. Sending to a DLT is not the same as successfully completing the original business operation.

Commit/advance past a failed record only when the defined recovery strategy succeeds. Monitor failures publishing to the DLT itself.

Blocking retries can preserve partition processing order but delay following records. Non-blocking retry topics can improve availability but may change business ordering.

---

## 22. Duplicate processing, idempotency and delivery semantics

### At-most-once

Commit before processing. A failure after commit can cause an unprocessed effect to be skipped.

### At-least-once

Process before committing. A failure after business success and before commit can cause redelivery.

### Exactly-once Kafka workflows

Kafka transactions can coordinate Kafka output records and consumed offsets for compatible read-process-write pipelines. Downstream Kafka readers use the appropriate isolation level, such as read_committed.

Transactions do not automatically make external emails, payment API calls or database updates exactly once.

### Idempotent consumer

```text
Event evt-1001 -> Already handled?
                   |            |
                  YES           NO
                   |            |
                 Skip      Apply business effect
                           and persist event ID
```

Illustrative SQL schema:

```sql
CREATE TABLE processed_events (
    consumer_name VARCHAR(100) NOT NULL,
    event_id VARCHAR(100) NOT NULL,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (consumer_name, event_id)
);
```

Use the database's atomic insert-if-absent or unique constraint handling, and perform the event tracking and local database business effect inside one transaction. Commit the Kafka offset only after that transaction succeeds.

For external side effects, use a provider's idempotency key or an appropriate workflow/outbox design. A separate non-atomic "check then update" alone can race.

---

## 23. Consumer configuration properties

| Property | Purpose |
|---|---|
| bootstrap.servers | Initial broker addresses |
| group.id | Group workload identity |
| client.id | Logical client identifier |
| key.deserializer | Key decoding |
| value.deserializer | Value decoding |
| auto.offset.reset | Reset when no valid committed offset exists |
| enable.auto.commit | Automatic client offset commits |
| auto.commit.interval.ms | Auto-commit frequency |
| max.poll.records | Maximum records returned in a poll |
| max.poll.interval.ms | Poll progress timeout |
| heartbeat.interval.ms | Classic group heartbeat setting |
| session.timeout.ms | Classic group failure detection |
| fetch.min.bytes | Minimum data sought for fetch response |
| fetch.max.wait.ms | Maximum wait for fetch data condition |
| max.partition.fetch.bytes | Per-partition fetch response size setting |
| fetch.max.bytes | Fetch response size setting |
| partition.assignment.strategy | Classic client assignor preference |
| isolation.level | Transactional record visibility |
| group.instance.id | Optional static member identity |

Example native consumer configuration:

```properties
bootstrap.servers=localhost:9092
group.id=payment-group
key.deserializer=org.apache.kafka.common.serialization.StringDeserializer
value.deserializer=org.apache.kafka.common.serialization.StringDeserializer
auto.offset.reset=earliest
enable.auto.commit=false
max.poll.records=100
max.poll.interval.ms=300000
```

The example values are teaching defaults, not universal production tuning values.

---

## 24. Native Java consumer

Use a dependency-managed org.apache.kafka:kafka-clients library version compatible with the project.

The example processes each poll's records before committing. If processing throws an exception, the consumer closes and uncommitted records may be replayed on restart.

```java
import java.time.Duration;
import java.util.List;
import java.util.Properties;
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.serialization.StringDeserializer;

public class ConsumerDemo {
    public static void main(String[] args) {
        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "consumer-lab-java");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
                StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
                StringDeserializer.class.getName());
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 100);

        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
            consumer.subscribe(List.of("orders"));

            while (!Thread.currentThread().isInterrupted()) {
                ConsumerRecords<String, String> records =
                        consumer.poll(Duration.ofSeconds(1));

                for (ConsumerRecord<String, String> record : records) {
                    System.out.printf(
                            "Key=%s Value=%s Partition=%d Offset=%d%n",
                            record.key(), record.value(),
                            record.partition(), record.offset()
                    );
                    // Complete business processing here.
                }

                if (!records.isEmpty()) {
                    consumer.commitSync();
                }
            }
        }
    }
}
```

A production native consumer should implement graceful shutdown, typically using a shutdown hook and consumer.wakeup(), and handle group rebalance and retry behavior deliberately.

---

## 25. Spring Boot Consumer demo

### Objective

Read JSON order events produced by Module 03, deserialize them to a Java record, log record metadata and track consumption progress after successful handling.

### Project layout

```text
kafka-consumer-demo/
  pom.xml
  src/main/java/com/example/consumer/
      ConsumerApplication.java
      OrderCreated.java
      OrderConsumer.java
  src/main/resources/application.yml
```

### pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>
    <groupId>com.example</groupId>
    <artifactId>kafka-consumer-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-json</artifactId>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

The version matches Module 03's educational baseline. For production, use a supported, patched release and its corresponding serializer/deserializer APIs.

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: payment-group
      auto-offset-reset: earliest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      max-poll-records: 100
      properties:
        spring.json.value.default.type: com.example.consumer.OrderCreated
        spring.json.use.type.headers: false
        spring.json.trusted.packages: com.example.consumer
    listener:
      ack-mode: record
      concurrency: 1
```

The target type is explicit, so events do not have to carry a producer-specific Java class name. Use a compatible event contract.

### Main application

```java
package com.example.consumer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ConsumerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConsumerApplication.class, args);
    }
}
```

### Event DTO

```java
package com.example.consumer;

import java.math.BigDecimal;

public record OrderCreated(
        String eventId,
        long orderId,
        String product,
        BigDecimal amount,
        String currency) {}
```

### Listener service

```java
package com.example.consumer;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class OrderConsumer {
    private static final Logger log =
            LoggerFactory.getLogger(OrderConsumer.class);

    @KafkaListener(topics = "orders", groupId = "payment-group")
    public void consume(ConsumerRecord<String, OrderCreated> record) {
        OrderCreated order = record.value();

        if (order == null || order.eventId() == null || order.orderId() <= 0) {
            throw new IllegalArgumentException("Invalid order event");
        }

        log.info("Event={} Order={} Partition={} Offset={}",
                order.eventId(), order.orderId(),
                record.partition(), record.offset());

        // Demo only: implement real idempotent business processing here.
        // Return normally only once processing succeeds.
    }
}
```

With non-transactional record acknowledgement mode, the container manages commit after a successfully handled record. The example logs events only; it does not execute a payment.

### Run

1. Start Kafka at localhost:9092 and ensure orders exists.
2. Start the consumer using mvn spring-boot:run.
3. Send an order event using Module 03's producer REST endpoint or Kafka console producer.
4. Inspect logs and consumer group offsets.

Illustrative event:

```json
{"eventId":"evt-1001","orderId":101,"product":"Laptop","amount":75000,"currency":"INR"}
```

Illustrative log:

```text
Event=evt-1001 Order=101 Partition=1 Offset=0
```

Actual partition and offset vary. The snippets are study material rather than a packaged, execution-tested application.

---

## 26. Spring Kafka acknowledgements and error handling

### Acknowledgement modes

| Mode | Simplified behavior for non-transactional listeners |
|---|---|
| RECORD | Commit progress after handling each record |
| BATCH | Commit after handling records returned by the poll |
| MANUAL | Listener acknowledges; commit timing follows queued/container behavior |
| MANUAL_IMMEDIATE | Acknowledgement on consumer thread can trigger immediate commit |

Additional modes and transaction behavior exist. Mode semantics depend on container configuration.

### Manual acknowledgement example

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false
    listener:
      ack-mode: manual_immediate
```

Replace the record listener with:

```java
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.Acknowledgment;

@KafkaListener(topics = "orders", groupId = "payment-group")
public void consume(OrderCreated order, Acknowledgment ack) {
    // Validate and complete durable business processing.
    processOrder(order);
    ack.acknowledge();
}
```

Here processOrder is a placeholder for application logic. Do not acknowledge after an unsuccessful operation. The manual mode is an alternative to RECORD, not an extra requirement for every listener.

### Basic retry and dead-letter recovery example

For a separate string-based listener lab, configure both consumer key/value deserializers and producer key/value serializers as StringDeserializer/StringSerializer. Ensure orders.DLT exists with enough partitions to match the original partition assignment.

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.util.backoff.FixedBackOff;
import org.apache.kafka.common.TopicPartition;

@Configuration
public class KafkaErrorConfig {
    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<String, String> template) {
        var recoverer = new DeadLetterPublishingRecoverer(
                template,
                (record, error) -> new TopicPartition(
                        record.topic() + ".DLT", record.partition())
        );
        recoverer.setFailIfSendResultIsError(true);

        var handler = new DefaultErrorHandler(
                recoverer,
                new FixedBackOff(1000L, 2L)
        );
        handler.addNotRetryableExceptions(IllegalArgumentException.class);
        return handler;
    }
}
```

For retryable exceptions this allows the original attempt plus two retries, separated by approximately one second, before recovery. Non-retryable exceptions are recovered without those retries.

This string-based example is an alternative lab; for the JSON listener, use compatible recovery serializers that also support original raw bytes when handling deserialization failures. Configure ErrorHandlingDeserializer and verify the selected commit/recovery mode. Test DLT broker unavailability and recovery before deployment.

---

## 27. Complete microservices use case and execution flow

```text
Order Service
      |
 OrderCreated
      v
Kafka: orders
   |--------------|---------------|
   v              v               v
Payment group  Inventory group  Notification group
   |              |               |
Validate       Reserve stock    Order received
   |              |
Pay safely     Publish result
   |              |
   +--------+-----+
            v
       Order workflow
```

Payment and inventory independently consume orders and publish outcomes. A final confirmation should be based on the completed workflow, not merely the creation event.

Each workload:

1. Connects through bootstrap servers.
2. Subscribes to its topic.
3. Joins its own group.
4. Receives assignments.
5. Polls and deserializes records.
6. Validates and executes business logic.
7. Commits success or follows recovery strategy.
8. Polls again.

---

## 28. CLI practical lab

Prerequisite: running Kafka broker at localhost:9092 and Kafka binary scripts available. Use an isolated lab topic.

### Create three partitions

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic consumer-demo --partitions 3 --replication-factor 1
```

### Start producer

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \\
  --topic consumer-demo --property parse.key=true --property key.separator=:
```

Enter:

```text
101:OrderCreated-101
102:OrderCreated-102
103:OrderCreated-103
101:OrderUpdated-101
```

### Start consumers sharing work

In two terminals run the same command:

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic consumer-demo --group training-group --from-beginning \\
  --property print.key=true --property print.partition=true \\
  --property print.offset=true
```

Publish more events after both consumers have joined. Observe assignments and which consumer receives each new event.

### Start independent group

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic consumer-demo --group analytics-lab --from-beginning
```

The analytics-lab group has its own progress.

### Inspect group state

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --describe --group training-group
```

Examine CURRENT-OFFSET, LOG-END-OFFSET, LAG and consumer ID.

### Observe rebalancing

Stop one training-group consumer. Publish more records. Inspect the group again and observe reassignment to its remaining members.

### Safe replay demonstration

Stop all training-group members before running the administrative reset command. First preview:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --group training-group --topic consumer-demo \\
  --reset-offsets --to-earliest --dry-run
```

Only in this isolated lab, after reviewing preview, use:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --group training-group --topic consumer-demo \\
  --reset-offsets --to-earliest --execute
```

Restart the group to observe replay. Never reset a real business consumer's offsets without authorized impact assessment. Commands have not been executed against a live cluster while preparing these notes.

---

## 29. Producer vs Consumer

| Area | Producer | Consumer |
|---|---|---|
| Role | Publishes records | Fetches and processes records |
| Data conversion | Serialization | Deserialization |
| Partition role | Selects destination partition | Assigned partitions or direct assignment |
| Reliability | Write acks, retries, idempotence | Offset commits, retry/recovery, business idempotency |
| Spring Kafka API | KafkaTemplate | @KafkaListener |
| Scaling | Producer and broker throughput | Consumer group and partition parallelism |

---

## 30. Production best practices and troubleshooting

### Best practices

- Keep stable group identifiers for the same workload.
- Monitor lag per partition, not only total lag.
- Select group concurrency based on partitions and downstream capacity.
- Commit progress after successful handling under the chosen strategy.
- Make business-critical effects idempotent.
- Handle invalid schemas and deserialization failure.
- Apply bounded retries and reliable DLT workflows.
- Avoid slow blocking calls without appropriate processing limits.
- Use graceful shutdown.
- Monitor group rebalances and commit failures.
- Secure connectivity and restrict topic/group permissions.
- Test restart, reassignment, duplicates and replay scenarios.

### Troubleshooting

| Symptom | Check |
|---|---|
| No historical records consumed | Existing committed offsets, retention, auto.offset.reset |
| Consumer idle | More members than partitions or no assigned partitions |
| Same event handled by multiple services | Different groups may be intentional |
| Growing lag | Processing rate, hot partitions, downstream latency |
| Frequent rebalances | Max poll interval, heartbeats, instance churn |
| CommitFailedException | Group membership/assignment changes |
| Deserialization error | Serializer compatibility and target JSON type |
| Repeated failure | Error classification, retries and DLT recovery |
| Duplicate side effects | Offset commit timing and idempotency |
| Bootstrap succeeds but fetch fails | Advertised listener connectivity |

### Metrics to monitor

records-consumed-rate, bytes-consumed-rate, records-lag-max, fetch latency, commit latency, rebalance counts, last poll interval, business processing latency and failure/retry/DLT rates. Exact metric names and exposed fields depend on client and monitoring integration.

---

## 31. Interview questions and answers

**1. What is a Kafka Consumer?** A client that reads records, performs processing and tracks progress with offsets.

**2. What is a consumer group?** A group of consumers sharing partition ownership and processing work.

**3. What limits active consumers in one conventional group?** The number of subscribed partitions available for assignment.

**4. Can one consumer handle multiple partitions?** Yes.

**5. Can independent groups process the same event?** Yes, while the event remains available and their starting offsets allow it.

**6. Can two members in one group own the same partition simultaneously?** Normally no, under the conventional assignment model. In-flight processing during transitions still requires safe application handling.

**7. What is poll()?** The client API that drives consumption and returns available records.

**8. What is deserialization?** Converting record bytes into application values.

**9. What is an offset?** A position within a particular partition.

**10. What offset should be committed after processing offset 15?** Offset 16.

**11. Where are committed group offsets stored?** Kafka's internal __consumer_offsets topic.

**12. What is the difference between position and committed offset?** Position is the next read position; committed offset is saved group progress.

**13. Does consumption delete a record?** No. Retention and compaction govern cleanup.

**14. What is auto.offset.reset?** The fallback starting policy when no valid committed offset exists.

**15. Does earliest override valid committed offsets?** No.

**16. What is consumer lag?** An estimate of how far consumer progress is behind available log progress.

**17. What is rebalancing?** Redistribution of partition assignments when group conditions change.

**18. What is a group coordinator?** The broker responsible for coordinating a particular group.

**19. What is max.poll.interval.ms?** The maximum permitted delay between polls for applicable group membership behavior.

**20. What is max.poll.records?** The maximum record count returned in one poll.

**21. What happens when a consumer fails after processing but before committing?** The record may be delivered again.

**22. What is an idempotent consumer?** One designed so repeated processing of the same logical event does not incorrectly repeat its effect.

**23. Why use a DLT?** To isolate repeatedly or permanently failing records for investigation/recovery.

**24. What is at-least-once processing?** Successful effects may be repeated after failures because progress is committed after processing.

**25. Does Kafka exactly-once automatically prevent duplicate external payments?** No. External business operations require appropriate idempotency and workflow design.

**26. What is @KafkaListener?** Spring Kafka annotation for declaring a managed listener endpoint.

**27. What is RECORD ack mode?** The non-transactional container commits progress after a successfully processed record.

**28. What if the consumer has 5 members and only 3 partitions?** At most three members can own those partitions at a time.

**29. Why use distinct group IDs for payment and inventory?** Each service independently needs the same event stream.

**30. What is cooperative rebalancing?** A strategy that reduces unnecessary partition revocations through incremental reassignment when supported.

**31. Does KafkaConsumer support arbitrary concurrent calls?** No. Manage consumer access safely.

**32. Why monitor lag per partition?** A hot partition may be overloaded despite healthy overall averages.

---

## 32. Quick revision and exercises

```text
Connect -> Subscribe -> Join group -> Assign partitions
       -> Poll -> Deserialize -> Process -> Commit -> Repeat
```

### Exercise 1: Consumer parallelism

A topic has six partitions and eight members in one group.

**Answer:** At most six can own its partitions. At least two are idle for that topic.

### Exercise 2: Offset commit

A consumer processes offsets 10, 11 and 12.

**Answer:** Commit 13, assuming no incomplete earlier work.

### Exercise 3: Failure recovery

Payment processing succeeds, then the consumer crashes before committing.

**Answer:** The next consumer can replay the event. Idempotency prevents duplicate payment effects.

### Exercise 4: Lag

Log-end offset = 2,000; committed offset = 1,750.

**Answer:** Approximate offset lag = 250.

### Exercise 5: Different groups

Create three groups named payment-group, inventory-group and analytics-group. Explain how each reads its own stream and why multiple payment instances should share payment-group.

### Interview-ready definition

A Kafka Consumer is a client application that subscribes to Kafka topics, receives partition assignments, polls and deserializes records, performs business processing and tracks its consumption progress using offsets.

---

## Official references

- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Consumer configuration (Kafka 4.0): https://kafka.apache.org/40/configuration/consumer-configs/
- KafkaConsumer Java API (4.0): https://kafka.apache.org/40/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html
- Kafka quickstart: https://kafka.apache.org/quickstart/
- Spring Kafka reference: https://docs.spring.io/spring-kafka/reference/
- Spring Kafka error handling: https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html

Use the documentation matching the Kafka and Spring Boot versions in your actual deployment.

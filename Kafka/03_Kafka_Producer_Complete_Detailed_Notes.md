# Kafka Producer — Complete Detailed Notes

**Module 03 | Producer Architecture, Serialization, Partitioning, Batching, Reliability & Spring Boot**

> Expanded from the supplied `3_Kafka_Producer_Detailed_Notes.docx`. Student-friendly notes for Kafka training, building on Modules 01 (Cluster) and 02 (Broker). The examples use modern Kafka producer APIs and Spring Kafka 3.x with Spring Boot 3.3.5 as an illustrative classroom baseline.

## Table of Contents

1. Introduction to Kafka Producer
2. Real-time e-commerce example
3. ProducerRecord structure
4. Producer internal architecture
5. Create a business event
6. Serialization
7. Partition selection
8. Message ordering
9. Batching, compression and buffering
10. Metadata and leader discovery
11. Broker storage and replication
12. Producer acknowledgements
13. Retries, timeouts and error handling
14. Idempotent producer
15. Kafka transactions and transactional outbox
16. Important producer configuration properties
17. Native Java Kafka producer
18. Spring Boot Kafka producer demo
19. Synchronous vs asynchronous sending
20. Kafka producer CLI exercise
21. Failure scenarios and troubleshooting
22. Producer vs broker vs consumer
23. Complete microservices use case
24. Production best practices and monitoring
25. Interview questions and answers
26. Quick revision and classroom exercises

---

## 1. Introduction to Kafka Producer

A **Kafka producer** is a client application or component that creates and publishes records (events or messages) to Kafka topics.

```text
Application --> Kafka Producer --> Kafka Broker / Topic --> Consumer
                    SENDS              STORES               READS
```

Producers may be Java applications, Spring Boot microservices, data connectors, command-line clients or applications written in other supported languages.

### Responsibilities

- Create or receive business events.
- Serialize record keys and values into bytes.
- Discover cluster metadata.
- Determine a destination partition.
- Accumulate record batches and send produce requests.
- Handle acknowledgements and failure results.
- Retry eligible failures within configured limits.

> A producer does not normally consume business events, assign record offsets or control broker replication. These are separate responsibilities.

### Why use a Kafka producer?

The producer makes it possible for an application to publish events asynchronously, allowing downstream services to process them independently. Partitioning and batching enable efficient high-throughput publication.

---

## 2. Real-time e-commerce example

A customer places an order for a laptop.

```text
Customer
   |
   v
Order Service (Producer)
   |
   | OrderCreated
   v
Kafka Cluster / orders topic
   |                  |                     |
   v                  v                     v
Payment Service    Inventory Service      Analytics Service
```

The order service publishes one event instead of directly invoking all downstream systems. The payment and inventory services can consume the same event using separate consumer groups.

Example record:

```json
{
  "eventId": "evt-1001",
  "eventType": "OrderCreated",
  "eventVersion": 1,
  "orderId": 101,
  "product": "Laptop",
  "amount": 75000,
  "currency": "INR"
}
```

**Topic:** orders  
**Record key:** 101  
**Record value:** the JSON event.

A published OrderCreated event only establishes that an order was created. It does not mean payment or stock reservation has succeeded.

---

## 3. ProducerRecord structure

The native Kafka Java client represents a record to send using `ProducerRecord<K,V>`.

| Field | Purpose | Example |
|---|---|---|
| Topic | Destination stream | orders |
| Key | Optional partitioning and entity identifier | 101 |
| Value | Actual message payload | JSON event |
| Partition | Optional explicitly selected partition | 1 |
| Timestamp | Optional record timestamp | Event time in milliseconds |
| Headers | Optional metadata | correlation-id, event-version |

### Basic record

```java
ProducerRecord<String, String> record =
    new ProducerRecord<>("orders", "101", eventJson);
```

### Explicit partition

```java
ProducerRecord<String, String> record =
    new ProducerRecord<>("orders", 1, "101", eventJson);
```

Partition numbering begins at 0. Partition 1 must exist in the orders topic.

### Add a header

```java
import java.nio.charset.StandardCharsets;

record.headers().add(
    "correlation-id",
    "req-456".getBytes(StandardCharsets.UTF_8)
);
```

The record key is not necessarily unique. Many events about the same order can use the same key. Use a separate event ID when tracking individual business events.

The timestamp recorded by Kafka depends on topic timestamp configuration. With broker append-time mode, the broker supplies the stored timestamp.

---

## 4. Producer internal architecture

```text
                    Application thread
                           |
                    ProducerRecord
                           |
          Metadata lookup / serialization / partition selection
                           |
                   Record accumulator
                   /       |        \\
              P0 batch  P1 batch  P2 batch
                   \\       |       /
                     Sender thread
                           |
              +------------+------------+
              v            v            v
           Broker 1     Broker 2     Broker 3
            P0 lead      P1 lead      P2 lead
                           |
                     Acknowledgement
                           |
               Future / callback completion
```

The diagram is conceptual. Metadata can be needed before partition selection and can be refreshed during the send process.

### Main internal elements

| Element | Role |
|---|---|
| Producer API | Accepts records through send() |
| Serializer | Encodes keys and values |
| Partitioning logic | Selects destination partition |
| Metadata cache | Tracks topic partitions and broker leaders |
| Record accumulator | Groups buffered records by partition |
| Sender thread | Sends produce requests and handles network responses |
| Future/callback | Reports eventual success or failure |

The Java producer is thread-safe and is generally reused across requests rather than created for each message. In Spring Boot, KafkaTemplate normally uses a managed producer factory.

Although sending is asynchronous, the initial call can block while obtaining metadata or waiting for buffer space, and it can throw an immediate exception.

---

## 5. Create a business event

The application constructs an event after a meaningful business action.

```text
Order request -> Validate -> Save order -> Create event
                                          |
                                          v
                                  Publish OrderCreated
```

In a realistic order workflow, database persistence and publication must be coordinated reliably. Section 15 explains the transactional outbox solution.

### Java event example

```java
import java.math.BigDecimal;

public record OrderCreated(
    String eventId,
    long orderId,
    String product,
    BigDecimal amount,
    String currency
) {}
```

Use meaningful event types, stable entity keys, unique event IDs and explicit schema/version conventions.

---

## 6. Serialization

Kafka transports record keys and values as bytes. Serialization converts application data into a byte representation that Kafka can store and transmit.

```text
Java object --> Serializer --> byte[] --> Kafka
Kafka --> byte[] --> Deserializer --> Consumer object
```

| Serializer or format | Appropriate use |
|---|---|
| StringSerializer | Text keys, text payloads or pre-encoded JSON |
| IntegerSerializer | Integer keys or values |
| LongSerializer | Long numeric IDs |
| ByteArraySerializer | Already-encoded binary data |
| Spring Kafka JsonSerializer (3.x) | Java objects encoded as JSON |
| Avro / Protobuf | Schema-based encoding with suitable serializers |

### String example

```properties
key.serializer=org.apache.kafka.common.serialization.StringSerializer
value.serializer=org.apache.kafka.common.serialization.StringSerializer
```

```java
producer.send(new ProducerRecord<>("orders", "101", "Order created"));
```

### JSON example

If using StringSerializer, explicitly convert the event to JSON text before sending it. If using Spring Kafka JsonSerializer in Spring Kafka 3.x, supply the Java event object to KafkaTemplate and let the configured serializer encode it.

Do not send an arbitrary Java object to a StringSerializer or serialize the same payload twice.

### Format trade-offs

| JSON | Avro / Protobuf |
|---|---|
| Readable text, convenient in early demos | Compact schema-oriented binary formats |
| Often straightforward debugging | Consumers need compatible schemas and tooling |
| Schema validation should be deliberately enforced | Explicit compatibility practices still needed |

The broker does not automatically understand the business meaning of a JSON or Avro payload.

---

## 7. Partition selection

A producer chooses the target partition using explicit partition information or its configured/default partitioning strategy.

```text
 orders topic
   +-- Partition 0 (leader Broker 1)
   +-- Partition 1 (leader Broker 2)
   +-- Partition 2 (leader Broker 3)
```

### 7.1 With a key

```text
Order ID: ORD-101 -> serialize key -> partitioning -> Partition 1
Order ID: ORD-101 -> serialize key -> partitioning -> Partition 1
```

Under stable keyed partitioning, the same serialized key normally routes to the same partition. The partition number above is illustrative, not a computed hash result.

The ordinary Kafka keyed partitioning approach hashes the key bytes and maps them into the partition range. Conceptually:

```text
partition = positive_hash(key_bytes) % number_of_partitions
```

This is a conceptual formula; use the actual Kafka client implementation when exact partition calculation is necessary.

### 7.2 Without a key

```java
producer.send(new ProducerRecord<>("orders", eventJson));
```

Without a key or explicit partition, Kafka uses its configured/default partition selection policy. Modern clients can use sticky/adaptive behavior to improve batching and distribution. It is not necessarily strict round-robin for every record.

### 7.3 Explicit partition

```java
producer.send(new ProducerRecord<>("orders", 2, "101", eventJson));
```

Explicit routing overrides ordinary key-based placement. It can be useful for specialized workloads but may create undesirable coupling to the topic layout.

### 7.4 Custom partitioning

Applications can implement the Kafka Partitioner interface when there is a justified routing requirement. Test distribution, ordering, failure behavior and compatibility before using custom logic.

### 7.5 Key selection guidelines

| Use case | Suggested key | Reason |
|---|---|---|
| Order updates | orderId | Per-order grouping |
| Customer profile | customerId | Per-customer grouping |
| Account transactions | accountId | Per-account grouping where required |
| Product stock | productId | Per-product grouping |
| Unrelated telemetry | Device ID or no key | Choose according to ordering and balancing needs |

A very popular key may create a hot partition. Selecting a meaningful key is a trade-off between data distribution and related-record ordering.

---

## 8. Message ordering

Kafka guarantees order within an individual partition log, not globally across an entire multi-partition topic.

```text
P0: Order101-Created -> Order101-Updated -> Order101-Cancelled
P1: Order102-Created -> Order102-Updated
```

Records related to the same order can use the same order ID to remain in one partition.

### What can affect business ordering?

- Changing the partition count can remap future keys.
- Custom partitioners or explicit partitions can alter routing.
- Multiple producer instances can generate events in an unexpected order.
- Retried requests without idempotence can reorder batches in some configurations.
- Consumers can process records concurrently and complete operations out of order.

Stable keys are helpful but do not establish the intended chronological ordering of independent concurrent business actions. Use business sequence numbers or another domain-level mechanism when necessary.

### Retries and ordering example

```text
Batch A -> transient failure
Batch B -> success
Batch A -> retry succeeds

Possible stored order when idempotence is disabled: B, A
```

This risk exists when retries are enabled and more than one request is allowed in flight on the connection. Modern compatible idempotent producers avoid this retry-induced reordering within the permitted in-flight limits.

---

## 9. Batching, compression and buffering

### 9.1 Why batching?

Instead of issuing a network request for every small event, the producer can accumulate multiple records for the same partition.

```text
Record A ---+
Record B ---+--> Partition 0 batch --> Leader broker
Record C ---+

Record D ---+--> Partition 1 batch --> Leader broker
Record E ---+
```

A produce request can carry batches for multiple partitions hosted by the same broker.

Benefits:

- Fewer requests per record.
- Improved compression opportunities.
- Lower per-record protocol overhead.
- Better throughput under suitable workloads.

### 9.2 batch.size

This controls the intended batch size in bytes for a partition. A batch need not be full to be sent. Larger batches may improve throughput but increase buffer use.

### 9.3 linger.ms

This allows a short waiting period to collect more records before sending an underfilled batch. A full batch can be sent sooner. Actual delay also depends on broker and network conditions.

### 9.4 compression.type

Supported formats vary with the client, but commonly include none, gzip, snappy, lz4 and zstd.

Compression is applied to record batches and reduces data size when payloads are compressible. It can add CPU cost and affect latency.

### 9.5 buffer.memory and max.block.ms

The producer uses buffer memory to hold records before sending. If the application produces faster than the broker can accept data, buffer space may become scarce. A send can wait for buffer availability or metadata up to the applicable time budget controlled by max.block.ms.

Buffer memory is not a strict upper limit on the producer's entire memory usage.

### Illustrative performance configuration

```properties
batch.size=32768
linger.ms=5
compression.type=lz4
buffer.memory=33554432
```

These are starting example values, not universal optimal settings. Measure actual producer latency, throughput, buffer availability and CPU utilization.

---

## 10. Metadata and leader discovery

The producer uses bootstrap servers to discover the cluster.

```properties
bootstrap.servers=localhost:9092,localhost:9093,localhost:9094
```

### Example metadata

| Partition | Leader broker |
|---|---|
| orders-0 | Broker 1 |
| orders-1 | Broker 2 |
| orders-2 | Broker 3 |

If the producer selects orders-1, it sends the produce request to Broker 2.

Bootstrap addresses are initial discovery endpoints, not fixed destinations for every message. Configure multiple reachable addresses and ensure the advertised listener addresses returned by the cluster are reachable from the producer.

When leadership changes, the producer can refresh metadata and retry eligible requests against the new leader.

---

## 11. Broker storage and replication

### Leader append

The partition leader receives a produce request and appends record batches to its log. Kafka assigns offsets.

```text
orders-1:
Offset 0 -> Order101
Offset 1 -> Order104
Offset 2 -> Order107
```

### Follower replication

```text
Producer ----> Broker 1: P0 leader
                         |
                  +------+------+
                  v             v
              Broker 2       Broker 3
              P0 follower    P0 follower
```

Follower replicas fetch data from the partition leader. They do not require the producer to send separate copies to each broker.

### RecordMetadata

A successful acknowledged send can return metadata including the topic, partition and assigned offset. With acks=0, no broker acknowledgement is received and the offset is not available (typically -1).

An acknowledgement is a Kafka write result, **not** a confirmation that downstream consumers processed the business event.

---

## 12. Producer acknowledgements

Acks controls the acknowledgement condition required before a write is considered successful by the producer.

| Setting | Behavior | Durability trade-off |
|---|---|---|
| acks=0 | No broker acknowledgement is awaited | Cannot confirm successful broker write |
| acks=1 | Partition leader acknowledges after accepting the write | Leader failure before replication may lose the record |
| acks=all | All current in-sync replicas must acknowledge, subject to minimum ISR | Stronger replication durability; insufficient ISR can make writes fail |

### acks=0

```text
Producer ---- event ----> Broker
(no broker acknowledgement required)
```

This may reduce waiting overhead but makes uncertain delivery harder to handle. It is not appropriate for events that must have confirmed publication.

### acks=1

```text
Producer ---- event ----> Leader
Producer <--- ACK ------- Leader
                          |
                          +--> replication may follow
```

The leader's acknowledgement alone does not confirm follower replication.

### acks=all with replication factor 3

```text
Producer --> Leader
               |------> Follower B
               |------> Follower C
Producer <-- ACK after applicable ISR requirements
```

For a conventional ISR-based topic, use:

```properties
# Topic configuration
min.insync.replicas=2

# Producer configuration
acks=all
enable.idempotence=true
```

| Available ISR count | Outcome |
|---:|---|
| 3 | All 3 current ISR members must acknowledge |
| 2 | Both current ISR members must acknowledge |
| 1 | Minimum ISR is not met; write cannot succeed with acks=all |

This assumes ordinary ISR-based semantics; advanced replica eligibility features can change the detailed conditions. With replication factor 1, acks=all only involves the single leader and does not add broker redundancy.

---

## 13. Retries, timeouts and error handling

Transient failures include temporary network disruption and partition leadership changes. The producer can retry eligible requests within configured limits.

```text
Send -> Transient error -> Backoff -> Retry
           |                            |
           |                            +--> Success -> Complete future
           |
           +--> Deadline/non-retryable failure -> Report failure
```

### Important timeout and retry properties

| Property | Meaning |
|---|---|
| retries | Maximum applicable retry count |
| retry.backoff.ms | Base delay between applicable retries |
| delivery.timeout.ms | Upper bound for reporting delivery success/failure after send returns, including batching and retries |
| request.timeout.ms | Time to wait for a request response before applicable retry/failure |
| max.block.ms | Bound on metadata/buffer blocking in send and certain other operations |
| max.in.flight.requests.per.connection | Maximum unacknowledged requests on a connection |

An appropriate delivery timeout must not be lower than request.timeout.ms plus linger.ms. Modern producers commonly rely on the configured delivery timeout to constrain retry duration instead of using a small retry count.

Example:

```properties
delivery.timeout.ms=120000
request.timeout.ms=30000
linger.ms=5
max.block.ms=60000
```

The application can set a shorter timeout when waiting on the future. A caller's wait timing out does not necessarily mean the producer cancelled the record or that the broker never stored it.

### Retryable vs non-retryable

| Failure | Typical response |
|---|---|
| Temporary leader unavailability | Refresh metadata and let client retry |
| Temporary network disruption | Retry within delivery budget |
| Serialization failure | Correct payload or serializer |
| Authorization failure | Correct credentials/permissions |
| Record too large | Review payload and relevant size settings |
| Persistent timeout | Investigate infrastructure and ambiguous delivery |

Never retry every application failure blindly. If a result is uncertain, publishing the same business event again may produce duplicates even when producer-level idempotence is enabled.

---

## 14. Idempotent producer

Idempotent production helps prevent duplicate Kafka writes caused by retries of the same producer send.

### Duplicate scenario without idempotence

```text
1. Producer sends Record A.
2. Broker appends Record A.
3. ACK is lost due to network disruption.
4. Producer retries Record A.
5. Broker may append Record A again.
```

### With idempotence

The producer and broker coordinate producer identity and batch sequence information. This allows the broker to recognize duplicate retries in the applicable producer session.

```properties
enable.idempotence=true
acks=all
max.in.flight.requests.per.connection=5
# Leave retries at a compatible positive value/default
```

Compatible settings require acks=all, positive retries and no more than five in-flight requests per connection. Modern Kafka clients commonly enable idempotence by default if there are no conflicting configurations.

### Limits of idempotence

- Calling send twice with the same event does not automatically deduplicate two independent sends.
- Republishing an event after a producer restart may create another event.
- It does not ensure all downstream database operations, emails or payment calls occur exactly once.
- Use stable event IDs and consumer-side idempotency for business effects.

| Producer retry deduplication | Business idempotency |
|---|---|
| Kafka producer protocol feature | Application-level business rule |
| Addresses repeated attempts of a send | Addresses repeated logical events |
| Works within defined producer guarantees | Often requires a unique constraint or processed-event store |

---

## 15. Kafka transactions and transactional outbox

### 15.1 Kafka transactions

Kafka producer transactions allow records across Kafka partitions/topics to be committed or aborted as a unit in supported workflows. A transactional read-process-write workflow can include consumer offsets in the transaction.

Consumers configured with `isolation.level=read_committed` avoid reading aborted transactional records.

Conceptual flow:

```text
beginTransaction
     |
produce records / optionally include consumer offsets
     |
commitTransaction or abortTransaction
```

Kafka transactions require correct transactional ID management, producer lifecycle and failure handling. They are not necessary for every producer.

### 15.2 Database + Kafka dual-write problem

```text
Save order to database  -> succeeds
Publish OrderCreated    -> fails
```

The order exists but downstream services may never receive the event.

Reversing the order of these operations creates another possible inconsistency: an event might describe a database action that ultimately fails.

### 15.3 Transactional outbox

```text
       Single database transaction
      +----------------------------+
      | Insert/update order        |
      | Insert outbox event        |
      +----------------------------+
                    |
              Relay / CDC
                    |
                    v
                Kafka topic
```

A relay publishes the committed outbox event to Kafka. It retries safely according to its design, and consumers use idempotency to handle duplicate deliveries.

Kafka transactions alone do not automatically make an arbitrary database operation and Kafka publication atomic.

---

## 16. Important producer configuration properties

| Property | Purpose |
|---|---|
| bootstrap.servers | Initial cluster discovery addresses |
| key.serializer | Key encoding |
| value.serializer | Value encoding |
| acks | Acknowledgement requirement |
| enable.idempotence | Producer retry deduplication |
| retries | Retry count for eligible failures |
| delivery.timeout.ms | Overall delivery time budget |
| request.timeout.ms | Request-response waiting time |
| max.block.ms | Metadata/buffer blocking budget |
| max.in.flight.requests.per.connection | Concurrent unacknowledged requests |
| batch.size | Per-partition batching size |
| linger.ms | Optional batching delay |
| compression.type | Record-batch compression |
| buffer.memory | Approximate producer buffering capacity |
| max.request.size | Request/record batch size constraint |
| client.id | Client identifier for monitoring |
| transactional.id | Enables and identifies a transactional producer |
| security.protocol | Network security protocol |
| sasl.mechanism | Authentication mechanism where SASL is used |

### Reliability-oriented starting example

```properties
bootstrap.servers=localhost:9092,localhost:9093,localhost:9094
key.serializer=org.apache.kafka.common.serialization.StringSerializer
value.serializer=org.apache.kafka.common.serialization.StringSerializer
acks=all
enable.idempotence=true
max.in.flight.requests.per.connection=5
delivery.timeout.ms=120000
request.timeout.ms=30000
linger.ms=5
compression.type=lz4
client.id=order-service-producer
```

This assumes reachable brokers and an appropriately replicated topic. For real deployments, add suitable TLS/authentication/authorization configuration without placing secrets in source code.

---

## 17. Native Java Kafka producer

### Dependency

Use the Apache Kafka Java client dependency with a version managed by your project or selected for compatibility.

```xml
<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-clients</artifactId>
    <!-- Provide a compatible version if not dependency-managed -->
</dependency>
```

### Example

```java
import java.util.Properties;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringSerializer;

public class ProducerDemo {
    public static void main(String[] args) {
        Properties props = new Properties();

        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
                StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
                StringSerializer.class.getName());
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);

        try (KafkaProducer<String, String> producer =
                     new KafkaProducer<>(props)) {
            ProducerRecord<String, String> record =
                    new ProducerRecord<>("orders", "101",
                            "{\"orderId\":101,\"eventType\":\"OrderCreated\"}");

            producer.send(record, (metadata, exception) -> {
                if (exception != null) {
                    System.err.println("Send failed: " + exception.getMessage());
                } else {
                    System.out.printf("Topic=%s Partition=%d Offset=%d%n",
                            metadata.topic(), metadata.partition(), metadata.offset());
                }
            });

            producer.flush();
        }
    }
}
```

Assumes a running Kafka broker and an existing orders topic. The example closes the producer after the demonstration. A long-running service should normally reuse its managed producer across many requests.

---

## 18. Spring Boot Kafka producer demo

### Objective

Create a simple REST endpoint that accepts an order event, serializes it into JSON, publishes it to Kafka and returns the Kafka write result asynchronously.

This demo publishes an event only; it is not a complete order persistence or payment application.

### Project structure

```text
kafka-producer-demo/
  pom.xml
  src/main/java/com/example/kafka/
    KafkaProducerApplication.java
    OrderCreated.java
    KafkaTopicConfig.java
    OrderProducer.java
    OrderController.java
  src/main/resources/
    application.yml
```

### pom.xml (Spring Boot 3.3.5 / Java 17)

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
    <artifactId>kafka-producer-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <properties>
        <java.version>17</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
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

The version is a teaching choice consistent with Spring Kafka 3.x's JsonSerializer API, not a recommendation to deploy an old release in production. Select a supported, patched version in actual projects and adapt serializer classes if migrating to newer Spring Kafka versions.

### application.yml

```yaml
server:
  port: 8080

spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      properties:
        enable.idempotence: true
        delivery.timeout.ms: 120000
        request.timeout.ms: 30000
        spring.json.add.type.headers: false
```

Disabling Spring-specific JSON type headers keeps this example's JSON event format independent of the producer's Java class name. Consumers should configure their own target type or read the JSON as text.

### Main class

```java
package com.example.kafka;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class KafkaProducerApplication {
    public static void main(String[] args) {
        SpringApplication.run(KafkaProducerApplication.class, args);
    }
}
```

### Event class

```java
package com.example.kafka;

import java.math.BigDecimal;

public record OrderCreated(
        String eventId,
        long orderId,
        String product,
        BigDecimal amount,
        String currency) {}
```

### Topic configuration

```java
package com.example.kafka;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaTopicConfig {
    @Bean
    NewTopic ordersTopic() {
        return TopicBuilder.name("orders")
                .partitions(3)
                .replicas(1)
                .build();
    }
}
```

This is intended for a one-broker lab. A multi-broker durability demonstration can use RF 3 and minimum ISR 2, but creating a topic with a different configuration does not automatically change all settings of an existing topic.

### Producer service

```java
package com.example.kafka;

import java.util.concurrent.CompletableFuture;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.SendResult;
import org.springframework.stereotype.Service;

@Service
public class OrderProducer {

    private final KafkaTemplate<String, OrderCreated> kafkaTemplate;

    public OrderProducer(KafkaTemplate<String, OrderCreated> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public CompletableFuture<SendResult<String, OrderCreated>>
            sendOrder(OrderCreated order) {

        return kafkaTemplate.send(
                "orders",
                String.valueOf(order.orderId()),
                order
        );
    }
}
```

### REST Controller

```java
package com.example.kafka;

import java.util.Map;
import java.util.concurrent.CompletableFuture;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderProducer orderProducer;

    public OrderController(OrderProducer orderProducer) {
        this.orderProducer = orderProducer;
    }

    @PostMapping("/publish")
    public CompletableFuture<Map<String, Object>> publish(
            @RequestBody OrderCreated event) {

        return orderProducer.sendOrder(event)
                .thenApply(result -> Map.<String, Object>of(
                        "status", "PUBLISHED",
                        "topic", result.getRecordMetadata().topic(),
                        "partition", result.getRecordMetadata().partition(),
                        "offset", result.getRecordMetadata().offset()
                ));
    }
}
```

The endpoint returns success only after the send future succeeds. Exceptional sends propagate as request failures rather than being reported as published. Production APIs should add input validation, authentication, structured error responses, timeout handling and retry/idempotency policies.

### Run and test

Start a Kafka broker at localhost:9092, then run the application from the project directory.

```bash
mvn spring-boot:run
```

```bash
curl -X POST http://localhost:8080/orders/publish \\
  -H "Content-Type: application/json" \\
  -d '{"eventId":"evt-1001","orderId":101,"product":"Laptop","amount":75000,"currency":"INR"}'
```

Illustrative response:

```json
{
  "status": "PUBLISHED",
  "topic": "orders",
  "partition": 1,
  "offset": 0
}
```

Actual partition and offset depend on broker and topic state.

Verify in a separate terminal:

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic orders --from-beginning --property print.key=true
```

The example source is included as study material, not as a separate packaged project. It has not been built or run against a live Kafka broker during document preparation.

---

## 19. Synchronous vs asynchronous sending

### Asynchronous send

```java
kafkaTemplate.send("orders", "101", order)
    .whenComplete((result, error) -> {
        if (error != null) {
            System.err.println("Send failed: " + error.getMessage());
        } else {
            System.out.println("Offset: " +
                    result.getRecordMetadata().offset());
        }
    });
```

The application does not need to block its calling thread until broker acknowledgement. The callback must handle both outcomes. Avoid slow, blocking operations in producer completion callbacks; offload them if necessary.

### Synchronous wait

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.TimeoutException;

try {
    var result = kafkaTemplate.send("orders", "101", order)
            .get(10, TimeUnit.SECONDS);
    System.out.println(result.getRecordMetadata().offset());
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    throw new IllegalStateException("Interrupted while awaiting Kafka", e);
} catch (ExecutionException | TimeoutException e) {
    throw new IllegalStateException("Publish failed or outcome uncertain", e);
}
```

A wait timeout does not cancel delivery automatically. Handle an uncertain result without blindly creating a new event.

| Asynchronous | Synchronous waiting |
|---|---|
| Caller can continue or compose the future | Caller waits for completion |
| Better concurrency for many sends | Simple sequential flows |
| Requires completion/error handling | Requires bounded wait and error handling |
| Can benefit from batching | Waiting after every record can limit batching |

Calling send and ignoring the result is not a reliable fire-and-forget design for important events.

---

## 20. Kafka producer CLI exercise

Prerequisite: running Kafka instance and Kafka binary scripts available. Use a separate topic for this lab.

### Create topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic producer-lab --partitions 3 --replication-factor 1
```

### Send keyed events

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \\
  --topic producer-lab --producer-property acks=all \\
  --property parse.key=true --property key.separator=:
```

Enter each line separately:

```text
101:{"eventType":"OrderCreated","orderId":101}
102:{"eventType":"OrderCreated","orderId":102}
101:{"eventType":"OrderUpdated","orderId":101}
```

### Read and inspect

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic producer-lab --from-beginning \\
  --property print.key=true --property print.partition=true \\
  --property print.offset=true
```

Observe the partition and offsets for the two events with key 101.

### Describe topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --describe --topic producer-lab
```

Identify leaders and replicas. In a one-broker lab, all partition leaders are on the single broker. RF 1 is not suitable for demonstrating failover.

---

## 21. Failure scenarios and troubleshooting

| Scenario | Effect | Action |
|---|---|---|
| Broker temporarily unavailable | Delivery retries or timeout | Check network and broker status |
| Partition leader changed | Stale metadata | Client refreshes metadata and retries when eligible |
| Serialization exception | Record cannot be encoded | Correct data type and serializer |
| Authorization failure | Write rejected | Check principal and topic permissions |
| Record too large | Request/record rejected | Review payload and client/broker/topic limits |
| NotEnoughReplicas | ISR below required minimum | Restore replicas or review approved configuration |
| Buffer exhaustion | send may block or fail | Inspect throughput, broker health and buffering |
| Caller timeout | Final delivery may be uncertain | Check completion and use event-level idempotency |
| Uneven partition load | Hot keys, skewed throughput | Review keys and partition distribution |

### Troubleshooting sequence

1. Verify broker connectivity using reachable bootstrap addresses.
2. Describe the topic and inspect current leader/ISR.
3. Verify topic name, permissions and serializer types.
4. Review producer exceptions and client metrics.
5. Check broker disk, CPU, network and request latency.
6. Check whether timeouts, retry configuration or large payloads explain the issue.
7. Confirm the actual event outcome before manual republishing.

---

## 22. Producer vs broker vs consumer

| Component | Main responsibility | Example |
|---|---|---|
| Producer | Publishes events to Kafka | Order service |
| Broker | Stores partition logs and handles Kafka requests | Kafka server |
| Consumer | Fetches and processes events | Payment service |

```text
Producer creates/sends -> Broker stores/replicates -> Consumer reads/processes
```

A producer acknowledgement does not represent a consumer's acknowledgement or offset commit.

---

## 23. Complete microservices use case

```text
Customer places order
         |
Order Service validates request
         |
Order DB + Outbox (same transaction)
         |
Outbox relay publishes OrderCreated
         |
Kafka producer serializes and uses orderId key
         |
Partition leader stores/replicates event
         |
      orders topic
  +------+--------+---------+
  v               v         v
Payment       Inventory   Analytics
Consumer      Consumer    Consumer
  |               |
payment result   stock result
  |               |
  +-------+-------+
          v
     Order workflow
```

Each independent service uses its own consumer group. Payment and inventory outcomes can be published back into Kafka. The order workflow handles failures and compensation rather than treating publication success as completed payment.

---

## 24. Production best practices and monitoring

### Best practices

- Reuse producer instances instead of opening one per record.
- Choose a stable meaningful key for related events.
- Enable appropriate durability and idempotence settings.
- Use replication across independent failure domains.
- Handle all send outcomes and immediate exceptions.
- Use a transactional outbox for reliable database-to-Kafka publication.
- Keep events appropriately sized; use object references for large files.
- Establish event schema evolution and compatibility rules.
- Secure broker connectivity and restrict write privileges.
- Use bounded waits, backpressure and graceful shutdown.
- Tune batching and compression using observed workloads.

### Key producer metrics

| Metric | Meaning |
|---|---|
| record-send-rate | Publication rate |
| record-error-rate | Failed record rate |
| record-retry-rate | Retry activity |
| request-latency-avg / max | Broker request latency |
| record-queue-time-avg | Time waiting in producer accumulator |
| batch-size-avg | Average batch size |
| buffer-available-bytes | Remaining buffer capacity |
| outgoing-byte-rate | Network bytes sent |

Metric names and tags may differ across versions and monitoring integrations. Correlate producer metrics with broker health, ISR, request latency and downstream consumer lag.

---

## 25. Interview questions and answers

**1. What is a Kafka producer?**  
A client that publishes records to Kafka topics.

**2. What fields are present in ProducerRecord?**  
Topic, optional partition, optional timestamp, key, value and optional headers.

**3. Why is serialization needed?**  
Kafka transports and stores keys and values as bytes.

**4. How is the partition selected?**  
An explicit partition takes precedence; otherwise configured/default partitioning selects it, typically using the key when applicable.

**5. What if no key is provided?**  
The configured/default strategy selects a partition; modern behavior is not necessarily round-robin per record.

**6. Why use an order ID as the key?**  
It helps route events for one order consistently to a partition under stable partitioning.

**7. Does Kafka guarantee global ordering?**  
No. Ordering is per partition.

**8. What happens when partition count increases?**  
Future keyed records may map to different partitions.

**9. Why does Kafka batch records?**  
To reduce network and per-record overhead and improve throughput.

**10. What is linger.ms?**  
A configurable opportunity for an underfilled batch to collect additional records.

**11. What is bootstrap.servers?**  
Initial broker addresses used to discover Kafka metadata.

**12. Does a producer send each event to every replica?**  
No. It sends to the partition leader; followers replicate from the leader.

**13. Who assigns the record offset?**  
Kafka's partition log on the broker.

**14. What is acks=0?**  
The producer does not wait for a broker acknowledgement.

**15. What is acks=1?**  
A write acknowledgement from the partition leader.

**16. What is acks=all?**  
Acknowledgement after applicable in-sync replica conditions are satisfied.

**17. Why use min.insync.replicas=2 with RF 3?**  
It requires sufficient replica availability for applicable acks=all writes.

**18. What is an idempotent producer?**  
A producer using protocol-level duplicate prevention for retries of the same send.

**19. Does idempotence prevent two independent sends of the same event?**  
No. Application-level deduplication is needed.

**20. What is delivery.timeout.ms?**  
The delivery completion time budget after send returns, including retries and batching.

**21. Is Kafka producer send synchronous by default?**  
The send is normally asynchronous, though initial metadata or buffer acquisition may block.

**22. What is KafkaTemplate?**  
A Spring Kafka abstraction providing convenient producer operations and completion handling.

**23. Can application wait timeout prove a record wasn't written?**  
No. The delivery may still complete or already have occurred.

**24. Why use a transactional outbox?**  
To reliably record the pending event in the same database transaction as its business update.

**25. Does producer send success mean consumers processed the event?**  
No. It indicates the configured producer write condition, not downstream business completion.

**26. Is KafkaProducer thread-safe?**  
Yes. A shared producer is generally preferred to creating one per send.

**27. What is max.in.flight.requests.per.connection?**  
The maximum number of unacknowledged requests allowed on a connection.

**28. Which settings are compatible with idempotence?**  
acks=all, positive retries and no more than five in-flight requests per connection.

**29. Why can a message key cause a hot partition?**  
A heavily used key may route disproportionate traffic to a single partition.

**30. What should happen when a serialization failure occurs?**  
Correct the payload or serializer rather than endlessly retrying the invalid record.

---

## 26. Quick revision and classroom exercises

### Memory diagram

```text
Create ProducerRecord
        |
Serialize key and value
        |
Select partition
        |
Accumulate batches
        |
Discover / route to leader broker
        |
Send produce request
        |
Broker appends and replicates
        |
Acknowledgement / retry / failure
        |
Complete future
```

### Exercise 1 — Keys and ordering

Publish five events using two order IDs. Inspect the partition and offset of each event and explain why keys can help retain related-event ordering.

### Exercise 2 — Configuration

For a three-broker cluster with RF 3 and min ISR 2, choose acks=all and enable idempotence. Explain the result when the ISR drops to one replica.

**Answer:** The configured minimum ISR is not satisfied, so an acks=all write cannot succeed.

### Exercise 3 — Batching

Compare individual synchronous waits with asynchronous sends in a controlled lab. Measure throughput and latency rather than assuming a fixed performance improvement.

### Exercise 4 — Duplicate publication

Explain the difference between an automatic producer retry and an application invoking send twice for the same event.

**Answer:** The idempotent producer handles eligible retry duplicates, but the independent application sends require business-level duplicate prevention.

### Exercise 5 — Microservice reliability

Draw an order database/outbox transaction and explain what happens if the relay cannot reach Kafka for ten minutes.

**Answer:** The committed outbox event can remain pending until publication succeeds, subject to relay retention/retry design. The consumer should still tolerate duplicate event delivery.

### Interview-ready definition

A Kafka producer is a client that publishes records to Kafka topics by serializing the data, selecting the target partition, batching records, routing requests to partition leaders and handling acknowledgement, retries and delivery outcomes.

---

## Official references

- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Kafka producer configuration (4.0): https://kafka.apache.org/40/configuration/producer-configs/
- Kafka quickstart: https://kafka.apache.org/quickstart/
- Spring Kafka 3.x reference: https://docs.spring.io/spring-kafka/docs/3.0.x/reference/html/
- Spring Kafka sending messages: https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html

Always check the documentation matching the deployed Kafka client and Spring Boot versions. Defaults and APIs can change.

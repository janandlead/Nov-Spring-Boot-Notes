# Kafka Topic — Complete Detailed Notes

**Module 05 | Topics, Partitions, Offsets, Replication, Retention, Compaction and Topic Management**

> Expanded from the supplied `5_Kafka_Topic_Detailed_Notes.docx`. This module continues the Kafka training series after Kafka Cluster, Broker, Producer and Consumer. Examples use conventional Kafka topics and consumer groups, with Spring Boot 3.3.5 / Spring Kafka 3.x as a classroom reference.

## Table of Contents

1. Introduction to Kafka topics
2. Real-time business example
3. Where are topics stored?
4. Topic and partition relationship
5. Why topics need partitions
6. Producer-to-topic execution flow
7. Message keys and partition selection
8. Ordering guarantees
9. Offsets
10. Append-only logs and log segments
11. Reading topics and consumer groups
12. Replication, leaders, followers and ISR
13. Distribution across brokers
14. Retention policies
15. Log compaction and tombstones
16. Cleanup policy comparison
17. Topic configuration and naming conventions
18. Topic creation and management commands
19. Topic partition scaling and key remapping
20. Spring Boot topic management
21. Real-time microservices architecture
22. Topic sizing and capacity planning
23. Comparison tables
24. Production best practices and troubleshooting
25. Interview questions and answers
26. Quick revision and exercises

---

## 1. Introduction to Kafka topics

A **Kafka Topic** is a named logical stream that organizes related events. Producers publish records to a topic, and consumers read records from its partitions.

```text
Producer                      Kafka                        Consumer
+-------------+          +---------------+             +-------------+
| Order API   | -------> | Topic: orders | ----------> | Payment API |
+-------------+          +---------------+             +-------------+
```

### Examples

| Business domain | Topic name | Example event |
|---|---|---|
| E-commerce orders | orders | OrderCreated |
| Payment processing | payments | PaymentCompleted |
| Inventory | inventory-events | StockReserved |
| Customer profiles | customers | CustomerUpdated |
| Notifications | notifications | NotificationRequested |
| Device telemetry | sensor-readings | TemperatureMeasured |

A topic is a logical entity, not a separate server, process or physical queue file. A topic contains one or more partitions that hold its actual record logs.

### Simple analogy

Think of Kafka as a library network:

- A topic is the category of books, such as orders.
- A partition is one shelf or section in the category.
- A broker is a building storing shelf data.
- An offset identifies a position within a shelf.
- A consumer group tracks its reading progress.

Unlike an ordinary loan, multiple independent groups can read the same retained Kafka record.

---

## 2. Real-time business example

Suppose a customer orders a laptop. The Order Service publishes an event to the orders topic.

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

Record key: `101` (order ID).

```text
                  orders topic
Order Service --------->|
                        |-------> Payment Service
                        |-------> Inventory Service
                        +-------> Notification Service
```

These services use separate consumer groups when each must receive the event. The OrderCreated event does not itself confirm payment or stock reservation.

A topic can contain multiple compatible event types, or events can be separated into different topics when their ownership, retention, security, ordering and consumption requirements differ.

---

## 3. Where are topics stored?

Topics are divided into partitions, and partition replicas are physically stored on Kafka brokers.

```text
Topic: orders
   |
   +-- Partition 0 --> Broker 1 (leader)
   +-- Partition 1 --> Broker 2 (leader)
   +-- Partition 2 --> Broker 3 (leader)
```

This diagram shows only leaders. If replication is enabled, each partition also has follower replicas on other brokers.

A broker can store replicas from many topics.

```text
Broker 1
  +-- orders-0
  +-- payments-1
  +-- customers-2
```

A topic is not stored entirely on every broker unless its replication and assignment happen to place copies of every partition there.

---

## 4. Topic and partition relationship

Every topic has at least one partition. Each partition is an independent, ordered log.

```text
                           Topic: orders
              +----------------+----------------+
              |                |                |
              v                v                v
         Partition 0      Partition 1      Partition 2
         [A] -> [D]       [B] -> [E]       [C] -> [F]
```

The topic has six logical records in the example, distributed across three partitions. Offsets and ordering are specific to each partition.

### Topic-level vs partition-level concepts

| Topic | Partition |
|---|---|
| Identifies related event stream | Stores an ordered subset of records |
| Has topic-level settings | Has its own log and offset sequence |
| Can contain many partitions | Has one leader at a time when available |
| Can be subscribed to by groups | Can be assigned to a consumer |

---

## 5. Why topics need partitions

### Scalability

Partition leaders and replicas may be distributed across brokers, reducing the need for all traffic to use one server.

### Parallel processing

```text
orders / P0 --> Consumer 1
orders / P1 --> Consumer 2
orders / P2 --> Consumer 3
```

One conventional consumer group can have three partition owners actively processing this three-partition topic.

### Higher throughput

Producers can write to different partitions and consumers can fetch them in parallel. Actual throughput depends on disks, CPU, network, record size, batching, replication and workload distribution.

### Distributed storage

A topic can grow beyond the storage capacity of one broker by distributing multiple partitions. Each ordinary partition replica still needs storage capacity on its assigned broker.

### Trade-offs

More partitions increase potential concurrency but also increase metadata, files, replication work, consumer group assignments and recovery overhead. Avoid creating unnecessary partitions just because more is possible.

---

## 6. Producer-to-topic execution flow

```text
Business event
     |
Create ProducerRecord(topic, key, value)
     |
Serialize and select partition
     |
Discover current leader from metadata
     |
Send record to leader
     |
Append to partition log
     |
Follower replication (if configured)
     |
Producer acknowledgement
```

The producer targets a partition leader, not every replica. The Kafka broker assigns offsets. Consumer business processing happens separately.

Example:

```java
kafkaTemplate.send("orders", "101", orderEvent);
```

- Topic name: orders.
- Key: 101.
- Value: orderEvent, serialized according to producer configuration.

The producer discovers the actual broker addresses using bootstrap servers, then routes to the appropriate partition leader.

---

## 7. Message keys and partition selection

A producer can provide a key, omit it, or explicitly specify a partition.

### Keyed records

```text
Key ORD-101 --> partitioning --> P1
Key ORD-101 --> partitioning --> P1
Key ORD-102 --> partitioning --> P0
```

The partition numbers are illustrative. Under stable keyed partitioning, the same serialized key normally selects the same partition.

Conceptual formula:

```text
partition = positive_hash(key_bytes) % partition_count
```

The exact hash/selection algorithm depends on the Kafka client and configured partitioning behavior.

### Key selection examples

| Topic | Suggested key | Benefit |
|---|---|---|
| orders | orderId | Order-related event affinity |
| customers | customerId | Customer-related event affinity |
| inventory-events | productId | Product-level grouping |
| payments | transactionId or orderId | Choose based on required ordering |
| device-telemetry | deviceId | Per-device grouping |

### No key and explicit partition

With no key, the configured producer strategy distributes records; modern defaults can use sticky/adaptive batching rather than per-record round-robin.

Explicit partition selection bypasses ordinary key-based routing.

```java
kafkaTemplate.send("orders", 2, "101", orderEvent);
```

The chosen partition must exist.

### Hot keys

A single high-volume key can concentrate traffic on one partition. For example, using country code as the key when most users belong to one country may cause severe imbalance. Choose a key with appropriate cardinality while preserving required business ordering.

---

## 8. Ordering guarantees

Kafka preserves the order of records within an individual partition.

```text
Partition 0:
Offset 0 -> OrderCreated
Offset 1 -> PaymentCompleted
Offset 2 -> OrderPacked
Offset 3 -> OrderShipped
```

Across multiple partitions, Kafka does not establish one automatic global order.

Related events must use compatible routing, and producing applications must issue them in the intended sequence. Multiple concurrent publishers or consumer worker threads can change application-level processing order.

### Single partition vs multiple partitions

| Single partition | Multiple partitions |
|---|---|
| One ordered topic log | Independent ordered logs |
| One active consumer owner per conventional group | More potential consumer parallelism |
| Limited partition write/read capacity | Distributed traffic possible |

If global ordering is essential, a single partition may be appropriate, but consider the throughput trade-off. Often per-entity ordering is enough.

---

## 9. Offsets

Offsets identify record positions within a partition.

```text
orders-0:
  0 -> Order101
  1 -> Order102
  2 -> Order103

orders-1:
  0 -> Order201
  1 -> Order202
```

Offset 1 in orders-0 is different from offset 1 in orders-1.

### Important offset definitions

| Term | Meaning |
|---|---|
| Record offset | Position of a record |
| Log-start offset | Earliest available position |
| Log-end offset | Position after the last appended record |
| Consumer position | Next position to read |
| Committed offset | Group's saved next position |

If a consumer has processed offsets 0, 1 and 2, it normally commits 3.

Offsets can have gaps after compaction or other log operations. They are not renumbered when older records are cleaned up.

---

## 10. Append-only logs and log segments

Kafka partitions are append-oriented logs. New records are appended instead of routinely updating existing records in place.

```text
Offset 0 -> Offset 1 -> Offset 2 -> Offset 3 -> NEW RECORD
```

### Segment structure

A partition log is made up of segment files, with new records appended to the active segment.

```text
orders-0
  +-- Segment A: offsets 0 - 999
  +-- Segment B: offsets 1000 - 1999
  +-- Segment C: offsets 2000 onwards (active)
```

Typical files include .log, .index and .timeindex. The index files aid offset and timestamp lookup.

- segment.bytes: size threshold associated with rolling a log segment.
- segment.ms: time threshold associated with rolling a log segment.

Cleanup can operate on eligible segments rather than erasing each record immediately at a retention deadline. Segment rolling affects the timing of ordinary delete-policy cleanup.

Kafka is not a general-purpose relational database. It does not provide arbitrary row updates, SQL joins or CRUD queries over business records.

---

## 11. Reading topics and consumer groups

Consumers subscribe to topics and fetch records from their assigned partitions.

```text
orders topic                 payment-group
   P0 ---------------------> Consumer 1
   P1 ---------------------> Consumer 2
   P2 ---------------------> Consumer 3
```

Within a conventional consumer group, a partition is assigned to at most one consumer at a time.

| Partitions | Consumers in group | Potential outcome |
|---:|---:|---|
| 3 | 1 | One consumer owns three partitions |
| 3 | 2 | One may own two, the other one |
| 3 | 3 | Each owns one |
| 3 | 5 | Two idle for this topic |

### Multiple independent groups

```text
                  orders topic
                 /      |       \\
                v       v        v
           payment   inventory  notification
            group      group      group
```

Different groups track independent offsets. Same group shares work; different groups independently consume retained records.

### Why records remain after consumption

Kafka separates the stored event from a consumer group's read progress. Consuming a record does not delete it. Retention and compaction policies clean up the data independently.

This enables replay, independent consumers and reconstruction of downstream state within the available history.

---

## 12. Replication, leaders, followers and ISR

Replication factor (RF) specifies the total number of copies of each partition, including its leader.

| RF | Total copies | Example use |
|---:|---:|---|
| 1 | 1 | Single-broker classroom environment |
| 2 | 2 | Two or more eligible brokers |
| 3 | 3 | Common starting point for resilient production design |

RF cannot normally exceed the number of eligible brokers for topic creation.

### Leader and followers

```text
                         orders-0
Producer --> Broker 1 (leader)
                   /       \\
         Broker 2           Broker 3
         follower           follower
```

Follower replicas fetch records from the leader. If the leader becomes unavailable, the controller can elect an eligible replica, provided required conditions are met.

### In-sync replicas (ISR)

ISR is the set of replicas considered sufficiently synchronized with the leader.

Example:

```text
Replicas: [1, 2, 3]
Leader:   1
ISR:      [1, 2, 3]
```

If Broker 3 is unavailable or falls behind, the ISR might shrink to [1, 2].

### Durability configuration

```properties
# Topic
min.insync.replicas=2

# Producer
acks=all
enable.idempotence=true
```

Under ordinary ISR-based behavior with RF 3, acks=all requires all current ISR members to acknowledge, and at least two must be in sync. With only one ISR member, the write cannot satisfy the configured minimum. Advanced replica eligibility features may change detailed semantics.

Replication allows recovery from certain broker failures; it does not guarantee zero downtime or replace disaster recovery.

---

## 13. Distribution across brokers

Example: six partitions, three brokers and replication factor 3.

| Partition | Broker 1 | Broker 2 | Broker 3 |
|---|---|---|---|
| P0 | Leader | Follower | Follower |
| P1 | Follower | Leader | Follower |
| P2 | Follower | Follower | Leader |
| P3 | Leader | Follower | Follower |
| P4 | Follower | Leader | Follower |
| P5 | Follower | Follower | Leader |

Number of logical partitions = 6.

Number of partition replicas = 6 × 3 = 18.

Leadership is distributed, but all three brokers host a replica of each partition in this example.

When adding brokers, existing partition replicas may need reassignment or a supported balancing mechanism. Increasing partition count is not the same as redistributing existing replicas or changing replication factor.

---

## 14. Retention policies

Retention determines when stored records become eligible for cleanup. Consumer read progress does not control ordinary topic retention.

### Time-based retention

```properties
cleanup.policy=delete
retention.ms=604800000
```

This is an example of a seven-day time threshold (7 × 24 × 60 × 60 × 1000).

| Duration | Milliseconds |
|---|---:|
| 1 hour | 3600000 |
| 1 day | 86400000 |
| 7 days | 604800000 |
| 30 days | 2592000000 |

Cleanup is asynchronous and segment-based. Records may remain longer than the threshold, and a configured size limit can cause eligible older segments to be removed sooner.

### Size-based retention

```properties
retention.bytes=1073741824
```

This example sets a size threshold of 1 GiB per partition log when delete cleanup is enabled.

For 3 partitions and RF 3, a rough steady-state replicated data estimate at this threshold is 3 × 3 × 1 GiB = 9 GiB, excluding active segment overshoot, indexes, overhead and other data.

### Combined time and size limits

```properties
cleanup.policy=delete
retention.ms=604800000
retention.bytes=1073741824
```

Old segments can become eligible for deletion when time or size-based cleanup conditions are met. It is not necessary for both limits to be exceeded.

### Why retention matters

- A consumer outage can last longer than retained history.
- Short retention reduces replay opportunities.
- Long retention increases storage requirements.
- Audit obligations may require storage outside Kafka.

Never shorten retention on a production topic without reviewing consumer lag, replay and compliance requirements.

---

## 15. Log compaction and tombstones

Log compaction is a cleanup policy for keyed state streams. Over time it removes older values for keys while preserving the latest known value, subject to configured cleanup behavior.

### Example: customer city updates

```text
Before compaction
Offset 0: USER101 -> Bangalore
Offset 1: USER102 -> Mumbai
Offset 2: USER101 -> Hyderabad
Offset 3: USER101 -> Chennai

Example after eligible compaction
Offset 1: USER102 -> Mumbai
Offset 3: USER101 -> Chennai
```

Original offsets are not renumbered. Compaction happens asynchronously; old versions can remain temporarily.

```properties
cleanup.policy=compact
```

Useful for:

- Customer profile state.
- Latest inventory quantities.
- Product catalog prices.
- Application configuration streams.
- Some CDC and state restoration workflows.

Compacted topics require meaningful non-null keys for state records. Compaction is not a complete historical event archive.

### Tombstones

A tombstone is a record with a key and a null value, representing removal of that key in a compacted stream.

```text
USER101 -> Chennai
USER101 -> null   (tombstone)
```

Consumers reconstructing state should remove USER101 when they encounter the tombstone. The cleaner can remove prior values and eventually remove the tombstone under the configured cleanup behavior.

```properties
delete.retention.ms=86400000
```

This example sets a tombstone retention interval of one day for applicable compaction behavior. Readers rebuilding state must account for tombstone removal and compaction timing.

---

## 16. Cleanup policy comparison

| Policy | Purpose | Example |
|---|---|---|
| delete | Remove eligible old segments by time or size | Order event history with a retention window |
| compact | Retain latest keyed state over time | Customer profile state |
| compact,delete | Apply compaction and time/size cleanup | Bounded keyed change stream |

```properties
cleanup.policy=compact,delete
```

With both policies enabled, even the latest record for a key may eventually be removed by delete-policy cleanup. Do not assume that combined cleanup retains state indefinitely.

### Choosing a policy

An order history topic may need every OrderCreated, OrderUpdated and OrderCancelled event for a specified window; delete policy can be appropriate.

A product state topic may only need the latest product values to rebuild a cache; compaction can be appropriate.

For financial audit or legal record preservation, use a separately designed storage and retention architecture; Kafka settings alone are not a compliance guarantee.

---

## 17. Topic configuration and naming conventions

### Important configuration properties

| Property or setting | Purpose |
|---|---|
| Topic name | Logical identifier |
| Partition count | Storage distribution and potential consumption parallelism |
| Replication factor | Copies of each partition |
| min.insync.replicas | Minimum ISR for applicable acks=all writes |
| cleanup.policy | delete, compact or both |
| retention.ms | Time-based deletion threshold |
| retention.bytes | Per-partition size threshold |
| segment.ms | Time-based segment rolling |
| segment.bytes | Size-based segment rolling |
| delete.retention.ms | Tombstone retention for compaction |
| min.compaction.lag.ms | Minimum compaction eligibility lag |
| max.compaction.lag.ms | Upper lag target for making records eligible for compaction |
| max.message.bytes | Topic-level record batch size limit |
| compression.type | Topic-level compression behavior |
| message.timestamp.type | Record timestamp choice |

Partition count and replication factor are creation/assignment parameters, not ordinary topic config overrides. Brokers provide defaults for topic configurations; explicit topic-level overrides can change them.

### Naming conventions

Simple examples:

- orders
- payments
- inventory-events

Domain-based examples:

- ecommerce.order.events
- ecommerce.order.created
- payments.transaction.completed
- inventory.product.state

Use consistent conventions from your organization. Topic names support letters, digits, dots, underscores and hyphens, with Kafka's name length and reserved-name restrictions. Avoid inconsistent mixing of dots and underscores where monitoring names can collide.

### Design questions

- Who owns the topic and schema?
- Who may publish or subscribe?
- What key is needed for ordering?
- How much history must be retained?
- How many partition owners are needed?
- What is the expected throughput and failure tolerance?
- Does it represent event history or current keyed state?

Avoid including private customer identifiers or sensitive payload data in topic names.

---

## 18. Topic creation and management commands

Prerequisites: running Kafka broker at localhost:9092, Kafka binary distribution, and required permissions. The following are isolated classroom lab commands, not production changes.

### 1. Create a topic on one broker

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic topic-lab --partitions 3 --replication-factor 1
```

RF 1 demonstrates partitions but not cross-broker redundancy.

### 2. Create a topic on three eligible brokers

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic topic-lab-replicated --partitions 3 \\
  --replication-factor 3 --config min.insync.replicas=2 \\
  --config retention.ms=604800000
```

### 3. List topics

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

### 4. Describe topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --describe --topic topic-lab
```

Illustrative output:

```text
Topic: topic-lab  PartitionCount: 3  ReplicationFactor: 1
Partition: 0  Leader: 1  Replicas: 1  Isr: 1
Partition: 1  Leader: 1  Replicas: 1  Isr: 1
Partition: 2  Leader: 1  Replicas: 1  Isr: 1
```

Actual broker IDs and assignments can differ.

### 5. Publish keyed records

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \\
  --topic topic-lab --property parse.key=true --property key.separator=:
```

Enter:

```text
101:{"eventType":"OrderCreated","orderId":101}
102:{"eventType":"OrderCreated","orderId":102}
101:{"eventType":"OrderUpdated","orderId":101}
```

### 6. Consume records

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic topic-lab --group topic-training --from-beginning \\
  --property print.key=true --property print.partition=true \\
  --property print.offset=true
```

Observe same-key placement and offsets. Run a different group to demonstrate independent history.

### 7. Inspect topic configuration

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 \\
  --entity-type topics --entity-name topic-lab --describe
```

### 8. Set a topic retention override (lab only)

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 \\
  --entity-type topics --entity-name topic-lab --alter \\
  --add-config retention.ms=86400000
```

This changes time retention to one day. Older eligible segments may be cleaned up.

### 9. Remove the override

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 \\
  --entity-type topics --entity-name topic-lab --alter \\
  --delete-config retention.ms
```

The broker/topic default then applies. This command does not recover records already deleted.

### 10. Create a compacted topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic customer-state-lab --partitions 1 \\
  --replication-factor 1 --config cleanup.policy=compact
```

Send multiple keyed updates; observe that normal consumers can see multiple versions until compaction takes place. Do not expect immediate compaction.

### 11. Delete a disposable lab topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --delete --topic topic-lab
```

Topic deletion is destructive, depends on broker configuration, and can complete asynchronously. Do not run on important or production topics. These commands have not been executed against a live cluster while preparing this document.

---

## 19. Topic partition scaling and key remapping

Partition count affects consumer scaling and data distribution.

```text
Before: orders -> P0 P1 P2
After:  orders -> P0 P1 P2 P3 P4 P5
```

Practice command on a disposable topic before deletion:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --alter --topic topic-lab --partitions 6
```

The partitions argument is the new total, not an increment.

### Important: key remapping

Assume a simplified positive hash value of 10.

| Partition count | Calculation | Partition |
|---:|---|---:|
| 3 | 10 mod 3 | 1 |
| 6 | 10 mod 6 | 4 |

New events with this key may move from P1 to P4, whereas existing events remain on P1. This is a simplified example, not a real Kafka hash computation.

Therefore, a partition expansion can break per-entity ordering assumptions across old and new partitions. Existing data is not automatically rehashed or redistributed to the new partitions.

Kafka does not support directly reducing the number of partitions in an existing topic. A smaller replacement topic requires a carefully planned migration.

Never manually alter Kafka's internal topic partition counts. Changing replication factor is a distinct replica-reassignment operation.

### When increasing partitions helps

- Existing partition owners are saturated.
- Additional consumers can use the new assignments.
- Producer keys distribute traffic appropriately.
- Brokers have sufficient disk, network and CPU capacity.

If one key alone causes a hot partition, adding partitions may not solve that issue.

---

## 20. Spring Boot topic management

### Dependency

The example assumes Spring Boot manages a compatible Spring Kafka 3.x dependency.

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

### Topic configuration class

```java
package com.example.kafka;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaTopicsConfig {

    @Bean
    public NewTopic ordersTopic() {
        return TopicBuilder.name("orders")
                .partitions(3)
                .replicas(1)
                .config("cleanup.policy", "delete")
                .config("retention.ms", "604800000")
                .build();
    }

    @Bean
    public NewTopic customerStateTopic() {
        return TopicBuilder.name("customer-state")
                .partitions(3)
                .replicas(1)
                .config("cleanup.policy", "compact")
                .build();
    }
}
```

These are safe classroom settings for one broker. For a three-broker lab use replicas(3), and consider minimum ISR 2 along with producer acks=all.

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      properties:
        enable.idempotence: true
    consumer:
      group-id: topic-demo
      auto-offset-reset: earliest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
    listener:
      ack-mode: record
```

KafkaAdmin and NewTopic beans can create topics through Spring Boot integration when appropriately configured. Existing topic reconciliation is not an unrestricted update of all properties; changes such as partition count, replication factor and retention must be managed deliberately.

### Producer service

```java
package com.example.kafka;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class TopicProducer {
    private final KafkaTemplate<String, String> kafkaTemplate;

    public TopicProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishOrder(String orderId, String eventJson) {
        kafkaTemplate.send("orders", orderId, eventJson)
                .whenComplete((result, error) -> {
                    if (error != null) {
                        System.err.println("Publish failed: " + error.getMessage());
                    } else {
                        System.out.println("Partition: " +
                                result.getRecordMetadata().partition());
                        System.out.println("Offset: " +
                                result.getRecordMetadata().offset());
                    }
                });
    }

    public void publishCustomerState(String customerId, String stateJson) {
        kafkaTemplate.send("customer-state", customerId, stateJson)
                .whenComplete((result, error) -> {
                    if (error != null) {
                        System.err.println("State publish failed: " + error.getMessage());
                    }
                });
    }
}
```

### Consumer service

```java
package com.example.kafka;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class TopicConsumer {

    @KafkaListener(topics = "orders", groupId = "topic-demo")
    public void consume(ConsumerRecord<String, String> record) {
        System.out.printf("Topic=%s Key=%s Partition=%d Offset=%d Value=%s%n",
                record.topic(), record.key(), record.partition(),
                record.offset(), record.value());
    }
}
```

This demo uses JSON text with StringSerializer/StringDeserializer; unlike Module 03's typed example it does not serialize Java objects directly. Real applications should use appropriate schema, validation and failure handling.

The snippets are study material, not a complete packaged or execution-tested application.

---

## 21. Real-time microservices architecture

```text
Customer -> Order Service / Database
                          |
                    orders topic
                 /        |         \\
           Payment     Inventory    Analytics
               |           |
        payments topic  inventory-events
                 \\        /
                  Order workflow
                         |
               notifications topic
                         |
                  Notification Service
```

A possible topic design:

| Topic | Key | Policy | Event/state purpose |
|---|---|---|---|
| orders | orderId | delete | Order lifecycle events |
| payments | orderId | delete | Payment outcomes |
| inventory-events | productId | delete | Reservations and stock changes |
| customer-state | customerId | compact | Latest customer state |
| notifications | notificationId | delete | Notification requests |

Retention, partitions, replication and ACLs must be chosen for each topic's specific requirements.

For reliable database-to-Kafka publication, use a transactional outbox or equivalent approach. Business effects should be idempotent, and workflows should handle rejected payments and insufficient stock.

---

## 22. Topic sizing and capacity planning

### Throughput example

A topic receives 1,000 events/second, each approximately 1 KiB before compression.

```text
Logical ingress = 1,000 KiB/s
Per day = 1,000 × 86,400 KiB
        ≈ 82.4 GiB/day
```

With seven-day retention and RF 3:

```text
Logical data ≈ 82.4 × 7 ≈ 577 GiB
Replicated data ≈ 577 × 3 ≈ 1,730 GiB
                ≈ 1.69 TiB
```

This is a simplified estimate before compression, indexes, active-segment overshoot, metadata, skew, recovery headroom or other topics. Actual disk requirements need measurement.

### Partition count estimate

Suppose a service can process 500 events/second per partition owner under measured conditions and must process 2,000 events/second. A theoretical minimum is four active partition owners. Add planning headroom and account for key skew and actual broker capacity rather than relying solely on this arithmetic.

### Storage and resource checklist

- Measured average and maximum event size.
- Peak and sustained producer throughput.
- Retention window and cleanup policy.
- Replication factor.
- Number of independent consumer groups.
- Throughput per partition.
- Disk/network/CPU capacity.
- Recovery and balancing headroom.

---

## 23. Comparison tables

### Topic vs partition vs broker

| Concept | Meaning | Example |
|---|---|---|
| Topic | Named logical event stream | orders |
| Partition | Ordered shard of the topic | orders-0 |
| Broker | Individual Kafka server | Broker 1 |
| Replica | Copy of a partition | orders-0 on Broker 2 |
| Offset | Position in a partition | orders-0 offset 42 |

### Topic vs consumer group

| Topic | Consumer group |
|---|---|
| Organizes stored data | Coordinates a workload consuming it |
| Has partition logs | Tracks independent offsets |
| Example: orders | Example: payment-group |

### Kafka topic vs traditional queue pattern

| Kafka topic | Conventional work queue |
|---|---|
| Retains records according to policies | Typically acknowledges/removes handled work, depending on product |
| Independent groups can read retained history | Fan-out/replay depend on queue implementation |
| Ordering per partition | Ordering depends on queue design |
| Stored data separate from group progress | Delivery/acknowledgement model varies |

---

## 24. Production best practices and troubleshooting

### Best practices

- Use consistent domain-based topic names and document ownership.
- Explicitly provision production topics with reviewed configuration.
- Choose partitions based on throughput and consumer parallelism.
- Use stable meaningful keys when per-entity ordering matters.
- Use suitable replication across independent failure domains.
- Choose retention based on replay, recovery and storage needs.
- Apply compaction to appropriate keyed state models.
- Maintain schemas and compatibility practices.
- Enforce producer/consumer ACLs and secure broker communication.
- Avoid oversized records; reference large objects stored elsewhere.
- Monitor lag, ISR, partition sizes, traffic skew and disk utilization.
- Review partition increases and retention changes for downstream impacts.
- Never manually modify internal topic partition counts.

### Monitoring and troubleshooting

| Symptom | Possible cause | First check |
|---|---|---|
| Topic unavailable | No available leader | Partition description and broker status |
| Topic creation rejected | RF exceeds eligible broker count | Cluster broker count |
| Producer write fails | ISR below minimum | Leader, replicas and ISR |
| Old records unavailable | Retention or compaction | Topic config and earliest offsets |
| Consumer cannot scale | Too few partitions | Group assignment |
| Hot partition | Uneven key distribution | Traffic and record rate by partition |
| Disk usage higher than expected | Replication, segments, long retention | Broker log size and topic configuration |
| Unexpected ordering | Cross-partition records or key remapping | Producer keys and partition history |
| Tombstone not cleaned immediately | Compaction eligibility/timing | Cleaner and retention configuration |
| Duplicate event processing | Retry or offset recovery | Business idempotency |

---

## 25. Interview questions and answers

**1. What is a Kafka Topic?** A named logical stream of related records divided into partitions.

**2. Where is a topic physically stored?** Its partition replicas are stored on Kafka brokers.

**3. Why does a topic need partitions?** For distribution, storage scalability, throughput and consumer parallelism.

**4. What is a partition?** An independent ordered log within a topic.

**5. What is an offset?** A position within a particular partition.

**6. Is a topic a server?** No, it is a logical event stream.

**7. What is the purpose of a record key?** It helps route related records consistently under compatible partitioning.

**8. Does Kafka preserve order across an entire multi-partition topic?** No, order is maintained within each partition.

**9. Does Kafka delete each record when a consumer reads it?** No, cleanup policies control record removal.

**10. Can multiple groups read the same topic?** Yes, each group tracks independent progress.

**11. How many active owners can five consumers have for a three-partition topic in one group?** At most three for that topic.

**12. What is replication factor?** The total number of copies of each partition.

**13. What is a partition leader?** The replica coordinating normal writes and reads for the partition.

**14. What is a follower?** A replica that fetches partition data from its leader.

**15. What does ISR mean?** In-sync replicas.

**16. What is min.insync.replicas?** A minimum ISR requirement for applicable acks=all writes.

**17. What is retention.ms?** A time threshold for applicable delete-policy cleanup.

**18. Is retention.bytes a total topic size limit?** No, it applies at the partition log level.

**19. What is log compaction?** A keyed cleanup policy that retains latest values over time.

**20. What is a tombstone?** A keyed record with a null value representing deletion in a compacted stream.

**21. Does log compaction run immediately?** No, it is asynchronous.

**22. Do offsets get renumbered after compaction?** No.

**23. Can cleanup.policy use both delete and compact?** Yes, with both retention and compaction effects.

**24. Can we increase a topic's partition count?** Yes, with careful impact assessment.

**25. Can we directly reduce an existing topic's partition count?** No.

**26. What happens to keyed routing after adding partitions?** Existing keys may map to different partitions for future records.

**27. Will adding brokers automatically redistribute all data?** Not necessarily; replica reassignment or balancing may be needed.

**28. How many replicas exist for six partitions and RF 3?** Eighteen total partition replicas.

**29. What is a hot partition?** One receiving disproportionately high traffic.

**30. What is TopicBuilder in Spring Kafka?** A convenient way to define NewTopic objects.

**31. What is the difference between topic retention and consumer offsets?** Retention controls storage cleanup; offsets record consumer progress.

**32. Is log compaction suitable for complete long-term audit history?** Not generally, because older versions of keys may be removed.

---

## 26. Quick revision and exercises

```text
Topic       = Logical event stream
Partition   = Ordered log; unit of parallelism
Broker      = Stores partition replicas
Key         = Helps select partition
Offset      = Record position within partition
Replica     = Copy of partition
RF          = Total copies of each partition
ISR         = In-sync replicas
Retention   = Data cleanup conditions
Compaction  = Latest keyed state over time
Group       = Independent consumption progress
```

### Exercise 1: Partition and replication calculation

A topic has 8 partitions, RF 3 and 10 consumers in one group.

**Answer:** 24 partition replicas, at most 8 active partition owners and at least 2 idle consumers for that topic.

### Exercise 2: Retention setting

Configure 3-day time-based retention.

**Answer:** retention.ms=259200000, assuming delete cleanup is enabled.

### Exercise 3: State vs history

Choose cleanup policies for order audit history and latest customer configuration.

**Answer:** Delete policy with suitable retention for event history; compact for keyed latest-state storage. Use separate durable audit storage when needed.

### Exercise 4: Key remapping

Explain why a topic with 3 partitions expanding to 6 might no longer place future events for a previously existing key in the same partition.

**Answer:** The mapping algorithm uses partition count; existing records remain in their original partitions, so ordering across the transition needs careful design.

### Exercise 5: Independent consumers

Payment and inventory services both need OrderCreated. Should they share a group?

**Answer:** No. Separate group IDs let both services read the retained event independently.

### Interview-ready definition

A Kafka Topic is a named logical stream of related records divided into partitions for distributed storage, ordering within partitions and parallel processing. Partition replicas are stored across brokers, and independent consumer groups maintain their own processing progress.

---

## Official references

- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Kafka quickstart: https://kafka.apache.org/quickstart/
- Topic configuration (Kafka 4.0): https://kafka.apache.org/40/configuration/topic-configs/
- Basic Kafka operations: https://kafka.apache.org/44/operations/basic-kafka-operations/
- Spring for Apache Kafka: https://docs.spring.io/spring-kafka/reference/

Check the official documentation for your deployed version before changing topic configuration, default settings or cluster resources.

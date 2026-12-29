# Kafka Partitions — Complete Detailed Notes

**Module 06 | Partition Architecture, Keys, Offsets, Ordering, Replication, Consumer Parallelism and Scaling**

> Expanded from the supplied `6_Kafka_Partitions_Detailed_Notes.docx`. This module continues the Kafka training series after Cluster, Broker, Producer, Consumer and Topic. Examples focus on conventional Kafka topics and consumer groups.

## Table of Contents

1. What is a Kafka partition?
2. Why Kafka needs partitions
3. Partition storage and log structure
4. Partitions and offsets
5. Producer execution flow
6. Partition selection using message keys
7. Choosing effective partition keys
8. Records without keys and explicit partition selection
9. Ordering guarantees
10. Partition leaders and followers
11. Partition replication
12. Leader failure and ISR
13. Partitions and consumer groups
14. Consumer parallelism scenarios
15. Partition rebalancing
16. Consumer offsets and recovery
17. Distribution across brokers
18. Throughput and partition sizing
19. Increasing and decreasing partitions
20. Hot partition problem and mitigation
21. Complete partition architecture
22. Real-time microservices use case
23. Kafka CLI practical lab
24. Spring Boot partitioning example
25. Comparison tables
26. Production best practices and troubleshooting
27. Interview questions and answers
28. Quick revision and exercises

---

## 1. What is a Kafka partition?

A **Kafka Partition** is an ordered subdivision of a Kafka topic. Records are appended to partition logs and identified by partition-specific offsets.

Partitions are a core mechanism for distributing storage and enabling parallel reads, writes and consumer processing.

```text
                         Kafka topic: orders
               +----------------+----------------+
               |                |                |
               v                v                v
          Partition 0      Partition 1      Partition 2
          A -> D -> G      B -> E           C -> F
```

A partition is not a broker or consumer. It is a logical shard of a topic that has physical log replicas on brokers.

### Simple analogy

Imagine a supermarket with multiple checkout counters. Customers arrive at different counters and each counter processes its own line. More counters allow simultaneous processing, although the ordering across all counters is not one global queue.

In Kafka, partitions play a similar parallelism role, but their records remain stored for replay and replication according to configuration.

| Concept | Example |
|---|---|
| Topic | orders |
| Partition | orders-0 |
| Offset | 42 within orders-0 |
| Broker | Broker 1 storing orders-0 |
| Record key | ORD-101 |

---

## 2. Why Kafka needs partitions

### Distributed storage

A topic can contain several partitions distributed across brokers. The topic is not limited to storing all its data on one broker, although each individual partition replica requires sufficient local storage.

### Scalability

Partition leaders can be distributed so several brokers serve topic traffic in parallel. Existing placement and traffic distribution matter; adding capacity alone does not automatically balance older replicas.

### Parallel processing

```text
orders / P0 --> Consumer 1
orders / P1 --> Consumer 2
orders / P2 --> Consumer 3
```

In one conventional consumer group, three partitions can support three active partition owners.

### Higher throughput

Producers can send batches to different partition leaders. Consumers can fetch records in parallel. Actual throughput depends on event size, replication settings, resources, key distribution and application processing.

### Availability

Each partition can be replicated to other brokers. Eligible replicas can take over leadership when a leader becomes unavailable.

> Partitioning distributes a topic; replication copies its partitions. These are different mechanisms.

---

## 3. Partition storage and log structure

A partition is an **append-oriented log**. Kafka normally appends new records rather than modifying older records in place.

```text
orders-0
  [Offset 0] -> [Offset 1] -> [Offset 2] -> [New record]
```

Example record:

```json
{
  "eventId": "evt-1001",
  "eventType": "OrderCreated",
  "orderId": "ORD-101",
  "product": "Laptop",
  "amount": 75000,
  "currency": "INR"
}
```

A record can contain a key, value, timestamp and optional headers. Kafka assigns its offset when the record is appended.

### Log segments

Partitions are divided into segment files, with new records appended to an active segment.

```text
orders-0/
  00000000000000000000.log
  00000000000000000000.index
  00000000000000001000.log
  00000000000000001000.index
  ...
```

Typical segments have corresponding offset and timestamp indexes. Segment rolling and cleanup depend on topic/broker settings.

- `segment.bytes` influences segment rolling by size.
- `segment.ms` influences segment rolling by time.
- `retention.ms`, `retention.bytes` and `cleanup.policy` determine applicable cleanup behavior.

Reading records does not delete them. Existing offsets are not renumbered after eligible cleanup or compaction.

---

## 4. Partitions and offsets

Every partition has its own offset sequence.

```text
Partition 0:
Offset 0 -> Order101
Offset 1 -> Order104
Offset 2 -> Order107

Partition 1:
Offset 0 -> Order102
Offset 1 -> Order105
```

Offset 1 in P0 is different from offset 1 in P1. To identify a record position, use the topic, partition and offset together.

### Important offset concepts

| Term | Meaning |
|---|---|
| Record offset | Position of the individual record |
| Log-start offset | Earliest available log position |
| Log-end offset | Position after the last appended record |
| Consumer position | Next position to read |
| Committed offset | Group's saved next position |

Offsets increase as records are appended, but gaps can occur because of compaction or other log behavior.

### Example

A consumer finishes records 0, 1 and 2 in P0. It normally commits offset 3, provided earlier work for that partition is complete.

Another group can still read those retained records independently.

---

## 5. Producer execution flow

```text
Application creates event
         |
ProducerRecord(topic, key, value)
         |
Serialize key and value
         |
Determine destination partition
         |
Locate partition leader using metadata
         |
Send produce request
         |
Broker appends record and assigns offset
         |
Replicate / return applicable acknowledgement
```

Kafka clients discover broker and partition metadata starting with `bootstrap.servers`.

A producer sends a record to the leader of its selected partition. It does not send separate copies to each follower.

The acknowledgement confirms a Kafka write under the producer's acknowledgement configuration, not completion of payment, inventory or other downstream business processing.

---

## 6. Partition selection using message keys

A record key can be used to keep related events together.

```text
ORD-101 -> Producer partitioning -> Partition 1
ORD-101 -> Producer partitioning -> Partition 1
ORD-102 -> Producer partitioning -> Partition 0
```

Partition numbers are illustrative, not calculated from the actual Kafka client hash.

With a stable default keyed partitioning strategy, the same serialized key and partition count normally map to the same partition. Conceptually:

```text
partition = positive_hash(serialized_key) % number_of_partitions
```

Modern Java Kafka's ordinary keyed selection uses hashing, but configuration or custom partitioners can change routing. For example, partitioner.ignore.keys can disable keyed selection in relevant client versions.

### Example: Order lifecycle

```text
Key ORD-101
      |
      v
Partition 1:
OrderCreated -> PaymentCompleted -> OrderPacked -> OrderShipped
```

Keeping all events for the order in the same partition makes partition ordering useful for that order. The publishing applications must still produce the events in a valid business sequence.

---

## 7. Choosing effective partition keys

| Domain | Possible key | Reason |
|---|---|---|
| Order lifecycle | orderId | Group events for one order |
| Customer profile | customerId | Group changes for one customer |
| Account transactions | accountId | Keep account-related events together |
| Device telemetry | deviceId | Preserve per-device progression |
| Inventory | productId or warehouse/product composite | Choose according to stock ownership |
| Payment events | paymentId or orderId | Choose the business ordering boundary |

### Key selection guidelines

- Use the entity identifier whose ordering matters.
- Use a consistent serialized representation across producers.
- Prefer sufficient cardinality and a reasonable traffic distribution.
- Avoid a single constant key for all records.
- Consider high-traffic entities and skew, not just the number of unique keys.

A unique event ID generally spreads events well but may split related events across partitions, breaking entity affinity. Often the event ID is stored in the payload for deduplication and the entity ID is used as the Kafka key.

---

## 8. Records without keys and explicit partition selection

### Without a key

```java
kafkaTemplate.send("orders", eventJson);
```

The configured/default producer partitioning behavior chooses a partition. Modern clients commonly use sticky or adaptive strategies to improve batching. It is inaccurate to say every keyless send is always round-robin.

### Explicit partition

```java
kafkaTemplate.send("orders", 1, "ORD-101", eventJson);
```

The producer explicitly targets partition 1, regardless of its ordinary key-hash result. The partition must exist.

| Approach | Benefits | Trade-offs |
|---|---|---|
| Keyed | Related records stay together under stable routing | Skew possible |
| Keyless | Can distribute unrelated events efficiently | Entity ordering not ensured |
| Explicit partition | Control over routing | Tight coupling to partition layout |
| Custom partitioner | Specialized placement | Additional correctness and maintenance burden |

Default keyed partitioning is normally sufficient for typical microservices.

---

## 9. Ordering guarantees

Kafka preserves order within an individual partition.

```text
Partition 0: A -> C -> E
Partition 1: B -> D -> F
```

There is no automatic global order A -> B -> C -> D -> E -> F across these two partitions.

### What can disturb business ordering?

- Concurrent producers generating related events independently.
- Explicit partition choices or inconsistent keys.
- Partition count changes.
- Producer retries with incompatible ordering settings.
- Consumer parallel processing within a partition and downstream calls.
- Non-blocking retries that defer failed records.

Modern idempotent producer configurations help preserve order across supported retry scenarios. They do not impose a global chronological business order.

### When one partition is suitable

If the application truly requires one global Kafka log order, a single partition may be suitable. This reduces the topic's potential partition-level parallelism and can become a throughput bottleneck.

---

## 10. Partition leaders and followers

Each available partition has a leader replica. Writes are directed to that leader. Normal consumer fetching also uses the leader, although some configurations can support reading from a preferred follower.

```text
orders-0
  Broker 1 -> Leader
  Broker 2 -> Follower
  Broker 3 -> Follower
```

Follower replicas fetch data from the leader. One broker can simultaneously lead one partition and follow another partition.

The controller coordinates partition leadership metadata. The producer and consumer discover current metadata through the cluster.

---

## 11. Partition replication

Replication factor (RF) is the total desired number of replicas per partition, including the leader.

| RF | Number of copies | Typical context |
|---:|---:|---|
| 1 | 1 | Development without replica redundancy |
| 2 | 2 | Two or more eligible brokers |
| 3 | 3 | Common resilient architecture starting point |

### Example: RF 3, three partitions

| Partition | Broker 1 | Broker 2 | Broker 3 |
|---|---|---|---|
| orders-0 | Leader | Follower | Follower |
| orders-1 | Follower | Leader | Follower |
| orders-2 | Follower | Follower | Leader |

Logical partitions = 3.

Total partition replicas = 3 × 3 = 9.

With replication factor 3 and three brokers in this example, each broker hosts a copy of every partition, while leadership is distributed.

RF cannot ordinarily exceed the number of eligible brokers at topic creation.

### Partition count vs replication factor

Increasing partition count changes a topic's logical shards and consumer parallelism. Increasing RF adds copies of existing shards and does not increase the number of active partition owners in a group.

---

## 12. Leader failure and ISR

### Leader failover

```text
Before:
Broker 1 = P0 leader
Broker 2 = P0 follower
Broker 3 = P0 follower

Broker 1 becomes unavailable

After possible election:
Broker 2 = P0 leader
Broker 3 = P0 follower
```

The Kafka controller can elect an eligible replica, clients refresh metadata, and requests can resume. This requires suitable replica state and healthy coordination.

### ISR — In-Sync Replicas

ISR is the set of replicas considered sufficiently caught up to the leader.

```text
Leader: 1
Replicas: [1, 2, 3]
ISR: [1, 2, 3]
```

When Broker 3 falls behind or is unavailable, ISR may become [1, 2]. After it catches up and qualifies, it can rejoin.

### Producer durability

```properties
# Topic setting
min.insync.replicas=2

# Producer settings
acks=all
enable.idempotence=true
```

For conventional ISR-based semantics with RF 3:

| ISR count | acks=all write result |
|---:|---|
| 3 | All three current ISR members must acknowledge |
| 2 | Both current ISR members must acknowledge |
| 1 | Minimum ISR is not met |

Advanced eligibility features may adjust detailed replica behavior depending on Kafka version. Replication and acknowledgements improve durability but do not guarantee uninterrupted service or protection against all correlated failures.

---

## 13. Partitions and consumer groups

A consumer group shares the partition workload among its members.

```text
orders topic                payment-group
P0 -----------------------> Consumer 1
P1 -----------------------> Consumer 2
P2 -----------------------> Consumer 3
```

Within a conventional consumer group, each partition is assigned to at most one member at a time. One consumer can own multiple partitions.

### Different groups

```text
Partition P0 --> payment-group consumer A
             +-> inventory-group consumer B
             +-> analytics-group consumer C
```

The one-owner rule is per group, not across all applications. Each independent group can process the retained records.

---

## 14. Consumer parallelism scenarios

### Scenario A: 6 partitions, 3 consumers

```text
C1 -> P0, P1
C2 -> P2, P3
C3 -> P4, P5
```

This is a possible balanced assignment.

### Scenario B: 3 partitions, 5 consumers

```text
P0 -> C1
P1 -> C2
P2 -> C3
      C4 idle for this topic
      C5 idle for this topic
```

| Partitions | Consumers | Maximum active owners for topic |
|---:|---:|---:|
| 1 | 3 | 1 |
| 3 | 2 | 2 |
| 3 | 3 | 3 |
| 3 | 5 | 3 |
| 6 | 3 | 3 |
| 6 | 6 | 6 |

More consumers than partitions does not improve partition ownership parallelism for that topic. A consumer can still process work from several partitions, and application-level concurrency may exist with careful ordering and offset management.

---

## 15. Partition rebalancing

Rebalancing redistributes a group's partition ownership when group membership or assignment conditions change.

```text
Before:
C1 -> P0, P1
C2 -> P2, P3

C3 joins

Possible assignment after:
C1 -> P0, P3
C2 -> P1
C3 -> P2
```

Actual assignments depend on the group protocol and configured assignment strategy.

Common triggers:

- A consumer joins or leaves.
- A consumer fails.
- A consumer exceeds applicable poll or session timing limits.
- Subscription or topic partition metadata changes.

Classic assignment strategies include range, round-robin, sticky and cooperative sticky. Cooperative approaches can reduce unnecessary partition movements. Newer group protocols can use broker-side assignment.

A rebalance may temporarily interrupt processing. A former owner must not commit progress for work it no longer owns except through supported coordination mechanisms. Idempotency remains important during recovery.

---

## 16. Consumer offsets and recovery

```text
Partition 0:
Offset 0  processed
Offset 1  processed
Offset 2  processed
Offset 3  next
Offset 4  pending
```

Commit offset 3 after successfully processing offsets 0 to 2. Group offsets are maintained separately from the record log.

Example failure:

1. Consumer handles offset 3 and updates its local database.
2. It fails before committing offset 4.
3. Another consumer receives the partition.
4. It may process offset 3 again.

Use idempotent application logic for business-critical effects. Producer idempotence alone does not prevent duplicate consumer side effects.

### Partition-level lag

```text
P0 log-end offset = 1250
P0 group committed offset = 1000
Approximate offset lag = 250
```

Offset lag is an indicator, not always an exact count of readable business records. Gaps, compaction and transaction visibility affect interpretation.

---

## 17. Distribution across brokers

Example: six partitions, three brokers, RF 2.

| Partition | Leader | Follower |
|---|---|---|
| P0 | Broker 1 | Broker 2 |
| P1 | Broker 2 | Broker 3 |
| P2 | Broker 3 | Broker 1 |
| P3 | Broker 1 | Broker 3 |
| P4 | Broker 2 | Broker 1 |
| P5 | Broker 3 | Broker 2 |

Each broker hosts two leaders and two followers in this illustrative assignment. Total replicas = 12.

Equal leader counts do not guarantee equal load. One partition may receive far more traffic than another.

Broker placement, leader distribution, storage use and failure domains all matter. Kafka can require replica reassignment or a configured balancing mechanism when brokers are added. A partition expansion does not automatically redistribute existing records.

---

## 18. Throughput and partition sizing

### Example 1: Consumer throughput

Suppose one partition owner processes 400 events per second under measured balanced conditions. The input rate is 2,000 events per second.

```text
Theoretical minimum active partition owners
= ceil(2000 / 400)
= 5
```

At least five partitions would be required to use five independent active owners. This is only a first estimate: peaks, key skew, processing variance and downstream capacity require headroom.

### Example 2: Storage and replication

A topic has eight partitions with RF 3. Suppose each logical partition contains 5 GiB of data.

```text
Logical data = 8 × 5 GiB = 40 GiB
Replicated data estimate = 40 × 3 = 120 GiB
Total partition replicas = 8 × 3 = 24
```

Indexes, overhead, retention segment boundaries and recovery headroom add storage requirements. Compression can reduce actual stored bytes.

### What determines partition count?

- Sustained and peak producer throughput.
- Consumer processing speed.
- Desired group concurrency.
- Broker CPU, memory, disk and network.
- Average/maximum record size.
- Replication factor and availability goals.
- Key skew, ordering and future growth.
- Metadata, file and recovery overhead.

### Why not create too many partitions?

More partitions can increase:

- Controller metadata and coordination work.
- Log directories, segments, indexes and file handles.
- Broker replication and leadership management.
- Consumer assignment/rebalancing overhead.
- Producer buffers and recovery complexity.

There is no universal partition count appropriate to every Kafka topic.

---

## 19. Increasing and decreasing partitions

Kafka supports increasing a topic's partition count.

```text
Before: P0 P1 P2
After:  P0 P1 P2 P3 P4 P5
```

Example command:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --alter --topic partitions-lab --partitions 6
```

The argument represents the new total, not the number to add.

### Key remapping

Suppose a simplified positive hash of 10 is used.

| Partition count | Hash modulo calculation | Result |
|---:|---|---:|
| 3 | 10 mod 3 | 1 |
| 6 | 10 mod 6 | 4 |

New events for a key may be routed to P4 while its earlier events remain in P1. Kafka does not automatically rehash or move historical records when new partitions are added.

This is an important risk for per-key ordering.

### Consumer offset reset concern

New partitions initially have no committed group offsets. A group configured with latest can skip records produced before it discovers and begins consuming a new partition. Plan offset-reset policy and coordinated cutover appropriately.

### Safe scaling checklist

1. Measure lag, traffic and downstream processing capacity.
2. Determine if adding consumers within existing partition limits is enough.
3. Review key routing, ordering and offset-reset behavior.
4. Test topic expansion or migration in a representative non-production environment.
5. Coordinate producer/consumer changes and observe new assignments.
6. Monitor skew, consumer lag and replica distribution afterward.

### Decreasing partitions

Kafka does not support directly decreasing an existing topic's partition count. If fewer partitions are required, create a replacement topic and plan migration or replay, consumer offsets, business ordering and compatibility.

Never manually modify partition counts for Kafka-managed internal topics.

---

## 20. Hot partition problem and mitigation

A hot partition receives disproportionate traffic or business processing work.

```text
P0  ##################  90%
P1  #                    5%
P2  #                    5%
```

### Causes

- Constant or very low-cardinality keys.
- A small number of entities generating most traffic.
- Explicit partition selection.
- Uneven hashing/distribution for a particular workload.
- Records with unusually expensive processing for certain keys.

Example: using a single `COUNTRY-IN` key for all Indian customer orders may concentrate most events on one partition.

### Diagnose

Compare per-partition bytes, record counts, processing latency, committed lag and leader broker load. Determine whether the skew comes from event distribution or downstream business logic.

### Mitigation options

| Option | Consideration |
|---|---|
| Choose a more granular entity key | Preserves new chosen entity order, may change previous guarantees |
| Spread unrelated events without a key | Suitable only without stable entity affinity requirements |
| Isolate high-volume workloads in dedicated topics | Requires deliberate consumer/schema design |
| Use composite/salted keys | Can distribute one hot entity but breaks simple per-entity ordering |
| Optimize expensive downstream operations | Helps when processing, not traffic, causes skew |
| Add partitions | Enables more distribution for suitable keys, but does not split a single fixed key |

Avoid salting a key if strict per-entity ordering is mandatory unless a separate sequencing/reassembly design handles it.

---

## 21. Complete partition architecture

```text
                     Order service
                           |
                      Kafka producer
                           |
                  Serialize and route
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
            P0            P1            P2
         Broker 1      Broker 2      Broker 3
          leader        leader        leader
             |             |             |
             +-- follower replicas on peers --+
                           |
               Consumer group: payment-group
             +-------------+-------------+
             v             v             v
            C1            C2            C3
```

### Complete record lifecycle

1. Application creates a record.
2. Producer selects target topic and partition.
3. It finds the current partition leader.
4. Broker appends the record and assigns an offset.
5. Follower replicas fetch partition data.
6. Producer receives the applicable acknowledgement.
7. A consumer group assigns the partition to a member.
8. Consumer fetches, deserializes and processes the event.
9. It commits successful processing progress under its configured strategy.
10. Further records are appended and processed.

---

## 22. Real-time microservices use case

### Order processing with three partitions

```text
Order Service
     |
orderId as record key
     |
orders topic
  P0       P1       P2
   |        |        |
Payment-A Payment-B Payment-C
     same payment-group
```

Other services can consume the same orders topic through independent groups.

```text
orders -> payment-group   -> Payment
       -> inventory-group -> Inventory
       -> analytics-group -> Analytics
```

Payment Service instances share work within one group. Inventory Service independently reads all relevant retained order events in its own group.

Related order events should use consistent keys if order affinity is required. Persist the business event reliably (for example, using transactional outbox) and make downstream payment/inventory effects idempotent.

Publishing an OrderCreated event does not indicate payment completion.

---

## 23. Kafka CLI practical lab

Prerequisites: Kafka binary scripts and a running local broker at localhost:9092. Use the disposable partitions-lab topic. Three brokers are required for the separate RF 3 exercise.

### 1. Create topic with three partitions

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic partitions-lab --partitions 3 --replication-factor 1
```

### 2. Describe partition metadata

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --describe --topic partitions-lab
```

Illustrative output:

```text
Topic: partitions-lab  PartitionCount: 3  ReplicationFactor: 1
Partition: 0  Leader: 1  Replicas: 1  Isr: 1
Partition: 1  Leader: 1  Replicas: 1  Isr: 1
Partition: 2  Leader: 1  Replicas: 1  Isr: 1
```

Actual broker ID and assignment may differ.

### 3. Produce keyed messages

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \\
  --topic partitions-lab --property parse.key=true --property key.separator=:
```

Enter separate lines:

```text
101:OrderCreated-101
102:OrderCreated-102
101:OrderUpdated-101
103:OrderCreated-103
102:OrderUpdated-102
```

### 4. Read partition and offset metadata

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic partitions-lab --group partition-training --from-beginning \\
  --property print.key=true --property print.partition=true \\
  --property print.offset=true
```

Observe same-key routing and independent offset sequences.

### 5. Read one specific partition

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic partitions-lab --partition 0 --offset earliest \\
  --property print.key=true --property print.offset=true
```

This uses explicit partition assignment for inspection rather than the group-managed subscription in step 4.

### 6. Observe group assignment and lag

Run the step 4 command in additional terminals with the same group ID and publish more records.

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --describe --group partition-training
```

Try three members, then four. Observe that one member cannot own a partition for this three-partition topic when three others own them.

### 7. Increase partition count in the lab

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --alter --topic partitions-lab --partitions 6
```

Describe again, publish the same keys, and observe whether their future mapping changes. Ensure you understand the group's offset reset configuration on the new partitions.

### 8. Replication demonstration on three brokers

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic partitions-replicated-lab --partitions 3 \\
  --replication-factor 3 --config min.insync.replicas=2
```

Inspect leaders, replicas and ISR.

For failover in an isolated lab, stop one broker and inspect metadata through a surviving bootstrap broker. Restart it using the same manager that started it, then observe ISR recovery.

Do not stop production brokers or change important topic partition counts without operational authorization. These examples have not been executed against a live cluster during preparation.

---

## 24. Spring Boot partitioning example

This section builds on Modules 03–05 using the Spring Boot 3.3.5 / Spring Kafka 3.x classroom baseline. Code snippets assume a running Kafka broker and a Boot application with the dependency below.

### Maven dependency

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

### Topic configuration

```java
package com.example.kafka;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaPartitionConfig {
    @Bean
    NewTopic partitionDemoTopic() {
        return TopicBuilder.name("partitions-demo")
                .partitions(3)
                .replicas(1)
                .build();
    }
}
```

RF 1 suits a one-broker lab only. Topic creation or changes on existing topics depend on KafkaAdmin configuration and permissions.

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
      group-id: partition-demo-group
      enable-auto-commit: false
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
    listener:
      ack-mode: record
      concurrency: 3
```

Concurrency 3 enables three listener consumers within one application instance. With three partitions, up to three may receive assignments. Additional replicas of the same application also join the group, so some consumers may remain idle.

### Producer service

```java
package com.example.kafka;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class PartitionProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public PartitionProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    // Key-based partition selection
    public void send(String orderId, String eventJson) {
        kafkaTemplate.send("partitions-demo", orderId, eventJson)
                .whenComplete((result, error) -> {
                    if (error != null) {
                        System.err.println("Send failed: " + error.getMessage());
                    } else {
                        System.out.println("Partition: " +
                                result.getRecordMetadata().partition());
                        System.out.println("Offset: " +
                                result.getRecordMetadata().offset());
                    }
                });
    }

    // Explicit partition for a separate classroom demonstration
    public void sendExplicitly(String orderId, String eventJson) {
        kafkaTemplate.send("partitions-demo", 1, orderId, eventJson)
                .whenComplete((result, error) -> {
                    if (error != null) {
                        System.err.println("Send failed: " + error.getMessage());
                    } else {
                        System.out.println("Explicit partition: " +
                                result.getRecordMetadata().partition());
                    }
                });
    }
}
```

Do not mix explicit partition selection with ordinary keyed placement for an order-sensitive real business stream unless that behavior is intentionally designed.

### Consumer service

```java
package com.example.kafka;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class PartitionConsumer {

    @KafkaListener(topics = "partitions-demo",
            groupId = "partition-demo-group")
    public void consume(ConsumerRecord<String, String> record) {
        System.out.printf(
                "Thread=%s Key=%s Partition=%d Offset=%d Value=%s%n",
                Thread.currentThread().getName(),
                record.key(), record.partition(),
                record.offset(), record.value()
        );
    }
}
```

Publish several events using the same order key, followed by different keys. Observe partition IDs, offsets and listener threads. The listener only logs records; real business processing should be idempotent and must report unsuccessful handling appropriately.

These are instructional snippets, not a packaged or runtime-tested project.

---

## 25. Comparison tables

### Topic vs partition vs offset vs broker

| Concept | Meaning | Memory word |
|---|---|---|
| Topic | Logical event stream | Organizes |
| Partition | Ordered shard of topic | Divides |
| Offset | Position within partition | Locates |
| Broker | Kafka server containing replicas | Stores |
| Replica | Copy of partition | Redundancy |
| Key | Input to partition routing | Routes |

### Partitioning vs replication

| Partitioning | Replication |
|---|---|
| Divides logical data | Creates redundant copies |
| Controls potential consumer parallelism | Supports fault tolerance |
| Separate offsets per partition | Replicas copy the same partition data |
| Increase partitions with care | Change replica assignments through supported operations |

### Key-based vs explicit partition

| Key-based | Explicit |
|---|---|
| Producer partitioner selects partition | Application supplies partition number |
| Stable keys help grouping | Can override ordinary key placement |
| Mapping may change after expansion | Application coupled to topic layout |

---

## 26. Production best practices and troubleshooting

### Best practices

- Choose keys based on entity ordering and adequate distribution.
- Measure throughput per partition before scaling.
- Avoid excessive partitions without a clear requirement.
- Monitor consumer lag by partition.
- Use appropriate replication and minimum ISR.
- Distribute replicas across independent failure domains.
- Monitor leader balance, replica health and disk capacity.
- Protect required ordering during partition expansion.
- Review offset-reset behavior for newly created partitions.
- Do not modify Kafka-managed internal topic partition counts.
- Use idempotent consumers and schema evolution practices.
- Use authenticated, authorized, secured Kafka connections.

### Troubleshooting table

| Symptom | Possible cause | First investigation |
|---|---|---|
| Extra consumer is idle | More members than partitions | Group assignments |
| High lag on one partition | Hot key or expensive events | Per-partition traffic and processing |
| High lag on all partitions | Insufficient throughput | Consumer rates and downstream latency |
| Leader unavailable | Broker failure/replica state | Topic describe and controller health |
| Producer replica errors | ISR below minimum | ISR and broker availability |
| Uneven broker traffic | Leader/key imbalance | Partition leader and traffic distribution |
| Unexpected per-key ordering | Partition expansion or routing mismatch | Keys, partition history and retries |
| Data seems missing on new partitions | Offset reset to latest | New partition assignments and starting offsets |
| RF 3 topic creation fails | Insufficient eligible brokers | Broker count |
| More partitions but no throughput gain | Hot key or another bottleneck | Actual traffic and resource metrics |

---

## 27. Interview questions and answers

**1. What is a Kafka partition?** An ordered subdivision of a topic that stores records in a log.

**2. Why does Kafka use partitions?** For distributed storage, scalability and processing parallelism.

**3. What is an offset?** A position within an individual partition.

**4. Is an offset unique across the entire topic?** No, it is scoped to a partition.

**5. Where is ordering guaranteed?** Within a partition.

**6. How does the producer choose a partition?** By explicit selection or its configured partitioning strategy, often based on the record key.

**7. Why use a record key?** To keep related events together under compatible partitioning and support per-entity ordering.

**8. Are keyless messages always round-robin?** No. Client partitioning behavior can use sticky or adaptive strategies.

**9. Can a producer explicitly choose a partition?** Yes, if the partition exists.

**10. What is a partition leader?** The replica handling normal writes and coordinating partition replication.

**11. What is a follower?** A replica that fetches partition records from the leader.

**12. What is RF 3?** Three total replicas for each partition, including the leader.

**13. How many replicas are there for 6 partitions with RF 3?** Eighteen partition replicas.

**14. What is ISR?** The set of replicas considered sufficiently synchronized with the leader.

**15. What happens if a leader fails?** The controller may elect an eligible replica when conditions permit.

**16. Can one consumer own several partitions?** Yes.

**17. Can two consumers in one conventional group own the same partition at the same time?** Normally no under the assignment model.

**18. Can two independent groups read the same partition?** Yes.

**19. What happens with five consumers and three partitions?** At most three members own these partitions; two remain idle for this topic.

**20. What is rebalancing?** Redistribution of partition assignments among group members.

**21. Can we increase partition count?** Yes, with appropriate planning.

**22. Can we directly reduce partition count?** No.

**23. What happens to key mappings after expansion?** Future records for the same key may select a different partition.

**24. Does expansion move previously stored records?** No, not automatically.

**25. What is a hot partition?** A partition receiving disproportionately high load.

**26. Will adding partitions always resolve a hot key?** No. A single stable key still maps to one partition with ordinary keyed routing.

**27. How should a partition count be selected?** Based on measured throughput, desired concurrency, ordering, infrastructure capacity and overhead.

**28. What is the disadvantage of too many partitions?** Increased metadata, log files, replication and recovery/assignment work.

**29. Does replication factor determine maximum consumer count?** No. Partition count determines potential partition owners within a group.

**30. What is partition lag?** Approximate difference between log-end and committed group offsets for that partition.

**31. What happens if a consumer crashes after an external update but before committing?** The record may be processed again, requiring idempotency.

**32. Does balancing leader counts guarantee balanced traffic?** No. Actual traffic depends on partition workload and key skew.

---

## 28. Quick revision and exercises

### Memory trick

```text
Topic organizes
Partition divides and orders
Key routes
Offset identifies position
Broker stores
Replication protects
Consumer group distributes work
```

### Exercise 1: Calculate copies

A topic has 10 partitions and RF 3.

**Answer:** 30 total partition replicas.

### Exercise 2: Consumer scaling

A topic has 4 partitions and 7 members in one conventional group.

**Answer:** At most 4 can own those partitions; at least 3 are idle for that topic.

### Exercise 3: Choose a key

A service receives events for multiple bank accounts and requires per-account order.

**Answer:** Use account ID as the stable record key, with additional business sequencing and idempotency where needed.

### Exercise 4: Calculate lag

P0 log-end offset is 5,000 and committed group offset is 4,600.

**Answer:** Approximate offset lag = 400.

### Exercise 5: Diagnose hot partition

P0 receives 90% of all records with a constant key. P1 and P2 receive 5% each.

**Answer:** Investigate key selection. More partitions alone will not split a single fixed key. Consider a finer-grained key where business ordering allows.

### Exercise 6: Expansion impact

Increase a topic from 3 to 6 partitions and publish the same keys before and after the change. Compare placement and explain why existing offsets and records are not rehashed.

### Interview-ready definition

A Kafka Partition is an ordered subdivision of a Kafka topic whose appended records are identified by offsets. Partitions enable distributed storage, parallel processing, replication and ordering within the partition.

---

## Official references

- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Basic Kafka operations: https://kafka.apache.org/44/operations/basic-kafka-operations/
- Producer configurations: https://kafka.apache.org/40/configuration/producer-configs/
- Kafka quickstart: https://kafka.apache.org/quickstart/
- Spring for Apache Kafka: https://docs.spring.io/spring-kafka/reference/

Use documentation matching the deployed version for specific configuration defaults, partitioning behavior and management operations.

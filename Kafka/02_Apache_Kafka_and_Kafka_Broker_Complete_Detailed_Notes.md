# Apache Kafka & Kafka Broker — Complete Detailed Notes

**Module 02 | Kafka Fundamentals, Broker Architecture, Storage and Message Flow**

> Beginner-friendly training notes expanded from the supplied `2_Apache_Kafka_and_Kafka_Broker_Detailed_Notes.docx`. This module builds on Kafka cluster fundamentals, with particular attention to how a broker receives, stores and delivers records.

## Table of Contents

1. What is Apache Kafka?
2. Why do we use Kafka?
3. Simple real-time example
4. Core Kafka terminology
5. What is a Kafka broker?
6. Broker responsibilities
7. Broker internal architecture and storage
8. Broker vs cluster
9. Topics, partitions and message keys
10. Offsets and retention
11. Consumers and consumer groups
12. Replication, fault tolerance and KRaft
13. Complete producer-to-consumer execution flow
14. Kafka in microservices
15. Common enterprise use cases
16. Kafka vs synchronous calls and traditional queues
17. Important Kafka configuration concepts
18. Hands-on broker and topic commands
19. Spring Boot producer and consumer basics
20. Performance, monitoring and troubleshooting
21. Interview questions and answers
22. Quick revision and exercises

---

## 1. What is Apache Kafka?

Apache Kafka is a **distributed event-streaming platform** used to publish, store, process and consume streams of events.

It acts as an intermediary between applications that generate events and applications that need to process those events.

```text
+----------------+       +----------------+       +----------------+
| Producer       | ----> | Apache Kafka   | ----> | Consumer       |
| Sends events   |       | Stores events  |       | Reads events   |
+----------------+       +----------------+       +----------------+
```

### What is an event?

An event represents an occurrence or a change in a system. For example:

- A customer creates an account.
- A customer places an order.
- A payment succeeds or fails.
- A product quantity changes.
- A bank transaction is recorded.
- An application generates a log.

A Kafka record can represent an event using a structured payload such as JSON.

```json
{
  "eventId": "evt-1001",
  "eventType": "OrderCreated",
  "orderId": 101,
  "product": "Laptop",
  "amount": 75000,
  "currency": "INR"
}
```

### Simple analogy

Imagine a courier distribution center:

| Courier system | Kafka equivalent |
|---|---|
| Sender | Producer |
| Distribution center | Kafka broker |
| Network of centers | Kafka cluster |
| Category of parcels | Topic |
| Storage lane | Partition |
| Position in a lane | Offset |
| Receiver | Consumer |

Unlike an ordinary parcel, a Kafka record can be read by multiple independent applications and remains available according to retention policies.

### Is Kafka only a message queue?

No. Kafka supports queue-like workload sharing, independent subscriptions, durable event history, replay and stream processing. Its storage is organized into partition logs rather than automatically removing every record after a consumer reads it.

---

## 2. Why do we use Kafka?

### 2.1 Asynchronous communication

A producer can publish an event without waiting for every downstream application to complete its operation.

```text
Order API -> Save order -> Publish event -> Return Order Accepted
                               |
                               +-> Payment / Stock / Notification
                                   continue independently
```

The API response should accurately indicate the current order state. Asynchronous publication does not mean the payment is already completed.

### 2.2 Loose coupling

The order service does not need to call every downstream service directly. It publishes a business event through a shared topic.

A new analytics service can subscribe without adding a new synchronous call to the order API. Nevertheless, producers and consumers remain coupled through event schemas and business semantics.

### 2.3 High throughput

Kafka uses append-oriented partition logs, batching, compression and parallel processing to handle large streams of records efficiently. Actual throughput depends on hardware, event size, replication and configuration.

### 2.4 Scalability

Topics can be split into multiple partitions. Partition replicas are distributed across brokers, and consumers can share partitions to process more records concurrently.

### 2.5 Fault tolerance

Replicated partitions provide redundant copies of data. If a broker hosting a leader fails, an eligible replica can take over, subject to the cluster's configuration and health.

### 2.6 Real-time processing

A consumer can receive recent events shortly after publication. Kafka is useful for real-time analytics and operational pipelines, although processing delay varies with consumer lag and downstream systems.

### 2.7 Replay

Independent consumers can read retained events again when using appropriate offsets. This can help rebuild a search index, recover a projection or backfill analytics.

| Requirement | How Kafka helps |
|---|---|
| Reduce direct dependencies | Publish events to topics |
| Process in parallel | Partition data and distribute assignments |
| Survive broker outages | Replicate partition data |
| Consume the same event in several applications | Independent consumer groups |
| Replay historical data | Retained logs and offset control |

---

## 3. Simple real-time example

Consider an e-commerce application.

```text
                         Customer
                            |
                        Order Service
                            |
                   OrderCreated event
                            v
                  +-------------------+
                  | Kafka: orders     |
                  +-------------------+
                     |       |      |
                     v       v      v
                  Payment  Stock  Notification
                  Service  Service  Service
```

1. Customer creates order 101 for a laptop.
2. Order service saves the order with a pending status.
3. An OrderCreated event is published.
4. Payment service initiates the payment.
5. Inventory service validates and reserves stock.
6. Notification service sends an order-received message.
7. Outcome events are used to update the order status.

A final order confirmation should only be sent once the required business conditions have succeeded.

---

## 4. Core Kafka terminology

| Term | Definition | Example |
|---|---|---|
| Producer | Client that publishes records | Order service |
| Broker | Individual Kafka server process | Broker 1 |
| Cluster | One or more cooperating brokers | Brokers 1, 2, 3 |
| Topic | Named stream of related records | orders |
| Partition | An ordered shard of a topic | orders-0 |
| Record | Key, value, timestamp and optional headers | OrderCreated event |
| Consumer | Client that reads records | Payment service |
| Consumer group | Consumers sharing partition work | payment-group |
| Offset | Position of a record within a partition | Offset 9 |
| Replica | Copy of a partition | orders-0 on broker 2 |
| Leader replica | Replica responsible for normal writes and reads | Broker 1 for orders-0 |
| Follower replica | Replica fetching data from its leader | Broker 2 for orders-0 |
| ISR | In-sync replicas | Brokers 1 and 2 |
| Controller | Coordinates Kafka cluster metadata | Active controller |
| KRaft | Raft-based Kafka metadata management | Controller quorum |

### Relationship between components

```text
Kafka Cluster
  +-- Broker 1
  |     +-- orders-0 replica (leader)
  |     +-- orders-1 replica (follower)
  +-- Broker 2
        +-- orders-0 replica (follower)
        +-- orders-1 replica (leader)
```

A topic is a logical object shared across the cluster. A broker stores the partition replicas assigned to it, not necessarily the complete topic.

---

## 5. What is a Kafka broker?

A **Kafka broker is an individual Kafka server process** that handles client requests, stores partition data and participates in data replication.

```text
Producer
   |
   | Produce request
   v
+---------------------------------+
| Kafka Broker                    |
|                                 |
| orders-0 log                    |
| orders-1 log                    |
| payments-0 log                  |
|                                 |
| Reads/Writes + Replication      |
+---------------------------------+
   |
   | Fetch response
   v
Consumer
```

Each broker has a unique node identity within a KRaft deployment, network listeners and local storage directories. Brokers cooperate with the Kafka controller and with other brokers.

### Is a broker a physical machine?

Not necessarily. A broker is a server process that may run on a physical server, virtual machine or container. Multiple broker processes can run on a single machine for learning, provided their IDs, listeners and storage directories are configured separately.

Running all brokers on one physical machine does not protect against failure of that machine.

### Example: three brokers

| Broker | Example client endpoint | Primary leader assignment |
|---|---|---|
| 1 | localhost:9092 | orders-0 |
| 2 | localhost:9093 | orders-1 |
| 3 | localhost:9094 | orders-2 |

These addresses illustrate a local lab. Production environments normally use reachable hostnames and appropriate secure listeners.

---

## 6. Broker responsibilities

### 6.1 Receives records from producers

A producer application connects through a configured bootstrap server, discovers topic metadata and selects a partition. It sends a produce request to the broker currently leading that partition.

```text
Order Service -> Kafka Producer -> Partition selection
                                       |
                                       v
                                  Leader broker
```

Partition selection is normally performed by the producer client, not randomly by the receiving broker.

The broker checks the request, appends accepted record batches to the partition log and responds according to the requested acknowledgement mode.

### 6.2 Stores records in topic partitions

The broker stores records in ordered logs.

```text
Topic: orders
orders-0: [0: Order101] [1: Order103] [2: Order105]
orders-1: [0: Order102] [1: Order104] [2: Order106]
```

Offsets identify positions within their own partitions. Offset 1 in orders-0 is unrelated to offset 1 in orders-1.

### 6.3 Serves records to consumers

Consumers fetch records from brokers for their assigned partitions.

```text
Consumer -> Fetch request (orders-0, offset 1)
Broker   -> Records at or after the requested offset,
            subject to availability and visibility limits
```

The ordinary Kafka consumer model is pull-based. Consumers decide when to fetch and process more data. This lets slow consumers catch up when they have capacity, as long as the records remain retained.

### 6.4 Hosts partition replicas

Each broker hosts its assigned partition replicas. Distribution across brokers helps balance storage, request traffic and processing.

### 6.5 Participates in replication

Follower replicas fetch from their partition leader. The leader tracks replica progress and the set of in-sync replicas.

### 6.6 Handles Kafka protocol requests

| Request | Purpose |
|---|---|
| Produce | Append record batches |
| Fetch | Read record batches |
| Metadata | Discover brokers, topics and partition leaders |
| FindCoordinator | Locate the coordinator for a group or transaction |
| OffsetCommit | Record group progress |
| OffsetFetch | Retrieve committed group offsets |
| Heartbeat / group coordination | Track consumer group membership; protocol details vary |

Not every broker coordinates every consumer group. The group coordinator is selected by Kafka.

### 6.7 Coordinates with the controller

The broker registers with the KRaft controller quorum and participates in cluster metadata updates. The controller coordinates topic and partition state and leader changes.

---

## 7. Broker internal architecture and storage

### 7.1 Conceptual broker architecture

```text
                 Client network connections
                            |
                      Kafka protocol
                            |
                   Request handling
                   /       |       \\
                  /        |        \\
          Produce       Fetch      Metadata / coordination
                  \\        /
                   Partition logs
                         |
                   Log segments
                         |
                 OS page cache / disk
                         |
                Replication to peers
```

This is a conceptual diagram, not a literal internal class-level map of Kafka.

| Internal responsibility | Explanation |
|---|---|
| Network handling | Accepts Kafka protocol connections and requests |
| Request processing | Processes produce, fetch and administrative operations |
| Log management | Manages partition files, segment rotation and cleanup |
| Replica management | Tracks local replicas and replication progress |
| Coordination | Manages assigned consumer group/transaction coordinator duties |
| Metadata | Maintains cluster state received through the metadata system |

### 7.2 How a partition is stored

A partition log is divided into segment files. Kafka appends new records to the active segment. When rotation conditions are met, it opens a new segment.

```text
orders-0
   |
   +-- Segment A: offsets 0 - 999
   +-- Segment B: offsets 1000 - 1999
   +-- Segment C: offsets 2000 onward (active)
```

Illustrative on-disk files:

```text
kafka-data/
  orders-0/
    00000000000000000000.log
    00000000000000000000.index
    00000000000000000000.timeindex
    00000000000000001000.log
    00000000000000001000.index
    00000000000000001000.timeindex
```

- `.log` contains record batches.
- `.index` maps relative offsets to approximate byte positions, allowing efficient lookup.
- `.timeindex` supports timestamp-related lookup.
- Other files may exist depending on the version and enabled features.

Do not manually edit these files or delete active partition directories.

### 7.3 Why Kafka can be fast

- Records are appended to active logs rather than updated individually in random positions.
- The operating system page cache can serve frequently accessed data efficiently.
- Batching reduces per-record request overhead.
- Compression reduces bytes transferred and stored.
- Partition-level parallelism distributes load across brokers.
- Efficient file-to-network transfer can reduce copying where supported.

Kafka performance is not independent of disk, CPU and networking. Slow storage, hot partitions or excessive replication traffic can create bottlenecks.

### 7.4 Is an acknowledged event always flushed to physical disk?

Not necessarily. Kafka can rely on operating-system buffering and replication for durability instead of forcing a disk flush for every event. Acknowledgement levels, replication, storage behavior and correlated failures all affect durability.

---

## 8. Broker vs cluster

| Feature | Broker | Cluster |
|---|---|---|
| Definition | One Kafka server | One or more cooperating brokers |
| Example | Broker 1 | Brokers 1, 2, 3 |
| Storage | Assigned partition replicas | Distributed partition data |
| Failure | May affect the partitions hosted by that broker | Can continue when suitable replicas and healthy coordination remain |
| Scaling | Limited by machine resources | Add capacity and redistribute partitions |
| Role | Handles client requests and replication | Provides the overall event streaming service |

A single-broker cluster is useful for development but cannot provide cross-broker replication.

---

## 9. Topics, partitions and message keys

### 9.1 Topic

A topic is a named stream of related events, such as `orders`, `payments` or `customer-updates`.

### 9.2 Partition

A topic can have multiple partitions, each an independent ordered log.

```text
Topic: orders
                 |
        +--------+--------+
        |        |        |
       P0       P1       P2
        |        |        |
    Broker 1 Broker 2 Broker 3
    (leader) (leader) (leader)
```

This diagram shows leader placement only. Replication can add follower copies to other brokers.

### Why multiple partitions?

With one partition, at most one member in a normal consumer group can own that partition at a time. With three partitions, three consumers can potentially process in parallel.

More partitions can also increase broker metadata, file handles and recovery work. Select a partition count based on measured throughput, key distribution and desired concurrency.

### 9.3 Record key

A record may have a key, value, timestamp and headers.

```text
Key:     ORD-101
Value:   {"eventType":"OrderCreated","orderId":"ORD-101"}
Headers: correlation-id = 12345
```

A keyed partitioner typically maps the same serialized key to the same partition with a stable partition count and partitioning strategy.

```text
ORD-101 -> partition 2 -> OrderCreated, PaymentCompleted
ORD-102 -> partition 0 -> OrderCreated, OrderCancelled
```

The displayed partition IDs are illustrative, not actual outputs of Kafka's hashing algorithm.

### Ordering

Kafka preserves record order within a partition. It does not guarantee a global order across partitions.

Application concurrency, retries, key selection and partition count changes also matter if business processing order is important.

### Hot partitions

If a high-volume key always maps to one partition, that partition can become overloaded while other partitions remain underused. Select meaningful, sufficiently distributed keys without violating necessary ordering.

---

## 10. Offsets and retention

### 10.1 What is an offset?

An offset identifies a record's position inside one partition.

```text
Partition 0
Offset 0 -> Order101
Offset 1 -> Order103
Offset 2 -> Order105
Offset 3 -> next record position
```

Offsets increase as records are appended, but gaps can exist due to compaction and other log behavior.

### 10.2 Offset commit

If a consumer successfully processes offsets 0, 1 and 2, it normally commits offset 3 as the next position to read.

```text
Fetch record -> Process business action -> Commit next offset
```

If processing succeeds but the consumer fails before committing, the record may be delivered again after restart. Therefore, business actions should be idempotent where repeated effects are unacceptable.

Group offsets are stored in Kafka's internal `__consumer_offsets` topic. They are independent from the records in business topics.

### 10.3 Log end and consumer lag

If partition 0 has log-end offset 100 and a group has committed offset 85, its commonly reported offset lag is 15. Offset gaps can mean the value is not an exact count of readable business events.

### 10.4 Retention

Reading a record does not delete it. Kafka retains records based on configured cleanup policies.

```properties
cleanup.policy=delete
retention.ms=604800000
```

This example uses a seven-day time threshold. Size limits may also apply, and deletion is segment-based and asynchronous.

### 10.5 Log compaction

Compaction gradually keeps the latest value for each key. It is useful when building state such as product prices, but it does not preserve every historical update.

```text
Before compaction: P1=100, P2=200, P1=120
Eventually retained state: P2=200, P1=120
```

Compaction is asynchronous; several versions can temporarily remain. A record with a key and a null value is a tombstone used to represent deletion under compaction rules.

### 10.6 Replay

A new consumer group can start from the earliest retained data when configured for that behavior. Existing groups resume from their committed offsets unless explicitly reset or those offsets are unavailable.

Replay can repeat downstream effects, so use care when processing payments, emails and database updates.

---

## 11. Consumers and consumer groups

A consumer group divides partition assignments among its members.

### Scenario 1: Three partitions and one consumer

```text
P0 ---+
P1 ---+--> Consumer 1
P2 ---+
```

### Scenario 2: Three partitions and three consumers

```text
P0 --> Consumer 1
P1 --> Consumer 2
P2 --> Consumer 3
```

### Scenario 3: Three partitions and four consumers

```text
P0 --> Consumer 1
P1 --> Consumer 2
P2 --> Consumer 3
       Consumer 4 (idle for this topic)
```

### Independent groups

```text
                          orders topic
                    /           |           \\
             payment-group inventory-group analytics-group
                    |           |           |
                 Payment     Inventory    Analytics
```

Each group has independent offsets. All three groups can consume the complete retained stream, assuming they start at appropriate offsets.

Copies of the same service usually use the same group ID to distribute work. Different services use separate groups when each needs the same events.

### Rebalancing

If a member joins, leaves or fails, assignments may be redistributed. Some partitions can temporarily stop processing while assignments change. Consumer group protocol and assignment strategy affect the exact behavior.

---

## 12. Replication, fault tolerance and KRaft

### 12.1 Replication factor

The replication factor specifies the number of copies of each partition, including the leader.

Example: 3 partitions, replication factor 3.

| Partition | Broker 1 | Broker 2 | Broker 3 |
|---|---|---|---|
| P0 | Leader | Follower | Follower |
| P1 | Follower | Leader | Follower |
| P2 | Follower | Follower | Leader |

Total logical partitions = 3. Total partition replicas = 3 × 3 = 9.

### 12.2 Replication execution

```text
Producer -> Broker 1: P0 leader
                       |      |
             follower fetch   follower fetch
                       |      |
                 Broker 2    Broker 3
```

Follower replicas fetch data from the leader. Normal producer writes target the leader.

### 12.3 ISR (In-Sync Replicas)

ISR contains replicas considered sufficiently caught up with the leader.

```text
Leader:   Broker 1
Replicas: [1, 2, 3]
ISR:      [1, 2, 3]
```

If Broker 3 becomes unavailable or falls behind enough, ISR may shrink to `[1, 2]`. It can rejoin when it catches up and meets the requirements.

### 12.4 Acknowledgements

| Producer acks | Write acknowledgement behavior |
|---|---|
| 0 | Does not wait for a broker acknowledgement |
| 1 | Waits for the partition leader |
| all | Waits for all current ISR members, subject to min ISR |

A common durability configuration is:

```properties
# Topic properties
min.insync.replicas=2

# Producer properties
acks=all
enable.idempotence=true
```

With RF 3 and conventional ISR-based behavior:

- ISR = 3: all three members must acknowledge.
- ISR = 2: both members must acknowledge.
- ISR = 1: an acks=all write cannot satisfy min ISR 2.

Advanced features can change detailed replica eligibility semantics; use documentation for the deployed version.

### 12.5 Broker failure

Assume Broker 1 leads P0 and Brokers 2 and 3 are in sync.

```text
Before failure:  B1 leader | B2 follower | B3 follower
After failure:   B1 offline| B2 leader   | B3 follower
```

The controller can elect an eligible replica as leader, clients refresh metadata, and requests can resume. Availability depends on the healthy replicas and controller quorum, not simply the total broker count.

### 12.6 KRaft vs broker responsibilities

KRaft is Kafka's Raft-based metadata management mechanism.

```text
        Controller quorum
       [C1] [C2] [C3]
               |
         Cluster metadata
               |
     [Broker 1] [Broker 2] [Broker 3]
          Application event data
```

The controller quorum manages metadata and elects an active controller. A majority is needed for metadata quorum progress. Broker and controller roles can be separate or combined. Topic replication is distinct from metadata replication.

---

## 13. Complete producer-to-consumer execution flow

```text
Application     Producer         Leader         Followers       Consumer
    |              |                |                |              |
    |-- event ---->|                |                |              |
    |              |-- metadata --->|                |              |
    |              |<-- metadata ---|                |              |
    |              | select P0      |                |              |
    |              |-- produce --->|                |              |
    |              |                | append         |              |
    |              |                |<-- fetch ------|              |
    |              |                |-- records ---->|              |
    |              |<-- ack -------|                |              |
    |              |                |<--------- fetch -------------|
    |              |                |---------- records ---------->|
    |              |                |                |       process|
    |              |                |                |   offset commit
```

This diagram is simplified: metadata may be requested from another broker, replication depends on configuration, and group offset commits go to the group coordinator.

### Step-by-step explanation

1. The application creates a business event.
2. The producer serializes the event key and value.
3. It discovers metadata through bootstrap brokers.
4. The producer selects a partition.
5. It routes the produce request to the leader broker.
6. The leader appends the record batch to its partition log and assigns offsets.
7. Followers fetch records if replication is configured.
8. Acknowledgement is returned according to producer settings.
9. The consumer discovers and receives assigned partitions.
10. The consumer fetches visible records from a suitable replica (normally the leader).
11. The application processes the records.
12. The consumer commits progress according to its offset-management strategy.

---

## 14. Kafka in microservices

### Use case: E-commerce order pipeline

```text
Customer -> Order Service -> Order DB
                 |
                 v
           Kafka: orders
          /       |       \\
   Payments    Inventory   Notification
        |          |          |
  Payment DB   Stock DB   Email/SMS
        |          |
        v          v
     Kafka: payments / inventory-updates
                   |
                   v
            Order workflow
```

### Event contract

```json
{
  "eventId": "c5b5-order-created-101",
  "eventVersion": 1,
  "eventType": "OrderCreated",
  "orderId": "ORD-101",
  "customerId": "C-201",
  "amount": 75000,
  "currency": "INR"
}
```

Use `orderId` as the Kafka record key when per-order affinity is needed and `eventId` to support duplicate detection.

### Production design considerations

- **Transactional outbox:** save the order and pending event in one database transaction; publish via a relay or CDC.
- **Idempotent consumers:** prevent repeated events from causing duplicate payment or stock changes.
- **Retries:** define retryable errors and limits.
- **Dead-letter handling:** retain failed messages with sufficient diagnostic information and a recovery process.
- **Saga/workflow:** coordinate payment, inventory and compensation when an operation fails.
- **Schema evolution:** maintain backward-compatible event changes when possible.
- **Observability:** propagate correlation identifiers and monitor lag and failed processing.

Kafka does not automatically provide distributed transactions across arbitrary services or databases. Kafka transactions support selected Kafka read-process-write patterns, not every external side effect.

---

## 15. Common enterprise use cases

| Use case | Example |
|---|---|
| Event-driven microservices | Order, payment and inventory events |
| Real-time analytics | Sales dashboard updates |
| Application logs | Centralized log ingestion |
| Change Data Capture (CDC) | Connector publishes committed database changes |
| Data integration | Stream records between systems |
| IoT | Process sensor readings |
| Fraud and risk pipelines | Analyze transaction activity |
| Notification workflows | Trigger SMS and email processing |
| Data warehouse/lake ingestion | Stream application datasets |
| Stream processing | Aggregations, joins and transformations |

Kafka Connect supports integrations with external systems through connectors. Kafka Streams is a Java library for processing streams, including transformations, joins and aggregations. Neither should be confused with the broker itself.

---

## 16. Kafka vs synchronous calls and traditional queues

### Kafka vs direct REST communication

| Aspect | Synchronous REST | Kafka event communication |
|---|---|---|
| Interaction | Request and response | Publish and consume |
| Availability dependency | Target service generally needs to respond | Producers need Kafka; consumers can catch up later |
| Fan-out | Caller or another component makes multiple calls | Multiple independent groups subscribe |
| Retention | Not inherent | Configurable event storage |
| Replay | Not inherent | Available while records are retained |
| Best fit | Immediate response needed | Event distribution, integration and background processing |

### Kafka vs conventional queue patterns

| Aspect | Conventional work queue pattern | Kafka |
|---|---|---|
| Processing | Workers share messages | Group members share partitions |
| After acknowledgement | Often removes or marks message handled | Consumer progress is tracked separately from retained log |
| Independent replay | Depends on the messaging system | Supported within retention |
| Ordering | Depends on queue implementation | Per partition |

Actual queue product behavior varies. Kafka and REST APIs or queues can be used together.

---

## 17. Important Kafka configuration concepts

### 17.1 Broker settings

| Property | Purpose |
|---|---|
| node.id | Unique node identifier in KRaft |
| process.roles | Broker/controller roles in KRaft |
| listeners | Network addresses the process binds to |
| advertised.listeners | Addresses advertised for client/broker connections |
| log.dirs | Partition data directories |
| num.partitions | Default partition count for applicable topic creation |
| default.replication.factor | Default topic replication factor |
| min.insync.replicas | Minimum ISR for applicable writes |

These are selected properties, not a complete KRaft server configuration. Quorum, controller listeners and storage initialization settings must match the installed Kafka version and deployment.

### 17.2 Topic settings

| Property | Purpose |
|---|---|
| cleanup.policy | Delete, compact, or both |
| retention.ms | Time-based deletion threshold |
| retention.bytes | Size threshold per partition |
| segment.bytes | Log segment size threshold |
| min.insync.replicas | Topic-level minimum ISR |

### 17.3 Producer settings

| Property | Purpose |
|---|---|
| bootstrap.servers | Initial broker addresses |
| key.serializer | Encode record keys |
| value.serializer | Encode record values |
| acks | Requested acknowledgement mode |
| enable.idempotence | Suppress duplicate writes from supported retries |
| batch.size | Target upper batch size in bytes per partition |
| linger.ms | Optional batching delay |
| compression.type | Record-batch compression |

### 17.4 Consumer settings

| Property | Purpose |
|---|---|
| bootstrap.servers | Initial broker addresses |
| group.id | Consumer group identity |
| key.deserializer | Decode record keys |
| value.deserializer | Decode record values |
| auto.offset.reset | Choice when no valid committed offset exists |
| enable.auto.commit | Automatic periodic commits in the client |
| max.poll.records | Maximum records returned by a poll |
| max.poll.interval.ms | Maximum processing interval between applicable polls |

### Bootstrap vs advertised listeners

```text
Client -> bootstrap address -> cluster metadata
       -> advertised leader address -> produce/fetch
```

A client might connect successfully to bootstrap but fail to publish if the broker advertises a hostname unreachable from the client's network. This is common in container labs.

---

## 18. Hands-on broker and topic commands

Prerequisite: an initialized Kafka installation with a running broker accessible at localhost:9092. For the RF 3 exercise, three eligible brokers must be running. Commands use the Linux/macOS shell scripts from the Kafka binary distribution. These are examples for a local lab, not production instructions.

### Step 1: Check broker API connectivity

```bash
bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092
```

This provides information about reachable broker API versions.

### Step 2: Create a single-broker practice topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic broker-demo --partitions 3 --replication-factor 1
```

RF 1 demonstrates storage and parallelism but does not demonstrate replication-based high availability.

### Step 3: Describe the topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --describe --topic broker-demo
```

Illustrative output for broker ID 1:

```text
Topic: broker-demo  PartitionCount: 3  ReplicationFactor: 1
Partition: 0  Leader: 1  Replicas: 1  Isr: 1
Partition: 1  Leader: 1  Replicas: 1  Isr: 1
Partition: 2  Leader: 1  Replicas: 1  Isr: 1
```

### Step 4: Publish keyed records

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \\
  --topic broker-demo --property parse.key=true --property key.separator=:
```

Type each event on a separate line:

```text
ORD-101:{"eventType":"OrderCreated","orderId":"ORD-101"}
ORD-102:{"eventType":"OrderCreated","orderId":"ORD-102"}
ORD-101:{"eventType":"OrderUpdated","orderId":"ORD-101"}
```

### Step 5: Consume records and inspect metadata

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic broker-demo --group broker-lab --from-beginning \\
  --property print.key=true --property print.partition=true \\
  --property print.offset=true
```

Observe that records with the same key are routed together under the stable default keyed partitioning behavior. Offsets are scoped to individual partitions.

### Step 6: Inspect consumer group status

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --describe --group broker-lab
```

Inspect the committed offset, log-end offset, lag and consumer assignment.

### Step 7: Inspect broker log directories

```bash
bin/kafka-log-dirs.sh --bootstrap-server localhost:9092 \\
  --describe --topic-list broker-demo
```

Check where replicas are stored and observe reported log sizes. Do not edit the directories or files.

### Step 8: Create a replicated topic in a three-broker lab

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --create --topic broker-demo-replicated --partitions 3 \\
  --replication-factor 3 --config min.insync.replicas=2
```

Describe this topic to observe leaders, replicas and ISR. These commands and illustrative outputs were not executed against a running cluster during note preparation.

---

## 19. Spring Boot producer and consumer basics

The following snippets illustrate the broker's role in a Spring Boot application. They assume the `broker-demo` topic exists and a compatible Spring Boot-managed Spring Kafka version.

### Dependency

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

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
      auto-offset-reset: earliest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
    listener:
      ack-mode: record
```

### Producer

```java
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class OrderEventProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public OrderEventProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void send(String orderId, String eventJson) {
        kafkaTemplate.send("broker-demo", orderId, eventJson)
            .whenComplete((result, error) -> {
                if (error != null) {
                    System.err.println("Publish failed: " + error.getMessage());
                } else {
                    var metadata = result.getRecordMetadata();
                    System.out.println("Partition: " + metadata.partition());
                    System.out.println("Offset: " + metadata.offset());
                }
            });
    }
}
```

### Consumer

```java
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class OrderEventConsumer {

    @KafkaListener(topics = "broker-demo", groupId = "spring-broker-lab")
    public void consume(ConsumerRecord<String, String> record) {
        System.out.println("Key: " + record.key());
        System.out.println("Value: " + record.value());
        System.out.println("Partition: " + record.partition());
        System.out.println("Offset: " + record.offset());
    }
}
```

### Execution

```text
OrderEventProducer -> KafkaTemplate -> Kafka producer client
                   -> Broker / partition log
                   -> Kafka consumer client -> @KafkaListener
```

Spring Boot configures the clients; the broker is a separate Kafka server. The example only demonstrates delivery. A real application needs explicit error handling, safe logging, validation, and idempotent processing.

---

## 20. Performance, monitoring and troubleshooting

### Important metrics

| Metric | Meaning |
|---|---|
| Under-replicated partitions | Some replicas are not sufficiently in sync |
| Offline partitions | Partitions without usable leaders |
| Consumer lag | Group progress behind the end of the log |
| Bytes in/out | Network and traffic volume |
| Produce/fetch request latency | Request performance |
| Request/error rate | Workload and failure behavior |
| Log disk utilization | Available storage capacity |
| Controller quorum health | Metadata availability |

### Practical troubleshooting

| Problem | Likely cause | What to check |
|---|---|---|
| Bootstrap connection fails | Network, wrong port, broker stopped | Listener, broker status and connectivity |
| Bootstrap works but later requests fail | Advertised endpoint unreachable | advertised.listeners and network |
| Topic creation fails with RF 3 | Fewer than three eligible brokers | Broker availability |
| Producer gets replica errors | Minimum ISR not met | Topic describe output and ISR |
| Consumer not receiving records | Offset already at end, topic mismatch or assignment issue | Group offsets and subscriptions |
| One consumer is idle | More group members than partitions | Assignment details |
| High consumer lag | Processing slow or overloaded partitions | Lag per partition, downstream latency |
| Disk usage growing | High ingestion or retention settings | Log directories and topic cleanup |
| Duplicate business activity | Retried records or incomplete offset commit | Idempotency and transaction design |

### Production checklist

- Choose persistent storage and monitor available capacity.
- Place replicas across independent failure domains.
- Use TLS, authentication and authorization appropriate to the environment.
- Configure acknowledgements and replication based on durability requirements.
- Monitor lag, ISR, offline partitions and controller health.
- Manage topic creation and schema changes through controlled processes.
- Test broker recovery and consumer redelivery in a non-production environment.
- Use a disaster recovery plan; replication alone is not a backup.

---

## 21. Interview questions and answers

**1. What is Apache Kafka?**  
A distributed event-streaming platform for publishing, storing, processing and consuming streams of records.

**2. What is a Kafka broker?**  
An individual Kafka server responsible for handling client requests, storing assigned partition replicas and participating in replication.

**3. What is a Kafka cluster?**  
One or more cooperating Kafka brokers providing a distributed streaming service.

**4. Does each broker store every topic?**  
No. A broker stores partition replicas assigned to it.

**5. What is a topic?**  
A logical named stream of events.

**6. Why do we need partitions?**  
For distributing storage and enabling partition-level parallelism.

**7. Who selects the record partition?**  
Normally the producer client using its partitioning strategy, key or explicit partition.

**8. What is an offset?**  
A position in a particular partition log.

**9. Does Kafka have a global message order?**  
No. Ordering is guaranteed within each partition.

**10. What is the purpose of the record key?**  
It can influence partition routing and group related events together.

**11. How does a broker store records?**  
In append-oriented partition logs divided into segments with supporting indexes.

**12. What is the replication factor?**  
The total number of copies of each partition, including its leader.

**13. What is ISR?**  
The set of replicas considered sufficiently synchronized with the leader.

**14. What happens if a partition leader fails?**  
The controller can elect an eligible replica as leader if the required conditions are satisfied.

**15. What is the difference between a leader and a follower replica?**  
The leader handles normal writes and reads; followers fetch and replicate its data.

**16. Does a consumer delete a record after reading it?**  
No. Topic cleanup policies determine when retained data is removed.

**17. Can two consumer groups read the same topic?**  
Yes. Each group manages its own consumption progress.

**18. If a topic has two partitions and four consumers in the same group, how many can own partitions?**  
At most two for that topic under the normal consumer group model.

**19. What is consumer lag?**  
A measure of the difference between available log progress and a consumer group's committed progress.

**20. What is a bootstrap server?**  
An initial broker address used by clients to discover cluster metadata.

**21. What is advertised.listeners?**  
The addresses Kafka advertises for clients or other appropriate connections.

**22. What is KRaft?**  
Kafka's Raft-based metadata management and controller quorum mechanism.

**23. Why is Kafka suitable for microservices?**  
It supports asynchronous event distribution, independent consumer groups and replayable streams.

**24. Can Kafka guarantee an external payment executes only once?**  
Not automatically. External operations need idempotency and reliable transaction design.

**25. Why can Kafka handle high throughput?**  
Append-oriented logs, batching, compression, efficient I/O and distributed partition processing.

---

## 22. Quick revision and exercises

### One-line memory points

```text
KAFKA       = Distributed event-streaming platform
BROKER      = One Kafka server process
CLUSTER     = Cooperating brokers
PRODUCER    = Publishes records
TOPIC       = Named stream
PARTITION   = Ordered log and unit of parallelism
OFFSET      = Position within a partition
CONSUMER    = Fetches records
GROUP       = Shared processing and independent progress
REPLICA     = Copy of a partition
ISR         = In-sync replicas
CONTROLLER  = Coordinates cluster metadata
KRAFT       = Raft-based metadata mechanism
```

### Classroom exercises

1. Create a three-partition topic on one local broker and publish three keyed records. Inspect partition IDs and offsets.
2. Start two consumers in the same group and explain how the partition assignments are shared.
3. Start a third consumer with a new group ID. Explain why it can read previously retained events independently.
4. Draw a three-broker cluster with four partitions and RF 3. Calculate the number of replicas: **12**.
5. Explain why a single physical server hosting three broker containers is not equivalent to three independent failure domains.
6. Assume RF 3, min ISR 2 and acks=all. Explain why writes can fail when only one in-sync replica remains.
7. Design an OrderCreated event with an event ID, order ID and schema version. Explain the difference between a partition key and an idempotency identifier.

### Interview-ready definitions

**Apache Kafka:** A distributed event-streaming platform designed for high-throughput, scalable event pipelines with persistent, partitioned logs.

**Kafka broker:** An individual Kafka server that handles client requests, stores and serves assigned partition replicas, and participates in cluster replication and coordination.

**Memory trick:** Producer sends → Broker stores → Consumer reads → Consumer commits progress.

---

## Official references

- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Apache Kafka quickstart: https://kafka.apache.org/quickstart/
- Kafka design: https://kafka.apache.org/41/design/design/
- Kafka configuration: https://kafka.apache.org/41/configuration/
- Spring for Apache Kafka: https://docs.spring.io/spring-kafka/reference/

Use documentation matching your exact Kafka and Spring Boot versions for installation, defaults, configuration and API compatibility.

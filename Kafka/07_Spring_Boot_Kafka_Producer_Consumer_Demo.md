# Spring Boot + Kafka — Producer and Consumer Demo

**Module 07 | Complete Step-by-Step Practical Application**

> Converted from `7_Spring_Boot_Kafka_Producer_Consumer_Demo.docx` and annotated for classroom training. The original simple String-based producer, consumer, endpoint, topic name and package structure are preserved. A complete Maven configuration, execution steps, acknowledgement clarification and optional improvements are included.

## Table of Contents

1. Introduction and prerequisites
2. Application architecture and flow
3. Create the Spring Boot project
4. Maven configuration
5. Project structure
6. Application properties
7. Serialization and deserialization
8. Kafka topic configuration
9. Kafka producer
10. REST controller
11. Kafka consumer
12. Main application
13. Start Kafka and run the application
14. Test the producer API
15. Verify messages and consumer group
16. Complete internal execution flow
17. Optional: handle producer acknowledgements
18. Optional: send keyed messages and process offsets
19. Troubleshooting
20. Concepts, interview questions and summary

---

## 1. Introduction and prerequisites

This demo demonstrates an end-to-end Kafka message flow inside a simple Spring Boot application:

1. A REST API receives a String message.
2. The controller calls a producer service.
3. KafkaTemplate publishes the message to `demo-topic`.
4. A consumer listens to that topic using `@KafkaListener`.
5. The consumer prints the message.

No database, JSON DTO, security configuration, separate producer/consumer application or complex business logic is necessary for this introductory demo.

### Required software

| Component | Purpose |
|---|---|
| Java 17 or Java 21 | Run Spring Boot |
| Maven | Build application and manage dependencies |
| Spring Boot | Web application and auto-configuration |
| Spring Web | REST endpoint |
| Spring for Apache Kafka | Producer, consumer and topic management |
| Apache Kafka broker | Stores and serves messages |
| Postman / cURL / PowerShell | Test the endpoint |

The original document permits Spring Boot 3.x or 4.x. The primary runnable configuration below uses Spring Boot 3.3.5 to match the earlier training modules. A Spring Boot 4 dependency alternative is also provided. For production, choose a supported patched release.

---

## 2. Application architecture and flow

```text
POST /api/v1/kafka/publish?message=hello%20world
                         |
                         v
                  MessageController
                         |
                         v
                    KafkaProducer
                         |
                    KafkaTemplate
                         |
                  Kafka Broker :9092
                         |
                   demo-topic / P0
                         |
                  KafkaConsumer
                 group: demo-group
                         |
                         v
           Received message from Kafka: hello world
```

The producer and consumer run in the same Spring Boot process for learning purposes. Kafka runs separately. In real microservices, producer and consumer services may be deployed independently.

---

## 3. Create the Spring Boot project

Open https://start.spring.io/ or use the Spring Initializr wizard in your IDE.

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Group | com.example |
| Artifact | kafka-demo |
| Package name | com.example.kafkademo |
| Packaging | Jar |
| Java | 17 or 21 |
| Dependencies | Spring Web, Spring for Apache Kafka |

The package name should match all Java classes in the following sections.

---

## 4. Maven configuration

### Spring Boot 3.3.5 — complete pom.xml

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
    <artifactId>kafka-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>kafka-demo</name>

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

Spring Boot manages the compatible Spring Kafka and Kafka client dependency versions.

### If you are using Spring Boot 4.x

Use the Spring Boot 4.x parent version selected for your project. Replace the dependency section with the preferred Boot 4 starters:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-kafka</artifactId>
    </dependency>
</dependencies>
```

The simple String-based example uses types shared by the relevant Spring Kafka versions. Verify any migration against the specific Boot release you select. Do not manually mix incompatible framework and Kafka client versions.

---

## 5. Project structure

```text
kafka-demo/
  pom.xml
  src/
    main/
      java/
        com/example/kafkademo/
          KafkaDemoApplication.java
          config/
            KafkaTopicConfig.java
          controller/
            MessageController.java
          producer/
            KafkaProducer.java
          consumer/
            KafkaConsumer.java
      resources/
        application.properties
```

| Class | Responsibility |
|---|---|
| KafkaDemoApplication | Starts Spring Boot |
| KafkaTopicConfig | Defines demo-topic |
| KafkaProducer | Publishes String messages |
| MessageController | Exposes POST REST endpoint |
| KafkaConsumer | Receives messages and prints them |

---

## 6. Application properties

**File:** `src/main/resources/application.properties`

The following configuration preserves the supplied document's properties.

```properties
spring.application.name=kafka-demo

server.port=8080

# Kafka Broker
spring.kafka.bootstrap-servers=localhost:9092

# Producer Configuration
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer

# Consumer Configuration
spring.kafka.consumer.group-id=demo-group
spring.kafka.consumer.auto-offset-reset=earliest
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer

# Custom Topic
app.kafka.topic=demo-topic
```

### Explanation

| Property | Purpose |
|---|---|
| server.port | Runs the HTTP server on 8080 |
| bootstrap-servers | Initial Kafka broker address for metadata discovery |
| key-serializer | Encodes String keys into bytes |
| value-serializer | Encodes String message values |
| group-id | Defines consumer group identity |
| auto-offset-reset | Starting policy when no valid committed offset exists |
| key-deserializer | Decodes key bytes |
| value-deserializer | Decodes message bytes into String |
| app.kafka.topic | Custom property reused by topic, producer and listener |

**Important:** earliest does not override valid committed offsets. An existing demo-group normally resumes from saved progress. For a fresh group, it reads from the earliest available record.

If Kafka runs in Docker, ensure localhost:9092 is usable from the host Spring Boot process and that the broker advertises reachable addresses.

---

## 7. Serialization and deserialization

Kafka transmits and stores key/value data as bytes.

```text
Java String: "hello world"
             |
      StringSerializer
             |
         byte[]
             |
        Kafka Topic
             |
         byte[]
             |
      StringDeserializer
             |
Java String: "hello world"
```

The producer and consumer must use compatible serializers and deserializers.

This demo sends a plain String, so JSON configuration is unnecessary. A JSON object-based demo would require appropriate object serialization or explicit JSON encoding.

---

## 8. Kafka topic configuration

**File:** `src/main/java/com/example/kafkademo/config/KafkaTopicConfig.java`

```java
package com.example.kafkademo.config;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;

@Configuration
public class KafkaTopicConfig {

    @Value("${app.kafka.topic}")
    private String topicName;

    @Bean
    public NewTopic demoTopic() {
        return TopicBuilder.name(topicName)
                .partitions(1)
                .replicas(1)
                .build();
    }
}
```

### Explanation

- @Configuration declares a Spring configuration class.
- @Value reads the custom topic property.
- @Bean registers a NewTopic definition.
- TopicBuilder specifies the topic name, partition count and replication factor.
- Spring Boot's KafkaAdmin integration can create the topic if it does not already exist and has the required permissions.

```text
Kafka Broker
   |
demo-topic
   |
Partition 0 (one copy)
```

One broker is sufficient for this classroom configuration. RF 1 does not demonstrate replication-based high availability. Existing topic settings do not necessarily get fully reconciled merely by changing the NewTopic bean.

---

## 9. Kafka producer

**File:** `src/main/java/com/example/kafkademo/producer/KafkaProducer.java`

```java
package com.example.kafkademo.producer;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class KafkaProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    @Value("${app.kafka.topic}")
    private String topicName;

    public KafkaProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void sendMessage(String message) {
        System.out.println("Producing message: " + message);
        kafkaTemplate.send(topicName, message);
    }
}
```

### Explanation

- @Service registers the class as a Spring bean.
- Constructor injection provides the auto-configured KafkaTemplate.
- KafkaTemplate<String, String> represents String key/value types.
- send(topicName, message) initiates a keyless send.
- The producer serializes the message and routes it to the partition leader.

KafkaTemplate.send returns a CompletableFuture in Spring Kafka 3.x and 4.x. This minimal example ignores the future, so its console log indicates an attempted send, not confirmed delivery. Section 17 shows how to wait for the broker's result without blocking the request thread.

---

## 10. REST controller

**File:** `src/main/java/com/example/kafkademo/controller/MessageController.java`

```java
package com.example.kafkademo.controller;

import com.example.kafkademo.producer.KafkaProducer;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/kafka")
public class MessageController {

    private final KafkaProducer kafkaProducer;

    public MessageController(KafkaProducer kafkaProducer) {
        this.kafkaProducer = kafkaProducer;
    }

    @PostMapping("/publish")
    public ResponseEntity<String> publish(@RequestParam String message) {
        kafkaProducer.sendMessage(message);
        return ResponseEntity.ok("Message sent to Kafka: " + message);
    }
}
```

### REST endpoint

| Item | Value |
|---|---|
| HTTP method | POST |
| Path | /api/v1/kafka/publish |
| Input | Query parameter: message |
| Example input | hello world |
| Response | Plain text |

The original response text is preserved. Because the producer send is asynchronous, this immediate response does not prove that the broker stored the record or that the consumer handled it. For a truthful confirmed-success API, use the alternative in Section 17.

---

## 11. Kafka consumer

**File:** `src/main/java/com/example/kafkademo/consumer/KafkaConsumer.java`

```java
package com.example.kafkademo.consumer;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class KafkaConsumer {

    @KafkaListener(
            topics = "${app.kafka.topic}",
            groupId = "${spring.kafka.consumer.group-id}"
    )
    public void consume(String message) {
        System.out.println("Received message from Kafka: " + message);
    }
}
```

### Explanation

- @KafkaListener registers a listener endpoint with Spring Kafka.
- topics subscribes to demo-topic through the custom property.
- groupId identifies demo-group.
- The container manages the Kafka consumer poll loop.
- StringDeserializer converts the record value into a String before invoking consume().
- The listener prints each received record.

With the original one-partition topic, at most one member of the conventional demo-group can own that partition at a time. Separate consumer groups can independently read the same retained records.

---

## 12. Main application

**File:** `src/main/java/com/example/kafkademo/KafkaDemoApplication.java`

```java
package com.example.kafkademo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class KafkaDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(KafkaDemoApplication.class, args);
    }
}
```

The main package contains the subpackages with the producer, consumer, controller and topic configuration. Spring component scanning detects them.

---

## 13. Start Kafka and run the application

### Step 1: Start the broker

Ensure a local Kafka broker is initialized and running at:

```text
localhost:9092
```

Use your existing Kafka installation or Docker-based lab. Installation and storage initialization vary by Kafka version; follow the official quickstart for your distribution.

From the Kafka installation directory, verify connectivity:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

Use the corresponding Windows scripts where supplied, if running on Windows.

### Step 2: Start Spring Boot

In the project directory:

```bash
mvn spring-boot:run
```

Or run KafkaDemoApplication in your IDE.

### Step 3: Verify topic creation

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \\
  --describe --topic demo-topic
```

Expected topic structure: one partition, one replica, assuming a new topic and appropriate permissions.

---

## 14. Test the producer API

### Postman

1. Select POST.
2. Enter the URL:

```text
http://localhost:8080/api/v1/kafka/publish?message=hello%20world
```

3. Click Send.

The request uses a query parameter, so a JSON request body is not required.

### cURL

```bash
curl -X POST "http://localhost:8080/api/v1/kafka/publish?message=hello%20world"
```

### PowerShell

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri "http://localhost:8080/api/v1/kafka/publish?message=hello%20world"
```

### Expected REST response

```text
Message sent to Kafka: hello world
```

### Expected producer console

```text
Producing message: hello world
```

### Expected consumer console after successful delivery

```text
Received message from Kafka: hello world
```

These are expected illustrative outputs, not execution logs captured from a running broker.

---

## 15. Verify messages and consumer group

From a separate terminal:

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \\
  --topic demo-topic --group demo-inspection --from-beginning \\
  --property print.partition=true --property print.offset=true
```

Using demo-inspection rather than demo-group makes the console consumer an independent reader of retained messages.

Inspect application consumer progress:

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \\
  --describe --group demo-group
```

Review partition, current offset, log-end offset and lag. Reading records does not delete them. Retention policies control how long they are available.

---

## 16. Complete internal execution flow

```text
Postman / REST client
         |
POST /publish?message=hello world
         |
MessageController
         |
KafkaProducer.sendMessage(message)
         |
KafkaTemplate.send(topic, message)
         |
StringSerializer
         |
Producer selects Partition 0
         |
Kafka Broker stores record and assigns offset
         |
Consumer group demo-group polls assigned partition
         |
StringDeserializer
         |
KafkaConsumer.consume(message)
         |
Print received message
         |
Container manages consumer progress
```

### What happens when the application starts?

1. Spring Boot initializes its context.
2. Spring configures the web server and Kafka infrastructure.
3. KafkaAdmin can create demo-topic through the NewTopic bean.
4. Spring Kafka starts the listener container.
5. The consumer joins demo-group and receives partition assignments.
6. The REST controller accepts messages.
7. The consumer reads published records when they become available.

The application and broker execute asynchronously. An HTTP response and a consumer console message can appear at different times.

---

## 17. Optional: handle producer acknowledgements

The original demo is intentionally simple. A preferred reliability improvement is to return the send future and respond only after it completes successfully.

Replace the producer's sendMessage() method with:

```java
import java.util.concurrent.CompletableFuture;
import org.springframework.kafka.support.SendResult;

// Method inside KafkaProducer
public CompletableFuture<SendResult<String, String>> sendMessage(String message) {
    System.out.println("Producing message: " + message);
    return kafkaTemplate.send(topicName, message);
}
```

Replace the controller's publish() method with:

```java
import java.util.concurrent.CompletableFuture;

// Method inside MessageController
@PostMapping("/publish")
public CompletableFuture<ResponseEntity<String>> publish(
        @RequestParam String message) {
    return kafkaProducer.sendMessage(message)
            .thenApply(result -> ResponseEntity.ok(
                    "Message published to Kafka: " + message +
                    " | Partition: " + result.getRecordMetadata().partition() +
                    " | Offset: " + result.getRecordMetadata().offset()
            ));
}
```

Both replacements must be made together. Exceptions propagate as errors rather than being silently reported as publication success. A real API should provide controlled error responses and suitable request deadlines.

Optional reliability properties:

```properties
spring.kafka.producer.acks=all
spring.kafka.producer.properties.enable.idempotence=true
```

With the demo's replication factor 1, acknowledgements cannot provide redundancy across brokers. Producer success also does not establish that downstream processing is complete.

---

## 18. Optional: send keyed messages and control offsets

### Keyed publishing

The original example sends no explicit key. To publish with a key:

```java
kafkaTemplate.send(topicName, "customer-101", message);
```

With multiple partitions and stable keyed partitioning, related records using the same key generally map to the same partition.

### Consumer commit strategy

For a deliberate record-level acknowledgement example, add:

```properties
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=record
```

The non-transactional listener container then handles commits following successful record processing. Production business operations should be idempotent because failures before a commit may cause redelivery.

### Try additional partitions

For an isolated new lab topic, change TopicBuilder.partitions(1) to partitions(3) and optionally configure spring.kafka.listener.concurrency=3.

This permits three partition owners in one conventional consumer group, subject to assignments. Changing an existing topic's partition count can remap keyed records and requires careful review.

---

## 19. Troubleshooting

| Problem | Possible cause and remedy |
|---|---|
| Connection refused on port 9092 | Start Kafka and verify its listener address |
| Bootstrap connects but later sends fail | Check advertised.listeners and network accessibility |
| demo-topic does not exist | Check KafkaAdmin configuration, permissions and broker logs |
| Topic creation fails | Ensure replication factor is no greater than eligible brokers |
| Port 8080 already in use | Change server.port and update the test URL |
| HTTP 400 on publish | Include the required message query parameter |
| HTTP success but no consumer log | Check asynchronous send errors, topic and group configuration |
| Older messages are not read | Existing group offsets take precedence over earliest; use an independent lab group |
| Serialization failure | Ensure both sides use compatible String serializers |
| Consumer receives repeated message | Check delivery/retry and offset behavior |
| More consumer instances but no speedup | One partition permits only one active owner for this group |

Do not use the lab's unrestricted network configuration or message logging in production without reviewing security and data sensitivity.

---

## 20. Concepts, interview questions and summary

### Key concepts covered

| Concept | Purpose |
|---|---|
| Kafka Broker | Stores and serves records at the configured endpoint |
| Topic | demo-topic organizes messages |
| Partition | Ordered shard of a topic |
| Producer | Publishes messages |
| KafkaTemplate | Spring Kafka producer abstraction |
| StringSerializer | Converts a String into bytes |
| Consumer | Reads and processes records |
| Consumer Group | demo-group shares partition ownership |
| StringDeserializer | Converts record bytes into String |
| @KafkaListener | Declares a managed listener |
| TopicBuilder | Builds a NewTopic definition |
| KafkaAdmin | Supports administrative topic creation |
| Offset | Position of a record within a partition |

### Interview questions

**1. Why do we use KafkaTemplate?**  
It wraps the Kafka producer API and provides convenient message publication and completion handling for Spring applications.

**2. Why is @KafkaListener used?**  
It declares a consumer endpoint whose polling and listener invocation are managed by Spring Kafka.

**3. Does the controller need to call the consumer directly?**  
No. The producer publishes to Kafka, and the consumer independently reads the topic.

**4. Why do we use StringSerializer and StringDeserializer?**  
The payload is a String, while Kafka transports bytes.

**5. What is bootstrap-servers?**  
The initial list of Kafka endpoints from which clients discover cluster metadata.

**6. What does demo-group mean?**  
It identifies a conventional consumer group with independently tracked progress.

**7. Does earliest restart consumption from the beginning every time?**  
No. It is a fallback when no valid committed offset exists.

**8. Why is the topic configured with one partition and one replica?**  
For a simple one-broker demonstration without replication-based redundancy.

**9. Is KafkaTemplate.send blocking until acknowledgement?**  
Normally it returns a future asynchronously, although metadata or buffer acquisition can block the initial call.

**10. Does the original API response prove the broker received the message?**  
No. It returns before the send future completes. The alternative in Section 17 handles the confirmed result.

**11. Can multiple consumer applications read the same topic?**  
Yes, if they use independent group IDs and the records remain available.

**12. Are consumed records automatically deleted?**  
No. Kafka retention and cleanup policies determine data removal.

### Summary

This minimal demo illustrates the full producer-to-consumer flow:

```text
REST API -> Producer -> KafkaTemplate -> Kafka topic
         -> Consumer group -> @KafkaListener -> Console
```

The business payload is intentionally a simple String. Subsequent lessons can extend it with Java DTOs, JSON serialization, partition keys, multiple consumer groups, retries, DLTs and reliable business processing.

### Official references

- Spring Initializr: https://start.spring.io/
- Apache Kafka quickstart: https://kafka.apache.org/quickstart/
- Spring Kafka sending messages: https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html
- Spring Kafka 4 quick tour: https://docs.spring.io/spring-kafka/reference/4.0/quick-tour.html
- Spring Boot 4 build systems: https://docs.spring.io/spring-boot/4.0/reference/using/build-systems.html

**Validation note:** The code and command examples are provided as instructional Markdown; the application has not been compiled or connected to a live Kafka broker during this conversion.

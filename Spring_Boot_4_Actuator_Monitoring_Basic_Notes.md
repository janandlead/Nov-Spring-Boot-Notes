# Spring Boot 4.x Actuator & Monitoring – Basic Demo

Beginner-friendly training notes using a simple standalone Spring Boot application. This version has only Spring Web MVC and Actuator dependencies; no database, login, separate metrics exporter or additional infrastructure is required.

## 1. Introduction to Spring Boot Actuator

Spring Boot Actuator provides operational features to monitor and inspect a running Spring Boot application through management endpoints. It helps teams understand the application's health, configuration, performance and availability.

| Business REST API | Actuator endpoint |
| --- | --- |
| Implements business functionality | Provides operational information |
| Example: /api/orders | Example: /actuator/health |
| Called by application clients | Used by developers, operators and monitoring systems |

### Why use Actuator?

- Check if the application is running and its dependencies are healthy.
- Monitor JVM memory, CPU usage, thread counts and garbage collection.
- Observe HTTP request count and response duration.
- Add custom health checks and application-specific measurements.
- Provide health signals used by deployment platforms.
- Diagnose problems without writing a separate monitoring API.

Actuator provides observations and health signals. It does not automatically store historical metrics, generate alerts or restart applications.

## 2. Demo architecture

```mermaid
flowchart LR
    C["Client / Postman"] --> A["Spring Boot MVC :8090"]
    A --> H["/api/hello"]
    H --> M["Micrometer counter"]
    A --> E["Actuator endpoints"]
    M --> E
    E --> Health["/actuator/health"]
    E --> Info["/actuator/info"]
    E --> Metrics["/actuator/metrics"]
```

## 3. Technology stack and project structure

| Technology | Version / choice |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.0.11 |
| Spring Web | Spring MVC |
| Monitoring | Spring Boot Actuator with built-in Micrometer metrics |
| Build | Maven |
| Port | 8090 |

The demo binds to localhost (127.0.0.1) because its endpoints are not authenticated.

```text
actuator-monitoring-basic-demo/
├── pom.xml
├── README.md
└── src/main/
    ├── java/com/example/monitoring/
    │   ├── MonitoringApplication.java
    │   ├── controller/HelloController.java
    │   └── health/DemoDependencyHealthIndicator.java
    └── resources/application.yml
```

## 4. Maven dependencies

Create a Maven project with Spring Initializr or open the supplied project in IntelliJ IDEA. Select Spring Web MVC and Spring Boot Actuator. No explicit dependency for the basic Micrometer registry is needed.

### Complete pom.xml

File: `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.11</version>
        <relativePath/>
    </parent>
    <groupId>com.example</groupId>
    <artifactId>actuator-monitoring-basic-demo</artifactId>
    <version>1.0.0</version>
    <properties>
        <java.version>21</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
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

## 5. Main class

### MonitoringApplication.java

File: `src/main/java/com/example/monitoring/MonitoringApplication.java`

```java
package com.example.monitoring;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MonitoringApplication {

    public static void main(String[] args) {
        SpringApplication.run(MonitoringApplication.class, args);
    }
}
```

## 6. Configure application.yml

The default Actuator web exposure includes only health. For this local training example, explicitly expose health, info and metrics. Limit actuator access to read-only operations.

### Complete application.yml

File: `src/main/resources/application.yml`

```yaml
server:
  address: 127.0.0.1
  port: 8090

spring:
  application:
    name: actuator-monitoring-basic-demo
  lifecycle:
    timeout-per-shutdown-phase: 20s

management:
  endpoints:
    access:
      max-permitted: read-only
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,demoDependency
  info:
    env:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}

info:
  app:
    name: Actuator Monitoring Demo
    version: 1.0.0
    description: Simple Spring Boot monitoring example

demo:
  dependency:
    available: ${DEMO_DEPENDENCY_AVAILABLE:true}
```

### Explanation of important properties

| Property | Purpose |
| --- | --- |
| server.address | Listens only on the local machine. |
| server.port | Configures the HTTP port. |
| spring.application.name | Defines the application name. |
| management.endpoints.web.exposure.include | Selects Actuator endpoints available over HTTP. |
| management.endpoints.access.max-permitted | Restricts Actuator access to read-only operations. |
| management.endpoint.health.show-details | Shows detailed health information in this local demo. |
| management.endpoint.health.probes.enabled | Enables readiness and liveness health groups. |
| management.endpoint.health.group.readiness.include | Adds the simulated critical dependency to readiness. |
| management.info.env.enabled | Enables the info contributor for info.* properties. |
| info.app.* | Defines non-sensitive application metadata. |
| management.metrics.tags.application | Adds application name as a common metric tag. |

### Equivalent application.properties

Use this instead of YAML if preferred. Do not keep conflicting configuration in both files.

```properties
server.address=127.0.0.1
server.port=8090
spring.application.name=actuator-monitoring-basic-demo
spring.lifecycle.timeout-per-shutdown-phase=20s

management.endpoints.access.max-permitted=read-only
management.endpoints.web.exposure.include=health,info,metrics

management.endpoint.health.show-details=always
management.endpoint.health.probes.enabled=true
management.endpoint.health.group.readiness.include=readinessState,demoDependency

management.info.env.enabled=true
management.metrics.tags.application=${spring.application.name}
info.app.name=Actuator Monitoring Demo
info.app.version=1.0.0
info.app.description=Simple Spring Boot monitoring example

demo.dependency.available=${DEMO_DEPENDENCY_AVAILABLE:true}
```

## 7. Simple REST controller and custom metric

The hello API gives students an endpoint to call repeatedly. The controller increments a Micrometer Counter every time it runs. Spring Boot also automatically records standard HTTP request timers.

### HelloController.java

File: `src/main/java/com/example/monitoring/controller/HelloController.java`

```java
package com.example.monitoring.controller;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
public class HelloController {

    private final Counter helloRequests;

    public HelloController(MeterRegistry registry) {
        this.helloRequests = Counter.builder("demo.hello.requests")
                .description("Number of requests handled by the hello endpoint")
                .register(registry);
    }

    @GetMapping("/api/hello")
    public Map<String, String> hello() {
        helloRequests.increment();
        return Map.of("message", "Hello from Actuator Demo");
    }
}
```

Expected response from GET http://localhost:8090/api/hello:

```json
{"message":"Hello from Actuator Demo"}
```

The counter represents calls that reach this method, not unique users. It resets when the application process restarts.

## 8. Health endpoint

GET http://localhost:8090/actuator/health

Health reports the combined status of registered health contributors. Depending on application dependencies, Spring Boot can provide contributors for disk space, databases, Redis and other systems.

| Status | Meaning |
| --- | --- |
| UP | Healthy |
| DOWN | Failed health check |
| OUT_OF_SERVICE | Not currently available to serve |
| UNKNOWN | Status could not be established |

By default, DOWN and OUT_OF_SERVICE map to HTTP 503. UP and UNKNOWN normally map to HTTP 200. HTTP status mappings can be changed.

Typical simplified UP response:

```json
{
  "status": "UP",
  "components": {
    "demoDependency": {
      "status": "UP",
      "details": {
        "dependency": "available"
      }
    }
  }
}
```

Additional contributors such as diskSpace and availability states may be present. This example omits them for readability. UP does not guarantee that all business requests will succeed.

### Custom health indicator

A custom check implements HealthIndicator. Boot 4 uses package org.springframework.boot.health.contributor. The training implementation simulates a critical dependency using a Boolean configuration setting; it does not connect to an external service.

### DemoDependencyHealthIndicator.java

File: `src/main/java/com/example/monitoring/health/DemoDependencyHealthIndicator.java`

```java
package com.example.monitoring.health;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.health.contributor.Health;
import org.springframework.boot.health.contributor.HealthIndicator;
import org.springframework.stereotype.Component;

@Component("demoDependency")
public class DemoDependencyHealthIndicator implements HealthIndicator {

    private final boolean available;

    public DemoDependencyHealthIndicator(
            @Value("${demo.dependency.available:true}") boolean available) {
        this.available = available;
    }

    @Override
    public Health health() {
        if (available) {
            return Health.up()
                    .withDetail("dependency", "available")
                    .build();
        }

        return Health.down()
                .withDetail("dependency", "unavailable")
                .build();
    }
}
```

The component is named demoDependency. It is included in the aggregate health report and explicitly added to the readiness group.

### Simulate a failure

Stop the application. In PowerShell:

```powershell
$env:DEMO_DEPENDENCY_AVAILABLE = "false"
mvn spring-boot:run
```

Then inspect:

- /actuator/health: expected DOWN and HTTP 503.
- /actuator/health/readiness: expected DOWN and HTTP 503.
- /actuator/health/liveness: expected UP if the application is otherwise functioning.

Stop the process and set DEMO_DEPENDENCY_AVAILABLE=true before restarting to restore the expected healthy state. A production indicator should check the actual dependency with bounded timeouts and avoid exposing sensitive details.

## 9. Info endpoint

GET http://localhost:8090/actuator/info

The info endpoint describes the application, not its runtime health. The demo reads info.app.* configuration because management.info.env.enabled is true.

Example response:

```json
{
  "app": {
    "name": "Actuator Monitoring Demo",
    "version": "1.0.0",
    "description": "Simple Spring Boot monitoring example"
  }
}
```

Additional build or Git metadata can be supplied using the corresponding generated resources and info contributors. Keep all info fields non-sensitive.

## 10. Metrics overview

GET http://localhost:8090/actuator/metrics

Micrometer is the instrumentation library used by Spring Boot to collect metrics. The metrics endpoint lists available meter names and lets you inspect registered measurements by name. Spring Boot provides basic in-process metrics without an external registry.

### Metrics types

| Type | Meaning | Example |
| --- | --- | --- |
| Counter | Cumulative number of events | Requests handled |
| Gauge | Current sampled value | Memory used or queue size |
| Timer | Count and duration of timed events | API response time |
| DistributionSummary | Distribution of non-time values | Response sizes |

### Important JVM and application metrics

| Meter name | Purpose |
| --- | --- |
| jvm.memory.used | JVM memory used, in bytes |
| jvm.memory.max | Maximum JVM memory by pool, in bytes where defined |
| jvm.gc.pause | GC pause time measurements |
| jvm.threads.live | Live thread count |
| process.cpu.usage | Recent process CPU usage, generally a fraction |
| system.cpu.usage | Recent system CPU usage, generally a fraction |
| process.uptime | Application process uptime |
| http.server.requests | HTTP request counts and timings |
| demo.hello.requests | Custom count of hello requests |

Meters may vary depending on JVM, runtime and registered binders. Some become available only after the corresponding operation occurs.

### Read a specific meter

```text
http://localhost:8090/actuator/metrics/jvm.memory.used
http://localhost:8090/actuator/metrics/process.cpu.usage
http://localhost:8090/actuator/metrics/jvm.threads.live
http://localhost:8090/actuator/metrics/http.server.requests
```

To filter HTTP measurements by the route, use:

```text
http://localhost:8090/actuator/metrics/http.server.requests?tag=uri:/api/hello
```

For memory pool information, inspect availableTags and then filter by a supported tag, e.g. area:heap.

### Test custom metric

Call /api/hello three times after startup, then request /actuator/metrics/demo.hello.requests. The expected illustrative response is:

```json
{
  "name": "demo.hello.requests",
  "description": "Number of requests handled by the hello endpoint",
  "measurements": [
    {"statistic": "COUNT", "value": 3.0}
  ],
  "availableTags": [
    {"tag": "application", "values": ["actuator-monitoring-basic-demo"]}
  ]
}
```

### HTTP request timing

A Timer may report COUNT, TOTAL_TIME and MAX. If COUNT=10 and TOTAL_TIME=0.5 seconds, average latency is 0.5/10 = 0.05 seconds (50 ms). MAX is not p95. Local metric inspection is useful for learning and troubleshooting, but historical dashboards, percentiles across many instances and reliable alerting require additional instrumentation or a monitoring backend.

Avoid unbounded labels such as order IDs, customer IDs or request IDs. Do not add sensitive data to metric labels.

## 11. Exposing and limiting Actuator endpoints

By default only health is exposed over HTTP. Expose individual endpoint IDs rather than using a wildcard.

```yaml
management:
  endpoints:
    access:
      max-permitted: read-only
    web:
      exposure:
        include: health,info,metrics
```

Endpoint access governs which operations are permitted. Web exposure governs which endpoints are reachable over HTTP. Read-only access does not authenticate callers and is not a security boundary.

| Endpoint | Description | Included in demo? |
| --- | --- | --- |
| /actuator/health | Health checks | Yes |
| /actuator/info | App metadata | Yes |
| /actuator/metrics | Metrics | Yes |
| /actuator/beans | Application bean listing | No |
| /actuator/env | Environment properties | No |
| /actuator/loggers | Logger details and configuration | No |
| /actuator/threaddump | Thread dump | No |
| /actuator/heapdump | Heap snapshot | No |
| /actuator/mappings | Request mappings | No |
| /actuator/shutdown | Requests shutdown when explicitly permitted | No |

### Local-only safety

There is no authentication in this demo. Keep server.address=127.0.0.1, expose only necessary endpoints and avoid placing secrets in application metadata. In production, restrict management traffic through suitable network controls and authentication/authorization; avoid public detailed health information or sensitive diagnostic endpoints.

## 12. Run the application and test

Prerequisites: Java 21 and Maven. Extract the ZIP, open the directory in your IDE and run:

```bash
mvn spring-boot:run
```

No user credentials or external services are required.

| Test | URL | Expected result |
| --- | --- | --- |
| Hello API | http://localhost:8090/api/hello | 200; greeting |
| Health | http://localhost:8090/actuator/health | 200; UP by default |
| Info | http://localhost:8090/actuator/info | 200; metadata |
| Metrics | http://localhost:8090/actuator/metrics | 200; meter list |
| Memory usage | http://localhost:8090/actuator/metrics/jvm.memory.used | 200; memory measurements |
| Hello counter | http://localhost:8090/actuator/metrics/demo.hello.requests | 200; count |
| Liveness | http://localhost:8090/actuator/health/liveness | 200; normally UP |
| Readiness | http://localhost:8090/actuator/health/readiness | 200; normally UP |
| Unexposed management endpoint | http://localhost:8090/actuator/env | Normally 404 |

Try the GET endpoints with your browser or Postman. Use No Auth in Postman. On Windows PowerShell you can use curl.exe explicitly:

```bash
curl -i http://localhost:8090/api/hello
curl -i http://localhost:8090/actuator/health
curl -i http://localhost:8090/actuator/info
curl -i http://localhost:8090/actuator/metrics
curl -i http://localhost:8090/actuator/metrics/demo.hello.requests
```

Call the hello endpoint again and check the counter. Try the failed dependency simulation in Section 8 and compare the three health endpoints.

## 13. Application monitoring basics

| Signal | What to measure | Example |
| --- | --- | --- |
| Traffic | Request rate | Requests per second |
| Errors | Failed requests | HTTP 5xx error ratio |
| Latency | Response duration | Average or p95 latency |
| Saturation | Resource pressure | CPU, heap, threads or connection pools |

Metrics are numerical observations. Logs record events and errors. Traces follow requests across components. Actuator helps inspect numerical metrics and health, but the local registry does not store an operational history across restarts.

### Troubleshooting example

If a microservice responds slowly:

1. Check /actuator/health for dependency problems.
2. Call /actuator/metrics/http.server.requests to inspect request duration.
3. Inspect process.cpu.usage and jvm.memory.used.
4. Look at GC pauses and live threads.
5. Compare with recent errors and application logs.
6. Investigate slow database or downstream calls if applicable.

These measurements point to possible cause categories; they do not by themselves prove the root cause.

## 14. Production readiness

Production readiness means the application can serve traffic reliably and can be operated and supported safely.

### Health probes

| Probe | Question | Typical platform action on failure |
| --- | --- | --- |
| Liveness | Is the process functioning? | May restart the instance after thresholds. |
| Readiness | Can it receive traffic now? | Removes instance from service endpoints until ready. |
| Startup | Has initialization completed? | Delays liveness checking while startup is in progress. |

```mermaid
flowchart TD
    A["Start application"] --> L{"Liveness UP?"}
    L -->|No| R["Platform may restart"]
    L -->|Yes| Q{"Readiness UP?"}
    Q -->|No| W["Do not route traffic"]
    Q -->|Yes| T["Accept requests"]
    W --> Q
```

Do not routinely include shared external dependencies in liveness checks; restarts may worsen a shared dependency outage. Include dependencies in readiness only when refusing traffic is the intended behavior. A startup probe is configured at the deployment platform; there is no standard separate Actuator startup health probe.

### Production readiness checklist

- Define availability and latency expectations.
- Configure sensible timeouts for dependencies.
- Monitor health, errors, latency and resource utilization.
- Plan graceful shutdown and traffic draining.
- Keep diagnostics and management traffic restricted.
- Establish alerting and incident ownership.
- Use centralized logs and monitoring when operating multiple instances.
- Test dependency failures and resource pressure before release.

## 15. Troubleshooting

| Problem | Resolution |
| --- | --- |
| Application does not start | Check Java/Maven version and dependency resolution. |
| Port 8090 is busy | Stop the conflicting application or change server.port. |
| Metrics or info returns 404 | Check Actuator dependency and web exposure list. |
| /actuator/info is empty | Enable management.info.env.enabled and define info metadata. |
| HTTP meter missing | Call /api/hello before checking the meter. |
| Health details missing | Check management.endpoint.health.show-details=always in the local demo. |
| Readiness reports DOWN | Check demo.dependency.available and application readiness. |
| Counter is reset after restart | In-process counters do not persist across restarts. |

## 16. Student exercises and interview questions

### Exercises

1. Start the application and inspect health, info and metrics.
2. Call the hello API five times and check the custom counter.
3. Inspect heap memory and process CPU usage.
4. Compare HTTP request count and average response time.
5. Simulate a failed dependency and compare liveness and readiness.
6. Remove info from the exposure list, restart, and observe the endpoint response.

### Interview questions

1. Why do microservices use Spring Boot Actuator?
2. What is the difference between health and info?
3. What is Micrometer?
4. What is the difference between Counter, Gauge and Timer?
5. How do you expose Actuator endpoints?
6. How do you add a custom health indicator?
7. How do you create a custom metric?
8. What is the difference between liveness and readiness?
9. Does Actuator alone retain historical metric data?
10. How can you investigate a slow REST API?
11. Why should sensitive management endpoints not be publicly exposed?

## 17. Official references

- [Spring Boot 4.0 Actuator documentation](https://docs.spring.io/spring-boot/4.0/reference/actuator/endpoints.html)
- [Spring Boot 4.0 metrics documentation](https://docs.spring.io/spring-boot/4.0/reference/actuator/metrics.html)
- [Spring Boot 4 HealthIndicator API](https://docs.spring.io/spring-boot/4.0/api/java/org/springframework/boot/health/contributor/HealthIndicator.html)
- [Micrometer documentation](https://docs.micrometer.io/)

---

**Verification:** The POM and YAML were parsed and the source archive was checked. Maven is unavailable in the creation environment, so compile/run validation remains pending. Expected responses and metric values are illustrative.

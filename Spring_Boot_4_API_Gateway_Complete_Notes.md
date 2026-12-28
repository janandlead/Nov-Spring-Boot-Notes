# Spring Boot 4.x – API Gateway with Spring Cloud Gateway

## 1. Introduction

An API Gateway is a single entry point through which clients access multiple backend microservices. Instead of calling every service directly, the client sends requests to the gateway. The gateway determines the destination and forwards the request.

Example: In an e-commerce application, order and inventory operations are handled by separate microservices.

### Without an API Gateway

The client needs to know the URL and port of each service:

- Order Service: `http://localhost:8081/api/orders/101`
- Inventory Service: `http://localhost:8082/api/inventory/101`

### With an API Gateway

The client uses a common base URL:

- Orders: `http://localhost:8080/api/orders/101`
- Inventory: `http://localhost:8080/api/inventory/101`

The gateway forwards each request to its corresponding service.

## 2. Why use an API Gateway?

- Provides a single entry point for clients.
- Hides backend service addresses from clients when services are appropriately isolated.
- Centralizes routing and cross-cutting responsibilities.
- Can integrate authentication, authorization, rate limiting, logging, metrics and resilience.
- Can integrate service discovery and client-side load balancing.
- Allows backend services to evolve without requiring clients to know their internal locations.

> Routing alone does not automatically enable security, load balancing, rate limiting or fault tolerance. Configure these capabilities separately as needed.

## 3. Architecture

```mermaid
flowchart TD
    C["Client / Postman"] --> G["API Gateway :8080"]
    G -->|"/api/orders/**"| O["Order Service :8081"]
    G -->|"/api/inventory/**"| I["Inventory Service :8082"]
    O -->|Response| G
    I -->|Response| G
    G -->|Response| C
```

| Application | Port | Responsibility |
|---|---:|---|
| API Gateway | 8080 | Receives and routes requests |
| Order Service | 8081 | Handles order operations |
| Inventory Service | 8082 | Handles inventory operations |

The example uses static HTTP URLs; a discovery server is not required.

## 4. Version compatibility

This tutorial uses the reactive Spring Cloud Gateway Server WebFlux variant.

| Component | Version |
|---|---|
| Java | 17 or above; Java 21 is a suitable choice |
| Spring Boot | 4.0.x |
| Spring Framework | 7.0.x |
| Spring Cloud | 2025.1.x |
| Spring Cloud Gateway | 5.0.x |

The complete Maven example below uses Spring Boot 4.0.11 and Spring Cloud 2025.1.6, a documented compatible pair. Let Spring Cloud's BOM manage Gateway's dependency version. For other Boot 4.x release lines, check the Spring Cloud compatibility matrix rather than assuming every version is interchangeable.

## 5. Maven project configuration

Create a Maven project named `api-gateway` with Gateway Server WebFlux and Actuator. Use [Spring Initializr](https://start.spring.io/) or the following example POM.

### pom.xml

```xml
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
    <artifactId>api-gateway</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>api-gateway</name>

    <properties>
        <java.version>21</java.version>
        <spring-cloud.version>2025.1.6</spring-cloud.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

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

Avoid adding a Spring MVC/Servlet web starter to this reactive gateway. Spring Cloud Gateway also provides a separate MVC implementation with different configuration namespaces.

### Main class

File: `src/main/java/com/example/gateway/ApiGatewayApplication.java`

```java
package com.example.gateway;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ApiGatewayApplication {

    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
```

No controller or custom Java routing class is required for these configuration-based routes.

## 6. Route configuration in application.yml

File: `src/main/resources/application.yml`

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway

  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: order-service
              uri: http://localhost:8081
              predicates:
                - Path=/api/orders/**

            - id: inventory-service
              uri: http://localhost:8082
              predicates:
                - Path=/api/inventory/**

management:
  endpoint:
    gateway:
      access: read-only

  endpoints:
    web:
      exposure:
        include: health,info,gateway
```

## 7. Equivalent application.properties

Use this alternative instead of the YAML file if you prefer properties syntax.

```properties
server.port=8080
spring.application.name=api-gateway

# Order Service
spring.cloud.gateway.server.webflux.routes[0].id=order-service
spring.cloud.gateway.server.webflux.routes[0].uri=http://localhost:8081
spring.cloud.gateway.server.webflux.routes[0].predicates[0]=Path=/api/orders/**

# Inventory Service
spring.cloud.gateway.server.webflux.routes[1].id=inventory-service
spring.cloud.gateway.server.webflux.routes[1].uri=http://localhost:8082
spring.cloud.gateway.server.webflux.routes[1].predicates[0]=Path=/api/inventory/**

# Actuator
management.endpoint.gateway.access=read-only
management.endpoints.web.exposure.include=health,info,gateway
```

## 8. Understanding the configuration properties

| Property | Purpose |
|---|---|
| `server.port` | Gateway's HTTP listening port |
| `spring.application.name` | Logical name of the gateway application |
| `spring.cloud.gateway.server.webflux.routes` | List of reactive gateway routes |
| `id` | Identifier of a route, which should be unique |
| `uri` | Destination service URI |
| `predicates` | Conditions used to match incoming requests |
| `Path` | Path-based route predicate; the wildcard matches nested path segments |
| `filters` | Optional request/response processing for a route |
| `management.endpoint.gateway.access` | Access level for the Gateway actuator endpoint |
| `management.endpoints.web.exposure.include` | Actuator endpoints exposed over HTTP |

### Route, predicate and filter

- **Route:** A destination together with matching conditions and optional filters.
- **Predicate:** Determines whether the incoming request matches a route, e.g. based on path, HTTP method, host or headers.
- **Filter:** Processes a matching request or its response, e.g. adding headers or modifying the path.

The configured path predicates do not restrict HTTP methods. GET, POST, PUT, PATCH and DELETE can all match a route if the path matches; the backend decides which methods it supports.

Multiple predicates on the same route are combined using logical AND.

## 9. Execution flow

For this request:

```http
GET http://localhost:8080/api/orders/101
```

1. The client calls the gateway on port 8080.
2. Gateway checks the incoming path against the configured route predicates.
3. The path matches `/api/orders/**`.
4. Gateway selects the `order-service` route.
5. Gateway forwards the request to `http://localhost:8081/api/orders/101`.
6. Order Service processes the request.
7. Gateway returns the backend response to the client.

The same routing process sends inventory requests to port 8082. No path rewriting is configured, so the backend must support the same path as the original request. Requests with no matching route normally return HTTP 404.

## 10. Sample backend endpoints

Use these examples if you do not already have the Order and Inventory services. Each backend is a separate Spring Boot application with a REST web dependency (for example, Spring Web MVC) and its own main application class.

### Order Service

Backend `application.properties`:

```properties
spring.application.name=order-service
server.port=8081
```

```java
import java.util.Map;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping("/{id}")
    public Map<String, Object> getOrder(@PathVariable("id") long id) {
        return Map.of("orderId", id, "status", "CREATED");
    }
}
```

### Inventory Service

Backend `application.properties`:

```properties
spring.application.name=inventory-service
server.port=8082
```

```java
import java.util.Map;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/inventory")
public class InventoryController {

    @GetMapping("/{id}")
    public Map<String, Object> getInventory(@PathVariable("id") long id) {
        return Map.of("productId", id, "availableQuantity", 50);
    }
}
```

These controllers return demonstration data; no database is required.

## 11. Running and testing

Start the Order Service, Inventory Service and API Gateway in separate processes or IDE run configurations. For each Maven project, run:

```bash
mvn spring-boot:run
```

First test the backends directly, then test via the gateway.

| Test | URL | Expected result |
|---|---|---|
| Order direct | http://localhost:8081/api/orders/101 | Order JSON |
| Inventory direct | http://localhost:8082/api/inventory/101 | Inventory JSON |
| Order via gateway | http://localhost:8080/api/orders/101 | Same Order JSON |
| Inventory via gateway | http://localhost:8080/api/inventory/101 | Same Inventory JSON |
| Gateway routes | http://localhost:8080/actuator/gateway/routes | Configured routes |
| Gateway health | http://localhost:8080/actuator/health | Health status |
| Gateway info | http://localhost:8080/actuator/info | Configured application info (may be empty) |
| Unknown path | http://localhost:8080/api/unknown | Normally HTTP 404 |

Example commands (also usable with curl.exe on Windows):

```bash
curl -i http://localhost:8080/api/orders/101
curl -i http://localhost:8080/api/inventory/101
curl -i http://localhost:8080/actuator/gateway/routes
curl -i http://localhost:8080/actuator/health
```

Expected demonstration responses (JSON property order may differ):

```json
{"orderId":101,"status":"CREATED"}
```

```json
{"productId":101,"availableQuantity":50}
```

## 12. Monitoring the API Gateway

The `/actuator/gateway` endpoint is disabled by default. To inspect routes using HTTP, configure both its access and exposure:

```yaml
management:
  endpoint:
    gateway:
      access: read-only
  endpoints:
    web:
      exposure:
        include: health,info,gateway
```

| Endpoint | Purpose |
|---|---|
| GET /actuator/health | Application health |
| GET /actuator/info | Application information |
| GET /actuator/gateway/routes | Configured routes |
| GET /actuator/gateway/routes/order-service | Inspect the Order Service route |
| GET /actuator/gateway/globalfilters | Inspect registered global filters |

The read-only setting allows route inspection without granting route mutation or refresh access. It is not authentication; restrict actuator access in production.

## 13. Old vs new configuration

| Older Gateway configuration | Spring Cloud Gateway 5.x WebFlux |
|---|---|
| `spring-cloud-starter-gateway` | `spring-cloud-starter-gateway-server-webflux` |
| `spring.cloud.gateway.routes` | `spring.cloud.gateway.server.webflux.routes` |
| `spring.cloud.gateway.default-filters` | `spring.cloud.gateway.server.webflux.default-filters` |
| `spring.cloud.gateway.discovery.locator.enabled` | `spring.cloud.gateway.server.webflux.discovery.locator.enabled` |
| Legacy `management.endpoint.gateway.enabled=true` | `management.endpoint.gateway.access=read-only` for inspection |

The legacy enabled flag and read-only access are not identical: read-only deliberately disables mutation operations. Use the modern namespace in new applications.

## 14. Optional route filter examples

### Add a request header

Add the following under the order route at the same indentation as `predicates`:

```yaml
filters:
  - AddRequestHeader=X-Gateway, api-gateway
```

The backend receives the added header. Do not treat such a header alone as proof of identity or authentication.

### Strip an external path prefix

If a backend exposes `/orders/101` instead of `/api/orders/101`, a route can remove the first path segment:

```yaml
filters:
  - StripPrefix=1
```

This changes the forwarded path from `/api/orders/101` to `/orders/101`. Do not add this filter to the original example because its backend expects the full path.

### Restrict a route to particular HTTP methods

```yaml
predicates:
  - Path=/api/orders/**
  - Method=GET
```

Only GET requests matching the path will match this route. Leave the original predicates unchanged if all supported backend methods must remain accessible.

## 15. Static routing vs service discovery

| Static routing (this tutorial) | Discovery-based routing |
|---|---|
| URI: `http://localhost:8081` | URI: `lb://order-service` |
| Address and port are explicit | Service name is resolved to an instance |
| No registry needed | Requires instance discovery or supplier configuration |
| Useful for simple local demos | Useful for dynamically scaled services |

When using an `lb://` URI, configure Spring Cloud LoadBalancer and the appropriate service instance discovery mechanism. Changing the URI alone is not sufficient.

## 16. Troubleshooting

| Problem | Possible cause / resolution |
|---|---|
| Gateway starts but no routes match | Check the WebFlux property prefix and YAML indentation; inspect the actuator route list. |
| HTTP 404 | Check the path predicate, backend controller mapping and any configured path filters. Test the backend directly. |
| Connection refused or 5xx | Verify the destination service is running on the configured address and port. |
| Port already in use | Stop the conflicting process or choose an unused port. |
| Gateway actuator endpoint returns 404 | Verify the Actuator dependency, endpoint access and web exposure settings. |
| Dependency compatibility failure | Use a compatible Spring Boot and Spring Cloud BOM pair. |
| Reactive gateway conflicts with MVC | Remove servlet/MVC web starters from the gateway project, or deliberately use the Gateway Server MVC variant. |
| Routes work locally but fail in Docker | Inside a container, localhost refers to that container. Use the target container's network hostname or appropriate service address. |

## 17. Production best practices

- Secure public routes and management endpoints with appropriate authentication and authorization.
- Restrict network access to backend services where appropriate.
- Use HTTPS and manage secrets outside source control.
- Set connection and response timeouts based on service requirements.
- Configure rate limits and circuit breakers when needed; avoid unbounded retries.
- Centralize logs, metrics and tracing while avoiding logging sensitive data.
- Use environment-specific destination addresses or discovery.
- Keep gateway logic lightweight; business logic belongs in backend services.

## 18. Interview and revision questions

1. What is an API Gateway and why do microservices use one?
2. What is the difference between a route, a predicate and a filter?
3. What is the new WebFlux route property in Spring Cloud Gateway 5.x?
4. Does the gateway modify the request path by default?
5. How do you inspect the configured gateway routes?
6. What is the difference between static routing and discovery-based routing?
7. What is the difference between Gateway Server WebFlux and Gateway Server MVC?
8. What happens if the destination service stops or no route matches?
9. Why should gateway actuator access be read-only for monitoring?
10. Does configuring a route automatically secure the backend service?

## 19. Official references

- [Spring Cloud Gateway 5.0 – Configuration](https://docs.spring.io/spring-cloud-gateway/reference/5.0/spring-cloud-gateway-server-webflux/configuration.html)
- [Spring Cloud Gateway 5.0 – Configuration properties](https://docs.spring.io/spring-cloud-gateway/reference/5.0/configprops.html)
- [Spring Cloud Gateway 5.0 – Actuator API](https://docs.spring.io/spring-cloud-gateway/reference/5.0/spring-cloud-gateway-server-webflux/actuator-api.html)
- [Spring Cloud 2025.1 – Release train reference](https://docs.spring.io/spring-cloud-release/reference/2025.1/index.html)
- [Spring Cloud 2025.1.6 release announcement](https://spring.io/blog/2026/12/18/spring-cloud-2025-1-6-has-been-released/)
- [Spring Initializr](https://start.spring.io/)

---

**Scope:** Spring Boot 4.0.x, Spring Cloud Gateway 5.0.x, Server WebFlux. The configuration follows the official documentation; the sample applications have not been executed in a live Spring runtime as part of creating these notes.

# Spring Boot 4.x – Swagger / OpenAPI with Order Service

## 1. Learning objectives

This practical guide demonstrates how to integrate Swagger UI and OpenAPI with a real microservice that receives order requests, checks inventory using OpenFeign, and persists orders using Spring Data JPA and PostgreSQL.

The example is the separate `order-service-swagger` project, derived from [the original Order Service repository](https://github.com/janandlead/order-service). The original repository remains unchanged.

By the end of this guide, students should be able to:

- Explain Swagger, OpenAPI and Springdoc.
- Configure a compatible Swagger dependency for Spring Boot 4.
- Document REST endpoints, DTOs and HTTP responses.
- Test the actual Order Service API through Swagger UI.
- Expose OpenAPI documentation through an existing Spring Cloud Gateway.
- Understand the request flow, dependencies and common errors.

## 2. What are Swagger, OpenAPI and Springdoc?

| Term | Meaning |
| --- | --- |
| OpenAPI | Standard, machine-readable format for describing HTTP APIs, including operations, parameters, request bodies, responses and security. |
| Swagger UI | Interactive web interface that renders an OpenAPI document and allows users to send real HTTP requests. |
| Springdoc OpenAPI | Library that derives an OpenAPI document from Spring Boot controllers, DTOs and annotations, and optionally provides Swagger UI. |

Swagger does not implement business logic, authentication or database operations. It documents and provides a client interface to your existing REST endpoints.

### Why use it?

- Automatically generate documentation from controller mappings and model classes.
- Test endpoints from a browser without manually building requests in Postman.
- Provide a shared API contract to frontend developers and consumers.
- Display request validation, response schemas and HTTP status codes.
- Support API documentation across multiple microservices.

## 3. Technology stack and compatibility

| Technology | Project version / choice |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.0.11 |
| Spring Framework | 7.x (managed by Boot) |
| Spring Cloud | 2025.1.6 |
| Springdoc OpenAPI | 3.0.3 |
| REST stack | Spring MVC |
| Inter-service communication | OpenFeign |
| Persistence | Spring Data JPA / PostgreSQL |
| Integration testing | H2 and local stub Inventory Service |
| Build | Maven |

The original GitHub repository used Spring Boot 3.3.5. This copy updates the Maven configuration to Boot 4.0.x and the corresponding Spring Cloud release train. Springdoc 3.0.x targets Boot 4.0.x; use Springdoc 2.x with compatible Boot 3.x projects. For another Boot minor version, consult the Springdoc compatibility matrix.

## 4. Architecture

```mermaid
flowchart LR
    C["Swagger UI / Postman"] --> O["Order Service :8081"]
    O --> F["OpenFeign InventoryClient"]
    F --> I["Inventory Service :8082"]
    O --> R["OrderRepository"]
    R --> D[("PostgreSQL orderdb_swagger")]
```

| Component | Responsibility |
| --- | --- |
| SwaggerConfig | Describes the OpenAPI document and server URL. |
| OrderController | Receives POST /api/orders and validates the request. |
| OrderService | Checks inventory and creates a confirmed order. |
| InventoryClient | Calls the existing Inventory Service. |
| OrderRepository | Persists the order in its own database. |
| GlobalExceptionHandler | Maps business and validation exceptions to HTTP responses. |

The service only checks availability. It does not reserve or decrement inventory, and it does not implement a distributed transaction or circuit breaker. Repeated successful POST requests can create separate orders.

## 5. Project structure

```text
order-service-swagger/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/javacodeex/order/
    │   │   ├── OrderServiceApplication.java
    │   │   ├── client/InventoryClient.java
    │   │   ├── config/SwaggerConfig.java
    │   │   ├── controller/OrderController.java
    │   │   ├── dto/
    │   │   ├── entity/Order.java
    │   │   ├── exception/
    │   │   ├── repository/OrderRepository.java
    │   │   └── service/OrderService.java
    │   └── resources/application.properties
    └── test/java/com/javacodeex/order/
        └── OrderServiceIntegrationTest.java
```

## 6. Maven dependencies and configuration

The Springdoc WebMVC UI starter is appropriate because this backend uses Spring MVC. The API Gateway in our earlier example uses WebFlux and requires its own WebFlux starter instead.

Dependency management imports the Spring Cloud BOM so individual Spring Cloud modules do not need explicit versions. The PostgreSQL driver is used at runtime; H2 is included only for tests.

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

    <groupId>com.javacodeex</groupId>
    <artifactId>order-service-swagger</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>order-service-swagger</name>
    <description>Standalone order microservice</description>

    <properties>
        <java.version>21</java.version>
        <spring-cloud.version>2025.1.6</spring-cloud.version>
        <springdoc.version>3.0.3</springdoc.version>
    </properties>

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

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>${springdoc.version}</version>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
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

## 7. Application properties

The default HTTP port is 8081. Database credentials and service URLs can be overridden using environment variables. This copy defaults to a separate `orderdb_swagger` database to protect the original application's local data.

### Complete application.properties

File: `src/main/resources/application.properties`

```properties
spring.application.name=order-service

server.port=${SERVER_PORT:8081}

spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/orderdb_swagger}
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD:}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

inventory.service.url=${INVENTORY_SERVICE_URL:http://localhost:8082}

# Swagger / OpenAPI
springdoc.api-docs.enabled=true
springdoc.api-docs.path=/v3/api-docs
springdoc.swagger-ui.enabled=true
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.swagger-ui.disable-swagger-default-url=true
springdoc.paths-to-match=/api/**
```

| Property | Description |
| --- | --- |
| springdoc.api-docs.enabled | Toggles OpenAPI document generation. |
| springdoc.api-docs.path | JSON documentation path. |
| springdoc.swagger-ui.enabled | Toggles Swagger UI. |
| springdoc.swagger-ui.path | Entry URL for the Swagger interface. |
| springdoc.swagger-ui.disable-swagger-default-url | Avoids loading the default Petstore example. |
| springdoc.paths-to-match | Limits documentation to REST endpoints under /api/. |
| inventory.service.url | URL used by OpenFeign to check stock. |
| spring.jpa.hibernate.ddl-auto | Updates the database schema in this local training project. |

In production, prefer versioned database migrations, protected management/documentation endpoints, and environment-managed secrets rather than relying on automatic schema updates.

## 8. Main application

### OrderServiceApplication.java

File: `src/main/java/com/javacodeex/order/OrderServiceApplication.java`

```java
package com.javacodeex.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.openfeign.EnableFeignClients;

@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

`@SpringBootApplication` enables Spring Boot auto-configuration and component scanning. `@EnableFeignClients` enables the InventoryClient proxy.

## 9. Configure Swagger

Springdoc can generate the document without a Java configuration class. This project's configuration class adds meaningful metadata and explicitly uses a relative server URL.

### SwaggerConfig.java

File: `src/main/java/com/javacodeex/order/config/SwaggerConfig.java`

```java
package com.javacodeex.order.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.servers.Server;
import java.util.List;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SwaggerConfig {

    @Bean
    public OpenAPI orderServiceOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("Order Service API")
                        .version("1.0")
                        .description("Create orders with inventory validation and PostgreSQL persistence"))
                // Relative URL supports both direct access and a same-origin API Gateway.
                .servers(List.of(new Server().url("/").description("Current server")));
    }
}
```

The relative server URL `/` means that the API is called at the current server's root. It works for direct requests to the Order Service and same-origin gateway requests when the gateway forwards both the documentation and the order API. If you deploy under a non-root base path, adjust the server URL accordingly.

## 10. Document request and response models

### OrderRequest.java

File: `src/main/java/com/javacodeex/order/dto/OrderRequest.java`

```java
package com.javacodeex.order.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

import java.math.BigDecimal;

public record OrderRequest(
        @Schema(description = "Inventory product code", example = "P1004")
        @NotBlank String productCode,
        @Schema(description = "Requested quantity", example = "2")
        @NotNull @Positive Integer quantity,
        @Schema(description = "Order unit price", example = "75000")
        @NotNull @Positive BigDecimal price
) {
}
```

### OrderResponse.java

File: `src/main/java/com/javacodeex/order/dto/OrderResponse.java`

```java
package com.javacodeex.order.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record OrderResponse(
        Long orderId,
        String productCode,
        Integer quantity,
        BigDecimal price,
        String status,
        LocalDateTime createdAt
) {
}
```

The request requires a nonblank product code and positive, non-null quantity and price. Swagger's `@Schema` describes fields and example values; Jakarta Validation annotations enforce actual runtime validation when the controller uses `@Valid`.

## 11. Document REST APIs

### OrderController.java

File: `src/main/java/com/javacodeex/order/controller/OrderController.java`

```java
package com.javacodeex.order.controller;

import com.javacodeex.order.dto.OrderRequest;
import com.javacodeex.order.dto.OrderResponse;
import com.javacodeex.order.service.OrderService;
import com.javacodeex.order.exception.GlobalExceptionHandler.ErrorResponse;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/orders")
@Tag(name = "Order Management", description = "Place orders after checking inventory availability")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @Operation(summary = "Place an order",
            description = "Validate the request, check available inventory, and persist a confirmed order.")
    @ApiResponses({
            @ApiResponse(responseCode = "201", description = "Order created",
                    content = @Content(schema = @Schema(implementation = OrderResponse.class))),
            @ApiResponse(responseCode = "400", description = "Invalid order request",
                    content = @Content(schema = @Schema(implementation = ErrorResponse.class))),
            @ApiResponse(responseCode = "409", description = "Product not found or insufficient stock",
                    content = @Content(schema = @Schema(implementation = ErrorResponse.class))),
            @ApiResponse(responseCode = "503", description = "Inventory service unavailable",
                    content = @Content(schema = @Schema(implementation = ErrorResponse.class)))
    })
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse placeOrder(@Valid @RequestBody OrderRequest request) {
        return orderService.placeOrder(request);
    }
}
```

| Annotation | Purpose |
| --- | --- |
| @Tag | Groups related operations under a named section. |
| @Operation | Describes the endpoint's summary and purpose. |
| @ApiResponses | Groups the documented responses. |
| @ApiResponse | Describes an individual HTTP status and response. |
| @Content | Defines the structure of a response body. |
| @Schema | Describes a model or declares its implementation class. |
| @Parameter | Documents an individual parameter (use when needed). |
| @Hidden | Excludes a controller or operation from documentation (use when needed). |
| @SecurityRequirement | Documents an applicable security scheme; it does not enforce authorization. |

The actual project exposes POST /api/orders. GET, PUT and DELETE operations are not implemented, so Swagger should not be expected to display them.

## 12. Inter-service communication and business logic

### InventoryClient.java

File: `src/main/java/com/javacodeex/order/client/InventoryClient.java`

```java
package com.javacodeex.order.client;

import com.javacodeex.order.dto.InventoryResponse;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;

@FeignClient(name = "inventory-service", url = "${inventory.service.url}")
public interface InventoryClient {

    @GetMapping("/api/inventory/{productCode}")
    InventoryResponse checkStock(
            @PathVariable("productCode") String productCode,
            @RequestParam("quantity") Integer quantity
    );
}
```

### InventoryResponse.java

File: `src/main/java/com/javacodeex/order/dto/InventoryResponse.java`

```java
package com.javacodeex.order.dto;

public record InventoryResponse(
        String productCode,
        String productName,
        Integer availableQuantity,
        boolean available
) {
}
```

### OrderService.java

File: `src/main/java/com/javacodeex/order/service/OrderService.java`

```java
package com.javacodeex.order.service;

import com.javacodeex.order.client.InventoryClient;
import com.javacodeex.order.dto.InventoryResponse;
import com.javacodeex.order.dto.OrderRequest;
import com.javacodeex.order.dto.OrderResponse;
import com.javacodeex.order.entity.Order;
import com.javacodeex.order.exception.InsufficientStockException;
import com.javacodeex.order.exception.InventoryServiceUnavailableException;
import com.javacodeex.order.repository.OrderRepository;
import feign.FeignException;
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;

@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryClient inventoryClient;

    public OrderService(OrderRepository orderRepository, InventoryClient inventoryClient) {
        this.orderRepository = orderRepository;
        this.inventoryClient = inventoryClient;
    }

    public OrderResponse placeOrder(OrderRequest request) {
        InventoryResponse inventoryResponse;
        try {
            inventoryResponse = inventoryClient.checkStock(request.productCode(), request.quantity());
        } catch (FeignException exception) {
            if (exception.status() == 404) {
                throw new InsufficientStockException("Product not found: " + request.productCode());
            }
            throw new InventoryServiceUnavailableException(
                    "Inventory service is currently unavailable", exception);
        }

        if (!inventoryResponse.available()) {
            throw new InsufficientStockException(
                    "Insufficient stock for product: " + request.productCode());
        }

        Order order = new Order(
                request.productCode(),
                request.quantity(),
                request.price(),
                "CONFIRMED",
                LocalDateTime.now()
        );
        Order savedOrder = orderRepository.save(order);
        return toResponse(savedOrder);
    }

    private OrderResponse toResponse(Order order) {
        return new OrderResponse(
                order.getId(),
                order.getProductCode(),
                order.getQuantity(),
                order.getPrice(),
                order.getStatus(),
                order.getCreatedAt()
        );
    }
}
```

### Request execution

```mermaid
sequenceDiagram
    participant U as Swagger UI
    participant C as OrderController
    participant S as OrderService
    participant I as Inventory Service
    participant D as PostgreSQL
    U->>C: POST /api/orders
    C->>C: Validate order request
    C->>S: placeOrder(request)
    S->>I: GET /api/inventory/P1004?quantity=2
    I-->>S: InventoryResponse
    alt Available
        S->>D: Insert confirmed order
        D-->>S: Saved entity and generated ID
        S-->>C: OrderResponse
        C-->>U: 201 Created
    else Insufficient stock or product not found
        S-->>U: 409 Conflict via exception handler
    else Downstream Feign failure
        S-->>U: 503 Service Unavailable via exception handler
    end
```

## 13. Persistence and database model

### Order.java

File: `src/main/java/com/javacodeex/order/entity/Order.java`

```java
package com.javacodeex.order.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String productCode;

    @Column(nullable = false)
    private Integer quantity;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal price;

    @Column(nullable = false)
    private String status;

    @Column(nullable = false)
    private LocalDateTime createdAt;

    protected Order() {
    }

    public Order(String productCode, Integer quantity, BigDecimal price, String status, LocalDateTime createdAt) {
        this.productCode = productCode;
        this.quantity = quantity;
        this.price = price;
        this.status = status;
        this.createdAt = createdAt;
    }

    public Long getId() { return id; }
    public String getProductCode() { return productCode; }
    public Integer getQuantity() { return quantity; }
    public BigDecimal getPrice() { return price; }
    public String getStatus() { return status; }
    public LocalDateTime getCreatedAt() { return createdAt; }
}
```

### OrderRepository.java

File: `src/main/java/com/javacodeex/order/repository/OrderRepository.java`

```java
package com.javacodeex.order.repository;

import com.javacodeex.order.entity.Order;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
```

The database stores the generated ID, product code, quantity, price, order status and creation timestamp. Inventory data belongs to Inventory Service and is not accessed through the Order Service database.

## 14. Error handling

### GlobalExceptionHandler.java

File: `src/main/java/com/javacodeex/order/exception/GlobalExceptionHandler.java`

```java
package com.javacodeex.order.exception;

import feign.FeignException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.validation.ConstraintViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<ErrorResponse> handleInsufficientStock(
            InsufficientStockException exception, HttpServletRequest request) {
        return response(HttpStatus.CONFLICT, "INSUFFICIENT_STOCK", exception.getMessage(), request);
    }

    @ExceptionHandler(InventoryServiceUnavailableException.class)
    public ResponseEntity<ErrorResponse> handleInventoryUnavailable(
            InventoryServiceUnavailableException exception, HttpServletRequest request) {
        return response(HttpStatus.SERVICE_UNAVAILABLE, "SERVICE_UNAVAILABLE", exception.getMessage(), request);
    }

    @ExceptionHandler(FeignException.class)
    public ResponseEntity<ErrorResponse> handleFeignFailure(
            FeignException exception, HttpServletRequest request) {
        return response(HttpStatus.SERVICE_UNAVAILABLE, "SERVICE_UNAVAILABLE",
                "Inventory service is currently unavailable", request);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException exception, HttpServletRequest request) {
        String message = exception.getBindingResult().getFieldErrors().stream()
                .findFirst()
                .map(error -> error.getField() + ": " + error.getDefaultMessage())
                .orElse("Request validation failed");
        return response(HttpStatus.BAD_REQUEST, "VALIDATION_ERROR", message, request);
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ErrorResponse> handleConstraintViolation(
            ConstraintViolationException exception, HttpServletRequest request) {
        return response(HttpStatus.BAD_REQUEST, "VALIDATION_ERROR", exception.getMessage(), request);
    }

    private ResponseEntity<ErrorResponse> response(HttpStatus status, String error,
                                                    String message, HttpServletRequest request) {
        return ResponseEntity.status(status)
                .body(new ErrorResponse(LocalDateTime.now(), status.value(), error, message, request.getRequestURI()));
    }

    public record ErrorResponse(LocalDateTime timestamp, int status, String error, String message, String path) {
    }
}
```

| Scenario | Expected status | Error code |
| --- | --- | --- |
| Valid order with stock available | 201 | Successful OrderResponse |
| Blank product code, zero quantity or missing price | 400 | VALIDATION_ERROR |
| Product missing or insufficient stock | 409 | INSUFFICIENT_STOCK |
| Inventory Service call fails | 503 | SERVICE_UNAVAILABLE |

Malformed JSON can also return HTTP 400 via Spring's default error handling; the custom validation schema is not guaranteed for every possible error.

## 15. Running locally – step by step

Prerequisites: Java 21, Maven 3.9+, PostgreSQL and the existing Inventory Service running at port 8082. Extract the new project ZIP and open its Maven project in IntelliJ IDEA, Eclipse, or VS Code.

### Create a separate database

```sql
CREATE DATABASE orderdb_swagger;
```

### Configure credentials and start the application

Windows PowerShell:

```powershell
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "your-local-password"
$env:DB_URL = "jdbc:postgresql://localhost:5432/orderdb_swagger"
$env:INVENTORY_SERVICE_URL = "http://localhost:8082"
mvn spring-boot:run
```

Linux/macOS:

```bash
export DB_PASSWORD='your-local-password'
mvn spring-boot:run
```

Hibernate creates or updates the table when the app starts. The database itself must already exist. Stop the original Order Service if it already listens on port 8081; alternatively use SERVER_PORT=8083 and configure the gateway to use that port.

## 16. Testing with Swagger UI

Open [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html).

1. Expand Order Management.
2. Expand POST /api/orders.
3. Select Try it out.
4. Enter the sample request below, replacing the product code with an available inventory product if needed.
5. Click Execute and inspect the response body, status and headers.

```json
{
  "productCode": "P1004",
  "quantity": 2,
  "price": 75000
}
```

Illustrative successful response (actual ID and timestamp will differ):

```json
{
  "orderId": 1,
  "productCode": "P1004",
  "quantity": 2,
  "price": 75000,
  "status": "CONFIRMED",
  "createdAt": "2026-12-28T16:00:00"
}
```

An example validation error when quantity is zero:

```json
{
  "timestamp": "2026-12-28T16:00:00",
  "status": 400,
  "error": "VALIDATION_ERROR",
  "message": "quantity: must be greater than 0",
  "path": "/api/orders"
}
```

Actual validation messages and timestamps can differ.

| URL | Purpose |
| --- | --- |
| http://localhost:8081/swagger-ui.html | Interactive Swagger UI |
| http://localhost:8081/swagger-ui/index.html | Swagger UI page |
| http://localhost:8081/v3/api-docs | OpenAPI JSON |
| http://localhost:8081/v3/api-docs.yaml | OpenAPI YAML |
| http://localhost:8081/api/orders | POST order API |

To verify persistence, connect to orderdb_swagger and query:

```sql
SELECT * FROM orders ORDER BY id DESC;
```

Do not execute a POST against a production environment merely to inspect Swagger; successful requests may create real records.

## 17. Centralized Swagger with an existing API Gateway

With gateway aggregation, the client loads a single Swagger UI from the gateway, which fetches each service's OpenAPI document through its own documentation route.

```mermaid
flowchart TD
    U["Swagger UI :8080"] --> G["API Gateway :8080"]
    G -->|"/order-service/v3/api-docs"| O["Order Service :8081"]
    G -->|"/inventory-service/v3/api-docs"| I["Inventory Service :8082"]
    G -->|"/api/orders/**"| O
    G -->|"/api/inventory/**"| I
```

### Gateway dependency

Add this dependency to the existing Boot 4.0.x WebFlux API Gateway, not to the MVC Order Service:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webflux-ui</artifactId>
    <version>3.0.3</version>
</dependency>
```

### Gateway application.yml

Merge the following routes and Swagger configuration into the existing gateway file. This complete example assumes the Inventory Service independently provides /v3/api-docs; if it does not, omit its documentation route and Swagger URL until Swagger has been added there. The new Order Service ZIP does not contain the Gateway or Inventory Service.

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

            - id: order-service-docs
              uri: http://localhost:8081
              predicates:
                - Path=/order-service/v3/api-docs
              filters:
                - SetPath=/v3/api-docs

            - id: inventory-service-docs
              uri: http://localhost:8082
              predicates:
                - Path=/inventory-service/v3/api-docs
              filters:
                - SetPath=/v3/api-docs

springdoc:
  swagger-ui:
    path: /swagger-ui.html
    disable-swagger-default-url: true
    urls:
      - name: Order Service
        url: /order-service/v3/api-docs
      - name: Inventory Service
        url: /inventory-service/v3/api-docs

management:
  endpoint:
    gateway:
      access: read-only
  endpoints:
    web:
      exposure:
        include: health,info,gateway
```

### How aggregation works

1. Client opens http://localhost:8080/swagger-ui.html.
2. Swagger offers the configured service definitions in a dropdown.
3. Selecting Order Service requests /order-service/v3/api-docs from the gateway.
4. SetPath changes the forwarded request to /v3/api-docs on port 8081.
5. The backend returns its OpenAPI JSON to Swagger.
6. Try it out calls POST /api/orders using the relative server URL, so the request passes through the gateway's normal business API route.

The backend definitions remain independent; the dropdown does not merge all operations into a single OpenAPI document. Configure a gateway-compatible server URL for each service used through the gateway.

## 18. Integration tests

The included tests use a random local application port, an in-memory H2 database and a stub Inventory Service implemented with the JDK HTTP server. They are intended to test the API without starting PostgreSQL or the separate Inventory Service.

Run:

```bash
mvn clean verify
```

| Test | Expected result |
| --- | --- |
| openApiContainsOrderEndpoint | 200; JSON includes Order Service API and /api/orders |
| swaggerUiIsAvailable | 200; UI HTML is served |
| confirmsOrderWhenStockIsAvailable | 201; confirmed order |
| rejectsInvalidQuantity | 400 |
| rejectsUnavailableProduct | 409 |

The tests are supplied in the project but have not been executed in the creation environment because Maven was unavailable. POM XML and ZIP integrity were checked. Run the build and integration tests locally to verify dependency resolution and runtime behavior.

## 19. Common problems and solutions

| Problem | What to check |
| --- | --- |
| Swagger returns 404 | Ensure the MVC Swagger starter is present, the UI is enabled, and the app is on the right port. |
| No operations appear | Check controller scanning, path mappings, and springdoc.paths-to-match. |
| Dependency failure | Verify Boot, Spring Cloud BOM and Springdoc versions match; do not mix Boot 3 and Boot 4 libraries. |
| PostgreSQL connection refused | Start PostgreSQL and verify DB_URL, credentials and port. |
| Database does not exist | Create orderdb_swagger. |
| Port 8081 already in use | Stop the original app or set SERVER_PORT and update gateway URLs. |
| POST returns 409 | Ensure the product exists and available stock meets the requested quantity. |
| POST returns 503 | Check the Inventory Service process, URL, endpoint and network connectivity. |
| Gateway fails to load API definition | Check each direct /v3/api-docs URL, gateway route predicates and SetPath filter. |
| Swagger calls the wrong host | Check the OpenAPI servers field and the app's base path. |
| 401/403 after adding security | Configure authorized access to docs and actual API routes; don't simply disable authentication in production. |

## 20. Production best practices

- Restrict Swagger UI and OpenAPI endpoints to authorized users, or disable them for environments where they are unnecessary.
- Use HTTPS and environment-managed credentials.
- Document valid DTO fields, schemas, status codes and error responses.
- Validate API requests on the server, not only in Swagger.
- Keep API documentation consistent with actual controller implementation.
- Avoid publishing sensitive internal endpoints or secrets in examples.
- Treat POST order retries carefully; add explicit idempotency support if required.
- Use database migrations and design inventory reservations or distributed consistency explicitly for a production ordering system.

## 21. Interview questions

1. What is the difference between Swagger UI and OpenAPI?
2. How does Springdoc generate documentation?
3. Which dependency is required for Spring Boot 4.0.x with Spring MVC?
4. What is the difference between WebMVC UI and WebFlux UI starters?
5. What is the purpose of @Operation, @ApiResponse and @Schema?
6. Does @Schema perform runtime validation?
7. How do you expose API documentation through an API Gateway?
8. Why do we configure a relative OpenAPI server URL?
9. How do you disable Swagger in production?
10. What is the difference between the Order Service's 400, 409 and 503 responses?

## 22. References

- [Springdoc OpenAPI documentation](https://springdoc.org/)
- [Springdoc getting started](https://springdoc.org/getting-started.html)
- [Spring Cloud 2025.1 reference](https://docs.spring.io/spring-cloud-release/reference/2025.1/index.html)
- [Spring Cloud Gateway configuration](https://docs.spring.io/spring-cloud-gateway/reference/5.0/configprops.html)
- [Original Order Service repository](https://github.com/janandlead/order-service)

---

**Training scope:** This guide documents the new standalone Order Service with Swagger. The optional centralized Gateway configuration is an integration example, not an additional application included in the ZIP.

# Spring Boot 3.3.5 – Swagger and OpenAPI Integration

## 1. Introduction

Swagger UI is an interactive browser-based interface for exploring, documenting and testing REST APIs. OpenAPI is the standard format that describes REST endpoints, parameters, request bodies, response schemas and status codes. Springdoc automatically generates an OpenAPI specification from a Spring Boot application.

### Why use Swagger?

- Automatically generate REST API documentation.
- Test API endpoints without needing Postman.
- Understand request and response formats.
- Improve collaboration between frontend and backend developers.
- Simplify API integration for microservices.

## 2. Version Compatibility

For **Spring Boot 3.3.5**, use **Springdoc OpenAPI 2.6.0**.

| Spring Boot | Springdoc OpenAPI |
|---|---|
| 4.x | 3.x |
| 3.5.x | 2.8.x–2.10.x |
| 3.4.x | 2.7.x–2.8.x |
| **3.3.x** | **2.6.x** |
| 3.2.x | 2.3.x–2.5.x |
| 3.1.x | 2.2.x |
| 3.0.x | 2.0.x–2.1.x |

The examples use Java 17, Maven, Spring MVC and no Spring Security or custom context path.

## 3. Create a Spring Boot Project

Using [Spring Initializr](https://start.spring.io/), or your IDE, create a Maven project with:

- Group: `com.example`
- Artifact: `swagger-demo`
- Packaging: Jar
- Spring Boot: 3.3.5
- Java: 17
- Dependency: Spring Web

If the older Spring Boot version is not offered in the generator, set it manually in the Maven parent.

### Project Structure

```text
swagger-demo/
├── pom.xml
└── src/main/
    ├── java/com/example/demo/
    │   ├── SwaggerDemoApplication.java
    │   ├── controller/EmployeeController.java
    │   └── config/SwaggerConfig.java
    └── resources/
        ├── application.properties
        └── application-prod.properties
```

## 4. Maven Configuration

### pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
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
    <artifactId>swagger-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- Spring MVC and embedded web server -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- OpenAPI specification and Swagger UI -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.6.0</version>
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

For an existing Spring Boot MVC project, simply add the Springdoc dependency. No `@EnableSwagger2` annotation is required.

## 5. Main Application Class

### SwaggerDemoApplication.java

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SwaggerDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(SwaggerDemoApplication.class, args);
    }
}
```

## 6. Create a REST Controller

### EmployeeController.java

```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    @GetMapping
    public List<String> getEmployees() {
        return List.of("Anand", "Ravi", "Rahul");
    }

    @GetMapping("/{id}")
    public String getEmployee(@PathVariable("id") Long id) {
        return "Employee ID: " + id;
    }

    @PostMapping
    public String createEmployee(@RequestBody String name) {
        return "Employee created: " + name;
    }

    @PutMapping("/{id}")
    public String updateEmployee(@PathVariable("id") Long id,
                                 @RequestBody String name) {
        return "Employee updated: " + name;
    }

    @DeleteMapping("/{id}")
    public String deleteEmployee(@PathVariable("id") Long id) {
        return "Employee deleted: " + id;
    }
}
```

This is a simple documentation demo. The endpoints return sample data and messages; they do not persist employee records in a database.

### REST Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | /api/employees | Get all employees |
| GET | /api/employees/{id} | Get employee by ID |
| POST | /api/employees | Create an employee (demo) |
| PUT | /api/employees/{id} | Update an employee (demo) |
| DELETE | /api/employees/{id} | Delete an employee (demo) |

## 7. Run the Application

```bash
mvn spring-boot:run
```

Open the following URLs in your browser.

| Resource | URL |
|---|---|
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| Alternative Swagger URL | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| OpenAPI YAML | http://localhost:8080/v3/api-docs.yaml |

Springdoc automatically discovers the REST endpoints. You do not need a separate configuration class or Swagger annotations to enable the default documentation.

## 8. Test APIs Using Swagger UI

1. Open http://localhost:8080/swagger-ui/index.html.
2. Expand the Employee Controller section.
3. Select an endpoint, such as GET /api/employees.
4. Click **Try it out**.
5. Enter any required parameters or request body.
6. Click **Execute**.
7. Verify the request URL, HTTP status code and response body.

### GET all employees

Request:

```http
GET /api/employees
```

Expected response: HTTP 200 OK

```json
["Anand", "Ravi", "Rahul"]
```

### GET employee by ID

Request: GET /api/employees/101

Expected response:

```text
Employee ID: 101
```

### POST employee

Enter a plain-text employee name (for example, Anand) as the request body, using text/plain if offered.

Expected response:

```text
Employee created: Anand
```

These demo methods return HTTP 200 by default. Real create and delete endpoints may use 201 Created and 204 No Content respectively, when applicable.

## 9. Customize Swagger Information (Optional)

### SwaggerConfig.java

```java
package com.example.demo.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.Contact;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SwaggerConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("Employee Management API")
                        .version("1.0")
                        .description("REST APIs for Employee Management")
                        .contact(new Contact()
                                .name("Development Team")
                                .email("support@example.com")));
    }
}
```

Restart the application. Swagger UI will display the configured title, version, description and contact information.

## 10. Important Swagger Annotations

| Annotation | Purpose |
|---|---|
| @Tag | Group and describe related endpoints |
| @Operation | Describe an API operation |
| @ApiResponse | Document an HTTP response |
| @ApiResponses | Document multiple HTTP responses |
| @Parameter | Describe a request parameter |
| @Schema | Describe a DTO or model field |
| @Hidden | Exclude an endpoint or controller from the documentation |

### Example: Document an Employee API

Add these imports to EmployeeController.java:

```java
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.Parameter;
```

Add this annotation above the controller class:

```java
@Tag(name = "Employee Management",
     description = "Employee CRUD Operations")
```

Replace the corresponding GET method with:

```java
@GetMapping
@Operation(
    summary = "Get all employees",
    description = "Returns the list of all employees"
)
@ApiResponse(responseCode = "200",
             description = "Employees retrieved successfully")
public List<String> getEmployees() {
    return List.of("Anand", "Ravi", "Rahul");
}
```

Example parameter documentation:

```java
@GetMapping("/{id}")
@Operation(summary = "Get employee by ID")
public String getEmployee(
        @Parameter(description = "Unique employee ID",
                   example = "101")
        @PathVariable("id") Long id) {
    return "Employee ID: " + id;
}
```

Annotations describe the API contract; they do not change the actual response code, validation logic or behavior of the controller.

## 11. Configure Swagger Properties (Optional)

### application.properties

```properties
server.port=8080

# Enable API documentation and Swagger UI
springdoc.api-docs.enabled=true
springdoc.swagger-ui.enabled=true

# Customize paths
springdoc.api-docs.path=/v3/api-docs
springdoc.swagger-ui.path=/swagger-ui.html

# Scan specific controller packages
springdoc.packages-to-scan=com.example.demo.controller

# Include specific API paths
springdoc.paths-to-match=/api/**
```

| Property | Description |
|---|---|
| springdoc.api-docs.enabled | Enable or disable the OpenAPI endpoint |
| springdoc.swagger-ui.enabled | Enable or disable Swagger UI |
| springdoc.api-docs.path | Customize the OpenAPI specification path |
| springdoc.swagger-ui.path | Customize the Swagger UI entry path |
| springdoc.packages-to-scan | Limit controller discovery to packages |
| springdoc.paths-to-match | Limit the documented URL paths |

These settings are optional. Defaults are sufficient for the basic application.

## 12. How Swagger Works Internally

```mermaid
flowchart TD
    A[Spring Boot REST Controllers] --> B[Springdoc OpenAPI]
    B --> C[Generate OpenAPI specification]
    C --> D["/v3/api-docs (JSON)"]
    D --> E[Swagger UI]
    E --> F[Developer tests REST APIs]
    F --> A
```

1. Springdoc examines controller mappings, method parameters, response models and relevant annotations.
2. It generates the OpenAPI specification.
3. The specification is exposed through the API documentation endpoint.
4. Swagger UI reads the specification and renders the interactive documentation.
5. When the developer clicks Execute, Swagger UI sends an actual HTTP request to the REST endpoint.

## 13. Swagger vs OpenAPI vs Postman

| Feature | Swagger UI | OpenAPI | Postman |
|---|---|---|---|
| Purpose | Interactive API documentation and testing | API description standard | API development and testing tool |
| Format | Browser interface | JSON or YAML | Application with collections |
| Usage | Explore and execute documented endpoints | Describe API contracts | Create requests, tests and workflows |

## 14. Production Considerations

If the API documentation is not needed in production, disable both endpoints.

### application-prod.properties

```properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Activate the production profile:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

Alternatively, in a production application that needs documentation, restrict access through the application's security configuration or network controls. Disabling Swagger does not secure the underlying REST endpoints.

## 15. Common Issues and Solutions

| Issue | Possible Solution |
|---|---|
| Swagger UI returns 404 | Check the dependency, port, context path and whether Swagger UI is enabled. |
| HTTP 401 or 403 | Check the security rules for Swagger and the underlying API. |
| Failed to load API definition | Open /v3/api-docs directly and inspect server logs. |
| No endpoints displayed | Check controller package scanning and springdoc path filters. |
| NoSuchMethodError or compatibility issue | Use the compatible Springdoc version 2.6.0 for Spring Boot 3.3.5 and remove conflicting Swagger dependencies. |

## 16. Summary

- Use springdoc-openapi-starter-webmvc-ui version 2.6.0 for Spring Boot 3.3.5.
- Default Swagger UI is available at /swagger-ui/index.html or /swagger-ui.html.
- OpenAPI JSON is available at /v3/api-docs.
- Custom configuration and documentation annotations are optional.
- Swagger UI can test live APIs directly from the browser.
- Disable or restrict documentation endpoints in production as appropriate.

## References

- [Springdoc OpenAPI v2 documentation and version compatibility](https://springdoc.org/v2/)
- [Getting started with Springdoc OpenAPI v2](https://springdoc.org/v2/getting-started.html)
- [Swagger UI configuration properties](https://springdoc.org/v2/ui-properties.html)

> The source examples are provided for training and have not been executed in this environment.

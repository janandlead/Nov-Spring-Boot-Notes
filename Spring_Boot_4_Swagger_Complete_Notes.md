# Spring Boot 4 – Swagger / OpenAPI Integration

## Student Training Notes

This guide explains how to integrate Swagger into the Spring Boot 4 Employee REST API demo. It uses the same source code and versions as the supplied project.

## 1. What is Swagger?

Swagger UI is a browser-based interface for exploring REST API documentation and sending test requests. Developers and testers can see which endpoints exist, what input they accept and what responses they return.

### Why use Swagger?

- Automatically document REST APIs.
- Understand request parameters, request bodies and response schemas.
- Execute API requests directly from a browser.
- Improve communication between frontend and backend teams.
- Reduce the need to maintain separate API documentation manually.

### Swagger vs OpenAPI vs SpringDoc

| Term | Purpose |
|---|---|
| OpenAPI | A standard machine-readable format for describing HTTP APIs. |
| Swagger UI | An interactive web interface that renders an OpenAPI document. |
| SpringDoc OpenAPI | A library that generates OpenAPI documentation from Spring application mappings and annotations and integrates Swagger UI. |

Swagger UI does not replace automated tests, authentication or business logic. It sends real HTTP requests to the application.

## 2. Demo use case and prerequisites

The application exposes three Employee APIs using hard-coded sample data. There is no database, service layer or Spring Security.

| Component | Version / choice |
|---|---|
| Java | 21 |
| Spring Boot | 4.0.0 |
| SpringDoc OpenAPI | 3.0.0 |
| Build tool | Maven |
| Web framework | Spring MVC |
| Server port | 8080 |

Install JDK 21 and Maven 3.6.3 or later, or use a Maven-enabled IDE. Maven requires access to its dependency repositories. Check installation with:

```bash
java -version
mvn -version
```

Spring Boot 4.0.x uses SpringDoc 3.0.x; do not reuse a SpringDoc 2.x dependency from a Spring Boot 3 application. The versions above are pinned to match this teaching project, rather than claiming to be the latest releases.

## 3. Project structure

```text
swagger-demo/
├── pom.xml
├── README.md
├── .gitignore
└── src/main/
    ├── java/com/example/swagger/
    │   ├── SwaggerDemoApplication.java
    │   ├── config/SwaggerConfig.java
    │   ├── controller/EmployeeController.java
    │   └── model/Employee.java
    └── resources/application.properties
```

## 4. API documentation and execution flow

```mermaid
flowchart TD
    A[Spring MVC Controller and Employee model] --> B[SpringDoc OpenAPI]
    B --> C[OpenAPI document: /v3/api-docs]
    C --> D[Swagger UI in browser]
    E[Developer or tester] --> D
    D -->|Execute HTTP request| F[Spring MVC request handling]
    F --> G[EmployeeController method]
    G -->|JSON response| D
```

1. Spring Boot starts the embedded web server and registers controller mappings.
2. SpringDoc uses mappings, model types and OpenAPI annotations to generate the API description.
3. Swagger UI loads that description and displays operations under their tags.
4. When the user clicks **Execute**, Swagger UI sends a request to the actual REST endpoint.
5. Spring MVC invokes the controller and serializes the returned Java object as JSON.
6. Swagger UI displays the real response status and body.

## 5. Step 1 – Create the Maven project

Use [Spring Initializr](https://start.spring.io/) or import the supplied Maven project. Choose Maven, Java 21 and Spring Boot 4.0.0. Add Spring Web MVC and the compatible SpringDoc starter to the project.


**File: `pom.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.0</version>
        <relativePath/>
    </parent>
    <groupId>com.example</groupId>
    <artifactId>swagger-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>swagger-demo</name>
    <description>Spring Boot 4 Swagger demo</description>
    <properties>
        <java.version>21</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>3.0.0</version>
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


### Dependency explanation

| Dependency / configuration | Purpose |
|---|---|
| spring-boot-starter-parent | Provides Spring Boot dependency and build defaults. |
| spring-boot-starter-webmvc | Provides Spring MVC, JSON support and the default embedded Tomcat runtime. |
| springdoc-openapi-starter-webmvc-ui | Adds automatic OpenAPI documentation and Swagger UI for MVC. |
| spring-boot-maven-plugin | Supports running the application and packaging the executable JAR. |
| java.version | Sets the Java version used by the build. |

Spring Boot 4 favors the new Web MVC starter over the deprecated general Web starter. For basic Swagger integration, the SpringDoc dependency is enough; a separate Swagger configuration class is not mandatory.

## 6. Step 2 – Create the main application


**File: `src/main/java/com/example/swagger/SwaggerDemoApplication.java`**

```java
package com.example.swagger;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SwaggerDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(SwaggerDemoApplication.class, args);
    }
}
```


- `@SpringBootApplication` combines configuration, component scanning and auto-configuration.
- `SpringApplication.run()` starts the Spring application context and embedded server.
- The main class is in the root package, so the controller and config subpackages are discovered automatically.

## 7. Step 3 – Create the Employee model


**File: `src/main/java/com/example/swagger/model/Employee.java`**

```java
package com.example.swagger.model;

public record Employee(Long id, String name, String department) {
}
```


A Java record is a concise way to declare a data carrier. Its components provide the employee ID, name and department. Spring's JSON support maps these components to JSON properties, and SpringDoc also uses the record type to describe the request and response schema.

Example JSON representation:

```json
{
  "id": 1,
  "name": "Anand",
  "department": "IT"
}
```

## 8. Step 4 – Create the REST controller


**File: `src/main/java/com/example/swagger/controller/EmployeeController.java`**

```java
package com.example.swagger.controller;

import com.example.swagger.model.Employee;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@Tag(name = "Employee Management", description = "Employee REST APIs")
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Operation(summary = "Get all employees")
    @GetMapping
    public List<Employee> getEmployees() {
        return List.of(
            new Employee(1L, "Anand", "IT"),
            new Employee(2L, "Ravi", "HR")
        );
    }

    @Operation(summary = "Get employee by ID",
               description = "Returns a sample employee with the requested ID")
    @GetMapping("/{id}")
    public Employee getEmployee(@PathVariable Long id) {
        return new Employee(id, "Anand", "IT");
    }

    @Operation(summary = "Create employee",
               description = "Returns the submitted employee without storing it")
    @PostMapping
    public Employee createEmployee(@RequestBody Employee employee) {
        return employee;
    }
}
```


### Spring MVC annotations

| Annotation | Explanation |
|---|---|
| @RestController | Declares a controller whose return values are written into the HTTP response body. |
| @RequestMapping("/employees") | Sets a common URL prefix for the class. |
| @GetMapping | Handles HTTP GET requests. |
| @PostMapping | Handles HTTP POST requests. |
| @PathVariable | Reads the ID from the URL path. |
| @RequestBody | Converts the incoming JSON request body into an Employee object. |

### Swagger annotations used

| Annotation | Explanation |
|---|---|
| @Tag | Groups operations under Employee Management and provides a description. |
| @Operation | Adds a human-readable summary or description to an operation. |

These annotations improve documentation but do not change the HTTP behavior of the API.

### API behavior

| Method | Endpoint | Actual behavior |
|---|---|---|
| GET | /employees | Returns Anand and Ravi from a fixed list. |
| GET | /employees/{id} | Builds a sample employee with the supplied ID, name Anand and department IT. |
| POST | /employees | Deserializes the submitted employee and returns it without saving anything. |

The POST method returns HTTP 200 by default, not 201 Created. The GET-by-ID method is a demonstration, not a real lookup; it does not check whether an ID exists.

## 9. Step 5 – Customize the OpenAPI information (optional)


**File: `src/main/java/com/example/swagger/config/SwaggerConfig.java`**

```java
package com.example.swagger.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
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
                .description("Employee REST API Documentation"));
    }
}
```


- `@Configuration` marks a configuration class.
- `@Bean` registers an OpenAPI object in the Spring container.
- `Info.title()` sets the API title.
- `Info.version()` sets the documented API version (not the Spring Boot version).
- `Info.description()` describes the application.

The Swagger UI heading will show **Employee Management API**, version **1.0**.

## 10. Step 6 – Configure application properties


**File: `src/main/resources/application.properties`**

```properties
spring.application.name=swagger-demo
server.port=8080
springdoc.api-docs.enabled=true
springdoc.swagger-ui.enabled=true
springdoc.swagger-ui.path=/swagger-ui.html
```


| Property | Purpose |
|---|---|
| spring.application.name | Application name. |
| server.port | HTTP port. |
| springdoc.api-docs.enabled | Enables the OpenAPI description endpoint. |
| springdoc.swagger-ui.enabled | Enables the interactive Swagger UI. |
| springdoc.swagger-ui.path | Defines the friendly Swagger UI entry URL. |

The Swagger properties shown explicitly enable their default behavior. They are not required for a basic setup. The friendly UI entry URL normally redirects to the actual UI page.

## 11. Step 7 – Run the application

1. Extract the project ZIP.
2. Open the swagger-demo folder in IntelliJ IDEA, Eclipse or Spring Tool Suite.
3. Import it as a Maven project and allow Maven to resolve dependencies.
4. Ensure the project SDK is Java 21.
5. Run SwaggerDemoApplication.java, or execute the command from the folder containing pom.xml.

```bash
mvn spring-boot:run
```

You can also build and run the executable JAR:

```bash
mvn clean package
java -jar target/swagger-demo-0.0.1-SNAPSHOT.jar
```

Once the server has started, open the following URLs.

| Purpose | URL |
|---|---|
| Swagger UI entry | http://localhost:8080/swagger-ui.html |
| Swagger UI page | http://localhost:8080/swagger-ui/index.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| OpenAPI YAML | http://localhost:8080/v3/api-docs.yaml |
| Swagger UI configuration | http://localhost:8080/v3/api-docs/swagger-config |

## 12. Step 8 – Test the REST APIs using Swagger UI

Open Swagger UI and expand the **Employee Management** group. For each operation, click **Try it out**, enter inputs if necessary, then click **Execute**.

### Test 1 – GET all employees

Request: `GET /employees`

Expected status: **200 OK**

Expected response:

```json
[
  {"id": 1, "name": "Anand", "department": "IT"},
  {"id": 2, "name": "Ravi", "department": "HR"}
]
```

### Test 2 – GET employee by ID

Request: `GET /employees/5`

Enter 5 in the required path parameter field.

Expected status: **200 OK**

```json
{
  "id": 5,
  "name": "Anand",
  "department": "IT"
}
```

### Test 3 – POST employee

Request: `POST /employees`

Content-Type: `application/json`

Request body:

```json
{
  "id": 3,
  "name": "Rahul",
  "department": "Finance"
}
```

Expected status: **200 OK**

Expected response:

```json
{
  "id": 3,
  "name": "Rahul",
  "department": "Finance"
}
```

Run GET /employees again. The returned list still has two employees because this POST only echoes its request body.

### Test 4 – Invalid path parameter

Request: `GET /employees/abc`

Expected status: **400 Bad Request** because the ID cannot be converted to Long. The exact error response body depends on Spring Boot configuration.

## 13. Alternative API testing with cURL

```bash
curl -i http://localhost:8080/employees

curl -i http://localhost:8080/employees/5

curl -i -X POST http://localhost:8080/employees \
  -H "Content-Type: application/json" \
  -d '{"id":3,"name":"Rahul","department":"Finance"}'

curl -i http://localhost:8080/v3/api-docs
```

These commands use Bash-style quoting. Windows users can use Git Bash or adjust quoting for their terminal.

## 14. Additional Swagger annotations (optional)

| Annotation | Purpose |
|---|---|
| @ApiResponse | Describes an HTTP response code and its meaning. |
| @Parameter | Adds details to an operation parameter. |
| @Schema | Describes a model or property, including examples. |
| @Hidden | Excludes an operation or controller from generated documentation. |

Example enhancement (not included in the original project):

```java
@Operation(summary = "Get employee by ID")
@ApiResponse(responseCode = "200", description = "Sample employee returned")
@ApiResponse(responseCode = "400", description = "Invalid ID format")
@GetMapping("/{id}")
public Employee getEmployee(@PathVariable Long id) {
    return new Employee(id, "Anand", "IT");
}
```

Import `io.swagger.v3.oas.annotations.responses.ApiResponse` if adding this annotation. Documented response codes should reflect actual endpoint behavior. Swagger annotations do not themselves enforce those responses, validation rules or access controls.

## 15. Troubleshooting

| Problem | What to check |
|---|---|
| Swagger UI returns 404 | Confirm the server is running, the URL and port are correct, and the SpringDoc MVC UI starter is present. |
| Failed to load remote configuration | Open /v3/api-docs and check the startup logs for exceptions. |
| Dependency or class-linkage errors | Check that Spring Boot 4.0.x uses the compatible SpringDoc 3.0.x line. Reload Maven dependencies. |
| Port 8080 already in use | Stop the other process or set server.port=8081 and update the browser URL. |
| APIs are missing in Swagger UI | Ensure controller packages are included in component scanning and methods have request mappings. |
| Java compilation fails | Check that Maven and the IDE use JDK 21. |
| POST returns the same object but data is not saved | Expected behavior in this demo; no persistence layer is implemented. |

## 16. Production considerations

- Use current compatible patch versions after testing upgrades.
- Restrict access to documentation appropriately if it exposes internal endpoints.
- Configure authentication, authorization, input validation and real error handling for the APIs.
- Use a service and persistence layer if employees need to be stored.
- If documentation is not required in production, disable it using profile-specific properties:

```properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Disabling Swagger does not secure the actual REST endpoints.

## 17. Interview and revision questions

1. What is OpenAPI, and how is it different from Swagger UI?
   - OpenAPI is the API description standard; Swagger UI renders it and supports interactive testing.
2. Which SpringDoc version is used in Spring Boot 4.0.x?
   - The 3.0.x compatibility line; this project pins 3.0.0.
3. Is SwaggerConfig mandatory?
   - No. It customizes metadata, while SpringDoc auto-configuration enables basic documentation.
4. What does @Operation do?
   - Adds documentation for an operation, such as its summary and description.
5. Does Swagger UI call the real REST endpoint?
   - Yes. Execute sends an actual HTTP request.
6. What is the difference between @PathVariable and @RequestBody?
   - One reads a variable from the URL path; the other converts the body into a Java object.
7. Does @ApiResponse set the controller HTTP status?
   - No. It describes the response in the OpenAPI document.
8. Why does POST not persist the Employee in this demo?
   - There is no repository or database. It simply returns the supplied object.

## 18. Hands-on exercises

- Change the OpenAPI title and verify the updated UI.
- Add a GET endpoint /employees/department/{department}.
- Add a model-field description using @Schema.
- Add accurate response documentation using @ApiResponse.
- Extend the demo with an in-memory list to demonstrate actual create and lookup operations.

## 19. Summary

The key integration step is adding springdoc-openapi-starter-webmvc-ui with a version compatible with Spring Boot. SpringDoc creates the OpenAPI description from the REST controller and its models; Swagger UI renders that document and sends HTTP requests. Additional annotations and SwaggerConfig make the documentation clearer but are optional.

**Verification scope:** These notes reproduce the source of the supplied demo. Sample responses describe expected behavior from that code, not captured runtime results. The application was not executed in the current environment.

### References

- SpringDoc OpenAPI: https://springdoc.org/
- Spring Boot 4 Web reference: https://docs.spring.io/spring-boot/4.0/reference/web/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html

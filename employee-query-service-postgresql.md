# Spring Boot – Employee Query Service

## 1. Introduction to CQRS

Command Query Responsibility Segregation (CQRS) separates write operations from read operations. The Employee Command Service creates, updates and deletes employees. The Employee Query Service retrieves employee information without modifying it.

| Command Service | Query Service |
|---|---|
| POST, PUT, PATCH, DELETE | GET |
| Port 8081 | Port 8082 |
| Writes employee data | Reads employee data |
| EmployeeRequest and EmployeeResponse | EmployeeResponse |

For this beginner-friendly example, both services connect to the same PostgreSQL database and `employees` table. CQRS does not require separate databases. Kafka, replication and separate read models can be introduced later.

## 2. Architectural flow

```text
Client / Postman
       |
       | GET /api/v1/employees
       v
EmployeeQueryController
       |
       v
EmployeeQueryService (read-only transaction)
       |
       v
EmployeeRepository (Spring Data JPA)
       |
       v
Hibernate / JDBC
       |
       v
PostgreSQL (employee_db / employees)
       |
       | SELECT result
       v
Employee entities -> EmployeeResponse DTOs -> JSON response
```

```mermaid
flowchart LR
    A[Client] -->|POST PUT PATCH DELETE| B[Command Service :8081]
    A -->|GET| C[Query Service :8082]
    B -->|Write| D[(PostgreSQL employee_db)]
    C -->|Read| D
```

## 3. Create the Spring Boot project

Open https://start.spring.io/ and select Maven, Java 21, a supported Spring Boot 3.x version, Jar, group `com.durgasoft`, artifact `employee-query-service`, and package `com.durgasoft`.

Dependencies: Spring Web, Spring Data JPA, PostgreSQL Driver and Lombok.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

Use the generated Maven project and its dependency management.

## 4. Project structure

```text
src/main/
  java/com/durgasoft/
    EmployeeQueryServiceApplication.java
    entity/Employee.java
    dto/EmployeeResponse.java
    repository/EmployeeRepository.java
    service/EmployeeQueryService.java
    controller/EmployeeQueryController.java
  resources/application.properties
```

## 5. PostgreSQL configuration

`application.properties`

```properties
spring.application.name=employee-query-service
server.port=8082
spring.datasource.url=jdbc:postgresql://localhost:5432/employee_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD:postgres}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.open-in-view=false
```

Start PostgreSQL and the command service first so the database and table exist. The query service uses `validate` to check the schema without creating or altering tables. Update the credentials for your environment. For production, use a dedicated database user with SELECT-only permissions and manage the schema using migrations.

## 6. Employee entity

`Employee.java`

```java
package com.durgasoft.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "employees")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "first_name", nullable = false)
    private String firstName;

    @Column(name = "last_name", nullable = false)
    private String lastName;

    private Double salary;
    private String dept;
    private String email;
}
```

The entity maps to the same table used by the command service. `@Id` identifies the primary key; `@GeneratedValue` describes its generation strategy, although the query service never creates employees. Lombok generates getters, setters, constructors and the builder.

## 7. EmployeeResponse DTO

`EmployeeResponse.java`

```java
package com.durgasoft.dto;

import lombok.*;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class EmployeeResponse {
    private Long id;
    private String firstName;
    private String lastName;
    private Double salary;
    private String dept;
    private String email;
}
```

DTOs separate API responses from persistence entities. We use the Builder pattern rather than a separate mapper class. No EmployeeRequest DTO is necessary for these GET endpoints because their inputs are path variables or query parameters.

## 8. EmployeeRepository

`EmployeeRepository.java`

```java
package com.durgasoft.repository;

import com.durgasoft.entity.Employee;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    List<Employee> findByDeptIgnoreCase(String dept);
    List<Employee> findByFirstNameContainingIgnoreCase(String firstName);
    List<Employee> findBySalaryGreaterThanEqual(Double salary);
}
```

Spring Data JPA generates the implementation at runtime.

| Method | Purpose |
|---|---|
| findAll() | Retrieve all employees |
| findById(id) | Retrieve an employee by primary key; returns Optional |
| findByDeptIgnoreCase(dept) | Filter by department, ignoring case |
| findByFirstNameContainingIgnoreCase(name) | Search first names by substring |
| findBySalaryGreaterThanEqual(salary) | Filter by minimum salary |

The last three methods are derived queries: Spring Data interprets the method names to construct queries. No SQL or JPQL is required for these examples.

## 9. EmployeeQueryService

`EmployeeQueryService.java`

```java
package com.durgasoft.service;

import com.durgasoft.dto.EmployeeResponse;
import com.durgasoft.entity.Employee;
import com.durgasoft.repository.EmployeeRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;
import java.util.List;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class EmployeeQueryService {
    private final EmployeeRepository employeeRepository;

    public List<EmployeeResponse> getAllEmployees() {
        return employeeRepository.findAll().stream()
                .map(this::toResponse)
                .toList();
    }

    public EmployeeResponse getEmployeeById(Long id) {
        Employee employee = employeeRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND,
                        "Employee not found with ID: " + id));
        return toResponse(employee);
    }

    public List<EmployeeResponse> getEmployeesByDept(String dept) {
        return employeeRepository.findByDeptIgnoreCase(dept).stream()
                .map(this::toResponse)
                .toList();
    }

    public List<EmployeeResponse> searchEmployees(String firstName) {
        return employeeRepository
                .findByFirstNameContainingIgnoreCase(firstName).stream()
                .map(this::toResponse)
                .toList();
    }

    public List<EmployeeResponse> getEmployeesByMinSalary(Double salary) {
        return employeeRepository.findBySalaryGreaterThanEqual(salary).stream()
                .map(this::toResponse)
                .toList();
    }

    private EmployeeResponse toResponse(Employee employee) {
        return EmployeeResponse.builder()
                .id(employee.getId())
                .firstName(employee.getFirstName())
                .lastName(employee.getLastName())
                .salary(employee.getSalary())
                .dept(employee.getDept())
                .email(employee.getEmail())
                .build();
    }
}
```

`@Service` registers the service bean. `@RequiredArgsConstructor` generates the constructor for the final repository field, enabling constructor injection without `@Autowired`. The private `toResponse()` method avoids duplicate Builder code.

### How does stream mapping work?

`findAll()` returns `List<Employee>`. `stream()` creates a stream of entities. `map(this::toResponse)` converts each entity into a DTO. `toList()` collects the DTOs into a list. The method reference is equivalent to `map(employee -> toResponse(employee))`.

### Why @Transactional(readOnly = true)?

It declares that service operations are intended to read data. Spring and Hibernate can use this hint to reduce unnecessary flushing and dirty-checking work. It is not a universal guarantee that writes are impossible. For enforced database-level protection, use a SELECT-only PostgreSQL account.

## 10. EmployeeQueryController

`EmployeeQueryController.java`

```java
package com.durgasoft.controller;

import com.durgasoft.dto.EmployeeResponse;
import com.durgasoft.service.EmployeeQueryService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
public class EmployeeQueryController {
    private final EmployeeQueryService employeeQueryService;

    @GetMapping
    public ResponseEntity<List<EmployeeResponse>> getAllEmployees() {
        return ResponseEntity.ok(employeeQueryService.getAllEmployees());
    }

    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getEmployeeById(@PathVariable Long id) {
        return ResponseEntity.ok(employeeQueryService.getEmployeeById(id));
    }

    @GetMapping("/department")
    public ResponseEntity<List<EmployeeResponse>> getEmployeesByDept(
            @RequestParam String dept) {
        return ResponseEntity.ok(employeeQueryService.getEmployeesByDept(dept));
    }

    @GetMapping("/search")
    public ResponseEntity<List<EmployeeResponse>> searchEmployees(
            @RequestParam String firstName) {
        return ResponseEntity.ok(employeeQueryService.searchEmployees(firstName));
    }

    @GetMapping("/salary")
    public ResponseEntity<List<EmployeeResponse>> getEmployeesByMinSalary(
            @RequestParam Double minSalary) {
        return ResponseEntity.ok(employeeQueryService.getEmployeesByMinSalary(minSalary));
    }
}
```

`@GetMapping` handles GET requests. `@PathVariable` extracts a resource identifier from the URL path. `@RequestParam` extracts a query parameter. `ResponseEntity.ok()` returns HTTP 200 with a response body. Jackson serializes the DTOs into JSON.

## 11. Main application class

```java
package com.durgasoft;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class EmployeeQueryServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(EmployeeQueryServiceApplication.class, args);
    }
}
```

## 12. REST API endpoints and Postman testing

Base URL: `http://localhost:8082/api/v1/employees`

| Method | Endpoint | Operation |
|---|---|---|
| GET | /api/v1/employees | All employees |
| GET | /api/v1/employees/1 | Employee by ID |
| GET | /api/v1/employees/department?dept=IT | Department filter |
| GET | /api/v1/employees/search?firstName=rav | First name search |
| GET | /api/v1/employees/salary?minSalary=50000 | Minimum salary filter |

First create an employee using POST on the command service (port 8081):

```json
{
  "firstName": "Ravi",
  "lastName": "Kumar",
  "salary": 75000,
  "dept": "IT",
  "email": "ravi@example.com"
}
```

Use the ID returned by POST in subsequent GET requests. Assuming ID 1 was generated and no other records exist:

### GET all employees

`GET http://localhost:8082/api/v1/employees`

Response: 200 OK

```json
[
  {
    "id": 1,
    "firstName": "Ravi",
    "lastName": "Kumar",
    "salary": 75000.0,
    "dept": "IT",
    "email": "ravi@example.com"
  }
]
```

### GET employee by ID

`GET http://localhost:8082/api/v1/employees/1`

Response: 200 OK

```json
{
  "id": 1,
  "firstName": "Ravi",
  "lastName": "Kumar",
  "salary": 75000.0,
  "dept": "IT",
  "email": "ravi@example.com"
}
```

### Filter and search

`GET http://localhost:8082/api/v1/employees/department?dept=it`

`GET http://localhost:8082/api/v1/employees/search?firstName=rav`

`GET http://localhost:8082/api/v1/employees/salary?minSalary=50000`

Each returns HTTP 200 and a JSON array containing matching employees. No matches returns `[]`, not 404. A missing individual employee returns 404. GET requests do not require a request body.

## 13. Equivalent SQL queries

These are illustrative SQL statements, not exact Hibernate-generated SQL.

```sql
SELECT * FROM employees;
SELECT * FROM employees WHERE id = 1;
SELECT * FROM employees WHERE LOWER(dept) = LOWER('IT');
SELECT * FROM employees WHERE LOWER(first_name) LIKE '%rav%';
SELECT * FROM employees WHERE salary >= 50000;
```

## 14. HTTP status codes

| Status | Meaning |
|---|---|
| 200 OK | Successful retrieval, including empty lists |
| 400 Bad Request | Missing required parameter or invalid numeric input |
| 404 Not Found | Requested employee ID does not exist |
| 500 Internal Server Error | Unexpected server failure |

## 15. Complete execution flow

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Controller
    participant S as Query Service
    participant J as Repository / Hibernate
    participant D as PostgreSQL
    C->>R: GET /api/v1/employees/1
    R->>S: getEmployeeById(1)
    S->>J: findById(1)
    J->>D: SELECT by ID
    D-->>J: Row
    J-->>S: Optional Employee
    S->>S: Build EmployeeResponse
    S-->>R: DTO
    R-->>C: 200 OK + JSON
```

## 16. Why separate command and query services?

- Independent deployment and scaling of read and write workloads.
- Clear separation of responsibilities.
- Read-specific optimizations such as projections, indexes, caching and pagination.
- Easier evolution toward separate read models when justified.

Trade-offs include additional deployment and monitoring complexity. A shared database still couples the services to the same schema. Separate databases require a synchronization mechanism and may introduce eventual consistency. For simple CRUD applications, a single service may be sufficient.

## 17. Important points for students

GET is safe and idempotent in its intended semantics. A query service should not call save or delete. JpaRepository exposes write methods too, so using it does not itself enforce read-only behavior. `findAll()` has no guaranteed order and loads all records; use pagination and explicit sorting for large datasets. `findById()` returns Optional, while collection queries return lists. A DTO is not a JPA entity.

## 18. Run both services

1. Start PostgreSQL and ensure `employee_db` exists.
2. Start the command service on port 8081 to initialize the table in this development setup.
3. Start the query service on port 8082 (`mvn spring-boot:run`).
4. Create an employee using POST on port 8081.
5. Retrieve the employee using GET on port 8082.
6. Update or delete using the command service, then repeat GET to observe committed changes.

## 19. Implementation decisions and limitations

This example retains the original Employee fields, including Double salary, and the previous command service's table name, package, DTO and Builder conventions. It adds department, first-name and minimum-salary searches as teaching examples. No additional validation, separate mapper, Kafka, caching, authentication or pagination is included. The shared database is a deliberate learning simplification. Salary data should be access-controlled in production, and BigDecimal is preferable for precise monetary values. The code and example responses have not been executed against a running PostgreSQL instance.

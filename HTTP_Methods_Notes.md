# HTTP Methods in REST API -- Detailed Notes

## 1. Introduction

HTTP (Hypertext Transfer Protocol) is an application-layer protocol for client-server communication. HTTP methods define the intended operation on a resource. CRUD means Create, Read, Update and Delete.

Application: `employee-management-service`; package: `com.durgasoft`; base URL: `http://localhost:8080/api/v1/employees`.

  ID    Name     Department     Salary
  ----- -------- ------------ --------
  101   Ravi     IT              50000
  102   Ramesh   HR              40000
  103   Suresh   Finance         60000

  Method   Purpose                Spring annotation   Typical success
  -------- ---------------------- ------------------- -----------------
  GET      Read                   `@GetMapping`       200
  POST     Submit/Create          `@PostMapping`      201
  PUT      Replace                `@PutMapping`       200/204
  PATCH    Partial modification   `@PatchMapping`     200/204
  DELETE   Remove                 `@DeleteMapping`    204

## 2. GET

GET retrieves a resource representation. Its intended semantics are read-only. It is safe, idempotent and cacheable subject to HTTP caching rules. Avoid request bodies because they have no generally defined semantics.

``` mermaid
sequenceDiagram
 Client->>Controller: GET /employees/101
 Controller->>Database: Read employee
 Database-->>Controller: Employee data
 Controller-->>Client: 200 OK + JSON
```

``` http
GET /api/v1/employees/101
Accept: application/json
```

``` json
{"id":101,"name":"Ravi","department":"IT","salary":50000}
```

Retrieve collections using `GET /api/v1/employees`. Filter using `?department=IT`, sort using `?sort=salary,desc`, and paginate using `?page=0&size=10`.

``` java
@GetMapping
public ResponseEntity<List<EmployeeResponse>> getAllEmployees() {
    return ResponseEntity.ok(employeeService.getAllEmployees());
}
@GetMapping("/{id}")
public ResponseEntity<EmployeeResponse> getEmployeeById(@PathVariable Long id) {
    return ResponseEntity.ok(employeeService.getEmployeeById(id));
}
```

Repository: `findAll()` or `findById(id)`.

``` sql
SELECT * FROM employees;
SELECT * FROM employees WHERE id = 101;
```

An empty collection should normally return `200 OK` with `[]`; a missing individual resource returns `404 Not Found`. Other statuses: 304 for cache validation, 400 for invalid parameters, 401 for missing/invalid authentication, 403 for forbidden access, 500 for unexpected errors.

Best practices: paginate large collections, avoid secrets in URLs, use appropriate caching, and never use GET to intentionally modify resources.

## 3. POST

POST submits data for processing. It commonly creates resources, but can also submit orders, payments, login requests and file uploads. It is not safe or inherently idempotent. Responses can be cached under specific conditions, though uncommon.

``` mermaid
sequenceDiagram
 Client->>Controller: POST /employees + JSON
 Controller->>Database: Insert employee
 Database-->>Controller: Generated ID 104
 Controller-->>Client: 201 Created + Location
```

``` http
POST /api/v1/employees
Content-Type: application/json

{"name":"Mahesh","department":"IT","salary":70000}
```

``` http
HTTP/1.1 201 Created
Location: /api/v1/employees/104
Content-Type: application/json

{"id":104,"name":"Mahesh","department":"IT","salary":70000}
```

``` java
@PostMapping
public ResponseEntity<EmployeeResponse> createEmployee(@Valid @RequestBody EmployeeRequest request) {
    EmployeeResponse employee = employeeService.createEmployee(request);
    return ResponseEntity.created(URI.create("/api/v1/employees/" + employee.id())).body(employee);
}
```

``` java
public EmployeeResponse createEmployee(EmployeeRequest request) {
    Employee employee = new Employee();
    employee.setName(request.name());
    employee.setDepartment(request.department());
    employee.setSalary(request.salary());
    return toResponse(employeeRepository.save(employee));
}
```

``` sql
INSERT INTO employees (name, department, salary) VALUES ('Mahesh','IT',70000);
```

Repeated identical POST requests may create employees 104, 105 and 106. For critical operations, implement an `Idempotency-Key` mechanism on the server to recognize duplicate requests; the header alone is insufficient.

Common statuses: 200 (processed), 201 (created), 202 (accepted for asynchronous processing), 204 (no content), 400 (invalid input), 409 (conflict), 415 (unsupported media type), 422 (unprocessable content), 500 (server error).

## 4. PUT

PUT creates or replaces resource state at a specified URI. It is unsafe but idempotent. Responses to PUT are not cacheable. Use it to replace a complete employee profile or configuration.

Before: Ravi, IT, 50000. After the following request: Ravi Kumar, HR, 65000.

``` http
PUT /api/v1/employees/101
Content-Type: application/json

{"name":"Ravi Kumar","department":"HR","salary":65000}
```

``` java
@PutMapping("/{id}")
public ResponseEntity<EmployeeResponse> updateEmployee(@PathVariable Long id, @Valid @RequestBody EmployeeRequest request) {
    return ResponseEntity.ok(employeeService.updateEmployee(id, request));
}
```

``` java
@Transactional
public EmployeeResponse updateEmployee(Long id, EmployeeRequest request) {
    Employee employee = employeeRepository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Employee not found"));
    employee.setName(request.name());
    employee.setDepartment(request.department());
    employee.setSalary(request.salary());
    return toResponse(employeeRepository.save(employee));
}
```

``` sql
UPDATE employees SET name='Ravi Kumar', department='HR', salary=65000 WHERE id=101;
```

If only salary is supplied, required-field validation may reject the request; otherwise missing fields may be cleared or defaulted according to the replacement contract. PUT does not automatically set fields to null. A custom merge behaves like a partial update; prefer PATCH for that purpose.

PUT can create a resource at a known URI if supported (201); an update-only API can return 404. Repeating a PUT setting salary to 70000 leaves the salary at 70000.

Common statuses: 200, 201, 204, 400, 404, 409, 412 (precondition failed), 415.

## 5. PATCH

PATCH applies partial modifications. It is unsafe and not inherently idempotent. Use it to change salary, email, department or other selected fields.

``` http
PATCH /api/v1/employees/101
Content-Type: application/json

{"salary":75000}
```

``` json
{"id":101,"name":"Ravi","department":"IT","salary":75000}
```

``` java
public record EmployeePatchRequest(
    @Size(min=1,max=100) String name,
    @Size(min=1,max=100) String department,
    @Positive BigDecimal salary
) {}
```

``` java
@PatchMapping("/{id}")
public ResponseEntity<EmployeeResponse> patchEmployee(@PathVariable Long id, @Valid @RequestBody EmployeePatchRequest request) {
    return ResponseEntity.ok(employeeService.patchEmployee(id, request));
}
```

``` java
@Transactional
public EmployeeResponse patchEmployee(Long id, EmployeePatchRequest request) {
    Employee employee = employeeRepository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Employee not found"));
    if (request.name() != null) employee.setName(request.name());
    if (request.department() != null) employee.setDepartment(request.department());
    if (request.salary() != null) employee.setSalary(request.salary());
    return toResponse(employeeRepository.save(employee));
}
```

``` sql
UPDATE employees SET salary=75000 WHERE id=101;
```

This is the logical SQL equivalent; Hibernate may update additional columns depending on configuration such as `@DynamicUpdate`.

### PATCH implementation approaches

-   DTO-based: type-safe; simple nullable DTOs cannot distinguish omitted fields from explicit nulls.
-   Map-based: flexible, but validate and allowlist fields, types, values and permissions. Avoid blindly updating fields through reflection.
-   JSON Patch (RFC 6902): standardized operations add, remove, replace, move, copy and test.
-   JSON Merge Patch (RFC 7396): merge supplied members; null removes the corresponding member.

``` http
PATCH /api/v1/employees/101
Content-Type: application/json-patch+json

[{"op":"replace","path":"/salary","value":80000}]
```

``` http
PATCH /api/v1/employees/101
Content-Type: application/merge-patch+json

{"salary":80000,"department":"HR"}
```

Setting salary to 70000 repeatedly is idempotent. A custom operation `{"salaryIncrement":5000}` is not: starting at 50000, repeated requests produce 55000, 60000 and 65000. PATCH changes must be applied atomically.

Common statuses: 200, 204, 400, 404, 409, 412, 415, 422. Caching is possible under specific HTTP conditions.

## 6. DELETE

DELETE removes the association between a resource URI and its current functionality. It does not require physical database deletion. It is unsafe, idempotent and its responses are not cacheable. Avoid request bodies because they have no generally defined semantics.

``` http
DELETE /api/v1/employees/102
```

``` http
HTTP/1.1 204 No Content
```

A 204 response must not contain a body.

``` java
@DeleteMapping("/{id}")
public ResponseEntity<Void> deleteEmployee(@PathVariable Long id) {
    employeeService.deleteEmployee(id);
    return ResponseEntity.noContent().build();
}
```

``` java
@Transactional
public void deleteEmployee(Long id) {
    Employee employee = employeeRepository.findById(id)
        .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Employee not found"));
    employeeRepository.delete(employee);
}
```

### Hard vs soft delete

``` sql
-- Hard delete
DELETE FROM employees WHERE id=102;
-- Soft delete
UPDATE employees SET deleted=true WHERE id=102;
```

  Feature            Hard delete                    Soft delete
  ------------------ ------------------------------ -------------------------
  Physical removal   Yes                            No
  Recovery           Backup or recovery mechanism   Usually possible
  Storage            Record removed                 Record retained
  Queries            Normal                         Exclude deleted records

For soft delete, replace repository deletion with `employee.setDeleted(true); employeeRepository.save(employee);`. Consider unique constraints, relationships, retention and restoration. Soft delete is not a complete audit trail.

First DELETE may return 204; subsequent requests may return 404 or 204 according to the contract. The resource remains absent, so the method is idempotent.

Common statuses: 200, 202, 204, 401, 403, 404, 409, 412.

## 7. Comparison

  Property      GET      POST             PUT       PATCH     DELETE
  ------------- -------- ---------------- --------- --------- --------
  Purpose       Read     Submit           Replace   Modify    Remove
  Safe          Yes      No               No        No        No
  Idempotent    Yes      Not by default   Yes       Depends   Yes
  Body          Avoid    Usually          Usually   Yes       Avoid
  Typical SQL   SELECT   INSERT           UPDATE    UPDATE    DELETE
  Success       200      201              200/204   200/204   204

SQL mappings are illustrative, not HTTP requirements.

### POST vs PUT

POST commonly targets a collection and lets the server assign an ID. PUT targets a known URI and specifies the desired resource state. POST may create duplicates; PUT is idempotent.

### PUT vs PATCH

PUT supplies the complete client-managed representation; PATCH supplies changes. PUT is idempotent; PATCH may or may not be. Missing PUT fields follow replacement semantics; omitted PATCH fields typically remain unchanged according to the patch format.

## 8. Safe methods and idempotency

Safe methods have read-only intended semantics: GET, HEAD, OPTIONS, TRACE. Incidental logging is permitted. Idempotent methods have the same intended effect after repeated identical requests: safe methods plus PUT and DELETE. Responses need not be identical.

If a response is lost after processing, retrying an idempotent request should not add intended effects. Retrying POST or non-idempotent PATCH may duplicate operations. Use appropriate retry policies and server-side deduplication.

## 9. Spring MVC internal working

``` mermaid
flowchart TD
 A[Client] --> B[Embedded Tomcat]
 B --> C[Servlet filters / Security]
 C --> D[DispatcherServlet]
 D --> E[HandlerMapping / HandlerAdapter]
 E --> F[REST Controller]
 F --> G[Service]
 G --> H[Repository / Hibernate]
 H --> I[Database]
 I -. Response .-> H
 H -.-> G
 G -.-> F
 F -. JSON via message converters .-> A
```

The server receives the request, filters process it, DispatcherServlet finds the handler using URL and HTTP method, message converters deserialize request bodies, validation runs where configured, controller invokes service and repository, and response converters serialize the result. This assumes Spring MVC with embedded Tomcat.

## 10. Combined Spring Boot controller

``` java
package com.durgasoft.controller;

import com.durgasoft.dto.*;
import com.durgasoft.service.EmployeeService;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/v1/employees")
public class EmployeeController {
    private final EmployeeService employeeService;
    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }
    @GetMapping
    public ResponseEntity<List<EmployeeResponse>> getAllEmployees() {
        return ResponseEntity.ok(employeeService.getAllEmployees());
    }
    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getEmployeeById(@PathVariable Long id) {
        return ResponseEntity.ok(employeeService.getEmployeeById(id));
    }
    @PostMapping
    public ResponseEntity<EmployeeResponse> createEmployee(@Valid @RequestBody EmployeeRequest request) {
        EmployeeResponse employee = employeeService.createEmployee(request);
        return ResponseEntity.created(URI.create("/api/v1/employees/" + employee.id())).body(employee);
    }
    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> updateEmployee(@PathVariable Long id, @Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(employeeService.updateEmployee(id, request));
    }
    @PatchMapping("/{id}")
    public ResponseEntity<EmployeeResponse> patchEmployee(@PathVariable Long id, @Valid @RequestBody EmployeePatchRequest request) {
        return ResponseEntity.ok(employeeService.patchEmployee(id, request));
    }
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteEmployee(@PathVariable Long id) {
        employeeService.deleteEmployee(id);
        return ResponseEntity.noContent().build();
    }
}
```

``` java
// EmployeeRequest.java
package com.durgasoft.dto;
import jakarta.validation.constraints.*;
import java.math.BigDecimal;
public record EmployeeRequest(@NotBlank String name, @NotBlank String department,
                              @NotNull @Positive BigDecimal salary) {}
```

``` java
// EmployeeResponse.java
package com.durgasoft.dto;
import java.math.BigDecimal;
public record EmployeeResponse(Long id, String name, String department, BigDecimal salary) {}
```

Dependencies: Spring Web, Spring Data JPA, Validation, MySQL driver or H2. Examples assume Spring Boot 3+ and separate entity, repository, service and DTO mapping implementations; they are not a standalone runnable project.

## 11. Testing using Postman or cURL

``` bash
curl http://localhost:8080/api/v1/employees
curl http://localhost:8080/api/v1/employees/101
curl -X POST http://localhost:8080/api/v1/employees -H 'Content-Type: application/json' -d '{"name":"Mahesh","department":"IT","salary":70000}'
curl -X PUT http://localhost:8080/api/v1/employees/101 -H 'Content-Type: application/json' -d '{"name":"Ravi Kumar","department":"HR","salary":65000}'
curl -X PATCH http://localhost:8080/api/v1/employees/101 -H 'Content-Type: application/json' -d '{"salary":80000}'
curl -X DELETE http://localhost:8080/api/v1/employees/101
```

Run against a local test application. Import commands into Postman if desired. Observe database state after each request, repeat requests and compare status codes.

## 12. Common mistakes

  Avoid                           Prefer
  ------------------------------- --------------------------
  GET /deleteEmployee/101         DELETE /employees/101
  POST /getAllEmployees           GET /employees
  POST /createEmployee            POST /employees
  PUT for salary-only changes     PATCH
  200 for all outcomes            Appropriate status codes
  Body with 204                   No body
  Passwords in URLs               HTTPS and request body
  Blind payment retries           Idempotency handling
  404 for empty collection        200 with \[\]
  Blind PATCH field updates       Validate and allowlist
  Exposing persistence entities   DTOs

## 13. Concurrent updates

Two users may read the same employee and overwrite each other's changes. Use ETag and If-Match to prevent lost updates.

``` http
HTTP/1.1 200 OK
ETag: "employee-101-v1"
```

``` http
PUT /api/v1/employees/101
If-Match: "employee-101-v1"
Content-Type: application/json
```

If the precondition fails, return 412. JPA optimistic locking can use `@Version private Long version;`. HTTP conditional handling must be implemented separately.

## 14. Interview questions

  -------------------------------------------------------------------------------------------------------
  Question                                      Answer
  --------------------------------------------- ---------------------------------------------------------
  GET vs POST?                                  Retrieve vs submit data.

  Why is GET safe?                              Read-only intended semantics.

  Why is POST not idempotent?                   Repeated requests may create duplicates.

  Why is PUT idempotent?                        Same desired resource state.

  Is PATCH idempotent?                          Depends on patch semantics.

  Why is DELETE idempotent?                     Resource remains absent.

  Can PUT create?                               Yes, if supported at the target URI.

  PUT vs PATCH?                                 Replacement vs partial modification.

  Can POST do more than create?                 Yes, it submits data for processing.

  GET or DELETE body?                           No generally defined semantics; avoid.

  200 vs 201?                                   Success vs creation.

  200 vs 204?                                   204 has no content.

  Hard vs soft delete?                          Physical removal vs logical removal.

  Does PATCH update only changed SQL columns?   Not necessarily; ORM configuration matters.

  Prevent duplicate POST?                       Idempotency keys and duplicate handling.

  Why ResponseEntity?                           Control status, headers and body.

  Safe vs idempotent?                           Read-only intent vs same intended effect on repetition.
  -------------------------------------------------------------------------------------------------------

## 15. Practical assignment

Build the employee management API with all five methods, DTOs, validation, centralized exception handling, pagination, sorting, filtering, hard/soft deletion, OpenAPI documentation and unit/integration tests. Test repeated requests and verify database state. Use appropriate status codes and resource-oriented URLs.

## 16. Quick revision

-   GET: Give me employee information (200).
-   POST: Create a new employee (201).
-   PUT: Replace complete employee information (200/204).
-   PATCH: Change only employee salary (200/204).
-   DELETE: Remove the employee (204).

Further reading: RFC 9110 (HTTP Semantics), RFC 5789 (PATCH), RFC 6902 (JSON Patch), RFC 7396 (JSON Merge Patch).

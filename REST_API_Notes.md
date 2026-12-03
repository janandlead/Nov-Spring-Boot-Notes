# REST API – Complete Beginner-Friendly Notes

## 1. Introduction to API

API stands for **Application Programming Interface**. It allows software applications to communicate without knowing each other's internal implementation.

For example, a food delivery application uses restaurant, order, payment, delivery and notification APIs.

```mermaid
flowchart LR
    A[Web or Mobile Client] -->|Request| B[API]
    B --> C[Server / Business Logic]
    C --> D[(Database)]
    C -->|Response| B
    B --> A
```

### Why APIs?

- Frontend and backend separation
- Third-party integration
- Reusable business functionality
- Microservice communication
- Platform independence and controlled resource access

| Approach | Description |
|---|---|
| SOAP | Standardized messaging protocol |
| REST | Resource-oriented architectural style |
| GraphQL | Query-based API approach |
| gRPC | Remote procedure calls |
| WebSocket | Bidirectional communication protocol |

## 2. What is SOAP?

SOAP (Simple Object Access Protocol) is a standardized messaging protocol that exchanges structured XML messages. It can use HTTP, SMTP and other transports.

```mermaid
flowchart LR
    A[Client] -->|XML Request| B[SOAP Web Service]
    B -->|XML Response| A
```

### SOAP message structure

- Envelope: root element.
- Header: optional metadata and security information.
- Body: actual request or response.
- Fault: error information within the body, when applicable.

### SOAP request

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:emp="http://example.com/employee">
    <soap:Header/>
    <soap:Body>
        <emp:GetEmployee>
            <emp:employeeId>101</emp:employeeId>
        </emp:GetEmployee>
    </soap:Body>
</soap:Envelope>
```

### SOAP response

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:emp="http://example.com/employee">
    <soap:Body>
        <emp:GetEmployeeResponse>
            <emp:employeeId>101</emp:employeeId>
            <emp:employeeName>Ravi</emp:employeeName>
            <emp:department>IT</emp:department>
        </emp:GetEmployeeResponse>
    </soap:Body>
</soap:Envelope>
```

| Term | Meaning |
|---|---|
| WSDL | Web Services Description Language; service contract |
| XSD | XML Schema Definition |
| WS-Security | Message-level security standards |
| SOAP Fault | Error information |
| UDDI | Legacy web service discovery standard |

**Advantages:** standardized messages, formal contracts, platform independence, multiple transports, message-level security and reliable messaging through additional WS-* standards.

**Disadvantages:** verbose XML, greater complexity, potential processing overhead and less straightforward HTTP caching.

**Use cases:** banking, insurance, legacy enterprise integrations and systems requiring WS-* standards.

## 3. What is REST?

REST (Representational State Transfer) is an architectural style introduced by Roy Fielding in 2000. It commonly uses HTTP to access and manipulate resources. An API following REST constraints is called a RESTful API.

A resource is an identifiable entity or information. It may have representations such as JSON, XML or HTML. JSON is popular but not mandatory.

| Resource | URI |
|---|---|
| Employees | `/api/v1/employees` |
| Employee | `/api/v1/employees/101` |
| Departments | `/api/v1/departments` |
| Products | `/api/v1/products` |
| Customers | `/api/v1/customers` |
| Orders | `/api/v1/orders` |

```http
GET /api/v1/employees/101 HTTP/1.1
Host: localhost:8080
Accept: application/json
```

```json
{
  "employeeId": 101,
  "employeeName": "Ravi",
  "department": "IT",
  "salary": 75000
}
```

### Spring Boot architecture

```mermaid
flowchart TD
    A[Client / Postman] -->|HTTP Request| B[REST Controller]
    B --> C[Service Layer]
    C --> D[Repository Layer]
    D --> E[(Database)]
    B -->|JSON Response| A
```

**Advantages:** simplicity, lightweight JSON representations, HTTP caching, scalability through statelessness, frontend integration and suitability for microservices.

## 4. SOAP vs REST

| Feature | SOAP | REST |
|---|---|---|
| Type | Protocol | Architectural style |
| Approach | Typically operation-oriented | Resource-oriented |
| Format | XML | JSON, XML, HTML and others |
| Transport | HTTP, SMTP and others | Typically HTTP/HTTPS |
| Contract | WSDL | Commonly OpenAPI |
| Complexity | Generally higher | Generally lower |
| Message size | Often larger | Often smaller with JSON |
| Performance | Implementation dependent | Often lightweight with JSON |
| Security | TLS, WS-Security | TLS, OAuth 2.0 and others |
| Caching | Less straightforward | Standard HTTP caching |
| State | Stateful or stateless | Stateless interactions required |
| Errors | SOAP Fault | HTTP status codes and body |
| Microservices | Possible | Widely used |

SOAP example: `POST /EmployeeService` with a GetEmployee operation in the XML body.

REST example: `GET /employees/101`.

Choose SOAP for existing SOAP integrations, WSDL contracts or WS-* requirements. Choose REST for typical modern web, mobile, public API and microservice development.

## 5. REST architectural constraints

1. **Client-server:** separate user interface and business logic.
2. **Stateless:** every request contains the information needed to process it; no dependence on stored conversational session context.
3. **Cacheable:** responses indicate whether they may be cached.
4. **Uniform interface:** resource identification, manipulation through representations, self-descriptive messages and hypermedia (HATEOAS).
5. **Layered system:** gateways, proxies and other intermediary layers may participate.
6. **Code on demand (optional):** server can provide executable code to extend client functionality.

Statelessness does not prohibit storing business data in databases.

```http
GET /api/v1/employees/101
Authorization: Bearer <access-token>
```

## 6. HTTP methods and CRUD

| Method | Endpoint | Operation |
|---|---|---|
| GET | `/employees` | Retrieve collection |
| GET | `/employees/101` | Retrieve one employee |
| POST | `/employees` | Create employee |
| PUT | `/employees/101` | Replace employee representation |
| PATCH | `/employees/101` | Partially modify employee |
| DELETE | `/employees/101` | Delete employee |

PUT example:

```json
{"name":"Ravi","department":"HR","salary":60000}
```

PATCH example (assuming the API defines these partial-update semantics):

```json
{"salary":60000}
```

PUT replaces the resource representation; PATCH applies modifications according to the defined patch format.

## 7. Rules for defining endpoints

These are design conventions, not all mandatory REST constraints.

| Rule | Avoid | Prefer |
|---|---|---|
| Nouns instead of verbs | `/getEmployees` | `GET /employees` |
| Plural collection names | `/employee` | `/employees` |
| Lowercase paths | `/Employees` | `/employees` |
| Hyphens for multiword names | `/employee_details` | `/employee-details` |
| Correct HTTP methods | `POST /deleteEmployee/101` | `DELETE /employees/101` |
| Path parameters for identity | `/getEmployee?id=101` | `/employees/101` |
| Query parameters for filtering | `/getITEmployees` | `/employees?department=IT` |
| Relationships | `/getCustomerOrders/101` | `/customers/101/orders` |
| Avoid deep nesting | `/companies/1/departments/2/employees/3/projects/4/tasks` | `/projects/4/tasks` |
| Version consistently | Mixed conventions | `/api/v1/employees` |
| Avoid unnecessary extensions | `/employees.json` | `/employees` with Accept header |
| Correct status codes | Always 200 | 201, 400, 404, etc. |
| Protect secrets | `/login?password=secret` | HTTPS and appropriate body/headers |

Use consistent naming across resources. For business actions that do not fit CRUD, consider `POST /orders/101/cancellations` or `POST /payments/501/approvals`.

### Filtering, sorting and pagination

```http
GET /employees?department=IT
GET /employees?status=ACTIVE
GET /employees?sort=salary,desc
GET /employees?page=0&size=10
GET /employees?department=IT&page=0&size=10
```

### Versioning approaches

| Approach | Example |
|---|---|
| URI | `/api/v1/employees` |
| Query | `/employees?version=1` |
| Header | `X-API-Version: 1` |
| Media type | `Accept: application/vnd.company.v1+json` |

## 8. Anatomy of an endpoint

`https://example.com/api/v1/employees/101?details=true`

| Part | Meaning |
|---|---|
| `https://` | Scheme |
| `example.com` | Host |
| `/api/v1` | Prefix and version |
| `/employees` | Resource collection |
| `/101` | Resource identifier |
| `?details=true` | Query parameter |

URI identifies a resource; URL identifies a resource and how to locate it. An API operation is typically identified by HTTP method and URL.

## 9. HTTP request and response

```http
POST /api/v1/employees HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token>

{"name":"Ravi","department":"IT","salary":50000}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/employees/101

{"id":101,"name":"Ravi","department":"IT","salary":50000}
```

| Header | Purpose |
|---|---|
| Content-Type | Format of message body |
| Accept | Preferred response format |
| Authorization | Credentials |
| Cache-Control | Caching instructions |
| Location | Created resource or redirect location |
| ETag | Representation validator |
| If-None-Match | Conditional cache validation |
| If-Match | Conditional updates to prevent conflicts |
| Retry-After | Retry timing |

Content negotiation selects a suitable response representation. Content-Type describes the actual body; Accept describes the client's preferences.

## 10. HTTP status codes

| Range | Category |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

| Code | Meaning / use |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Missing or invalid authentication |
| 403 | Forbidden / access denied |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 406 | Not Acceptable |
| 409 | Conflict |
| 412 | Precondition Failed |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 11. Safe and idempotent methods

Safe methods have read-only intended semantics. Idempotent methods have the same intended server effect when identical requests are repeated.

| Method | Safe | Idempotent |
|---|---|---|
| GET | Yes | Yes |
| HEAD | Yes | Yes |
| OPTIONS | Yes | Yes |
| POST | No | Not by default |
| PUT | No | Yes |
| PATCH | No | Not guaranteed |
| DELETE | No | Yes |

Repeated POST requests may create multiple employees. Repeated PUT requests setting salary to 60000 leave it at 60000. Repeated DELETE requests leave the employee deleted, even if the response changes from 204 to 404.

POST can support deduplication using an application-defined Idempotency-Key mechanism.

## 12. Spring Boot annotations

| Annotation | Purpose |
|---|---|
| @RestController | REST controller; combines @Controller and @ResponseBody |
| @Controller | MVC controller |
| @ResponseBody | Writes return value into response body |
| @RequestMapping | Request mappings |
| @GetMapping | GET requests |
| @PostMapping | POST requests |
| @PutMapping | PUT requests |
| @PatchMapping | PATCH requests |
| @DeleteMapping | DELETE requests |
| @PathVariable | URI path values |
| @RequestParam | Request parameters |
| @RequestBody | Converts body into Java object |
| @RequestHeader | Reads headers |
| @ResponseStatus | Specifies status |
| @Valid | Triggers validation |
| @ExceptionHandler | Handles exceptions |
| @RestControllerAdvice | Centralized REST exception handling |

Spring uses HTTP message converters, commonly Jackson for JSON serialization and deserialization.

## 13. Sample Employee Management REST API

Application: `employee-management-service`; package: `com.durgasoft`.

```text
com.durgasoft
├── controller/EmployeeController.java
├── service/EmployeeService.java
├── repository/EmployeeRepository.java
├── entity/Employee.java
├── dto/EmployeeRequest.java
├── dto/EmployeeResponse.java
├── exception/GlobalExceptionHandler.java
└── EmployeeManagementServiceApplication.java
```

```java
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
    public ResponseEntity<EmployeeResponse> getEmployee(@PathVariable Long id) {
        return ResponseEntity.ok(employeeService.getEmployee(id));
    }

    @PostMapping
    public ResponseEntity<EmployeeResponse> createEmployee(
            @Valid @RequestBody EmployeeRequest request) {
        EmployeeResponse response = employeeService.createEmployee(request);
        URI location = URI.create("/api/v1/employees/" + response.id());
        return ResponseEntity.created(location).body(response);
    }

    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> updateEmployee(
            @PathVariable Long id, @Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(employeeService.updateEmployee(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteEmployee(@PathVariable Long id) {
        employeeService.deleteEmployee(id);
        return ResponseEntity.noContent().build();
    }
}
```

This illustrative controller assumes imports, service, DTOs and exceptions are implemented separately. It is not a complete runnable project.

`ResponseEntity` provides control over response status, headers and body.

## 14. PathVariable vs RequestParam vs RequestBody

| Annotation | Source | Purpose |
|---|---|---|
| @PathVariable | URI path | Identify resource |
| @RequestParam | Request parameter | Filter or configure request |
| @RequestBody | HTTP body | Structured input |

```java
@GetMapping("/{id}")
public EmployeeResponse getEmployee(@PathVariable Long id) {
    return employeeService.getEmployee(id);
}

@GetMapping(params = "department")
public List<EmployeeResponse> searchEmployees(@RequestParam String department) {
    return employeeService.findByDepartment(department);
}

@PostMapping
public EmployeeResponse createEmployee(@RequestBody EmployeeRequest request) {
    return employeeService.createEmployee(request);
}
```

These are alternative illustrative methods, not additional duplicate mappings to paste into the preceding controller.

## 15. Exception handling

Return consistent errors without exposing stack traces. Spring Boot 3+ supports ProblemDetail.

```json
{
  "type":"about:blank",
  "title":"Employee Not Found",
  "status":404,
  "detail":"Employee with ID 101 does not exist",
  "instance":"/api/v1/employees/101"
}
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(EmployeeNotFoundException.class)
    public ProblemDetail handleEmployeeNotFound(EmployeeNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Employee Not Found");
        return problem;
    }
}
```

## 16. Request validation

Use Jakarta Bean Validation with the Spring Boot validation starter.

```java
public record EmployeeRequest(
    @NotBlank(message = "Name is required") String name,
    @NotBlank(message = "Department is required") String department,
    @NotNull @Positive(message = "Salary must be positive") BigDecimal salary
) {}
```

Apply `@Valid @RequestBody EmployeeRequest request` in the controller.

| Annotation | Purpose |
|---|---|
| @NotNull | Cannot be null |
| @NotBlank | Nonblank string |
| @NotEmpty | Nonempty value |
| @Email | Email format |
| @Size | Length or collection size |
| @Min / @Max | Numeric bounds |
| @Positive | Positive value |
| @Pattern | Regular expression |

## 17. Pagination, sorting and filtering

Returning large collections increases memory usage, traffic and latency. Retrieve smaller batches.

```http
GET /api/v1/employees?page=0&size=10&sort=salary,desc
```

For 50 employees, page size 10 gives five pages (0–4). Spring Data uses zero-based page numbering by default.

```java
@GetMapping
public Page<EmployeeResponse> getEmployees(Pageable pageable) {
    return employeeService.getEmployees(pageable);
}
```

Use this instead of the unpaginated collection mapping. For production, use a stable pagination DTO and enforce a maximum page size.

## 18. REST API security

```mermaid
flowchart TD
    A[Client Request] --> B[Authentication]
    B --> C[Authorization]
    C --> D[REST Controller]
```

Authentication verifies identity; authorization determines permitted operations.

- HTTPS in production; Spring Security; OAuth 2.0 and OpenID Connect where appropriate.
- Validate tokens and inputs; enforce resource-level authorization.
- Configure CORS and rate limiting; avoid exposing secrets in URLs or logs.
- Use DTOs to expose only necessary data.

## 19. Other important concepts

| Concept | Purpose |
|---|---|
| Serialization / Deserialization | Java object to JSON and vice versa |
| DTO | Separate API contract from persistence model |
| CORS | Browser cross-origin access controls |
| API Gateway | Routing and cross-cutting concerns |
| Rate limiting | Restrict request volume |
| Caching | Reduce repeated processing |
| HATEOAS | Hypermedia links for resource interactions |
| OpenAPI | HTTP API description standard |
| Swagger UI | Interactive documentation and testing |
| Correlation ID | Track requests across services |
| Versioning | Manage contract evolution |
| Timeout | Limit waiting time |
| Retry | Reattempt eligible failed requests safely |
| Circuit breaker | Avoid repeated calls to failing services |
| Idempotency key | Prevent duplicate processing when implemented correctly |
| Monitoring | Track errors, availability and latency |

Springdoc OpenAPI commonly exposes `/swagger-ui/index.html` and `/v3/api-docs` when configured.

## 20. Production readiness checklist

- [ ] Resource-oriented, consistent endpoint names
- [ ] Appropriate HTTP methods and status codes
- [ ] API versioning where needed
- [ ] Input validation and DTOs
- [ ] Centralized exception handling
- [ ] Pagination and maximum page size
- [ ] Authentication, authorization and HTTPS
- [ ] OpenAPI documentation
- [ ] Logging and monitoring
- [ ] Timeouts and safe retries
- [ ] Caching and rate limiting where appropriate
- [ ] Unit and integration tests

## 21. Interview questions

| Question | Answer |
|---|---|
| What is REST? | Architectural style for distributed applications |
| What is SOAP? | Standardized XML messaging protocol |
| Is REST a protocol? | No |
| Is JSON mandatory? | No |
| Is HTTP mandatory? | No, but it is commonly used |
| What is statelessness? | No dependence on stored client session context |
| What is idempotency? | Repeated identical requests have the same intended effect |
| Is DELETE idempotent? | Yes |
| Is POST idempotent? | Not by default |
| PUT vs PATCH? | Replacement vs partial modification |
| 200 vs 201? | Success vs resource creation |
| 401 vs 403? | Missing/invalid authentication vs access denied |
| Can GET have a body? | No generally defined semantics; avoid it |
| Why DTOs? | Control API contracts and separate persistence models |
| Why ResponseEntity? | Control status, headers and body |
| What is content negotiation? | Select a suitable representation |
| What is HATEOAS? | Hypermedia-driven interactions |
| What is versioning? | Manage API contract changes |
| REST vs RESTful API? | Architectural style vs API following its constraints |

## 22. Practical assignment

Build an Employee Management REST API using Spring Boot.

| Method | Endpoint | Requirement |
|---|---|---|
| POST | `/api/v1/employees` | Create |
| GET | `/api/v1/employees` | Retrieve all |
| GET | `/api/v1/employees/101` | Retrieve by ID |
| PUT | `/api/v1/employees/101` | Replace |
| PATCH | `/api/v1/employees/101` | Partial update |
| DELETE | `/api/v1/employees/101` | Delete |
| GET | `/api/v1/employees?department=IT` | Filter |
| GET | `/api/v1/employees?page=0&size=10` | Paginate |

Implement validation, DTOs, exception handling, status codes and Swagger documentation. Test using Postman.

**Final takeaway:** REST API development is not merely exposing endpoints with @RestController. It is designing consistent, secure, scalable, resource-oriented interfaces.

# Module 4: Validation & Exception Handling

Employee Command Service — Spring Boot 3.2+, PostgreSQL, Spring Data JPA, Lombok and Jakarta Validation.

## 1. Objectives

- Server-side request validation and Bean Validation annotations.
- `@Valid` versus `@Validated` and custom constraints.
- Application-specific exceptions and centralized exception handling.
- Consistent JSON error responses for POST, PUT, PATCH and DELETE.

Client-side validation improves usability but can be bypassed. Server-side validation protects application data. DTOs validate input, services enforce business rules, and database constraints protect integrity even under concurrent requests.

## 2. Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

Spring Boot 3 uses `jakarta.validation`, while Spring Boot 2 uses `javax.validation`.

## 3. Project structure

```text
com/durgasoft/
  controller/EmployeeController.java
  service/EmployeeService.java
  repository/EmployeeRepository.java
  entity/Employee.java
  dto/EmployeeRequest.java
  dto/EmployeePatchRequest.java
  dto/EmployeeResponse.java
  dto/ErrorResponse.java
  exception/EmployeeNotFoundException.java
  exception/EmployeeAlreadyExistsException.java
  exception/GlobalExceptionHandler.java
  validation/ValidDepartment.java
  validation/DepartmentValidator.java
```

## 4. Bean Validation annotations

| Annotation | Purpose |
|---|---|
| @NotNull | Reject null |
| @NotEmpty | Reject null and empty strings or collections |
| @NotBlank | Reject null, empty and whitespace-only strings |
| @Size | Validate length or collection size |
| @Min / @Max | Numeric bounds |
| @Positive / @PositiveOrZero | Positive or nonnegative number |
| @Email | Email format |
| @Pattern | Regular expression |
| @Past / @Future | Date constraints |
| @DecimalMin / @DecimalMax | Decimal bounds |
| @AssertTrue | Boolean must be true |

`@NotNull` accepts empty strings; `@NotEmpty` accepts whitespace-only strings; `@NotBlank` rejects both. Most other constraints accept null, so combine them with required-field constraints when appropriate.

## 5. Request DTOs

POST and PUT require all writable fields. PATCH validates only supplied non-null fields.

### EmployeeRequest.java

```java
package com.durgasoft.dto;
import jakarta.validation.constraints.*;
import com.durgasoft.validation.ValidDepartment;
import lombok.Data;
@Data
public class EmployeeRequest {
    @NotBlank(message="First name is required")
    @Size(min=2,max=50,message="First name must be 2 to 50 characters")
    private String firstName;
    @NotBlank(message="Last name is required")
    @Size(min=2,max=50,message="Last name must be 2 to 50 characters")
    private String lastName;
    @NotNull(message="Salary is required")
    @Positive(message="Salary must be greater than zero")
    private Double salary;
    @NotBlank(message="Department is required")
    @ValidDepartment
    private String dept;
    @NotBlank(message="Email is required")
    @Email(message="Invalid email format")
    private String email;
}
```

### EmployeePatchRequest.java

```java
package com.durgasoft.dto;
import jakarta.validation.constraints.*;
import com.durgasoft.validation.ValidDepartment;
import lombok.Data;
@Data
public class EmployeePatchRequest {
    @Size(min=2,max=50)
    @Pattern(regexp=".*\\S.*",message="First name must not be blank")
    private String firstName;
    @Size(min=2,max=50)
    @Pattern(regexp=".*\\S.*",message="Last name must not be blank")
    private String lastName;
    @Positive(message="Salary must be greater than zero")
    private Double salary;
    @ValidDepartment
    private String dept;
    @Email(message="Invalid email format")
    @Pattern(regexp=".*\\S.*",message="Email must not be blank")
    private String email;
}
```

## 6. @Valid versus @Validated

| Feature | @Valid | @Validated |
|---|---|---|
| Provider | Jakarta | Spring |
| Request DTO validation | Yes | Yes |
| Select validation groups | No | Yes |
| Cascade nested objects | Yes | Use @Valid on nested fields |
| Activate proxy-based method validation | No | Yes, at class level |

Use `@Valid @RequestBody EmployeeRequest request` for request validation. Use `@Validated` on a service class for proxy-based method validation, e.g. `deleteEmployee(@Positive Long id)`. Spring MVC 6.1+ also supports direct controller parameter constraints without class-level `@Validated`.

## 7. Custom validation

A custom constraint combines an annotation with a `ConstraintValidator`. Here the allowed departments are IT, HR, FINANCE, SALES and OPERATIONS. Null is accepted by the custom validator so requiredness can be handled separately.

### ValidDepartment.java

```java
package com.durgasoft.validation;
import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;
@Documented
@Constraint(validatedBy=DepartmentValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidDepartment {
    String message() default "Department is not supported";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

### DepartmentValidator.java

```java
package com.durgasoft.validation;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import java.util.Locale;
import java.util.Set;
public class DepartmentValidator implements ConstraintValidator<ValidDepartment,String> {
    private static final Set<String> DEPARTMENTS = Set.of("IT","HR","FINANCE","SALES","OPERATIONS");
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || DEPARTMENTS.contains(value.toUpperCase(Locale.ROOT));
    }
}
```

## 8. Application-specific exceptions

Unchecked exceptions propagate to the global handler and normally trigger transaction rollback.

### EmployeeNotFoundException.java

```java
package com.durgasoft.exception;
public class EmployeeNotFoundException extends RuntimeException {
    public EmployeeNotFoundException(String message) { super(message); }
}
```

### EmployeeAlreadyExistsException.java

```java
package com.durgasoft.exception;
public class EmployeeAlreadyExistsException extends RuntimeException {
    public EmployeeAlreadyExistsException(String message) { super(message); }
}
```

## 9. Consistent error response

### ErrorResponse.java

```java
package com.durgasoft.dto;
import lombok.Builder;
import lombok.Data;
import java.time.Instant;
import java.util.Map;
@Data @Builder
public class ErrorResponse {
    private Instant timestamp;
    private int status;
    private String error;
    private String errorCode;
    private String message;
    private String path;
    private Map<String,String> validationErrors;
}
```

## 10. Global exception handling

`@ControllerAdvice` provides cross-controller handling, including MVC views. `@RestControllerAdvice` combines it with `@ResponseBody`, making it suitable for JSON REST APIs. `@ExceptionHandler` maps exceptions to responses.

### GlobalExceptionHandler.java

```java
package com.durgasoft.exception;
import com.durgasoft.dto.ErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.validation.ConstraintViolationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.*;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.method.annotation.HandlerMethodValidationException;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.ErrorResponseException;
import java.time.Instant;
import java.util.*;
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ErrorResponse> notFound(EmployeeNotFoundException ex,HttpServletRequest req) {
        return build(HttpStatus.NOT_FOUND,"EMPLOYEE_NOT_FOUND",ex.getMessage(),req,Map.of());
    }
    @ExceptionHandler(EmployeeAlreadyExistsException.class)
    public ResponseEntity<ErrorResponse> duplicate(EmployeeAlreadyExistsException ex,HttpServletRequest req) {
        return build(HttpStatus.CONFLICT,"EMPLOYEE_ALREADY_EXISTS",ex.getMessage(),req,Map.of());
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> invalid(MethodArgumentNotValidException ex,HttpServletRequest req) {
        Map<String,String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(e -> errors.merge(e.getField(),Objects.toString(e.getDefaultMessage(),"Invalid value"),(a,b)->a+"; "+b));
        return build(HttpStatus.BAD_REQUEST,"VALIDATION_FAILED","Request validation failed",req,errors);
    }
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ErrorResponse> constraint(ConstraintViolationException ex,HttpServletRequest req) {
        Map<String,String> errors = new LinkedHashMap<>();
        ex.getConstraintViolations().forEach(v -> errors.put(v.getPropertyPath().toString(),v.getMessage()));
        return build(HttpStatus.BAD_REQUEST,"CONSTRAINT_VIOLATION","Invalid method parameter",req,errors);
    }
    @ExceptionHandler(HandlerMethodValidationException.class)
    public ResponseEntity<ErrorResponse> methodValidation(HandlerMethodValidationException ex,HttpServletRequest req) {
        if (ex.isForReturnValue()) return build(HttpStatus.INTERNAL_SERVER_ERROR,"INTERNAL_SERVER_ERROR","Unexpected error",req,Map.of());
        Map<String,String> errors = new LinkedHashMap<>();
        ex.getAllValidationResults().forEach(r -> r.getResolvableErrors().forEach(e -> errors.merge(Objects.toString(r.getMethodParameter().getParameterName(),"parameter"),Objects.toString(e.getDefaultMessage(),"Invalid value"),(a,b)->a+"; "+b)));
        return build(HttpStatus.BAD_REQUEST,"METHOD_VALIDATION_FAILED","Invalid request parameter",req,errors);
    }
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ErrorResponse> invalidJson(HttpMessageNotReadableException ex,HttpServletRequest req) {
        return build(HttpStatus.BAD_REQUEST,"INVALID_JSON","Invalid or missing request body",req,Map.of());
    }
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ErrorResponse> typeMismatch(MethodArgumentTypeMismatchException ex,HttpServletRequest req) {
        return build(HttpStatus.BAD_REQUEST,"INVALID_PARAMETER","Invalid parameter: "+ex.getName(),req,Map.of());
    }
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> integrity(DataIntegrityViolationException ex,HttpServletRequest req) {
        log.warn("Database constraint violation",ex);
        return build(HttpStatus.CONFLICT,"DATA_INTEGRITY_VIOLATION","Request conflicts with database constraints",req,Map.of());
    }
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> unexpected(Exception ex,HttpServletRequest req) {
        if (ex instanceof org.springframework.web.ErrorResponse e) {
            HttpStatus status = HttpStatus.resolve(e.getStatusCode().value());
            if (status != null) {
                var response = build(status,"HTTP_"+status.value(),status.getReasonPhrase(),req,Map.of());
                return ResponseEntity.status(status).headers(e.getHeaders()).body(response.getBody());
            }
        }
        log.error("Unexpected application error",ex);
        return build(HttpStatus.INTERNAL_SERVER_ERROR,"INTERNAL_SERVER_ERROR","Something went wrong",req,Map.of());
    }
    private ResponseEntity<ErrorResponse> build(HttpStatus status,String code,String message,HttpServletRequest req,Map<String,String> errors) {
        return ResponseEntity.status(status).body(ErrorResponse.builder()
            .timestamp(Instant.now()).status(status.value()).error(status.getReasonPhrase())
            .errorCode(code).message(message).path(req.getRequestURI()).validationErrors(errors).build());
    }
}
```

## 11. Employee command service implementation

### Employee.java

```java
package com.durgasoft.entity;
import jakarta.persistence.*;
import lombok.Data;
@Data @Entity @Table(name="employee")
public class Employee {
    @Id @GeneratedValue(strategy=GenerationType.IDENTITY)
    private Long id;
    @Column(name="first_name",nullable=false)
    private String firstName;
    @Column(name="last_name",nullable=false)
    private String lastName;
    private Double salary;
    private String dept;
    @Column(nullable=false,unique=true)
    private String email;
}
```

### EmployeeResponse.java

```java
package com.durgasoft.dto;
import lombok.*;
@Data @Builder
public class EmployeeResponse {
    private Long id;
    private String firstName;
    private String lastName;
    private Double salary;
    private String dept;
    private String email;
}
```

### EmployeeRepository.java

```java
package com.durgasoft.repository;
import com.durgasoft.entity.Employee;
import org.springframework.data.jpa.repository.JpaRepository;
public interface EmployeeRepository extends JpaRepository<Employee,Long> {
    boolean existsByEmail(String email);
    boolean existsByEmailAndIdNot(String email,Long id);
}
```

### EmployeeService.java

```java
package com.durgasoft.service;
import com.durgasoft.dto.*;
import com.durgasoft.entity.Employee;
import com.durgasoft.repository.EmployeeRepository;
import com.durgasoft.exception.*;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
@Service @RequiredArgsConstructor @Transactional
public class EmployeeService {
    private final EmployeeRepository employeeRepository;
    public EmployeeResponse addEmployee(EmployeeRequest request) {
        if (employeeRepository.existsByEmail(request.getEmail())) throw new EmployeeAlreadyExistsException("Employee already exists with email: "+request.getEmail());
        Employee employee = new Employee();
        employee.setFirstName(request.getFirstName());
        employee.setLastName(request.getLastName());
        employee.setSalary(request.getSalary());
        employee.setDept(request.getDept());
        employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }
    public EmployeeResponse updateEmployee(Long id,EmployeeRequest request) {
        Employee employee = findEmployeeById(id);
        checkEmail(request.getEmail(),id);
        employee.setFirstName(request.getFirstName());
        employee.setLastName(request.getLastName());
        employee.setSalary(request.getSalary());
        employee.setDept(request.getDept());
        employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }
    public EmployeeResponse patchEmployee(Long id,EmployeePatchRequest request) {
        Employee employee = findEmployeeById(id);
        if (request.getEmail()!=null) checkEmail(request.getEmail(),id);
        if (request.getFirstName() != null) employee.setFirstName(request.getFirstName());
        if (request.getLastName() != null) employee.setLastName(request.getLastName());
        if (request.getSalary() != null) employee.setSalary(request.getSalary());
        if (request.getDept() != null) employee.setDept(request.getDept());
        if (request.getEmail() != null) employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }
    public void deleteEmployee(Long id) { employeeRepository.delete(findEmployeeById(id)); }
    private void checkEmail(String email,Long id) {
        if (employeeRepository.existsByEmailAndIdNot(email,id)) throw new EmployeeAlreadyExistsException("Email already registered: "+email);
    }
    private Employee findEmployeeById(Long id) {
        return employeeRepository.findById(id).orElseThrow(()->new EmployeeNotFoundException("Employee not found with ID: "+id));
    }
    private EmployeeResponse buildEmployeeResponse(Employee employee) {
        return EmployeeResponse.builder().id(employee.getId())
            .firstName(employee.getFirstName())
            .lastName(employee.getLastName())
            .salary(employee.getSalary())
            .dept(employee.getDept())
            .email(employee.getEmail())
            .build();
    }
}
```

### EmployeeController.java

```java
package com.durgasoft.controller;
import com.durgasoft.dto.*;
import com.durgasoft.service.EmployeeService;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Positive;
import lombok.RequiredArgsConstructor;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;
@RestController @RequestMapping("/api/v1/employees") @RequiredArgsConstructor
public class EmployeeController {
    private final EmployeeService employeeService;
    @PostMapping
    public ResponseEntity<EmployeeResponse> addEmployee(@Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(employeeService.addEmployee(request));
    }
    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> updateEmployee(@PathVariable @Positive Long id,@Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(employeeService.updateEmployee(id,request));
    }
    @PatchMapping("/{id}")
    public ResponseEntity<EmployeeResponse> patchEmployee(@PathVariable @Positive Long id,@Valid @RequestBody EmployeePatchRequest request) {
        return ResponseEntity.ok(employeeService.patchEmployee(id,request));
    }
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteEmployee(@PathVariable @Positive Long id) {
        employeeService.deleteEmployee(id);
        return ResponseEntity.noContent().build();
    }
}
```

## 12. PostgreSQL constraints

After checking existing records for duplicates and nulls, apply a migration if these constraints do not already exist:

```sql
ALTER TABLE employee ADD CONSTRAINT uk_employee_email UNIQUE (email);
ALTER TABLE employee ALTER COLUMN email SET NOT NULL;
```

Two concurrent requests can both pass `existsByEmail()`. The unique constraint ensures only one can commit. Service checks improve error messages; database constraints guarantee integrity.

## 13. Execution flow

```mermaid
flowchart TD
 A[Client / Postman] --> B[Controller]
 B --> C[Bean and custom validation]
 C -->|Valid| D[EmployeeService]
 D --> E[Repository]
 E --> F[PostgreSQL]
 F --> G[Success response]
 C -->|Invalid| H[GlobalExceptionHandler]
 D -->|Business exception| H
 E -->|Database exception| H
 H --> I[Consistent JSON ErrorResponse]
```

## 14. Postman testing

Base URL: `http://localhost:8080/api/v1/employees`. Select Body → raw → JSON and set Content-Type to application/json. Use the actual generated employee ID instead of 1. Test DELETE last.

### Valid POST

```json
{"firstName":"Ravi","lastName":"Kumar","salary":75000,"dept":"IT","email":"ravi@gmail.com"}
```

Expected: 201 Created. Repeating this request with the same email returns 409 Conflict.

### Invalid POST

```json
{"firstName":"","lastName":"Kumar","salary":-5000,"dept":"XYZ","email":"invalid-email"}
```

Expected: 400 Bad Request, for example:

```json
{
  "timestamp":"2026-12-10T13:48:00Z",
  "status":400,
  "error":"Bad Request",
  "errorCode":"VALIDATION_FAILED",
  "message":"Request validation failed",
  "path":"/api/v1/employees",
  "validationErrors":{
    "firstName":"First name is required; First name must be 2 to 50 characters",
    "salary":"Salary must be greater than zero",
    "dept":"Department is not supported",
    "email":"Invalid email format"
  }
}
```

Message order may vary. Invalid request DTOs are rejected before the service executes.

### PUT /1

```json
{"firstName":"Ravi","lastName":"Kumar","salary":85000,"dept":"FINANCE","email":"ravi@gmail.com"}
```

Expected: 200 OK.

### PATCH /1

```json
{"salary":95000}
```

Expected: 200 OK; other fields remain unchanged. Sending `{"salary":-1000}` returns 400.

### DELETE /1

No body. Expected: 204 No Content.

### Additional tests

| Request | Expected |
|---|---|
| PATCH /99999 with valid body (missing ID) | 404 |
| DELETE /99999 (missing ID) | 404 |
| DELETE /-1 | 400 |
| DELETE /abc | 400 |
| POST with malformed JSON | 400 |
| POST with duplicate email | 409 |

Example missing employee response:

```json
{"timestamp":"2026-12-10T13:48:00Z","status":404,"error":"Not Found","errorCode":"EMPLOYEE_NOT_FOUND","message":"Employee not found with ID: 99999","path":"/api/v1/employees/99999","validationErrors":{}}
```

## 15. HTTP status codes

| Code | Meaning |
|---|---|
| 200 | Updated successfully |
| 201 | Created |
| 204 | Deleted, no response body |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 409 | Conflict |
| 415 | Unsupported media type |
| 500 | Unexpected server error |

## 16. Best practices and limitations

- Keep request validation in DTOs, business validation in services, and integrity constraints in PostgreSQL.
- Use a separate PATCH DTO and wrapper types such as Double.
- This PATCH implementation ignores explicit null values; use JSON Merge Patch or presence tracking if clearing fields is required.
- The department list and mandatory fields are illustrative business rules. Email uniqueness is case-sensitive in this example.
- Avoid returning stack traces or raw database errors to clients.
- For production, consider extending ResponseEntityExceptionHandler, refining database error classification, and handling security filter errors separately.
- The examples assume Spring Boot 3.2+ and an existing configured project; code has not been compiled or executed against your project.

**Summary:** Clean controllers, validated DTOs, transactional services, custom exceptions, and centralized error handling provide a consistent and maintainable REST API.

# Exception Handling in Java and Spring Boot

## 1. What is an exception?

An exception is an event during program execution that disrupts its normal flow. Java creates an exception object containing information about the failure.

``` java
int divisor = 0;
int result = 100 / divisor; // ArithmeticException
```

  Scenario                     Exception
  ---------------------------- --------------------------------
  Integer division by zero     ArithmeticException
  Accessing a null reference   NullPointerException
  Invalid array index          ArrayIndexOutOfBoundsException
  Invalid numeric string       NumberFormatException
  Missing file                 FileNotFoundException
  Database failure             SQLException

### Exception hierarchy

``` mermaid
graph TD
Object --> Throwable
Throwable --> Error
Throwable --> Exception
Exception --> IOException
Exception --> SQLException
Exception --> RuntimeException
RuntimeException --> NullPointerException
RuntimeException --> ArithmeticException
RuntimeException --> EmployeeNotFoundException
```

Checked exceptions must be caught or declared. Unchecked exceptions (RuntimeException and its subclasses) do not have this requirement. Both occur during execution. Errors are also unchecked and generally should not be caught for routine recovery.

## 2. Ways to handle exceptions in Java

### try-catch

``` java
try {
    int divisor = 0;
    System.out.println(100 / divisor);
} catch (ArithmeticException ex) {
    System.out.println("Cannot divide by zero");
}
System.out.println("Program completed");
```

### Multiple catch blocks

``` java
try {
    int number = Integer.parseInt("ABC");
    System.out.println(100 / number);
} catch (NumberFormatException ex) {
    System.out.println("Invalid number");
} catch (ArithmeticException ex) {
    System.out.println("Cannot divide by zero");
} catch (Exception ex) {
    System.out.println("Unexpected failure");
}
```

Place specific exception types before general types.

### finally

``` java
try {
    int divisor = 0;
    System.out.println(100 / divisor);
} catch (ArithmeticException ex) {
    System.out.println("Exception handled");
} finally {
    System.out.println("Cleanup");
}
```

The finally block generally executes regardless of success or failure, except in situations such as abrupt JVM termination.

### throw

``` java
public void validateSalary(Double salary) {
    if (salary == null || salary <= 0) {
        throw new IllegalArgumentException("Salary must be positive");
    }
}
```

### throws

``` java
public String readFile() throws java.io.IOException {
    return java.nio.file.Files.readString(java.nio.file.Path.of("employee.txt"));
}
```

  ---------------------------------------------------------------------------
  throw                                   throws
  --------------------------------------- -----------------------------------
  Explicitly throws an exception object   Declares possible exception types

  Inside method body                      In method signature

  One object per statement                Can declare multiple types
  ---------------------------------------------------------------------------

Neither keyword directly handles an exception; both support propagation.

### Try-with-resources

``` java
try (java.io.BufferedReader reader = new java.io.BufferedReader(
        new java.io.FileReader("employee.txt"))) {
    System.out.println(reader.readLine());
} catch (java.io.IOException ex) {
    System.out.println("Unable to read file");
}
```

Resources implementing AutoCloseable are automatically closed.

## 3. Custom exceptions

A custom exception is a user-defined exception representing an application-specific failure. It improves readability and enables specific handling of business failures.

### Checked custom exception

``` java
public class InvalidSalaryException extends Exception {
    public InvalidSalaryException(String message) {
        super(message);
    }
}
```

``` java
public void validateSalary(Double salary) throws InvalidSalaryException {
    if (salary == null || salary <= 0) {
        throw new InvalidSalaryException("Salary must be positive");
    }
}
```

### Unchecked custom exception

``` java
public class EmployeeNotFoundException extends RuntimeException {
    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

`super(message)` passes the message to the parent constructor; `getMessage()` retrieves it. Unchecked exceptions are commonly used for Spring REST business failures and trigger transaction rollback by default.

## 4. Global exception handling in Spring Boot

Global exception handling centralizes conversion of exceptions into HTTP responses across controllers. It is not a separate type of Java exception.

Without it, each controller may repeat try-catch blocks. With it, controllers delegate business operations and Spring MVC routes propagated exceptions to matching handlers.

  ----------------------------------------------------------------------------------------
  Annotation                          Purpose
  ----------------------------------- ----------------------------------------------------
  @ControllerAdvice                   Centralized controller advice, including MVC views

  @RestControllerAdvice               Controller advice with response-body semantics

  @ExceptionHandler                   Maps exception types to handler methods

  @ResponseStatus                     Specifies HTTP status
  ----------------------------------------------------------------------------------------

`@RestControllerAdvice` combines `@ControllerAdvice` and `@ResponseBody`. It is convenient for JSON REST APIs.

### Simple example

``` java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handleEmployeeNotFound(EmployeeNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
    }
}
```

A structured ErrorResponse is preferable to a plain string.

## 5. Employee Command Service implementation

Assumes Spring Boot 3.x, Lombok, Spring Data JPA, PostgreSQL and existing employee DTOs/entity/repository.

``` text
com.durgasoft
├── controller/EmployeeController.java
├── service/EmployeeService.java
├── repository/EmployeeRepository.java
├── entity/Employee.java
├── dto/EmployeeRequest.java
├── dto/EmployeePatchRequest.java
├── dto/EmployeeResponse.java
├── dto/ErrorResponse.java
└── exception/
    ├── EmployeeNotFoundException.java
    └── GlobalExceptionHandler.java
```

### Step 1: EmployeeNotFoundException.java

``` java
package com.durgasoft.exception;

public class EmployeeNotFoundException extends RuntimeException {
    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### Step 2: ErrorResponse.java

``` java
package com.durgasoft.dto;

import lombok.Builder;
import lombok.Data;
import java.time.Instant;

@Data
@Builder
public class ErrorResponse {
    private Instant timestamp;
    private int status;
    private String error;
    private String errorCode;
    private String message;
    private String path;
}
```

### Step 3: GlobalExceptionHandler.java

``` java
package com.durgasoft.exception;

import com.durgasoft.dto.ErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.time.Instant;

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleEmployeeNotFound(
            EmployeeNotFoundException ex, HttpServletRequest request) {
        ErrorResponse response = ErrorResponse.builder()
                .timestamp(Instant.now())
                .status(HttpStatus.NOT_FOUND.value())
                .error(HttpStatus.NOT_FOUND.getReasonPhrase())
                .errorCode("EMPLOYEE_NOT_FOUND")
                .message(ex.getMessage())
                .path(request.getRequestURI())
                .build();
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(response);
    }
}
```

### Step 4: EmployeeService.java

Replace ResponseStatusException with EmployeeNotFoundException. The service reports the business failure; the handler determines the HTTP status.

``` java
package com.durgasoft.service;

import com.durgasoft.dto.*;
import com.durgasoft.entity.Employee;
import com.durgasoft.exception.EmployeeNotFoundException;
import com.durgasoft.repository.EmployeeRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Transactional
public class EmployeeService {
    private final EmployeeRepository employeeRepository;

    public EmployeeResponse addEmployee(EmployeeRequest request) {
        Employee employee = new Employee();
        employee.setFirstName(request.getFirstName());
        employee.setLastName(request.getLastName());
        employee.setSalary(request.getSalary());
        employee.setDept(request.getDept());
        employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }

    public EmployeeResponse updateEmployee(Long id, EmployeeRequest request) {
        Employee employee = findEmployeeById(id);
        employee.setFirstName(request.getFirstName());
        employee.setLastName(request.getLastName());
        employee.setSalary(request.getSalary());
        employee.setDept(request.getDept());
        employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }

    public EmployeeResponse patchEmployee(Long id, EmployeePatchRequest request) {
        Employee employee = findEmployeeById(id);
        if (request.getFirstName() != null) employee.setFirstName(request.getFirstName());
        if (request.getLastName() != null) employee.setLastName(request.getLastName());
        if (request.getSalary() != null) employee.setSalary(request.getSalary());
        if (request.getDept() != null) employee.setDept(request.getDept());
        if (request.getEmail() != null) employee.setEmail(request.getEmail());
        return buildEmployeeResponse(employeeRepository.save(employee));
    }

    public void deleteEmployee(Long id) {
        employeeRepository.delete(findEmployeeById(id));
    }

    private Employee findEmployeeById(Long id) {
        return employeeRepository.findById(id)
                .orElseThrow(() -> new EmployeeNotFoundException(
                        "Employee not found with ID: " + id));
    }

    private EmployeeResponse buildEmployeeResponse(Employee employee) {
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

### Step 5: EmployeeController.java

``` java
package com.durgasoft.controller;

import com.durgasoft.dto.*;
import com.durgasoft.service.EmployeeService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
public class EmployeeController {
    private final EmployeeService employeeService;

    @PostMapping
    public ResponseEntity<EmployeeResponse> addEmployee(@Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(employeeService.addEmployee(request));
    }

    @PutMapping("/{id}")
    public ResponseEntity<EmployeeResponse> updateEmployee(@PathVariable Long id,
            @Valid @RequestBody EmployeeRequest request) {
        return ResponseEntity.ok(employeeService.updateEmployee(id, request));
    }

    @PatchMapping("/{id}")
    public ResponseEntity<EmployeeResponse> patchEmployee(@PathVariable Long id,
            @Valid @RequestBody EmployeePatchRequest request) {
        return ResponseEntity.ok(employeeService.patchEmployee(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteEmployee(@PathVariable Long id) {
        employeeService.deleteEmployee(id);
        return ResponseEntity.noContent().build();
    }
}
```

## 6. Architecture and execution flow

``` mermaid
graph TD
A[Client: DELETE /api/v1/employees/999] --> B[EmployeeController]
B --> C[EmployeeService]
C --> D[EmployeeRepository.findById]
D --> E[PostgreSQL]
E --> F{Employee exists?}
F -->|Yes| G[Delete employee]
G --> H[204 No Content]
F -->|No: Optional.empty| I[Service throws EmployeeNotFoundException]
I --> J[Spring MVC exception resolution]
J --> K[GlobalExceptionHandler]
K --> L[Build ErrorResponse]
L --> M[404 Not Found JSON]
```

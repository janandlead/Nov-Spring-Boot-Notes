# Spring Boot – Bean Scopes

## 1. What is Bean Scope?

Bean scope defines how many instances of a Spring bean are created, how they are shared, and how long they exist. Spring manages beans declared using `@Component`, `@Service`, `@Repository`, `@Controller`, or `@Bean`.

## 2. Types of Bean Scopes

| Scope | Description |
|---|---|
| Singleton | One instance per bean definition per IoC container |
| Prototype | New instance for every bean retrieval |
| Request | One instance per HTTP request |
| Session | One instance per HTTP session |
| Application | One instance per ServletContext |
| WebSocket | One instance per WebSocket session |

Singleton is the default. Singleton and prototype work in regular Spring containers; the other scopes require appropriate web infrastructure.

## 3. Singleton Scope

```java
package com.durgasoft.service;

import org.springframework.stereotype.Service;
import org.springframework.context.annotation.Scope;

@Service
@Scope("singleton") // Optional: default scope
public class EmployeeService {
    public EmployeeService() {
        System.out.println("EmployeeService object created");
    }
}
```

### Execution flow

```mermaid
flowchart TD
    A[Bean request 1] --> D[EmployeeService instance 101]
    B[Bean request 2] --> D
    C[Bean request 3] --> D
```

### Testing

```java
@SpringBootApplication
public class EmployeeManagementApplication {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(
            EmployeeManagementApplication.class, args);
        EmployeeService service1 = context.getBean(EmployeeService.class);
        EmployeeService service2 = context.getBean(EmployeeService.class);
        System.out.println(service1 == service2);
    }
}
```

Output:

```text
EmployeeService object created
true
```

Use singleton for stateless services, repositories, controllers and business logic. It reduces object creation and memory overhead. Mutable instance fields are shared across threads; singleton does not guarantee thread safety.

## 4. Prototype Scope

A new object is created whenever the bean is retrieved from the container.

```java
@Service
@Scope("prototype")
public class EmployeeService {
    public EmployeeService() {
        System.out.println("EmployeeService object created");
    }
}
```

```mermaid
flowchart TD
    A[Bean request 1] --> D[Instance 101]
    B[Bean request 2] --> E[Instance 102]
    C[Bean request 3] --> F[Instance 103]
```

### Testing

```java
EmployeeService service1 = context.getBean(EmployeeService.class);
EmployeeService service2 = context.getBean(EmployeeService.class);
System.out.println(service1 == service2);
```

Output:

```text
EmployeeService object created
EmployeeService object created
false
```

Use prototype for independent stateful task processors. It avoids sharing instance state but increases object creation. Spring initializes prototype beans but does not automatically invoke their destruction callbacks.

## 5. Singleton vs Prototype

| Feature | Singleton | Prototype |
|---|---|---|
| Instances | One per bean definition per container | New per retrieval |
| Creation | Usually at startup | On retrieval |
| Sharing | Shared | Independent |
| Default | Yes | No |
| Memory usage | Generally lower | Potentially higher |
| Use case | Stateless components | Independent stateful components |
| Initialization | Managed by Spring | Managed by Spring |
| Destruction | Managed by Spring | Consumer responsibility |
| Thread safety | Not guaranteed | Not guaranteed |

## 6. Request Scope

One bean instance is used throughout an HTTP request. Another request gets another instance.

```java
@Component
@RequestScope
public class RequestData {
    private final String requestId = UUID.randomUUID().toString();

    public String getRequestId() {
        return requestId;
    }
}
```

```java
@RestController
public class EmployeeController {
    private final RequestData requestData;

    public EmployeeController(RequestData requestData) {
        this.requestData = requestData;
    }

    @GetMapping("/request-id")
    public String getRequestId() {
        return requestData.getRequestId();
    }
}
```

```mermaid
flowchart TD
    A[HTTP Request 1] --> B[Controller] --> C[RequestData 101]
    D[HTTP Request 2] --> E[Controller] --> F[RequestData 102]
```

Test `GET http://localhost:8080/request-id` multiple times. Each request returns a different UUID.

### Different ways to define request scope

```java
@RequestScope
```

```java
@Scope(value = WebApplicationContext.SCOPE_REQUEST,
       proxyMode = ScopedProxyMode.TARGET_CLASS)
```

Prefer `@RequestScope`: it is concise, readable, and configures a class-based scoped proxy by default. The proxy allows a singleton controller to access the bean associated with the current request.

Use cases: correlation IDs, request tracking, temporary request-specific data.

## 7. Session Scope

One instance per HTTP session. Requests sharing a session reuse the same bean.

```java
@Component
@SessionScope
public class ShoppingCart {
    private final List<String> products = new ArrayList<>();

    public void addProduct(String product) {
        products.add(product);
    }

    public List<String> getProducts() {
        return products;
    }
}
```

```java
@RestController
@RequestMapping("/cart")
public class CartController {
    private final ShoppingCart shoppingCart;

    public CartController(ShoppingCart shoppingCart) {
        this.shoppingCart = shoppingCart;
    }

    @PostMapping("/add")
    public String addProduct(@RequestParam String product) {
        shoppingCart.addProduct(product);
        return "Product added successfully";
    }

    @GetMapping
    public List<String> getProducts() {
        return shoppingCart.getProducts();
    }
}
```

```mermaid
flowchart TD
    A[Session A: Request 1] --> C[Cart A]
    B[Session A: Request 2] --> C
    D[Session B: Request 1] --> E[Cart B]
```

| Session | Operation | Cart |
|---|---|---|
| A | Add Laptop | Laptop |
| A | Add Mobile | Laptop, Mobile |
| B | Add TV | TV |
| A | View cart | Laptop, Mobile |

Test with different browsers or separate session cookies. The bean is destroyed when its session expires or is invalidated. Use for carts, multi-step forms and preferences. This illustrative mutable cart is not designed for concurrent production access.

## 8. Application Scope

One instance per bean definition per ServletContext, shared across requests and sessions.

```java
@Component
@ApplicationScope
public class ApplicationData {
    private final AtomicInteger visitorCount = new AtomicInteger(0);

    public int incrementVisitorCount() {
        return visitorCount.incrementAndGet();
    }
}
```

| Singleton | Application |
|---|---|
| Per IoC container | Per ServletContext |
| Works in non-web applications | Requires servlet web application |
| Managed within Spring container | Also exposed as ServletContext attribute |
| Default | Explicitly configured |

Both can appear similar in a typical application with one context.

## 9. WebSocket Scope

One bean instance per WebSocket session in supported Spring WebSocket messaging infrastructure.

```java
@Component
@Scope(value = "websocket", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class ChatSessionData {
}
```

Use for chat connection state and live messaging.

## 10. Bean Scope and Lifecycle

```mermaid
flowchart LR
    A[Create] --> B[Inject dependencies] --> C[Initialize] --> D[Use] --> E[Destroy on shutdown]
```

For prototype beans, Spring creates, injects and initializes the bean, then hands it to the consumer. Cleanup is the consumer's responsibility.

```java
@Component
@Scope("singleton")
public class EmployeeService {
    @PostConstruct
    public void init() {
        System.out.println("Bean initialized");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean destroyed");
    }
}
```

| Lifecycle operation | Singleton | Prototype |
|---|---|---|
| Creation | Spring | Spring |
| Dependency injection | Spring | Spring |
| @PostConstruct | Spring | Spring |
| @PreDestroy | Spring | Consumer responsibility |

Non-lazy singleton beans are normally created during container initialization.

## 11. Injecting Prototype into Singleton

### Problem

```java
@Component
@Scope("prototype")
public class TaskProcessor {
    public void process() {
        System.out.println(this);
    }
}
```

```java
@Service
public class EmployeeService {
    private final TaskProcessor taskProcessor;

    public EmployeeService(TaskProcessor taskProcessor) {
        this.taskProcessor = taskProcessor;
    }

    public void execute() {
        taskProcessor.process();
    }
}
```

Calling `execute()` repeatedly uses the same injected prototype instance because the singleton's dependencies are injected once.

### Solution: ObjectProvider

```java
@Service
public class EmployeeService {
    private final ObjectProvider<TaskProcessor> provider;

    public EmployeeService(ObjectProvider<TaskProcessor> provider) {
        this.provider = provider;
    }

    public void execute() {
        TaskProcessor taskProcessor = provider.getObject();
        taskProcessor.process();
    }
}
```

```mermaid
flowchart TD
    A[Singleton EmployeeService] --> B[ObjectProvider]
    B -->|getObject call 1| C[Prototype 101]
    B -->|getObject call 2| D[Prototype 102]
    B -->|getObject call 3| E[Prototype 103]
```

Each `getObject()` call retrieves a new prototype instance.

## 12. Are Singleton Beans Thread-Safe?

No. Avoid mutable shared instance fields unless properly synchronized.

### Incorrect approach

```java
@Service
public class EmployeeService {
    private String employeeName;

    public String processEmployee(String name) {
        this.employeeName = name;
        return employeeName;
    }
}
```

Concurrent requests may overwrite the field.

### Recommended approach

```java
@Service
public class EmployeeService {
    public String processEmployee(String name) {
        String employeeName = name;
        return employeeName;
    }
}
```

Prefer stateless singleton services. Local variables are independent per invocation, although referenced mutable objects can still be shared.

## 13. Choosing the Right Scope

| Requirement | Scope |
|---|---|
| EmployeeService, Repository, Controller | Singleton |
| Independent stateful task processor | Prototype |
| Request tracking ID | Request |
| Shopping cart | Session |
| Servlet-wide shared data | Application |
| Chat connection state | WebSocket |

## 14. Annotation Cheat Sheet

```java
@Component // Default singleton
@Scope("singleton")
@Scope("prototype")
@RequestScope
@SessionScope
@ApplicationScope
@Scope("websocket")
```

These are alternative declarations, not annotations to apply together.

## 15. Interview Questions

| Question | Answer |
|---|---|
| What is bean scope? | Defines bean creation, sharing and lifetime. |
| Default scope? | Singleton. |
| Singleton means one instance per JVM? | No, per bean definition per container. |
| Is singleton thread-safe? | Not automatically. |
| When is prototype created? | On each retrieval from the container. |
| Does Spring destroy prototypes? | It does not automatically invoke destruction callbacks. |
| Does each method call create a prototype? | No. |
| How to retrieve a fresh prototype inside a singleton? | ObjectProvider, among other approaches. |
| Request vs prototype? | One per HTTP request vs new per retrieval. |
| Request vs session? | One HTTP request vs one HTTP session. |
| Can a singleton inject a request bean? | Yes, with a scoped proxy or appropriate provider. |

## 16. Summary

Use singleton for most Spring Boot components. Choose another scope when the required lifetime or state isolation differs.

**Notes:** Examples are independent teaching snippets for `employee-management-service` using Spring Boot conventions. Some imports are omitted for readability. For Spring Boot 3+, lifecycle annotations come from `jakarta.annotation`. Web examples require Spring Web; WebSocket scope requires appropriate messaging configuration. Mermaid diagrams require a compatible Markdown viewer. Code examples have not been executed.

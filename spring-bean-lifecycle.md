# Spring Bean Lifecycle

## 1. Introduction

A Spring bean is an object created, configured and managed by the Spring IoC container. The bean lifecycle describes how Spring creates, initializes, uses and destroys that object.

Lifecycle callbacks help initialize caches, validate configuration, prepare resources and release resources gracefully.

## 2. Lifecycle execution flow

```mermaid
flowchart TD
 A[Read bean definition] --> B[Constructor / instantiation]
 B --> C[Populate dependencies]
 C --> D[BeanNameAware and other applicable Aware callbacks]
 D --> E[Before-initialization BeanPostProcessors]
 E --> F[InitializingBean.afterPropertiesSet]
 F --> G[Custom init method]
 G --> H[After-initialization BeanPostProcessors]
 H --> I[Bean ready for use]
 I --> J[Managed destruction begins]
 J --> K[PreDestroy callback]
 K --> L[DisposableBean.destroy]
 L --> M[Custom destroy method]
```

`@PostConstruct` executes within the before-initialization post-processor phase, before `afterPropertiesSet()`. `@PreDestroy` is invoked by a destruction-aware post-processor. Individual processor ordering can vary. The diagram represents the normal lifecycle, not every possible extension or proxy-creation path.

## 3. Constructor and dependency injection

Spring instantiates the bean using a constructor or factory method. Constructor-injected dependencies are available in the constructor; field and setter injection happen after instantiation.

```java
@Service
public class EmployeeService {
    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Use constructors to assign mandatory dependencies, initialize final fields and validate arguments. Prefer constructor injection for required dependencies.

## 4. @PostConstruct

Executes once per managed bean instance after dependency injection and before normal initialization completes.

```java
import jakarta.annotation.PostConstruct;

@PostConstruct
public void init() {
    System.out.println("Employee service initialized");
}
```

Use it for lightweight cache initialization, configuration validation or preparing owned resources. For heavy startup work requiring the application context to be ready, consider `ApplicationRunner`, `CommandLineRunner` or `ApplicationReadyEvent` as appropriate. Do not rely on proxy-based `@Transactional`, `@Async` or caching advice on the initialization callback itself.

| Constructor | @PostConstruct |
|---|---|
| Creates and initializes the Java object | Initializes the managed bean |
| Constructor dependencies available | Field, setter and constructor dependencies available |
| Can accept arguments | Standard bean callback takes no arguments |
| Executes with `new` | Not automatically invoked with `new` |
| Suitable for simple initialization | Suitable for dependency-based preparation |

## 5. @PreDestroy

Executes before managed bean destruction, for example during graceful application shutdown or session invalidation.

```java
import jakarta.annotation.PreDestroy;

@PreDestroy
public void cleanup() {
    System.out.println("Releasing owned resources");
}
```

Use it to close manually created connections, files, sockets or Kafka clients, and to shut down custom executors. Do not manually close shared resources already managed by Spring. It is not guaranteed to execute during a JVM crash or `kill -9`.

## 6. InitializingBean

Package: `org.springframework.beans.factory.InitializingBean`

Spring calls `afterPropertiesSet()` after dependency population and `@PostConstruct`.

```java
@Component
public class EmployeeInitializer implements InitializingBean {
    @Override
    public void afterPropertiesSet() {
        System.out.println("InitializingBean executed");
    }
}
```

Useful for Spring-specific initialization and validation. Prefer `@PostConstruct` in ordinary application code to avoid implementing a Spring-specific interface.

## 7. DisposableBean

Package: `org.springframework.beans.factory.DisposableBean`

Spring calls `destroy()` during managed destruction, after `@PreDestroy`.

```java
@Component
public class EmployeeCleanup implements DisposableBean {
    @Override
    public void destroy() {
        System.out.println("DisposableBean executed");
    }
}
```

Prefer `@PreDestroy` for ordinary application cleanup. Neither mechanism is automatically called for prototype beans.

## 8. BeanNameAware

Package: `org.springframework.beans.factory.BeanNameAware`

Provides the registered bean name before initialization callbacks.

```java
@Component("employeeManagementService")
public class EmployeeService implements BeanNameAware {
    private String beanName;

    @Override
    public void setBeanName(String name) {
        this.beanName = name;
        System.out.println("Bean name: " + name);
    }
}
```

Output: `Bean name: employeeManagementService`

Useful for framework components, diagnostics and bean-specific logging. Avoid unnecessary Spring coupling in business logic.

Other Aware interfaces include `BeanFactoryAware`, `ApplicationContextAware`, `EnvironmentAware` and `ResourceLoaderAware`.

## 9. BeanPostProcessor

Package: `org.springframework.beans.factory.config.BeanPostProcessor`

Intercepts eligible bean instances before and after initialization. Unlike InitializingBean, which initializes its own bean, a registered processor can customize multiple beans in its container.

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        System.out.println("Before: " + beanName);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("After: " + beanName);
        return bean;
    }
}
```

A processor may return the original bean or a wrapper/proxy. Returning null stops subsequent processors for that phase; it does not simply delete the bean. Specialized post-processors support dependency injection, lifecycle annotations and proxy-based features such as transactions, caching and asynchronous execution.

`BeanFactoryPostProcessor` differs: it operates on bean factory metadata before ordinary bean instantiation, rather than processing bean instances.

## 10. Custom init and destroy methods

Useful for third-party classes that cannot be modified with annotations.

```java
@Configuration
public class AppConfig {
    @Bean(initMethod = "start", destroyMethod = "stop")
    public ExternalClient externalClient() {
        return new ExternalClient();
    }
}
```

Assume ExternalClient exposes start() and stop() methods.

When distinct callbacks are configured together, initialization order is `@PostConstruct` → `afterPropertiesSet()` → custom init method. Destruction order is `@PreDestroy` → `destroy()` → custom destroy method.

## 11. Complete practical example (Spring Boot 3+)

Create a Spring Boot project with Spring Web, using package `com.durgasoft`. Place the following classes under that package or its subpackages.

### EmployeeService.java

```java
package com.durgasoft.service;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.beans.factory.BeanNameAware;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.DisposableBean;
import org.springframework.stereotype.Service;

@Service
public class EmployeeService implements BeanNameAware,
        InitializingBean, DisposableBean {

    public EmployeeService() {
        System.out.println("1. Constructor");
    }

    @Override
    public void setBeanName(String name) {
        System.out.println("2. BeanNameAware: " + name);
    }

    @PostConstruct
    public void init() {
        System.out.println("4. PostConstruct");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("5. InitializingBean");
    }

    public String process() {
        System.out.println("7. Business logic");
        return "Employee processed";
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("8. PreDestroy");
    }

    @Override
    public void destroy() {
        System.out.println("9. DisposableBean");
    }
}
```

### CustomBeanPostProcessor.java

```java
package com.durgasoft.config;

import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.core.PriorityOrdered;
import org.springframework.stereotype.Component;

@Component
public class CustomBeanPostProcessor
        implements BeanPostProcessor, PriorityOrdered {

    @Override
    public int getOrder() {
        return HIGHEST_PRECEDENCE;
    }

    @Override
    public Object postProcessBeforeInitialization(Object bean, String name) {
        if ("employeeService".equals(name)) {
            System.out.println("3. Before initialization");
        }
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        if ("employeeService".equals(name)) {
            System.out.println("6. After initialization");
        }
        return bean;
    }
}
```

### EmployeeController.java

```java
package com.durgasoft.controller;

import com.durgasoft.service.EmployeeService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class EmployeeController {
    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @GetMapping("/employees/process")
    public String process() {
        return service.process();
    }
}
```

Start the application, call `GET http://localhost:8080/employees/process`, and then stop it gracefully.

Expected service-specific output in a typical configuration:

```text
1. Constructor
2. BeanNameAware: employeeService
3. Before initialization
4. PostConstruct
5. InitializingBean
6. After initialization
7. Business logic
8. PreDestroy
9. DisposableBean
```

The custom processor uses PriorityOrdered to run early. Other framework logs and processors may also appear. These examples are illustrative and have not been executed in a Spring Boot runtime here.

## 12. Real-world example: custom executor lifecycle

```java
@Service
public class JobService {
    private ExecutorService executor;

    @PostConstruct
    public void init() {
        executor = Executors.newFixedThreadPool(5);
    }

    public void submit(Runnable job) {
        executor.submit(job);
    }

    @PreDestroy
    public void cleanup() {
        executor.shutdown();
        try {
            if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}
```

Import `java.util.concurrent.ExecutorService`, `Executors` and `TimeUnit`, along with the relevant Spring and Jakarta annotations. In production, prefer a Spring-managed executor where practical.

## 13. Lifecycle and bean scopes

| Scope | Initialization | Automatic destruction |
|---|---|---|
| Singleton | Once per instance, usually at startup | Context closes |
| Prototype | Each time a new bean is requested | Not managed automatically |
| Request | Once per created request bean | Request ends |
| Session | Once per created session bean | Session invalidation or expiration |
| Application | Once per created application bean | Servlet context ends |

Session inactivity timeout example:

```properties
server.servlet.session.timeout=30m
```

A session bean is not necessarily created until first used. Timeout is based on inactivity, not total session age.

## 14. Bean destruction vs heap memory

Lifecycle destruction is not Java object destruction. `@PreDestroy` and `DisposableBean` release resources; the JVM garbage collector reclaims unreachable objects later. Clearing a collection removes references but does not guarantee immediate heap reclamation. Avoid routine `System.gc()` calls. A singleton holding prototype references can prevent those objects from being collected.

## 15. Comparison and recommendations

| Mechanism | Purpose | Recommendation |
|---|---|---|
| Constructor | Mandatory dependencies and simple setup | Prefer constructor injection |
| @PostConstruct | Dependency-based initialization | Preferred application callback |
| InitializingBean | Spring-specific initialization | Useful for framework integration |
| BeanNameAware | Obtain bean name | Use when genuinely needed |
| BeanPostProcessor | Intercept multiple beans | Framework and cross-cutting customization |
| @PreDestroy | Release owned resources | Preferred application callback |
| DisposableBean | Spring-specific cleanup | Useful for framework integration |
| Custom init/destroy | Configure external classes | Useful for third-party beans |

## 16. Interview questions

1. **Which executes first: constructor or PostConstruct?** Constructor.
2. **Why is a field-injected dependency null inside a constructor?** Field injection occurs after instantiation.
3. **Which executes first: PostConstruct or afterPropertiesSet?** PostConstruct.
4. **Which executes first: PreDestroy or destroy?** PreDestroy, when distinct callbacks are configured.
5. **Does PreDestroy execute for prototype beans?** Not automatically.
6. **Can BeanPostProcessor create proxies?** Yes, it can return a wrapped bean.
7. **Does InitializingBean process other beans?** No, its callback initializes its own instance.
8. **Does PreDestroy clear heap memory?** No, garbage collection is separate.
9. **Does PostConstruct run on objects created with new?** Not automatically.
10. **What if initialization throws an exception?** Bean creation fails; eager singleton failure generally prevents successful startup.
11. **What is the annotation package?** Spring Boot 3+ uses jakarta.annotation; Boot 2 generally uses javax.annotation.
12. **Is PostConstruct guaranteed to execute before every before-initialization processor?** No. It is itself invoked during that processor phase, and processor ordering matters.

## 17. Official references

- [Spring bean lifecycle callbacks](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html)
- [Spring container extension points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html)
- [Spring bean scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)

**Remember:** Constructor creates the object, dependency injection supplies dependencies, initialization prepares the bean, post-processors customize it, destruction callbacks release resources, and the JVM manages garbage collection.

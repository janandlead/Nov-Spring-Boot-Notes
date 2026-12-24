# Spring Boot Microservices — Complete Detailed Student Notes

Consolidated from the five supplied training documents. The chapters retain their original explanations, examples, practice questions, comparison tables and diagrams. Closely related concepts recur in different chapters for revision.

## Contents

1. [Chapter 1: Monolithic Application](#chapter-1-monolithic-application)
2. [Chapter 2: Microservices Architecture](#chapter-2-microservices-architecture)
3. [Chapter 3: Microservices Fundamentals and Design Principles](#chapter-3-microservices-fundamentals-and-design-principles)
4. [Chapter 4: Spring Boot Inter-Service Communication with OpenFeign](#chapter-4-spring-boot-inter-service-communication-with-openfeign)
5. [Chapter 5: Resilience4j with OpenFeign: Circuit Breaker, Retry and Fallback](#chapter-5-resilience4j-with-openfeign-circuit-breaker-retry-and-fallback)

---

## Chapter 1: Monolithic Application

A monolithic application is an application in which the major business functionalities are developed as parts of one application and are normally built, packaged, deployed, and operated together.

![Original architecture diagram](assets/Monolithic_Application_Detailed_Notes/media/image1.png)

### Learning Objectives

- Understand what a monolithic application is and how it is structured.

- Relate the concept to a real-world analogy.

- Understand a typical Spring Boot monolith project structure.

- Trace a request through controller, service, repository, and database layers.

- Identify the characteristics, advantages, and limitations of a monolith.

- Understand why a small change can require rebuilding and redeploying the application.

- Compare monolithic architecture with microservices.

- Understand when a monolith or modular monolith can be a good architectural choice.

### 1. What Is a Monolithic Application?

The word monolith means a single large unit. In software architecture, a monolithic application contains multiple business features inside one deployable application. For example, an e-commerce system may contain user management, product management, order management, payment, and notifications, while all of these features are packaged and released together.

#### Simple Definition for Students

**Monolith = multiple functionalities inside one application, packaged and deployed together.**

### 2. Real-World Analogy: Shopping Mall

Imagine one shopping mall containing clothing stores, a food court, electronics, gaming, billing, and customer service. Each department performs a different job, but all departments operate inside one building. A monolithic application is similar: it can have clearly separated modules, but those modules are part of one application and are normally released together.

Teaching question: If the electronics department changes its internal arrangement, is it still part of the same mall? Yes. In the same way, changing one module does not automatically make it a separate service.

### 3. E-Commerce Monolithic Architecture

A simple e-commerce monolith may contain:

- User Management – registration, login, profile, addresses.

- Product Management – products, categories, prices, inventory information.

- Order Management – cart checkout, order creation, order status.

- Payment Management – payment processing and payment status.

- Notification Management – email, SMS, or application notifications.

These are business modules, but they execute within the same application process. A single shared database is common in traditional monoliths, although using one database is not the technical definition of a monolith.

### 4. Spring Boot Project Structure Example

```text
ecommerce-application/
  controller/
    UserController.java
    ProductController.java
    OrderController.java
  service/
    UserService.java
    ProductService.java
    OrderService.java
    PaymentService.java
  repository/
    UserRepository.java
    ProductRepository.java
    OrderRepository.java
  entity/
  dto/
  exception/
  config/
  EcommerceApplication.java
```

The packages separate responsibilities in the source code, but Maven still builds the project as one application artifact. With Spring Boot, running \`mvn clean package\` commonly creates a single executable JAR such as \`ecommerce-application.jar\`.

### 5. Request Flow: Place an Order

| Step | Component       | Responsibility                                                           |
|------|-----------------|--------------------------------------------------------------------------|
| 1    | Client          | The browser/mobile client sends a request such as POST /api/orders.      |
| 2    | OrderController | Receives the HTTP request, validates input, and delegates business work. |
| 3    | OrderService    | Coordinates order creation and applies business rules.                   |
| 4    | ProductService  | Checks product information or availability.                              |
| 5    | PaymentService  | Processes or coordinates payment-related logic.                          |
| 6    | OrderRepository | Uses Spring Data JPA to persist or retrieve order data.                  |
| 7    | Database        | Stores the application data.                                             |

Important point: calls between these components are normally in-process Java method calls, not network calls between independently deployed services.

### 6. Key Characteristics

- **Single application/deployment unit –** The application's features are packaged and deployed together.

- **Shared runtime/process –** Modules normally run inside the same application process.

- **Internal method calls –** Modules can directly call other Java classes/services without HTTP.

- **One release lifecycle –** A feature change usually goes through the build and deployment lifecycle of the whole application.

- **Shared database is common –** Many monoliths use one database/schema, but this is a design choice rather than the definition.

- **Application-level scaling –** When additional capacity is needed, teams commonly scale copies of the entire application.

- **Simpler initial operations –** There are fewer distributed-system concerns when starting with one deployable application.

### 7. Change Scenario: PaymentService

Suppose a developer changes only PaymentService. In a traditional monolithic delivery model, the usual flow is:

1.  Modify PaymentService.

2.  Build the application.

3.  Run unit, integration, and regression tests.

4.  Generate a new application JAR/WAR/container image.

5.  Deploy the new version of the complete application.

This illustrates deployment coupling: even when the code change is small, the deployable unit contains the complete application.

### 8. Advantages of a Monolithic Application

- Simple to start – one project is often easier for beginners and small teams.

- Easy local development – developers can start and debug the application as one process.

- Straightforward debugging – tracing a request can be simpler because most calls stay in-process.

- Simpler deployment – one application artifact can be easier to release than many services.

- Fewer distributed-system problems – fewer network failures, service discovery issues, and distributed tracing concerns.

- Transactions can be simpler – a single database transaction can often cover multiple modules.

- Good performance for internal calls – direct method calls avoid network serialization and latency.

### 9. Challenges as the Application Grows

- The codebase can become large and difficult to understand if modular boundaries are weak.

- Build and deployment times can increase.

- Multiple teams can create coordination problems when working in the same application.

- Independent deployment of one business capability is difficult.

- Independent scaling is harder because the whole application is typically replicated.

- A serious application/process failure can affect multiple features.

- Large technology upgrades may affect many modules at the same time.

- Poorly structured monoliths can develop tight coupling between modules.

### 10. Monolith vs Microservices

| Area                   | Monolith                                     | Microservices                                                    |
|------------------------|----------------------------------------------|------------------------------------------------------------------|
| Deployment             | Features deployed together                   | Services can be deployed independently                           |
| Communication          | Mostly in-process method calls               | Usually network/API or messaging calls                           |
| Scaling                | Often scale the whole application            | Individual services can be scaled                                |
| Database               | Shared database is common                    | Database-per-service is common                                   |
| Operational complexity | Lower initially                              | Higher due to distributed systems                                |
| Failure boundaries     | Process failure can affect many modules      | Failures can be isolated, but cascading failures must be handled |
| Technology choices     | Usually more standardized across application | Services may choose technologies independently where justified   |

### 11. Important Clarification: Monolith Does Not Mean Bad Architecture

A monolithic architecture can be clean, maintainable, and highly effective. The real problem is usually uncontrolled coupling, unclear module boundaries, or poor engineering practices—not the fact that the system is deployed as one unit.

#### Modular Monolith

A modular monolith keeps one deployable application but organizes the code into strong business modules with clear boundaries and controlled dependencies. This approach can provide much of the development simplicity of a monolith while preventing the codebase from becoming a 'big ball of mud.'

### 12. When Should We Choose a Monolith?

- The application is small or medium in scope.

- The team is small and wants fast development.

- The domain is still evolving and service boundaries are not yet clear.

- Independent scaling of individual features is not required.

- Operational simplicity is more valuable than independent service deployment.

- The organization does not yet need or want the infrastructure complexity of microservices.

### 13. When Might Microservices Become Useful?

Microservices may become useful when business capabilities have clear boundaries and there is a real need for independent deployment, independent scaling, separate team ownership, fault isolation, or different release cadences. They should not be introduced only because the application is becoming popular.

### 14. Classroom Explanation Script

“Students, imagine we are building an e-commerce application. We have User, Product, Order, Payment, and Notification modules. If all of these modules are part of one Spring Boot application, Maven builds one deployable JAR, and we deploy that application as a whole, we call it a monolithic application. The modules can still be well organized. The important point is that they share one deployment lifecycle. If we later separate these business capabilities into independently deployable services, we move toward a microservices architecture.”

### 15. Interview Questions for Students

6.  What is a monolithic application?

7.  Does monolithic architecture mean all code must be in one package?

8.  Is a single database mandatory for a monolith?

9.  What happens when only one module changes in a traditional monolith?

10. How do modules normally communicate inside a monolithic Spring Boot application?

11. What are the advantages of a monolith?

12. What problems can appear as a monolith grows?

13. What is a modular monolith?

14. What is the main difference between a monolith and microservices?

15. When would you choose a monolith instead of microservices?

### 16. Quick Revision

- Monolith: one deployable application containing multiple functionalities.

- Modules can be separated logically while still belonging to the same deployment.

- Internal communication is usually through direct method calls.

- One shared database is common but not mandatory.

- A change to one module can require rebuilding and redeploying the whole application.

- Monoliths are simpler to start and operate, but independent scaling/deployment is harder.

- A modular monolith is often a strong choice before introducing microservices.

- Microservices trade deployment independence for additional distributed-system complexity.

### 17. Visual Summary

![Original architecture diagram](assets/Monolithic_Application_Detailed_Notes/media/image1.png)

*Figure: Monolithic Application – Explained Simply*

---

## Chapter 2: Microservices Architecture

Microservices architecture divides a business application into smaller services. Each service focuses on a specific business capability and can usually be built, deployed, operated, and scaled independently.

![Original architecture diagram](assets/Microservices_Architecture_Detailed_Notes/media/image1.png)

### 1. What Are Microservices?

- Microservices architecture is an approach in which an application is divided into small, independently deployable services.

- Each service is designed around a business capability such as users, products, orders, payments, or notifications.

- Services collaborate through well-defined APIs or asynchronous events instead of depending on direct in-process calls across the whole system.

### 2. Real-World Analogy – Separate Shops

- Think of a shopping street containing independent clothing, electronics, restaurant, bank, and delivery businesses.

- Each shop has its own responsibility, staff, operating process, and ability to change independently, while the shops cooperate to serve the customer.

- Microservices follow the same idea: separate business capabilities, independent operation, and controlled communication.

### 3. E-Commerce Microservices Example

- User Service – registration, profiles, authentication-related user functions.

- Product Service – product catalog, categories, prices, and product information.

- Order Service – order creation, order status, and order business rules.

- Payment Service – payment processing and payment status.

- Notification Service – email, SMS, push, or other notifications.

### 4. Each Service Is a Separate Spring Boot Application

- A microservice is not simply another Java service class. It can be a complete Spring Boot application with its own pom.xml, configuration, controller, service, repository, tests, and deployment artifact.

- Example development ports: User 8081, Product 8082, Order 8083, Payment 8084, Notification 8085.

- Ports are only a local-development illustration; production deployments commonly use dynamic networking, containers, orchestration, and service discovery.

### 5. Database per Service and Data Ownership

- A common microservices principle is that each service owns its data.

- User Service may own User DB, Product Service Product DB, Order Service Order DB, and Payment Service Payment DB.

- Other services should normally request data through the owning service's API or events rather than directly querying another service's database.

- Database-per-service does not require different database technologies; the important idea is ownership and isolation of data boundaries.

### 6. Inter-Service Communication

- Because services run independently, communication crosses process or network boundaries.

- Synchronous options include REST APIs, OpenFeign, and WebClient.

- Asynchronous options include messaging and event streaming technologies such as Kafka or RabbitMQ.

- Network communication introduces latency and failure possibilities, so timeouts, retries, resilience, and observability become important.

### 7. Place Order – Request Flow

- 1\. Customer sends an order request.

- 2\. API Gateway routes the request to Order Service.

- 3\. Order Service coordinates order creation.

- 4\. Product Service is contacted to check product/stock information.

- 5\. Payment Service processes payment.

- 6\. Order Service stores order information.

- 7\. Notification Service sends confirmation.

- The exact production design may use synchronous APIs, asynchronous events, or a combination.

### 8. API Gateway

- An API Gateway provides a common entry point for clients instead of requiring clients to know every service location.

- Example routes may include /api/users, /api/products, and /api/orders.

- A gateway can perform routing and may also handle cross-cutting concerns such as authentication, rate limiting, request logging, and policy enforcement.

### 9. Service Discovery

- In dynamic environments, service instances can start, stop, scale, or move.

- Service discovery allows services to locate available instances dynamically.

- Eureka is one Spring ecosystem example; Kubernetes commonly provides service discovery through Services and DNS.

### 10. Independent Deployment

- In a monolith, changing Payment functionality commonly means rebuilding and redeploying the complete application.

- In microservices, changing Payment Service can allow the team to build, test, and deploy only Payment Service, provided its contracts remain compatible.

- This independent release lifecycle is one of the main motivations for microservices.

### 11. Independent Scaling

- If Product Service receives significantly more traffic than other services, additional Product Service instances can be created without scaling every service equally.

- This can improve resource efficiency, but it requires appropriate infrastructure, load balancing, monitoring, and deployment automation.

### 12. Resilience and Failure Handling

- Remote services can be slow or unavailable. Applications therefore need explicit failure-handling strategies.

- Common techniques include timeouts, limited retries, circuit breakers, fallbacks, bulkheads, and graceful degradation.

- With Resilience4j, for example, an Order Service can protect itself when Product Service repeatedly fails instead of continuously making unsuccessful calls.

### 13. Key Principles

- Single responsibility/business capability – a service should have a clear reason to change.

- Independent deployment – services should be releasable without coordinated deployment of the entire system.

- Loose coupling – communication should happen through explicit contracts.

- High cohesion – closely related business behavior belongs together.

- Data ownership – a service controls its own data boundary.

- Automation – CI/CD, testing, deployment, monitoring, and infrastructure automation are especially important.

- Observability – logs, metrics, traces, and correlation IDs help understand requests across services.

- Resilience – distributed systems must expect partial failures.

### 14. Advantages

- Independent deployment and release cadence.

- Independent scaling of high-demand services.

- Smaller, focused codebases when boundaries are designed well.

- Team ownership and autonomy.

- Potential fault isolation between services.

- Technology flexibility where there is a justified need.

- Ability to evolve individual business capabilities independently.

### 15. Challenges

- More operational and infrastructure complexity.

- Network latency and network failures.

- Distributed transactions and data consistency are harder.

- Debugging a request across several services requires centralized logging and distributed tracing.

- API compatibility and versioning require discipline.

- Testing becomes more complex because service interactions must be verified.

- Security must be handled across multiple networked components.

- Poor boundaries can create a distributed monolith: multiple services that still require coordinated changes and deployments.

### 16. Monolith vs Microservices – Key Comparison

| Area             | Monolith                            | Microservices                          |
|------------------|-------------------------------------|----------------------------------------|
| Deployment       | Application deployed together       | Services can be deployed independently |
| Communication    | Mostly in-process method calls      | Network APIs and/or events             |
| Data             | Shared database is common           | Service-owned data is common           |
| Scaling          | Usually scale the whole application | Scale individual services              |
| Operations       | Simpler initially                   | More distributed-system complexity     |
| Debugging        | Usually easier initially            | Requires cross-service observability   |
| Failure handling | Fewer network boundaries            | Partial failures must be designed for  |
| Team ownership   | Shared application ownership common | Service/team ownership common          |

### 17. When Should We Choose Microservices?

- Business capabilities and service boundaries are reasonably clear.

- Different parts of the system need independent scaling or release schedules.

- Multiple teams need strong ownership boundaries.

- The organization has sufficient DevOps, automation, monitoring, and operational maturity.

- The additional distributed-system complexity is justified by concrete business or technical needs.

### 18. When a Monolith May Be Better

- For a small team, early-stage product, simple domain, or application without independent scaling/deployment requirements, a monolith or modular monolith can be simpler and more effective.

- Microservices should solve real architectural or organizational problems rather than being adopted only because they are popular.

### 19. Classroom Explanation Script

Students, imagine our e-commerce system has User, Product, Order, Payment, and Notification capabilities. In a monolith, these capabilities are packaged and deployed together. If we separate them into independent Spring Boot applications, give them clear business responsibilities and data ownership, and let them communicate through APIs or events, we are moving toward microservices architecture. The major benefit is independent evolution, deployment, and scaling; the trade-off is distributed-system complexity.

### 20. Quick Revision

- Microservices = one business system composed of multiple independently deployable services.

- Each service should focus on a business capability.

- Services communicate through APIs or events.

- Database/data ownership is commonly separated by service.

- API Gateway can provide a common client entry point.

- Service discovery helps locate dynamic service instances.

- Independent deployment and scaling are major benefits.

- Timeouts, retries, circuit breakers, logging, metrics, and tracing become important.

- Microservices add complexity and are not automatically better than a monolith.

### 21. Interview / Classroom Questions

1.  What are microservices?

2.  What is the difference between a Java service class and a microservice?

3.  Why is database-per-service commonly used?

4.  How do microservices communicate?

5.  What is the role of an API Gateway?

6.  What is service discovery?

7.  What is independent deployment?

8.  How does independent scaling work?

9.  Why do microservices need circuit breakers and timeouts?

10. What is a distributed transaction?

11. What is a distributed monolith?

12. When would you prefer a modular monolith over microservices?

### 22. Visual Summary

![Original architecture diagram](assets/Microservices_Architecture_Detailed_Notes/media/image1.png)

*Figure: Microservices Architecture – Explained Simply*

---

## Chapter 3: Microservices Fundamentals and Design Principles

**MICROSERVICES FUNDAMENTALS**

Monolith, Service Decomposition, Database-per-Service & Communication

*Detailed student notes with architecture diagrams, examples, design guidance and interview questions*

| **Client / Web / Mobile**   |
|-----------------------------|
| ↓                           |
| **API Layer**               |
| ↓                           |
| **Business Capabilities**   |
| ↓                           |
| **Data + External Systems** |

*The core idea: application architecture organizes how client requests reach business capabilities and data.*

### Learning Objectives

- Understand what a monolithic application is and how it is deployed.

- Understand microservices architecture and the idea of independently deployable services.

- Compare monolith and microservices across deployment, scaling, data, failures and team ownership.

- Explain the major benefits and practical challenges of microservices.

- Learn service decomposition strategies and identify good service boundaries.

- Understand the database-per-service pattern and why direct cross-service database access is discouraged.

- Understand synchronous and asynchronous inter-service communication and when to use each.

### What is a Monolithic Application?

![Original architecture diagram](assets/Microservices_Fundamentals_Detailed_Notes/media/image1.png)

A monolithic application is an application in which major functional modules are packaged and deployed as one application unit. The UI/API layer, business logic and data-access code normally live in the same codebase or deployment artifact and are released together.

#### Typical Monolithic Architecture

| **Clients**                                         |
|-----------------------------------------------------|
| ↓ HTTP                                              |
| **Single Application / Single Deployment Unit**     |
| Controller Layer → Service Layer → Repository Layer |
| ↓                                                   |
| **Shared Database**                                 |

*Figure 1 - Typical monolithic application flow*

#### Example: E-Commerce Monolith

A single Spring Boot application might contain all of these modules:

- User Management

- Product Catalog

- Cart

- Order Management

- Payment

- Inventory

- Notifications

Even though the source code can be organized into packages, all modules are commonly built into one JAR/WAR and deployed together. A small change in one module can therefore require rebuilding, testing and redeploying the entire application.

#### Characteristics

- Single deployable artifact such as one JAR, WAR or container image.

- Modules usually execute in the same process.

- Often uses one shared database/schema.

- Internal method calls are fast because modules run in the same process.

- Scaling normally means creating more instances of the whole application.

- A single release pipeline can initially make development and operations simple.

#### Advantages of a Monolith

- Simple to start, especially for small teams and early-stage applications.

- Easy local development and debugging because the whole flow is in one process.

- Simple transactions when all data is in one database.

- Fewer network calls between modules.

- Deployment, monitoring and testing infrastructure can be simpler.

#### Limitations as the System Grows

- Large codebase becomes harder to understand and modify.

- Longer build, test and deployment cycles.

- Whole application may need scaling even when only one feature is heavily used.

- Technology upgrades become risky because many modules are coupled.

- A severe resource or application failure can affect the entire deployment.

- Large teams can experience merge conflicts and ownership problems.

### What are Microservices?

![Original architecture diagram](assets/Microservices_Fundamentals_Detailed_Notes/media/image2.png)

Microservices architecture structures an application as a collection of small, independently deployable services. Each service focuses on a specific business capability, owns its implementation, and normally owns its data. Services communicate through well-defined APIs or messages/events.

| **Web / Mobile Client**                                                 |
|-------------------------------------------------------------------------|
| ↓                                                                       |
| **API Gateway / Edge**                                                  |
| ↓                                                                       |
| **User Service \| Product Service \| Order Service \| Payment Service** |
| ↓ ↓ ↓ ↓                                                                 |
| **User DB \| Product DB \| Order DB \| Payment DB**                     |
| **Services communicate using APIs and/or events**                       |

*Figure 2 - Simplified microservices architecture*

#### Key Principles

- Single business responsibility: a service should represent a meaningful business capability.

- Independent deployment: one service can be released without redeploying every other service.

- Independent scaling: scale only services experiencing high load.

- Loose coupling: services depend on contracts, not internal implementation details.

- High cohesion: related business rules should stay together.

- Data ownership: a service controls its own data and exposes it through contracts.

- Automation: CI/CD, observability and infrastructure automation are important for operating many services.

#### Example Service Responsibilities

| **Service**          | **Responsibility**                      | **Owns**                           |
|----------------------|-----------------------------------------|------------------------------------|
| Customer Service     | Customer profile and customer lifecycle | Customer data                      |
| Product Service      | Product catalog and product details     | Product data                       |
| Order Service        | Order creation and order status         | Order data                         |
| Inventory Service    | Stock availability and reservation      | Inventory data                     |
| Payment Service      | Payment processing and payment status   | Payment data                       |
| Notification Service | Email/SMS/push delivery                 | Notification history/configuration |

### Monolith vs Microservices

![Original architecture diagram](assets/Microservices_Fundamentals_Detailed_Notes/media/image3.png)

| **Area**       | **Monolith**                         | **Microservices**                                               |
|----------------|--------------------------------------|-----------------------------------------------------------------|
| Deployment     | Entire application deployed together | Services can be deployed independently                          |
| Codebase       | Usually one large application        | Multiple smaller service codebases/modules                      |
| Scaling        | Scale the complete application       | Scale selected services                                         |
| Database       | Often shared database                | Prefer database/data ownership per service                      |
| Communication  | In-process method calls              | Network APIs and/or messaging                                   |
| Failure impact | Failure may affect whole app         | Can isolate failures, but cascading failures must be controlled |
| Transactions   | Local ACID transactions are easier   | Distributed workflows require patterns such as Saga             |
| Technology     | Usually one primary stack            | Services can evolve independently when justified                |
| Team ownership | Many teams may touch same app        | Teams can own business-aligned services                         |
| Operations     | Initially simpler                    | Requires stronger DevOps and observability                      |
| Testing        | End-to-end setup can be simpler      | Contract, integration and distributed testing become important  |

#### Scaling Difference

| MONOLITH: High Order load → Scale \[Entire App\] \[Entire App\] \[Entire App\] |
|--------------------------------------------------------------------------------|
| MICROSERVICES: High Order load → Scale \[Order\] \[Order\] \[Order\]           |
| **Other services can remain at their required capacity**                       |

*Figure 3 - Coarse-grained scaling vs independent service scaling*

### Benefits of Microservices

![Original architecture diagram](assets/Microservices_Fundamentals_Detailed_Notes/media/image4.png)

#### Independent Deployment

A service can be changed and released with less coordination, provided its public contracts remain compatible.

#### Independent Scaling

CPU/memory-intensive or high-traffic services can be scaled separately.

#### Fault Isolation

Failure can be contained to a service when timeouts, circuit breakers, bulkheads and graceful degradation are designed correctly.

#### Team Autonomy

A team can own a service from development through production.

#### Faster Evolution

Smaller bounded codebases can make focused changes easier.

#### Technology Flexibility

Different technology choices are possible where they provide real value, although uncontrolled diversity increases operational cost.

#### Business Alignment

Services can map to business capabilities such as Orders, Payments or Inventory.

#### Replaceability

A well-isolated service can be rewritten or replaced with lower impact than replacing a large monolith module.

### 5. Challenges of Microservices

Microservices move complexity from a single process into a distributed system. They are not automatically better than a monolith. Teams should adopt them when the organizational and scaling benefits justify the additional operational complexity.

| **Challenge**         | **What it means / mitigation direction**                                                                                 |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------|
| Network complexity    | Calls can be slow, unavailable or partially fail. Use timeouts, retries carefully, circuit breakers and idempotency.     |
| Distributed data      | Data is spread across services, making joins and multi-service transactions harder.                                      |
| Data consistency      | Many workflows become eventually consistent instead of immediately consistent.                                           |
| Observability         | Logs from one user request may span many services. Centralized logging, metrics, tracing and correlation IDs are needed. |
| Deployment complexity | Many independently deployed components require mature CI/CD and configuration management.                                |
| Testing complexity    | Integration, contract and end-to-end tests must validate service interactions.                                           |
| Versioning            | API/event contracts must evolve without unexpectedly breaking consumers.                                                 |
| Security              | Authentication, authorization, service identity, secrets and secure communication must be handled across the network.    |
| Operational cost      | Containers, orchestration, gateways, brokers and observability platforms add infrastructure and skills requirements.     |

### 6. Service Decomposition

Service decomposition is the process of deciding how a large business system should be divided into services. Good boundaries minimize unnecessary coupling while keeping closely related business rules and data together.

#### Bad Decomposition vs Good Decomposition

| BAD: Service A ↔ Service B ↔ Service C ↔ Service D (chatty calls, shared tables, unclear ownership) |
|-----------------------------------------------------------------------------------------------------|
| **GOOD: Customer \| Catalog \| Order \| Inventory \| Payment**                                      |
| **Each service has a clear business responsibility and explicit contracts**                         |

*Figure 4 - Service boundaries should follow business cohesion, not arbitrary technical layers*

#### Common Decomposition Strategies

##### A. Decompose by Business Capability

Identify what the business does and create services around stable capabilities. For an e-commerce system: Catalog, Ordering, Payments, Inventory, Shipping and Customer Management.

##### B. Decompose by Subdomain / Domain-Driven Design (DDD)

Model the domain and identify bounded contexts. A bounded context defines a boundary inside which a domain model and its terminology are consistent. A bounded context is often a strong candidate for a service boundary, though it does not have to map one-to-one.

| **E-Commerce Domain**                     |
|-------------------------------------------|
| ↓                                         |
| Sales Context → Order Service             |
| Inventory Context → Inventory Service     |
| Billing Context → Payment/Billing Service |
| Customer Context → Customer Service       |

*Figure 5 - DDD bounded contexts can guide service boundaries*

##### C. Strangler Pattern for Migration

When moving from a monolith, do not necessarily rewrite everything at once. Route selected capabilities to new services while the remaining functionality stays in the monolith. Over time, more capabilities are extracted until the old implementation can be retired.

| **Client**                                              |
|---------------------------------------------------------|
| ↓                                                       |
| **Gateway / Routing Layer**                             |
| **↙ ↘**                                                 |
| **Existing Monolith New Product Service**               |
| **Remaining modules Product capability extracted**      |
| Later: extract Order → Payment → Inventory as justified |

*Figure 6 - Incremental migration using the Strangler approach*

#### How to Identify a Good Service Boundary

- It represents a clear business capability.

- It can change with limited impact on other services.

- It owns the business rules and data required for its responsibility.

- Its API is meaningful to consumers and does not expose internal tables.

- It avoids excessive synchronous calls for a single business operation.

- A team can reasonably understand, test, deploy and operate it.

- It does not create a distributed monolith where every service must be deployed together.

### 7. Database-per-Service Concept

![Original architecture diagram](assets/Microservices_Fundamentals_Detailed_Notes/media/image5.png)

Database-per-service means each microservice owns its persistent data. Other services must not directly read or update that service's private tables. They obtain information through the owning service's API, events or purpose-built read models.

| Customer Service → Customer DB                                             |
|----------------------------------------------------------------------------|
| Order Service → Order DB                                                   |
| Inventory Service → Inventory DB                                           |
| Payment Service → Payment DB                                               |
| **Rule: Order Service must not directly query Payment DB or Inventory DB** |

*Figure 7 - Data ownership in database-per-service*

#### Does Every Service Need a Separate Database Server?

Not necessarily. The architectural requirement is logical ownership and isolation. Depending on scale and constraints, services may use separate database servers, separate database instances, separate schemas, or other isolation mechanisms. The key rule is that one service owns the data contract and other services do not bypass it.

#### Why Avoid a Shared Database?

- Direct table access tightly couples services to another service's schema.

- A schema change can break multiple services.

- Independent deployment becomes harder.

- Business rules can be bypassed by directly updating another service's tables.

- Database-level joins can hide cross-service coupling.

#### Benefits

- Clear data ownership

- Independent schema evolution

- Better service autonomy

- Independent scaling/storage choices

- Reduced accidental coupling

#### Challenges

- Cross-service joins are no longer simple SQL joins.

- Distributed transactions should usually be replaced with coordinated business workflows.

- Duplicate/read-model data may be required.

- Eventual consistency must be understood by both developers and business stakeholders.

#### Distributed Transaction Example

| **1. Order Service creates order: PENDING**                        |
|--------------------------------------------------------------------|
| **2. Inventory Service reserves stock**                            |
| **3. Payment Service charges customer**                            |
| **4. Order Service marks order: CONFIRMED**                        |
| If payment fails → release inventory → mark order FAILED/CANCELLED |

*Figure 8 - A multi-service business transaction is a workflow, not one database transaction*

The Saga pattern is commonly used to model this type of workflow. Each service performs a local transaction. If a later step fails, compensating actions are executed where appropriate.

### 8. Inter-Service Communication

Microservices need to exchange information. Communication is broadly synchronous (the caller waits for a response) or asynchronous (the producer sends a message/event and continues without waiting for the consumer's immediate business response).

#### A. Synchronous Communication

Common technologies include HTTP/REST and gRPC.

| **Order Service**                         |
|-------------------------------------------|
| ↓ GET /inventory/{productId}              |
| **Inventory Service**                     |
| ↓ immediate response                      |
| **200 Available / 404 / timeout / error** |

*Figure 9 - Synchronous request-response communication*

##### When Synchronous Communication Fits

- The caller needs an immediate answer before it can continue.

- The interaction is naturally request-response.

- The dependency chain is short and latency is acceptable.

##### Risks

- Runtime coupling: caller depends on the callee being reachable.

- Latency increases across multiple sequential calls.

- Failures can cascade across services.

- Retry storms can worsen an outage if retries are not bounded and backoff is not used.

Typical protections: timeouts, circuit breakers, bulkheads, bounded retries, caching where appropriate and graceful fallbacks.

#### B. Asynchronous Communication

Common technologies include Kafka, RabbitMQ and cloud messaging services.

| **Order Service**                  |
|------------------------------------|
| ↓ publishes OrderCreated event     |
| **Message Broker / Event Stream**  |
| ↙ ↓ ↘                              |
| **Inventory Payment Notification** |
| **Consumer Consumer Consumer**     |

*Figure 10 - Event-driven asynchronous communication*

##### When Asynchronous Communication Fits

- The producer does not require an immediate business response.

- Multiple consumers need to react to the same event.

- Loose temporal coupling and buffering are valuable.

- The business accepts eventual consistency.

##### Important Messaging Concerns

- Idempotency: processing the same message more than once should not corrupt state.

- Ordering: determine whether event order matters and at what key/aggregate level.

- Retries and dead-letter handling: define what happens when processing repeatedly fails.

- Schema evolution: events are contracts and should evolve compatibly.

- Observability: trace message IDs, correlation IDs and processing outcomes.

#### Synchronous vs Asynchronous

| **Aspect**       | **Synchronous**                     | **Asynchronous**                      |
|------------------|-------------------------------------|---------------------------------------|
| Response         | Immediate                           | Usually later / event-driven          |
| Coupling         | Higher runtime dependency           | Lower temporal coupling               |
| Failure handling | Timeouts, circuit breakers, retries | Retries, DLQ, replay/idempotency      |
| Latency          | Caller waits                        | Producer can continue                 |
| Typical use      | Queries, immediate validations      | Events, workflows, fan-out processing |
| Examples         | REST, gRPC                          | Kafka, RabbitMQ                       |

### 9. End-to-End Example: Place Order

| Client → API Gateway → Order Service                            |
|-----------------------------------------------------------------|
| Order Service → Inventory Service (check/reserve stock)         |
| Order Service → creates PENDING order in Order DB               |
| Order Service → publishes OrderCreated                          |
| Payment Service consumes event → processes payment              |
| Notification Service consumes event/status → sends confirmation |
| **Order status becomes CONFIRMED when workflow succeeds**       |

*Figure 11 - Example order workflow combining service ownership and communication*

This example demonstrates the major microservices ideas together: business-aligned services, database ownership, explicit communication, independent responsibilities and distributed workflow management.

### 10. Practical Design Guidelines

1.  Start with business boundaries, not with a target number of services.

2.  Prefer a modular monolith when the domain/team is still small and microservices complexity is not justified.

3.  Do not create one microservice for every database table or entity.

4.  Do not share private service databases.

5.  Keep synchronous dependency chains short.

6.  Use events for facts that other services may react to, such as OrderCreated or PaymentCompleted.

7.  Define API/event contracts and compatibility rules.

8.  Add correlation IDs and distributed tracing early.

9.  Design every remote call assuming latency and failure are possible.

10. Automate builds, tests, deployments, configuration and monitoring.

11. Use idempotency for operations that can be retried.

12. Avoid a distributed monolith: independent services should not require coordinated deployment for routine changes.

### 11. Common Anti-Patterns

- Nano-services: services are so small that most business operations require many network calls.

- Shared database microservices: services look separate but are tightly coupled through tables.

- Chatty architecture: a single request triggers many sequential remote calls.

- Shared domain model library everywhere: internal changes propagate across many services.

- No ownership: multiple teams frequently modify the same service without clear responsibility.

- Microservices without observability: production issues become extremely difficult to diagnose.

- Using microservices only because they are popular, without a scaling, domain or organizational reason.

### 12. Quick Decision Guide: Monolith or Microservices?

| **Situation**                                        | **Usually Prefer**      | **Reason**                                              |
|------------------------------------------------------|-------------------------|---------------------------------------------------------|
| Small product / small team / rapidly changing domain | Modular monolith        | Lower operational overhead and faster initial iteration |
| Large domain with clear independent capabilities     | Microservices may fit   | Boundaries and ownership can be separated               |
| Different modules have very different scaling needs  | Microservices may fit   | Independent scaling can reduce waste                    |
| Organization has multiple autonomous teams           | Microservices may fit   | Team-service ownership aligns well                      |
| Weak DevOps/monitoring maturity                      | Monolith first          | Distributed operations can overwhelm the team           |
| Need simple strong transactions across many modules  | Monolith may be simpler | Single-database ACID transactions are straightforward   |

### 13. Interview Questions and Answers

**Q: What is a monolithic application?**

> A: An application whose major modules are packaged and deployed together as one unit, commonly sharing the same runtime and database.

**Q: What is a microservice?**

> A: An independently deployable service focused on a business capability, communicating through explicit contracts and normally owning its data.

**Q: Is microservices architecture always better than a monolith?**

> A: No. It adds distributed-system and operational complexity. A modular monolith is often better for smaller systems or teams.

**Q: Why database-per-service?**

> A: To preserve data ownership, independent schema evolution and loose coupling. Other services use APIs/events instead of private tables.

**Q: Can two microservices share one database?**

> A: They can physically use the same database infrastructure, but they should maintain clear logical ownership. Directly sharing the same tables creates coupling and is generally discouraged.

**Q: What is service decomposition?**

> A: The process of splitting a system into business-aligned services with high cohesion and low coupling.

**Q: What is a bounded context?**

> A: A DDD boundary within which a particular domain model and terminology are consistent; it can help identify service boundaries.

**Q: REST vs messaging between microservices?**

> A: REST/gRPC is useful for immediate request-response needs. Messaging is useful for event-driven workflows, fan-out and looser temporal coupling.

**Q: What is eventual consistency?**

> A: Different services may not reflect the same business change at exactly the same instant; they converge as messages/workflow steps are processed.

**Q: What is a distributed monolith?**

> A: A system deployed as multiple services but still tightly coupled, for example through shared databases, chatty calls or coordinated releases.

**Q: How do you trace one request across multiple services?**

> A: Propagate a correlation/trace context and use centralized logs plus distributed tracing.

**Q: What happens if a downstream service is unavailable?**

> A: Use explicit timeouts and appropriate resilience patterns such as circuit breakers, bounded retries, fallbacks or asynchronous processing.

---

## Chapter 4: Spring Boot Inter-Service Communication with OpenFeign

**Spring Boot Microservices  
Intercommunication Using OpenFeign**

*Student Guide • Order Service + Inventory Service • PostgreSQL*

![Original architecture diagram](assets/Spring_Boot_Microservices_OpenFeign_Student_Guide/media/image1.png)

*Architecture overview: two independently deployable services communicating synchronously through REST/OpenFeign.*

### 1. Learning Objectives

By the end of this lesson, students should be able to explain and implement synchronous communication between two independent Spring Boot microservices.

- Explain why each microservice owns its own database.

- Create Order Service and Inventory Service as two separate Maven projects.

- Expose an Inventory REST API for product and stock availability.

- Use Spring Cloud OpenFeign in Order Service to call Inventory Service.

- Understand the complete request/response flow and common failure scenarios.

- Test the communication using Postman and PostgreSQL.

### 2. Business Use Case

We are building a simplified ordering system. A customer submits an order for a product. Before Order Service accepts the order, it must ask Inventory Service whether that product exists and whether enough stock is available.

```text
Customer -> Order Service -> Inventory Service -> Inventory DB
                     |
                     +-> if available -> save Order -> Order DB
                     +-> if unavailable -> return error
```

### 3. Why Two Separate Microservices?

Order and inventory represent different business capabilities. Keeping them separate allows each service to evolve, deploy, scale, and own its data independently.

| Area                   | Order Service            | Inventory Service      |
|------------------------|--------------------------|------------------------|
| Responsibility         | Create/manage orders     | Maintain product stock |
| Port                   | 8081                     | 8082                   |
| Database               | orderdb                  | inventorydb            |
| Table                  | orders                   | inventory              |
| Calls another service? | Yes, Inventory via Feign | No for this example    |

### 4. Core Microservice Principle: Database per Service

Order Service must never directly query the Inventory database. It asks Inventory Service through its published API. Likewise, Inventory Service should not query the Order database.

- Correct: Order Service -\> HTTP/Feign -\> Inventory Service -\> inventorydb

- Incorrect: Order Service -\> direct SQL/JPA -\> inventorydb

This boundary prevents tight coupling between services and allows the Inventory team to change its internal database implementation without forcing Order Service to change, provided the API contract remains compatible.

### 5. What Is Microservice Intercommunication?

Microservice intercommunication is the mechanism by which independently running services exchange data or commands. Communication can be synchronous or asynchronous.

| Type         | How it works                                   | Examples                      |
|--------------|------------------------------------------------|-------------------------------|
| Synchronous  | Caller waits for the response                  | REST, OpenFeign, HTTP clients |
| Asynchronous | Caller publishes a message/event and continues | Kafka, RabbitMQ               |

This lesson uses synchronous REST communication: Order Service waits for Inventory Service to respond before deciding whether to save the order.

### 6. What Is OpenFeign?

OpenFeign is a declarative HTTP client. Instead of manually constructing an HTTP request, you define a Java interface describing the remote endpoint. Spring creates a proxy implementation and performs the HTTP call when the interface method is invoked.

```java
@FeignClient(name = "inventory-service",
             url = "${inventory.service.url}")
public interface InventoryClient {

    @GetMapping("/api/inventory/{productCode}")
    InventoryResponse checkStock(
        @PathVariable("productCode") String productCode,
        @RequestParam("quantity") Integer quantity);
}
```

To OrderService, checkStock(...) looks like a Java method call. At runtime it becomes an HTTP GET request to Inventory Service.

### 7. Project 1 - Inventory Service

Inventory Service is an independent Spring Boot Maven project. It owns inventorydb and exposes product-stock information.

#### 7.1 Suggested Package Structure

```text
com.javacodeex.inventory
├── InventoryServiceApplication
├── controller
│   └── InventoryController
├── service
│   └── InventoryService
├── repository
│   └── InventoryRepository
├── entity
│   └── Inventory
├── dto
│   └── InventoryResponse
└── exception
    ├── ProductNotFoundException
    └── GlobalExceptionHandler
```

#### 7.2 Inventory Entity

```java
@Entity
@Table(name = "inventory")
public class Inventory {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String productCode;

    @Column(nullable = false)
    private String productName;

    @Column(nullable = false)
    private Integer quantity;

    // constructors, getters and setters
}
```

#### 7.3 Repository

```java
public interface InventoryRepository
        extends JpaRepository<Inventory, Long> {

    Optional<Inventory> findByProductCode(String productCode);
}
```

#### 7.4 Inventory Response DTO

```java
public record InventoryResponse(
    String productCode,
    String productName,
    Integer availableQuantity,
    boolean available
) {}
```

#### 7.5 Service Logic

```java
public InventoryResponse checkStock(
        String productCode,
        Integer requestedQuantity) {

    Inventory inventory = inventoryRepository
        .findByProductCode(productCode)
        .orElseThrow(() ->
            new ProductNotFoundException("Product not found: " + productCode));

    boolean available =
        inventory.getQuantity() >= requestedQuantity;

    return new InventoryResponse(
        inventory.getProductCode(),
        inventory.getProductName(),
        inventory.getQuantity(),
        available);
}
```

#### 7.6 Inventory API

```http
GET /api/inventory/{productCode}?quantity={quantity}

Example:
GET http://localhost:8082/api/inventory/P1001?quantity=2
```

```json
{
  "productCode": "P1001",
  "productName": "Laptop",
  "availableQuantity": 10,
  "available": true
}
```

#### 7.7 Inventory Configuration

```properties
spring.application.name=inventory-service
server.port=8082

spring.datasource.url=jdbc:postgresql://localhost:5432/inventorydb
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

With ddl-auto=update and a correctly scanned @Entity, Hibernate can create/update the inventory table. The PostgreSQL database inventorydb itself should already exist.

### 8. Project 2 - Order Service

Order Service is a second independent Spring Boot Maven project. It owns orderdb and contains the OpenFeign client.

#### 8.1 Suggested Package Structure

```text
com.javacodeex.order
├── OrderServiceApplication
├── controller
│   └── OrderController
├── service
│   └── OrderService
├── repository
│   └── OrderRepository
├── entity
│   └── Order
├── dto
│   ├── OrderRequest
│   ├── OrderResponse
│   └── InventoryResponse
├── client
│   └── InventoryClient
└── exception
    ├── InsufficientStockException
    ├── InventoryServiceUnavailableException
    └── GlobalExceptionHandler
```

#### 8.2 Order Entity

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String productCode;
    private Integer quantity;
    private BigDecimal price;
    private String status;
    private LocalDateTime createdAt;

    // constructors, getters and setters
}
```

#### 8.3 Order Request DTO

```java
public record OrderRequest(
    @NotBlank String productCode,
    @NotNull @Positive Integer quantity,
    @NotNull @Positive BigDecimal price
) {}
```

#### 8.4 Enable OpenFeign

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

#### 8.5 Inventory Feign Client

```java
@FeignClient(
    name = "inventory-service",
    url = "${inventory.service.url}"
)
public interface InventoryClient {

    @GetMapping("/api/inventory/{productCode}")
    InventoryResponse checkStock(
        @PathVariable("productCode") String productCode,
        @RequestParam("quantity") Integer quantity);
}
```

#### 8.6 Order Business Logic

```java
public OrderResponse placeOrder(OrderRequest request) {

    InventoryResponse inventory =
        inventoryClient.checkStock(
            request.productCode(),
            request.quantity());

    if (!inventory.available()) {
        throw new InsufficientStockException(
            "Insufficient stock for product: "
            + request.productCode());
    }

    Order order = new Order();
    order.setProductCode(request.productCode());
    order.setQuantity(request.quantity());
    order.setPrice(request.price());
    order.setStatus("CONFIRMED");
    order.setCreatedAt(LocalDateTime.now());

    Order saved = orderRepository.save(order);

    return mapToResponse(saved);
}
```

#### 8.7 Order API

```http
POST http://localhost:8081/api/orders

{
  "productCode": "P1001",
  "quantity": 2,
  "price": 75000
}
```

#### 8.8 Order Configuration

```properties
spring.application.name=order-service
server.port=8081

spring.datasource.url=jdbc:postgresql://localhost:5432/orderdb
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

inventory.service.url=http://localhost:8082
```

### 9. Complete Request Flow

**1.** Client sends POST /api/orders to Order Service.

**2.** OrderController validates and forwards the request to OrderService.

**3.** OrderService calls InventoryClient.checkStock(productCode, quantity).

**4.** Feign converts the Java method invocation into an HTTP GET request.

**5.** InventoryController receives the request on port 8082.

**6.** InventoryService applies the stock-check business logic.

**7.** InventoryRepository queries inventorydb using productCode.

**8.** Inventory Service returns product and availability information.

**9.** Feign converts the HTTP response into InventoryResponse in Order Service.

**10.** OrderService checks the available flag.

**11.** If available, OrderRepository saves the order in orderdb with CONFIRMED status.

**12.** Order Service returns the created order response to the client.

### 10. Success and Failure Scenarios

| Scenario                           | Expected behavior                                     | Order saved? |
|------------------------------------|-------------------------------------------------------|--------------|
| Product exists, enough stock       | Inventory returns available=true; status CONFIRMED    | Yes          |
| Product exists, insufficient stock | Throw InsufficientStockException                      | No           |
| Product does not exist             | Inventory returns/throws product-not-found error      | No           |
| Inventory Service is down          | Feign call fails; return service-unavailable response | No           |
| Invalid order quantity/price       | Bean Validation rejects request                       | No           |

### 11. Why Not Directly Access Inventory DB?

- It breaks service ownership and creates tight coupling.

- Order Service becomes dependent on Inventory table structure.

- A schema change in Inventory can unexpectedly break Order Service.

- Independent deployment becomes harder.

- Business rules may be bypassed if another service reads/writes the database directly.

### 12. Feign vs RestTemplate - Conceptual Comparison

| Area              | OpenFeign                                 | Manual HTTP client approach    |
|-------------------|-------------------------------------------|--------------------------------|
| Programming style | Declarative interface                     | Explicit request-building code |
| Boilerplate       | Lower                                     | Usually higher                 |
| Endpoint mapping  | Spring MVC annotations on interface       | Construct request in code      |
| Readability       | Often easy for service-to-service clients | Depends on implementation      |

### 13. Important Limitation: Stock Check Is Not Stock Reservation

The basic example checks stock and then saves the order, but it does not reserve or deduct stock. In a real system, two orders could check the same remaining stock at nearly the same time. This is a concurrency and distributed consistency problem.

A production design may use an inventory reservation operation, optimistic/pessimistic locking, idempotency, distributed workflows such as Saga, or asynchronous events depending on the business requirement. For a beginner lesson, keep the first version focused on communication and then introduce these topics as enhancements.

### 14. What Happens If Inventory Service Is Down?

Because the communication is synchronous, Order Service depends on Inventory Service responding. If Inventory Service is unavailable or too slow, the order request may fail or wait until a timeout.

- Configure connection and read timeouts.

- Map Feign/network failures to a meaningful 503 response.

- Consider retries only for operations where retrying is safe.

- Use a circuit breaker such as Resilience4j for resilient production designs.

- Add monitoring, tracing, and correlation IDs for troubleshooting.

### 15. Testing the Use Case

#### 15.1 Database Setup

```sql
CREATE DATABASE inventorydb;
CREATE DATABASE orderdb;
```

#### 15.2 Sample Inventory Data

```sql
INSERT INTO inventory(product_code, product_name, quantity)
VALUES ('P1001', 'Laptop', 10);

INSERT INTO inventory(product_code, product_name, quantity)
VALUES ('P1002', 'Mobile', 20);

INSERT INTO inventory(product_code, product_name, quantity)
VALUES ('P1003', 'Headphones', 5);
```

#### 15.3 Startup Order

- Start PostgreSQL.

- Start inventory-service on port 8082.

- Call the Inventory API directly and confirm stock is returned.

- Start order-service on port 8081.

- Call POST /api/orders.

- Observe Order Service and Inventory Service logs.

- Verify the confirmed order in orderdb.

### 16. Classroom Demo Scenarios

- Happy path: P1001, quantity 2 when stock is 10.

- Insufficient stock: request quantity 20 when stock is 10.

- Unknown product: request P9999.

- Stop Inventory Service and call Order Service to demonstrate dependency failure.

- Restart Inventory Service and retry the request.

- Show that Order Service contains no InventoryRepository and no inventorydb connection.

### 17. Key Annotations to Remember

| Annotation            | Purpose                                                    |
|-----------------------|------------------------------------------------------------|
| @FeignClient          | Declares an HTTP client for another service.               |
| @EnableFeignClients   | Enables discovery/registration of Feign client interfaces. |
| @GetMapping           | Maps the remote Inventory GET endpoint.                    |
| @PathVariable         | Supplies productCode in the URL path.                      |
| @RequestParam         | Supplies requested quantity as a query parameter.          |
| @Entity               | Marks a class as a JPA entity.                             |
| @RestController       | Exposes REST endpoints.                                    |
| @Service              | Contains business logic.                                   |
| @RestControllerAdvice | Centralizes REST exception handling.                       |

### 18. Interview / Viva Questions

- What is microservice intercommunication?

- What is the difference between synchronous and asynchronous communication?

- Why does Order Service not access Inventory DB directly?

- What problem does OpenFeign solve?

- What does @EnableFeignClients do?

- How does a Feign interface become an HTTP request?

- What happens when Inventory Service returns available=false?

- What happens when Inventory Service is unavailable?

- Why should each service own its own database?

- Is checking stock enough to guarantee stock will still be available when the order is saved? Why not?

### 19. Student Exercise

Extend the application after the basic communication works:

- Add GET /api/orders/{id}.

- Add an endpoint to create/update inventory.

- Add stock deduction or reservation after successful order placement.

- Return proper 400, 404, 409, and 503 error responses.

- Add Feign timeout configuration.

- Add Resilience4j circuit breaker.

- Replace the fixed Inventory URL with service discovery in an advanced version.

- Add unit tests and integration tests for both services.

### 20. Final Summary

In this architecture, Order Service and Inventory Service are two independent Spring Boot applications with separate databases. Order Service owns order data; Inventory Service owns stock data. When an order arrives, Order Service uses an OpenFeign client to synchronously call Inventory Service. Inventory Service checks its own database and returns availability. Order Service saves the order only when the stock condition is satisfied.

The central lesson is not only how to use Feign, but also how to preserve microservice boundaries: communicate through APIs, keep data ownership local to each service, handle remote failures, and avoid treating a distributed system like a single monolithic database.

---

## Chapter 5: Resilience4j with OpenFeign: Circuit Breaker, Retry and Fallback

**SPRING BOOT MICROSERVICES**

Resilience4j with OpenFeign

**Circuit Breaker + Retry + Fallback  
Customer Service → Product Service**

*A detailed, student-friendly implementation guide using Spring Boot 3, Spring Cloud OpenFeign and Resilience4j.*

### 1. Learning Objectives

- Understand why resiliency is required in a microservices architecture.

- Use OpenFeign for declarative service-to-service HTTP communication.

- Use Resilience4j Retry for temporary failures.

- Use Resilience4j Circuit Breaker to protect a service from repeatedly calling an unhealthy dependency.

- Return a controlled fallback response when Product Service is unavailable.

- Understand CLOSED, OPEN and HALF_OPEN circuit breaker states.

- Test both successful and failure scenarios.

### 2. Use Case

We will build two independent Spring Boot microservices. Customer Service receives the client request. It uses an OpenFeign client to call Product Service. Resilience4j wraps that remote call with Retry and Circuit Breaker behavior.

```text
Client
   |
   v
Customer Service :8081
   |
   | OpenFeign
   | Retry + Circuit Breaker
   v
Product Service :8082
   |
   +---- Success ----> Product details
   |
   +---- Failure ----> Retry
                         |
                         v
                   Circuit Breaker
                         |
                         v
                      Fallback
```

### 3. Responsibility of Each Component

| Component       | Responsibility                                                                         |
|-----------------|----------------------------------------------------------------------------------------|
| OpenFeign       | Makes declarative HTTP calls from Customer Service to Product Service.                 |
| Retry           | Retries a failed operation when the failure may be temporary.                          |
| Circuit Breaker | Stops repeated calls when Product Service is consistently failing.                     |
| Fallback        | Returns a controlled response instead of propagating an uncontrolled failure.          |
| Actuator        | Provides operational endpoints and can expose Resilience4j health/metrics information. |
| Spring AOP      | Allows Resilience4j annotations to be applied through Spring proxies.                  |

### 4. Suggested Project Structure

```text
customer-service
|-- controller
|   `-- CustomerController.java
|-- client
|   `-- ProductClient.java
|-- service
|   `-- ProductService.java
|-- dto
|   |-- Product.java
|   `-- CustomerProductResponse.java
`-- CustomerServiceApplication.java

product-service
|-- controller
|   `-- ProductController.java
|-- dto
|   `-- Product.java
`-- ProductServiceApplication.java
```

### 5. Product Service

Product Service is the downstream service and runs on port 8082.

#### 5.1 Product DTO

```java
public record Product(
        Long id,
        String name,
        Double price
) {
}
```

#### 5.2 Product Controller

```java
@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {

        return new Product(
                id,
                "iPhone 17",
                79999.00
        );
    }
}
```

#### 5.3 Product Service Configuration

```properties
server.port=8082
spring.application.name=product-service
```

### 6. Customer Service Dependencies

Customer Service requires Spring Web, OpenFeign, Resilience4j, Spring AOP and Actuator. In a real project, manage Spring Cloud versions using the Spring Cloud BOM compatible with your Spring Boot version.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>

<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### 7. Enable OpenFeign

```java
@SpringBootApplication
@EnableFeignClients
public class CustomerServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                CustomerServiceApplication.class,
                args
        );
    }
}
```

@EnableFeignClients tells Spring to scan for interfaces annotated with @FeignClient and create implementations for them.

### 8. Create the Feign Client

```java
@FeignClient(
        name = "product-service",
        url = "http://localhost:8082"
)
public interface ProductClient {

    @GetMapping("/products/{id}")
    Product getProduct(@PathVariable("id") Long id);
}
```

The developer writes only the Java interface. OpenFeign creates the HTTP client implementation at runtime. Calling productClient.getProduct(1L) results in an HTTP GET request to Product Service.

### 9. Customer-Side DTOs

```java
public record Product(
        Long id,
        String name,
        Double price
) {
}
```

```java
public record CustomerProductResponse(
        Long customerId,
        String customerName,
        Product product
) {
}
```

### 10. Apply Resilience4j Around the Feign Call

A clean design is to keep the Feign interface focused on communication and place resiliency behavior in a service layer.

```java
@Service
public class ProductService {

    private final ProductClient productClient;

    public ProductService(ProductClient productClient) {
        this.productClient = productClient;
    }

    @Retry(name = "productService")
    @CircuitBreaker(
            name = "productService",
            fallbackMethod = "productFallback"
    )
    public Product getProduct(Long productId) {

        System.out.println("Calling Product Service...");

        return productClient.getProduct(productId);
    }

    public Product productFallback(
            Long productId,
            Throwable exception) {

        System.out.println(
                "Fallback executed: " + exception.getMessage()
        );

        return new Product(
                productId,
                "Product temporarily unavailable",
                0.0
        );
    }
}
```

#### 10.1 Why Use a Service Wrapper?

- ProductClient remains responsible only for HTTP communication.

- ProductService becomes the place for resiliency and business behavior.

- The controller does not need to know whether the downstream call is Feign, RestClient or another implementation.

- The code is easier to test and maintain.

#### 10.2 Fallback Method Rules

The fallback method must be compatible with the protected method. It normally contains the original method parameters followed by an exception parameter such as Throwable.

```java
Protected method:
public Product getProduct(Long productId)

Fallback:
public Product productFallback(
        Long productId,
        Throwable exception)
```

### 11. Customer Controller

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {

    private final ProductService productService;

    public CustomerController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/{customerId}/products/{productId}")
    public CustomerProductResponse getProduct(
            @PathVariable Long customerId,
            @PathVariable Long productId) {

        Product product = productService.getProduct(productId);

        return new CustomerProductResponse(
                customerId,
                "Anand",
                product
        );
    }
}
```

### 12. Resilience4j Configuration

```yaml
server:
  port: 8081

spring:
  application:
    name: customer-service

resilience4j:
  retry:
    instances:
      productService:
        max-attempts: 3
        wait-duration: 2s

  circuitbreaker:
    instances:
      productService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 5
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 2

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,circuitbreakers,circuitbreakerevents
```

### 13. Configuration Explained

| Property                                        | Meaning                                                                                                          |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| max-attempts: 3                                 | Allows up to three attempts for the retry-protected call, including the initial call.                            |
| wait-duration: 2s                               | Waits two seconds between retry attempts.                                                                        |
| sliding-window-type: COUNT_BASED                | Evaluates failures using the most recent number of calls.                                                        |
| sliding-window-size: 5                          | Keeps five calls in the circuit breaker's count-based window.                                                    |
| minimum-number-of-calls: 5                      | Waits until at least five calls are recorded before calculating whether the failure threshold has been exceeded. |
| failure-rate-threshold: 50                      | Opens the circuit when the calculated failure rate is at least 50%.                                              |
| wait-duration-in-open-state: 10s                | Keeps the circuit OPEN for ten seconds before allowing trial calls.                                              |
| permitted-number-of-calls-in-half-open-state: 2 | Allows two test calls while the circuit is HALF_OPEN.                                                            |

### 14. Circuit Breaker States

```text
                 Failure threshold reached
        +--------------------------------------+
        |                                      v
     CLOSED                                  OPEN
        ^                                      |
        |                                      | wait-duration
        |                                      v
        +------------------------------- HALF_OPEN
              enough successful calls       |
                                             |
                               failure ------+
```

**CLOSED:** Normal state. Requests are allowed and failures/successes are recorded.

**OPEN:** Calls are rejected quickly instead of continuously calling the unhealthy Product Service.

**HALF_OPEN:** A limited number of trial calls are permitted to check whether Product Service has recovered.

### 15. Request Flow - Successful Scenario

```http
GET /customers/101/products/1
            |
            v
CustomerController
            |
            v
ProductService
            |
            v
ProductClient (Feign)
            |
            v
GET http://localhost:8082/products/1
            |
            v
Product Service
            |
            v
200 OK + Product
```

Example response:

```json
{
  "customerId": 101,
  "customerName": "Anand",
  "product": {
    "id": 1,
    "name": "iPhone 17",
    "price": 79999.0
  }
}
```

### 16. Request Flow - Product Service Down

```text
Customer Request
      |
      v
Customer Service
      |
      v
Feign Call --------------------> Product Service DOWN
      |                                  X
      | Retry
      +---- attempt(s) -----------------> X
      |
      v
Resilience4j fallback
      |
      v
Controlled response
```

Example fallback response:

```json
{
  "customerId": 101,
  "customerName": "Anand",
  "product": {
    "id": 1,
    "name": "Product temporarily unavailable",
    "price": 0.0
  }
}
```

### 17. Retry vs Circuit Breaker vs Fallback

| Feature         | Purpose                       | When Useful                     | Example                         |
|-----------------|-------------------------------|---------------------------------|---------------------------------|
| Feign           | Communication                 | Calling another HTTP service    | Customer → Product              |
| Retry           | Try again                     | Short/transient failures        | Temporary network problem       |
| Circuit Breaker | Stop repeated failing calls   | Dependency remains unhealthy    | Product Service is down         |
| Fallback        | Graceful alternative response | Remote call cannot be completed | Product temporarily unavailable |

### 18. Important Interaction: Retry and Circuit Breaker

Retry and Circuit Breaker are separate resilience patterns. When both annotations are used, their effective behavior also depends on the order in which the Resilience4j aspects are applied. For teaching, focus first on the responsibility of each pattern and verify the actual call/event sequence using logs or Actuator in the specific project configuration.

- Do not assume that every retry attempt will always be counted as an independent circuit-breaker call without verifying the configured aspect order.

- Avoid aggressive retries because they can increase load on an already failing downstream service.

- Retry only operations that are safe to retry.

### 19. Testing Steps

1.  Start Product Service on port 8082.

2.  Start Customer Service on port 8081.

3.  Call GET http://localhost:8081/customers/101/products/1.

4.  Verify that Product details are returned.

5.  Stop Product Service.

6.  Call the Customer API again and observe the retry/failure logs.

7.  Verify that the fallback response is returned.

8.  Repeat enough calls to meet the configured minimum-number-of-calls and failure threshold.

9.  Observe the circuit moving to OPEN.

10. Wait for the configured open-state duration and test the HALF_OPEN behavior.

11. Restart Product Service and verify recovery back to CLOSED.

### 20. Useful Actuator Endpoints

```http
GET /actuator/health
GET /actuator/metrics
GET /actuator/circuitbreakers
GET /actuator/circuitbreakerevents
```

Endpoint availability depends on the Actuator and Resilience4j configuration used by the application. Expose only the endpoints required for your environment, especially in production.

### 21. Common Mistakes

- Forgetting @EnableFeignClients.

- Using a Feign URL or port that does not match Product Service.

- Using a fallback method with an incompatible signature.

- Calling the protected method through self-invocation inside the same Spring bean, which can bypass proxy-based annotation behavior.

- Forgetting spring-boot-starter-aop.

- Using very high retry counts or very short retry intervals.

- Retrying non-idempotent operations without understanding duplicate side effects.

- Assuming a Circuit Breaker means the remote service is repaired; it only protects the caller while the dependency is unhealthy.

- Returning misleading business data from a fallback. A fallback should clearly represent degraded behavior.

### 22. Production Recommendations

- Use service discovery or externalized configuration instead of hard-coding localhost URLs in deployed environments.

- Configure Feign connection and read timeouts.

- Tune Retry and Circuit Breaker settings using real latency and failure data.

- Add structured logs, correlation IDs, metrics and distributed tracing.

- Use retries selectively and add backoff/jitter where appropriate.

- Protect endpoints with authentication/authorization and avoid exposing sensitive Actuator endpoints publicly.

- Return an explicit degraded response or domain-specific error instead of silently returning incorrect data.

### 23. How to Explain This to Students

Use a simple analogy: Customer Service is a person calling a shop (Product Service). Feign is the phone. Retry means calling again when the first call does not connect. Circuit Breaker means stopping repeated calls when the shop is clearly unavailable. Fallback is the message shown to the customer: 'Product information is temporarily unavailable; please try again later.'

```text
Feign Client      = Communication
Retry             = Try again
Circuit Breaker   = Stop repeated failures
Fallback          = Graceful response
```

### 24. Interview Questions

- What problem does a Circuit Breaker solve in microservices?

- What are CLOSED, OPEN and HALF_OPEN states?

- What is the difference between Retry and Circuit Breaker?

- Why can too many retries be dangerous?

- What is the purpose of a fallback method?

- Why use OpenFeign instead of manually creating HTTP calls?

- Why keep resilience logic in a service wrapper rather than the Feign interface?

- What does failure-rate-threshold mean?

- What is minimum-number-of-calls?

- How would you monitor a Circuit Breaker in production?

### 25. Complete Flow Summary

```text
Client
  |
  v
CustomerController
  |
  v
ProductService
  |
  | @Retry
  | @CircuitBreaker
  v
ProductClient (@FeignClient)
  |
  v
Product Service
  |
  +-- Available ----> Product response
  |
  `-- Unavailable --> failure/retry/circuit logic
                           |
                           v
                        Fallback
                           |
                           v
                   Controlled API response
```

**End of Guide**

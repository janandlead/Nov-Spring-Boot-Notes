# Spring Boot Pagination — Product Management System - Complete Use Case

Java 17 | Spring Boot 3.x | Spring Data JPA | PostgreSQL | Maven

## 1. Use Case Overview

Build a Product Management REST API that demonstrates basic pagination, sorting, category filtering, availability filtering, multiple filters, and product-name search.

- Product fields: id, name, price, category, isAvailable.

- Return small pages instead of loading the complete products table.

- Use Spring Data JPA Page, Pageable, PageRequest and Sort.

- Use PostgreSQL sample data so every pagination scenario can be tested.

## 2. Architecture

```text
Client / Postman
       |
       v
ProductController
       |
       v
ProductService
       |
       v
PageRequest / Pageable / Sort
       |
       v
ProductRepository
       |
       v
Spring Data JPA / Hibernate
       |
       v
PostgreSQL
       |
       v
Page<Product> -> Client
```

## 3. Maven Dependencies

```xml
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
```

## 4. Product Entity

```java
@Entity
@Table(name = "products")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private Double price;
    private String category;

    @Column(name = "is_available")
    private Boolean isAvailable;
}
```

## 5. Product Repository

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {

    Page<Product> findByCategory(String category, Pageable pageable);

    Page<Product> findByIsAvailable(Boolean isAvailable, Pageable pageable);

    Page<Product> findByCategoryAndIsAvailable(
            String category,
            Boolean isAvailable,
            Pageable pageable);

    Page<Product> findByNameContainingIgnoreCase(
            String name,
            Pageable pageable);
}
```

## 6. Product Service - Complete Code

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;

    public Page<Product> getProducts(int page, int size) {
        Pageable pageable = PageRequest.of(page, size);
        return productRepository.findAll(pageable);
    }

    public Page<Product> getProductsWithSorting(
            int page, int size, String sortBy, String direction) {

        Sort sort = direction.equalsIgnoreCase("desc")
                ? Sort.by(sortBy).descending()
                : Sort.by(sortBy).ascending();

        Pageable pageable = PageRequest.of(page, size, sort);
        return productRepository.findAll(pageable);
    }

    public Page<Product> getProductsByCategory(
            String category, int page, int size) {

        Pageable pageable = PageRequest.of(page, size);
        return productRepository.findByCategory(category, pageable);
    }

    public Page<Product> getProductsByAvailability(
            Boolean available, int page, int size) {

        Pageable pageable = PageRequest.of(page, size);
        return productRepository.findByIsAvailable(available, pageable);
    }

    public Page<Product> getProductsByCategoryAndAvailability(
            String category, Boolean available, int page, int size) {

        Pageable pageable = PageRequest.of(page, size);
        return productRepository.findByCategoryAndIsAvailable(
                category, available, pageable);
    }

    public Page<Product> searchProducts(
            String name, int page, int size) {

        Pageable pageable = PageRequest.of(page, size);
        return productRepository.findByNameContainingIgnoreCase(
                name, pageable);
    }

    public Page<Product> searchProductsWithSorting(
            String name, int page, int size,
            String sortBy, String direction) {

        Sort sort = direction.equalsIgnoreCase("desc")
                ? Sort.by(sortBy).descending()
                : Sort.by(sortBy).ascending();

        Pageable pageable = PageRequest.of(page, size, sort);

        return productRepository.findByNameContainingIgnoreCase(
                name, pageable);
    }
}
```

## 7. Product Controller - Complete Code

```java
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public Page<Product> getProducts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {
        return productService.getProducts(page, size);
    }

    @GetMapping("/sort")
    public Page<Product> getProductsWithSorting(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size,
            @RequestParam(defaultValue = "id") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {
        return productService.getProductsWithSorting(
                page, size, sortBy, direction);
    }

    @GetMapping("/category/{category}")
    public Page<Product> getProductsByCategory(
            @PathVariable String category,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {
        return productService.getProductsByCategory(category, page, size);
    }

    @GetMapping("/available")
    public Page<Product> getProductsByAvailability(
            @RequestParam Boolean available,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {
        return productService.getProductsByAvailability(
                available, page, size);
    }

    @GetMapping("/filter")
    public Page<Product> getProductsByCategoryAndAvailability(
            @RequestParam String category,
            @RequestParam Boolean available,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {
        return productService.getProductsByCategoryAndAvailability(
                category, available, page, size);
    }

    @GetMapping("/search")
    public Page<Product> searchProducts(
            @RequestParam String name,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {
        return productService.searchProducts(name, page, size);
    }

    @GetMapping("/search-sort")
    public Page<Product> searchProductsWithSorting(
            @RequestParam String name,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size,
            @RequestParam(defaultValue = "id") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {
        return productService.searchProductsWithSorting(
                name, page, size, sortBy, direction);
    }
}
```

## 8. PostgreSQL Configuration

```properties
spring.application.name=product-management
spring.datasource.url=jdbc:postgresql://localhost:5432/productdb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
server.port=8080
```

## 9. Database Table Script

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price DOUBLE PRECISION NOT NULL,
    category VARCHAR(100) NOT NULL,
    is_available BOOLEAN NOT NULL
);
```

## 10. Sample Insert Script - 30 Products

```sql
INSERT INTO products (name, price, category, is_available) VALUES
('iPhone 16', 79999.00, 'MOBILE', true),
('Samsung Galaxy S25', 74999.00, 'MOBILE', true),
('Google Pixel 9', 69999.00, 'MOBILE', false),
('OnePlus 13', 64999.00, 'MOBILE', true),
('Nothing Phone 3', 45999.00, 'MOBILE', true),
('MacBook Air M3', 99999.00, 'LAPTOP', true),
('Dell Inspiron 15', 65999.00, 'LAPTOP', true),
('HP Pavilion 14', 72999.00, 'LAPTOP', false),
('Lenovo ThinkPad E14', 78999.00, 'LAPTOP', true),
('ASUS Vivobook 15', 58999.00, 'LAPTOP', true),
('Sony Bravia 55 Inch', 69999.00, 'TV', true),
('Samsung Smart TV 50 Inch', 54999.00, 'TV', true),
('LG OLED TV 55 Inch', 89999.00, 'TV', false),
('Mi Smart TV 43 Inch', 32999.00, 'TV', true),
('Sony Bluetooth Speaker', 7999.00, 'ELECTRONICS', true),
('JBL Bluetooth Speaker', 5999.00, 'ELECTRONICS', true),
('Apple AirPods Pro', 24999.00, 'ELECTRONICS', false),
('Samsung Galaxy Buds', 12999.00, 'ELECTRONICS', true),
('Logitech Wireless Mouse', 1499.00, 'ACCESSORIES', true),
('Dell Wireless Keyboard', 2499.00, 'ACCESSORIES', true),
('USB Type-C Hub', 1999.00, 'ACCESSORIES', false),
('Laptop Stand', 1299.00, 'ACCESSORIES', true),
('Mobile Fast Charger', 1799.00, 'ACCESSORIES', true),
('LG Washing Machine', 38999.00, 'HOME_APPLIANCES', true),
('Samsung Refrigerator', 45999.00, 'HOME_APPLIANCES', true),
('Philips Air Fryer', 9999.00, 'HOME_APPLIANCES', false),
('Prestige Induction Stove', 3499.00, 'HOME_APPLIANCES', true),
('Dyson Vacuum Cleaner', 42999.00, 'HOME_APPLIANCES', true),
('Canon EOS Camera', 58999.00, 'CAMERA', true),
('Sony Alpha Camera', 74999.00, 'CAMERA', false);
```

## 11. Step-by-Step API Testing

### Basic first page

```text
GET /api/products?page=0&size=5
```

### Second page

```text
GET /api/products?page=1&size=5
```

### Sort price ASC

```text
GET /api/products/sort?page=0&size=5&sortBy=price&direction=asc
```

### Sort price DESC

```text
GET /api/products/sort?page=0&size=5&sortBy=price&direction=desc
```

### Category

```text
GET /api/products/category/MOBILE?page=0&size=3
```

### Available

```text
GET /api/products/available?available=true&page=0&size=5
```

### Category + availability

```text
GET /api/products/filter?category=MOBILE&available=true&page=0&size=5
```

### Search

```text
GET /api/products/search?name=phone&page=0&size=5
```

### Search + sorting

```text
GET /api/products/search-sort?name=phone&page=0&size=5&sortBy=price&direction=desc
```

## 12. Pagination Concepts

Pageable represents the requested page number, size and optional sorting. PageRequest is a concrete implementation used to create Pageable. `Page<Product>` contains current-page records plus metadata such as totalElements, totalPages, first, last, hasNext and hasPrevious.

```java
Pageable pageable = PageRequest.of(page, size);

Page<Product> result =
        productRepository.findAll(pageable);

result.getContent();
result.getNumber();
result.getSize();
result.getTotalElements();
result.getTotalPages();
result.isFirst();
result.isLast();
result.hasNext();
result.hasPrevious();
```

## 13. LIMIT and OFFSET

Conceptual formula: offset = page * size. Spring page numbering is zero-based.

```text
page=0, size=5 -> OFFSET 0
page=1, size=5 -> OFFSET 5
page=2, size=5 -> OFFSET 10
```

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 5 OFFSET 10;
```

## 14. Sample Page Response

```json
{
  "content": [
    {
      "id": 1,
      "name": "iPhone 16",
      "price": 79999.0,
      "category": "MOBILE",
      "isAvailable": true
    }
  ],
  "totalElements": 30,
  "totalPages": 6,
  "size": 5,
  "number": 0,
  "first": true,
  "last": false
}
```

## 15. Page vs List vs Slice

List gives records only. Page gives records plus total-count/page metadata. Slice gives records plus next/previous information but does not expose total pages/elements in the same way as Page, making it useful for Load More or infinite-scroll scenarios.

## 16. Best Practices

- Default page=0 and a reasonable size such as 10.

- Reject negative page numbers and invalid sizes.

- Limit maximum page size, for example 100.

- Whitelist sortable fields such as id, name, price, category and isAvailable.

- Prefer DTOs and a custom PageResponse for production APIs.

- Use stable ordering for deterministic paging.

- For very deep pages on huge datasets, learn cursor/keyset pagination as an advanced alternative.

## 17. Teaching Sequence

1. Problem with findAll()

2. Basic page + size

3. Pageable

4. PageRequest

5. `Page<Product>` metadata

6. LIMIT/OFFSET

7. Sorting

8. Category filtering

9. Availability filtering

10. Multiple filters

11. Search

12. Page vs Slice

13. Performance

## 18. Interview Questions

- What is pagination and why is it required?

- What is Pageable and PageRequest?

- What is Page<T>?

- Why does Spring pagination start at page 0?

- How is OFFSET calculated?

- Page vs List vs Slice?

- How do sorting and pagination work together?

- Can derived queries accept Pageable?

- What are totalElements and totalPages?

- What are the drawbacks of deep OFFSET pagination?

## 19. Final Revision Flow

```text
Client -> Controller -> Service
       -> PageRequest / Pageable
       -> Repository
       -> Spring Data JPA / Hibernate
       -> PostgreSQL
       -> Page<Product>
       -> Client
```

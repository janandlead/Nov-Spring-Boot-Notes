# Spring Data JPA -- Repository Methods, JPQL & Native SQL

## Part 1 -- Repository Methods

### 1. Introduction

Spring Data JPA lets developers declare database operations as methods inside repository interfaces. For many common queries, Spring Data parses the method name and generates the query implementation automatically at runtime.

### 2. Example Employee Entity

``` java
@Entity
@Table(name = "employees")
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
    private Integer age;
    private String department;
}
```

### 3. Basic JpaRepository

``` java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

JpaRepository already provides common CRUD methods:

``` java
save(employee);
findById(id);
findAll();
deleteById(id);
existsById(id);
count();
```

### 4. Process to Follow When Adding a New Method

-   Understand the database requirement.

-   Check whether JpaRepository already provides the required method.

-   Identify the exact Java entity property or properties involved.

-   Choose the operation: findBy, existsBy, countBy, deleteBy, etc.

-   Build the method name using Spring Data JPA naming conventions.

-   Choose the correct return type: Optional, List, boolean, long, Page, etc.

-   If the derived method becomes too long or complex, use @Query.

-   Keep important integrity constraints such as UNIQUE and NOT NULL in the database too.

General formula:

``` java
Operation + By + EntityProperty + Condition

findByEmail(...)
existsByEmail(...)
countByDepartment(...)
deleteByEmail(...)
```

### 5. Duplicate Employee Email Example

Requirement: Before inserting an employee, check whether the email already exists in the database.

``` java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    boolean existsByEmail(String email);
}
```

Service layer:

``` java
@Override
public EmployeeResponseDto addEmployee(EmployeeRequestDto request) {

    if (employeeRepository.existsByEmail(request.email())) {
        throw new DuplicateEmployeeException(
                "Employee already exists with email: " + request.email()
        );
    }

    Employee employee = new Employee();
    employee.setName(request.name());
    employee.setEmail(request.email());

    Employee savedEmployee = employeeRepository.save(employee);

    return new EmployeeResponseDto(
            savedEmployee.getId(),
            savedEmployee.getName(),
            savedEmployee.getEmail()
    );
}
```

Also keep a database unique constraint:

``` java
@Column(nullable = false, unique = true)
private String email;
```

The existsByEmail() check gives a friendly application response. The database UNIQUE constraint protects data integrity when concurrent requests race with each other.

### 6. Common Query Prefixes

  Prefix                Purpose            Example
  --------------------- ------------------ --------------------------------------
  findBy                Retrieve records   findByEmail(String email)
  getBy / readBy        Retrieve records   getByEmail(String email)
  existsBy              Check existence    existsByEmail(String email)
  countBy               Count records      countByDepartment(String department)
  deleteBy / removeBy   Delete records     deleteByEmail(String email)

### 7. Derived Query Examples

#### Find by property

``` java
Optional<Employee> findByEmail(String email);
```

Conceptually: WHERE email = ?

#### And

``` java
Optional<Employee> findByNameAndEmail(String name, String email);
```

Conceptually: WHERE name = ? AND email = ?

#### Or

``` java
List<Employee> findByNameOrEmail(String name, String email);
```

Conceptually: WHERE name = ? OR email = ?

#### GreaterThan

``` java
List<Employee> findByAgeGreaterThan(Integer age);
```

Conceptually: WHERE age \> ?

#### GreaterThanEqual

``` java
List<Employee> findByAgeGreaterThanEqual(Integer age);
```

Conceptually: WHERE age \>= ?

#### LessThan

``` java
List<Employee> findByAgeLessThan(Integer age);
```

Conceptually: WHERE age \< ?

#### Between

``` java
List<Employee> findByAgeBetween(Integer minAge, Integer maxAge);
```

Conceptually: WHERE age BETWEEN ? AND ?

#### Containing

``` java
List<Employee> findByNameContaining(String name);
```

Conceptually: LIKE '%value%'

#### StartingWith

``` java
List<Employee> findByNameStartingWith(String name);
```

Conceptually: LIKE 'value%'

#### EndingWith

``` java
List<Employee> findByNameEndingWith(String name);
```

Conceptually: LIKE '%value'

#### IgnoreCase

``` java
List<Employee> findByNameIgnoreCase(String name);
```

Conceptually: Case-insensitive equality

#### ContainingIgnoreCase

``` java
List<Employee> findByNameContainingIgnoreCase(String name);
```

Conceptually: Case-insensitive contains

#### In

``` java
List<Employee> findByDepartmentIn(List<String> departments);
```

Conceptually: IN (...)

#### NotIn

``` java
List<Employee> findByDepartmentNotIn(List<String> departments);
```

Conceptually: NOT IN (...)

#### IsNull

``` java
List<Employee> findByEmailIsNull();
```

Conceptually: IS NULL

#### IsNotNull

``` java
List<Employee> findByEmailIsNotNull();
```

Conceptually: IS NOT NULL

### 8. Sorting, First and Top

``` java
List<Employee> findByDepartmentOrderByNameAsc(String department);

List<Employee> findByDepartmentOrderByNameDesc(String department);

Optional<Employee> findFirstByDepartment(String department);

List<Employee> findTop5ByOrderByAgeDesc();
```

### 9. Return Types

  ------------------------------------------------------------------------------------------------
  Requirement             Return Type                   Example
  ----------------------- ----------------------------- ------------------------------------------
  One optional result     Optional`<Employee>`{=html}   findByEmail(...)

  Multiple results        List`<Employee>`{=html}       findByDepartment(...)

  Existence check         boolean                       existsByEmail(...)

  Count                   long                          countByDepartment(...)

  Pagination              Page`<Employee>`{=html}       findByDepartment(..., Pageable pageable)
  ------------------------------------------------------------------------------------------------

### 10. Entity Property Names Must Match

Derived query names use Java entity property names, not database column names.

``` java
@Column(name = "employee_email")
private String email;

// Correct
Optional<Employee> findByEmail(String email);

// Incorrect unless Employee has a property named emailId
Optional<Employee> findByEmailId(String email);
```

### 11. Nested Relationship Properties

``` java
@ManyToOne
private Department department;

// Department
private String name;

// Repository
List<Employee> findByDepartmentName(String name);

// Explicit traversal is also possible
List<Employee> findByDepartment_Name(String name);
```

### 12. When to Use @Query

Use derived methods for simple queries. Use @Query when the method name becomes difficult to read or the query needs more complex logic.

``` java
@Query("SELECT e FROM Employee e WHERE e.email = :email")
Optional<Employee> getEmployeeByEmail(
        @Param("email") String email
);
```

### 13. Native SQL Query

``` java
@Query(
    value = "SELECT * FROM employees WHERE email = :email",
    nativeQuery = true
)
Optional<Employee> findEmployeeByEmailNative(
        @Param("email") String email
);
```

Prefer derived queries or JPQL when possible. Use native SQL when database-specific SQL is genuinely needed.

### 14. Decision Guide

``` java
Need database operation?
        |
        v
Does JpaRepository already provide it?
   | YES                    | NO
   v                        v
Use built-in method      Is query simple?
                         | YES       | NO
                         v           v
                   Derived query    @Query
                                      |
                                      v
                           Highly dynamic query?
                                      |
                                      v
                           Specification / Criteria API
```

### 15. Frequently Used Keywords

  Keyword        Example
  -------------- ------------------------------------------
  And            findByNameAndEmail(...)
  Or             findByNameOrEmail(...)
  Between        findByAgeBetween(...)
  LessThan       findByAgeLessThan(...)
  GreaterThan    findByAgeGreaterThan(...)
  Containing     findByNameContaining(...)
  StartingWith   findByNameStartingWith(...)
  EndingWith     findByNameEndingWith(...)
  IgnoreCase     findByNameIgnoreCase(...)
  In             findByDepartmentIn(...)
  NotIn          findByDepartmentNotIn(...)
  IsNull         findByEmailIsNull()
  IsNotNull      findByEmailIsNotNull()
  OrderBy        findByDepartmentOrderByNameAsc(...)
  True / False   findByActiveTrue() / findByActiveFalse()

### 16. Best Practices

-   Check built-in JpaRepository methods first.

-   Use exact Java entity property names.

-   Use existsBy... when only an existence check is needed.

-   Use Optional`<T>`{=html} when a single result may be absent.

-   Use List`<T>`{=html} for multiple records and Page`<T>`{=html} for pagination.

-   Avoid excessively long derived method names.

-   Use @Query for complex queries and Specifications for dynamic filtering.

-   Prefer JPQL over native SQL unless native SQL is required.

-   Keep UNIQUE, NOT NULL, and foreign-key constraints in the database.

-   Keep business validation in the service layer; repositories should focus on data access.

### 17. Quick Revision

``` java
findBy + Property    -> retrieve
existsBy + Property  -> existence check
countBy + Property   -> count
deleteBy + Property  -> delete

Simple query         -> Derived query method
Complex query        -> @Query
Dynamic filtering    -> Specification / Criteria API
```

### 18. Interview Questions & Answers

Q: What is a derived query in Spring Data JPA?

A: A query automatically generated by Spring Data JPA by parsing a repository method name such as findByEmail().

Q: Do we implement existsByEmail() manually?

A: No. If the method follows the naming convention and the property exists, Spring generates the implementation at runtime.

Q: Do repository method names use database column names?

A: No. Derived queries are based on Java entity property names.

Q: When should @Query be used?

A: When a derived method becomes hard to read or the query requires more complex logic.

Q: Why keep a UNIQUE constraint when existsByEmail() is used?

A: Concurrent requests can both pass an application-level existence check. The database constraint provides final data-integrity protection.

------------------------------------------------------------------------

## Part 2 -- JPQL

### 1. What is JPQL?

JPQL (Java Persistence Query Language) is JPA's object-oriented query language. It queries Java entities and their attributes instead of directly querying database tables and columns.

``` text
JPQL:
SELECT e FROM Employee e WHERE e.email = :email

SQL:
SELECT * FROM employees WHERE employee_email = ?
```

Key rule: SQL works with tables/columns; JPQL works with entities/entity fields.

### 2. Why JPQL When Derived Queries Exist?

Derived queries are excellent for simple conditions. JPQL becomes useful when method names become difficult to read or when you need explicit joins, fetch joins, aggregations, projections, or bulk update/delete operations.

``` text
Simple:
Optional<Employee> findByEmail(String email);

Complex derived name:
findByDepartmentNameAndSalaryGreaterThanAndActiveTrueOrderBySalaryDesc(...)

Clear JPQL:
@Query("""
 SELECT e FROM Employee e
 WHERE e.department.name = :departmentName
   AND e.salary > :salary
   AND e.active = true
 ORDER BY e.salary DESC
""")
```

``` text
Simple requirement -> Derived Query
Complex/explicit query -> JPQL
Database-specific requirement -> Native SQL
```

### 3. Using JPQL with @Query

``` text
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    @Query("""
        SELECT e
        FROM Employee e
        WHERE e.email = :email
    """)
    Optional<Employee> findEmployeeByEmail(
            @Param("email") String email);
}
```

### 4. Entity Names vs Table Names

  JPQL                                SQL
  ----------------------------------- --------------------------------
  Employee (entity)                   employees (table)
  e.name (Java field)                 employee_name (column)
  e.department (relationship)         department_id / JOIN condition
  Database-independent object query   Database SQL

### 5. Basic SELECT and WHERE

``` text
@Query("SELECT e FROM Employee e")
List<Employee> findAllEmployees();

@Query("""
 SELECT e FROM Employee e
 WHERE e.name = :name
""")
List<Employee> findByEmployeeName(@Param("name") String name);
```

### 6. Named vs Positional Parameters

``` text
// Named parameter - preferred for readability
WHERE e.name = :name AND e.salary > :salary

// Positional parameters
WHERE e.name = ?1 AND e.salary > ?2
```

Named parameters are easier to understand and maintain, especially when a query contains several inputs.

### 7. Operators and Conditions

  Feature      JPQL Example
  ------------ -------------------------------------
  AND          e.name = :name AND e.active = true
  OR           e.name = :name OR e.email = :email
  Comparison   e.salary \>= :salary
  BETWEEN      e.salary BETWEEN :min AND :max
  IN           e.id IN :ids
  NULL         e.email IS NULL
  NOT NULL     e.email IS NOT NULL
  LIKE         e.name LIKE CONCAT('%', :name, '%')

### 8. LIKE and Case-Insensitive Search

``` text
@Query("""
 SELECT e FROM Employee e
 WHERE LOWER(e.name)
 LIKE LOWER(CONCAT('%', :name, '%'))
""")
List<Employee> searchByName(String name);
```

### 9. Sorting with ORDER BY

``` text
@Query("""
 SELECT e FROM Employee e
 ORDER BY e.salary DESC
""")
List<Employee> findEmployeesBySalary();
```

### 10. Aggregate Functions

-   COUNT() -- count records

-   SUM() -- total values

-   AVG() -- average

-   MIN() -- minimum

-   MAX() -- maximum

``` text
@Query("SELECT COUNT(e) FROM Employee e")
long countEmployees();

@Query("SELECT MAX(e.salary) FROM Employee e")
BigDecimal findMaximumSalary();

@Query("SELECT AVG(e.salary) FROM Employee e")
Double findAverageSalary();
```

### 11. GROUP BY and HAVING

``` text
@Query("""
 SELECT e.department.name, COUNT(e)
 FROM Employee e
 GROUP BY e.department.name
 HAVING COUNT(e) > :count
""")
List<Object[]> findLargeDepartments(long count);
```

GROUP BY creates groups; HAVING filters the grouped results. For production APIs, DTO/interface projections are usually clearer than exposing Object\[\].

### 12. JPQL JOIN

JPQL joins are based on mapped entity relationships.

``` text
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "department_id")
private Department department;
```

``` text
@Query("""
 SELECT e
 FROM Employee e
 JOIN e.department d
 WHERE d.name = :departmentName
""")
List<Employee> findByDepartmentName(String departmentName);
```

### 13. LEFT JOIN

``` text
@Query("""
 SELECT d
 FROM Department d
 LEFT JOIN d.employees e
""")
List<Department> findDepartments();
```

A LEFT JOIN can preserve parent rows even when no matching child exists.

### 14. JOIN FETCH and the N+1 Problem

JOIN FETCH tells the provider to initialize the association as part of this query. It is one of the most important JPQL tools for controlling fetching.

``` text
@Query("""
 SELECT DISTINCT d
 FROM Department d
 LEFT JOIN FETCH d.employees
""")
List<Department> findAllWithEmployees();
```

Without fetch join: 1 Department query + N Employee queries = N+1

With an appropriate fetch join: Department + required association fetched by the query

Caution: fetching a to-many collection multiplies SQL rows and can complicate pagination. Do not blindly fetch every association.

### 15. DTO Projection

``` text
public record EmployeeSummaryDto(
    String name,
    String email
) {}

@Query("""
 SELECT new com.example.dto.EmployeeSummaryDto(
     e.name, e.email
 )
 FROM Employee e
""")
List<EmployeeSummaryDto> findEmployeeSummary();
```

DTO projections are useful for read-only endpoints that need only selected values.

### 16. JPQL UPDATE Queries

``` text
@Modifying
@Transactional
@Query("""
 UPDATE Employee e
 SET e.salary = :salary
 WHERE e.id = :id
""")
int updateSalary(Long id, BigDecimal salary);
```

-   @Query defines the JPQL.

-   @Modifying marks the repository query as a modifying operation.

-   A transaction is required; service-layer transaction boundaries are often preferred.

-   The int return value normally indicates the number of affected rows.

### 17. JPQL DELETE Queries

``` text
@Modifying
@Transactional
@Query("""
 DELETE FROM Employee e
 WHERE e.email = :email
""")
int deleteEmployeeByEmail(String email);
```

Bulk JPQL UPDATE/DELETE bypass normal per-entity dirty checking. Managed entities already in the persistence context can therefore become stale; persistence-context handling matters.

### 18. JPQL vs Derived Query vs Native SQL

  Requirement                            Recommended
  -------------------------------------- ---------------
  Simple findByEmail/findByName          Derived query
  Simple exists/count conditions         Derived query
  Complex readable conditions            JPQL
  Relationship joins                     JPQL
  JOIN FETCH / N+1 optimization          JPQL
  GROUP BY / HAVING                      JPQL
  DTO constructor projection             JPQL
  Bulk UPDATE / DELETE                   JPQL
  Database-specific functions/features   Native SQL

### 19. Execution Flow

``` text
Repository @Query
      |
      v
     JPQL
      |
      v
JPA Provider / Hibernate
      |
      v
Generated SQL
      |
      v
Database
      |
      v
Result
      |
      v
Entity / DTO / Scalar
```

### 20. Best Practices

-   Use derived queries for simple requirements.

-   Move to JPQL when it makes a complex query clearer.

-   Use entity and Java field names in JPQL, not table/column names.

-   Prefer named parameters for readability.

-   Keep associations lazy by default where appropriate and fetch intentionally.

-   Use JOIN FETCH only for relationships needed by that use case.

-   Be careful combining to-many fetch joins with pagination.

-   Use DTO projections for focused read APIs.

-   Keep business transaction boundaries in the service layer when practical.

-   Use native SQL only when JPQL is insufficient or DB-specific behavior is required.

### 21. Common Mistakes

-   Writing the database table name instead of the entity name.

-   Writing database column names instead of entity fields.

-   Forgetting @Modifying for UPDATE/DELETE queries.

-   Executing modifying queries without an appropriate transaction.

-   Using '= null' instead of 'IS NULL'.

-   Using JPQL for trivial queries that are clearer as derived methods.

-   Using fetch joins everywhere and loading unnecessary data.

-   Ignoring persistence-context staleness after bulk update/delete.

### 22. Interview Questions and Answers

Q: What is JPQL?

A: JPA's object-oriented query language for querying entities and their attributes.

Q: JPQL vs SQL?

A: JPQL targets entity models; SQL targets database tables and columns.

Q: Why JPQL if Spring Data has derived queries?

A: For clearer complex conditions, joins, fetch joins, aggregations, projections, and bulk modifications.

Q: What does @Query do?

A: Defines a custom repository query, JPQL by default unless nativeQuery=true is specified.

Q: What is a named parameter?

A: A query placeholder such as :email mapped to a method parameter.

Q: What is JOIN FETCH?

A: A JPQL fetch join that initializes a mapped association as part of the query.

Q: Can JPQL help with N+1?

A: Yes. Appropriate fetch joins can load required relationships without one extra select per parent.

Q: Why @Modifying?

A: Spring Data needs it to treat a custom @Query as an UPDATE/DELETE modifying operation.

Q: Can JPQL use table names?

A: Normally no; JPQL references entity names and mapped attributes.

Q: When should native SQL be used?

A: When DB-specific SQL/features or queries not suitably expressible in JPQL are required.

Q: What does HAVING do?

A: Filters grouped results after GROUP BY.

Q: Why can bulk JPQL updates be tricky?

A: They bypass normal managed-entity dirty checking, so existing persistence-context state can become stale.

### 23. Quick Revision Sheet

``` text
Simple query       -> Derived method
Custom/complex query -> @Query + JPQL
DB-specific query    -> @Query(nativeQuery = true)

JPQL uses:
Entity name          -> Employee
Entity field         -> e.email
Relationship         -> e.department

Important:
SELECT / WHERE / LIKE / BETWEEN / IN
ORDER BY
COUNT / SUM / AVG / MIN / MAX
GROUP BY / HAVING
JOIN / LEFT JOIN / JOIN FETCH
DTO projection
UPDATE / DELETE + @Modifying
```

### 24. Key Takeaway

JPQL does not replace derived queries. Use the simplest readable tool: derived queries for straightforward lookups, JPQL when explicit object-oriented querying gives better control and readability, and native SQL for genuine database-specific needs.

------------------------------------------------------------------------

## Part 3 -- Native SQL and Employee--Department Queries

### 1. Learning Objectives

-   Understand the Employee--Department relational model.

-   Create a Many-to-One relationship from Employee to Department.

-   Understand the purpose of @Query and nativeQuery = true.

-   Write native SQL using named parameters such as :email and :departmentId.

-   Write native SQL using positional parameters such as ?1 and ?2.

-   Use JOIN queries to filter employees using department information.

-   Understand when named parameters are preferable to positional parameters.

-   Test repository queries through service and REST controller layers.

### 2. Use Case

We will build a small Company application. A company contains multiple departments, and each employee belongs to one department. Therefore, from the Employee side the relationship is Many-to-One.

  ----------------------------------------------------------------------------------------------------------------------------------------------------
  DEPARTMENT EMPLOYEE ------------------ ----------------------- id (PK) id (PK) name name email 1 ----------------\< MANY salary department_id (FK)
  ----------------------------------------------------------------------------------------------------------------------------------------------------

  ----------------------------------------------------------------------------------------------------------------------------------------------------

### 3. Database Design

#### 3.1 Create Database and Tables

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  CREATE DATABASE companydb; USE companydb; CREATE TABLE department ( id BIGINT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100) NOT NULL ); CREATE TABLE employee ( id BIGINT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100) NOT NULL, email VARCHAR(150) NOT NULL UNIQUE, salary DOUBLE, department_id BIGINT, CONSTRAINT fk_employee_department FOREIGN KEY (department_id) REFERENCES department(id) );
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 3.2 Sample Data

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  INSERT INTO department(name) VALUES ('IT'), ('HR'), ('Finance'); INSERT INTO employee(name, email, salary, department_id) VALUES ('Anand', 'anand@gmail.com', 75000, 1), ('Ravi', 'ravi@gmail.com', 65000, 1), ('Priya', 'priya@gmail.com', 55000, 2), ('Kiran', 'kiran@gmail.com', 85000, 3), ('Sneha', 'sneha@gmail.com', 60000, 2);
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 4. Entity Mapping

#### 4.1 Department Entity

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Entity @Table(name = "department") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder public class Department { @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id; private String name; }
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 4.2 Employee Entity

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Entity @Table(name = "employee") @Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder public class Employee { @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id; private String name; private String email; private Double salary; @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "department_id") private Department department; }
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 4.3 Annotation Explanation

  -------------------------------------------------------------------------------------------------------
  Annotation                          Purpose
  ----------------------------------- -------------------------------------------------------------------
  @Entity                             Marks the Java class as a JPA entity.

  @Table                              Maps the entity to the specified database table.

  @Id                                 Defines the primary-key field.

  @GeneratedValue                     Lets the database generate the identifier.

  @ManyToOne                          Many employees can reference one department.

  fetch = LAZY                        Department data is loaded when required instead of automatically.

  @JoinColumn                         Maps Employee.department to employee.department_id.
  -------------------------------------------------------------------------------------------------------

### 5. What is @Query?

Spring Data JPA can generate many queries from repository method names. When a query is too complex, needs a JOIN, needs database-specific SQL, or should be written explicitly, we can use the @Query annotation.

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = "SELECT \* FROM employee WHERE email = :email", nativeQuery = true ) Optional`<Employee>`{=html} findEmployeeByEmail(@Param("email") String email);
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------

-   value contains the query.

-   nativeQuery = true tells Spring Data JPA that the query is native database SQL.

-   Without nativeQuery = true, @Query normally represents JPQL/HQL-style entity queries.

-   The returned columns must be mappable to the Employee entity when Employee is the return type.

### 6. Named Parameters

A named parameter uses a meaningful name prefixed with a colon. Examples are :email, :departmentId and :minSalary. The repository method parameter is associated with the query parameter using @Param.

#### 6.1 Find Employee by Email

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT \* FROM employee WHERE email = :email """, nativeQuery = true ) Optional`<Employee>`{=html} findEmployeeByEmail( @Param("email") String email );
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Parameter mapping: :email ← @Param("email") String email

#### 6.2 Multiple Named Parameters

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT \* FROM employee WHERE department_id = :departmentId AND salary \>= :minSalary """, nativeQuery = true ) List`<Employee>`{=html} findEmployeesByDepartmentAndSalary( @Param("departmentId") Long departmentId, @Param("minSalary") Double minSalary );
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

This query returns employees from a particular department whose salary is greater than or equal to the supplied minimum salary.

### 7. Positional Parameters

A positional parameter identifies a method argument by its position. ?1 refers to the first method argument, ?2 to the second, and so on.

#### 7.1 Find Employee by Email

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT \* FROM employee WHERE email = ?1 """, nativeQuery = true ) Optional`<Employee>`{=html} findEmployeeByEmailPosition(String email);
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 7.2 Multiple Positional Parameters

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT \* FROM employee WHERE department_id = ?1 AND salary \>= ?2 """, nativeQuery = true ) List`<Employee>`{=html} findEmployeesByDepartmentAndSalaryPosition( Long departmentId, Double minSalary );
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ?1 -\> departmentId ?2 -\> minSalary
  --------------------------------------

The order is important. If method parameters are reordered, the positional references in the query must still point to the intended arguments.

### 8. Native JOIN Queries

department.name is stored in the department table, so filtering employees by department name requires joining employee and department.

#### 8.1 JOIN Using Named Parameter

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = :departmentName """, nativeQuery = true ) List`<Employee>`{=html} findByDepartmentName( @Param("departmentName") String departmentName );
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 8.2 JOIN Using Positional Parameter

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = ?1 """, nativeQuery = true ) List`<Employee>`{=html} findByDepartmentNamePosition( String departmentName );
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 9. Complex Search Query

#### 9.1 Named Parameters

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = :departmentName AND e.salary \>= :salary AND e.name LIKE CONCAT('%', :employeeName, '%') """, nativeQuery = true ) List`<Employee>`{=html} searchEmployees( @Param("departmentName") String departmentName, @Param("salary") Double salary, @Param("employeeName") String employeeName );
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### 9.2 Positional Parameters

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Query( value = """ SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = ?1 AND e.salary \>= ?2 AND e.name LIKE CONCAT('%', ?3, '%') """, nativeQuery = true ) List`<Employee>`{=html} searchEmployeesUsingPosition( String departmentName, Double salary, String employeeName );
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 10. Complete EmployeeRepository

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Repository public interface EmployeeRepository extends JpaRepository\<Employee, Long\> { @Query(value = "SELECT \* FROM employee WHERE email = :email", nativeQuery = true) Optional`<Employee>`{=html} findEmployeeByEmail(@Param("email") String email); @Query(value = "SELECT \* FROM employee WHERE email = ?1", nativeQuery = true) Optional`<Employee>`{=html} findEmployeeByEmailPosition(String email); @Query(value = """ SELECT \* FROM employee WHERE department_id = :departmentId AND salary \>= :minSalary """, nativeQuery = true) List`<Employee>`{=html} findEmployeesByDepartmentAndSalary( @Param("departmentId") Long departmentId, @Param("minSalary") Double minSalary); @Query(value = """ SELECT \* FROM employee WHERE department_id = ?1 AND salary \>= ?2 """, nativeQuery = true) List`<Employee>`{=html} findEmployeesByDepartmentAndSalaryPosition( Long departmentId, Double minSalary); @Query(value =""" SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = :departmentName """, nativeQuery = true) List`<Employee>`{=html} findByDepartmentName( @Param("departmentName") String departmentName); @Query(value = """ SELECT e.\* FROM employee e JOIN department d ON e.department_id = d.id WHERE d.name = ?1 """, nativeQuery = true) List`<Employee>`{=html} findByDepartmentNamePosition(String departmentName); }
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 11. Service Layer Example

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @Service @RequiredArgsConstructor public class EmployeeService { private final EmployeeRepository employeeRepository; public Employee getByEmail(String email) { return employeeRepository.findEmployeeByEmail(email) .orElseThrow(() -\> new RuntimeException("Employee not found:" + email)); } public List`<Employee>`{=html} getByDepartmentAndSalary( Long departmentId, Double minSalary) { return employeeRepository .findEmployeesByDepartmentAndSalary( departmentId, minSalary); } public List`<Employee>`{=html} getByDepartmentName(String departmentName) { return employeeRepository.findByDepartmentName(departmentName); } }
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 12. Controller Layer Example

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @RestController @RequestMapping("/api/employees") @RequiredArgsConstructor public class EmployeeController { private final EmployeeService employeeService; @GetMapping("/email") public Employee getByEmail(@RequestParam String email) { return employeeService.getByEmail(email); } @GetMapping("/department/{departmentId}") public List`<Employee>`{=html} getByDepartmentAndSalary( @PathVariable Long departmentId, @RequestParam Double minSalary) { return employeeService .getByDepartmentAndSalary(departmentId, minSalary); } @GetMapping("/department-name/{name}") public List`<Employee>`{=html} getByDepartmentName( @PathVariable String name) { return employeeService.getByDepartmentName(name); } }
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 13. API Testing Examples

  ---------------------------------------------------------------------------------------------------
  Purpose                       Method                  Endpoint
  ----------------------------- ----------------------- ---------------------------------------------
  Find by email                 GET                     /api/employees/email?email=anand@gmail.com

  Department + minimum salary   GET                     /api/employees/department/1?minSalary=60000

  Find by department name       GET                     /api/employees/department-name/IT
  ---------------------------------------------------------------------------------------------------

### 14. Named vs Positional Parameters

  --------------------------------------------------------------------------------------------
  Point                   Named Parameter          Positional Parameter
  ----------------------- ------------------------ -------------------------------------------
  Syntax                  :email                   ?1

  Binding                 @Param("email")          Method argument position

  Readability             High                     Lower for large queries

  Refactoring             Usually easier           Order requires attention

  Best use                Medium/complex queries   Small/simple queries

  Recommendation          Preferred for clarity    Useful to understand and for simple cases
  --------------------------------------------------------------------------------------------

### 15. Native SQL vs JPQL

  -----------------------------------------------------------------------------------------------
  Feature                      JPQL                             Native SQL
  ---------------------------- -------------------------------- ---------------------------------
  Works with                   Entity/class and field names     Database table and column names

  Example                      SELECT e FROM Employee e         SELECT \* FROM employee

  Portability                  Generally database independent   Can depend on database syntax

  Database-specific features   Limited                          Full database SQL capabilities

  nativeQuery flag             false/default                    true
  -----------------------------------------------------------------------------------------------

### 16. Important Clarification for Students

Named and positional parameters are parameter-binding techniques. Native SQL and JPQL describe the query language being used. Therefore, named/positional parameters are not the same thing as native SQL. Both parameter styles can also be used with JPQL.

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  JPQL + Named: @Query("SELECT e FROM Employee e WHERE e.email = :email") JPQL + Positional: @Query("SELECT e FROM Employee e WHERE e.email = ?1") Native SQL + Named: @Query(value = "SELECT \* FROM employee WHERE email = :email", nativeQuery = true) Native SQL + Positional: @Query(value = "SELECT \* FROM employee WHERE email = ?1", nativeQuery = true)
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 17. When Should We Use Native SQL?

-   When an existing complex SQL query must be reused.

-   When database-specific functions or features are required.

-   When complex joins, CTEs, window functions, or optimized database queries are easier to express in SQL.

-   When performance tuning requires precise control over SQL.

-   When querying legacy schemas that do not map conveniently to JPQL.

For normal entity-oriented CRUD and portable business queries, derived queries or JPQL are often easier to maintain. Native SQL should be used when it provides a clear benefit.

### 18. Common Mistakes

-   Using table names in JPQL. JPQL expects entity names, while native SQL expects database table names.

-   Forgetting nativeQuery = true when writing database SQL inside @Query.

-   Using :email in SQL but @Param("employeeEmail") in the method. The names must correspond.

-   Using ?1 and ?2 incorrectly after changing the repository method parameter order.

-   Returning Employee while selecting columns that cannot be mapped correctly to Employee.

-   Using SELECT \* in production queries when only a projection or subset of columns is required.

-   Using native SQL unnecessarily for a query that can be expressed cleanly as a derived query or JPQL.

### 19. Recommended Classroom Demonstration

-   Create department and employee tables and insert sample data.

-   Show the Many-to-One relationship and department_id foreign key.

-   Start with a simple derived query such as findByEmail.

-   Rewrite it using @Query with JPQL.

-   Rewrite it using native SQL.

-   Show :email as a named parameter.

-   Change the same query to ?1 to demonstrate a positional parameter.

-   Add departmentId and salary to show why named parameters are easier to read.

-   Introduce the JOIN query for department name.

-   Test each query from Postman or Swagger and inspect SQL logs.

### 20. Interview Questions & Answers

Q: What is a native query in Spring Data JPA?

A: A query written using the database's SQL syntax and executed with nativeQuery = true.

Q: What is a named parameter?

A: A parameter referenced by a meaningful name such as :email and commonly bound using @Param.

Q: What is a positional parameter?

A: A parameter referenced by its position, such as ?1 for the first method argument.

Q: Which is preferable: named or positional?

A: Named parameters are generally preferable for readability and maintainability, especially when a query has several parameters.

Q: Can named parameters be used only with native SQL?

A: No. Named parameters can also be used in JPQL.

Q: What is the difference between JPQL and native SQL?

A: JPQL works with entities and entity fields; native SQL works directly with database tables and columns.

Q: Why use @Query when derived query methods exist?

A: @Query is useful when method-name derivation becomes difficult, when explicit joins or custom logic are needed, or when native SQL is required.

### 21. Quick Revision

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Named parameter: WHERE email = :email Positional parameter: WHERE email = ?1 Native SQL: @Query(value = "SELECT \* FROM employee ...", nativeQuery = true) JPQL: @Query("SELECT e FROM Employee e ...") Employee -\> @ManyToOne -\> Department employee.department_id -\> department.id
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Key takeaway: prefer named parameters for clarity in most custom queries, understand positional parameters for simple cases and existing codebases, and choose native SQL only when direct SQL provides a meaningful advantage.

------------------------------------------------------------------------

## Consolidated revision guide

| Requirement \| Approach \|

| --- \| --- \|

| Standard CRUD \| JpaRepository built-in methods \|

| Simple filters \| Derived queries \|

| Explicit entity joins, aggregation, projections \| JPQL \|

| Database-specific SQL \| Native queries \|

| Dynamic filters \| Specification / Criteria API \|

## Sources

-   Spring_Data_JPA_Repository_Methods_Detailed_Notes(1).docx

-   JPQL_Detailed_Notes_Spring_Data_JPA(1).docx

-   Employee_Department_Native_SQL_Named_Positional_Queries_Notes(1).docx

# Spring & Spring Boot: Zero se AI Tak (Complete Backend Roadmap)

---

## Table of Contents

1. [Introduction to Spring](#1-introduction-to-spring)
2. [Java & Backend Basics](#2-java--backend-basics-prerequisites)
3. [Core Spring Framework](#3-core-spring-framework)
4. [Spring MVC](#4-spring-mvc)
5. [Spring Boot Fundamentals](#5-spring-boot-fundamentals)
6. [Spring Boot se REST APIs banana](#6-spring-boot-se-rest-apis-banana)

---

## 1. Introduction to Spring

### Spring kya hai?

Spring ek **Java-based framework** hai jo enterprise applications banane ke liye use hota hai. Isko samjho ek toolbox ki tarah - jisme saari zaruri cheezein already available hain jo ek professional backend application banane ke liye chahiye.

**Simple Analogy:** Jaise IKEA furniture ke saath saare parts, screws aur instructions milte hain, waise hi Spring framework mein saari dependencies, configurations aur ready-made solutions milte hain.

### Spring kyun banaya gaya?

2003 mein **Rod Johnson** ne Spring banaya because us time Java EE (Enterprise Edition) bahut complex thi:

- Configuration files bahut bade hote the
- Testing mushkil thi
- Boilerplate code bahut zyada likhna padta tha
- Tight coupling ki problem thi

Spring ne in sab problems ko solve kiya by providing:
- **Lightweight container**
- **Loose coupling through Dependency Injection**
- **Easy testing**
- **Modular architecture**

### Spring kis problem ko solve karta hai?

| Problem | Spring ka Solution |
|---------|-------------------|
| Complex configuration | Annotation-based config |
| Tight coupling | Dependency Injection |
| Difficult testing | Mock objects support |
| Boilerplate code | Templates (JdbcTemplate, RestTemplate) |
| Transaction management | Declarative transactions (@Transactional) |

### Industry mein Spring ka use kahan hota hai?

- **Banking Applications** - Transaction management
- **E-commerce Platforms** - Scalable microservices
- **Healthcare Systems** - Secure data handling
- **Fintech** - Real-time processing
- **Enterprise Applications** - Large scale systems

Companies using Spring: Netflix, Amazon, Alibaba, LinkedIn, etc.

---

## 2. Java & Backend Basics (Prerequisites)

### Spring ke liye kaunsi Java knowledge chahiye

**Must Know:**
- OOPs Concepts (Classes, Objects, Inheritance, Polymorphism)
- Interfaces aur Abstract Classes
- Collections Framework (List, Map, Set)
- Exception Handling
- Generics basics
- Lambda expressions aur Streams (Java 8+)
- Annotations ka concept

**Good to Know:**
- Multithreading basics
- JDBC fundamentals
- File I/O

### Maven vs Gradle (simple terms)

Dono **build tools** hain jo project dependencies manage karte hain.

**Maven:**
```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.2.0</version>
</dependency>
```

**Gradle:**
```groovy
// build.gradle
implementation 'org.springframework.boot:spring-boot-starter-web:3.2.0'
```

| Feature | Maven | Gradle |
|---------|-------|--------|
| Config file | pom.xml | build.gradle |
| Language | XML | Groovy/Kotlin |
| Speed | Slower | Faster (incremental builds) |
| Learning curve | Easier | Steeper |

**Recommendation:** Beginners ke liye Maven start karo, phir Gradle seekho.

### Backend framework kya hota hai?

Backend framework ek **pre-built structure** hai jo common tasks handle karta hai:
- Request handling
- Database operations
- Security
- Caching
- Session management

**Real-life example:** Jaise restaurant mein kitchen already setup hoti hai (stove, utensils, etc.), waise hi framework mein saari basic cheezein ready hoti hain. Chef (developer) sirf recipe (business logic) likhta hai.

### Client-Server Model

```
+----------+          HTTP Request           +----------+
|  CLIENT  |  --------------------------->   |  SERVER  |
| (Browser)|                                 | (Spring) |
|          |  <---------------------------   |          |
+----------+          HTTP Response          +----------+
```

- **Client:** Jo request bhejta hai (Browser, Mobile App)
- **Server:** Jo request process karke response deta hai (Spring Application)
- **Protocol:** HTTP/HTTPS

### HTTP & REST basics

**HTTP Methods:**

| Method | Purpose | Example |
|--------|---------|---------|
| GET | Data retrieve karna | Get all users |
| POST | New data create karna | Create new user |
| PUT | Existing data update karna | Update user details |
| DELETE | Data delete karna | Delete user |
| PATCH | Partial update | Update only email |

**REST (Representational State Transfer):**

REST ek architectural style hai APIs banane ke liye:

```
GET    /api/users          -> Saare users lao
GET    /api/users/1        -> User with id=1 lao
POST   /api/users          -> New user create karo
PUT    /api/users/1        -> User 1 update karo
DELETE /api/users/1        -> User 1 delete karo
```

**HTTP Status Codes:**
- 200: OK (Success)
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 404: Not Found
- 500: Internal Server Error

---

## 3. Core Spring Framework

### Inversion of Control (IoC) simple explanation

**Traditional Way (Tight Coupling):**
```java
public class Car {
    private Engine engine = new PetrolEngine(); // Car khud engine create karta hai
}
```

**IoC Way (Loose Coupling):**
```java
public class Car {
    private Engine engine; // Koi aur engine dega
    
    public Car(Engine engine) {
        this.engine = engine; // Engine bahar se aa raha hai
    }
}
```

**Real-life Analogy:** 
- Traditional: Tum khud khana banate ho (dependency khud create karte ho)
- IoC: Swiggy se order karte ho (dependency bahar se aati hai)

### Dependency Injection (DI) with real-life example

DI basically IoC ka implementation hai. 3 types hote hain:

**1. Constructor Injection (Recommended):**
```java
@Service
public class OrderService {
    private final PaymentService paymentService;
    
    @Autowired
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**2. Setter Injection:**
```java
@Service
public class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public void setPaymentService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

**3. Field Injection (Not recommended for production):**
```java
@Service
public class OrderService {
    @Autowired
    private PaymentService paymentService;
}
```

### Spring Container kya hota hai?

Spring Container (ApplicationContext) ek **factory** hai jo:
- Beans create karta hai
- Beans ko manage karta hai
- Dependencies inject karta hai
- Bean lifecycle handle karta hai

```java
// Container create karna
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// Bean lena container se
UserService userService = context.getBean(UserService.class);
```

### Bean lifecycle (step-by-step)

```
1. Bean Definition Load
        |
        v
2. Bean Instantiation (Object create)
        |
        v
3. Populate Properties (DI)
        |
        v
4. BeanNameAware, BeanFactoryAware
        |
        v
5. @PostConstruct / InitializingBean
        |
        v
6. Bean Ready to Use
        |
        v
7. @PreDestroy / DisposableBean
        |
        v
8. Bean Destroyed
```

**Lifecycle Hooks:**
```java
@Component
public class MyBean {
    
    @PostConstruct
    public void init() {
        System.out.println("Bean initialized!");
    }
    
    @PreDestroy
    public void destroy() {
        System.out.println("Bean destroyed!");
    }
}
```

### XML vs Annotation configuration

**XML Configuration (Old way):**
```xml
<beans>
    <bean id="userService" class="com.example.UserService">
        <property name="userRepository" ref="userRepository"/>
    </bean>
    <bean id="userRepository" class="com.example.UserRepository"/>
</beans>
```

**Annotation Configuration (Modern way):**
```java
@Configuration
public class AppConfig {
    
    @Bean
    public UserService userService(UserRepository userRepository) {
        return new UserService(userRepository);
    }
    
    @Bean
    public UserRepository userRepository() {
        return new UserRepository();
    }
}
```

**Component Scanning (Even simpler):**
```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {
}
```

### @Component, @Service, @Repository

Ye sab **stereotype annotations** hain jo classes ko Spring beans banate hain:

```java
@Component  // Generic component
public class Utils { }

@Service    // Business logic layer
public class UserService { }

@Repository // Data access layer
public class UserRepository { }

@Controller // Web layer
public class UserController { }
```

**Note:** Technically @Service aur @Repository internally @Component hi hain, but semantic clarity ke liye alag use karte hain.

### @Autowired ka use

@Autowired Spring ko bolta hai ki dependency automatically inject karo:

```java
@Service
public class OrderService {
    
    private final OrderRepository orderRepository;
    private final EmailService emailService;
    
    @Autowired // Constructor injection
    public OrderService(OrderRepository orderRepository, 
                        EmailService emailService) {
        this.orderRepository = orderRepository;
        this.emailService = emailService;
    }
    
    public void placeOrder(Order order) {
        orderRepository.save(order);
        emailService.sendConfirmation(order);
    }
}
```

---

## 4. Spring MVC

### MVC architecture easy language mein

**M - Model:** Data aur business logic (Java classes, services)
**V - View:** User ko kya dikhega (HTML, JSON, JSP)
**C - Controller:** Request handle karta hai, Model aur View ke beech bridge

```
User Request --> Controller --> Service --> Repository --> Database
                    |
                    v
User Response <-- View <-- Model
```

### DispatcherServlet ka complete flow

DispatcherServlet Spring MVC ka **front controller** hai:

```
1. Client Request
        |
        v
2. DispatcherServlet (receives all requests)
        |
        v
3. HandlerMapping (find correct controller)
        |
        v
4. Controller (process request)
        |
        v
5. Service Layer (business logic)
        |
        v
6. ViewResolver (find correct view)
        |
        v
7. View (render response)
        |
        v
8. Response to Client
```

### Controller kya hota hai?

Controller ek class hai jo HTTP requests handle karti hai:

```java
@Controller
public class HomeController {
    
    @GetMapping("/home")
    public String home(Model model) {
        model.addAttribute("message", "Welcome!");
        return "home"; // returns view name
    }
}

@RestController // For REST APIs (returns JSON directly)
public class UserController {
    
    @GetMapping("/api/users")
    public List<User> getUsers() {
        return userService.getAllUsers();
    }
}
```

### @RequestMapping, @GetMapping, @PostMapping

```java
@RestController
@RequestMapping("/api/products") // Base path
public class ProductController {
    
    @GetMapping // GET /api/products
    public List<Product> getAll() { }
    
    @GetMapping("/{id}") // GET /api/products/1
    public Product getById(@PathVariable Long id) { }
    
    @PostMapping // POST /api/products
    public Product create(@RequestBody Product product) { }
    
    @PutMapping("/{id}") // PUT /api/products/1
    public Product update(@PathVariable Long id, @RequestBody Product product) { }
    
    @DeleteMapping("/{id}") // DELETE /api/products/1
    public void delete(@PathVariable Long id) { }
}
```

### Path variables, request params, request body

```java
@RestController
public class DemoController {
    
    // Path Variable: /users/123
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // Request Param: /users?page=1&size=10
    @GetMapping("/users")
    public List<User> getUsers(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return userService.findAll(page, size);
    }
    
    // Request Body: POST with JSON body
    @PostMapping("/users")
    public User createUser(@RequestBody UserDTO userDTO) {
        return userService.create(userDTO);
    }
}
```

### ResponseEntity kya karta hai?

ResponseEntity puri HTTP response control deta hai - body, headers, aur status code:

```java
@RestController
public class UserController {
    
    @GetMapping("/users/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        
        if (user == null) {
            return ResponseEntity.notFound().build(); // 404
        }
        
        return ResponseEntity.ok(user); // 200 with body
    }
    
    @PostMapping("/users")
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User saved = userService.save(user);
        
        return ResponseEntity
                .status(HttpStatus.CREATED) // 201
                .header("Custom-Header", "value")
                .body(saved);
    }
}
```

---

## 5. Spring Boot Fundamentals

### Spring Boot kyun introduce hua?

Spring Boot 2014 mein aaya to solve these problems:

**Spring ki problems:**
- Bahut saari XML/Java configurations
- Dependency version conflicts
- Server setup manually karna padta tha
- Development slow hoti thi

**Spring Boot ka solution:**
- Auto-configuration (zero config)
- Starter dependencies (no version conflicts)
- Embedded server (no external Tomcat)
- Production-ready features out of the box

### Spring vs Spring Boot difference

| Aspect | Spring | Spring Boot |
|--------|--------|-------------|
| Configuration | Manual | Auto-configuration |
| Dependencies | Individual | Starter POMs |
| Server | External (Tomcat) | Embedded |
| Setup time | Hours | Minutes |
| XML config | Required | Optional |
| Deployment | WAR file | JAR file |

**Example - Hello World:**

**Spring (Old way) - Multiple files:**
```xml
<!-- web.xml, dispatcher-servlet.xml, applicationContext.xml needed -->
```

**Spring Boot (Modern way) - Single file:**
```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### Auto-configuration kya hoti hai?

Spring Boot automatically configure karta hai based on:
- Classpath mein kaunsi dependencies hain
- Kaunse beans already defined hain
- application.properties mein kya settings hain

```java
// Agar spring-boot-starter-web dependency hai, toh:
// - Embedded Tomcat auto-configured
// - DispatcherServlet auto-configured
// - Default error handling auto-configured
// - JSON serialization auto-configured
```

**Disable specific auto-config:**
```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
public class Application { }
```

### Starter dependencies ka concept

Starters ek bundle hain related dependencies ka:

```xml
<!-- Instead of adding 10+ dependencies manually -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**Common Starters:**

| Starter | Purpose |
|---------|---------|
| spring-boot-starter-web | REST APIs, MVC |
| spring-boot-starter-data-jpa | Database with JPA |
| spring-boot-starter-security | Authentication, Authorization |
| spring-boot-starter-test | Testing |
| spring-boot-starter-validation | Input validation |

### application.properties vs application.yml

**application.properties:**
```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
logging.level.root=INFO
```

**application.yml:**
```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: password

logging:
  level:
    root: INFO
```

**Note:** YAML zyada readable hai nested properties ke liye.

### Embedded Tomcat server

Spring Boot mein Tomcat built-in aata hai:

```java
// Just run the main method
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        // Tomcat automatically starts on port 8080
    }
}
```

**Change embedded server:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

---

## 6. Spring Boot se REST APIs banana

### Spring Boot project from scratch

**Option 1: Spring Initializr (Recommended)**
1. Go to https://start.spring.io
2. Select: Maven, Java, Spring Boot version
3. Add dependencies: Spring Web, Spring Data JPA, etc.
4. Generate and download

**Option 2: Command line**
```bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa,mysql \
  -d type=maven-project \
  -d javaVersion=17 \
  -o myproject.zip
```

**Project Structure:**
```
src/
  main/
    java/
      com/example/demo/
        DemoApplication.java
        controller/
        service/
        repository/
        model/
        dto/
    resources/
      application.properties
      static/
      templates/
  test/
pom.xml
```

### @RestController ka use

```java
@RestController
@RequestMapping("/api/v1")
public class UserController {
    
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping("/users")
    public List<UserDTO> getAllUsers() {
        return userService.findAll();
    }
    
    @GetMapping("/users/{id}")
    public ResponseEntity<UserDTO> getUserById(@PathVariable Long id) {
        return userService.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping("/users")
    public ResponseEntity<UserDTO> createUser(@Valid @RequestBody CreateUserDTO dto) {
        UserDTO created = userService.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }
}
```

### CRUD APIs banana

**Complete CRUD Example:**

```java
// Entity
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Double price;
    // getters, setters
}

// Repository
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByNameContaining(String name);
}

// Service
@Service
public class ProductService {
    
    private final ProductRepository repository;
    
    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }
    
    public List<Product> findAll() {
        return repository.findAll();
    }
    
    public Optional<Product> findById(Long id) {
        return repository.findById(id);
    }
    
    public Product save(Product product) {
        return repository.save(product);
    }
    
    public void delete(Long id) {
        repository.deleteById(id);
    }
}

// Controller
@RestController
@RequestMapping("/api/products")
public class ProductController {
    
    private final ProductService service;
    
    public ProductController(ProductService service) {
        this.service = service;
    }
    
    @GetMapping
    public List<Product> getAll() {
        return service.findAll();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<Product> getById(@PathVariable Long id) {
        return service.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Product create(@RequestBody Product product) {
        return service.save(product);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<Product> update(@PathVariable Long id, 
                                          @RequestBody Product product) {
        return service.findById(id)
                .map(existing -> {
                    product.setId(id);
                    return ResponseEntity.ok(service.save(product));
                })
                .orElse(ResponseEntity.notFound().build());
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

### DTO kya hota hai aur kyun use karte hain

**DTO (Data Transfer Object)** - Client aur Server ke beech data transfer ke liye use hota hai.

**Entity directly expose karne ke problems:**
- Security: Sensitive fields expose ho sakte hain
- Coupling: Frontend aur database tightly coupled
- Performance: Unnecessary data transfer

```java
// Entity (Database representation)
@Entity
public class User {
    @Id
    private Long id;
    private String email;
    private String password; // Sensitive!
    private String name;
    private LocalDateTime createdAt;
}

// Response DTO (What client sees)
public class UserDTO {
    private Long id;
    private String email;
    private String name;
    // NO password field!
}

// Request DTO (What client sends)
public class CreateUserDTO {
    private String email;
    private String password;
    private String name;
}

// Mapper (Manual or use MapStruct)
public class UserMapper {
    public static UserDTO toDTO(User user) {
        UserDTO dto = new UserDTO();
        dto.setId(user.getId());
        dto.setEmail(user.getEmail());
        dto.setName(user.getName());
        return dto;
    }
}
```

### Global Exception Handling (@ControllerAdvice)

```java
// Custom Exception
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}

// Error Response DTO
public class ErrorResponse {
    private int status;
    private String message;
    private LocalDateTime timestamp;
    // constructor, getters
}

// Global Exception Handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(ResourceNotFoundException ex) {
        return new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleValidation(MethodArgumentNotValidException ex) {
        String message = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(e -> e.getField() + ": " + e.getDefaultMessage())
                .collect(Collectors.joining(", "));
        
        return new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            message,
            LocalDateTime.now()
        );
    }
    
    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneric(Exception ex) {
        return new ErrorResponse(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "Internal server error",
            LocalDateTime.now()
        );
    }
}
```

### Validation (@Valid)

```java
// Add dependency
// spring-boot-starter-validation

// DTO with validation
public class CreateUserDTO {
    
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50, message = "Name must be 2-50 characters")
    private String name;
    
    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;
    
    @NotBlank(message = "Password is required")
    @Size(min = 8, message = "Password must be at least 8 characters")
    private String password;
    
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;
}

// Controller
@PostMapping("/users")
public ResponseEntity<UserDTO> createUser(@Valid @RequestBody CreateUserDTO dto) {
    // If validation fails, MethodArgumentNotValidException is thrown
    // GlobalExceptionHandler handles it automatically
    return ResponseEntity.ok(userService.create(dto));
}
```

**Common Validation Annotations:**

| Annotation | Purpose |
|------------|---------|
| @NotNull | Null nahi hona chahiye |
| @NotBlank | Null, empty, whitespace nahi |
| @Size | Min/max length |
| @Email | Valid email format |
| @Min / @Max | Numeric range |
| @Pattern | Regex pattern match |
| @Past / @Future | Date validation |

---

**Continued in Part 2...**
# Spring & Spring Boot: Zero se AI Tak - Part 2

---

## 7. Database Integration

### JPA & Hibernate basics

**JPA (Java Persistence API):** Java ka standard specification for ORM (Object Relational Mapping)

**Hibernate:** JPA ka most popular implementation

**ORM kya karta hai:**
```
Java Object <----> Database Table
   User     <---->    users
```

```java
// Entity = Database table
@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true)
    private String email;
    
    @Column(name = "full_name")
    private String fullName;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<Order> orders;
    
    // getters, setters
}
```

### Entity aur Repository ka role

**Entity:** Database table ka Java representation

**Repository:** Database operations perform karne ka interface

```java
// JpaRepository provides: save, findById, findAll, delete, etc.
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Custom query methods (Spring Data generates SQL automatically)
    Optional<User> findByEmail(String email);
    
    List<User> findByFullNameContaining(String name);
    
    List<User> findByCreatedAtAfter(LocalDateTime date);
    
    // Custom JPQL query
    @Query("SELECT u FROM User u WHERE u.email LIKE %:domain")
    List<User> findByEmailDomain(@Param("domain") String domain);
    
    // Native SQL query
    @Query(value = "SELECT * FROM users WHERE status = 'ACTIVE'", 
           nativeQuery = true)
    List<User> findActiveUsers();
}
```

### MySQL / PostgreSQL integration

**Step 1: Add dependency**
```xml
<!-- MySQL -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- PostgreSQL -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Step 2: Configure application.properties**
```properties
# MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=postgres
spring.datasource.password=password

# Common JPA settings
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

**ddl-auto options:**
- `none`: No schema changes
- `validate`: Only validate schema
- `update`: Update schema (add columns, not delete)
- `create`: Drop and create every time
- `create-drop`: Create on start, drop on stop

### MongoDB with Spring Boot

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/mydb
# OR
spring.data.mongodb.host=localhost
spring.data.mongodb.port=27017
spring.data.mongodb.database=mydb
```

```java
// Document (like Entity for MongoDB)
@Document(collection = "products")
public class Product {
    @Id
    private String id; // MongoDB uses String ObjectId
    private String name;
    private Double price;
    private List<String> tags;
}

// Repository
public interface ProductRepository extends MongoRepository<Product, String> {
    List<Product> findByTagsContaining(String tag);
}
```

### Transactions kya hoti hain?

Transaction ek **unit of work** hai jo ya toh completely execute hogi ya bilkul nahi (ACID properties).

**Real-life example:** Bank transfer - A se B ko paise transfer:
1. A ke account se paise deduct
2. B ke account mein paise add

Dono operations ya complete hone chahiye, ya dono fail hone chahiye.

```java
@Service
public class BankService {
    
    @Autowired
    private AccountRepository accountRepository;
    
    @Transactional // All or nothing
    public void transfer(Long fromId, Long toId, Double amount) {
        Account from = accountRepository.findById(fromId).orElseThrow();
        Account to = accountRepository.findById(toId).orElseThrow();
        
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);
        
        accountRepository.save(from);
        accountRepository.save(to);
        
        // If any exception occurs, both saves will be rolled back
    }
}
```

---

## 8. Spring Security

### Authentication vs Authorization (simple example)

**Authentication:** "Tum kaun ho?" (Who are you?)
- Login with username/password
- Verify identity

**Authorization:** "Tumhe ye karne ki permission hai?" (What can you do?)
- Role-based access (Admin, User)
- Check permissions

**Example:**
- **Authentication:** Office mein ID card dikhao
- **Authorization:** ID card check hone ke baad, kuch rooms mein hi ja sakte ho

### Password encryption (BCrypt)

**NEVER store plain text passwords!**

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}

@Service
public class UserService {
    
    @Autowired
    private PasswordEncoder passwordEncoder;
    
    public User register(RegisterDTO dto) {
        User user = new User();
        user.setEmail(dto.getEmail());
        // Encrypt password before saving
        user.setPassword(passwordEncoder.encode(dto.getPassword()));
        return userRepository.save(user);
    }
    
    public boolean validatePassword(String rawPassword, String encodedPassword) {
        return passwordEncoder.matches(rawPassword, encodedPassword);
    }
}
```

### JWT authentication flow

**JWT (JSON Web Token):** Stateless authentication ke liye use hota hai.

**Flow:**
```
1. User sends credentials (email, password)
           |
           v
2. Server validates credentials
           |
           v
3. Server generates JWT token
           |
           v
4. Token sent to client
           |
           v
5. Client stores token (localStorage/cookie)
           |
           v
6. Client sends token in every request (Authorization header)
           |
           v
7. Server validates token and processes request
```

**JWT Structure:**
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyQGVtYWlsLmNvbSIsImlhdCI6MTY...
     HEADER          .          PAYLOAD              .    SIGNATURE
```

**JWT Implementation:**
```java
@Service
public class JwtService {
    
    private final String SECRET = "your-secret-key-must-be-at-least-256-bits";
    
    public String generateToken(String username) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + 86400000)) // 24 hours
                .signWith(Keys.hmacShaKeyFor(SECRET.getBytes()))
                .compact();
    }
    
    public String extractUsername(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(Keys.hmacShaKeyFor(SECRET.getBytes()))
                .build()
                .parseClaimsJws(token)
                .getBody()
                .getSubject();
    }
    
    public boolean isTokenValid(String token) {
        try {
            Jwts.parserBuilder()
                .setSigningKey(Keys.hmacShaKeyFor(SECRET.getBytes()))
                .build()
                .parseClaimsJws(token);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
}
```

### Role-based access control

```java
@Entity
public class User {
    @Id
    private Long id;
    private String email;
    private String password;
    
    @Enumerated(EnumType.STRING)
    private Role role; // ADMIN, USER, MODERATOR
}

public enum Role {
    USER, ADMIN, MODERATOR
}

// Security Configuration
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/user/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());
        
        return http.build();
    }
}

// Controller level security
@RestController
@RequestMapping("/api/admin")
public class AdminController {
    
    @PreAuthorize("hasRole('ADMIN')")
    @GetMapping("/users")
    public List<User> getAllUsers() {
        return userService.findAll();
    }
    
    @PreAuthorize("hasAuthority('DELETE_USER')")
    @DeleteMapping("/users/{id}")
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

### REST APIs ko secure kaise karein

**Complete Security Setup:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Autowired
    private JwtAuthFilter jwtAuthFilter;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable()) // Disable CSRF for REST APIs
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}

// JWT Filter
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    
    @Autowired
    private JwtService jwtService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) 
            throws ServletException, IOException {
        
        String authHeader = request.getHeader("Authorization");
        
        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            String token = authHeader.substring(7);
            
            if (jwtService.isTokenValid(token)) {
                String username = jwtService.extractUsername(token);
                // Set authentication in SecurityContext
                UsernamePasswordAuthenticationToken auth = 
                    new UsernamePasswordAuthenticationToken(
                        username, null, Collections.emptyList());
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        }
        
        filterChain.doFilter(request, response);
    }
}
```

---

## 9. Microservices with Spring Boot

### Microservices kya hote hain?

Microservices ek **architectural style** hai jahan application ko small, independent services mein divide karte hain.

**Key Characteristics:**
- Har service independently deployable
- Har service ka apna database
- Services communicate via APIs
- Loosely coupled

### Monolith vs Microservices

```
MONOLITH                          MICROSERVICES
+------------------------+        +------+  +------+  +------+
|       Application      |        | User |  |Order |  |Payment|
|  +-----------------+   |        |Service| |Service| |Service|
|  | User Module     |   |        +------+  +------+  +------+
|  | Order Module    |   |            |         |         |
|  | Payment Module  |   |        +------+  +------+  +------+
|  | Inventory Module|   |        |User  |  |Order |  |Payment|
|  +-----------------+   |        |  DB  |  |  DB  |  |  DB   |
|      Single DB         |        +------+  +------+  +------+
+------------------------+
```

| Aspect | Monolith | Microservices |
|--------|----------|---------------|
| Deployment | All at once | Independent |
| Scaling | Scale entire app | Scale specific service |
| Technology | Same tech stack | Different tech per service |
| Failure | One failure affects all | Isolated failures |
| Complexity | Simpler initially | Complex infrastructure |
| Team | Single team | Multiple small teams |

### Spring Cloud overview

Spring Cloud provides tools for building microservices:

| Component | Purpose |
|-----------|---------|
| Eureka | Service Discovery |
| Config Server | Centralized Configuration |
| Zuul/Gateway | API Gateway |
| Ribbon | Client-side Load Balancing |
| Hystrix | Circuit Breaker |
| Sleuth | Distributed Tracing |

### Eureka Server

**Eureka Service Registry:** Services register themselves and discover other services.

**Eureka Server Setup:**
```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```properties
# application.properties
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

**Eureka Client (Microservice):**
```java
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
```

```properties
spring.application.name=user-service
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
```

### API Gateway

Gateway ek **single entry point** hai saari microservices ke liye.

**Benefits:**
- Single entry point
- Authentication/Authorization
- Rate limiting
- Load balancing
- Request routing

```java
@SpringBootApplication
@EnableDiscoveryClient
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```

```yaml
# application.yml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/api/users/**
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**
```

### Services ke beech communication

**1. RestTemplate (Synchronous):**
```java
@Service
public class OrderService {
    
    @Autowired
    private RestTemplate restTemplate;
    
    public UserDTO getUser(Long userId) {
        return restTemplate.getForObject(
            "http://USER-SERVICE/api/users/" + userId,
            UserDTO.class
        );
    }
}

@Configuration
public class Config {
    @Bean
    @LoadBalanced // For service discovery
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

**2. OpenFeign (Declarative):**
```java
@FeignClient(name = "USER-SERVICE")
public interface UserServiceClient {
    
    @GetMapping("/api/users/{id}")
    UserDTO getUser(@PathVariable Long id);
    
    @PostMapping("/api/users")
    UserDTO createUser(@RequestBody CreateUserDTO dto);
}

@Service
public class OrderService {
    
    @Autowired
    private UserServiceClient userClient;
    
    public void processOrder(Order order) {
        UserDTO user = userClient.getUser(order.getUserId());
        // process...
    }
}
```

**3. Message Queue (Asynchronous):**
- RabbitMQ
- Apache Kafka
- Used for event-driven communication

---

## 10. Testing in Spring Boot

### Unit testing kya hoti hai?

Unit testing mein **single unit (method/class)** ko isolation mein test karte hain.

```java
// Service to test
@Service
public class CalculatorService {
    public int add(int a, int b) {
        return a + b;
    }
    
    public int divide(int a, int b) {
        if (b == 0) throw new IllegalArgumentException("Cannot divide by zero");
        return a / b;
    }
}

// Unit Test
class CalculatorServiceTest {
    
    private CalculatorService service = new CalculatorService();
    
    @Test
    void testAdd() {
        assertEquals(5, service.add(2, 3));
        assertEquals(0, service.add(-1, 1));
    }
    
    @Test
    void testDivide() {
        assertEquals(2, service.divide(6, 3));
    }
    
    @Test
    void testDivideByZero() {
        assertThrows(IllegalArgumentException.class, 
            () -> service.divide(5, 0));
    }
}
```

### Integration testing

Integration testing mein **multiple components together** test karte hain.

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private UserRepository userRepository;
    
    @BeforeEach
    void setup() {
        userRepository.deleteAll();
    }
    
    @Test
    void testCreateUser() throws Exception {
        String json = """
            {
                "email": "test@example.com",
                "name": "Test User"
            }
            """;
        
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(json))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.email").value("test@example.com"));
        
        assertEquals(1, userRepository.count());
    }
    
    @Test
    void testGetUser() throws Exception {
        User user = new User();
        user.setEmail("test@example.com");
        userRepository.save(user);
        
        mockMvc.perform(get("/api/users/" + user.getId()))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.email").value("test@example.com"));
    }
}
```

### @SpringBootTest

```java
// Full application context
@SpringBootTest
class FullIntegrationTest {
    @Autowired
    private UserService userService;
    
    @Test
    void test() { }
}

// Only web layer
@WebMvcTest(UserController.class)
class ControllerTest {
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
}

// Only data layer
@DataJpaTest
class RepositoryTest {
    @Autowired
    private UserRepository userRepository;
}
```

### Mockito basics

Mockito se **dependencies mock** kar sakte hain for isolated testing.

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private EmailService emailService;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void testFindById() {
        // Arrange
        User user = new User();
        user.setId(1L);
        user.setEmail("test@example.com");
        
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));
        
        // Act
        Optional<User> result = userService.findById(1L);
        
        // Assert
        assertTrue(result.isPresent());
        assertEquals("test@example.com", result.get().getEmail());
        verify(userRepository).findById(1L);
    }
    
    @Test
    void testRegister() {
        // Arrange
        User user = new User();
        user.setEmail("test@example.com");
        
        when(userRepository.save(any(User.class))).thenReturn(user);
        doNothing().when(emailService).sendWelcomeEmail(anyString());
        
        // Act
        User result = userService.register(user);
        
        // Assert
        assertNotNull(result);
        verify(emailService).sendWelcomeEmail("test@example.com");
    }
}
```

---

## 11. Deployment & Production

### Dev, Test aur Prod profiles

Spring Boot profiles se environment-specific configurations manage karte hain.

**Profile-specific files:**
```
application.properties          # Common/default
application-dev.properties      # Development
application-test.properties     # Testing
application-prod.properties     # Production
```

```properties
# application-dev.properties
server.port=8080
spring.datasource.url=jdbc:h2:mem:devdb
logging.level.root=DEBUG

# application-prod.properties
server.port=80
spring.datasource.url=jdbc:mysql://prod-server:3306/proddb
logging.level.root=WARN
```

**Activate profile:**
```bash
# Command line
java -jar app.jar --spring.profiles.active=prod

# Environment variable
export SPRING_PROFILES_ACTIVE=prod
```

**Code-based profile:**
```java
@Configuration
@Profile("dev")
public class DevConfig {
    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .build();
    }
}

@Configuration
@Profile("prod")
public class ProdConfig {
    @Bean
    public DataSource dataSource() {
        // Production database config
    }
}
```

### Logging basics

```properties
# Logging configuration
logging.level.root=INFO
logging.level.com.myapp=DEBUG
logging.level.org.springframework=WARN

logging.file.name=app.log
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
```

```java
@Service
public class UserService {
    
    private static final Logger log = LoggerFactory.getLogger(UserService.class);
    
    public User findById(Long id) {
        log.debug("Finding user with id: {}", id);
        
        try {
            User user = repository.findById(id).orElseThrow();
            log.info("Found user: {}", user.getEmail());
            return user;
        } catch (Exception e) {
            log.error("Error finding user: {}", e.getMessage(), e);
            throw e;
        }
    }
}
```

### Docker ke saath Spring Boot

**Dockerfile:**
```dockerfile
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Build aur Run:**
```bash
# Build JAR
mvn clean package -DskipTests

# Build Docker image
docker build -t myapp:1.0 .

# Run container
docker run -p 8080:8080 myapp:1.0

# With environment variables
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://host:3306/db \
  myapp:1.0
```

**Docker Compose:**
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/mydb
    depends_on:
      - db
  
  db:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_DATABASE=mydb
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

### CI/CD ka introduction

**CI/CD Pipeline Stages:**
```
Code Push --> Build --> Test --> Package --> Deploy
```

**GitHub Actions Example (.github/workflows/ci.yml):**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Build with Maven
      run: mvn clean package
    
    - name: Run Tests
      run: mvn test
    
    - name: Build Docker Image
      run: docker build -t myapp:${{ github.sha }} .
    
    - name: Push to Docker Hub
      run: |
        docker login -u ${{ secrets.DOCKER_USERNAME }} -p ${{ secrets.DOCKER_PASSWORD }}
        docker push myapp:${{ github.sha }}
```

### Cloud deployment overview

**Popular cloud options:**

| Platform | Description |
|----------|-------------|
| AWS (EC2, ECS, EKS) | Most popular, extensive services |
| Azure (App Service, AKS) | Microsoft ecosystem |
| GCP (GKE, Cloud Run) | Google's cloud platform |
| Heroku | Simple PaaS, easy deployment |
| Railway/Render | Modern alternatives, free tier |

**AWS Basic Deployment (EC2):**
```bash
# 1. SSH into EC2
ssh -i key.pem ec2-user@your-ec2-ip

# 2. Install Java
sudo yum install java-17-amazon-corretto

# 3. Copy JAR file
scp -i key.pem target/app.jar ec2-user@your-ec2-ip:/home/ec2-user/

# 4. Run application
nohup java -jar app.jar --spring.profiles.active=prod &
```

---

**Continued in Part 3 (AI Section)...**
# Spring & Spring Boot: Zero se AI Tak - Part 3 (AI Section)

---

## 12. AI Basics for Backend Developers

### AI kya hota hai?

**Artificial Intelligence (AI):** Machines ko human-like intelligence dena - learning, reasoning, problem-solving.

**Backend Developer ke liye AI:**
- AI models ko integrate karna
- APIs expose karna
- Data processing pipelines banana
- Scalable AI-powered services build karna

### Machine Learning vs Deep Learning vs Generative AI

```
+------------------+------------------+------------------+
|       ML         |       DL         |    Generative AI |
+------------------+------------------+------------------+
| Algorithms learn | Neural networks  | Creates new      |
| from data        | with many layers | content          |
|                  |                  |                  |
| Examples:        | Examples:        | Examples:        |
| - Spam filter    | - Image recog    | - ChatGPT        |
| - Recommendations| - Speech         | - DALL-E         |
| - Fraud detect   | - NLP            | - Midjourney     |
+------------------+------------------+------------------+
```

| Type | Best For | Backend Use |
|------|----------|-------------|
| ML | Structured data, predictions | Recommendation engines |
| DL | Images, audio, complex patterns | Image processing APIs |
| Gen AI | Content creation, chat | Chatbots, content APIs |

### Backend applications mein AI ka use

| Application | AI Use Case |
|-------------|-------------|
| E-commerce | Product recommendations |
| Customer Support | AI Chatbots |
| Content Platform | Content moderation |
| Finance | Fraud detection |
| Healthcare | Diagnosis assistance |
| Search | Semantic search |

---

## 13. Spring Boot ke saath AI Integration

### External AI APIs call karna

**Basic approach:** AI providers ke APIs ko HTTP calls se use karna.

```java
@Configuration
public class AIConfig {
    
    @Value("${openai.api.key}")
    private String apiKey;
    
    @Bean
    public RestTemplate restTemplate() {
        RestTemplate restTemplate = new RestTemplate();
        restTemplate.getInterceptors().add((request, body, execution) -> {
            request.getHeaders().add("Authorization", "Bearer " + apiKey);
            return execution.execute(request, body);
        });
        return restTemplate;
    }
}
```

### RestTemplate vs WebClient

**RestTemplate (Synchronous):**
```java
@Service
public class AIService {
    
    @Autowired
    private RestTemplate restTemplate;
    
    public String callAI(String prompt) {
        String url = "https://api.openai.com/v1/chat/completions";
        
        Map<String, Object> request = Map.of(
            "model", "gpt-3.5-turbo",
            "messages", List.of(
                Map.of("role", "user", "content", prompt)
            )
        );
        
        ResponseEntity<Map> response = restTemplate.postForEntity(
            url, request, Map.class);
        
        return extractContent(response.getBody());
    }
}
```

**WebClient (Asynchronous - Recommended for AI calls):**
```java
@Service
public class AIService {
    
    private final WebClient webClient;
    
    public AIService(@Value("${openai.api.key}") String apiKey) {
        this.webClient = WebClient.builder()
            .baseUrl("https://api.openai.com/v1")
            .defaultHeader("Authorization", "Bearer " + apiKey)
            .defaultHeader("Content-Type", "application/json")
            .build();
    }
    
    public Mono<String> callAIAsync(String prompt) {
        Map<String, Object> body = Map.of(
            "model", "gpt-3.5-turbo",
            "messages", List.of(
                Map.of("role", "user", "content", prompt)
            )
        );
        
        return webClient.post()
            .uri("/chat/completions")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(ChatResponse.class)
            .map(r -> r.getChoices().get(0).getMessage().getContent());
    }
}
```

### OpenAI / LLM APIs ka use

**Complete OpenAI Integration:**

```java
// DTOs
@Data
public class ChatRequest {
    private String model = "gpt-3.5-turbo";
    private List<Message> messages;
    private Double temperature = 0.7;
}

@Data
public class Message {
    private String role;
    private String content;
}

@Data
public class ChatResponse {
    private List<Choice> choices;
}

@Data
public class Choice {
    private Message message;
}

// Service
@Service
public class OpenAIService {
    
    private final WebClient webClient;
    
    public OpenAIService(@Value("${openai.api.key}") String apiKey) {
        this.webClient = WebClient.builder()
            .baseUrl("https://api.openai.com/v1")
            .defaultHeader("Authorization", "Bearer " + apiKey)
            .build();
    }
    
    public String chat(String userMessage) {
        ChatRequest request = new ChatRequest();
        request.setMessages(List.of(
            new Message("system", "You are a helpful assistant."),
            new Message("user", userMessage)
        ));
        
        return webClient.post()
            .uri("/chat/completions")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(ChatResponse.class)
            .block()
            .getChoices().get(0).getMessage().getContent();
    }
    
    public String generateEmbedding(String text) {
        Map<String, Object> body = Map.of(
            "model", "text-embedding-ada-002",
            "input", text
        );
        
        return webClient.post()
            .uri("/embeddings")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(String.class)
            .block();
    }
}

// Controller
@RestController
@RequestMapping("/api/ai")
public class AIController {
    
    @Autowired
    private OpenAIService openAIService;
    
    @PostMapping("/chat")
    public ResponseEntity<Map<String, String>> chat(@RequestBody Map<String, String> request) {
        String response = openAIService.chat(request.get("message"));
        return ResponseEntity.ok(Map.of("response", response));
    }
}
```

### Prompt Engineering basics (backend perspective)

**System prompts:** AI ko context dena

```java
@Service
public class CustomerSupportAI {
    
    private static final String SYSTEM_PROMPT = """
        You are a customer support agent for TechStore.
        
        Guidelines:
        - Be polite and professional
        - If you don't know something, say so
        - For refunds, ask for order ID
        - For technical issues, collect device details
        
        Available actions:
        - Check order status
        - Process refund
        - Create ticket
        """;
    
    public String handleQuery(String customerQuery, String orderHistory) {
        String prompt = """
            Previous order history:
            %s
            
            Customer query: %s
            """.formatted(orderHistory, customerQuery);
        
        return callAI(SYSTEM_PROMPT, prompt);
    }
}
```

**Prompt Templates:**
```java
@Component
public class PromptTemplates {
    
    public String summarize(String text) {
        return "Summarize the following text in 3 bullet points:\n\n" + text;
    }
    
    public String classify(String text, List<String> categories) {
        return """
            Classify the following text into one of these categories: %s
            
            Text: %s
            
            Respond with only the category name.
            """.formatted(String.join(", ", categories), text);
    }
    
    public String extractInfo(String text) {
        return """
            Extract the following information from the text:
            - Name
            - Email
            - Phone
            
            Text: %s
            
            Respond in JSON format.
            """.formatted(text);
    }
}
```

---

## 14. AI-Powered Spring Boot Applications

### AI chatbot backend banana

```java
// Conversation Entity
@Entity
public class Conversation {
    @Id
    @GeneratedValue
    private Long id;
    
    @OneToMany(cascade = CascadeType.ALL, mappedBy = "conversation")
    private List<ChatMessage> messages = new ArrayList<>();
    
    private LocalDateTime createdAt;
}

@Entity
public class ChatMessage {
    @Id
    @GeneratedValue
    private Long id;
    
    private String role; // user or assistant
    private String content;
    
    @ManyToOne
    private Conversation conversation;
    
    private LocalDateTime timestamp;
}

// Service
@Service
public class ChatbotService {
    
    @Autowired
    private OpenAIService aiService;
    
    @Autowired
    private ConversationRepository conversationRepo;
    
    public String chat(Long conversationId, String userMessage) {
        Conversation conversation = conversationRepo.findById(conversationId)
            .orElseGet(() -> {
                Conversation c = new Conversation();
                c.setCreatedAt(LocalDateTime.now());
                return conversationRepo.save(c);
            });
        
        // Add user message
        ChatMessage userMsg = new ChatMessage();
        userMsg.setRole("user");
        userMsg.setContent(userMessage);
        userMsg.setConversation(conversation);
        conversation.getMessages().add(userMsg);
        
        // Build context from history
        List<Map<String, String>> messages = conversation.getMessages().stream()
            .map(m -> Map.of("role", m.getRole(), "content", m.getContent()))
            .collect(Collectors.toList());
        
        // Get AI response
        String response = aiService.chatWithHistory(messages);
        
        // Save AI response
        ChatMessage aiMsg = new ChatMessage();
        aiMsg.setRole("assistant");
        aiMsg.setContent(response);
        aiMsg.setConversation(conversation);
        conversation.getMessages().add(aiMsg);
        
        conversationRepo.save(conversation);
        
        return response;
    }
}

// Controller
@RestController
@RequestMapping("/api/chat")
public class ChatbotController {
    
    @Autowired
    private ChatbotService chatbotService;
    
    @PostMapping
    public ResponseEntity<ChatResponseDTO> chat(@RequestBody ChatRequestDTO request) {
        String response = chatbotService.chat(
            request.getConversationId(),
            request.getMessage()
        );
        return ResponseEntity.ok(new ChatResponseDTO(response));
    }
}
```

### Recommendation system ka flow

```
User Actions --> Collect Data --> Feature Engineering --> ML Model --> Recommendations
     |              |                    |                   |              |
  clicks       store events        extract features      train/serve    return items
  purchases    user-item matrix    embeddings            API call
  views
```

```java
@Service
public class RecommendationService {
    
    @Autowired
    private UserBehaviorRepository behaviorRepo;
    
    @Autowired
    private ProductRepository productRepo;
    
    @Autowired
    private OpenAIService aiService;
    
    public List<Product> getRecommendations(Long userId) {
        // Get user's purchase history
        List<Product> purchasedProducts = behaviorRepo.findPurchasedProducts(userId);
        
        // Create embedding for user preferences
        String userPreferences = purchasedProducts.stream()
            .map(p -> p.getName() + " - " + p.getCategory())
            .collect(Collectors.joining("\n"));
        
        // Use AI to find similar products
        String prompt = """
            Based on these purchased products:
            %s
            
            Recommend 5 similar products from our catalog.
            Consider category, price range, and style.
            """.formatted(userPreferences);
        
        String recommendations = aiService.chat(prompt);
        
        // Parse and return products
        return parseRecommendations(recommendations);
    }
    
    // Semantic search with embeddings
    public List<Product> semanticSearch(String query) {
        float[] queryEmbedding = aiService.getEmbedding(query);
        
        // Find products with similar embeddings (cosine similarity)
        return productRepo.findBySimilarEmbedding(queryEmbedding, 10);
    }
}
```

### Text classification API

```java
@RestController
@RequestMapping("/api/classify")
public class ClassificationController {
    
    @Autowired
    private ClassificationService classificationService;
    
    @PostMapping("/sentiment")
    public ResponseEntity<SentimentResult> analyzeSentiment(@RequestBody TextRequest request) {
        SentimentResult result = classificationService.analyzeSentiment(request.getText());
        return ResponseEntity.ok(result);
    }
    
    @PostMapping("/category")
    public ResponseEntity<CategoryResult> categorize(@RequestBody TextRequest request) {
        CategoryResult result = classificationService.categorize(request.getText());
        return ResponseEntity.ok(result);
    }
}

@Service
public class ClassificationService {
    
    @Autowired
    private OpenAIService aiService;
    
    public SentimentResult analyzeSentiment(String text) {
        String prompt = """
            Analyze the sentiment of this text and respond in JSON:
            {"sentiment": "positive/negative/neutral", "confidence": 0.0-1.0, "explanation": "..."}
            
            Text: %s
            """.formatted(text);
        
        String response = aiService.chat(prompt);
        return parseJSON(response, SentimentResult.class);
    }
    
    public CategoryResult categorize(String text) {
        String prompt = """
            Categorize this support ticket into one of: 
            billing, technical, account, general
            
            Respond in JSON: {"category": "...", "confidence": 0.0-1.0}
            
            Ticket: %s
            """.formatted(text);
        
        String response = aiService.chat(prompt);
        return parseJSON(response, CategoryResult.class);
    }
}
```

### Image processing backend

```java
@RestController
@RequestMapping("/api/images")
public class ImageController {
    
    @Autowired
    private ImageService imageService;
    
    @PostMapping("/analyze")
    public ResponseEntity<ImageAnalysis> analyzeImage(@RequestParam("file") MultipartFile file) {
        ImageAnalysis analysis = imageService.analyze(file);
        return ResponseEntity.ok(analysis);
    }
    
    @PostMapping("/generate")
    public ResponseEntity<byte[]> generateImage(@RequestBody ImageGenerationRequest request) {
        byte[] image = imageService.generate(request.getPrompt());
        return ResponseEntity.ok()
            .contentType(MediaType.IMAGE_PNG)
            .body(image);
    }
}

@Service
public class ImageService {
    
    private final WebClient webClient;
    
    public ImageService(@Value("${openai.api.key}") String apiKey) {
        this.webClient = WebClient.builder()
            .baseUrl("https://api.openai.com/v1")
            .defaultHeader("Authorization", "Bearer " + apiKey)
            .build();
    }
    
    public ImageAnalysis analyze(MultipartFile file) {
        String base64 = Base64.getEncoder().encodeToString(file.getBytes());
        
        Map<String, Object> body = Map.of(
            "model", "gpt-4-vision-preview",
            "messages", List.of(Map.of(
                "role", "user",
                "content", List.of(
                    Map.of("type", "text", "text", "Describe this image in detail"),
                    Map.of("type", "image_url", "image_url", 
                        Map.of("url", "data:image/png;base64," + base64))
                )
            ))
        );
        
        return webClient.post()
            .uri("/chat/completions")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(ImageAnalysis.class)
            .block();
    }
    
    public byte[] generate(String prompt) {
        Map<String, Object> body = Map.of(
            "model", "dall-e-3",
            "prompt", prompt,
            "size", "1024x1024",
            "response_format", "b64_json"
        );
        
        String b64 = webClient.post()
            .uri("/images/generations")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(ImageGenerationResponse.class)
            .block()
            .getData().get(0).getB64Json();
        
        return Base64.getDecoder().decode(b64);
    }
}
```

---

## 15. MLOps & AI Architecture

### Model serving ka concept

**Model Serving:** Trained ML model ko production mein deploy karna.

```
Training Pipeline        Serving Infrastructure
     |                          |
     v                          v
+--------+    +-------+    +--------+    +--------+
| Train  |--->| Model |--->| Model  |--->| Predict|
| Model  |    | Store |    | Server |    |   API  |
+--------+    +-------+    +--------+    +--------+
                              |
                         Load Model
```

**Options for Model Serving:**
- TensorFlow Serving
- TorchServe
- MLflow
- BentoML
- Custom Flask/FastAPI

### Python ML model + Spring Boot communication

**Architecture:**
```
+-------------+     HTTP/REST      +-------------+
|  Spring     | ------------------> |   Python    |
|  Boot App   | <------------------ |   ML API    |
+-------------+                     +-------------+
                                          |
                                    +-----+-----+
                                    |   Model   |
                                    +-----------+
```

**Python side (FastAPI):**
```python
# ml_service.py
from fastapi import FastAPI
import pickle
import numpy as np

app = FastAPI()

# Load model at startup
with open('model.pkl', 'rb') as f:
    model = pickle.load(f)

@app.post("/predict")
def predict(data: dict):
    features = np.array(data['features']).reshape(1, -1)
    prediction = model.predict(features)
    probability = model.predict_proba(features)
    
    return {
        "prediction": int(prediction[0]),
        "confidence": float(max(probability[0]))
    }

@app.get("/health")
def health():
    return {"status": "healthy"}
```

**Spring Boot side:**
```java
@Service
public class MLModelService {
    
    private final WebClient webClient;
    
    public MLModelService() {
        this.webClient = WebClient.builder()
            .baseUrl("http://ml-service:8000")
            .build();
    }
    
    public PredictionResult predict(double[] features) {
        Map<String, Object> body = Map.of("features", features);
        
        return webClient.post()
            .uri("/predict")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(PredictionResult.class)
            .block();
    }
    
    public boolean isModelHealthy() {
        try {
            webClient.get()
                .uri("/health")
                .retrieve()
                .bodyToMono(Map.class)
                .block();
            return true;
        } catch (Exception e) {
            return false;
        }
    }
}
```

### Flask / FastAPI ke saath integration

**Docker Compose for both services:**
```yaml
version: '3.8'
services:
  spring-app:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - ML_SERVICE_URL=http://ml-service:8000
    depends_on:
      - ml-service
  
  ml-service:
    build: ./ml-service
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models
```

**Communication with retry:**
```java
@Service
public class ResilientMLService {
    
    private final WebClient webClient;
    private final RetryTemplate retryTemplate;
    
    public ResilientMLService() {
        this.webClient = WebClient.create("http://ml-service:8000");
        this.retryTemplate = RetryTemplate.builder()
            .maxAttempts(3)
            .exponentialBackoff(100, 2, 1000)
            .build();
    }
    
    public PredictionResult predictWithRetry(double[] features) {
        return retryTemplate.execute(ctx -> {
            return webClient.post()
                .uri("/predict")
                .bodyValue(Map.of("features", features))
                .retrieve()
                .bodyToMono(PredictionResult.class)
                .block();
        });
    }
}
```

### AI microservices architecture

```
                    +---------------+
                    |  API Gateway  |
                    +-------+-------+
                            |
        +-------------------+-------------------+
        |                   |                   |
+-------v-------+   +-------v-------+   +-------v-------+
|   User        |   |   Product     |   |     AI        |
|   Service     |   |   Service     |   |   Gateway     |
+---------------+   +---------------+   +-------+-------+
        |                   |                   |
        v                   v                   |
  +----------+       +----------+     +---------+---------+
  | User DB  |       |Product DB|     |                   |
  +----------+       +----------+     v                   v
                                +----------+      +----------+
                                | Chat AI  |      | Image AI |
                                | Service  |      | Service  |
                                +----------+      +----------+
```

**AI Gateway Pattern:**
```java
@Service
public class AIGateway {
    
    private final WebClient chatService;
    private final WebClient imageService;
    private final WebClient embeddingService;
    
    @CircuitBreaker(name = "chat", fallbackMethod = "chatFallback")
    public String chat(String message) {
        return chatService.post()
            .uri("/chat")
            .bodyValue(Map.of("message", message))
            .retrieve()
            .bodyToMono(String.class)
            .block();
    }
    
    public String chatFallback(String message, Throwable t) {
        return "I'm currently unavailable. Please try again later.";
    }
    
    @Async
    public CompletableFuture<String> processInBackground(String task) {
        // Process long-running AI tasks asynchronously
        return CompletableFuture.supplyAsync(() -> {
            return performAITask(task);
        });
    }
}
```

---

**Continued in Part 4 (Projects and Career)...**
# Spring & Spring Boot: Zero se AI Tak - Part 4 (Projects & Career)

---

## 16. Hands-on Projects

### Project 1: User Management System (Beginner)

**Goal:** Basic CRUD application with authentication.

**Architecture:**
```
+--------+     +------------+     +----------+     +--------+
| Client | --> | Controller | --> | Service  | --> |  Repo  |
+--------+     +------------+     +----------+     +--------+
                                                       |
                                                  +----v----+
                                                  |   H2    |
                                                  | Database|
                                                  +---------+
```

**Folder Structure:**
```
user-management/
  src/main/java/com/example/usermanagement/
    UserManagementApplication.java
    config/
      SecurityConfig.java
    controller/
      AuthController.java
      UserController.java
    dto/
      LoginRequest.java
      RegisterRequest.java
      UserDTO.java
    entity/
      User.java
    repository/
      UserRepository.java
    service/
      UserService.java
      AuthService.java
    exception/
      GlobalExceptionHandler.java
  src/main/resources/
    application.properties
  pom.xml
```

**Key Code Snippets:**

```java
// Entity
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(nullable = false)
    private String password;
    
    private String name;
    
    @Enumerated(EnumType.STRING)
    private Role role = Role.USER;
    
    private LocalDateTime createdAt = LocalDateTime.now();
}

// Controller
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public List<UserDTO> getAllUsers() {
        return userService.findAll();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<UserDTO> updateUser(
            @PathVariable Long id, 
            @Valid @RequestBody UpdateUserDTO dto) {
        return ResponseEntity.ok(userService.update(id, dto));
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

**Request-Response Flow:**

```
POST /api/auth/register
Request:
{
    "email": "user@example.com",
    "password": "password123",
    "name": "John Doe"
}

Response (201 Created):
{
    "id": 1,
    "email": "user@example.com",
    "name": "John Doe",
    "role": "USER"
}

---

POST /api/auth/login
Request:
{
    "email": "user@example.com",
    "password": "password123"
}

Response (200 OK):
{
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "expiresIn": 86400
}

---

GET /api/users (with Authorization: Bearer token)
Response:
[
    {
        "id": 1,
        "email": "user@example.com",
        "name": "John Doe",
        "role": "USER"
    }
]
```

---

### Project 2: Secure E-commerce Backend (Intermediate)

**Goal:** Full-featured backend with products, orders, and payments.

**Architecture:**
```
                         +-------------+
                         | API Gateway |
                         +------+------+
                                |
         +--------------------------------------------+
         |                      |                     |
+--------v-------+     +--------v-------+    +--------v-------+
|    Product     |     |     Order      |    |     User       |
|    Service     |     |    Service     |    |    Service     |
+--------+-------+     +--------+-------+    +--------+-------+
         |                      |                     |
    +----v----+           +-----v----+          +-----v----+
    |Products |           |  Orders  |          |  Users   |
    |   DB    |           |    DB    |          |    DB    |
    +---------+           +----------+          +----------+
```

**Folder Structure:**
```
ecommerce-backend/
  src/main/java/com/example/ecommerce/
    EcommerceApplication.java
    config/
      SecurityConfig.java
      CorsConfig.java
    controller/
      ProductController.java
      OrderController.java
      CartController.java
      PaymentController.java
    dto/
      ProductDTO.java
      OrderDTO.java
      CartItemDTO.java
      PaymentRequest.java
    entity/
      Product.java
      Order.java
      OrderItem.java
      Cart.java
      CartItem.java
      Payment.java
    repository/
      ProductRepository.java
      OrderRepository.java
      CartRepository.java
    service/
      ProductService.java
      OrderService.java
      CartService.java
      PaymentService.java
    exception/
      GlobalExceptionHandler.java
      InsufficientStockException.java
      OrderNotFoundException.java
```

**Key Code Snippets:**

```java
// Product Entity
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String description;
    private BigDecimal price;
    private Integer stock;
    private String category;
    private String imageUrl;
}

// Order Entity
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    private User user;
    
    @OneToMany(cascade = CascadeType.ALL, mappedBy = "order")
    private List<OrderItem> items;
    
    private BigDecimal totalAmount;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;
    
    private LocalDateTime createdAt;
}

// OrderService with Transaction
@Service
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepo;
    
    @Autowired
    private ProductRepository productRepo;
    
    @Autowired
    private CartService cartService;
    
    @Transactional
    public Order createOrder(Long userId) {
        Cart cart = cartService.getCart(userId);
        
        if (cart.getItems().isEmpty()) {
            throw new EmptyCartException("Cart is empty");
        }
        
        Order order = new Order();
        order.setUser(cart.getUser());
        order.setCreatedAt(LocalDateTime.now());
        
        BigDecimal total = BigDecimal.ZERO;
        List<OrderItem> orderItems = new ArrayList<>();
        
        for (CartItem cartItem : cart.getItems()) {
            Product product = cartItem.getProduct();
            
            // Check stock
            if (product.getStock() < cartItem.getQuantity()) {
                throw new InsufficientStockException(
                    "Insufficient stock for: " + product.getName());
            }
            
            // Reduce stock
            product.setStock(product.getStock() - cartItem.getQuantity());
            productRepo.save(product);
            
            // Create order item
            OrderItem orderItem = new OrderItem();
            orderItem.setProduct(product);
            orderItem.setQuantity(cartItem.getQuantity());
            orderItem.setPrice(product.getPrice());
            orderItem.setOrder(order);
            orderItems.add(orderItem);
            
            total = total.add(
                product.getPrice().multiply(BigDecimal.valueOf(cartItem.getQuantity()))
            );
        }
        
        order.setItems(orderItems);
        order.setTotalAmount(total);
        
        // Clear cart
        cartService.clearCart(userId);
        
        return orderRepo.save(order);
    }
}
```

**Request-Response Flow:**

```
POST /api/cart/items
Request:
{
    "productId": 1,
    "quantity": 2
}
Response: 201 Created

---

GET /api/cart
Response:
{
    "items": [
        {
            "productId": 1,
            "productName": "Laptop",
            "quantity": 2,
            "price": 50000
        }
    ],
    "total": 100000
}

---

POST /api/orders
Response:
{
    "orderId": 1,
    "status": "PENDING",
    "total": 100000,
    "items": [...],
    "createdAt": "2024-01-15T10:30:00"
}

---

POST /api/payments
Request:
{
    "orderId": 1,
    "paymentMethod": "CARD",
    "cardToken": "tok_xxx"
}
Response:
{
    "paymentId": 1,
    "status": "SUCCESS",
    "transactionId": "txn_abc123"
}
```

---

### Project 3: AI-powered Customer Support Chatbot (Advanced)

**Goal:** Intelligent chatbot with conversation history and context awareness.

**Architecture:**
```
+--------+     +---------+     +-------------+     +-----------+
| Client | --> | Gateway | --> | Chat        | --> | OpenAI    |
+--------+     +---------+     | Service     |     | API       |
                               +------+------+     +-----------+
                                      |
                               +------v------+
                               | Conversation|
                               | Database    |
                               +-------------+
                                      |
                               +------v------+
                               | Knowledge   |
                               | Base (RAG)  |
                               +-------------+
```

**Folder Structure:**
```
ai-support-chatbot/
  src/main/java/com/example/chatbot/
    ChatbotApplication.java
    config/
      OpenAIConfig.java
      SecurityConfig.java
    controller/
      ChatController.java
      ConversationController.java
    dto/
      ChatRequest.java
      ChatResponse.java
      ConversationDTO.java
    entity/
      Conversation.java
      Message.java
      KnowledgeArticle.java
    repository/
      ConversationRepository.java
      MessageRepository.java
      KnowledgeRepository.java
    service/
      ChatService.java
      OpenAIService.java
      KnowledgeService.java
      EmbeddingService.java
    util/
      PromptBuilder.java
```

**Key Code Snippets:**

```java
// OpenAI Service
@Service
public class OpenAIService {
    
    private final WebClient webClient;
    private final String model = "gpt-4";
    
    public OpenAIService(@Value("${openai.api.key}") String apiKey) {
        this.webClient = WebClient.builder()
            .baseUrl("https://api.openai.com/v1")
            .defaultHeader("Authorization", "Bearer " + apiKey)
            .defaultHeader("Content-Type", "application/json")
            .build();
    }
    
    public String generateResponse(List<MessageDTO> history, String context) {
        List<Map<String, String>> messages = new ArrayList<>();
        
        // System prompt with context
        messages.add(Map.of(
            "role", "system",
            "content", buildSystemPrompt(context)
        ));
        
        // Add conversation history
        history.forEach(msg -> messages.add(Map.of(
            "role", msg.getRole(),
            "content", msg.getContent()
        )));
        
        Map<String, Object> body = Map.of(
            "model", model,
            "messages", messages,
            "temperature", 0.7,
            "max_tokens", 500
        );
        
        return webClient.post()
            .uri("/chat/completions")
            .bodyValue(body)
            .retrieve()
            .bodyToMono(ChatCompletionResponse.class)
            .map(r -> r.getChoices().get(0).getMessage().getContent())
            .block();
    }
    
    private String buildSystemPrompt(String context) {
        return """
            You are a helpful customer support agent for TechStore.
            
            Use this knowledge to answer questions:
            %s
            
            Guidelines:
            - Be polite, professional, and helpful
            - If you don't know something, admit it
            - For order issues, ask for order ID
            - For technical problems, gather device details
            - Keep responses concise but complete
            """.formatted(context);
    }
}

// Knowledge Service (RAG)
@Service
public class KnowledgeService {
    
    @Autowired
    private KnowledgeRepository knowledgeRepo;
    
    @Autowired
    private EmbeddingService embeddingService;
    
    public String findRelevantContext(String query) {
        // Get embedding for query
        float[] queryEmbedding = embeddingService.getEmbedding(query);
        
        // Find similar articles using vector similarity
        List<KnowledgeArticle> articles = knowledgeRepo
            .findBySimilarEmbedding(queryEmbedding, 3);
        
        // Build context string
        return articles.stream()
            .map(a -> "Title: " + a.getTitle() + "\nContent: " + a.getContent())
            .collect(Collectors.joining("\n\n---\n\n"));
    }
}

// Chat Service
@Service
public class ChatService {
    
    @Autowired
    private OpenAIService openAIService;
    
    @Autowired
    private KnowledgeService knowledgeService;
    
    @Autowired
    private ConversationRepository conversationRepo;
    
    @Transactional
    public ChatResponse chat(Long conversationId, String userMessage) {
        // Get or create conversation
        Conversation conversation = getOrCreateConversation(conversationId);
        
        // Save user message
        Message userMsg = new Message("user", userMessage, conversation);
        conversation.getMessages().add(userMsg);
        
        // Find relevant knowledge
        String context = knowledgeService.findRelevantContext(userMessage);
        
        // Get conversation history
        List<MessageDTO> history = conversation.getMessages().stream()
            .map(m -> new MessageDTO(m.getRole(), m.getContent()))
            .collect(Collectors.toList());
        
        // Generate AI response
        String aiResponse = openAIService.generateResponse(history, context);
        
        // Save AI response
        Message aiMsg = new Message("assistant", aiResponse, conversation);
        conversation.getMessages().add(aiMsg);
        conversationRepo.save(conversation);
        
        return new ChatResponse(conversation.getId(), aiResponse);
    }
}

// Controller
@RestController
@RequestMapping("/api/chat")
public class ChatController {
    
    @Autowired
    private ChatService chatService;
    
    @PostMapping
    public ResponseEntity<ChatResponse> chat(@RequestBody ChatRequest request) {
        ChatResponse response = chatService.chat(
            request.getConversationId(),
            request.getMessage()
        );
        return ResponseEntity.ok(response);
    }
    
    @GetMapping("/conversations/{id}")
    public ResponseEntity<ConversationDTO> getConversation(@PathVariable Long id) {
        return ResponseEntity.ok(chatService.getConversation(id));
    }
    
    @GetMapping("/conversations/{id}/messages")
    public ResponseEntity<List<MessageDTO>> getMessages(@PathVariable Long id) {
        return ResponseEntity.ok(chatService.getMessages(id));
    }
}
```

**Request-Response Flow:**

```
POST /api/chat
Request:
{
    "conversationId": null,
    "message": "What is your return policy?"
}

Response:
{
    "conversationId": 1,
    "response": "Our return policy allows returns within 30 days of purchase. 
                 Items must be unused and in original packaging. 
                 Would you like me to help you initiate a return?"
}

---

POST /api/chat
Request:
{
    "conversationId": 1,
    "message": "Yes, my order ID is ORD-12345"
}

Response:
{
    "conversationId": 1,
    "response": "I found your order ORD-12345 placed on Jan 10. 
                 It contains a Laptop (Rs 50,000). 
                 I can initiate a return for you. 
                 Please confirm you want to proceed."
}

---

GET /api/chat/conversations/1/messages
Response:
{
    "messages": [
        {"role": "user", "content": "What is your return policy?"},
        {"role": "assistant", "content": "Our return policy..."},
        {"role": "user", "content": "Yes, my order ID is ORD-12345"},
        {"role": "assistant", "content": "I found your order..."}
    ]
}
```

---

## 17. Learning Roadmap & Career Guidance

### Spring Boot Learning Roadmap

**Phase 1: Foundations (2-3 weeks)**
```
Week 1-2:
[ ] Java basics review (OOPs, Collections, Streams)
[ ] Maven/Gradle basics
[ ] Spring Core (IoC, DI)
[ ] First Spring Boot application

Week 3:
[ ] Spring MVC
[ ] REST API basics
[ ] Request/Response handling
```

**Phase 2: Database & Security (2-3 weeks)**
```
Week 4-5:
[ ] Spring Data JPA
[ ] MySQL/PostgreSQL integration
[ ] Entity relationships
[ ] Query methods

Week 6:
[ ] Spring Security basics
[ ] JWT Authentication
[ ] Role-based authorization
```

**Phase 3: Advanced Topics (3-4 weeks)**
```
Week 7-8:
[ ] Microservices architecture
[ ] Spring Cloud basics
[ ] Service discovery (Eureka)
[ ] API Gateway

Week 9-10:
[ ] Testing (Unit, Integration)
[ ] Docker basics
[ ] CI/CD pipelines
[ ] Cloud deployment
```

**Phase 4: AI Integration (2-3 weeks)**
```
Week 11-12:
[ ] AI APIs integration
[ ] OpenAI/LLM usage
[ ] Building AI-powered features
[ ] RAG basics
```

### Spring Boot + AI Engineer ka path

**Skills Required:**

| Technical Skills | Soft Skills |
|-----------------|-------------|
| Java/Spring Boot | Problem solving |
| REST APIs | Communication |
| Databases (SQL/NoSQL) | Continuous learning |
| AI/ML basics | Team collaboration |
| Docker/Kubernetes | Documentation |
| Cloud (AWS/GCP/Azure) | Debugging |

**Career Progression:**
```
Junior Developer (0-2 years)
    |
    v
Mid-level Developer (2-4 years)
    |
    v
Senior Developer (4-7 years)
    |
    +--------------------+
    |                    |
    v                    v
Tech Lead          AI Engineer
    |                    |
    v                    v
Architect         AI Architect
```

### Interview Preparation Tips

**Core Java Questions:**
- OOPs concepts with examples
- Collections framework
- Multithreading basics
- Exception handling
- Java 8+ features (Streams, Lambdas)

**Spring Boot Questions:**
- IoC and Dependency Injection
- Bean lifecycle and scopes
- @Component vs @Service vs @Repository
- Spring MVC flow
- Auto-configuration
- Profiles and properties

**Database Questions:**
- JPA vs Hibernate
- Entity relationships
- N+1 query problem
- Transaction management
- Query optimization

**Microservices Questions:**
- Monolith vs Microservices
- Service discovery
- API Gateway
- Inter-service communication
- Circuit breaker pattern

**System Design:**
- Design a URL shortener
- Design an e-commerce system
- Design a chat application
- Rate limiting implementation
- Caching strategies

**Coding Practice:**
- LeetCode (Easy/Medium)
- HackerRank
- Focus on: Arrays, Strings, LinkedList, Trees, Graphs

### Industry Best Practices

**Code Quality:**
- Follow SOLID principles
- Write clean, readable code
- Use meaningful variable/method names
- Keep methods small and focused
- Write unit tests

**API Design:**
- Use proper HTTP methods
- Return appropriate status codes
- Version your APIs (/api/v1/)
- Document with Swagger/OpenAPI
- Handle errors gracefully

**Security:**
- Never store plain text passwords
- Validate all inputs
- Use HTTPS everywhere
- Implement rate limiting
- Follow OWASP guidelines

**Performance:**
- Use caching (Redis)
- Optimize database queries
- Use connection pooling
- Implement pagination
- Profile and monitor

**DevOps:**
- Use version control (Git)
- Write CI/CD pipelines
- Containerize applications (Docker)
- Use environment-specific configs
- Implement logging and monitoring

---

## Summary

Is guide mein humne cover kiya:

**Part 1:** Spring basics, Core concepts, MVC, Boot fundamentals, REST APIs

**Part 2:** Database integration, Security, Microservices, Testing, Deployment

**Part 3:** AI basics, LLM integration, AI applications, MLOps

**Part 4:** Hands-on projects, Career guidance, Best practices

**Next Steps:**
1. Har section ke concepts ko practically implement karo
2. Projects build karo - start simple, then add complexity
3. Open source projects contribute karo
4. Community se judey raho (Stack Overflow, Reddit, Discord)
5. Latest trends follow karo (Spring releases, AI updates)

Happy Learning!

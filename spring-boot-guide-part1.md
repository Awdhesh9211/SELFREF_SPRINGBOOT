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

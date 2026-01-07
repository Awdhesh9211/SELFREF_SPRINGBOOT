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

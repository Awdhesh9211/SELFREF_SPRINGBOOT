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

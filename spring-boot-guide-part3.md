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

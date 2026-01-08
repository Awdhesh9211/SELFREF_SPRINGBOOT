# 🔐 Spring Boot Authentication: Complete Guide (Beginner to Advanced)

> **Language:** Hinglish (Hindi + English Mix)  
> **Author:** Spring Boot Expert  
> **Level:** Beginner → Intermediate → Advanced

---

## 📚 Table of Contents

1. [Authentication Basics](#1-authentication-basics)
2. [Spring Security Fundamentals](#2-spring-security-fundamentals)
3. [Form-Based Authentication](#3-form-based-authentication)
4. [HTTP Basic Authentication](#4-http-basic-authentication)
5. [JWT Authentication](#5-jwt-authentication-most-important)
6. [OAuth 2.0 Authentication](#6-oauth-20-authentication)
7. [OpenID Connect (OIDC)](#7-openid-connect-oidc)
8. [API Key Authentication](#8-api-key-authentication)
9. [LDAP Authentication](#9-ldap-authentication)
10. [Database-Based Authentication](#10-database-based-authentication)
11. [Role & Permission Based Authorization](#11-role--permission-based-authorization)
12. [Custom Authentication Provider](#12-custom-authentication-provider)
13. [Microservices Authentication](#13-microservices-authentication)
14. [Security Best Practices](#14-security-best-practices)
15. [Interview Questions & Real Projects](#15-interview-questions--real-projects)

---

## 1. Authentication Basics

### 🔑 Authentication vs Authorization

| Concept | Meaning | Example |
|---------|---------|---------|
| **Authentication** | "Tum kaun ho?" - Identity verify karna | Login with username/password |
| **Authorization** | "Tumhe kya karne ki permission hai?" | Admin panel access |

```
Authentication → Pehle hota hai (Who are you?)
Authorization → Baad mein hota hai (What can you do?)
```

---

### 🔄 Stateless vs Stateful Authentication

#### Stateful (Session-Based)
```
Client → Login → Server creates SESSION → Session ID stored in Cookie
- Server yaad rakhta hai ki user logged in hai
- Session server memory mein store hoti hai
- Scaling mushkil hai (multiple servers)
```

#### Stateless (Token-Based)
```
Client → Login → Server generates TOKEN → Token client ke paas rehta hai
- Server kuch yaad nahi rakhta
- Har request mein token bhejte ho
- Easily scalable
```

---

### 🔄 Session-Based vs Token-Based Auth

| Feature | Session-Based | Token-Based |
|---------|--------------|-------------|
| Storage | Server-side | Client-side |
| Scalability | Limited | Highly Scalable |
| Mobile Apps | Difficult | Perfect |
| Stateless | No | Yes |
| Use Cases | Traditional Web Apps | REST APIs, SPAs |

---

### ⚙️ How Authentication Works Internally in Spring Boot

```
1. User sends credentials (username + password)
           ↓
2. AuthenticationFilter intercepts request
           ↓
3. AuthenticationManager receives credentials
           ↓
4. AuthenticationProvider validates credentials
           ↓
5. UserDetailsService loads user from DB
           ↓
6. PasswordEncoder matches password
           ↓
7. Success → SecurityContext mein Authentication store
8. Failure → AuthenticationException throw
```

> **Summary:** Authentication verify karta hai ki user kaun hai, Authorization decide karta hai ki user kya kar sakta hai. Stateless approach modern apps ke liye best hai.

---

## 2. Spring Security Fundamentals

### 🏗️ Spring Security Architecture

```
HTTP Request
     ↓
┌─────────────────────────────────┐
│     Security Filter Chain        │
│  ┌─────────────────────────┐    │
│  │ UsernamePasswordFilter  │    │
│  │ BasicAuthFilter         │    │
│  │ BearerTokenFilter       │    │
│  │ ... (16+ filters)       │    │
│  └─────────────────────────┘    │
└─────────────────────────────────┘
     ↓
Controller → Service → Repository
```

---

### 🔗 Security Filter Chain

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .permitAll()
            );
        return http.build();
    }
}
```

**Key Filters:**
- `UsernamePasswordAuthenticationFilter` - Form login handle karta hai
- `BasicAuthenticationFilter` - HTTP Basic Auth
- `BearerTokenAuthenticationFilter` - JWT tokens
- `ExceptionTranslationFilter` - Exceptions handle karta hai

---

### 🔐 AuthenticationManager & AuthenticationProvider

```java
// AuthenticationManager - Main interface
public interface AuthenticationManager {
    Authentication authenticate(Authentication auth) 
        throws AuthenticationException;
}

// Custom AuthenticationProvider
@Component
public class CustomAuthProvider implements AuthenticationProvider {
    
    @Override
    public Authentication authenticate(Authentication auth) {
        String username = auth.getName();
        String password = auth.getCredentials().toString();
        
        // Custom validation logic
        if (isValidUser(username, password)) {
            return new UsernamePasswordAuthenticationToken(
                username, password, getAuthorities());
        }
        throw new BadCredentialsException("Invalid credentials");
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

---

### 👤 UserDetails & UserDetailsService

```java
// UserDetails - User info ka blueprint
public class CustomUserDetails implements UserDetails {
    private String username;
    private String password;
    private List<GrantedAuthority> authorities;
    
    @Override
    public String getUsername() { return username; }
    
    @Override
    public String getPassword() { return password; }
    
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }
    
    @Override
    public boolean isAccountNonExpired() { return true; }
    
    @Override
    public boolean isAccountNonLocked() { return true; }
    
    @Override
    public boolean isCredentialsNonExpired() { return true; }
    
    @Override
    public boolean isEnabled() { return true; }
}

// UserDetailsService - User load karta hai
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepo;
    
    @Override
    public UserDetails loadUserByUsername(String username) 
            throws UsernameNotFoundException {
        User user = userRepo.findByUsername(username)
            .orElseThrow(() -> 
                new UsernameNotFoundException("User not found"));
        
        return new CustomUserDetails(user);
    }
}
```

---

### 🔒 PasswordEncoder (BCrypt)

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12); // Strength: 12
    }
}

// Usage - Registration mein
@Service
public class UserService {
    @Autowired
    private PasswordEncoder encoder;
    
    public User register(User user) {
        String hashedPassword = encoder.encode(user.getPassword());
        user.setPassword(hashedPassword);
        return userRepo.save(user);
    }
}
```

**BCrypt Features:**
- Salt automatically generate hota hai
- Same password ka har baar alag hash
- One-way hashing (reverse nahi ho sakta)
- Strength adjustable hai (higher = slower but secure)

> **Summary:** Spring Security filter chain se request handle karti hai. UserDetailsService DB se user load karta hai, PasswordEncoder passwords securely store karta hai.

---

## 3. Form-Based Authentication

### 📝 Username & Password Login

```java
@Configuration
@EnableWebSecurity
public class FormLoginConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/home", "/register").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .loginProcessingUrl("/do-login")
                .defaultSuccessUrl("/dashboard", true)
                .failureUrl("/login?error=true")
                .usernameParameter("email")
                .passwordParameter("pass")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout=true")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID")
            );
        return http.build();
    }
}
```

---

### 🎨 Custom Login Page

```html
<!-- login.html (Thymeleaf) -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Login Page</title>
</head>
<body>
    <div class="login-container">
        <h2>Login Karo</h2>
        
        <div th:if="${param.error}" class="error">
            Galat username ya password!
        </div>
        
        <div th:if="${param.logout}" class="success">
            Successfully logout ho gaye!
        </div>
        
        <form th:action="@{/do-login}" method="POST">
            <input type="text" name="email" placeholder="Email" required>
            <input type="password" name="pass" placeholder="Password" required>
            <button type="submit">Login</button>
        </form>
        
        <a href="/register">Naya Account?</a>
    </div>
</body>
</html>
```

---

### 🔄 Login & Logout Flow

```
LOGIN FLOW:
1. User → /login page open karta hai
2. Form submit → /do-login POST request
3. UsernamePasswordAuthenticationFilter catches request
4. AuthenticationManager validates
5. Success → Session create + redirect to /dashboard
6. Failure → redirect to /login?error=true

LOGOUT FLOW:
1. User → /logout click karta hai
2. Session invalidate hoti hai
3. JSESSIONID cookie delete
4. Redirect to /login?logout=true
```

---

### 📦 Session Management

```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
        .invalidSessionUrl("/login?expired")
        .maximumSessions(1)  // Ek user ek session
        .maxSessionsPreventsLogin(true)  // Naya login block
        .expiredUrl("/login?expired")
    );
```

**Session Policies:**
- `ALWAYS` - Hamesha session create karo
- `IF_REQUIRED` - Zaroorat ho toh create karo (default)
- `NEVER` - Spring create nahi karega, par use karega
- `STATELESS` - Koi session nahi (JWT ke liye)

---

### 🧠 Remember-Me Authentication

```java
http
    .rememberMe(remember -> remember
        .key("uniqueAndSecretKey")
        .tokenValiditySeconds(86400 * 7)  // 7 days
        .rememberMeParameter("remember-me")
        .userDetailsService(userDetailsService)
    );
```

```html
<!-- Login form mein -->
<input type="checkbox" name="remember-me"> Mujhe yaad rakho
```

**How it works:**
1. User checks "Remember Me"
2. Cookie create hoti hai with token
3. Browser close hone ke baad bhi login rahega
4. Token expiry ke baad logout

> **Summary:** Form-based auth traditional web apps ke liye perfect hai. Session manage karti hai user state, Remember-Me long-term login provide karta hai.

---

## 4. HTTP Basic Authentication

### 🔧 How HTTP Basic Auth Works

```
1. Client sends request without credentials
2. Server responds: 401 Unauthorized
   Header: WWW-Authenticate: Basic realm="MyApp"
3. Client sends credentials in header:
   Authorization: Basic base64(username:password)
4. Server decodes and validates
5. Success → Returns response
```

**Header Format:**
```
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
                     ↑
        base64("username:password")
```

---

### ⚙️ Enable & Configure in Spring Boot

```java
@Configuration
@EnableWebSecurity
public class BasicAuthConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic(basic -> basic
                .realmName("My Application")
                .authenticationEntryPoint(customEntryPoint())
            );
        return http.build();
    }
    
    @Bean
    public AuthenticationEntryPoint customEntryPoint() {
        return (request, response, authException) -> {
            response.setStatus(401);
            response.setContentType("application/json");
            response.getWriter().write(
                "{\"error\": \"Authentication required\"}");
        };
    }
    
    @Bean
    public InMemoryUserDetailsManager userDetailsManager() {
        UserDetails user = User.builder()
            .username("user")
            .password(passwordEncoder().encode("password"))
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }
}
```

---

### 📋 Use Cases & Limitations

**Use Cases:**
- Internal APIs
- Server-to-server communication
- Quick prototyping
- Admin panels (with HTTPS)

**Limitations:**
- Credentials har request mein jaate hain
- Base64 encoded, NOT encrypted
- HTTPS mandatory hai security ke liye
- No logout mechanism
- No token expiration

---

### 🧪 Testing with Postman

```
Method: GET
URL: http://localhost:8080/api/secure

Authorization Tab:
  Type: Basic Auth
  Username: user
  Password: password

Headers (auto-generated):
  Authorization: Basic dXNlcjpwYXNzd29yZA==
```

**cURL Example:**
```bash
curl -u user:password http://localhost:8080/api/secure

# Or with header directly
curl -H "Authorization: Basic dXNlcjpwYXNzd29yZA==" \
     http://localhost:8080/api/secure
```

> **Summary:** Basic Auth simple hai but production mein HTTPS ke saath hi use karo. Internal APIs ya quick testing ke liye theek hai, public APIs ke liye JWT prefer karo.

---

## 5. JWT Authentication (Most Important)

### 🎫 What is JWT & Why We Use It

**JWT = JSON Web Token**

```
Traditional Session:
User → Server → Session stored in server memory → Session ID to client

JWT Approach:
User → Server → JWT generated → Full token to client
Server kuch store nahi karta (Stateless)
```

**Why JWT?**
- Stateless - Server memory nahi use hoti
- Scalable - Multiple servers easily handle kar sakte hain
- Mobile friendly - Cookies ki zaroorat nahi
- Cross-domain - Different domains pe kaam karta hai
- Self-contained - Saari info token mein hai

---

### 🏗️ JWT Structure

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiJ1c2VyQGVtYWlsLmNvbSIsImlhdCI6MTYxNjIzOTAyMn0.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

```
┌─────────────────┐
│     HEADER      │  ← Algorithm & Token Type
│ {"alg":"HS256", │
│  "typ":"JWT"}   │
└────────┬────────┘
         │ base64
         ↓
┌─────────────────┐
│    PAYLOAD      │  ← Claims (Data)
│ {"sub":"user",  │
│  "exp":123456,  │
│  "roles":["USER"]}
└────────┬────────┘
         │ base64
         ↓
┌─────────────────┐
│   SIGNATURE     │  ← Verification
│ HMACSHA256(     │
│   header+payload,│
│   secret_key)   │
└─────────────────┘
```

---

### 🛠️ Dependencies

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

---

### 🔐 Token Generation & Validation

```java
@Service
public class JwtService {
    
    @Value("${jwt.secret}")
    private String secretKey;
    
    @Value("${jwt.expiration}")
    private long expiration;  // milliseconds
    
    // Token Generate karo
    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("roles", userDetails.getAuthorities());
        
        return Jwts.builder()
            .claims(claims)
            .subject(userDetails.getUsername())
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + expiration))
            .signWith(getSigningKey(), Jwts.SIG.HS256)
            .compact();
    }
    
    // Token Validate karo
    public boolean validateToken(String token, UserDetails userDetails) {
        String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) 
            && !isTokenExpired(token);
    }
    
    // Username nikalo
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }
    
    // Expiration check karo
    private boolean isTokenExpired(String token) {
        return extractClaim(token, Claims::getExpiration).before(new Date());
    }
    
    private <T> T extractClaim(String token, Function<Claims, T> resolver) {
        Claims claims = Jwts.parser()
            .verifyWith(getSigningKey())
            .build()
            .parseSignedClaims(token)
            .getPayload();
        return resolver.apply(claims);
    }
    
    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}
```

---

### 🔍 JWT Filter Implementation

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    
    @Autowired
    private JwtService jwtService;
    
    @Autowired
    private UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        
        // 1. Header se token nikalo
        String authHeader = request.getHeader("Authorization");
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }
        
        // 2. "Bearer " hatao
        String token = authHeader.substring(7);
        
        // 3. Username extract karo
        String username = jwtService.extractUsername(token);
        
        // 4. Validate and set authentication
        if (username != null && 
            SecurityContextHolder.getContext().getAuthentication() == null) {
            
            UserDetails userDetails = 
                userDetailsService.loadUserByUsername(username);
            
            if (jwtService.validateToken(token, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                
                authToken.setDetails(
                    new WebAuthenticationDetailsSource()
                        .buildDetails(request));
                
                SecurityContextHolder.getContext()
                    .setAuthentication(authToken);
            }
        }
        
        chain.doFilter(request, response);
    }
}
```

---

### ⚙️ Security Config for JWT

```java
@Configuration
@EnableWebSecurity
public class JwtSecurityConfig {
    
    @Autowired
    private JwtAuthFilter jwtFilter;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtFilter, 
                UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}
```

---

### 🔑 Auth Controller

```java
@RestController
@RequestMapping("/auth")
public class AuthController {
    
    @Autowired
    private AuthenticationManager authManager;
    
    @Autowired
    private JwtService jwtService;
    
    @Autowired
    private UserDetailsService userDetailsService;
    
    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody LoginRequest request) {
        try {
            authManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                    request.getEmail(), request.getPassword()));
            
            UserDetails user = userDetailsService
                .loadUserByUsername(request.getEmail());
            
            String token = jwtService.generateToken(user);
            
            return ResponseEntity.ok(new AuthResponse(token));
            
        } catch (AuthenticationException e) {
            return ResponseEntity.status(401)
                .body(Map.of("error", "Invalid credentials"));
        }
    }
}
```

---

### 🔄 Refresh Token Concept

```java
@Service
public class RefreshTokenService {
    
    @Autowired
    private RefreshTokenRepository tokenRepo;
    
    public RefreshToken createRefreshToken(String username) {
        RefreshToken token = new RefreshToken();
        token.setToken(UUID.randomUUID().toString());
        token.setUsername(username);
        token.setExpiryDate(Instant.now().plusSeconds(604800)); // 7 days
        return tokenRepo.save(token);
    }
    
    public RefreshToken validateRefreshToken(String token) {
        RefreshToken refreshToken = tokenRepo.findByToken(token)
            .orElseThrow(() -> new RuntimeException("Invalid refresh token"));
        
        if (refreshToken.getExpiryDate().isBefore(Instant.now())) {
            tokenRepo.delete(refreshToken);
            throw new RuntimeException("Refresh token expired");
        }
        return refreshToken;
    }
}
```

```
ACCESS TOKEN vs REFRESH TOKEN:

Access Token:
- Short-lived (15-30 mins)
- Har API call mein use hota hai
- Expire hone pe Refresh Token se naya lena

Refresh Token:
- Long-lived (7-30 days)
- Sirf naya Access Token lene ke liye
- Securely store karo (HttpOnly cookie)
```

---

### ✅ Best Practices & Common Mistakes

**Best Practices:**
```
✅ Strong secret key use karo (256+ bits)
✅ Short expiration for access tokens (15-30 min)
✅ Refresh tokens implement karo
✅ HTTPS always use karo
✅ Token blacklist/revocation system rakho
✅ Sensitive data payload mein mat rakho
✅ Algorithm verify karo (alg: none attack)
```

**Common Mistakes:**
```
❌ Secret key hardcode karna
❌ JWT mein password store karna
❌ Token expire nahi karna
❌ HTTP use karna (HTTPS nahi)
❌ Token properly validate nahi karna
❌ Logout mechanism nahi banana
```

> **Summary:** JWT stateless authentication provide karta hai jo REST APIs ke liye perfect hai. Access + Refresh token pattern use karo, short expiry rakho, aur security best practices follow karo.

---

## 6. OAuth 2.0 Authentication

### 👥 OAuth 2.0 Roles

```
┌─────────────────┐     ┌──────────────────┐
│ Resource Owner  │     │      Client      │
│   (User)        │     │  (Your App)      │
└────────┬────────┘     └────────┬─────────┘
         │                       │
         │  Authorize            │ Request Access
         ↓                       ↓
┌─────────────────┐     ┌──────────────────┐
│ Authorization   │◄───►│ Resource Server  │
│    Server       │     │  (Google API)    │
│ (Google/GitHub) │     │                  │
└─────────────────┘     └──────────────────┘
```

**4 Main Roles:**
1. **Resource Owner** - User jo permission deta hai
2. **Client** - Tumhari application
3. **Authorization Server** - Google/GitHub jo token deta hai
4. **Resource Server** - API jo protected data deta hai

---

### 🔄 OAuth Flow (Authorization Code)

```
1. User clicks "Login with Google"
           ↓
2. Redirect to Google Authorization Server
           ↓
3. User grants permission
           ↓
4. Google redirects back with AUTHORIZATION CODE
           ↓
5. Your server exchanges code for ACCESS TOKEN
           ↓
6. Use access token to get user info
           ↓
7. Create session or JWT for your app
```

---

### 🔧 Login with Google/GitHub

**Dependencies:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

**application.yml:**
```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: email, profile
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email
```

**Security Config:**
```java
@Configuration
@EnableWebSecurity
public class OAuth2Config {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth -> oauth
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .userInfoEndpoint(user -> user
                    .userService(customOAuth2UserService()))
            );
        return http.build();
    }
    
    @Bean
    public OAuth2UserService<OAuth2UserRequest, OAuth2User> 
            customOAuth2UserService() {
        return new CustomOAuth2UserService();
    }
}
```

---

### 🎭 Access Token vs ID Token

| Feature | Access Token | ID Token |
|---------|--------------|----------|
| Purpose | API access | User identity |
| Audience | Resource Server | Client App |
| Contains | Permissions/Scopes | User info (name, email) |
| Format | Usually opaque | Always JWT |
| Usage | Authorization header | Verify user identity |

> **Summary:** OAuth 2.0 third-party login provide karta hai. Google/GitHub se login karwa ke user verify karo, Access Token se APIs access karo.

---

## 7. OpenID Connect (OIDC)

### 🔄 OAuth2 vs OIDC

```
OAuth 2.0 = Authorization (Kya access kar sakta hai?)
OIDC      = Authentication (Kaun hai?) + Authorization

OIDC = OAuth 2.0 + Identity Layer
```

| Feature | OAuth 2.0 | OIDC |
|---------|----------|------|
| Focus | Authorization | Authentication |
| Token | Access Token | ID Token + Access Token |
| User Info | Separate API call | Built-in claims |
| Standard | Yes | Built on OAuth 2.0 |

---

### ⚙️ How OIDC Works

```
1. Client → Authorization Request + scope: openid
           ↓
2. User authenticates at Identity Provider
           ↓
3. IDP returns: Authorization Code
           ↓
4. Client exchanges code for:
   - Access Token (for APIs)
   - ID Token (user info as JWT)
   - Refresh Token (optional)
           ↓
5. Client validates ID Token
           ↓
6. User is authenticated!
```

**ID Token Claims:**
```json
{
  "iss": "https://accounts.google.com",
  "sub": "1234567890",
  "aud": "your-client-id",
  "exp": 1616239022,
  "iat": 1616235422,
  "name": "John Doe",
  "email": "john@example.com",
  "picture": "https://..."
}
```

---

### 🏢 Identity Provider Concept

```
Identity Providers (IdP):
├── Google
├── GitHub
├── Microsoft Azure AD
├── Okta
├── Auth0
├── Keycloak (Self-hosted)
└── AWS Cognito

Your App ──authenticate──► IdP ──verified identity──► Your App
```

> **Summary:** OIDC OAuth 2.0 ke upar identity layer add karta hai. ID Token mein user info JWT format mein milti hai. Standard claims se user verify karo.

---

## 8. API Key Authentication

### 🔑 What is API Key Authentication

```
API Key = Simple string jo client identify karti hai

Request:
GET /api/data
X-API-Key: sk_live_abc123xyz

Server checks:
- Key valid hai?
- Key expire nahi hui?
- Key ke paas permission hai?
```

**Use Cases:**
- Server-to-server communication
- Public APIs with rate limiting
- Internal microservices
- Third-party integrations

---

### 🔧 Custom Filter Implementation

```java
@Component
public class ApiKeyFilter extends OncePerRequestFilter {
    
    @Value("${api.key.header}")
    private String headerName = "X-API-Key";
    
    @Autowired
    private ApiKeyService apiKeyService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        
        String apiKey = request.getHeader(headerName);
        
        if (apiKey == null || apiKey.isBlank()) {
            response.setStatus(401);
            response.getWriter().write(
                "{\"error\": \"API Key required\"}");
            return;
        }
        
        ApiKeyEntity key = apiKeyService.validateKey(apiKey);
        if (key == null) {
            response.setStatus(403);
            response.getWriter().write(
                "{\"error\": \"Invalid API Key\"}");
            return;
        }
        
        // Set authentication
        ApiKeyAuthentication auth = new ApiKeyAuthentication(key);
        SecurityContextHolder.getContext().setAuthentication(auth);
        
        chain.doFilter(request, response);
    }
    
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return request.getServletPath().startsWith("/public");
    }
}
```

---

### 📋 API Key Entity & Service

```java
@Entity
public class ApiKeyEntity {
    @Id
    @GeneratedValue
    private Long id;
    
    @Column(unique = true)
    private String keyValue;
    
    private String clientName;
    private LocalDateTime createdAt;
    private LocalDateTime expiresAt;
    private boolean active;
    
    @ElementCollection
    private Set<String> permissions;
}

@Service
public class ApiKeyService {
    
    @Autowired
    private ApiKeyRepository repository;
    
    public ApiKeyEntity validateKey(String key) {
        return repository.findByKeyValueAndActiveTrue(key)
            .filter(k -> k.getExpiresAt().isAfter(LocalDateTime.now()))
            .orElse(null);
    }
    
    public String generateKey(String clientName) {
        String key = "sk_" + UUID.randomUUID().toString().replace("-", "");
        ApiKeyEntity entity = new ApiKeyEntity();
        entity.setKeyValue(key);
        entity.setClientName(clientName);
        entity.setActive(true);
        entity.setCreatedAt(LocalDateTime.now());
        entity.setExpiresAt(LocalDateTime.now().plusYears(1));
        repository.save(entity);
        return key;
    }
}
```

---

### 🎯 When to Use API Keys

```
✅ Use API Keys when:
- Server-to-server communication
- Rate limiting needed
- Simple, quick integration
- Public APIs (with other security)
- Internal services

❌ Don't use API Keys when:
- User-specific authentication needed
- Fine-grained permissions required
- Keys might be exposed (frontend)
- Security is critical (use OAuth/JWT)
```

> **Summary:** API Keys simple authentication hai server-to-server ke liye. Header mein pass karo, server validate kare. Production mein rate limiting aur HTTPS use karo.

---

## 9. LDAP Authentication

### 📁 What is LDAP

```
LDAP = Lightweight Directory Access Protocol

Directory Structure:
dc=company,dc=com
├── ou=users
│   ├── uid=john
│   ├── uid=jane
│   └── uid=admin
├── ou=groups
│   ├── cn=developers
│   └── cn=managers
└── ou=departments
```

**Use Cases:**
- Corporate employee authentication
- Active Directory integration
- Centralized user management
- Enterprise SSO

---

### ⚙️ Spring Boot LDAP Integration

**Dependencies:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.ldap</groupId>
    <artifactId>spring-ldap-core</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-ldap</artifactId>
</dependency>
```

**Configuration:**
```java
@Configuration
@EnableWebSecurity
public class LdapSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
    
    @Bean
    public LdapAuthenticationProvider ldapAuthProvider() {
        LdapContextSource contextSource = new LdapContextSource();
        contextSource.setUrl("ldap://localhost:389");
        contextSource.setBase("dc=company,dc=com");
        contextSource.setUserDn("cn=admin,dc=company,dc=com");
        contextSource.setPassword("admin_password");
        contextSource.afterPropertiesSet();
        
        LdapUserSearch userSearch = new FilterBasedLdapUserSearch(
            "ou=users", "(uid={0})", contextSource);
        
        BindAuthenticator authenticator = 
            new BindAuthenticator(contextSource);
        authenticator.setUserSearch(userSearch);
        
        return new LdapAuthenticationProvider(authenticator);
    }
}
```

**application.yml:**
```yaml
spring:
  ldap:
    urls: ldap://localhost:389
    base: dc=company,dc=com
    username: cn=admin,dc=company,dc=com
    password: ${LDAP_PASSWORD}
```

> **Summary:** LDAP enterprise environments mein centralized authentication provide karta hai. Active Directory integration ke liye common hai. Spring Security easily integrate hota hai LDAP ke saath.

---

## 10. Database-Based Authentication

### 🗄️ JPA-Based Authentication

**User Entity:**
```java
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
    
    private String fullName;
    private boolean enabled = true;
    
    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles = new HashSet<>();
}

@Entity
@Table(name = "roles")
public class Role {
    @Id
    @GeneratedValue
    private Long id;
    
    @Column(unique = true)
    private String name;  // ROLE_USER, ROLE_ADMIN
    
    @ManyToMany
    private Set<Permission> permissions;
}
```

---

### 🔧 UserDetailsService Implementation

```java
@Service
public class DatabaseUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepo;
    
    @Override
    public UserDetails loadUserByUsername(String email) 
            throws UsernameNotFoundException {
        
        User user = userRepo.findByEmail(email)
            .orElseThrow(() -> 
                new UsernameNotFoundException("User not found: " + email));
        
        Set<GrantedAuthority> authorities = user.getRoles().stream()
            .map(role -> new SimpleGrantedAuthority(role.getName()))
            .collect(Collectors.toSet());
        
        return org.springframework.security.core.userdetails.User.builder()
            .username(user.getEmail())
            .password(user.getPassword())
            .authorities(authorities)
            .disabled(!user.isEnabled())
            .build();
    }
}
```

---

### 🔐 Registration Service

```java
@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepo;
    
    @Autowired
    private RoleRepository roleRepo;
    
    @Autowired
    private PasswordEncoder encoder;
    
    @Transactional
    public User register(RegisterRequest request) {
        if (userRepo.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }
        
        User user = new User();
        user.setEmail(request.getEmail());
        user.setPassword(encoder.encode(request.getPassword()));
        user.setFullName(request.getFullName());
        
        Role userRole = roleRepo.findByName("ROLE_USER")
            .orElseThrow(() -> new RuntimeException("Role not found"));
        user.getRoles().add(userRole);
        
        return userRepo.save(user);
    }
}
```

---

### 🎯 RBAC (Role-Based Access Control)

```java
@Configuration
@EnableWebSecurity
public class RbacSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/user/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers("/moderator/**").hasRole("MODERATOR")
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

> **Summary:** Database authentication production apps ke liye standard hai. JPA entities define karo, UserDetailsService implement karo, Role-based access configure karo.

---

## 11. Role & Permission Based Authorization

### 🎭 Roles vs Authorities

```
ROLE = Group of permissions (ROLE_ADMIN, ROLE_USER)
AUTHORITY = Single permission (READ_ARTICLES, DELETE_USERS)

├── ROLE_ADMIN
│   ├── CREATE_USERS
│   ├── DELETE_USERS
│   ├── READ_REPORTS
│   └── MANAGE_SYSTEM
│
├── ROLE_MANAGER
│   ├── READ_REPORTS
│   ├── APPROVE_REQUESTS
│   └── VIEW_USERS
│
└── ROLE_USER
    ├── READ_ARTICLES
    └── WRITE_COMMENTS
```

---

### 🔒 Method Level Security

**Enable Method Security:**
```java
@Configuration
@EnableMethodSecurity(prePostEnabled = true, securedEnabled = true)
public class MethodSecurityConfig {
}
```

**@PreAuthorize Examples:**
```java
@RestController
@RequestMapping("/api")
public class SecuredController {
    
    // Role check
    @PreAuthorize("hasRole('ADMIN')")
    @GetMapping("/admin/users")
    public List<User> getAllUsers() {
        return userService.findAll();
    }
    
    // Multiple roles
    @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
    @GetMapping("/reports")
    public List<Report> getReports() {
        return reportService.findAll();
    }
    
    // Authority check
    @PreAuthorize("hasAuthority('DELETE_USERS')")
    @DeleteMapping("/users/{id}")
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
    
    // SpEL expression
    @PreAuthorize("#userId == authentication.principal.id or hasRole('ADMIN')")
    @GetMapping("/users/{userId}/profile")
    public UserProfile getProfile(@PathVariable Long userId) {
        return userService.getProfile(userId);
    }
    
    // Complex expression
    @PreAuthorize("@securityService.canAccessResource(#resourceId, authentication)")
    @GetMapping("/resources/{resourceId}")
    public Resource getResource(@PathVariable Long resourceId) {
        return resourceService.findById(resourceId);
    }
}
```

**@Secured Examples:**
```java
@Secured("ROLE_ADMIN")
public void adminOnly() { }

@Secured({"ROLE_USER", "ROLE_ADMIN"})
public void userOrAdmin() { }
```

**@PostAuthorize (After method execution):**
```java
@PostAuthorize("returnObject.owner == authentication.name")
public Document getDocument(Long id) {
    return documentRepo.findById(id);
}
```

---

### 🛡️ Custom Security Service

```java
@Service("securityService")
public class SecurityService {
    
    @Autowired
    private ResourceRepository resourceRepo;
    
    public boolean canAccessResource(Long resourceId, 
            Authentication auth) {
        Resource resource = resourceRepo.findById(resourceId)
            .orElse(null);
        
        if (resource == null) return false;
        
        String username = auth.getName();
        
        // Owner can access
        if (resource.getOwnerId().equals(username)) {
            return true;
        }
        
        // Admin can access everything
        return auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
    }
}
```

> **Summary:** Roles permissions ka collection hai, Authorities single permissions hain. @PreAuthorize method execution se pehle check karta hai, @PostAuthorize baad mein. SpEL se complex rules define karo.

---

## 12. Custom Authentication Provider

### 🤔 Why Custom Auth is Needed

```
Standard Auth sufficient nahi hai jab:
- External system se authenticate karna hai
- Multiple authentication sources hain
- Custom validation logic chahiye
- Legacy system integration
- OTP/SMS verification
- Hardware token verification
```

---

### ⚙️ Implementing AuthenticationProvider

```java
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {
    
    @Autowired
    private UserRepository userRepo;
    
    @Autowired
    private PasswordEncoder encoder;
    
    @Autowired
    private LoginAttemptService loginAttemptService;
    
    @Override
    public Authentication authenticate(Authentication authentication) 
            throws AuthenticationException {
        
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();
        
        // 1. Check if account is locked
        if (loginAttemptService.isBlocked(username)) {
            throw new LockedException(
                "Account locked due to multiple failed attempts");
        }
        
        // 2. Find user
        User user = userRepo.findByEmail(username)
            .orElseThrow(() -> 
                new UsernameNotFoundException("User not found"));
        
        // 3. Check if enabled
        if (!user.isEnabled()) {
            throw new DisabledException("Account is disabled");
        }
        
        // 4. Verify password
        if (!encoder.matches(password, user.getPassword())) {
            loginAttemptService.loginFailed(username);
            throw new BadCredentialsException("Invalid password");
        }
        
        // 5. Additional checks (2FA, etc)
        if (user.isTwoFactorEnabled()) {
            // Return partial authentication
            return new TwoFactorAuthenticationToken(user);
        }
        
        // 6. Success - reset attempts
        loginAttemptService.loginSucceeded(username);
        
        List<GrantedAuthority> authorities = user.getRoles().stream()
            .map(r -> new SimpleGrantedAuthority(r.getName()))
            .collect(Collectors.toList());
        
        return new UsernamePasswordAuthenticationToken(
            user, null, authorities);
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

---

### 📱 Multi-Factor Authentication Example

```java
// Custom Authentication Token for 2FA
public class TwoFactorAuthenticationToken 
        extends AbstractAuthenticationToken {
    
    private final User user;
    private String otpCode;
    
    public TwoFactorAuthenticationToken(User user) {
        super(null);
        this.user = user;
        setAuthenticated(false);  // Not fully authenticated yet
    }
    
    public TwoFactorAuthenticationToken(User user, String otpCode,
            Collection<? extends GrantedAuthority> authorities) {
        super(authorities);
        this.user = user;
        this.otpCode = otpCode;
        setAuthenticated(true);
    }
    
    @Override
    public Object getCredentials() { return otpCode; }
    
    @Override
    public Object getPrincipal() { return user; }
}

// OTP Authentication Provider
@Component
public class OtpAuthenticationProvider implements AuthenticationProvider {
    
    @Autowired
    private OtpService otpService;
    
    @Override
    public Authentication authenticate(Authentication auth) {
        TwoFactorAuthenticationToken token = 
            (TwoFactorAuthenticationToken) auth;
        
        User user = (User) token.getPrincipal();
        String otp = (String) token.getCredentials();
        
        if (!otpService.verifyOtp(user.getEmail(), otp)) {
            throw new BadCredentialsException("Invalid OTP");
        }
        
        List<GrantedAuthority> authorities = user.getRoles().stream()
            .map(r -> new SimpleGrantedAuthority(r.getName()))
            .collect(Collectors.toList());
        
        return new TwoFactorAuthenticationToken(user, otp, authorities);
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return TwoFactorAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

> **Summary:** Custom AuthenticationProvider complex scenarios ke liye use hota hai - 2FA, external systems, rate limiting. AuthenticationProvider interface implement karo aur Security config mein register karo.

---

## 13. Microservices Authentication

### 🌐 JWT in Microservices

```
┌─────────────────────────────────────────────────────┐
│                   API GATEWAY                        │
│              (JWT Validation)                        │
└────────────────────┬────────────────────────────────┘
                     │ Token Propagation
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│  User    │   │  Order   │   │  Product │
│ Service  │   │ Service  │   │ Service  │
└──────────┘   └──────────┘   └──────────┘
```

---

### 🚪 Gateway-Based Authentication

```java
// Gateway Security Config
@Configuration
public class GatewaySecurityConfig {
    
    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(
            ServerHttpSecurity http) {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeExchange(auth -> auth
                .pathMatchers("/auth/**").permitAll()
                .pathMatchers("/admin/**").hasRole("ADMIN")
                .anyExchange().authenticated()
            )
            .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()));
        return http.build();
    }
}

// application.yml for Gateway
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://USER-SERVICE
          predicates:
            - Path=/api/users/**
          filters:
            - TokenRelay
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**
          filters:
            - TokenRelay
```

---

### 🔄 Token Propagation

```java
// Feign Client with Token Propagation
@FeignClient(name = "user-service", configuration = FeignConfig.class)
public interface UserClient {
    @GetMapping("/api/users/{id}")
    UserDto getUserById(@PathVariable Long id);
}

@Configuration
public class FeignConfig {
    
    @Bean
    public RequestInterceptor requestInterceptor() {
        return template -> {
            ServletRequestAttributes attrs = 
                (ServletRequestAttributes) RequestContextHolder
                    .getRequestAttributes();
            
            if (attrs != null) {
                String token = attrs.getRequest()
                    .getHeader("Authorization");
                if (token != null) {
                    template.header("Authorization", token);
                }
            }
        };
    }
}
```

---

### 🔐 Service-to-Service Authentication

```java
// Internal service communication with service account
@Component
public class ServiceTokenProvider {
    
    @Value("${service.credentials.client-id}")
    private String clientId;
    
    @Value("${service.credentials.client-secret}")
    private String clientSecret;
    
    private String cachedToken;
    private Instant tokenExpiry;
    
    public String getServiceToken() {
        if (cachedToken == null || Instant.now().isAfter(tokenExpiry)) {
            refreshToken();
        }
        return cachedToken;
    }
    
    private void refreshToken() {
        // Call auth service for client credentials grant
        TokenResponse response = authClient.getToken(clientId, clientSecret);
        this.cachedToken = response.getAccessToken();
        this.tokenExpiry = Instant.now().plusSeconds(response.getExpiresIn() - 60);
    }
}
```

> **Summary:** Microservices mein API Gateway authentication handle karta hai. JWT tokens services ke beech propagate hote hain. Service-to-service ke liye client credentials use karo.

---

## 14. Security Best Practices

### 🔒 Password Hashing

```java
// ALWAYS use BCrypt with good strength
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);  // Min 10, recommended 12
}

// NEVER do this:
// ❌ MD5, SHA1, SHA256 (without salt)
// ❌ Plain text storage
// ❌ Custom hashing algorithms
// ❌ Weak BCrypt strength (<10)
```

---

### ⏰ Token Expiration Strategy

```
ACCESS TOKEN:
├── Duration: 15-30 minutes
├── Use: Every API call
└── Storage: Memory (not localStorage)

REFRESH TOKEN:
├── Duration: 7-30 days
├── Use: Get new access token
├── Storage: HttpOnly cookie
└── Rotation: New refresh token on each use

ID TOKEN (OIDC):
├── Duration: Same as access token
├── Use: Identity verification only
└── Storage: Memory
```

---

### 🛡️ CSRF & CORS

**CSRF (Cross-Site Request Forgery):**
```java
// Enable for stateful apps (sessions)
http.csrf(csrf -> csrf
    .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
    .ignoringRequestMatchers("/api/**")  // Disable for stateless APIs
);

// For SPAs
http.csrf(csrf -> csrf
    .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler())
);
```

**CORS (Cross-Origin Resource Sharing):**
```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://yourfrontend.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);
        
        UrlBasedCorsConfigurationSource source = 
            new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}

// In Security Config
http.cors(cors -> cors.configurationSource(corsConfigurationSource()));
```

---

### ⚠️ Common Security Mistakes

```
❌ Storing secrets in code
   ✅ Use environment variables or secret managers

❌ Logging sensitive data
   ✅ Never log passwords, tokens, or PII

❌ Exposing stack traces
   ✅ Use custom error handlers

❌ Overly permissive CORS
   ✅ Whitelist specific origins

❌ Ignoring security headers
   ✅ Add Content-Security-Policy, X-Frame-Options, etc.

❌ Not validating input
   ✅ Validate and sanitize all user input

❌ Using HTTP in production
   ✅ Always use HTTPS

❌ Long-lived tokens without rotation
   ✅ Implement token refresh and rotation
```

---

### 📋 Security Headers

```java
http.headers(headers -> headers
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("default-src 'self'; script-src 'self'"))
    .frameOptions(frame -> frame.deny())
    .xssProtection(xss -> xss.headerValue(
        XXssProtectionHeaderWriter.HeaderValue.ENABLED_MODE_BLOCK))
    .contentTypeOptions(Customizer.withDefaults())
    .referrerPolicy(ref -> ref
        .policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.STRICT_ORIGIN))
);
```

> **Summary:** Security basics follow karo - BCrypt pwd hashing, short token expiry, CSRF/CORS proper configure karo. Common mistakes avoid karo especially secrets handling aur input validation.

---

## 15. Interview Questions & Real Projects

### 💼 Common Interview Questions

**Basic Level:**

1. **Authentication vs Authorization mein kya difference hai?**
   > Authentication = Identity verify karna (Who are you?)
   > Authorization = Permissions check karna (What can you do?)

2. **JWT kya hai aur stateless kyun hai?**
   > JWT self-contained token hai jo user info contain karta hai.
   > Server kuch store nahi karta, isliye stateless hai.

3. **BCrypt kyun use karte hain?**
   > Salt automatically generate karta hai, one-way hashing hai, strength adjustable hai.

**Intermediate Level:**

4. **Security Filter Chain kaise kaam karta hai?**
   > Chain of filters jo request process karti hain. Pehle authentication filters, phir authorization.

5. **OAuth 2.0 ke 4 roles explain karo.**
   > Resource Owner (User), Client (App), Authorization Server (Google), Resource Server (API)

6. **Refresh Token kyun use karte hain?**
   > Access tokens short-lived hote hain. Refresh token se naya access token milta hai bina re-login ke.

**Advanced Level:**

7. **Custom AuthenticationProvider kab banate ho?**
   > Multiple auth sources, 2FA, external validation, legacy integration ke liye.

8. **Microservices mein token propagation kaise hota hai?**
   > Gateway validate karta hai, token header mein forward hota hai services ko.

9. **CSRF attack kya hai aur kaise prevent karte ho?**
   > Cross-site request forgery - CSRF token generate karo aur validate karo har state-changing request pe.

---

### 🚀 Mini Project Ideas

**Beginner:**
1. Simple login/registration with BCrypt
2. Role-based dashboard (USER, ADMIN)
3. Form-based auth with custom login page

**Intermediate:**
1. JWT auth with refresh tokens
2. OAuth2 login (Google + GitHub)
3. API Key management system
4. Password reset flow with email

**Advanced:**
1. Multi-tenant authentication
2. 2FA with TOTP (Google Authenticator)
3. Microservices auth with API Gateway
4. Enterprise SSO with LDAP/SAML

---

### 🏭 Production Tips

```
1. Secret Management
   - Use vault (HashiCorp Vault, AWS Secrets Manager)
   - Never commit secrets to Git
   - Rotate secrets regularly

2. Monitoring
   - Log authentication events
   - Alert on suspicious activity
   - Track failed login attempts

3. Rate Limiting
   - Limit login attempts per IP
   - Implement exponential backoff
   - Use CAPTCHA after failures

4. Token Management
   - Implement token blacklist for logout
   - Use short-lived access tokens
   - Secure refresh token storage

5. Infrastructure
   - Always use HTTPS
   - Enable security headers
   - Keep dependencies updated
   - Regular security audits
```

---

## 📝 Quick Reference Cheat Sheet

| Authentication Type | Use Case | Complexity |
|-------------------|----------|------------|
| Form-Based | Web apps with sessions | Low |
| HTTP Basic | Internal APIs, testing | Low |
| JWT | REST APIs, SPAs, Mobile | Medium |
| OAuth 2.0 | Third-party login | Medium-High |
| OIDC | Standard identity | Medium-High |
| API Key | Server-to-server | Low |
| LDAP | Enterprise, Active Directory | High |

---

## 🎯 Final Summary

```
1. Authentication = "Kaun ho tum?"
2. Authorization = "Kya kar sakte ho?"
3. JWT = Modern stateless auth
4. OAuth = Third-party login
5. Security Filter Chain = Request processing pipeline
6. BCrypt = Password hashing standard
7. RBAC = Role-based access control
8. Best Practices = HTTPS, short tokens, proper CORS
```

---

**Happy Learning! 🚀**

*Ye guide padhne ke baad aap Spring Security mein expert ban jaoge. Practice karo, projects banao, interviews crack karo!*

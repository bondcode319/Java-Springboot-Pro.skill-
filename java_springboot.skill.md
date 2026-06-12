---
name: java-springboot
description: >
  Senior-level Java & Spring Boot engineering assistant for Claude Code (claude-sonnet-4-6).
  Verified against Spring Boot 4.0.6 official documentation (docs.spring.io/spring-boot).
  Covers JVM internals, modern Java 8–25+, concurrency, collections internals, Spring Boot 4
  architecture, Spring Security + JWT, Spring Cloud microservices (Resilience4j, Spring Cloud
  Gateway, Micrometer Tracing), MyBatis/JPA/Hibernate, REST API design, RBAC permission
  systems, security audits, performance analysis, testing (incl. Testcontainers), GraalVM
  Native Image, container/Kubernetes deployment, and production-grade system design.
  Use when building, reviewing, debugging, or architecting any Java or Spring application.
when_to_use: >
  Use when user says: review this Java, Spring Boot, Spring Cloud, JVM, concurrency, HashMap,
  Hibernate, JWT, microservice, permission system, RBAC, analyse Java, debug Spring,
  write tests, performance issue, security audit, native image, GraalVM, Kubernetes,
  Docker, Kafka, Redis, Flyway, Lombok, MapStruct, Bean Validation, ArchUnit.
model: claude-sonnet-4-6
---

# Java & Spring Boot Senior Engineering Skill
> For Claude Code (claude-sonnet-4-6) · Version 3.0.0 · Verified against Spring Boot 4.0.6
> (https://docs.spring.io/spring-boot/index.html · June 2025)

---

## ⚠️ VERSION BASELINE — Read First

| Component            | Spring Boot 4.x (latest)       | Spring Boot 3.x (LTS)             |
|----------------------|--------------------------------|-------------------------------------|
| **Spring Boot**      | **4.0.6** (current stable)     | 3.5.x (latest 3.x stable)          |
| **Spring Framework** | **7.0.x**                      | 6.x                                 |
| **Java minimum**     | **17** — **Java 21 is primary production LTS** | 17 |
| **Servlet**          | **6.1** (Tomcat 11.0.x)        | 6.0 (Tomcat 10.1.x)                 |
| **Spring Security**  | **7.x**                        | 6.x                                 |
| **Hibernate**        | **7.x**                        | 6.x                                 |
| **JPA namespace**    | **`jakarta.persistence`** only | `jakarta.persistence` only          |
| **Gradle**           | 8.14+ or 9.x required         | 7.x+                                |
| **Maven**            | 3.6.3+                         | 3.5+                                |
| **GraalVM**          | 25 (Native Build Tools 0.11.5) | 22+                                 |

> `javax.persistence` is **gone** since Boot 3.0. Always use `jakarta.persistence`.
> Spring Cloud Sleuth is **retired** since Spring Cloud 2022.0. Use **Micrometer Tracing**.
> Netflix Hystrix, Ribbon, Zuul are **deprecated/retired**. Use Resilience4j, Spring Cloud LoadBalancer, Spring Cloud Gateway.
> `@MockBean` is **deprecated** in Spring Boot 3.4+. Use `@MockitoBean`.
> **Java 21** is the dominant enterprise production LTS as of 2025. Target it for new projects.

---

## Quick Triggers

| User says…                              | Action                                       |
|-----------------------------------------|----------------------------------------------|
| "review this code"                      | → Run **Part IV Code-Quality Checklist**     |
| "why is this slow"                      | → Run **Part VIII Performance**              |
| "security audit"                        | → Run **Part VI Security Audit**             |
| "explain how HashMap works"             | → Pull **Part I – Collections Internals**    |
| "design a permission system"            | → Pull **Part IX – Architecture Blueprints** |
| "help me with multithreading"           | → Pull **Part I – Concurrency**              |
| "Spring Cloud setup"                    | → Pull **Part II – Spring Cloud**            |
| "write tests"                           | → Pull **Part VII – Testing Strategy**       |
| "JVM tuning / Docker / k8s"             | → Pull **Part VIII – Performance**           |
| "native image / GraalVM"               | → Pull **Part XII – GraalVM & AOT**          |
| "Kafka / events / messaging"            | → Pull **Part XIII – Messaging**             |

---

## PART I — Modern Java Reference (8 → 25+)

### 1.1 Feature Timeline

| Version | LTS | Key Features                                                                           |
|---------|-----|----------------------------------------------------------------------------------------|
| **8**   | ✅  | Lambda, Stream API, Optional, default/static interface methods, java.time, CompletableFuture, Metaspace |
| **11**  | ✅  | HTTP Client (java.net.http), `var` in lambda params, String::strip/isBlank/lines/repeat, Files.readString/writeString |
| **14**  |     | Records (preview), `instanceof` pattern matching (preview), Helpful NPE messages       |
| **16**  |     | Records (final), `instanceof` pattern matching (final), `Stream.toList()`              |
| **17**  | ✅  | Sealed classes (final), Switch expressions (final)                                     |
| **21**  | ✅  | **Virtual Threads (final)**, Record Patterns, Pattern Matching switch (final), Sequenced Collections — **PRIMARY ENTERPRISE LTS** |
| **24**  |     | Class-File API (final), Stream Gatherers (final)                                       |
| **25**  | ✅  | **Structured Concurrency (final)**, **Scoped Values (final)**, Primitive types in patterns (preview) |

**Modern Java in Practice — Records, Sealed Classes, Pattern Matching**
```java
// Records as DTOs (Java 16+) — immutable, no boilerplate
public record UserDTO(Long id, String name, String email) {}
public record PageResult<T>(List<T> content, long total, int page, int size) {}
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email,
    @Size(min = 8) String password
) {}

// Sealed classes for domain modeling (Java 17+)
public sealed interface PaymentResult
    permits PaymentResult.Success, PaymentResult.Failure, PaymentResult.Pending {}

public record Success(String transactionId, BigDecimal amount) implements PaymentResult {}
public record Failure(String reason, int errorCode)             implements PaymentResult {}
public record Pending(String referenceId)                       implements PaymentResult {}

// Pattern matching switch (Java 21) — exhaustive type dispatch
String describe(PaymentResult result) {
    return switch (result) {
        case Success s  -> "Paid: " + s.transactionId();
        case Failure f  -> "Failed: " + f.reason();
        case Pending p  -> "Pending: " + p.referenceId();
    };
}

// Text blocks for test data (Java 15+)
String json = """
    {
        "name": "Alice",
        "email": "alice@example.com"
    }
    """;
```

### 1.2 JVM Memory Model & Garbage Collection

**Heap Structure**
```
┌─────────────────────────────────────────────────────────┐
│                        HEAP                             │
│  ┌──────────────────────┐   ┌────────────────────────┐  │
│  │    Young Generation  │   │    Old (Tenured) Gen   │  │
│  │  ┌──────┬──┬──┐      │   │                        │  │
│  │  │ Eden │S0│S1│      │   │  Long-lived objects    │  │
│  │  └──────┴──┴──┘      │   │  Major GC (expensive)  │  │
│  │  Minor GC (fast)     │   └────────────────────────┘  │
│  └──────────────────────┘                               │
└─────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────┐
│  Metaspace (native memory) — class metadata             │
│  Controlled by -XX:MaxMetaspaceSize                     │
└─────────────────────────────────────────────────────────┘
```

**GC Algorithm Selection Guide**

| GC           | JDK Default | Use Case                                   | Key Flag                    |
|--------------|-------------|---------------------------------------------|-----------------------------|
| **Serial**   | —           | Single-CPU, tiny heap (<200MB)              | `-XX:+UseSerialGC`          |
| **Parallel** | JDK 8       | Throughput-first, tolerate pauses           | `-XX:+UseParallelGC`        |
| **G1**       | JDK 9+      | Balanced latency + throughput, >4GB heap    | `-XX:+UseG1GC`              |
| **ZGC**      | JDK 15+     | Sub-millisecond pauses, large heaps         | `-XX:+UseZGC`               |
| **Shenandoah**| JDK 12+   | Sub-ms pauses, OpenJDK-only                 | `-XX:+UseShenandoahGC`      |

**GC Tuning Flags**
```bash
# G1 — recommended for most production services
-Xms4g -Xmx4g
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:ParallelGCThreads=8
-Xlog:gc*:file=/var/log/gc.log:time,uptime:filecount=5,filesize=20m   # Java 9+ unified logging

# ZGC — latency-sensitive services
-XX:+UseZGC
-XX:SoftMaxHeapSize=28g -Xmx30g

# ✅ NEVER use -XX:+PrintGCDetails — deprecated and removed in Java 9+
# ✅ Always use -Xlog:gc* instead
```

**Container-Aware JVM Flags (Docker / Kubernetes — REQUIRED in 2025)**
```bash
# JVM reads container cgroup limits automatically (Java 8u191+, Java 10+)
-XX:+UseContainerSupport   # enabled by default Java 10+

# Set heap as % of container memory (replaces fixed -Xmx in containers)
-XX:MaxRAMPercentage=75.0        # use 75% of container memory as max heap
-XX:InitialRAMPercentage=50.0    # start at 50%
-XX:MinRAMPercentage=25.0

# Typical k8s deployment
# container memory limit: 1Gi → JVM max heap ≈ 768MB
# ❌ DO NOT hardcode -Xmx in container images — it won't respect memory limits

# Thread stack size reduction (frees memory per thread)
-Xss256k    # default is 512k–1MB; 256k is safe for most apps

# Example Dockerfile CMD
CMD ["java",
     "-XX:+UseContainerSupport",
     "-XX:MaxRAMPercentage=75.0",
     "-XX:+UseZGC",
     "-jar", "app.jar"]
```

**ClassLoader Hierarchy**
```
Bootstrap ClassLoader  (jre/lib/rt.jar — null parent)
    └── Platform/Extension ClassLoader
            └── Application ClassLoader  (CLASSPATH)
                    └── Custom ClassLoaders
```
Three principles: **Delegation** (ask parent first), **Visibility** (child sees parent, not vice versa), **Uniqueness** (parent loads once).

### 1.3 Concurrency Deep Dive

**Thread Lifecycle**
```
NEW → RUNNABLE ←→ BLOCKED (waiting for monitor lock)
              ←→ WAITING  (Object.wait, LockSupport.park, Thread.join)
              ←→ TIMED_WAITING (wait(ms), sleep(ms), park(ns))
              → TERMINATED
```

**synchronized vs volatile vs Atomic**

| Mechanism      | Visibility | Atomicity (compound) | Mutual Exclusion | Use When                             |
|----------------|------------|----------------------|------------------|--------------------------------------|
| `volatile`     | ✅         | ❌                   | ❌               | Single flag, stop signal, DCL        |
| `synchronized` | ✅         | ✅                   | ✅               | Guarding shared mutable state        |
| `AtomicXxx`    | ✅         | ✅ (single var)      | ❌               | Counters, CAS operations             |
| `ReentrantLock`| ✅         | ✅                   | ✅               | Try-lock, timed lock, fair ordering  |

**DCL — correct pattern requires `volatile`**
```java
private volatile Singleton instance;
public Singleton getInstance() {
    if (instance == null) {
        synchronized (this) {
            if (instance == null) { instance = new Singleton(); }
        }
    }
    return instance;
}
```

**Singleton Patterns — ranked by preference**
```java
// 1. Best: Bill Pugh (lazy, thread-safe, no sync overhead)
public class Singleton {
    private Singleton() {
        if (SingletonHolder.INSTANCE != null) throw new IllegalStateException();
    }
    private static class SingletonHolder {
        private static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton getInstance() { return SingletonHolder.INSTANCE; }
    protected Object readResolve() { return getInstance(); }
}
// 2. Enum — reflection-proof, serialization-safe
public enum Singleton { INSTANCE; }
```

**Executor Framework**
```java
new ThreadPoolExecutor(
    corePoolSize, maximumPoolSize, keepAliveTime, TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(queueCapacity),
    new ThreadFactory() { ... },
    new CallerRunsPolicy()
);
// Task flow: corePoolSize → queue → maximumPoolSize → RejectedExecutionHandler
```

| Factory Method                     | Core | Max     | Queue              | Use Case                  |
|------------------------------------|------|---------|--------------------|---------------------------|
| `newSingleThreadExecutor()`        | 1    | 1       | Unbounded LinkedBQ | Sequential tasks          |
| `newFixedThreadPool(n)`            | n    | n       | Unbounded LinkedBQ | CPU-bound, stable load    |
| `newCachedThreadPool()`            | 0    | MAX_INT | SynchronousQueue   | Many short-lived tasks    |
| `newVirtualThreadPerTaskExecutor()`| —    | —       | —                  | I/O-bound (Java 21+)      |

**Virtual Threads (Java 21+)**
```java
// Spring Boot: spring.threads.virtual.enabled=true
// → SimpleAsyncTaskExecutor with virtual threads for @Async
// → SimpleAsyncTaskScheduler for @Scheduled
// ✅ Ideal for: DB calls, HTTP calls, file I/O
// ❌ Avoid: CPU-bound tasks, synchronized-block pinning (use ReentrantLock)
// ❌ Avoid: ThreadLocal abuse in pools (virtual threads are not pooled)

// Connection pool + virtual threads — size pool to DB connections, not threads
// spring.datasource.hikari.maximum-pool-size=20  (not 200!)
```

**Structured Concurrency (Java 25 — Final)**
```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Future<User>  userFuture  = scope.fork(() -> fetchUser(id));
    Future<Order> orderFuture = scope.fork(() -> fetchOrders(id));
    scope.join().throwIfFailed();
    return new Dashboard(userFuture.resultNow(), orderFuture.resultNow());
}
```

### 1.4 Collections Internals

**ArrayList**
```
Internal: Object[] elementData
Default: 10 | Growth: oldCapacity + (oldCapacity >> 1)  [~50%]
get(i): O(1) | add(end): O(1) amortized | add(index)/remove: O(n)
```

**HashMap (Java 8+)**
```
Default capacity: 16 | Load factor: 0.75 | Resizes at: capacity × 0.75
Collision: linked list → Red-Black tree when length ≥ 8 (TREEIFY_THRESHOLD)
Hash: key.hashCode() ^ (key.hashCode() >>> 16)
Index: (n-1) & hash  [bitwise AND — capacity always power of 2]
Null key: allowed (bucket 0)  |  Thread safe: ❌ use ConcurrentHashMap
```

**equals/hashCode in HashMap — 4 scenarios**

| equals | hashCode | Result |
|--------|----------|--------|
| not overridden | not overridden | Object identity — always different keys |
| overridden | not overridden | Contract violated → both inserted |
| not overridden | overridden | Collision chain → equals fails → both inserted |
| both correct | both correct | ✅ Equal objects = same key |

**ConcurrentHashMap (Java 8+)**
```
Java 7: 16 coarse Segment locks
Java 8: CAS for empty buckets + per-bucket synchronized (fine-grained)
         → read: lock-free  |  write: per-bucket lock
         → no null keys/values  |  fail-safe iterator
```

**Collection Decision Tree**
```
Ordered (insertion)?        → LinkedHashMap / LinkedHashSet
Sorted?                     → TreeMap / TreeSet  [O(log n)]
Concurrent?                 → ConcurrentHashMap / CopyOnWriteArrayList
Queue?                      → ArrayDeque
Blocking queue?             → LinkedBlockingQueue / ArrayBlockingQueue
Thread-safe list?           → CopyOnWriteArrayList (read-heavy) / ConcurrentLinkedQueue
Default map/list?           → HashMap / ArrayList
```

---

## PART II — Spring Boot 4 Architecture

### 2.1 Core Concepts

**@SpringBootApplication**
```java
@Configuration + @ComponentScan + @EnableAutoConfiguration
```

**Auto-Configuration internals (Boot 3+/4+)**
```
1. Triggers AutoConfigurationImportSelector
2. Reads META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
   (Boot 2.x used META-INF/spring.factories)
3. Each class gated by @Conditional:
   @ConditionalOnClass, @ConditionalOnMissingBean, @ConditionalOnProperty
4. User beans take priority → auto-config backs away
5. Debug: run with --debug → prints conditions report
```

**Spring Bean Lifecycle**
```
Instantiate → Inject deps → Aware interfaces → BeanPostProcessor.before()
→ @PostConstruct / afterPropertiesSet() → BeanPostProcessor.after() ← AOP proxy HERE
→ Bean in use → @PreDestroy / destroy()
```

**Bean Scopes**

| Scope       | Instances       | Use For                                  |
|-------------|-----------------|------------------------------------------|
| `singleton` | 1 per context   | Stateless services (default)             |
| `prototype` | New per request | Stateful beans                           |
| `request`   | 1 per HTTP req  | Per-request web data                     |
| `session`   | 1 per session   | User session data                        |

**@Transactional Gotchas**
```java
// ⚠️ Self-invocation bypasses proxy
public void process() { this.validate(); }  // ❌ 'this' is NOT the proxy
@Transactional public void validate() { }   // never called transactionally

// Fix: inject self or extract to separate bean
@Autowired private OrderService self;
public void process() { self.validate(); }  // ✅ goes through proxy

// ⚠️ Private methods silently ignored
@Transactional private void doWork() { }   // ❌ no transaction

// ⚠️ Only RuntimeException rolls back by default
@Transactional(rollbackFor = Exception.class)  // ✅
```

**Transaction Propagation**

| Propagation    | Behaviour                                                   |
|----------------|-------------------------------------------------------------|
| `REQUIRED`     | Join existing TX; create new if none **(default)**          |
| `REQUIRES_NEW` | Always new TX; suspend existing                             |
| `NESTED`       | Savepoint; nested rollback doesn't affect outer             |
| `SUPPORTS`     | Join if exists; non-TX otherwise                            |
| `MANDATORY`    | Must join existing TX; throw if none                        |
| `NOT_SUPPORTED`| Suspend TX; run non-transactionally                         |
| `NEVER`        | Must be non-TX; throw if TX exists                          |

**Spring AOP**
```
Aspect / JoinPoint (method execution) / Advice (@Before @After @Around @AfterReturning @AfterThrowing)
/ Pointcut / Target / Weaving (runtime — proxy creation at startup)

JDK proxy  → target implements interface
CGLIB proxy → concrete class (@Service, @Component, etc.)
```

### 2.2 HTTP Clients

> **Spring Boot 4 guidance:** Imperative → `RestClient` (preferred) | Reactive → `WebClient` | `RestTemplate` maintenance only

**RestClient (Spring 6.1 / Boot 3.2+ — preferred)**
```java
@Bean
RestClient restClient(RestClient.Builder builder) {
    return builder.baseUrl("https://api.example.com").build();
}

User user = restClient.get()
    .uri("/users/{id}", id)
    .retrieve()
    .body(User.class);
```

**HTTP Interface Clients (@HttpExchange — Spring 6.0 / Boot 3.0+)**
```java
@HttpExchange("/users")
public interface UserClient {
    @GetExchange("/{id}")   User getUser(@PathVariable Long id);
    @PostExchange           User create(@RequestBody UserDTO dto);
}

@Bean
UserClient userClient(RestClient.Builder builder) {
    RestClient restClient = builder.baseUrl("https://user-service").build();
    return HttpServiceProxyFactory
        .builderFor(RestClientAdapter.create(restClient)).build()
        .createClient(UserClient.class);
}
```

**WebClient (reactive)**
```java
@Service
public class MyService {
    private final WebClient webClient;
    public MyService(WebClient.Builder builder) {
        this.webClient = builder.baseUrl("https://example.org").build();
    }
    public Mono<Details> getDetails(String name) {
        return webClient.get().uri("/{name}/details", name)
            .retrieve().bodyToMono(Details.class);
    }
}
```

### 2.3 Boilerplate Reduction — Lombok & MapStruct

**Lombok (industry standard — used in virtually every enterprise project)**
```java
// Entity / domain object
@Data                       // @Getter + @Setter + @ToString + @EqualsAndHashCode
@Builder                    // fluent builder pattern
@NoArgsConstructor          // required by JPA
@AllArgsConstructor         // required by @Builder
@Entity
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String email;
}

// Immutable DTO with builder
@Value                       // all fields private final, no setters
@Builder
public class UserDTO {
    Long id;
    String name;
    String email;
}

// Service with SLF4J logger auto-injected
@Slf4j
@Service
@RequiredArgsConstructor     // constructor injection without @Autowired
public class UserService {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserDTO createUser(CreateUserRequest req) {
        log.info("Creating user: {}", req.name());
        // ...
    }
}
```

**MapStruct (standard DTO ↔ Entity mapping)**
```java
@Mapper(componentModel = "spring")
public interface UserMapper {

    UserDTO toDTO(User user);
    User toEntity(CreateUserRequest req);
    List<UserDTO> toDTOList(List<User> users);

    // Custom field mapping
    @Mapping(source = "department.name", target = "departmentName")
    @Mapping(target = "password", ignore = true)
    UserDTO toDetailDTO(User user);
}

// Usage (auto-injected by Spring)
@RequiredArgsConstructor
@Service
public class UserService {
    private final UserMapper userMapper;
    public UserDTO getUser(Long id) {
        return userMapper.toDTO(userRepository.findById(id).orElseThrow());
    }
}
```

### 2.4 Bean Validation (jakarta.validation)

```java
// Request DTO with validation
public record CreateUserRequest(
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50)
    String name,

    @Email(message = "Invalid email")
    @NotBlank
    String email,

    @NotBlank
    @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d)[A-Za-z\\d@$!]{8,}$",
             message = "Password must be 8+ chars with letter and digit")
    String password,

    @NotNull @Positive
    Integer age
) {}

// Controller — trigger validation with @Valid
@PostMapping("/users")
public ResponseEntity<UserDTO> createUser(@Valid @RequestBody CreateUserRequest req) {
    return ResponseEntity.status(201).body(userService.createUser(req));
}

// Custom validator
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
public @interface UniqueEmail {
    String message() default "Email already in use";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

@Component
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    @Autowired private UserRepository repo;
    @Override
    public boolean isValid(String email, ConstraintValidatorContext ctx) {
        return email == null || !repo.existsByEmail(email);
    }
}
```

### 2.5 Spring Security + JWT

**Security Filter Chain (Spring Security 6/7)**
```
Request
  → SecurityContextPersistenceFilter
  → [JwtAuthenticationFilter]  ← custom, before UsernamePasswordAuth
  → UsernamePasswordAuthenticationFilter
  → ExceptionTranslationFilter
  → AuthorizationFilter  ← replaces FilterSecurityInterceptor in SS 6+
Response
```

**JWT Filter**
```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                     FilterChain chain) throws ServletException, IOException {
        String header = req.getHeader("Authorization");
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(req, res); return;
        }
        try {
            Claims claims = jwtUtils.parseToken(header.substring(7));
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(
                    claims.getSubject(), null, parseAuthorities(claims));
            auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(req));
            SecurityContextHolder.getContext().setAuthentication(auth);
        } catch (JwtException e) {
            res.sendError(HttpServletResponse.SC_UNAUTHORIZED, e.getMessage()); return;
        }
        chain.doFilter(req, res);
    }
}
```

**Security Configuration (Boot 4 / Security 7)**
```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers("/actuator/health/**").permitAll()
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((req, res, e) ->
                    res.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Unauthorized"))
                .accessDeniedHandler((req, res, e) ->
                    res.sendError(HttpServletResponse.SC_FORBIDDEN, "Forbidden"))
            )
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

> **Alternative — Spring OAuth2 Resource Server (no custom filter)**
> ```yaml
> spring.security.oauth2.resourceserver.jwt.issuer-uri: https://my-auth-server.example.com
> ```

**RBAC permission format:** `{module}:{resource}:{action}` → `sys:user:add`, `sys:role:view`

### 2.6 Spring Cloud Microservices (Current Stack)

> ⚠️ **Retired — do NOT use:** Netflix Hystrix → Resilience4j | Ribbon → Spring Cloud LoadBalancer | Zuul → Spring Cloud Gateway | Sleuth → Micrometer Tracing

**Current Architecture**
```
External Client ──► Spring Cloud Gateway (reactive)
                         │  routes to lb://service-name
              ┌──────────┼──────────┐
              ▼          ▼          ▼
          Service A  Service B  Service C
              │          │          │
              └──────┬───┘          │
                     ▼              │
               Consul Registry ◄────┘
  OpenFeign → load-balanced HTTP
  Resilience4j → circuit breaking, retry, bulkhead, rate limiting
  Micrometer Tracing + OTLP/Zipkin → distributed tracing
  Spring Cloud Config + Bus → config management
```

**Resilience4j — Full Pattern Set**
```java
// 1. Circuit Breaker
@CircuitBreaker(name = "user-service", fallbackMethod = "getUserFallback")
public User getUser(Long id) { return userClient.getUser(id); }
public User getUserFallback(Long id, Exception e) {
    log.warn("CB open for user {}: {}", id, e.getMessage());
    return User.fallback(id);
}

// 2. Retry
@Retry(name = "user-service", fallbackMethod = "getUserFallback")
public User getUserWithRetry(Long id) { return userClient.getUser(id); }

// 3. Bulkhead (limit concurrent calls)
@Bulkhead(name = "user-service", type = Bulkhead.Type.SEMAPHORE)
public User getUserBulkhead(Long id) { return userClient.getUser(id); }

// 4. Rate Limiter
@RateLimiter(name = "user-service")
public User getUserRateLimited(Long id) { return userClient.getUser(id); }
```

```yaml
# application.yml — Resilience4j config
resilience4j:
  circuitbreaker:
    instances:
      user-service:
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 5s
        permitted-number-of-calls-in-half-open-state: 3
  retry:
    instances:
      user-service:
        max-attempts: 3
        wait-duration: 500ms
        retry-exceptions:
          - java.net.ConnectException
  bulkhead:
    instances:
      user-service:
        max-concurrent-calls: 20
  ratelimiter:
    instances:
      user-service:
        limit-for-period: 100
        limit-refresh-period: 1s
        timeout-duration: 0s
```

**Spring Cloud Gateway**
```java
@Bean
public RouteLocator routeLocator(RouteLocatorBuilder builder) {
    return builder.routes()
        .route("user-route", r -> r
            .path("/api/users/**")
            .filters(f -> f
                .stripPrefix(1)
                .addRequestHeader("X-Request-Source", "gateway")
                .requestRateLimiter(c -> c               // built-in rate limiting
                    .setRateLimiter(redisRateLimiter())
                    .setKeyResolver(userKeyResolver())))
            .uri("lb://user-service"))
        .build();
}

// JWT Global Filter
@Component
public class JwtGlobalFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders().getFirst("Authorization");
        if (token == null || !jwtUtils.isValid(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        return chain.filter(exchange);
    }
    @Override public int getOrder() { return -1; }
}
```

**Micrometer Tracing (replaces Sleuth)**
```yaml
management:
  tracing:
    sampling:
      probability: 0.1   # 10% in production; 1.0 for dev
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans
# Injects traceId + spanId into MDC, HTTP headers (W3C traceparent), Kafka headers
```

**@Observed — Automatic Metrics + Spans**
```java
// Requirements:
// 1. spring-boot-starter-actuator (micrometer-core included)
// 2. io.micrometer:micrometer-tracing-bridge-otel (or brave)
// 3. @EnableAspectJAutoProxy on a @Configuration class
//    (Spring Boot auto-configures this when spring-aspects is on classpath)

// Enable on configuration class
@Configuration
@EnableAspectJAutoProxy   // ✅ correct — NOT @EnableObservability (doesn't exist)
public class ObservabilityConfig {
    @Bean
    ObservedAspect observedAspect(ObservationRegistry registry) {
        return new ObservedAspect(registry);  // processes @Observed annotations
    }
}

@Service
@Observed(name = "user.service")
public class UserService {
    @Observed(name = "user.find", contextualName = "finding-user")
    public User findUser(Long id) {
        return userRepository.findById(id).orElseThrow(() -> new UserNotFoundException(id));
    }
}
// Generates automatically: timer metrics + trace spans for each annotated method
```

**Spring Events (in-process event-driven)**
```java
// Define event (record is idiomatic)
public record UserCreatedEvent(Long userId, String email, Instant createdAt) {}

// Publish
@Service
@RequiredArgsConstructor
public class UserService {
    private final ApplicationEventPublisher eventPublisher;

    public User createUser(CreateUserRequest req) {
        User user = userRepository.save(toEntity(req));
        eventPublisher.publishEvent(new UserCreatedEvent(user.getId(), user.getEmail(), Instant.now()));
        return user;
    }
}

// Listen (same JVM, synchronous by default)
@EventListener
public void onUserCreated(UserCreatedEvent event) {
    emailService.sendWelcome(event.email());
}

// Async listener (runs in @Async thread pool)
@Async
@EventListener
public void onUserCreatedAsync(UserCreatedEvent event) {
    analyticsService.track(event);
}

// Transactional listener (fires AFTER transaction commits)
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void afterUserCommit(UserCreatedEvent event) {
    cacheService.invalidateUserList();
}
```

---

## PART III — Data Layer

### 3.1 MyBatis Best Practices

```xml
<!-- ✅ #{param} = PreparedStatement (safe) | ❌ ${param} = string concat = SQL INJECTION -->

<select id="findUsers" resultType="User">
  SELECT * FROM sys_user
  <where>
    <if test="name != null and name != ''">
      AND name LIKE CONCAT('%', #{name}, '%')
    </if>
    <if test="status != null">AND status = #{status}</if>
  </where>
  ORDER BY create_time DESC
</select>

<!-- Batch insert -->
<insert id="batchInsert">
  INSERT INTO sys_user_role (user_id, role_id) VALUES
  <foreach collection="list" item="item" separator=",">
    (#{item.userId}, #{item.roleId})
  </foreach>
</insert>
```

**N+1 Fix**
```xml
<!-- ❌ Nested SELECT = N+1 -->
<association property="dept" select="selectDeptById" column="dept_id"/>

<!-- ✅ JOIN in one query -->
<select id="findUserWithDept" resultMap="userWithDeptMap">
  SELECT u.*, d.name AS dept_name
  FROM sys_user u LEFT JOIN sys_dept d ON u.dept_id = d.id
  WHERE u.id = #{id}
</select>
```

**PageHelper**
```java
try {
    PageHelper.startPage(pageNum, pageSize);   // ThreadLocal — set BEFORE query
    return userMapper.findAll(query);
} catch (Exception e) {
    PageHelper.clearPage();                    // prevent ThreadLocal leak
    throw e;
}
```

### 3.2 JPA / Hibernate (jakarta.persistence)

```java
import jakarta.persistence.*;   // ✅ NOT javax.persistence

@Entity
@Table(name = "sys_user", indexes = {
    @Index(name = "idx_username", columnList = "username", unique = true)
})
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String username;

    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    private List<UserRole> roles;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "dept_id")
    private Dept dept;
}
```

**N+1 Solutions**

| Solution             | When to Use                                  |
|----------------------|----------------------------------------------|
| `JOIN FETCH` in JPQL | Always need associated data                  |
| `@EntityGraph`       | Declarative, sometimes need it               |
| `@BatchSize(size=N)` | Collections in a loop                        |
| DTO projection / record | Read-only, partial fields                |

```java
@Query("SELECT u FROM User u JOIN FETCH u.roles WHERE u.id = :id")
Optional<User> findByIdWithRoles(@Param("id") Long id);

@EntityGraph(attributePaths = {"roles", "dept"})
Optional<User> findById(Long id);

// Record projection (Spring Data 3+)
interface UserSummary {
    Long getId();
    String getUsername();
    String getDeptName();
}
List<UserSummary> findAllProjectedBy();
```

**hbm2ddl.auto**

| Value       | Production? | Notes                                       |
|-------------|-------------|---------------------------------------------|
| `create`    | ❌ NEVER    | Drops all tables                            |
| `update`    | ⚠️ Risky   | Never drops columns                          |
| `validate`  | ✅          | Fails fast on schema mismatch               |
| `none`      | ✅          | Use Flyway / Liquibase                      |

### 3.3 Schema Migrations — Flyway (industry standard)

```sql
-- src/main/resources/db/migration/V1__create_user_table.sql
CREATE TABLE sys_user (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    username   VARCHAR(50)  NOT NULL,
    password   VARCHAR(100) NOT NULL,
    email      VARCHAR(100),
    dept_id    BIGINT,
    status     TINYINT      DEFAULT 1,
    created_at DATETIME     DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    UNIQUE KEY uk_username (username)
);

-- V2__add_user_avatar.sql
ALTER TABLE sys_user ADD COLUMN avatar VARCHAR(200);
```

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true    # for existing databases
    validate-on-migrate: true
    out-of-order: false          # enforce sequential versions
```

```
Naming: V{version}__{description}.sql
V1__init.sql → V2__add_user_avatar.sql → V3__create_role_table.sql
Never modify a committed migration — always add new ones
```

### 3.4 SQL & Database Design

**Index Strategy**
```sql
-- ✅ High-cardinality, frequently queried columns
CREATE INDEX idx_user_email ON sys_user(email);

-- ✅ Composite: most selective column first
CREATE INDEX idx_order_status_date ON orders(status, created_date);
-- ✅ Helps: WHERE status = ? AND created_date = ?
-- ❌ Doesn't help: WHERE created_date = ? (missing leading column)

-- ❌ Function on indexed column defeats index
WHERE YEAR(created_date) = 2023
-- ✅ Range scan
WHERE created_date BETWEEN '2023-01-01' AND '2023-12-31'
```

**EXPLAIN output**
```
key:        index used (NULL = full table scan ← bad)
rows:       estimated rows scanned
Extra:
  Using index    → covering index (very fast)
  Using filesort → extra sort step (add index)
  Using temporary → temp table (GROUP BY issue)
```

**Transaction Isolation Levels**

| Level             | Dirty | Non-Repeatable | Phantom | Default For     |
|-------------------|-------|----------------|---------|-----------------|
| READ UNCOMMITTED  | ✅    | ✅             | ✅      | —               |
| READ COMMITTED    | ❌    | ✅             | ✅      | Oracle, Postgres |
| REPEATABLE READ   | ❌    | ❌             | ✅ (InnoDB: ❌) | MySQL |
| SERIALIZABLE      | ❌    | ❌             | ❌      | —               |

**Distributed Locking (Redis — microservices critical pattern)**
```java
// Redisson (most popular Redis distributed lock library)
@Bean
public RedissonClient redissonClient() {
    Config config = new Config();
    config.useSingleServer().setAddress("redis://localhost:6379");
    return Redisson.create(config);
}

@Service @RequiredArgsConstructor
public class OrderService {
    private final RedissonClient redissonClient;

    public void processOrder(Long orderId) {
        RLock lock = redissonClient.getLock("order:lock:" + orderId);
        try {
            if (lock.tryLock(5, 30, TimeUnit.SECONDS)) {  // wait 5s, hold 30s
                // only one instance processes this order
                doProcessOrder(orderId);
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            if (lock.isHeldByCurrentThread()) lock.unlock();
        }
    }
}
```

---

## PART IV — Code Quality

### 4.1 SOLID Principles

- [ ] **S** One reason to change. Controller → HTTP only. Service → business logic only. Repository → persistence only.
- [ ] **O** New behaviour via new classes. Flag long if-else chains that grow per type.
- [ ] **L** Subclass replaces parent without breaking. No new checked exceptions, no stronger preconditions.
- [ ] **I** Clients depend only on methods they use. Split fat interfaces.
- [ ] **D** Depend on abstractions. Services use repository interfaces, not concrete classes.

### 4.2 Design Patterns

| Pattern        | Category    | Use When                                    | Java Example                     |
|----------------|-------------|---------------------------------------------|----------------------------------|
| Singleton      | Creational  | One instance per JVM                        | Bill Pugh / Enum                 |
| Factory Method | Creational  | Decouple creation from usage                | `BeanFactory`, `LoggerFactory`   |
| Builder        | Creational  | Complex object with many optional params    | Lombok `@Builder`                |
| Adapter        | Structural  | Incompatible interfaces                     | `Arrays.asList()`                |
| Decorator      | Structural  | Add behaviour without subclassing           | Spring AOP                       |
| Proxy          | Structural  | Control access                              | Spring AOP (JDK/CGLIB)           |
| Strategy       | Behavioural | Interchangeable algorithms, eliminate if-else | `Comparator`, payment providers|
| Observer       | Behavioural | Event-driven notification                   | `ApplicationEvent`               |
| Chain of Resp. | Behavioural | Pipeline of handlers                        | Filter chain                     |

### 4.3 Code Review Checklist

**HIGH — Fix before merge**
- [ ] Unchecked casts without `instanceof` guard
- [ ] NPE risk — use `Optional`, `@NonNull`, fail fast
- [ ] `catch (Exception e) { }` — silent swallow
- [ ] SQL string concatenation → **injection**
- [ ] `${param}` in MyBatis XML → **injection**
- [ ] Hardcoded secrets / credentials in source
- [ ] `@Transactional` on private method (silently ignored)
- [ ] Shared mutable state without synchronisation
- [ ] Resource not in try-with-resources
- [ ] N+1 query in a loop

**MEDIUM — Fix this sprint**
- [ ] Method > 30 lines; class > 300 lines
- [ ] `equals()` overridden but `hashCode()` not (or vice versa)
- [ ] Magic numbers/strings not extracted to constants
- [ ] Missing `@Valid` on `@RequestBody` parameters
- [ ] `Thread.sleep()` used for synchronisation
- [ ] `static` mutable fields in concurrent context
- [ ] `@MockBean` used in Boot 3.4+ (use `@MockitoBean`)
- [ ] Missing `@RequiredArgsConstructor` — field injection with `@Autowired` (prefer constructor injection)

**LOW — Before release**
- [ ] Poor naming; dead code; unused imports
- [ ] Missing Javadoc on public API
- [ ] Test coverage < 80% on business logic
- [ ] Inappropriate log level
- [ ] No migration file for schema change

### 4.4 Clean Code Anti-Patterns

```java
// ❌ God method → ✅ Compose
public void processOrder(Order o) { /* 200 lines */ }
// ✅
public void processOrder(Order o) {
    validator.validate(o);
    pricingService.calculateTotals(o);
    inventoryService.reserve(o);
    paymentService.charge(o);
    notificationService.sendConfirmation(o);
    orderRepository.save(o);
}

// ❌ Null return → ✅ Optional
public User find(Long id) { return mapper.selectById(id); }
// ✅
public Optional<User> find(Long id) { return Optional.ofNullable(mapper.selectById(id)); }

// ❌ Flag param → ✅ Explicit methods
public void sendEmail(String to, boolean isHtml) {}
// ✅
public void sendText(String to) {}
public void sendHtml(String to) {}
```

---

## PART V — REST API Design

### 5.1 REST Best Practices

```
✅  GET /api/v1/users          ← nouns, plural
✅  GET /api/v1/users/{id}/roles
❌  GET /api/v1/getUsers       ← verbs
❌  GET /api/v1/userRoles      ← camelCase (use kebab-case)
```

**HTTP Status Codes**

| Code | Meaning        | Use When                                           |
|------|----------------|----------------------------------------------------|
| 200  | OK             | GET, PUT, PATCH (with body)                        |
| 201  | Created        | POST — include `Location` header                   |
| 204  | No Content     | DELETE or PUT with no body                         |
| 400  | Bad Request    | Validation failure, malformed JSON                 |
| 401  | Unauthorized   | Missing/invalid auth token                         |
| 403  | Forbidden      | Authenticated but no permission                    |
| 404  | Not Found      | Resource doesn't exist                             |
| 409  | Conflict       | Duplicate, optimistic lock conflict                |
| 422  | Unprocessable  | Semantically invalid                               |
| 429  | Too Many Req.  | Rate limit exceeded                                |
| 500  | Server Error   | Never expose stack trace                           |

**Problem Details — RFC 7807 (Boot 3+)**
```yaml
spring.mvc.problemdetails.enabled: true
# Returns: { "type":"about:blank", "title":"Bad Request", "status":400, "detail":"...", "instance":"/api/users" }
```

**Response Envelope**
```java
public record Result<T>(int code, String msg, T data) {
    public static <T> Result<T> success(T data)          { return new Result<>(200, "success", data); }
    public static <T> Result<T> fail(String msg)         { return new Result<>(500, msg, null); }
    public static <T> Result<T> fail(int code, String m) { return new Result<>(code, m, null); }
}
```

**Idempotency Key Pattern (payments, orders)**
```java
@PostMapping("/orders")
public ResponseEntity<Result<OrderDTO>> createOrder(
    @RequestHeader("Idempotency-Key") String idempotencyKey,
    @Valid @RequestBody CreateOrderRequest req) {

    // Check if already processed
    Optional<Order> existing = orderRepository.findByIdempotencyKey(idempotencyKey);
    if (existing.isPresent()) {
        return ResponseEntity.ok(Result.success(orderMapper.toDTO(existing.get())));
    }
    Order order = orderService.createOrder(req, idempotencyKey);
    URI location = URI.create("/api/orders/" + order.getId());
    return ResponseEntity.created(location).body(Result.success(orderMapper.toDTO(order)));
}
```

**Global Exception Handler**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Result<Map<String, String>> handleValidation(MethodArgumentNotValidException e) {
        Map<String, String> errors = e.getBindingResult().getFieldErrors().stream()
            .collect(toMap(FieldError::getField, FieldError::getDefaultMessage));
        return Result.fail(400, "Validation failed");
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Result<Void> handleNotFound(ResourceNotFoundException e) {
        return Result.fail(404, e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Result<Void> handleGeneral(Exception e) {
        log.error("Unhandled exception", e);
        return Result.fail(500, "Internal server error");
    }
}
```

---

## PART VI — Security Audit

### 6.1 OWASP Top 10 — Java/Spring Checklist (2021 edition)

- [ ] **A01 Broken Access Control** — every endpoint has `@PreAuthorize`; extract user from JWT (never trust client); validate resource ownership
- [ ] **A02 Cryptographic Failures** — BCryptPasswordEncoder(12); never MD5/SHA1 for passwords; HTTPS everywhere; PII encrypted at rest
- [ ] **A03 Injection** — always `PreparedStatement` / parameterised queries / MyBatis `#{}`; never `${}`; no string concatenation in queries; validate/escape all inputs
- [ ] **A04 Insecure Design** — threat model early; no sensitive data in URLs; principle of least privilege; no debug endpoints in prod
- [ ] **A05 Security Misconfiguration** — Actuator protected; Swagger disabled in prod; `spring.security.debug=false`; CORS not `allowedOrigins("*")` with credentials; remove default credentials
- [ ] **A06 Vulnerable Components** — OWASP Dependency Check in CI; update deps each sprint; no CVEs in dependency tree
- [ ] **A07 Authentication Failures** — JWT validates `sig + exp + iss + aud`; rate-limit login; time-limited reset tokens; constant-time password comparison; same error for unknown user vs wrong password
- [ ] **A08 Software/Data Integrity** — sign docker images; verify artifact checksums; review GitHub Actions; no untrusted deserialization
- [ ] **A09 Security Logging** — log auth events (login ok/fail, permission denied); never log passwords/tokens/PII; include traceId; log to central SIEM
- [ ] **A10 SSRF** — validate/allowlist outgoing URLs; block internal IP ranges; no user-controlled URLs in server-side HTTP calls

### 6.2 JWT Security Checklist

```java
// ✅ Validate all claims
Claims claims = Jwts.parserBuilder()
    .setSigningKey(secretKey)
    .requireIssuer("my-app")
    .requireAudience("api")
    .build()
    .parseClaimsJws(token)    // ExpiredJwtException thrown automatically
    .getBody();

// ✅ Token lifetimes
// Access:  15–60 min  |  Refresh: 7–30 days (stored server-side Redis, rotated on use)

// ✅ Storage: HttpOnly cookie > localStorage (XSS can steal localStorage tokens)
```

---

## PART VII — Testing Strategy

### 7.1 Test Pyramid

```
         ┌─────────────────┐
         │   E2E Tests      │  ← ~5%
         └────────┬────────┘
          ┌───────┴───────┐
          │  Integration   │  ← @SpringBootTest, MockMvc, Testcontainers  ~20%
          └──────┬────────┘
     ┌───────────┴───────────┐
     │      Unit Tests        │  ← JUnit 5 + Mockito + AssertJ  ~75%
     └────────────────────────┘
```

### 7.2 Unit Testing (JUnit 5 + Mockito + AssertJ)

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock    private UserRepository  userRepository;
    @Mock    private PasswordEncoder passwordEncoder;
    @InjectMocks private UserServiceImpl userService;
    @Captor  private ArgumentCaptor<User> userCaptor;

    @Test
    @DisplayName("should hash password and persist on create")
    void shouldHashPasswordOnCreate() {
        given(passwordEncoder.encode("raw")).willReturn("$2a$12$hash");
        given(userRepository.save(any())).willAnswer(inv -> inv.getArgument(0));

        userService.createUser(new CreateUserRequest("alice", "alice@test.com", "raw", 30));

        verify(userRepository).save(userCaptor.capture());
        assertThat(userCaptor.getValue().getPassword()).isEqualTo("$2a$12$hash");
    }

    @Test
    void shouldThrowWhenNotFound() {
        given(userRepository.findById(99L)).willReturn(Optional.empty());
        assertThatThrownBy(() -> userService.getUser(99L))
            .isInstanceOf(ResourceNotFoundException.class)
            .hasMessageContaining("99");
    }

    @ParameterizedTest
    @CsvSource({"admin,true", "user,false"})
    void shouldCheckAdminRole(String role, boolean expected) {
        assertThat(RoleUtils.isAdmin(role)).isEqualTo(expected);
    }
}
```

### 7.3 Spring Boot Integration Testing

```java
// Full context — use @MockitoBean (Boot 3.4+), @MockBean deprecated
@SpringBootTest(webEnvironment = RANDOM_PORT)
@ActiveProfiles("test")
class UserControllerIT {
    @Autowired  private TestRestTemplate restTemplate;
    @MockitoBean private UserService userService;           // ✅ Boot 3.4+

    @Test void shouldReturnUser() {
        given(userService.getUser(1L)).willReturn(new UserDTO(1L, "alice", "alice@test.com"));
        ResponseEntity<Result> resp = restTemplate.getForEntity("/api/users/1", Result.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}

// Controller layer only
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired  private MockMvc mockMvc;
    @MockitoBean private UserService userService;

    @Test void shouldReturn404() throws Exception {
        given(userService.getUser(99L)).willThrow(new ResourceNotFoundException("Not found"));
        mockMvc.perform(get("/api/users/99"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.code").value(404));
    }
}

// JPA layer
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Sql("classpath:test-data.sql")
class UserRepositoryTest {
    @Autowired private UserRepository repo;
    @Test @Transactional
    void shouldFindByEmail() {
        repo.save(User.builder().username("bob").email("bob@test.com").build());
        assertThat(repo.findByEmail("bob@test.com")).isPresent();
    }
}
```

### 7.4 Testcontainers (Boot 3.1+)

```java
@SpringBootTest
@Testcontainers
class UserServiceIT {

    @Container
    @ServiceConnection    // ✅ zero-config: auto-sets datasource URL/credentials
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0");

    @Container
    @ServiceConnection
    static GenericContainer<?> redis = new GenericContainer<>("redis:7")
        .withExposedPorts(6379);

    @Autowired private UserService userService;

    @Test
    void shouldPersistAndCache() {
        User user = userService.createUser(new CreateUserRequest("alice", "a@test.com", "pass", 25));
        assertThat(userService.getUser(user.getId())).isNotNull();
    }
}
```

### 7.5 Architecture Tests — ArchUnit (2025 standard)

```java
@AnalyzeClasses(packages = "com.example")
class ArchitectureTest {

    @ArchTest
    ArchRule controllersShouldNotAccessRepositories = noClasses()
        .that().resideInAPackage("..controller..")
        .should().accessClassesThat()
        .resideInAPackage("..repository..");

    @ArchTest
    ArchRule servicesShouldBeAnnotated = classes()
        .that().resideInAPackage("..service..")
        .should().beAnnotatedWith(Service.class);

    @ArchTest
    ArchRule noFieldInjection = noFields()
        .should().beAnnotatedWith(Autowired.class)
        .because("Use constructor injection");

    @ArchTest
    ArchRule layeredArchitecture = layeredArchitecture()
        .consideringAllDependencies()
        .layer("Controller").definedBy("..controller..")
        .layer("Service").definedBy("..service..")
        .layer("Repository").definedBy("..repository..")
        .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
        .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller")
        .whereLayer("Repository").mayOnlyBeAccessedByLayers("Service");
}
```

### 7.6 Test Quality Rules

- [ ] Each test has one logical assertion concept
- [ ] Tests are independent — no shared mutable state
- [ ] Name: `should<Behaviour>When<Condition>`
- [ ] No `Thread.sleep()` — use Awaitility for async
- [ ] Business logic coverage ≥ 80%
- [ ] Use `application-test.yml` to isolate config
- [ ] Use `@MockitoBean` (not deprecated `@MockBean`) in Boot 3.4+
- [ ] Run ArchUnit checks in CI to enforce layering

---

## PART VIII — Performance

### 8.1 Code-Level Smells

```java
// ❌ String concat in loop → ✅ StringBuilder
String r = ""; for (String s : items) r += s;
StringBuilder sb = new StringBuilder(); for (String s : items) sb.append(s);

// ❌ Regex recompiled every call → ✅ static Pattern
private static final Pattern EMAIL = Pattern.compile("^[\\w.]+@[\\w.]+$");

// ❌ Filter in Java → ✅ Filter at DB
List<User> all = repo.findAll();
return all.stream().filter(u -> u.getDeptId().equals(id)).toList();
// ✅
return repo.findByDeptId(id);

// ❌ N+1 → ✅ JOIN
orders.forEach(o -> { User u = userRepo.findById(o.getUserId()); });
// ✅
List<OrderWithUser> orders = orderRepo.findAllWithUser();
```

### 8.2 JVM for Production

```bash
# Heap (bare metal / VM)
-Xms2g -Xmx2g   # equal initial/max

# Container/Kubernetes — use percentages instead of fixed sizes
-XX:+UseContainerSupport          # reads cgroup limits (default Java 10+)
-XX:MaxRAMPercentage=75.0         # 75% of container memory limit as max heap
-XX:InitialRAMPercentage=50.0

# GC logging
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime:filecount=5,filesize=20m

# OOM safety
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/dumps/
-XX:+ExitOnOutOfMemoryError       # let k8s restart the pod

# GC
-XX:+UseG1GC        # most services
-XX:+UseZGC         # latency < 1ms

# String deduplication (G1 only — reduces heap for duplicate Strings)
-XX:+UseStringDeduplication
```

**Spring Boot Startup Optimisation**
```yaml
spring:
  jmx:
    enabled: false           # disable JMX (saves ~200ms)
  main:
    lazy-initialization: true  # lazy beans (saves startup time, use carefully)
  mvc:
    pathmatch:
      use-suffix-pattern: false
```

**Pre-production checklist**
- [ ] `spring.datasource.hikari.maximum-pool-size=20` (not unbounded)
- [ ] Timeout set: `spring.datasource.hikari.connection-timeout=30000`
- [ ] Virtual threads: pool to DB connections not thread count
- [ ] `findAll()` never on large table without pagination
- [ ] MySQL slow query log: `slow_query_log=1, long_query_time=2`
- [ ] EXPLAIN on all critical queries — no full table scans
- [ ] `@Cacheable` on read-heavy, rarely-changing data
- [ ] `-XX:MaxRAMPercentage` set for all container deployments

---

## PART IX — Architecture Blueprints

### 9.1 RBAC Permission System

```sql
-- sys_user → sys_user_role → sys_role → sys_role_menu → sys_menu(perms)
-- perms format: sys:user:add  sys:role:view  sys:menu:delete

CREATE TABLE sys_user (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL UNIQUE,
    password   VARCHAR(100) NOT NULL COMMENT 'BCrypt',
    dept_id    BIGINT,
    status     TINYINT DEFAULT 1
);

CREATE TABLE sys_menu (
    id        BIGINT AUTO_INCREMENT PRIMARY KEY,
    parent_id BIGINT DEFAULT 0,
    name      VARCHAR(50)  NOT NULL,
    url       VARCHAR(200),
    perms     VARCHAR(500) COMMENT 'e.g. sys:user:add',
    type      TINYINT      COMMENT '0=dir 1=menu 2=button'
);
-- + sys_role, sys_dept, sys_user_role, sys_role_menu, sys_role_dept,
--   sys_dict, sys_config, sys_log, sys_login_log
```

**Permission Lookup Chain**
```
Login → load roles (via sys_user_role) → load perms (via sys_role_menu)
→ build GrantedAuthority list → cache in Redis (key: perms:{userId})
→ JWT issued with userId + role codes
→ Per-request: JWT verified → perms from Redis → @PreAuthorize evaluated
```

**Menu Tree Builder — O(n)**
```java
public List<MenuNode> buildTree(List<Menu> flat) {
    Map<Long, MenuNode> map = flat.stream().collect(toMap(Menu::getId, MenuNode::new));
    List<MenuNode> roots = new ArrayList<>();
    map.values().forEach(node -> {
        if (node.getParentId() == 0) roots.add(node);
        else Optional.ofNullable(map.get(node.getParentId()))
                     .ifPresent(p -> p.getChildren().add(node));
    });
    return roots;
}
```

### 9.2 Microservices Module Template

```
parent-pom/
  ├── pom.xml          (ALL versions here — child POMs have NO <version>)
  ├── common/          (Result, PageResult, BaseEntity, exceptions)
  ├── core/            (JWT utils, security utils, shared business code)
  ├── gateway/         (Spring Cloud Gateway — auth, routing, rate limiting)
  ├── admin/           (main service — users, roles, menus, logs)
  ├── backup/          (isolated — depends only on common)
  └── monitor/         (Spring Boot Admin dashboard)

Communication patterns:
  Sync            → Spring Cloud OpenFeign + Spring Cloud LoadBalancer
  Async events    → Apache Kafka / RabbitMQ
  Circuit break   → Resilience4j @CircuitBreaker
  Retry           → Resilience4j @Retry
  Rate limiting   → Resilience4j @RateLimiter / SCG RequestRateLimiter
  Tracing         → Micrometer Tracing + Zipkin/OTLP
  Config refresh  → Spring Cloud Config + Spring Cloud Bus
```

---

## PART X — Production Checklists

### 10.1 Kubernetes / Container Deployment

**Health Probes (Boot Actuator)**
```yaml
# application.yml
management:
  endpoint:
    health:
      probes:
        enabled: true           # enables /actuator/health/liveness and /readiness
      show-details: when-authorized
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

```yaml
# kubernetes deployment.yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 5
  failureThreshold: 3
```

**Custom Health Indicator**
```java
@Component
public class ExternalApiHealthIndicator implements HealthIndicator {
    private final RestClient restClient;

    @Override
    public Health health() {
        try {
            restClient.get().uri("/ping").retrieve().toBodilessEntity();
            return Health.up().withDetail("service", "external-api").build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("service", "external-api")
                .withException(e)
                .build();
        }
    }
}
```

**Graceful Shutdown**
```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s   # wait 30s for in-flight requests
```

### 10.2 Structured JSON Logging (Logback — industry standard)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
  <springProfile name="prod">
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
      <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        <!-- Micrometer Tracing auto-adds traceId and spanId to MDC -->
        <includeMdcKeyName>traceId</includeMdcKeyName>
        <includeMdcKeyName>spanId</includeMdcKeyName>
      </encoder>
    </appender>
    <root level="INFO"><appender-ref ref="JSON"/></root>
  </springProfile>

  <springProfile name="dev">
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
      <encoder>
        <pattern>%d{HH:mm:ss} [%thread] %-5level [%X{traceId}] %logger{36} - %msg%n</pattern>
      </encoder>
    </appender>
    <root level="DEBUG"><appender-ref ref="CONSOLE"/></root>
  </springProfile>
</configuration>
```

```
JSON log output:
{ "timestamp":"2025-06-03T09:00:00Z", "level":"INFO", "traceId":"abc123",
  "spanId":"def456", "logger":"UserService", "message":"User created: alice" }
```

### 10.3 Pre-Deployment Checklist

**Security**
- [ ] Actuator restricted: `management.endpoints.web.exposure.include=health,info,metrics,prometheus`
- [ ] Swagger disabled: `springdoc.swagger-ui.enabled=false` (prod profile)
- [ ] Secrets via env vars / Vault — zero hardcoded secrets
- [ ] HTTPS enforced end-to-end
- [ ] CORS origins explicitly allowlisted
- [ ] All queries parameterised
- [ ] BCrypt cost ≥ 12

**Reliability**
- [ ] HikariCP pool sized (not unbounded)
- [ ] All timeouts set (DB, HTTP client, Feign)
- [ ] Resilience4j circuit breakers on all downstream calls
- [ ] Graceful shutdown configured
- [ ] Liveness + readiness probes configured for k8s
- [ ] `-XX:+ExitOnOutOfMemoryError` set (let k8s restart)

**Observability**
- [ ] JSON structured logging in prod
- [ ] traceId/spanId in every log line (Micrometer auto-injects via MDC)
- [ ] Micrometer → Prometheus: `management.prometheus.metrics.export.enabled=true`
- [ ] Tracing sampling: `management.tracing.sampling.probability=0.1` in prod
- [ ] Dashboards: error rate, latency p99, GC pause, heap, thread pool saturation

**Data**
- [ ] `spring.jpa.hibernate.ddl-auto=validate` or `none`
- [ ] Flyway migrations applied (not manual SQL)
- [ ] DB backups automated and restoration tested
- [ ] Sensitive columns encrypted at rest

**Container**
- [ ] `-XX:MaxRAMPercentage=75.0` (not hardcoded `-Xmx`)
- [ ] `+UseContainerSupport` active
- [ ] Resource limits and requests set in k8s manifest
- [ ] Docker image uses non-root user

### 10.4 Multi-Environment Configuration

```yaml
# application.yml
spring:
  application.name: mango-admin
  profiles.active: ${SPRING_PROFILES_ACTIVE:dev}

---
spring:
  config.activate.on-profile: dev
  datasource.url: jdbc:mysql://localhost:3306/mango_dev
  jpa:
    hibernate.ddl-auto: update
    show-sql: true
logging.level.com.mango: DEBUG

---
spring:
  config.activate.on-profile: prod
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
  jpa:
    hibernate.ddl-auto: validate
    show-sql: false
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s   # merged into the same spring: block — no duplicate key
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  tracing:
    sampling:
      probability: 0.1
logging:
  level:
    root: WARN
    com.mango: INFO
```

---

## PART XI — Quick Reference Patterns

### 11.1 Annotations Cheat Sheet

| Annotation                     | Layer        | Purpose                                                     |
|--------------------------------|--------------|-------------------------------------------------------------|
| `@SpringBootApplication`       | Main         | @Configuration + @ComponentScan + @EnableAutoConfig         |
| `@RestController`              | Web          | @Controller + @ResponseBody                                 |
| `@Valid`                       | Web          | Trigger Bean Validation on @RequestBody                     |
| `@Service` / `@Repository`     | Service/Data | @Component specialisations                                  |
| `@Transactional`               | Service      | Declarative TX management                                   |
| `@RequiredArgsConstructor`     | Any          | Lombok constructor injection (replaces @Autowired on field) |
| `@Slf4j`                       | Any          | Lombok SLF4J logger injection                               |
| `@Builder` / `@Data` / `@Value`| Model        | Lombok boilerplate reduction                                |
| `@Mapper(componentModel="spring")`| Mapping   | MapStruct mapper Spring bean                                |
| `@Cacheable` / `@CacheEvict`   | Service      | Spring cache abstraction (enable with `@EnableCaching`)     |
| `@CacheConfig`                 | Service      | Default cache name for all @Cacheable on a class            |
| `@Scheduled`                   | Task         | Cron / fixed-rate scheduling (enable with `@EnableScheduling`) |
| `@Async`                       | Async        | Execute in task pool (enable with `@EnableAsync`)            |
| `@EnableCaching`               | Config       | Activates Spring's cache abstraction                        |
| `@EnableAsync`                 | Config       | Enables `@Async` method execution                           |
| `@EnableScheduling`            | Config       | Enables `@Scheduled` task execution                         |
| `@ConfigurationProperties`     | Config       | Type-safe prefixed property binding                         |
| `@Profile`                     | Config       | Bean active only in specified profile                       |
| `@ConditionalOnProperty`       | AutoConfig   | Load bean only if property set                              |
| `@RestControllerAdvice`        | Exception    | Global exception handler                                    |
| `@PreAuthorize`                | Security     | Method-level permission (SpEL)                              |
| `@Observed`                    | Observability| Auto-generate metrics + spans                               |
| `@HttpExchange`                | HTTP Client  | Declarative HTTP interface (Boot 3+)                        |
| `@ServiceConnection`           | Testing      | Auto-config Testcontainers (Boot 3.1+)                      |
| `@MockitoBean`                 | Testing      | Replace bean with mock in Spring context (Boot 3.4+)        |
| `@Aspect` / `@Around`          | AOP          | Aspect definition and advice                                |
| `@TransactionalEventListener`  | Events       | Fire after TX commits                                       |

### 11.2 Stream API — Senior Patterns

```java
// Grouping / counting
Map<String, List<User>> byDept   = users.stream().collect(groupingBy(User::getDept));
Map<String, Long>       counts   = users.stream().collect(groupingBy(User::getRole, counting()));

// Flat map
List<String> perms = roles.stream().flatMap(r -> r.getPermissions().stream()).distinct().toList();

// Map with duplicate handling
Map<Long, User> byId = users.stream()
    .collect(toMap(User::getId, identity(), (e, r) -> e));

// Java 16+ — unmodifiable
List<String> names = users.stream().map(User::getName).toList();

// Partition
Map<Boolean, List<User>> activeInactive = users.stream()
    .collect(partitioningBy(User::isActive));
```

### 11.3 CompletableFuture

```java
// Parallel tasks
var u = CompletableFuture.supplyAsync(() -> fetchUser(id));
var o = CompletableFuture.supplyAsync(() -> fetchOrders(id));
CompletableFuture.allOf(u, o).join();

// Chain + error handling
CompletableFuture.supplyAsync(() -> fetchData())
    .thenApply(data -> transform(data))
    .thenCompose(data -> saveAsync(data))
    .exceptionally(ex -> { log.error("Failed", ex); return "fallback"; })
    .orTimeout(5, TimeUnit.SECONDS);
```

---

## PART XII — GraalVM Native Image & AOT

```
Benefits: sub-second startup | 50–80% less memory | no JIT warm-up
Trade-offs: longer build, no runtime class loading, reflection needs hints
Requirements: GraalVM 25, Native Build Tools 0.11.5
```

```bash
mvn -Pnative native:compile            # build native
mvn spring-boot:build-image -Pnative   # OCI image via Cloud Native Buildpacks
```

```java
@ImportRuntimeHints(MyHints.class)
@SpringBootApplication
public class App { }

class MyHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader cl) {
        hints.reflection().registerType(MyEntity.class, MemberCategory.values());
        hints.serialization().registerType(TypeReference.of(MyDto.class));
    }
}
```

**Docker Compose Support (Boot 3.1+)**
```yaml
# compose.yml in project root — Boot auto-starts it in dev
services:
  mysql:
    image: mysql:8.0
    environment: { MYSQL_DATABASE: myapp, MYSQL_ROOT_PASSWORD: secret }
    ports: ["3306:3306"]
  redis:
    image: redis:7
    ports: ["6379:6379"]
```
```yaml
spring.docker.compose.lifecycle-management: start-and-stop
```

---

## PART XIII — Messaging (Kafka)

### Spring Kafka — Core Patterns

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        spring.json.trusted.packages: "com.example.events"
    consumer:
      group-id: ${spring.application.name}
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
    listener:
      ack-mode: MANUAL_IMMEDIATE   # manual ack for reliability
```

```java
// Producer
@Service @RequiredArgsConstructor @Slf4j
public class UserEventPublisher {
    private final KafkaTemplate<String, UserCreatedEvent> kafkaTemplate;

    public void publishUserCreated(User user) {
        UserCreatedEvent event = new UserCreatedEvent(user.getId(), user.getEmail(), Instant.now());
        kafkaTemplate.send("user.created", user.getId().toString(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) log.error("Failed to send event for user {}", user.getId(), ex);
                else log.info("Event sent: partition={}, offset={}",
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            });
    }
}

// Consumer with manual ack
@Component @Slf4j
public class UserCreatedConsumer {

    @KafkaListener(topics = "user.created", groupId = "${spring.application.name}")
    public void consume(
            @Payload UserCreatedEvent event,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            Acknowledgment ack) {
        try {
            log.info("Processing user.created: {}", event.userId());
            emailService.sendWelcome(event.email());
            ack.acknowledge();   // commit offset only on success
        } catch (Exception e) {
            log.error("Failed to process event", e);
            // don't ack → retry or goes to DLT
        }
    }
}

// Dead Letter Topic (auto-configured)
@Bean
public DefaultErrorHandler errorHandler(KafkaOperations<?, ?> template) {
    return new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(template),
        new FixedBackOff(1000L, 3)   // 3 retries, 1s apart
    );
}
```

---

## PART XIV — Spring AI (2025 Emerging Standard)

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      chat.options.model: gpt-4o
```

```java
// Spring AI 1.x: inject ChatClient.Builder (auto-configured), NOT ChatClient directly
@Configuration
public class AiConfig {
    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem("You are a helpful assistant.")
            .build();
    }
}

// Simple chat
@RestController @RequiredArgsConstructor
public class AiController {
    private final ChatClient chatClient;  // injected bean from above

    @GetMapping("/ai/summarize")
    public String summarize(@RequestParam String text) {
        return chatClient.prompt()
            .user("Summarize in 3 bullet points: " + text)
            .call()
            .content();
    }

    // Streaming response
    @GetMapping(value = "/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> stream(@RequestParam String text) {
        return chatClient.prompt()
            .user(text)
            .stream()
            .content();
    }
}

// RAG — Retrieval-Augmented Generation
@Service @RequiredArgsConstructor
public class DocumentSearchService {
    private final VectorStore vectorStore;
    private final ChatClient chatClient;

    public String askAboutDocuments(String question) {
        List<Document> docs = vectorStore.similaritySearch(
            SearchRequest.query(question).withTopK(5));
        String context = docs.stream().map(Document::getContent).collect(joining("\n"));
        return chatClient.prompt()
            .system("Answer only from the provided context:\n" + context)
            .user(question)
            .call()
            .content();
    }
}
```

---

## Appendix A — Senior Interview Reference

**JVM:** Why String immutable? GC generations? G1 vs ZGC vs Shenandoah? ClassLoader delegation?

**Concurrency:** Why wait/notify on Object? DCL + volatile? CountDownLatch vs CyclicBarrier? ConcurrentHashMap Java 7 vs 8? sleep() vs wait()?

**Collections:** HashMap.put() flow? When linked list → tree? fail-fast vs fail-safe? Why StringBuilder doesn't override equals?

**Spring:** BeanFactory vs ApplicationContext? @Transactional on private? Spring Security filter chain? RestClient vs WebClient vs @HttpExchange? Prototype-in-Singleton problem?

**Design Patterns:** Three Singleton breakers + fixes? Decorator vs Proxy? Strategy vs Template Method?

---

## Appendix B — Verified Version Matrix (June 2025)

| Technology          | Spring Boot 4.x (current)    | Spring Boot 3.x (LTS)     |
|---------------------|------------------------------|---------------------------|
| **Spring Boot**     | **4.0.6**                    | 3.5.x                     |
| **Spring Framework**| **7.0.x**                    | 6.x                       |
| **Java (primary)**  | **21 LTS** (min 17, max 26)  | 21 LTS (min 17)           |
| **Tomcat**          | **11.0.x (Servlet 6.1)**     | 10.1.x (Servlet 6.0)      |
| **Spring Security** | **7.x**                      | 6.x                       |
| **Hibernate**       | **7.x**                      | 6.x                       |
| **JPA namespace**   | `jakarta.persistence` only   | `jakarta.persistence` only|
| **GraalVM**         | **25**                       | 22+                       |
| **Gradle**          | **8.14+ or 9.x**             | 7.x+                      |
| **Maven**           | 3.6.3+                       | 3.5+                      |
| Lombok              | 1.18.30+                     | 1.18.30+                  |
| MapStruct           | 1.5.x                        | 1.5.x                     |
| MyBatis             | 3.5.x                        | 3.5.x                     |
| Flyway              | 10.x                         | 9.x / 10.x                |
| jjwt                | 0.11+ (io.jsonwebtoken)      | 0.11+                     |
| JUnit               | 5 (Jupiter)                  | 5 (Jupiter)               |
| Mockito             | 5.x                          | 5.x                       |
| Testcontainers      | 1.19+                        | 1.19+                     |
| Spring AI           | 1.x (2025)                   | 1.x                       |
| Kafka               | 3.7+                         | 3.6+                      |
| Resilience4j        | 2.x                          | 2.x                       |

---

## Token Optimisation Guide

1. **Load once per session** — stays in context
2. **Reference by section** — "apply Part IV checklist to this class"
3. **Batch reviews** — multiple classes in one prompt
4. **Sample don't read all** — "check 2-3 mapper files for N+1"
5. **Exit early** — "if no Kafka, skip Part XIII"

---

*Skill version: 3.0.0 · Audited June 2025 against Spring Boot 4.0.6 (docs.spring.io/spring-boot)*
*Stack: Java 21 LTS · Spring Boot 4.x · Spring Security 7 · Spring Framework 7 · Micrometer Tracing*
*Sources: Spring Boot official docs, JDK 8–25 source, Mango Platform architecture,*
*claude-code-java skill patterns, Grokking Java Developer Interview, Yano's Java Mind-Mapping series*
*Contribute: github.com/decebals/claude-code-java — follow SKILL_GUIDELINES.md*

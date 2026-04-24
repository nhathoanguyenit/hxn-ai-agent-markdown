---
name: java
description: |
  Java development guidance covering project structure, build tools (Maven/Gradle), 
  coding conventions, modern language features, testing (JUnit/Mockito), error handling, 
  and performance patterns. Activate when working on Java projects, writing Java code, 
  or setting up Java build configurations.
---

# Java Skill

Comprehensive guidance for Java development. This skill covers conventions, tools, and patterns for writing idiomatic, maintainable Java code.

## Project Structure

### Maven Standard Layout
```
project-root/
├── pom.xml                    # Maven build file
├── src/
│   ├── main/
│   │   ├── java/              # Production source code
│   │   │   └── com/example/
│   │   │       ├── Application.java
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       └── config/
│   │   └── resources/         # Properties, XML, YAML configs
│   │       ├── application.properties
│   │       └── logback.xml
│   └── test/
│       ├── java/              # Test source code
│       │   └── com/example/
│       │       ├── service/
│       │       └── controller/
│       └── resources/
└── README.md
```

### Gradle Standard Layout
```
project-root/
├── build.gradle[.kts]         # Gradle build file
├── settings.gradle[.kts]
├── gradlew / gradlew.bat
├── src/
│   ├── main/java/             # Same Maven-compatible structure
│   └── test/java/
└── README.md
```

### Package Naming
- Reverse domain: `com.company.project.module`
- All lowercase, no underscores
- Single purpose per package—no "utils" or "misc" packages

## Build Tools

### Maven Best Practices
- Use `properties` for version management in `<properties>` block
- Keep plugins minimal—only what you need
- Common plugins:
  ```xml
  <!-- maven-compiler-plugin for Java version -->
  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
      <release>21</release>
    </configuration>
  </plugin>
  <!-- maven-surefire-plugin for tests -->
  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
  </plugin>
  ```

### Gradle Best Practices
- Prefer Kotlin DSL (`build.gradle.kts`) over Groovy
- Use version catalogs (`libs.versions.toml`) for dependency management
- Enable Gradle Build Cache and parallel execution:
  ```kotlin
  // gradle.properties
  org.gradle.parallel=true
  org.gradle.caching=true
  ```

## Coding Conventions

Follow [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) or [Oracle Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html).

### Naming
| Element | Convention | Example |
|---------|-----------|---------|
| Class/Interface | PascalCase | `OrderService`, `PaymentGateway` |
| Method | camelCase | `calculateTotal()`, `findById()` |
| Variable | camelCase | `orderList`, `customerName` |
| Constant | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT_MS` |
| Enum | PascalCase (type), UPPER_SNAKE_CASE (values) | `OrderStatus.PENDING` |
| Package | all lowercase | `com.example.order.service` |
| Type Parameter | Single uppercase letter | `<T>`, `<E>`, `<K, V>` |

### Formatting
- Indent: 4 spaces (not tabs)
- Line length: max 120 characters
- Braces: Egyptian style (same line)
- One blank line between methods
- Javadoc on all public API methods

## Modern Java Features (17+)

Prefer modern Java idioms over legacy patterns:

| Legacy | Modern Replacement |
|--------|-------------------|
| Manual getter/setter/constructor | `record` classes |
| `@Data` / `@Value` Lombok | `record` for data carriers; Lombok only when records don't suffice |
| `String.format()` | `String.formatted()` / `STR."..."` (preview in 21+) |
| `if (x instanceof String)` | Pattern matching: `if (x instanceof String s)` |
| Switch statements | Switch expressions with `->` |
| `null` checks | `Optional` (for return types only, not fields/params) |
| `new ArrayList<>()` | `List.of()`, `Set.of()`, `Map.of()` for immutable collections |
| `Stream.of(x).collect(...)` | `Stream.toList()` (Java 16+) |
| `StringBuilder` in simple cases | Text blocks with `"""` |
| `@ToString`, `@EqualsAndHashCode` | `record` |
| Constructor overloads | `@Builder` (Lombok) or static factory methods |

### Records
```java
// Good: immutable data carrier
public record OrderItem(String productId, int quantity, BigDecimal price) {}

// Usage
var item = new OrderItem("PROD-123", 2, new BigDecimal("29.99"));
item.productId();  // accessor, not getProductId()
```

### Pattern Matching
```java
// instanceof pattern matching
if (obj instanceof String s && !s.isEmpty()) {
    System.out.println(s.toLowerCase());
}

// Switch expressions
return switch (order.status()) {
    case PENDING -> "Awaiting payment";
    case SHIPPED -> "On its way";
    case DELIVERED -> "Received";
    case CANCELLED -> "Cancelled";
};
```

### Sealed Classes (when appropriate)
```java
public sealed interface Payment permits CreditCardPayment, PayPalPayment, CryptoPayment {}
public record CreditCardPayment(String last4, String brand) implements Payment {}
public record PayPalPayment(String email) implements Payment {}
public record CryptoPayment(String walletAddress, String currency) implements Payment {}
```

## Error Handling

### Guidelines
- Use **checked exceptions** for recoverable conditions (caller can retry/fallback)
- Use **unchecked exceptions** (RuntimeException) for programming errors
- Never swallow exceptions with empty catch blocks
- Never use exceptions for control flow
- Wrap low-level exceptions in domain-specific exceptions

```java
// Good: domain-specific checked exception
public class PaymentProcessingException extends Exception {
    public PaymentProcessingException(String message, Throwable cause) {
        super(message, cause);
    }
}

// Usage
public void processPayment(Order order) throws PaymentProcessingException {
    try {
        paymentGateway.charge(order.total());
    } catch (GatewayTimeoutException e) {
        throw new PaymentProcessingException("Payment gateway timeout", e);
    }
}
```

### Try-with-Resources (always for Closeable)
```java
// Always prefer this over manual close()
try (var reader = Files.newBufferedReader(path);
     var writer = Files.newBufferedWriter(outputPath)) {
    // use reader and writer
} // auto-closed in reverse order
```

## Logging

- Use SLF4J API with parameterized logging
- Prefer `log.info("User {} processed order {}", userId, orderId)` over string concatenation
- Log levels: ERROR (broken), WARN (unexpected but handled), INFO (important events), DEBUG (diagnostic), TRACE (verbose)

```java
private static final Logger log = LoggerFactory.getLogger(OrderService.class);

// Parameterized — no string concat cost when level is disabled
log.info("Processing order {} for customer {}", orderId, customerId);
```

## Testing

### JUnit 5
- Use `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`
- Use `@DisplayName` for human-readable test descriptions
- Use `@Nested` for grouping related tests
- Follow Arrange-Act-Assert pattern

```java
@DisplayName("OrderService")
class OrderServiceTest {
    
    @Nested
    @DisplayName("applyDiscount()")
    class ApplyDiscount {
        
        @Test
        @DisplayName("applies 10% discount for orders over $100")
        void discountForLargeOrders() {
            // Arrange
            var order = new Order("CUST-1", List.of(new OrderItem("SKU-1", 5, new BigDecimal("25.00"))));
            
            // Act
            orderService.applyDiscount(order);
            
            // Assert
            assertThat(order.discountedTotal()).isEqualByComparingTo(new BigDecimal("112.50"));
        }
        
        @Test
        @DisplayName("throws exception for null order")
        void throwsOnNullOrder() {
            assertThrows(IllegalArgumentException.class, () -> orderService.applyDiscount(null));
        }
    }
}
```

### Mockito
- Use `@ExtendWith(MockitoExtension.class)` for JUnit 5
- Use `@Mock` for dependencies, `@InjectMocks` for the class under test
- Use `@Captor` for argument capturing
- Favor `verify()` over `times()` where possible

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {
    
    @Mock
    private PaymentGateway gateway;
    
    @Mock
    private NotificationService notificationService;
    
    @InjectMocks
    private PaymentService paymentService;
    
    @Test
    @DisplayName("notifies customer on successful payment")
    void notifiesOnSuccess() {
        var payment = new Payment("PAY-1", new BigDecimal("99.99"));
        when(gateway.charge(any())).thenReturn(PaymentResult.success("TXN-123"));
        
        paymentService.process(payment);
        
        verify(gateway).charge(payment);
        verify(notificationService).sendPaymentConfirmation(eq("CUST-1"), anyString());
        verifyNoMoreInteractions(gateway, notificationService);
    }
}
```

### AssertJ (preferred over JUnit assertions)
- Provides fluent, readable assertions
- Rich type-specific assertions (e.g., `isEqualByComparingTo()` for BigDecimal)

```java
import static org.assertj.core.api.Assertions.*;

assertThat(actual)
    .isNotNull()
    .extracting(Order::status)
    .isEqualTo(OrderStatus.CONFIRMED);

assertThatThrownBy(() -> service.process(null))
    .isInstanceOf(IllegalArgumentException.class)
    .hasMessageContaining("order must not be null");
```

### Test Coverage Guidelines
- Unit test ALL public methods (edge cases + happy path + error paths)
- Integration tests for external dependencies (DB, REST APIs, message queues)
- Use `@SpringBootTest` sparingly—prefer sliced test annotations (`@WebMvcTest`, `@DataJpaTest`)
- Aim for meaningful coverage, not 100% line coverage

## Dependency Injection (Spring)

- Favor **constructor injection** over field injection
- Use `final` fields for injected dependencies
- Keep constructors simple—no logic, just assignment

```java
// Good: constructor injection with final fields
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentService paymentService;
    
    public OrderService(OrderRepository orderRepository, PaymentService paymentService) {
        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }
}
```

- Annotations: `@Service`, `@Repository`, `@Controller`/`@RestController`, `@Component`
- Avoid `@Autowired` when using constructor injection (it's implicit since Spring 4.3)

## Performance Patterns

- Prefer `ArrayList` over `LinkedList` unless frequent insertions/removals in the middle
- Use `StringBuilder` for concatenation in loops
- Use primitive streams (`IntStream`, `LongStream`, `DoubleStream`) to avoid boxing
- Cache expensive computations with `record` or `Map#computeIfAbsent`
- Know your collections: `EnumSet`/`EnumMap` for enums, `LinkedHashMap` for insertion order
- Use `@Value` in configuration or properties, not in domain models

## Lombok (use judiciously)

```java
// Acceptable: @Slf4j for logging, @Builder for complex construction
@Slf4j
@Builder
public class SearchRequest {
    @NonNull private String query;
    private int page;
    @Builder.Default private int size = 20;
}
```

Do NOT use Lombok when a `record` would suffice. Lombok introduces a compile-time dependency and IDE friction.

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Calling `new Date()` or `System.currentTimeMillis()` directly | Use `Instant.now()` or `Clock` injection |
| `double`/`float` for money | Use `BigDecimal` with `String` constructor |
| Mutable collections returned from getters | Return `Collections.unmodifiableList()` or `List.copyOf()` |
| `@Transactional` on everything | Apply only where atomicity matters (service layer, not repository) |
| `null` as method return value | Use `Optional` or throw meaningful exception |
| Giant `if-else` chains | Use polymorphism, switch expressions, or Strategy pattern |
| Ignoring `equals()`/`hashCode()` contract | Use `record`, `@Data`, or generate with IDE |
| Unclosed resources | Always use try-with-resources |
| Hardcoded config values | Externalize to `application.properties` / environment variables |

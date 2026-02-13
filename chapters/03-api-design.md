# Глава 3. Проектирование API

> API — контракт между клиентом и сервером. Правильное проектирование API критически важно для масштабируемости и удобства системы.

---

## 3.1 CRUD и ресурсы

```mermaid
graph LR
    C[Create<br/>POST] --> Resource[(Resource)]
    R[Read<br/>GET] --> Resource
    U[Update<br/>PUT/PATCH] --> Resource
    D[Delete<br/>DELETE] --> Resource
```

При проектировании API:
1. Определите **ресурсы** (существительные): users, posts, orders, payments
2. Определите **операции** (HTTP-методы) над ними
3. Определите **связи** между ресурсами: `/users/{id}/posts`

---

## 3.2 REST API

```mermaid
graph TD
    Client[Client] -->|GET /api/v1/posts?page=1&size=20| GW[API Gateway]
    Client -->|POST /api/v1/posts| GW
    Client -->|PUT /api/v1/posts/123| GW
    Client -->|DELETE /api/v1/posts/123| GW
    GW --> Service[Post Service]
    Service --> DB[(Database)]
```

| Метод | Операция | Идемпотентный | Пример |
|-------|----------|:------------:|--------|
| **GET** | Чтение | ✅ | `GET /api/v1/users/42` |
| **POST** | Создание | ❌ | `POST /api/v1/users` |
| **PUT** | Полная замена | ✅ | `PUT /api/v1/users/42` |
| **PATCH** | Частичное обновление | ❌ | `PATCH /api/v1/users/42` |
| **DELETE** | Удаление | ✅ | `DELETE /api/v1/users/42` |

```java
@RestController
@RequestMapping("/api/v1/posts")
public class PostController {

    @GetMapping
    public Page<PostDto> getPosts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(required = false) String authorId) {
        return postService.findPosts(authorId, PageRequest.of(page, size));
    }

    @GetMapping("/{postId}")
    public PostDto getPost(@PathVariable String postId) {
        return postService.findById(postId);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PostDto createPost(@Valid @RequestBody CreatePostRequest request) {
        return postService.create(request);
    }

    @PutMapping("/{postId}")
    public PostDto updatePost(@PathVariable String postId,
                              @Valid @RequestBody UpdatePostRequest request) {
        return postService.update(postId, request);
    }

    @DeleteMapping("/{postId}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletePost(@PathVariable String postId) {
        postService.delete(postId);
    }
}
```

### HTTP Status Codes

| Код | Значение | Когда использовать |
|-----|----------|--------------------|
| 200 | OK | Успешное чтение / обновление |
| 201 | Created | Ресурс создан |
| 204 | No Content | Успешное удаление |
| 400 | Bad Request | Ошибка валидации |
| 401 | Unauthorized | Не авторизован |
| 403 | Forbidden | Нет прав доступа |
| 404 | Not Found | Ресурс не найден |
| 409 | Conflict | Конфликт (дубликат, race condition) |
| 429 | Too Many Requests | Rate limit превышен |
| 500 | Internal Server Error | Ошибка сервера |

---

## 3.3 Under-fetching и Over-fetching

```mermaid
graph TD
    subgraph "Over-fetching"
        C1[Клиент: нужно только имя] -->|GET /users/42| S1[Сервер возвращает<br/>ВСЕ 50 полей пользователя 💾]
    end
    
    subgraph "Under-fetching (N+1)"
        C2[Клиент: нужен пост + автор + комментарии]
        C2 -->|1. GET /posts/1| S2a[Пост]
        C2 -->|2. GET /users/5| S2b[Автор]
        C2 -->|3. GET /posts/1/comments| S2c[Комментарии]
        S2c -->|4. GET /users/8| S2d[Автор комментария 1]
        S2c -->|5. GET /users/9| S2e[Автор комментария 2]
    end
```

**Решения:**
- **Field selection:** `GET /users/42?fields=id,name,avatar`
- **Expand/Include:** `GET /posts/1?expand=author,comments`
- **GraphQL** — клиент запрашивает только нужные поля
- **BFF (Backend For Frontend)** — отдельный API для каждого клиента

---

## 3.4 REST vs gRPC vs GraphQL

```mermaid
graph LR
    subgraph "REST"
        R_C[Client] -->|HTTP/1.1 JSON| R_S[Server]
    end
    
    subgraph "gRPC"
        G_C[Client] -->|HTTP/2 Protobuf| G_S[Server]
    end
    
    subgraph "GraphQL"
        Q_C[Client] -->|HTTP POST<br/>Query Language| Q_S[Server]
    end
```

| Характеристика | REST | gRPC | GraphQL |
|----------------|------|------|---------|
| **Протокол** | HTTP/1.1, JSON | HTTP/2, Protobuf | HTTP, JSON |
| **Контракт** | OpenAPI / Swagger | .proto файлы | Schema + Types |
| **Streaming** | Ограничен (SSE) | Bidirectional | Subscriptions |
| **Кодогенерация** | Частично | Полная | Полная |
| **Размер payload** | Большой (JSON) | Маленький (binary) | Гибкий |
| **Browser support** | Нативный | Нужен grpc-web | Нативный |
| **Когда** | Public API, CRUD | Микросервисы, low latency | Mobile BFF, сложные графы |

---

## 3.5 Real-time паттерны

```mermaid
sequenceDiagram
    participant Client
    participant Server
    
    rect rgb(240, 248, 255)
    Note over Client,Server: Polling
    loop Каждые N секунд
        Client->>Server: GET /updates
        Server-->>Client: 200 (данные или пусто)
    end
    end
    
    rect rgb(245, 255, 245)
    Note over Client,Server: Long Polling
    Client->>Server: GET /updates
    Note over Server: Держит соединение<br/>до появления данных...
    Server-->>Client: 200 (данные)
    Client->>Server: GET /updates (повторяет)
    end
    
    rect rgb(255, 245, 245)
    Note over Client,Server: SSE (Server-Sent Events)
    Client->>Server: GET /stream (Accept: text/event-stream)
    Server-->>Client: event: update\ndata: {...}
    Server-->>Client: event: update\ndata: {...}
    Server-->>Client: event: update\ndata: {...}
    Note over Client,Server: Односторонний канал
    end
    
    rect rgb(255, 255, 240)
    Note over Client,Server: WebSocket
    Client->>Server: Upgrade: websocket
    Server-->>Client: 101 Switching Protocols
    Client->>Server: Сообщение
    Server-->>Client: Сообщение
    Client->>Server: Сообщение
    Note over Client,Server: Полнодуплексный канал
    end
```

| Паттерн | Направление | Latency | Overhead | Когда использовать |
|---------|-------------|---------|----------|-------------------|
| **Polling** | Client → Server | Высокая (интервал) | Высокий (лишние запросы) | Простые дашборды, legacy |
| **Long Polling** | Client → Server | Средняя | Средний | Уведомления, совместимость |
| **SSE** | Server → Client | Низкая | Низкий | Ленты, уведомления, стримы |
| **WebSocket** | Bidirectional | Очень низкая | Минимальный | Чаты, игры, трейдинг |

### WebSocket + STOMP (Spring Boot)

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic", "/queue");
        config.setApplicationDestinationPrefixes("/app");
    }
    
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOrigins("*").withSockJS();
    }
}

@Controller
public class ChatController {
    @MessageMapping("/chat.send")        // Client → /app/chat.send
    @SendTo("/topic/messages")           // Broadcast → /topic/messages
    public ChatMessage send(ChatMessage message) {
        return message;
    }
}
```

---

## 3.6 Версионирование API

```mermaid
graph TD
    Client_v1[Client v1] -->|/api/v1/users| GW[API Gateway]
    Client_v2[Client v2] -->|/api/v2/users| GW
    GW -->|v1| Service_v1[Users Service v1]
    GW -->|v2| Service_v2[Users Service v2]
```

| Подход | Пример | Плюсы | Минусы |
|--------|--------|-------|--------|
| **URL path** | `/api/v1/users` | Просто, очевидно | Меняются URL |
| **Header** | `Accept: application/vnd.api.v2+json` | Чистые URL | Неявно |
| **Query param** | `/api/users?version=2` | Просто | Не семантично |

> **Рекомендация:** URL path — самый распространённый и понятный.

---

## 3.7 Идемпотентность

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant DB
    
    Client->>Server: POST /payments<br/>Idempotency-Key: abc-123
    Server->>DB: Сохранить ключ abc-123 + результат
    Server-->>Client: 201 Created {id: 1, amount: 100}
    
    Note over Client,Server: Сетевой сбой!<br/>Клиент не получил ответ
    
    Client->>Server: POST /payments<br/>Idempotency-Key: abc-123 (повтор!)
    Server->>DB: Найти по ключу abc-123
    DB-->>Server: Уже существует!
    Server-->>Client: 201 Created {id: 1, amount: 100}<br/>(тот же результат, без повторной обработки)
```

```java
@PostMapping("/payments")
public ResponseEntity<Payment> createPayment(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @RequestBody PaymentRequest request) {
    
    // Проверяем, был ли уже такой запрос
    Optional<Payment> existing = idempotencyStore.find(idempotencyKey);
    if (existing.isPresent()) {
        return ResponseEntity.ok(existing.get()); // возвращаем сохранённый результат
    }
    
    Payment payment = paymentService.process(request);
    idempotencyStore.save(idempotencyKey, payment, Duration.ofHours(24));
    return ResponseEntity.status(HttpStatus.CREATED).body(payment);
}
```

---

## 3.8 Pagination

```mermaid
graph LR
    subgraph "Offset-based"
        O1["GET /posts?page=3&size=20<br/>→ OFFSET 40 LIMIT 20"]
        O1 -->|⚠️ Медленно на больших offset| DB1[(DB)]
    end
    
    subgraph "Cursor-based"
        C1["GET /posts?after=post_id_40&size=20<br/>→ WHERE id > 40 LIMIT 20"]
        C1 -->|✅ Быстро всегда| DB2[(DB)]
    end
```

| Подход | Плюсы | Минусы |
|--------|-------|--------|
| **Offset** | Простой, можно прыгать на страницу | Медленный на больших offset, дубликаты при вставке |
| **Cursor** | Стабильная производительность | Нельзя прыгнуть на страницу N |

---

[⬅ Кэширование](02-caching.md) | [Далее: Observability ➡](04-observability.md)

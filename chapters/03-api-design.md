# Глава 3. Проектирование API

> API — контракт между клиентом и сервером. Правильное проектирование API критически важно для масштабируемости и удобства системы.

---

## 3.1 CRUD и ресурсы

RESTful API строится вокруг концепции ресурсов — сущностей, которыми управляет система. Ресурсы именуются существительными (users, posts, orders), а операции над ними определяются HTTP-методами (GET, POST, PUT, DELETE). Это ключевое отличие REST от RPC-стиля, где URL описывает действие (/createUser, /deleteOrder). Ресурсный подход делает API предсказуемым: зная URL ресурса, клиент может угадать, какие операции доступны.

При проектировании важно правильно определить границы ресурсов. Слишком мелкие ресурсы (отдельный endpoint для каждого поля) приводят к chattiness — клиенту нужно множество запросов для одной операции. Слишком крупные ресурсы (один endpoint возвращает всё) приводят к over-fetching и сложности обновления. Оптимальный подход — ресурсы соответствуют бизнес-сущностям (bounded contexts из DDD), а связи моделируются через вложенные URL: `/users/{id}/posts`, `/orders/{id}/items`.

Иерархия ресурсов не должна быть глубже 2-3 уровней. URL вида `/api/v1/companies/{id}/departments/{id}/employees/{id}/skills` трудно поддерживать и документировать. Лучше вынести глубоко вложенные ресурсы в top-level: `/api/v1/skills?employeeId=42`.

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

### Best practices

- **Используйте множественное число** для коллекций: `/users`, не `/user`
- **Используйте kebab-case** в URL: `/order-items`, не `/orderItems`
- **Не используйте глаголы в URL** — HTTP-метод определяет действие; `/api/v1/users` с методом POST, а не `/api/v1/createUser`
- **Используйте query parameters для фильтрации** — `GET /posts?status=published&authorId=42`
- **Вложенность не глубже 2 уровней** — `/users/{id}/posts` допустимо, `/users/{id}/posts/{id}/comments/{id}/replies` — нет

### Примеры из реальных компаний

- **Stripe API** считается gold standard REST API дизайна. Ресурсы чётко определены (customers, charges, subscriptions), URL предсказуемы, каждый объект имеет уникальный ID с префиксом типа (cus_xxx, ch_xxx), что упрощает отладку.
- **GitHub API v3** следует REST-принципам с вложенными ресурсами: `/repos/{owner}/{repo}/issues/{number}/comments`. Каждый ресурс возвращает ссылки на связанные ресурсы (HATEOAS-like).
- **Twilio** проектирует API как дерево ресурсов: Account → Calls → Recordings. Это позволяет интуитивно навигировать по API без документации.

---

## 3.2 REST API

REST (Representational State Transfer) — архитектурный стиль, определённый Роем Филдингом в 2000 году. На практике большинство «REST» API реализуют только часть принципов REST — это нормально. Ричардсон предложил модель зрелости (Richardson Maturity Model), которая описывает уровни «RESTfulness»:

**Richardson Maturity Model:**
- **Level 0 (The Swamp of POX)**: один URL, один метод (POST). Всё через тело запроса. Пример: SOAP, XML-RPC. `/api` с разными action в body.
- **Level 1 (Resources)**: разные URL для разных ресурсов, но один метод (обычно POST). `/api/users`, `/api/orders`.
- **Level 2 (HTTP Verbs)**: правильное использование HTTP-методов (GET, POST, PUT, DELETE) и статус-кодов. Это уровень, на котором работает большинство production API.
- **Level 3 (Hypermedia / HATEOAS)**: ответ содержит ссылки на связанные действия и ресурсы. Клиент не хардкодит URL, а следует ссылкам из ответа. На практике используется редко (GitHub API, Spring HATEOAS), но даёт максимальную decoupled API.

HATEOAS (Hypermedia as the Engine of Application State) — принцип, при котором сервер в каждом ответе возвращает ссылки на возможные действия. Например, ответ на GET /orders/42 содержит ссылки: cancel, pay, refund — в зависимости от состояния заказа. Клиенту не нужно знать бизнес-логику, он просто следует доступным ссылкам. На практике HATEOAS используется реже, чем Level 2, но он особенно полезен для public API с долгим жизненным циклом, где обратная совместимость критична.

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

### Best practices

- **Возвращайте ресурс после создания/обновления** — POST /users возвращает созданного пользователя с ID, а не просто 201
- **Используйте стандартный формат ошибок** — `{"error": {"code": "VALIDATION_ERROR", "message": "...", "details": [...]}}`; Stripe использует единый формат ошибок с type, code и message
- **Versioning через URL path** — `/api/v1/users`; это самый распространённый подход (Stripe, GitHub, Twilio)
- **Pagination на каждом list endpoint** — всегда; даже если сейчас данных мало, они вырастут
- **Rate limiting headers** — возвращайте `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- **Consistent naming** — если users возвращают `created_at`, orders тоже должны; snake_case (Stripe, GitHub) или camelCase — выберите одно
- **Request ID в каждом ответе** — `X-Request-ID` для трассировки и поддержки

### Примеры из реальных компаний

- **Stripe** — эталон REST API дизайна. Каждый объект имеет expandable fields (`GET /charges/ch_xxx?expand[]=customer`), встроенную пагинацию (cursor-based), idempotency keys для POST-запросов, и подробные error responses с suggest-ами по исправлению.
- **GitHub REST API v3** реализует HATEOAS: каждый ответ содержит `_links` с URL связанных ресурсов. Pagination через Link header с rel="next" и rel="last". Rate limit — 5000 запросов в час для аутентифицированных пользователей.
- **Slack Web API** использует POST для всех операций (Level 1 по Richardson), но при этом хорошо документирован и прост в использовании — показывая, что «идеальный REST» не всегда необходим.

---

## 3.3 Under-fetching и Over-fetching

Under-fetching и over-fetching — две стороны одной проблемы: несоответствие между тем, что клиенту нужно, и тем, что API возвращает. Over-fetching: API возвращает больше данных, чем нужно. Мобильному клиенту нужны только имя и аватар, но GET /users/42 возвращает все 50 полей, включая адрес, настройки и историю заказов. Это тратит трафик (критично для мобильных сетей) и увеличивает latency из-за сериализации.

Under-fetching (проблема N+1): для отображения одной страницы клиенту нужно сделать множество запросов. Например, для страницы поста: 1 запрос на пост, 1 на автора, 1 на комментарии, N запросов на авторов комментариев. Итого N+2 запросов вместо одного. На мобильных сетях с высокой latency (100-300ms per request) это катастрофа.

Решения варьируются по сложности. Самое простое — field selection (sparse fieldsets): клиент указывает нужные поля в query parameter. Следующий уровень — expand/include: клиент просит «подгрузить» связанные ресурсы в одном запросе. Радикальное решение — GraphQL, где клиент полностью определяет структуру ответа. BFF (Backend For Frontend) — отдельный API-слой для каждого типа клиента (web, mobile, TV), который собирает данные из микросервисов и возвращает ровно то, что нужно.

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

### Best practices

- **Реализуйте field selection для тяжёлых ресурсов** — особенно если ресурс содержит blob-поля или большие списки
- **Expand с лимитом глубины** — не позволяйте expand=a.b.c.d.e; ограничьте 2 уровнями
- **BFF для мобильных клиентов** — мобильный BFF агрегирует данные и минимизирует round-trips
- **Мониторьте average response size** — если он растёт, возможно, клиенты получают лишние данные

### Примеры из реальных компаний

- **Netflix** использует BFF-паттерн: отдельный API layer (Falcor/GraphQL) для TV, mobile, web клиентов. Каждый BFF оптимизирован под конкретное устройство и разрешение экрана.
- **Stripe** решает over-fetching через expand: `GET /charges?expand[]=customer&expand[]=balance_transaction`. По умолчанию связанные объекты возвращаются как ID, expand подгружает полные объекты.
- **Facebook** создал GraphQL именно для решения проблемы under-fetching в мобильном приложении: вместо 10+ REST-запросов для новостной ленты — один GraphQL-запрос с точным описанием нужных данных.

---

## 3.4 REST vs gRPC vs GraphQL

Выбор протокола API — одно из ключевых архитектурных решений. REST подходит для public API и CRUD-операций. gRPC оптимален для inter-service communication в микросервисной архитектуре, где важны производительность и строгие контракты. GraphQL идеален для клиентских приложений с разнообразными требованиями к данным (mobile, web, TV с разными экранами).

gRPC использует HTTP/2 и Protocol Buffers (бинарный формат сериализации), что делает его значительно быстрее REST+JSON: payload в 5-10 раз меньше, сериализация/десериализация в 5-7 раз быстрее. HTTP/2 поддерживает multiplexing (множество запросов через одно соединение), header compression, и bidirectional streaming. Типизированные .proto файлы генерируют клиентский и серверный код, что устраняет расхождения между клиентом и сервером. Но gRPC плохо работает в браузере (нужен grpc-web proxy), не human-readable (бинарный формат), и сложнее для отладки через curl.

GraphQL позволяет клиенту описать точную структуру ответа. Это решает проблемы over-fetching и under-fetching, но создаёт новые: N+1 problem на сервере (resolving вложенных полей), сложность кэширования (каждый запрос уникален), потенциальные DDoS через сложные запросы (deep nesting, aliases). Для production GraphQL обязательны: dataloader (batching N+1 queries), query complexity analysis (лимит глубины и стоимости запроса), persisted queries (клиент отправляет hash запроса, а не сам запрос).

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

### Best practices

- **REST для public API** — широко поддерживается, понятен, легко документируется (OpenAPI/Swagger)
- **gRPC для service-to-service** — строгие контракты, высокая производительность, кодогенерация
- **GraphQL для BFF/mobile** — клиент контролирует данные, один endpoint вместо десятков
- **Не используйте gRPC для public API** — плохая поддержка браузеров, сложная отладка
- **Для GraphQL обязательно внедрите dataloader** — без него N+1 queries убьют производительность
- **Query complexity limit для GraphQL** — ограничивайте глубину и стоимость запросов
- **Persisted queries в production** — клиент отправляет hash, а не полный запрос; защита от query injection

### Примеры из реальных компаний

- **Uber** использует gRPC для inter-service communication между 4000+ микросервисами. Выбор обоснован: строгая типизация через .proto файлы, автогенерация клиентов на Go/Java/Python, bidirectional streaming для real-time данных (позиция водителя).
- **Netflix** использует gRPC между внутренними сервисами и GraphQL (через Federation) как BFF для клиентских приложений. gRPC выбран за производительность (миллионы inter-service вызовов в секунду), GraphQL — за гибкость для разных клиентов (TV, mobile, web).
- **GitHub** перешёл с REST API v3 на GraphQL API v4. Причина — under-fetching: для отображения одного PR клиенту нужно было 5-6 REST-запросов (PR, reviews, comments, checks, files). С GraphQL — один запрос. При этом REST v3 продолжает поддерживаться.
- **Shopify** предоставляет GraphQL API для разработчиков приложений магазинов. Для решения N+1 проблемы используют cost-based throttling: каждый запрос имеет «стоимость» в points, и rate limit основан на points, а не на количестве запросов.
- **Google Cloud** использует gRPC как основной протокол для всех публичных API (Pub/Sub, Spanner, BigTable), предоставляя REST-обёртку через gRPC-gateway для совместимости с браузерами.

---

## 3.5 Real-time паттерны

Real-time коммуникация — возможность клиента получать данные от сервера без явного запроса. Существует спектр решений от простого polling до полнодуплексного WebSocket. Выбор зависит от требований к latency, направлению коммуникации, количеству одновременных соединений и совместимости с инфраструктурой (proxy, load balancer, firewall).

Polling — самый простой, но неэффективный подход: клиент периодически опрашивает сервер. При интервале 5 секунд и 100K клиентов — это 20K RPS пустых запросов. Long Polling улучшает ситуацию: сервер держит соединение открытым до появления данных (или timeout). Это снижает количество запросов, но каждое соединение потребляет ресурсы (thread/connection на сервере). SSE (Server-Sent Events) — однонаправленный канал (сервер к клиенту) через HTTP, автоматически переподключается при разрыве, поддерживает event types. Идеален для лент уведомлений, обновлений статуса.

WebSocket — полнодуплексный протокол поверх TCP, позволяющий обмениваться сообщениями в обе стороны с минимальным overhead (2-14 байт header vs ~800 байт HTTP header). Установка соединения через HTTP Upgrade, далее — бинарный протокол. WebSocket требует sticky sessions на load balancer или отдельный pub/sub слой (Redis Pub/Sub, Kafka) для broadcast. Масштабирование WebSocket-серверов сложнее, чем stateless HTTP: каждое соединение — state, которое нужно обслуживать.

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

### Best practices

- **SSE для уведомлений** — проще WebSocket, автоматический reconnect, работает через HTTP proxy
- **WebSocket только когда нужен bidirectional** — чаты, real-time collaboration, gaming
- **Heartbeat/ping-pong** — WebSocket соединения могут «зависнуть»; отправляйте ping каждые 30-60 секунд
- **Reconnect с exponential backoff** — при разрыве WebSocket не переподключайтесь мгновенно; используйте 1s, 2s, 4s, 8s
- **Separate WebSocket cluster** — не смешивайте WebSocket и HTTP на одних серверах; WebSocket-серверы имеют другой профиль нагрузки (много connections, мало CPU)
- **Redis Pub/Sub для broadcast** — если пользователь A на server 1 отправляет сообщение пользователю B на server 2, нужен pub/sub между серверами

### Примеры из реальных компаний

- **Slack** обслуживает миллионы одновременных WebSocket-соединений. Архитектура: клиент подключается к WebSocket Gateway, который подписывается на Kafka-топики каналов пользователя. Сообщение проходит путь: sender → API → Kafka → WebSocket Gateway → receiver. При разрыве соединения клиент использует «checkpoint» (последний полученный event ID) для восстановления пропущенных сообщений.
- **Discord** обрабатывает миллионы одновременных WebSocket-соединений на Elixir/Erlang BEAM VM, которая оптимизирована для массивного concurrency (миллионы легковесных процессов). Discord использует ETF (Erlang Term Format) вместо JSON для снижения overhead сериализации.
- **Figma** использует WebSocket для real-time collaboration (совместное редактирование дизайна). Каждый документ — это CRDT (Conflict-free Replicated Data Type), изменения рассылаются через WebSocket всем подключённым пользователям.
- **Robinhood** использует WebSocket для streaming котировок акций в реальном времени. Тысячи обновлений цен в секунду для миллионов подключённых пользователей.

---

## 3.6 Версионирование API

Версионирование — необходимость при эволюции API. Без версионирования любое breaking change (удаление поля, изменение типа, переименование) ломает всех клиентов одновременно. С версионированием можно поддерживать старую версию API, пока клиенты мигрируют на новую.

Существует три основных подхода: URL path (`/api/v1/users`), HTTP header (`Accept: application/vnd.api.v2+json`), и query parameter (`/api/users?version=2`). URL path — самый популярный на практике: явный, легко читаемый, просто маршрутизируется на уровне API Gateway/load balancer. Header-based версионирование чище с точки зрения REST (URL не меняется), но неявно и сложнее в отладке.

Ключевой вопрос — когда создавать новую версию? Не каждое изменение требует новой версии. Additive changes (добавление полей, новых endpoints) обычно backwards-compatible. Breaking changes (удаление полей, изменение типа, изменение семантики) требуют новой версии. Хорошая практика — поддерживать не более 2-3 версий одновременно и устанавливать deprecation policy (например, старая версия работает 12 месяцев после выхода новой).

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

### Best practices

- **Семантическое версионирование** — major version в URL (v1, v2), minor/patch через backwards-compatible changes
- **Deprecation headers** — возвращайте `Deprecation: true` и `Sunset: Sat, 01 Jan 2027 00:00:00 GMT` для устаревших версий
- **Максимум 2-3 активных версии** — поддержка каждой версии — это стоимость; не плодите версии
- **Документируйте breaking changes** — changelog с каждой версией
- **API Gateway для маршрутизации** — версия определяет, в какой backend направить запрос

### Примеры из реальных компаний

- **Stripe** использует date-based versioning: `Stripe-Version: 2023-10-16`. Каждый аккаунт «привязан» к версии API на момент создания. Новые версии — backwards-compatible, breaking changes — через новую дату. Это позволяет иметь десятки версий без полного дублирования кода.
- **GitHub** поддерживает REST API v3 параллельно с GraphQL API v4. REST v3 не будет удалён (слишком много интеграций), но новые возможности добавляются только в v4.
- **Twilio** использует URL path versioning (`/2010-04-01/Accounts/...`) и поддерживает старые версии годами. Deprecation анонсируется за 12+ месяцев.

---

## 3.7 Идемпотентность

Идемпотентность — свойство операции, при котором повторное выполнение даёт тот же результат, что и однократное. Это критически важно в распределённых системах, где сетевые ошибки неизбежны: клиент отправил запрос на создание платежа, сервер обработал его, но ответ потерялся из-за network timeout. Клиент не знает, прошёл ли платёж, и повторяет запрос. Без идемпотентности платёж спишется дважды.

GET, PUT и DELETE идемпотентны по определению HTTP: повторный GET возвращает те же данные, повторный DELETE несуществующего ресурса возвращает 404 (или 204), повторный PUT с теми же данными не меняет состояние. POST не идемпотентен: каждый вызов создаёт новый ресурс. Для обеспечения идемпотентности POST используют **idempotency key** — уникальный идентификатор запроса, генерируемый клиентом. Сервер сохраняет ключ и результат; при повторном запросе с тем же ключом возвращает сохранённый результат без повторной обработки.

Реализация idempotency key включает: хранение ключей (Redis с TTL 24-48 часов), locking (только один запрос с данным ключом обрабатывается одновременно), хранение полного ответа (чтобы вернуть его при повторе). Важный нюанс: idempotency key должен быть привязан к клиенту (user_id + key), чтобы один пользователь не мог использовать ключ другого. TTL должен быть достаточно долгим для retry, но не бесконечным (утечка памяти).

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

### Best practices

- **Idempotency key обязателен для всех мутирующих операций** — POST, PATCH; не только для платежей
- **TTL для idempotency keys** — 24-48 часов; достаточно для retry, но не бесконечно
- **Locking на уровне ключа** — если два одинаковых запроса приходят одновременно, второй должен ждать, а не создавать дубликат
- **Сохраняйте полный ответ** — при повторном запросе клиент ожидает тот же ответ, включая HTTP status code и headers
- **Привязывайте ключ к клиенту** — `(user_id, idempotency_key)` как составной ключ
- **Возвращайте 409 Conflict при конфликте тела** — если idempotency key тот же, но тело запроса отличается

### Примеры из реальных компаний

- **Stripe** — пионер idempotency keys в API. Заголовок `Idempotency-Key` поддерживается на всех POST-запросах. Ключи хранятся 24 часа. Если повторный запрос приходит с тем же ключом, но другим телом — возвращается ошибка. Stripe рекомендует использовать UUID v4 как idempotency key.
- **Amazon Pay** требует `x-amz-pay-idempotency-key` для всех charge-операций. При сетевом таймауте клиент повторяет запрос с тем же ключом, и Amazon гарантирует, что charge произойдёт только один раз.
- **Google Cloud Pub/Sub** обеспечивает exactly-once delivery через deduplication на основе message ID с окном 10 минут.
- **PayPal** использует `PayPal-Request-Id` как idempotency key для предотвращения дублирования платежей.

---

## 3.8 Pagination

Пагинация — механизм разбиения больших наборов данных на страницы. Без пагинации запрос GET /posts может вернуть миллионы записей, что убьёт и сервер (memory), и сеть (bandwidth), и клиент (rendering). Пагинация обязательна для каждого list endpoint.

Offset-based пагинация (`OFFSET 40 LIMIT 20`) проста в реализации и позволяет прыгать на произвольную страницу. Но у неё серьёзные недостатки: на больших offset база данных всё равно сканирует все пропущенные строки (OFFSET 1000000 сканирует миллион строк); при вставке/удалении записей страницы «сдвигаются» (пользователь может увидеть запись дважды или пропустить). Cursor-based пагинация (keyset pagination) использует значение последнего элемента как курсор: `WHERE id > :last_id LIMIT 20`. Производительность стабильна независимо от позиции, но нельзя прыгнуть на страницу N.

Для API с быстро меняющимися данными (лента новостей, чат) cursor-based — единственный корректный вариант. Для Admin UI с таблицами, где нужна навигация по страницам — offset допустим при умеренных объёмах. Гибридный подход: cursor-based + total count (дорогой COUNT(*) вызывается раз в N секунд и кэшируется).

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

### Best practices

- **Cursor-based для public API** — стабильная производительность, корректность при вставке данных
- **Ограничивайте максимальный page size** — `size=10000` может убить сервер; установите лимит (100-200)
- **Возвращайте метаданные пагинации** — `{"data": [...], "pagination": {"next_cursor": "abc", "has_more": true}}`
- **Не используйте OFFSET для больших таблиц** — на миллионах строк OFFSET 500000 может занять секунды
- **Total count — дорогая операция** — кэшируйте его отдельно или возвращайте приблизительное значение (PostgreSQL: `reltuples`)

### Примеры из реальных компаний

- **Stripe** использует cursor-based пагинацию: `GET /charges?starting_after=ch_xxx&limit=10`. Ответ содержит `has_more: true` для навигации вперёд. Простой, эффективный подход без total count.
- **GitHub** использует cursor-based пагинацию в GraphQL API (Relay-style: edges, nodes, pageInfo) и offset-based в REST API (Link header с page numbers).
- **Slack** использует cursor-based пагинацию для API messages: `GET /conversations.history?cursor=xxx&limit=100`. Курсор — opaque string, клиент не должен его парсить.
- **Twitter API v2** использует pagination_token для cursor-based пагинации ленты. Это гарантирует, что пользователь не увидит дублирующиеся твиты при пролистывании.

---

[⬅ Кэширование](02-caching.md) | [Далее: Observability ➡](04-observability.md)

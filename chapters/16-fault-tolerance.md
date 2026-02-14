# Глава 16. Паттерны отказоустойчивости

> Эта глава — одна из **самых важных** для собеседования.
> Каждый паттерн разобран со схемой, примером реализации и сценарием применения.

---

## 16.1 Circuit Breaker (Предохранитель)

**Проблема:** Сервис A вызывает сервис B. B упал. Без защиты A продолжает слать запросы, тратя потоки и соединения → каскадный отказ.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure rate > threshold
    Closed --> Closed : Успешный запрос
    Open --> HalfOpen : Timeout истёк
    Open --> Open : Запросы отклоняются → fallback
    HalfOpen --> Closed : Тестовый запрос OK ✅
    HalfOpen --> Open : Тестовый запрос FAIL ❌
```

```java
@CircuitBreaker(name = "payment", fallbackMethod = "paymentFallback")
public PaymentResult processPayment(PaymentRequest request) {
    return paymentClient.charge(request);
}

private PaymentResult paymentFallback(PaymentRequest req, Throwable t) {
    retryQueue.enqueue(req);
    return PaymentResult.pending("Payment queued for retry");
}
```

```yaml
resilience4j.circuitbreaker.instances.payment:
  slidingWindowSize: 10
  failureRateThreshold: 50
  waitDurationInOpenState: 30s
  permittedNumberOfCallsInHalfOpenState: 3
```

**Когда:** каскадные сбои, нестабильные внешние зависимости, межсервисные вызовы.

### Эволюция: Netflix Hystrix → Resilience4j

Netflix разработал **Hystrix** как первую массовую библиотеку circuit breaker для микросервисов. Hystrix спас Netflix от каскадных сбоев: при падении одного из ~700 микросервисов, Hystrix изолировал отказ и предотвращал распространение.

В 2018 году Hystrix был переведён в maintenance mode. Причины:
- Модель thread pool per dependency — тяжеловесна
- Не поддерживал reactive programming
- Сложная конфигурация

**Resilience4j** — современная замена, построенная на функциональных принципах:
- Lightweight (не требует отдельных thread pools)
- Поддержка reactive (Project Reactor, RxJava)
- Модульная архитектура (используете только нужные модули)
- Интеграция со Spring Boot через стартер

---

## 16.2 Retry с Exponential Backoff и Jitter

**Проблема:** Временные ошибки решаются повтором, но наивный retry → все клиенты ретраят одновременно → thundering herd.

```mermaid
graph LR
    R1["Retry 1: 1s ± jitter"] -->|fail| R2["Retry 2: 2s ± jitter"]
    R2 -->|fail| R3["Retry 3: 4s ± jitter"]
    R3 -->|fail| R4["Retry 4: 8s ± jitter"]
    R4 -->|fail| DLQ[DLQ / Fallback]
```

```java
@Retry(name = "externalApi", fallbackMethod = "fallback")
public ApiResponse callApi(ApiRequest request) {
    return restTemplate.postForObject("/api/process", request, ApiResponse.class);
}
```

```yaml
resilience4j.retry.instances.externalApi:
  maxAttempts: 4
  waitDuration: 1s
  enableExponentialBackoff: true
  exponentialBackoffMultiplier: 2
  enableRandomizedWait: true       # jitter!
  retryExceptions:
    - java.net.SocketTimeoutException
  ignoreExceptions:
    - com.example.BusinessException # бизнес-ошибки не ретраим
```

**⚠️ Только идемпотентные операции!** GET, PUT, DELETE, POST с Idempotency-Key.

### Формула Exponential Backoff с Jitter

```
wait_time = min(base * 2^attempt + random(0, jitter_max), max_wait)
```

**Пример:** `base=1s, jitter_max=500ms, max_wait=30s`
- Retry 1: 1s + random(0, 0.5s) = 1.0-1.5s
- Retry 2: 2s + random(0, 0.5s) = 2.0-2.5s
- Retry 3: 4s + random(0, 0.5s) = 4.0-4.5s
- Retry 4: 8s + random(0, 0.5s) = 8.0-8.5s

**Зачем jitter?** Без него после сбоя все клиенты ретраят через 1s, потом через 2s и т.д. — синхронные волны нагрузки. Jitter рандомизирует время → нагрузка распределяется равномерно.

**AWS рекомендация:** Amazon рекомендует **Full Jitter** (`wait = random(0, base * 2^attempt)`) как лучшую стратегию. Описано в их блоге "Exponential Backoff and Jitter".

---

## 16.3 Timeout Patterns

**Проблема:** Сервис B завис и не отвечает. Сервис A ждёт бесконечно, расходуя потоки и соединения.

### Базовые timeouts

| Тип | Описание | Типичные значения |
|-----|----------|-------------------|
| **Connect timeout** | Время установки TCP-соединения | 1-5 секунд |
| **Read timeout** | Время ожидания ответа | 5-30 секунд |
| **Idle timeout** | Время неактивного соединения в пуле | 30-120 секунд |

```java
RestTemplate restTemplate = new RestTemplate();
HttpComponentsClientHttpRequestFactory factory =
    new HttpComponentsClientHttpRequestFactory();
factory.setConnectTimeout(3000);    // 3 секунды на connect
factory.setReadTimeout(10000);      // 10 секунд на read
restTemplate.setRequestFactory(factory);
```

### Hedged Requests (Подстраховочные запросы)

```mermaid
graph TD
    Client["Client"] -->|"t=0: Запрос к Replica A"| A["Replica A"]
    Client -->|"t=P95: Запрос к Replica B<br/>(если A не ответил)"| B["Replica B"]
    A -.->|"ответ через 500ms"| Client
    B -.->|"ответ через 50ms"| Client
    Client -->|"Используется первый ответ<br/>(от B, через ~P95 + 50ms)"| Result["Result"]
```

**Hedged Request** — если ответ не получен в течение P95 latency, отправляется дублирующий запрос на другую реплику. Используется первый пришедший ответ.

```java
public <T> T hedgedRequest(Supplier<T> primaryCall,
                            Supplier<T> hedgeCall,
                            Duration hedgeDelay) {
    CompletableFuture<T> primary = CompletableFuture.supplyAsync(primaryCall);

    CompletableFuture<T> hedge = primary
        .orTimeout(hedgeDelay.toMillis(), TimeUnit.MILLISECONDS)
        .exceptionallyCompose(ex -> CompletableFuture.supplyAsync(hedgeCall));

    return CompletableFuture.anyOf(primary, hedge)
        .thenApply(result -> (T) result)
        .get(30, TimeUnit.SECONDS);
}
```

**Пример: Google.** Google описал hedged requests в своей работе "The Tail at Scale" (Jeffrey Dean, Luiz Andre Barroso). При чтении из BigTable/Spanner, если запрос не вернулся за P99 (несколько мс), автоматически отправляется второй запрос на другую реплику. Это уменьшает tail latency (P99.9) на порядок, увеличивая нагрузку лишь на ~2%.

**Важно:** Hedged requests подходят только для **идемпотентных read-операций**. Для write-операций дублирование запросов опасно.

---

## 16.4 Rate Limiting

**Проблема:** Слишком много запросов → перегрузка → деградация для всех.

```mermaid
graph TD
    subgraph "Token Bucket"
        TB[Корзина: 10 токенов<br/>Пополнение: 10/сек]
        TB -->|есть токен| OK1[200 OK]
        TB -->|пусто| FAIL1[429 Too Many Requests]
    end

    subgraph "Sliding Window"
        SW[Запросов за 60с < 100?]
        SW -->|Да| OK2[200 OK]
        SW -->|Нет| FAIL2[429 Too Many Requests]
    end
```

| Алгоритм | Burst | Точность | Память |
|----------|:-----:|:--------:|--------|
| **Token Bucket** | ✅ | Средняя | O(1) |
| **Leaky Bucket** | ❌ | Высокая | O(1) |
| **Fixed Window** | ⚠️ 2x на стыке | Низкая | O(1) |
| **Sliding Window Log** | ✅ | Высокая | O(N) |
| **Sliding Window Counter** | ✅ | Высокая | O(1) |

```java
// Redis Sliding Window Rate Limiter (атомарный Lua-скрипт)
@Component
public class RateLimiter {
    public boolean isAllowed(String clientId, int max, Duration window) {
        String key = "rate:" + clientId;
        long now = Instant.now().toEpochMilli();
        String script = """
            redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1])
            local count = redis.call('ZCARD', KEYS[1])
            if count < tonumber(ARGV[2]) then
                redis.call('ZADD', KEYS[1], ARGV[3], ARGV[3])
                redis.call('EXPIRE', KEYS[1], ARGV[4])
                return 1
            end
            return 0
        """;
        Long result = redis.execute(RedisScript.of(script, Long.class),
            List.of(key),
            String.valueOf(now - window.toMillis()),
            String.valueOf(max), String.valueOf(now),
            String.valueOf(window.getSeconds()));
        return result != null && result == 1;
    }
}
```

### Multi-tier Rate Limiting

В production обычно применяется несколько уровней rate limiting:

| Уровень | Где | Пример |
|---------|-----|--------|
| **Edge (CDN/WAF)** | Cloudflare, AWS WAF | 10,000 req/min per IP |
| **API Gateway** | Kong, Envoy | 1,000 req/min per API key |
| **Service** | В коде сервиса | 100 req/min per user per endpoint |

**Пример: Amazon Rate Limiting.** AWS API Gateway предоставляет встроенный rate limiting для всех AWS API. Каждый API имеет лимиты (например, EC2 API — 100 req/sec). При превышении возвращается `RequestLimitExceeded`. Клиенты AWS SDK автоматически реагируют на 429 ответы и применяют exponential backoff.

---

## 16.5 Load Shedding (Сброс нагрузки)

**Проблема:** Rate limiting ограничивает по количеству запросов, но не учитывает **стоимость** запросов. 100 лёгких GET и 100 тяжёлых аналитических запросов — это разная нагрузка.

```mermaid
graph TD
    Request["Входящий запрос"] --> Check{"Сервис перегружен?<br/>(CPU > 80%, queue > 1000,<br/>latency > P99)"}
    Check -->|Нет| Process["Обработать"]
    Check -->|Да| Priority{"Приоритет запроса?"}
    Priority -->|"HIGH (платёж)"| Process
    Priority -->|"LOW (аналитика)"| Reject["503 Service Unavailable<br/>Retry-After: 30"]
```

### Стратегии Load Shedding

| Стратегия | Описание | Когда |
|-----------|----------|-------|
| **LIFO (обратный порядок)** | Отклонять самые свежие запросы (они ещё не потратили ресурсов) | Burst нагрузки |
| **Priority-based** | Отклонять low-priority запросы | Разные SLA |
| **Cost-based** | Отклонять "дорогие" запросы (тяжёлые query, большие payload) | Ресурсоёмкие операции |
| **CoDel** | Отклонять запросы, простоявшие в очереди дольше порога | Контроль latency |

```java
@Component
public class LoadShedder {
    private final AtomicInteger activeRequests = new AtomicInteger(0);
    private static final int MAX_CONCURRENT = 500;

    public <T> T execute(RequestPriority priority, Supplier<T> operation) {
        int current = activeRequests.get();

        // High-priority всегда проходит. Low — только при запасе мощности.
        if (current >= MAX_CONCURRENT && priority != RequestPriority.HIGH) {
            throw new ServiceOverloadedException(
                "Service overloaded. Active: " + current);
        }

        activeRequests.incrementAndGet();
        try {
            return operation.get();
        } finally {
            activeRequests.decrementAndGet();
        }
    }
}
```

**Пример: Google.** В книге "Site Reliability Engineering" Google описывает load shedding как критический механизм. Google Frontend (GFE) сбрасывает запросы, когда backend-сервисы перегружены. Решение о сбросе принимается на основе **CoDel** (Controlled Delay) — если запрос простоял в очереди > 5ms в течение последних 100ms, он отклоняется. Это предотвращает "bufferbloat" — ситуацию, когда все запросы в очереди уже устарели к моменту обработки.

---

## 16.6 Bulkhead (Переборки)

**Проблема:** Один зависший API забирает все потоки → другие API тоже недоступны.

```mermaid
graph TD
    subgraph "✅ С Bulkhead"
        BP1["Pool A: 7 потоков"] --> B1["API A: 5 ✅ Работает"]
        BP2["Pool B: 7 потоков"] --> B2["API B: 7 🔄 Завис, но ИЗОЛИРОВАН"]
        BP3["Pool C: 6 потоков"] --> B3["API C: 3 ✅ Работает!"]
    end
```

```java
@Bulkhead(name = "paymentBulkhead", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<PaymentResult> processPayment(PaymentRequest req) {
    return CompletableFuture.supplyAsync(() -> paymentClient.charge(req));
}
```

```yaml
resilience4j.thread-pool-bulkhead.instances.paymentBulkhead:
  maxThreadPoolSize: 10
  coreThreadPoolSize: 5
  queueCapacity: 20
```

### Типы Bulkhead

| Тип | Механизм | Плюсы | Минусы |
|-----|----------|-------|--------|
| **Thread Pool** | Отдельный пул потоков | Полная изоляция, timeout | Overhead context switching |
| **Semaphore** | Счётчик (без пула) | Лёгкий, без overhead | Нет timeout, потоки shared |

**Semaphore Bulkhead** (для reactive/virtual threads):

```yaml
resilience4j.bulkhead.instances.paymentBulkhead:
  maxConcurrentCalls: 10
  maxWaitDuration: 500ms
```

**Название "Bulkhead"** пришло из кораблестроения — это переборки, которые разделяют корпус корабля на отсеки. Если один отсек затоплен, остальные остаются целыми.

---

## 16.7 Fallback (Запасной вариант)

**Проблема:** Основной сервис недоступен — что отдать клиенту?

```mermaid
graph TD
    Request --> Primary["Основной сервис"]
    Primary -->|error| S{Стратегия}
    S --> Cache["Кэшированные данные"]
    S --> Default["Значение по умолчанию"]
    S --> Degraded["Упрощённый ответ"]
    S --> Secondary["Резервный сервис"]
```

```java
@CircuitBreaker(name = "recommendations", fallbackMethod = "fallback")
public List<Product> getRecommendations(String userId) {
    return mlService.getPersonalized(userId);
}

private List<Product> fallback(String userId, Throwable t) {
    // Fallback 1: кэш
    List<Product> cached = cache.get("recs:" + userId);
    if (cached != null) return cached;
    // Fallback 2: популярные товары
    return productRepo.findTop20ByOrderByPopularityDesc();
}
```

### Cascading Fallback

Часто fallback имеет несколько уровней:

```
ML Recommendations (персональные)
  → Cached Recommendations (вчерашние)
    → Collaborative Filtering (похожие пользователи)
      → Popular Items (топ-20 глобально)
        → Empty List (фронтенд скроет секцию)
```

**Пример: Netflix.** Когда ML-сервис рекомендаций Netflix недоступен, пользователь всё равно видит рекомендации — из кэша, из pre-computed списков или популярные фильмы по жанру. Пользователь может даже не заметить деградацию.

---

## 16.8 Backpressure (Противодавление)

**Проблема:** Producer генерирует данные быстрее, чем consumer обрабатывает → OOM.

```mermaid
graph LR
    P["Producer 10K msg/s"] -->|"backpressure signal"| P
    P -->|"управляемый поток 1K msg/s"| C["Consumer 1K msg/s"]
```

```java
Flux.create(sink -> {
        for (int i = 0; i < 1_000_000; i++) sink.next(event(i));
        sink.complete();
    })
    .onBackpressureBuffer(1024,
        dropped -> log.warn("Dropped: {}", dropped))
    .publishOn(Schedulers.boundedElastic())
    .flatMap(event -> processAsync(event), 10)
    .subscribe();
```

| Стратегия | Описание |
|-----------|----------|
| **Buffer** | Ограниченный буфер, блокировка при переполнении |
| **Drop** | Отбрасывать новые (или старые) элементы |
| **Throttle** | Замедлить producer |
| **Sample** | Обрабатывать каждый N-й элемент |

### Backpressure в Kafka

Kafka реализует backpressure через `max.poll.records` и `fetch.max.bytes`:

```properties
# Consumer получает не более 500 записей за один poll
max.poll.records=500
# Если обработка > max.poll.interval.ms, consumer считается "мёртвым"
max.poll.interval.ms=300000
```

Если consumer не справляется — **lag** растёт. Мониторинг consumer lag — критически важная метрика. При lag > threshold → автоматическое масштабирование consumers.

---

## 16.9 Self-Healing (Самовосстановление)

**Проблема:** Сервис упал и без оператора не восстановится.

```mermaid
graph TD
    Probe["Liveness Probe<br/>GET /health every 10s"] -->|"3 failures"| Kill["Kill Pod"]
    Kill --> Restart["Restart Pod ♻️"]
    Restart --> Probe
```

```yaml
# Kubernetes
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
  periodSeconds: 5
```

```java
@Component
public class DatabaseHealth implements HealthIndicator {
    @Override
    public Health health() {
        try (var conn = dataSource.getConnection()) {
            conn.createStatement().execute("SELECT 1");
            return Health.up().build();
        } catch (SQLException e) {
            return Health.down().withException(e).build();
        }
    }
}
```

### Разница Liveness vs Readiness

| | Liveness | Readiness |
|-|----------|-----------|
| **Вопрос** | "Жив ли процесс?" | "Готов ли принимать трафик?" |
| **При отказе** | Перезапуск контейнера | Убрать из балансировщика |
| **Пример** | Deadlock, OOM | Загрузка кэша, прогрев |

**Частая ошибка:** Использование одного endpoint для liveness и readiness. Если сервис временно не может обработать запросы (грузит кэш), liveness probe убьёт здоровый контейнер.

---

## 16.10 Feature Toggles

**Проблема:** Новая фича ломает production → нужен новый деплой для отката (15-30 мин).

```mermaid
graph TD
    Req[Request] --> Toggle{"Feature: new-checkout<br/>ON / OFF"}
    Toggle -->|ON| New["New Flow v2 🆕"]
    Toggle -->|OFF| Old["Old Flow v1 ⬅️"]
    Admin[Admin Dashboard] -->|"мгновенно!"| Toggle
```

```java
public CheckoutResult checkout(CheckoutRequest req) {
    if (featureToggle.isEnabled("new-checkout", req.getUserId())) {
        return newCheckoutFlow(req);
    }
    return legacyCheckoutFlow(req);
}
```

| Тип | Время жизни | Пример |
|-----|------------|--------|
| **Release** | Дни | 5% → 50% → 100% пользователей |
| **Experiment** | Недели | A/B тест |
| **Ops** | Постоянно | Отключить тяжёлую фичу при нагрузке |
| **Permission** | Постоянно | Premium feature |

### Инструменты для Feature Toggles

| Инструмент | Тип | Особенности |
|-----------|-----|-------------|
| **LaunchDarkly** | SaaS | Targeting, A/B, analytics |
| **Unleash** | Open-source | Self-hosted, Kubernetes-native |
| **Flagsmith** | Open-source + SaaS | Remote config + flags |
| **Простой Redis** | DIY | Минимальная задержка |

---

## 16.11 Graceful Degradation

**Проблема:** При высокой нагрузке или отказе зависимости — система падает целиком.

```mermaid
graph TD
    subgraph "Нормальный режим"
        N1["✅ Рекомендации ML"]
        N2["✅ Real-time поиск"]
        N3["✅ HD аватары"]
    end

    subgraph "Деградированный режим"
        D1["⚠️ Популярные товары"]
        D2["⚠️ Кэшированный поиск"]
        D3["⚠️ Аватары-заглушки"]
    end
```

```java
public ProductPage getProductPage(String productId) {
    ProductPage page = new ProductPage();
    page.setProduct(productService.get(productId));   // критично — всегда
    page.setPrice(priceService.getPrice(productId));  // критично — всегда

    if (loadMonitor.getLoad() < LoadLevel.HIGH) {
        page.setRecommendations(recsService.get(productId));
        page.setReviews(reviewService.get(productId));
    } else {
        page.setRecommendations(Collections.emptyList());
        page.setReviews(null);  // фронтенд скроет секцию
    }
    return page;
}
```

### Уровни деградации

Хорошая система имеет **явно определённые уровни деградации**:

| Уровень | CPU/Load | Что отключается | Что остаётся |
|---------|:--------:|-----------------|-------------|
| **GREEN** | < 60% | Ничего | Всё работает |
| **YELLOW** | 60-80% | ML-рекомендации, real-time analytics | Основной функционал |
| **ORANGE** | 80-90% | + отзывы, аватары, non-critical API | Каталог, поиск, оплата |
| **RED** | > 90% | + поиск → кэш, отключение регистрации | Только просмотр и оплата |

---

## 16.12 Chaos Engineering

**Проблема:** Мы не знаем, как система поведёт себя при реальных сбоях, пока не столкнёмся с ними в production.

```mermaid
graph TD
    Hypothesis["1. Гипотеза:<br/>При отказе Redis<br/>сервис использует fallback"]
    Experiment["2. Эксперимент:<br/>Убить Redis pod"]
    Observe["3. Наблюдение:<br/>Метрики, логи, алерты"]
    Analyze["4. Анализ:<br/>Гипотеза подтверждена?"]
    Fix["5. Улучшение:<br/>Исправить обнаруженные проблемы"]

    Hypothesis --> Experiment --> Observe --> Analyze --> Fix
    Fix --> Hypothesis
```

### Netflix Chaos Monkey

Netflix — пионер Chaos Engineering. Их инструменты:

| Инструмент | Что делает |
|-----------|-----------|
| **Chaos Monkey** | Случайно убивает EC2-инстансы в production |
| **Chaos Kong** | Симулирует отказ целого AWS-региона |
| **Latency Monkey** | Добавляет искусственную задержку в сетевые вызовы |
| **Conformity Monkey** | Проверяет соответствие best practices |

**Принципы Chaos Engineering:**

1. **Начинайте с гипотезы** — "Если упадёт сервис X, пользователи увидят degraded experience, но не ошибку"
2. **Минимизируйте blast radius** — начинайте с одного инстанса, не с целого региона
3. **Проводите в production** — staging не воспроизводит реальные условия
4. **Автоматизируйте** — chaos experiments должны быть частью CI/CD
5. **Имейте kill switch** — возможность мгновенно остановить эксперимент

### Error Budgets (Google SRE)

```mermaid
graph LR
    SLO["SLO: 99.95% availability<br/>= 21.9 мин downtime/месяц"] --> Budget["Error Budget:<br/>21.9 мин"]
    Budget --> Spent["Потрачено: 15 мин"]
    Spent --> Remaining["Осталось: 6.9 мин"]
    Remaining --> Decision{"Осталось > 0?"}
    Decision -->|Да| Deploy["Можно деплоить новые фичи"]
    Decision -->|Нет| Freeze["Заморозка деплоев!<br/>Только reliability work"]
```

**Error Budget** — это "бюджет на ошибки", вычисленный из SLO. Если SLO = 99.95%, то за месяц допустимо 21.9 минут downtime.

**Как это работает в Google:**
- Каждый сервис имеет SLO и error budget
- Пока бюджет не исчерпан — команда деплоит фичи
- Если бюджет исчерпан — команда переключается на reliability work (оптимизация, тестирование, автоматизация)
- Это создаёт **здоровый баланс** между скоростью разработки и надёжностью

```java
// Пример: проверка error budget перед деплоем
@Service
public class DeploymentGate {
    public boolean canDeploy(String serviceName) {
        double slo = sloRepository.getSLO(serviceName);        // 0.9995
        double actual = metricsService.getAvailability(         // 0.9997
            serviceName, Duration.ofDays(30));

        double errorBudget = 1.0 - slo;                        // 0.0005
        double errorBudgetSpent = 1.0 - actual;                 // 0.0003
        double errorBudgetRemaining = errorBudget - errorBudgetSpent; // 0.0002

        boolean allowed = errorBudgetRemaining > 0;
        if (!allowed) {
            log.warn("Deploy blocked for {}: error budget exhausted " +
                     "(budget={}, spent={})", serviceName, errorBudget, errorBudgetSpent);
        }
        return allowed;
    }
}
```

---

## Сводная таблица

| Паттерн | Тип | Когда |
|---------|-----|-------|
| **Circuit Breaker** | Реакция | Каскадные сбои |
| **Retry + Backoff** | Реакция | Временные ошибки |
| **Timeout + Hedged Requests** | Предотвращение | Контроль tail latency |
| **Rate Limiting** | Предотвращение | Защита от перегрузки |
| **Load Shedding** | Предотвращение | Приоритизация при перегрузке |
| **Bulkhead** | Предотвращение | Изоляция ресурсов |
| **Backpressure** | Предотвращение | Асинхронные потоки |
| **Fallback** | Реакция | Нужен запасной вариант |
| **Self-Healing** | Восстановление | Автоматический рестарт |
| **Feature Toggles** | Восстановление | Быстрый откат без деплоя |
| **Graceful Degradation** | Реакция | Высокая нагрузка |
| **Chaos Engineering** | Проактивность | Поиск слабых мест до сбоя |
| **Error Budgets** | Управление | Баланс фичи vs надёжность |

### Как паттерны комбинируются

```mermaid
graph TD
    Request["Запрос"] --> RL["Rate Limiter"]
    RL -->|"passed"| BH["Bulkhead"]
    BH --> CB["Circuit Breaker"]
    CB -->|"closed"| Retry["Retry + Timeout"]
    Retry -->|"success"| Response["200 OK"]
    Retry -->|"fail"| FB["Fallback"]
    CB -->|"open"| FB
    RL -->|"rejected"| R429["429 Too Many Requests"]
    FB --> Response2["200 OK (degraded)"]
```

Resilience4j применяет декораторы в определённом порядке: **Retry → CircuitBreaker → RateLimiter → Bulkhead → TimeLimiter → метод**. Порядок важен — retry должен быть внешним (ретраить при circuit breaker open не имеет смысла).

---

[⬅ Асинхронные паттерны](15-async-patterns.md) | [Далее: Проектирование ленты ➡](17-design-newsfeed.md)

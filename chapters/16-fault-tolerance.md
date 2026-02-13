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

---

## 16.3 Rate Limiting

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

---

## 16.4 Bulkhead (Переборки)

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

---

## 16.5 Fallback (Запасной вариант)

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

---

## 16.6 Backpressure (Противодавление)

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

---

## 16.7 Self-Healing (Самовосстановление)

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

---

## 16.8 Feature Toggles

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

---

## 16.9 Graceful Degradation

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

---

## Сводная таблица

| Паттерн | Тип | Когда |
|---------|-----|-------|
| **Circuit Breaker** | Реакция | Каскадные сбои |
| **Retry + Backoff** | Реакция | Временные ошибки |
| **Rate Limiting** | Предотвращение | Защита от перегрузки |
| **Bulkhead** | Предотвращение | Изоляция ресурсов |
| **Backpressure** | Предотвращение | Асинхронные потоки |
| **Fallback** | Реакция | Нужен запасной вариант |
| **Self-Healing** | Восстановление | Автоматический рестарт |
| **Feature Toggles** | Восстановление | Быстрый откат без деплоя |
| **Graceful Degradation** | Реакция | Высокая нагрузка |

---

[⬅ Асинхронные паттерны](15-async-patterns.md) | [Далее: Проектирование ленты ➡](17-design-newsfeed.md)

# Глава 4. Observability (Наблюдаемость)

> Observability — способность понять внутреннее состояние системы по её внешним сигналам.  
> Три столпа: **Metrics**, **Logs**, **Traces**.

---

## 4.1 Три столпа Observability

```mermaid
graph TD
    subgraph "Observability"
        M[📊 Metrics<br/>Prometheus + Grafana<br/>ЧТО происходит]
        L[📝 Logs<br/>ELK / Loki<br/>ПОЧЕМУ произошло]
        T[🔗 Traces<br/>Jaeger / Zipkin<br/>ГДЕ произошло]
    end
    
    M --> D[Dashboard<br/>Alerting]
    L --> D
    T --> D
    D --> Ops[On-call инженер]
```

---

## 4.2 Metrics (Метрики)

Числовые показатели, агрегированные за период.

```mermaid
graph LR
    subgraph "Типы метрик"
        Counter[Counter<br/>Только растёт<br/>requests_total]
        Gauge[Gauge<br/>Текущее значение<br/>cpu_usage_percent]
        Histogram[Histogram<br/>Распределение<br/>request_duration_seconds]
        Summary[Summary<br/>Квантили<br/>request_duration_p99]
    end
```

### Prometheus + Micrometer (Spring Boot)

```java
@Component
public class OrderMetrics {
    private final Counter orderCounter;
    private final Timer orderLatency;
    private final Gauge activeOrdersGauge;

    public OrderMetrics(MeterRegistry registry) {
        this.orderCounter = Counter.builder("orders_created_total")
            .description("Total orders created")
            .tag("status", "success")
            .register(registry);

        this.orderLatency = Timer.builder("order_processing_duration")
            .description("Time to process an order")
            .publishPercentiles(0.5, 0.95, 0.99)  // p50, p95, p99
            .publishPercentileHistogram()
            .register(registry);

        this.activeOrdersGauge = Gauge.builder("orders_active", 
                orderRepository, OrderRepository::countActive)
            .register(registry);
    }

    public void recordOrder(Duration duration) {
        orderCounter.increment();
        orderLatency.record(duration);
    }
}
```

### RED и USE методы мониторинга

| Метод | Для чего | Метрики |
|-------|----------|---------|
| **RED** | Сервисы | **R**ate (RPS), **E**rrors (error rate), **D**uration (latency) |
| **USE** | Ресурсы | **U**tilization (% использования), **S**aturation (очередь), **E**rrors |

---

## 4.3 Logs (Логи)

```mermaid
graph LR
    App1[Service A] -->|JSON logs| Collector[Log Collector<br/>Fluentd / Filebeat]
    App2[Service B] --> Collector
    App3[Service C] --> Collector
    Collector --> Store[Elasticsearch<br/>/ Loki]
    Store --> UI[Kibana<br/>/ Grafana]
```

### Структурированные логи

```java
// ❌ ПЛОХО — неструктурированный лог
log.info("Order created for user " + userId + " amount " + amount);

// ✅ ХОРОШО — структурированный JSON (через logback + logstash-encoder)
log.info("Order created", 
    kv("userId", userId), 
    kv("orderId", orderId),
    kv("amount", amount),
    kv("traceId", MDC.get("traceId")));

// Результат:
// {"timestamp":"2025-01-15T10:30:00Z","level":"INFO",
//  "message":"Order created","userId":"42","orderId":"ord-123",
//  "amount":99.99,"traceId":"abc-def-123"}
```

### Correlation ID

```java
@Component
public class CorrelationFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        String correlationId = ((HttpServletRequest) req)
            .getHeader("X-Correlation-ID");
        if (correlationId == null) {
            correlationId = UUID.randomUUID().toString();
        }
        MDC.put("correlationId", correlationId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.clear();
        }
    }
}
```

---

## 4.4 Traces (Distributed Tracing)

```mermaid
graph LR
    Client -->|traceId: abc| Gateway
    Gateway -->|traceId: abc<br/>spanId: 1| OrderService
    OrderService -->|traceId: abc<br/>spanId: 2| PaymentService
    OrderService -->|traceId: abc<br/>spanId: 3| InventoryService
    PaymentService -->|traceId: abc<br/>spanId: 4| BankAPI
```

```
TraceID: abc-def-123
├── [Span 1] API Gateway        12ms
│   ├── [Span 2] Order Service  45ms
│   │   ├── [Span 3] DB Query   8ms
│   │   └── [Span 4] Payment    120ms ← BOTTLENECK!
│   │       └── [Span 5] Bank   110ms
│   └── [Span 6] Cache Get      1ms
└── Total: 178ms
```

### Spring Boot + OpenTelemetry

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 0.1  # 10% sampling в production
  otlp:
    tracing:
      endpoint: http://jaeger:4318/v1/traces
```

---

## 4.5 Alerting

```mermaid
graph TD
    Metrics[Prometheus Metrics] --> Rules[Alert Rules]
    Rules -->|threshold exceeded| AM[Alertmanager]
    AM -->|P1 Critical| PD[PagerDuty / Opsgenie]
    AM -->|P2 Warning| Slack[Slack Channel]
    AM -->|P3 Info| Email[Email]
    
    PD --> Oncall[On-call инженер 📱]
```

### Принципы хорошего алертинга

| Принцип | Описание |
|---------|----------|
| **Alert на симптомы, не причины** | "Error rate > 5%" вместо "CPU > 90%" |
| **Actionable alerts** | Каждый алерт должен требовать действия |
| **SLO-based** | Привязывать к Service Level Objectives |
| **Разные severity** | P1 (будит ночью) vs P3 (посмотрим утром) |
| **Избегать alert fatigue** | Слишком много алертов → все игнорируются |

---

## 4.6 Continuous Profiling

```mermaid
graph LR
    App[Java Application] -->|async-profiler<br/>1% CPU overhead| Collector[Profiling Collector]
    Collector --> Storage[Pyroscope /<br/>Grafana Phlare]
    Storage --> UI[Flame Graph UI]
```

Позволяет находить bottleneck-и прямо в production без воспроизведения.

```java
// async-profiler запуск через JVM args
// -agentpath:/opt/async-profiler/lib/libasyncProfiler.so=start,event=cpu,file=profile.jfr
// Или через Pyroscope Java agent:
// -javaagent:pyroscope.jar
// -Dpyroscope.server.address=http://pyroscope:4040
// -Dpyroscope.application.name=order-service
```

---

[⬅ API Design](03-api-design.md) | [Далее: Виды баз данных ➡](05-databases.md)

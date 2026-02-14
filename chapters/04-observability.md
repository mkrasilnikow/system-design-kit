# Глава 4. Observability (Наблюдаемость)

> Observability — способность понять внутреннее состояние системы по её внешним сигналам.
> Три столпа: **Metrics**, **Logs**, **Traces**.

---

## 4.1 Три столпа Observability

Observability — это не просто мониторинг. Мониторинг отвечает на вопрос «что сломалось?» для заранее известных сценариев. Observability позволяет ответить на вопрос «почему это происходит?» для ранее неизвестных проблем. В микросервисной архитектуре, где запрос проходит через 5-20 сервисов, традиционный мониторинг (проверка CPU, RAM, disk) недостаточен. Нужна возможность восстановить путь конкретного запроса, понять, где он замедлился, и почему.

Три столпа дополняют друг друга: **метрики** показывают, что проблема существует (error rate вырос), **логи** объясняют, что именно пошло не так (NullPointerException в OrderService), **трейсы** показывают, где проблема возникла в цепочке вызовов (PaymentService отвечал 5 секунд). На практике добавляется четвёртый столп — **profiling** (continuous profiling), который показывает, какие функции потребляют CPU/память в production.

Ключевой принцип — **correlation**: все три столпа должны быть связаны через общий идентификатор (trace ID, correlation ID). Увидев spike на дашборде метрик, инженер переходит к трейсам за этот период, находит медленный span, и по trace ID переходит к логам конкретного запроса. Без correlation каждый столп — изолированный инструмент, с correlation — единая система диагностики.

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

### Best practices

- **Внедряйте observability с первого дня** — добавлять в production-систему позже значительно сложнее
- **Используйте OpenTelemetry** — единый стандарт для metrics, logs, traces; поддерживается всеми major vendors (Datadog, Grafana, New Relic)
- **Correlation ID через все сервисы** — trace ID должен присутствовать в метриках, логах и трейсах
- **Dashboards для каждого сервиса** — RED метрики (Rate, Errors, Duration) как минимум
- **Runbooks для каждого алерта** — ссылка в алерте ведёт на документ с инструкцией по диагностике

### Примеры из реальных компаний

- **Google** — пионер observability с Dapper (distributed tracing), Monarch (metrics), и собственными log-системами. Google SRE Book определяет observability как фундамент site reliability engineering.
- **Uber** построил комплексную observability-платформу: M3 (metrics), Jaeger (traces, open-sourced), собственная log-платформа. Все три системы связаны через trace ID, что позволяет переходить между ними одним кликом.
- **Netflix** использует Atlas (metrics), Zuul/Mantis (log processing), Zipkin (traces). Observability — обязательное требование для каждого микросервиса при прохождении production readiness review.

---

## 4.2 Metrics (Метрики)

Метрики — числовые показатели, агрегированные за период времени. Это самый эффективный способ мониторинга: метрики компактны (числа), легко агрегируются, хорошо визуализируются и позволяют настраивать алерты. В отличие от логов (текстовые строки, дорого хранить и искать), метрики занимают фиксированный объём независимо от нагрузки.

Существует четыре основных типа метрик: **Counter** (монотонно растущее значение — количество запросов, ошибок), **Gauge** (текущее значение, может расти и падать — CPU usage, количество активных соединений), **Histogram** (распределение значений по бакетам — latency, размер ответа), **Summary** (аналог histogram, но с предвычисленными квантилями на клиенте). Histogram предпочтительнее Summary для серверных метрик: histogram можно агрегировать по нескольким инстансам, summary — нельзя.

### Google Four Golden Signals

Google SRE Book определяет четыре «золотых сигнала» — минимальный набор метрик для любого сервиса:

| Сигнал | Что измеряет | Пример метрики | Алерт |
|--------|-------------|---------------|-------|
| **Latency** | Время обработки запроса | `http_request_duration_seconds` (p50, p95, p99) | p99 > 500ms в течение 5 мин |
| **Traffic** | Нагрузка на сервис | `http_requests_total` (RPS) | RPS упал > 50% за 5 мин |
| **Errors** | Доля ошибок | `http_requests_total{status=~"5.."}` / total | Error rate > 1% в течение 5 мин |
| **Saturation** | Насколько «полон» сервис | CPU%, memory%, queue depth | CPU > 80% в течение 10 мин |

Latency нужно измерять отдельно для успешных и ошибочных запросов. Ошибка, вернувшаяся за 1ms, не должна «улучшать» метрику latency. Traffic измеряется в единицах, специфичных для сервиса: для web-сервера это RPS, для стриминга — concurrent connections, для storage — IOPS. Saturation — самая сложная для измерения: нужно знать capacity limits каждого ресурса.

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

RED и USE дополняют друг друга: RED для мониторинга сервисов (Application layer), USE для мониторинга инфраструктуры (CPU, RAM, disk, network). Для каждого сервиса нужен RED-дашборд, для каждого хоста/контейнера — USE-дашборд. Tom Wilkie (создатель Grafana Loki) предложил объединение — метод **THE** (Throughput, Heatmap of latency, Errors).

### Best practices

- **Используйте Four Golden Signals как минимум** — Latency, Traffic, Errors, Saturation для каждого сервиса
- **Histogram вместо Summary** — histogram агрегируется по инстансам, summary — нет
- **Не создавайте метрики с высокой кардинальностью** — метрика с тегом `user_id` создаст миллионы time series и убьёт Prometheus; используйте теги с ограниченным набором значений (status, method, path)
- **Именуйте метрики по конвенции Prometheus** — `http_requests_total` (counter), `http_request_duration_seconds` (histogram), `process_cpu_usage` (gauge)
- **Устанавливайте retention policy** — raw metrics за 15 дней, downsampled (1 min) за 90 дней, downsampled (1 hour) за 1 год
- **Pre-compute дашборды** — recording rules в Prometheus для часто используемых запросов; это снижает нагрузку на Prometheus при открытии дашборда

### Примеры из реальных компаний

- **Google** использует Monarch — глобальную систему метрик, способную обрабатывать триллионы time series. Four Golden Signals — обязательный минимум для каждого сервиса. SRE-команды строят SLI/SLO на основе этих метрик.
- **Netflix** использует Atlas — in-memory dimensional time series database. Atlas обрабатывает 2+ миллиарда time series, оптимизирован для real-time query (sub-second latency). Каждый микросервис автоматически экспортирует RED-метрики через Spectator (Netflix monitoring library).
- **Datadog** (используется Airbnb, Samsung, Peloton) предоставляет SaaS-платформу метрик с автоматическим anomaly detection: ML-модели определяют аномалии без ручной настройки порогов.

---

## 4.3 Logs (Логи)

Логи — текстовые записи о событиях в системе. Это наиболее детальный источник информации: в отличие от метрик (агрегированные числа), логи содержат контекст каждого конкретного события — stack trace, параметры запроса, состояние данных. При расследовании инцидента логи дают ответ на вопрос «что именно произошло с конкретным запросом/пользователем».

Главная проблема логов — объём. Типичный микросервис генерирует 1-10 GB логов в день. Кластер из 100 сервисов — 100 GB - 1 TB в день. За год — десятки терабайт. Хранение, индексирование и поиск по такому объёму — серьёзная инженерная задача. Два основных подхода: **ELK stack** (Elasticsearch + Logstash + Kibana) — мощный full-text search, дорогой по ресурсам; **Grafana Loki** — хранит только метаданные (labels), не индексирует содержимое, значительно дешевле, но поиск по тексту медленнее.

Структурированные логи (structured logging) — стандарт де-факто для production-систем. Вместо текстовой строки «Order created for user 42 amount 99.99» генерируется JSON: `{"event": "order_created", "userId": "42", "amount": 99.99}`. Структурированные логи легко парсить, фильтровать и агрегировать. В Java для structured logging используют logback + logstash-logback-encoder, который автоматически генерирует JSON.

### ELK stack vs Grafana Loki

| Характеристика | ELK (Elasticsearch) | Grafana Loki |
|----------------|-------------------|-------------|
| **Индексирование** | Full-text search по всем полям | Только labels (stream selectors) |
| **Стоимость** | Высокая (RAM, disk для индексов) | Низкая (хранение в S3/GCS, минимум RAM) |
| **Поиск** | Быстрый по любому полю | Быстрый по labels, медленный по тексту |
| **Масштабирование** | Сложное (Elasticsearch cluster) | Простое (stateless, object storage) |
| **Интеграция** | Kibana | Grafana (рядом с метриками и трейсами) |
| **Когда выбирать** | Нужен сложный поиск, compliance | Экономия, интеграция с Grafana стеком |

### Уровни логирования

| Уровень | Когда использовать | Пример |
|---------|-------------------|--------|
| **ERROR** | Ошибка, требующая внимания; запрос не обработан | Не удалось подключиться к БД, payment failed |
| **WARN** | Потенциальная проблема, система работает | Retry succeeded, deprecated API called |
| **INFO** | Значимые бизнес-события | Order created, user logged in |
| **DEBUG** | Детали для отладки | SQL query, cache hit/miss |
| **TRACE** | Максимальная детализация | Method entry/exit, variable values |

В production используйте INFO как default level. DEBUG/TRACE включайте динамически (через actuator endpoint или feature flag) при расследовании проблем. Чрезмерное логирование (DEBUG в production) увеличивает стоимость хранения и может снизить производительность (I/O overhead).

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

### Best practices

- **Структурированные логи (JSON) обязательны** — текстовые логи невозможно эффективно парсить и фильтровать в production
- **Не логируйте PII (Personally Identifiable Information)** — email, номер карты, пароль; используйте маскирование или hashing
- **Включайте trace ID в каждый лог** — через MDC (Mapped Diagnostic Context) в Java; это связывает логи с трейсами
- **Log sampling для высоконагруженных путей** — не логируйте каждый запрос; логируйте 1% на hot path + 100% ошибок
- **Retention policy** — hot logs 7-14 дней (быстрый поиск), cold logs 90 дней - 1 год (compliance); используйте tiering (SSD → S3)
- **Не используйте логи для метрик** — не считайте error rate через `grep ERROR | wc -l`; используйте Prometheus counters
- **Динамическое изменение log level** — Spring Boot Actuator `/actuator/loggers` позволяет включить DEBUG для конкретного класса без рестарта

### Примеры из реальных компаний

- **Uber** обрабатывает петабайты логов в день. Используют ELK stack с кастомным query language для быстрого поиска. Каждый лог автоматически обогащается trace ID, service name, host, datacenter.
- **Stripe** использует structured logging с обязательным маскированием PII. Все логи содержат `request_id`, по которому можно восстановить полный путь запроса через все сервисы.
- **Airbnb** мигрировал с ELK на Grafana Loki для экономии: стоимость хранения логов снизилась в 5-10 раз при сохранении приемлемого времени поиска по labels.
- **Datadog** предлагает Log Patterns — автоматическую кластеризацию логов по шаблонам, что помогает быстро найти новые типы ошибок среди миллионов записей.

---

## 4.4 Traces (Distributed Tracing)

Distributed tracing — технология отслеживания пути запроса через распределённую систему. Каждый запрос получает уникальный trace ID, который передаётся через все сервисы. Внутри трейса каждый сервис создаёт span — единицу работы с информацией о начале, конце, тегах и статусе. Дерево span-ов показывает полную картину обработки запроса: какие сервисы участвовали, сколько времени заняла каждая операция, где возник bottleneck.

Без distributed tracing отладка проблем в микросервисной архитектуре — как поиск иголки в стоге сена. Пользователь жалуется на медленную загрузку страницы, но запрос прошёл через API Gateway, AuthService, ProductService, RecommendationService, PriceService, InventoryService. Какой сервис виноват? С distributed tracing ответ виден мгновенно: находим трейс по request ID и видим, что RecommendationService отвечал 3 секунды из 3.5 секунд общего времени.

Sampling — критический аспект tracing в production. Хранить 100% трейсов невозможно: при 10K RPS это миллионы span-ов в секунду. Стратегии sampling: **probabilistic** (хранить 1-10% трейсов случайно), **rate-limiting** (максимум N трейсов в секунду), **adaptive/tail-based** (хранить 100% медленных и ошибочных трейсов, 1% нормальных). Tail-based sampling — gold standard: он гарантирует, что все проблемные запросы будут видны, при минимальном объёме хранения.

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

### Стратегии sampling

| Стратегия | Описание | Overhead | Полнота |
|-----------|----------|----------|---------|
| **Head-based probabilistic** | Решение о sampling принимается в начале (gateway) | Минимальный | Пропускает редкие ошибки |
| **Rate-limiting** | Максимум N трейсов в секунду | Минимальный | Пропускает при высокой нагрузке |
| **Tail-based** | Решение принимается после завершения трейса | Высокий (хранить все временно) | 100% ошибок и медленных запросов |
| **Adaptive** | Динамически меняет sampling rate | Средний | Хороший баланс |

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

### Best practices

- **Используйте OpenTelemetry** — единый стандарт, замена OpenTracing и OpenCensus; поддерживается Jaeger, Zipkin, Datadog, Grafana Tempo
- **Tail-based sampling для production** — не теряйте error traces; используйте OpenTelemetry Collector с tail sampling processor
- **Добавляйте бизнес-контекст в span tags** — `user_id`, `order_id`, `payment_method`; это ускоряет диагностику
- **Инструментируйте все внешние вызовы** — HTTP, gRPC, database, cache, message queue; каждый вызов = отдельный span
- **Устанавливайте span limits** — максимум атрибутов, событий, ссылок на span; предотвращает memory leak
- **Sampling decision на входе** — передавайте sampling decision downstream через W3C Trace Context header; все сервисы в цепочке должны следовать одному решению

### Когда tracing необходим

Distributed tracing особенно ценен в следующих ситуациях:
- **Микросервисная архитектура** — запрос проходит через 3+ сервиса
- **Отладка latency** — нужно найти, какой сервис замедляет ответ
- **Dependency mapping** — понять, какие сервисы зависят друг от друга
- **Migration** — при переезде с монолита на микросервисы трейсы показывают реальные зависимости
- **SLO compliance** — привязка трейсов к SLO позволяет понять, почему SLO нарушается

### Примеры из реальных компаний

- **Uber** создал и open-sourced **Jaeger** — одну из самых популярных систем distributed tracing. Jaeger был разработан для отслеживания запросов через тысячи микросервисов Uber. Uber использует adaptive sampling: для сервисов с низким трафиком — 100% трейсов, для high-traffic — адаптивный rate. Jaeger помогает Uber выявлять cross-service latency issues, которые невозможно обнаружить метриками одного сервиса.
- **Google Dapper** — пионер distributed tracing (2010), описанный в знаменитой paper. Dapper вдохновил создание Zipkin (Twitter), Jaeger (Uber), и стандарта OpenTelemetry. Ключевые идеи Dapper: low overhead (< 0.01% impact на latency), sampling, и annotation-based API.
- **Pinterest** использует distributed tracing для оптимизации загрузки пинов: трейсы показали, что 70% latency приходилось на один внутренний сервис с неоптимальным DB-запросом. Исправление этого запроса снизило p99 latency на 40%.
- **Grafana Tempo** — система хранения трейсов, оптимизированная для cost: хранит трейсы в object storage (S3/GCS), не индексирует — поиск по trace ID через logs (Loki) или metrics (Prometheus). Используется компаниями, которые хотят observability без высокой стоимости Elasticsearch.

---

## 4.5 Alerting

Алертинг — мост между observability и action. Метрики, логи и трейсы бесполезны, если никто не узнаёт о проблеме вовремя. Цель алертинга — уведомить нужного человека о нужной проблеме в нужное время. Звучит просто, но на практике алертинг — одна из самых сложных задач в operations: слишком много алертов = alert fatigue (все игнорируют), слишком мало = пропущенные инциденты.

Хороший алерт отвечает трём критериям: **actionable** (инженер может что-то сделать), **urgent** (требует немедленного внимания, а не «когда-нибудь»), **unique** (не дублирует другие алерты). Алерт «CPU > 90%» плохой: CPU может быть 95% при нормальной работе (busy season). Алерт «Error rate > 1% AND p99 latency > 2s в течение 5 минут» хороший: он показывает, что пользователи страдают, и требует расследования.

Alert fatigue — главный враг on-call инженеров. Когда приходит 50 алертов в день, большинство из которых ложные (flapping, transient spikes), инженер перестаёт реагировать на все — включая критические. Решение: регулярный review алертов (раз в месяц), удаление нешумных алертов, агрегация связанных алертов, и чёткое разделение на severity levels.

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

### Severity levels и routing

| Severity | Описание | Routing | Время реакции |
|----------|----------|---------|---------------|
| **P1 / Critical** | Сервис недоступен, данные теряются, SLA под угрозой | PagerDuty → on-call engineer (phone call + SMS) | 5 минут |
| **P2 / High** | Деградация, часть пользователей затронута | PagerDuty → on-call (push notification) | 30 минут |
| **P3 / Medium** | Проблема есть, но не влияет на пользователей | Slack #alerts channel | Рабочее время |
| **P4 / Low** | Информационный, для awareness | Email / dashboard | Следующий sprint |

### On-call best practices

Здоровая on-call ротация — основа reliability. Выгорание on-call инженеров ведёт к текучке кадров и снижению quality of incident response.

- **Ротация 1 неделя** — оптимальный баланс; 2 недели — слишком долго, 1 день — нет continuity
- **Primary + secondary** — primary получает алерты первым, secondary — через 15 минут, если primary не ответил
- **Максимум 2 инцидента за on-call shift** — если больше, значит система или алертинг требуют улучшения
- **Compensation** — on-call оплачивается: фиксированная ставка за неделю + бонус за каждый incident response ночью
- **Post-incident review (PIR)** — после каждого P1/P2 инцидента проводится blameless post-mortem с action items
- **Runbook для каждого алерта** — алерт без runbook бесполезен; инженер видит проблему, но не знает, что делать

### Best practices

- **SLO-based alerting** — алерт срабатывает, когда error budget сгорает слишком быстро; Google рекомендует burn rate alerts (если текущий error rate «сожжёт» месячный бюджет за 1 час → P1)
- **Multi-window alerts** — проверяйте threshold на нескольких окнах (1 мин, 5 мин, 30 мин); это уменьшает false positives от transient spikes
- **Grouping и deduplication** — связанные алерты группируются; 100 алертов «pod crash» → один алерт «50% pods unhealthy in service X»
- **Silence и maintenance windows** — при planned maintenance заглушайте алерты для затронутых сервисов
- **Alert review раз в месяц** — удаляйте или переделывайте алерты, которые не привели к action за последний месяц
- **Runbook URL в каждом алерте** — поле `runbook_url` в Prometheus alert rule; ведёт на wiki с шагами диагностики

### Примеры из реальных компаний

- **PagerDuty** — стандарт де-факто для incident management. Поддерживает escalation policies (primary → secondary → manager), on-call schedules, и analytics (MTTA, MTTR). Интегрируется с Prometheus Alertmanager, Datadog, Grafana.
- **Google SRE** использует error budget-based alerting: если сервис имеет SLO 99.9%, то error budget = 0.1% за 30 дней. Если за последний час потрачено 10% месячного бюджета — это P1 alert. Если за 6 часов потрачено 5% — P2. Этот подход автоматически калибрует severity.
- **Netflix** минимизирует alert fatigue через агрегацию: вместо алерта на каждый failing pod — алерт на degrade сервиса (error rate > threshold). Canary analysis автоматически определяет, является ли проблема деплоем или инфраструктурой.
- **Slack** публикует on-call handbook с чёткими guidelines: каждый алерт категоризирован (customer-facing vs internal), каждый имеет runbook, после каждого incident — blameless post-mortem.

---

## 4.6 SLI / SLO / SLA Framework

SLI, SLO и SLA — фреймворк из Google SRE Book для формализации reliability. Это не просто buzzwords — это инструмент принятия решений: «можем ли мы деплоить?», «стоит ли инвестировать в reliability?», «нужен ли новый инженер в on-call?».

**SLI (Service Level Indicator)** — количественная метрика quality of service. Измеряется как ratio: доля «хороших» событий к общему количеству. Например: «доля запросов, вернувших 2xx за < 300ms» = 99.87%. SLI должен быть measurement, а не target — это факт, а не цель.

**SLO (Service Level Objective)** — целевое значение SLI. Например: «99.9% запросов должны возвращать 2xx за < 300ms за rolling 30 days». SLO — это внутренняя цель команды. Из SLO вычисляется error budget: если SLO = 99.9%, error budget = 0.1% = ~43 минуты downtime в месяц.

**SLA (Service Level Agreement)** — юридический контракт с клиентами. SLA всегда мягче SLO (SLA = 99.9%, SLO = 99.95%), создавая буфер. Нарушение SLA ведёт к финансовым penalties (кредиты, возвраты). Нарушение SLO — к action items (freeze deploys, fix reliability).

| Термин | Что это | Кто определяет | Пример | Последствие нарушения |
|--------|---------|---------------|--------|----------------------|
| **SLI** | Измеренная метрика | Engineering | 99.87% успешных запросов | Факт, нет последствий |
| **SLO** | Внутренняя цель | Engineering + Product | 99.9% за 30 дней | Freeze deploys, fix reliability |
| **SLA** | Юридический контракт | Business + Legal | 99.9% availability | Финансовые penalties |

### Error Budget

Error budget — ключевая концепция SRE: количество «допустимых ошибок» за период. Если SLO = 99.9% за 30 дней:

```
Error budget = 100% - 99.9% = 0.1%
В минутах: 30 дней × 24 часа × 60 минут × 0.001 = 43.2 минуты

Если за первые 2 недели потрачено 20 минут error budget:
- Осталось 23.2 минуты на оставшиеся 2 недели
- Решение: замедлить deployments, провести reliability sprint
```

Error budget создаёт объективный framework для баланса между velocity (новые фичи) и reliability (стабильность). Когда бюджет исчерпан — замораживаем релизы и фиксим stability. Когда бюджет не тратится — можно деплоить агрессивнее.

### Best practices

- **Выбирайте SLI, значимые для пользователя** — «HTTP 2xx rate» лучше, чем «CPU < 80%»; пользователь не видит CPU, он видит ошибки
- **SLO = SLA + buffer** — если SLA = 99.9%, SLO должен быть 99.95%; buffer даёт время на реакцию до нарушения SLA
- **Не устанавливайте SLO 100%** — это невозможно и создаёт перфекционизм; 99.99% допускает ~4 минуты ошибок в месяц
- **Error budget policy** — документируйте, что происходит при исчерпании budget: freeze deploys, reliability sprint, postmortem
- **SLO для каждого critical user journey** — не один SLO на весь сервис, а отдельные SLO для «оформление заказа», «поиск товара», «авторизация»
- **Review SLO ежеквартально** — SLO слишком строгие (всегда нарушаем) или слишком мягкие (никогда не тратим budget) — пересмотрите

### Примеры из реальных компаний

- **Google** — создатель SLI/SLO/SLA фреймворка. Каждый сервис Google имеет SLO, утверждённый VP Engineering. Error budget используется как gate для deployment: если бюджет исчерпан, автоматически блокируются non-critical deploys. SRE-команда и product-команда совместно владеют error budget.
- **Amazon AWS** публикует SLA для каждого сервиса: S3 = 99.9% availability, EC2 = 99.99% per region. При нарушении SLA клиенты получают credits (до 30% от месячного счёта). Внутренние SLO значительно строже опубликованных SLA.
- **Atlassian** (Jira, Confluence) публикует status page с real-time SLI: uptime %, response time, incident history. SLO привязаны к customer-facing user journeys: «создание issue», «загрузка доски», «поиск».
- **Shopify** использует error budget для управления Black Friday preparation: за 2 месяца до Black Friday SLO ужесточаются, и non-essential deploys замораживаются для накопления error budget.

---

## 4.7 Continuous Profiling

Continuous profiling — постоянный сбор профилей производительности (CPU, memory, allocations) в production с минимальным overhead (< 1%). В отличие от tracing (показывает путь запроса) и метрик (показывает агрегированные числа), profiling показывает, какие конкретно функции и строки кода потребляют ресурсы. Это четвёртый столп observability.

Традиционно профилирование выполнялось локально (на dev-машине) или в staging. Но production-нагрузка существенно отличается: другие данные, другие паттерны использования, race conditions, GC pressure. Continuous profiling позволяет увидеть production-bottleneck напрямую, без воспроизведения. Типичный сценарий: метрики показывают рост CPU на 20%, трейсы показывают замедление в OrderService, а профиль (flame graph) показывает, что 40% CPU тратится на JSON serialization в методе buildResponse().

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

### Best practices

- **Используйте async-profiler для Java** — минимальный overhead, поддерживает CPU, allocations, wall-clock, lock profiling
- **Flame graphs для визуализации** — интуитивно показывают, где тратится время; широкие «башни» = bottleneck
- **Diff flame graphs** — сравнивайте профили до и после деплоя; это показывает performance regression
- **Profile в production, не в staging** — production имеет уникальные паттерны нагрузки, которые невозможно воспроизвести
- **Tag profiles с версией** — привязывайте профиль к git commit, чтобы видеть, какой коммит вызвал regression

### Примеры из реальных компаний

- **Google** использует continuous profiling для всех production-сервисов через Google-Wide Profiling (GWP). Это позволяет экономить миллионы долларов на infrastructure, находя inefficient code patterns.
- **Netflix** применяет continuous profiling через FlameScope для анализа GC pressure и allocation hotspots в JVM-сервисах.
- **Grafana Pyroscope** (open-source) и **Grafana Phlare** предоставляют continuous profiling с интеграцией в Grafana: от дашборда метрик → к flame graph конкретного сервиса за конкретный период. Используется компаниями, которые хотят полную observability (metrics + logs + traces + profiles) в одном UI.

---

[⬅ API Design](03-api-design.md) | [Далее: Виды баз данных ➡](05-databases.md)

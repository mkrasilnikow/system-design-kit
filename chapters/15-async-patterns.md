# Глава 15. Асинхронные паттерны

---

Асинхронная обработка — фундаментальный подход для построения масштабируемых и отказоустойчивых систем. Вместо ожидания ответа клиент получает подтверждение о принятии запроса, а обработка происходит в фоне.

> **Ключевой принцип:** Если операция не требует немедленного ответа — делайте её асинхронно.

---

## 15.1 Point-to-Point

```mermaid
graph LR
    P[Producer] -->|message| Q[(Queue)]
    Q -->|один consumer| C[Consumer]
    Note[Каждое сообщение<br/>обрабатывается<br/>ровно одним consumer]
```

Используется для задач, которые нельзя обработать дважды (оплата, отправка email).

**Семантика доставки:**
- **At-most-once** — сообщение может потеряться, но никогда не дублируется. Подходит для некритичных метрик.
- **At-least-once** — сообщение может быть доставлено повторно. Consumer должен быть идемпотентным. Самый распространённый вариант.
- **Exactly-once** — гарантия ровно одной обработки. Дорого и сложно (Kafka Exactly-Once Semantics через транзакции).

**Пример: Amazon SQS**

Amazon SQS — один из старейших managed queue сервисов. Используется внутри Amazon для обработки заказов. Каждый заказ на Amazon.com проходит через десятки SQS-очередей: валидация, проверка fraud, резервирование inventory, обработка платежа, отправка уведомления.

---

## 15.2 Pub/Sub

```mermaid
graph TD
    P[Publisher] -->|publish| T[Topic / Exchange]
    T --> Q1[Consumer Group A<br/>Все получают копию]
    T --> Q2[Consumer Group B<br/>Все получают копию]
    T --> Q3[Consumer Group C<br/>Все получают копию]
```

В Kafka: каждая consumer group получает ВСЕ сообщения. Внутри группы — распределение по partition.

### Kafka Consumer Groups подробнее

```mermaid
graph TD
    subgraph "Topic: orders (6 partitions)"
        P0[Partition 0]
        P1[Partition 1]
        P2[Partition 2]
        P3[Partition 3]
        P4[Partition 4]
        P5[Partition 5]
    end

    subgraph "Consumer Group: analytics (3 consumers)"
        C1["Consumer 1<br/>P0, P1"]
        C2["Consumer 2<br/>P2, P3"]
        C3["Consumer 3<br/>P4, P5"]
    end

    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2
    P4 --> C3
    P5 --> C3
```

**Правила:**
- Один partition обрабатывается ровно одним consumer в группе
- Если consumers больше, чем partitions — лишние простаивают
- При падении consumer его partitions автоматически перераспределяются (rebalancing)
- Количество partitions определяет максимальный параллелизм внутри группы

---

## 15.3 Competing Consumers

```mermaid
graph TD
    P["Producer<br/>100 msg/sec"] --> Q[(Queue)]
    Q --> C1["Consumer 1<br/>~33 msg/sec"]
    Q --> C2["Consumer 2<br/>~33 msg/sec"]
    Q --> C3["Consumer 3<br/>~33 msg/sec"]
```

**Competing Consumers** — паттерн, при котором несколько consumer конкурируют за сообщения из одной очереди. Каждое сообщение обрабатывается ровно одним consumer.

### Когда использовать

- Throughput одного consumer недостаточен
- Нужно горизонтальное масштабирование обработки
- Задачи независимы друг от друга

### Auto-scaling consumers

```java
// Пример: динамическое масштабирование consumers на основе queue depth
@Component
public class ConsumerAutoScaler {

    @Scheduled(fixedRate = 30_000)
    public void adjustConsumerCount() {
        long queueDepth = getQueueDepth("order-processing");
        int currentConsumers = getRunningConsumerCount();

        // Target: каждый consumer обрабатывает ~1000 сообщений
        int desiredConsumers = Math.max(1,
            Math.min((int)(queueDepth / 1000) + 1, MAX_CONSUMERS));

        if (desiredConsumers > currentConsumers) {
            scaleUp(desiredConsumers - currentConsumers);
        } else if (desiredConsumers < currentConsumers) {
            scaleDown(currentConsumers - desiredConsumers);
        }
    }
}
```

**Пример: Uber async processing.** Uber обрабатывает миллионы events в секунду. Каждый ride event (request, match, start, end, payment) проходит через Kafka с competing consumers. Количество consumer инстансов автоматически масштабируется на основе queue lag. Uber использует собственную платформу **uWorker** для управления async workers, которая обеспечивает auto-scaling, rate limiting и graceful shutdown.

### Важные аспекты

| Аспект | Описание |
|--------|----------|
| **Message ordering** | Не гарантирован между consumers. Используйте partition key для ordering |
| **Visibility timeout** | Если consumer не подтвердил обработку за N секунд, сообщение вернётся в очередь |
| **Poison messages** | Сообщения, вызывающие ошибку → блокируют consumer. Решение: DLQ |
| **Idempotency** | Обязательна, т.к. at-least-once delivery |

---

## 15.4 Priority Queues

```mermaid
graph TD
    P["Producer"] --> Router{"Priority Router"}
    Router -->|"HIGH"| QH[("High Priority Queue")]
    Router -->|"MEDIUM"| QM[("Medium Priority Queue")]
    Router -->|"LOW"| QL[("Low Priority Queue")]

    QH -->|"обработка первая"| C1["Consumer Pool"]
    QM -->|"обработка вторая"| C1
    QL -->|"обработка последняя"| C1
```

### Стратегии реализации

**1. Отдельные очереди по приоритету:**
```java
@Service
public class PriorityRouter {
    public void route(Task task) {
        String queue = switch (task.getPriority()) {
            case HIGH   -> "tasks.high";
            case MEDIUM -> "tasks.medium";
            case LOW    -> "tasks.low";
        };
        rabbitTemplate.convertAndSend(queue, task);
    }
}

// Consumer — сначала high, потом medium, потом low
@Component
public class PriorityConsumer {
    @Scheduled(fixedDelay = 100)
    public void consume() {
        Message msg = rabbitTemplate.receive("tasks.high", 0);
        if (msg == null) msg = rabbitTemplate.receive("tasks.medium", 0);
        if (msg == null) msg = rabbitTemplate.receive("tasks.low", 0);
        if (msg != null) process(msg);
    }
}
```

**2. Weighted consumers:**
- 6 consumers на HIGH, 3 на MEDIUM, 1 на LOW
- Пропорциональное распределение ресурсов

**Проблема starvation:** Если high-priority сообщений постоянно много, low-priority никогда не обработаются. Решения:
- **Aging** — приоритет сообщения повышается с возрастом
- **Guaranteed capacity** — минимум 1 consumer выделен для каждого уровня
- **Fair scheduling** — weighted round-robin между уровнями

**Пример:** Платёжные системы используют priority queues: immediate payments (HIGH), same-day settlements (MEDIUM), batch reconciliation (LOW).

---

## 15.5 Request-Response через очередь

```mermaid
sequenceDiagram
    participant Client
    participant RequestQ as Request Queue
    participant Worker
    participant ReplyQ as Reply Queue

    Client->>RequestQ: {correlationId: "abc",<br/>replyTo: "reply-queue",<br/>payload: {...}}
    RequestQ->>Worker: Обработка
    Worker->>ReplyQ: {correlationId: "abc",<br/>result: {...}}
    ReplyQ->>Client: Получение результата<br/>по correlationId
```

**Зачем нужен, если есть обычный HTTP?**
- Длительные операции (генерация отчётов, обработка видео)
- Worker может быть за firewall / в другой сети
- Возможность повторной обработки при сбое worker
- Load leveling — очередь сглаживает пики нагрузки

---

## 15.6 Отложенное выполнение

```mermaid
graph TD
    App[Application] -->|score = executeAt| Redis[(Redis Sorted Set<br/>delayed:tasks)]
    Poller[Scheduled Poller<br/>каждую секунду] -->|ZRANGEBYSCORE 0..now| Redis
    Poller -->|execute| Worker[Task Worker]
```

```java
// Добавление отложенной задачи
public void schedule(String taskId, Instant executeAt, String payload) {
    redisTemplate.opsForZSet()
        .add("delayed:tasks", taskId + ":" + payload, executeAt.toEpochMilli());
}

// Поллер
@Scheduled(fixedRate = 1000)
public void pollDelayedTasks() {
    double now = Instant.now().toEpochMilli();
    Set<String> tasks = redisTemplate.opsForZSet()
        .rangeByScore("delayed:tasks", 0, now);
    for (String task : tasks) {
        if (redisTemplate.opsForZSet().remove("delayed:tasks", task) > 0) {
            // Атомарное удаление → только один worker обработает
            taskExecutor.execute(task);
        }
    }
}
```

### Use Cases

| Сценарий | Задержка | Пример |
|----------|----------|--------|
| Отмена неоплаченного заказа | 30 минут | E-commerce: "Оплатите заказ в течение 30 мин" |
| Напоминание о корзине | 1-24 часа | Email: "Вы забыли товары в корзине" |
| Retry после ошибки | Секунды-минуты | Exponential backoff |
| Scheduled notifications | Дни | "Ваш рейс через 24 часа" |

---

## 15.7 Dead Letter Queue (DLQ)

```mermaid
graph TD
    P[Producer] --> Q[Main Queue]
    Q --> C[Consumer]
    C -->|Ошибка, retry 1| Q
    C -->|Ошибка, retry 2| Q
    C -->|Ошибка, retry 3| Q
    C -->|Max retries exceeded!| DLQ[Dead Letter Queue ☠️]
    DLQ --> Admin[Анализ и ручная обработка]
```

```java
// Spring Kafka DLQ
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(template,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition()));

    return new DefaultErrorHandler(recoverer,
        new FixedBackOff(1000L, 3)); // 3 попытки с интервалом 1 сек
}
```

**DLQ обязателен в production** — без него проблемные сообщения блокируют обработку всей очереди.

### Работа с DLQ

```mermaid
graph TD
    DLQ["Dead Letter Queue"] --> Dashboard["DLQ Dashboard"]
    Dashboard --> Analyze["Анализ причины"]
    Analyze --> Fix["Исправление бага"]
    Fix --> Replay["Replay сообщений<br/>обратно в main queue"]
```

**Best practices для DLQ:**
1. **Сохраняйте контекст ошибки** — причина ошибки, stack trace, количество retry
2. **Мониторинг DLQ размера** — алерт если DLQ растёт
3. **Инструмент для replay** — возможность переотправить сообщения после исправления бага
4. **TTL для DLQ** — старые сообщения автоматически удаляются (7-30 дней)
5. **Отдельные DLQ для разных типов ошибок** — transient errors vs permanent errors

---

## 15.8 Transactional Outbox

*(Паттерн рассмотрен в Главе 14, здесь — краткое напоминание в контексте async.)*

```mermaid
graph LR
    Service["Service"] -->|"1. Save data + event<br/>в одной TX"| DB[(Database)]
    Relay["Message Relay<br/>(Polling / CDC)"] -->|"2. Read outbox"| DB
    Relay -->|"3. Publish"| Kafka[Message Broker]
```

**Проблема:** Нужно атомарно сохранить данные в БД И отправить сообщение в broker. Две системы — нет распределённой транзакции.

**Решение:** Записать событие в outbox-таблицу в той же транзакции, что и бизнес-данные. Message relay (polling или CDC) асинхронно читает outbox и публикует в broker.

**Это мост между синхронным миром (ACID-транзакция) и асинхронным (message broker).**

---

## 15.9 Async vs Sync: Decision Framework

```mermaid
graph TD
    Start["Нужен ли немедленный ответ?"] -->|Да| Sync["Синхронный вызов"]
    Start -->|Нет| Q2{"Операция длительная<br/>(> 1 сек)?"}
    Q2 -->|Да| Async["Асинхронно через queue"]
    Q2 -->|Нет| Q3{"Нужна ли decoupling<br/>между сервисами?"}
    Q3 -->|Да| Async
    Q3 -->|Нет| Q4{"Ожидаются пики<br/>нагрузки?"}
    Q4 -->|Да| Async
    Q4 -->|Нет| Sync
```

| Критерий | Sync | Async |
|----------|:----:|:-----:|
| Клиент ждёт ответ | ✅ | ❌ (polling / webhook / SSE) |
| Latency критична | ✅ | ❌ |
| Нужен load leveling | ❌ | ✅ |
| Нужна decoupling | ❌ | ✅ |
| Длительная обработка | ❌ | ✅ |
| Burst traffic | ❌ (перегрузка) | ✅ (очередь буферизирует) |
| Отказоустойчивость | ❌ (каскадный сбой) | ✅ (retry из очереди) |

### Гибридный подход

Часто используется комбинация: синхронное API для клиента + асинхронная обработка внутри:

```java
// Клиент получает быстрый ответ
@PostMapping("/orders")
public ResponseEntity<OrderResponse> createOrder(@RequestBody OrderRequest req) {
    String orderId = UUID.randomUUID().toString();

    // Сохраняем заказ в статусе PENDING (быстро, синхронно)
    orderRepository.save(new Order(orderId, req, OrderStatus.PENDING));

    // Отправляем в очередь для async обработки
    kafkaTemplate.send("order-processing", orderId, req);

    // Клиент получает ответ за ~50ms
    return ResponseEntity.accepted()
        .body(new OrderResponse(orderId, "PENDING", "/orders/" + orderId));
}

// Клиент проверяет статус через polling
@GetMapping("/orders/{id}")
public OrderStatus getOrderStatus(@PathVariable String id) {
    return orderRepository.findById(id).getStatus();
}
```

**Пример: Netflix async microservices.** Netflix активно использует асинхронную обработку. Когда пользователь нажимает Play, синхронно выполняется только авторизация и получение streaming URL. Всё остальное — асинхронно: обновление viewing history, рекомендации, analytics, billing events. Это позволяет начать воспроизведение за < 1 секунды, даже если downstream-сервисы медленные или недоступные.

---

## Сводная таблица

| Паттерн | Тип | Когда |
|---------|-----|-------|
| **Point-to-Point** | Messaging | Задача для одного consumer |
| **Pub/Sub** | Messaging | Одно событие → много подписчиков |
| **Competing Consumers** | Scaling | Горизонтальное масштабирование обработки |
| **Priority Queues** | QoS | Разные SLA для разных типов задач |
| **Request-Response** | Messaging | Async RPC через очередь |
| **Delayed Execution** | Scheduling | Отложенные задачи |
| **DLQ** | Error handling | Обработка "ядовитых" сообщений |
| **Transactional Outbox** | Reliability | Атомарная запись + publish |

---

[⬅ Событийная архитектура](14-event-driven-consensus.md) | [Далее: Отказоустойчивость ➡](16-fault-tolerance.md)

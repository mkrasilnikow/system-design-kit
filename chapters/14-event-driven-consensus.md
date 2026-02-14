# Глава 14. Событийно-ориентированная архитектура и консенсус

---

Событийно-ориентированная архитектура (Event-Driven Architecture, EDA) — один из ключевых подходов к построению распределённых систем. Вместо прямых синхронных вызовов сервисы общаются через события, что обеспечивает слабую связность, масштабируемость и устойчивость к сбоям.

> **Ключевой принцип:** "Don't ask, listen." Сервисы не запрашивают данные друг у друга — они реагируют на события.

---

## 14.1 Виды событийной архитектуры

### Event Notification

```mermaid
sequenceDiagram
    participant OrderService
    participant Kafka
    participant NotificationService
    participant InventoryService

    OrderService->>Kafka: OrderCreated {orderId: 123}
    Note over Kafka: Минимум данных — только факт
    Kafka->>NotificationService: OrderCreated {orderId: 123}
    NotificationService->>OrderService: GET /orders/123
    Kafka->>InventoryService: OrderCreated {orderId: 123}
    InventoryService->>OrderService: GET /orders/123
```

- ✅ Минимальная связность, маленькие события
- ❌ Подписчики делают обратные вызовы → нагрузка на producer

**Когда использовать:** Когда данные в событии быстро устаревают и подписчикам всегда нужна свежая версия. Пример: событие `PriceChanged` — подписчик запрашивает актуальную цену, а не использует цену из события (она могла измениться снова).

### Event-Carried State Transfer

```mermaid
sequenceDiagram
    participant OrderService
    participant Kafka
    participant NotificationService

    OrderService->>Kafka: OrderCreated {orderId: 123,<br/>userId: 42, items: [...],<br/>total: 500, address: {...}}
    Note over Kafka: Все данные внутри события
    Kafka->>NotificationService: Все данные есть — callback не нужен!
```

- ✅ Нет обратных вызовов, подписчики автономны
- ❌ Тяжёлые события, дублирование данных

**Когда использовать:** Когда подписчикам нужна автономность и низкая latency. Подписчики могут хранить локальную копию данных и не зависеть от доступности producer. Этот подход используется в CQRS для построения read-моделей.

### Event Collaboration (Хореография)

```mermaid
graph LR
    OS[Order Service<br/>OrderCreated] -->|event| IS[Inventory<br/>InventoryReserved]
    IS -->|event| PS[Payment<br/>PaymentProcessed]
    PS -->|event| NS[Notification<br/>UserNotified]
    PS -->|failure| IS
    IS -->|compensation| OS
```

**Хореография** — это когда бизнес-процесс распределён между сервисами, и каждый сервис знает, на какие события реагировать и какие события публиковать. Нет центрального координатора.

**Преимущества:** максимальная decoupling, нет SPOF.
**Недостатки:** сложно отследить весь flow, сложно добавлять новые шаги, трудно понять "где застрял заказ".

---

## 14.2 Event Sourcing

### Концепция

Вместо хранения **текущего состояния** объекта мы храним **последовательность событий**, которые привели к этому состоянию. Текущее состояние восстанавливается путём "проигрывания" (replay) всех событий.

```mermaid
graph TD
    subgraph "Традиционный подход (State)"
        DB1["accounts table<br/>| id | balance |<br/>| 1  | 750     |"]
    end

    subgraph "Event Sourcing"
        ES["Event Store (append-only)<br/>1. AccountCreated {balance: 1000}<br/>2. MoneyWithdrawn {amount: 200}<br/>3. MoneyDeposited {amount: 50}<br/>4. MoneyWithdrawn {amount: 100}<br/>→ Текущий баланс: 750"]
    end
```

### Пример реализации

```java
// Событие — неизменяемый факт
public sealed interface AccountEvent {
    record AccountCreated(String accountId, BigDecimal initialBalance,
                          Instant timestamp) implements AccountEvent {}
    record MoneyDeposited(String accountId, BigDecimal amount,
                          String reference, Instant timestamp) implements AccountEvent {}
    record MoneyWithdrawn(String accountId, BigDecimal amount,
                          String reference, Instant timestamp) implements AccountEvent {}
}

// Агрегат восстанавливает состояние из событий
public class Account {
    private String id;
    private BigDecimal balance;
    private List<AccountEvent> uncommittedEvents = new ArrayList<>();

    // Восстановление из событий (replay)
    public static Account fromEvents(List<AccountEvent> events) {
        Account account = new Account();
        events.forEach(account::apply);
        return account;
    }

    // Команда → валидация → генерация события
    public void withdraw(BigDecimal amount, String reference) {
        if (balance.compareTo(amount) < 0) {
            throw new InsufficientFundsException(id, balance, amount);
        }
        apply(new MoneyWithdrawn(id, amount, reference, Instant.now()));
    }

    private void apply(AccountEvent event) {
        switch (event) {
            case AccountCreated e -> {
                this.id = e.accountId();
                this.balance = e.initialBalance();
            }
            case MoneyDeposited e -> this.balance = balance.add(e.amount());
            case MoneyWithdrawn e -> this.balance = balance.subtract(e.amount());
        }
        uncommittedEvents.add(event);
    }
}
```

### Snapshots для производительности

При большом количестве событий replay становится медленным. Решение — периодически сохранять **snapshot** (снимок состояния):

```
Events: [1..1000] → Snapshot@1000 {balance: 5000}
Events: [1001..1050] → Replay только 50 событий!
```

```java
public class EventStore {
    public Account load(String accountId) {
        Snapshot snapshot = snapshotRepo.findLatest(accountId);
        long fromVersion = snapshot != null ? snapshot.getVersion() + 1 : 0;
        List<AccountEvent> events = eventRepo.getEvents(accountId, fromVersion);

        Account account = snapshot != null
            ? Account.fromSnapshot(snapshot)
            : new Account();
        events.forEach(account::apply);
        return account;
    }
}
```

### Преимущества и недостатки Event Sourcing

| Преимущество | Описание |
|-------------|----------|
| **Полный аудит** | Каждое изменение записано навсегда — идеально для финансов, здравоохранения |
| **Temporal queries** | Можно узнать состояние на любой момент в прошлом |
| **Replay и проекции** | Можно создавать новые read-модели из старых событий |
| **Debugging** | Можно воспроизвести баг, проиграв те же события |

| Недостаток | Описание |
|-----------|----------|
| **Сложность** | Кривая обучения, новый подход к моделированию |
| **Eventual consistency** | Read-модели обновляются асинхронно |
| **Schema evolution** | Нужна стратегия для изменения формата событий |
| **Storage** | Больше данных, чем в state-based подходе |

**Пример: EventStoreDB** — специализированная база данных для Event Sourcing. Используется в банковских системах, платёжных платформах, игровой индустрии. Обеспечивает оптимистичную конкурентность через expected version при записи.

---

## 14.3 CQRS (Command Query Responsibility Segregation)

```mermaid
graph TD
    subgraph "Command Side (Write)"
        CMD[Command] --> Handler[Command Handler]
        Handler --> Agg[Aggregate]
        Agg --> ES[(Event Store)]
    end

    ES -->|"publish events"| Bus[Event Bus]

    subgraph "Query Side (Read)"
        Bus --> Proj[Projection / Denormalizer]
        Proj --> ReadDB[(Read Database<br/>Оптимизировано для чтения)]
        Query[Query] --> ReadDB
    end
```

CQRS разделяет модель на **команды** (записи) и **запросы** (чтения). Часто используется вместе с Event Sourcing, но может применяться и без него.

**Зачем нужно:**
- Модель для записи и модель для чтения имеют разные требования
- Write-сторона нормализована (целостность данных)
- Read-сторона денормализована (скорость запросов)
- Масштабирование чтения и записи независимо

```java
// Command Side
@Service
public class OrderCommandHandler {
    public void handle(CreateOrderCommand cmd) {
        Order order = new Order();
        order.create(cmd.getUserId(), cmd.getItems());
        eventStore.save(order.getUncommittedEvents());
    }
}

// Query Side — Projection
@Component
public class OrderProjection {
    @EventHandler
    public void on(OrderCreated event) {
        OrderView view = new OrderView();
        view.setOrderId(event.getOrderId());
        view.setUserId(event.getUserId());
        view.setStatus("CREATED");
        view.setItemCount(event.getItems().size());
        view.setTotalAmount(calculateTotal(event.getItems()));
        readRepository.save(view);  // денормализованная read-модель
    }
}
```

---

## 14.4 Outbox Pattern (Надёжная публикация событий)

### Проблема

```mermaid
graph TD
    Service["Order Service"]
    Service -->|"1. INSERT order"| DB[(Database)]
    Service -->|"2. Publish event"| Kafka[Kafka]

    Problem["Проблема: если шаг 2 упадёт,<br/>заказ сохранён, но событие потеряно!<br/>Dual Write Problem"]
```

При сохранении данных в БД и публикации события в message broker возникает **dual write problem**: невозможно атомарно записать в две разные системы. Если запись в БД прошла, а отправка в Kafka упала — данные рассинхронизированы.

### Решение: Transactional Outbox

```mermaid
graph LR
    Service["Order Service"] -->|"1. BEGIN TX"| DB[(Database)]
    DB -->|"2. INSERT order"| DB
    DB -->|"3. INSERT outbox event"| DB
    DB -->|"4. COMMIT TX"| DB

    Poller["Outbox Poller<br/>(или CDC)"] -->|"5. SELECT * FROM outbox<br/>WHERE published = false"| DB
    Poller -->|"6. Publish to Kafka"| Kafka[Kafka]
    Poller -->|"7. UPDATE outbox<br/>SET published = true"| DB
```

Событие записывается в **таблицу outbox** в той же транзакции, что и бизнес-данные. Отдельный процесс (poller или CDC) читает outbox и публикует события в broker.

```java
@Service
public class OrderService {

    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        // 1. Сохраняем заказ
        Order order = orderRepository.save(new Order(request));

        // 2. Записываем событие в outbox (в той же транзакции!)
        OutboxEvent event = OutboxEvent.builder()
            .aggregateType("Order")
            .aggregateId(order.getId())
            .eventType("OrderCreated")
            .payload(objectMapper.writeValueAsString(
                new OrderCreatedEvent(order.getId(), order.getUserId(), order.getTotal())))
            .build();
        outboxRepository.save(event);

        return order;  // COMMIT: и заказ, и событие сохранены атомарно
    }
}

// Outbox таблица
// CREATE TABLE outbox (
//     id            UUID PRIMARY KEY,
//     aggregate_type VARCHAR(255),
//     aggregate_id   VARCHAR(255),
//     event_type    VARCHAR(255),
//     payload       JSONB,
//     created_at    TIMESTAMP DEFAULT NOW(),
//     published     BOOLEAN DEFAULT FALSE
// );
```

### CDC (Change Data Capture) как альтернатива polling

Вместо polling outbox-таблицы можно использовать **CDC** — Debezium читает WAL/binlog базы данных и автоматически отправляет новые записи из outbox в Kafka.

```mermaid
graph LR
    DB[(Database<br/>outbox table)] -->|"WAL / Binlog"| Debezium["Debezium<br/>CDC Connector"]
    Debezium -->|"events"| Kafka[Kafka]
```

**Преимущества CDC над polling:**
- Нет задержки (near real-time вместо polling interval)
- Не нагружает БД периодическими SELECT-запросами
- Гарантирует порядок событий

**Debezium** используется в production в Airbnb, Shopify, Wepay и многих других компаниях.

---

## 14.5 Консенсус и Leader Election

```mermaid
sequenceDiagram
    participant N1 as Node 1 (Follower)
    participant N2 as Node 2 (Candidate)
    participant N3 as Node 3 (Follower)

    Note over N1,N3: Leader timeout!
    N2->>N2: term++, become Candidate
    N2->>N1: RequestVote(term=2)
    N2->>N3: RequestVote(term=2)
    N1-->>N2: VoteGranted ✅
    N3-->>N2: VoteGranted ✅
    Note over N2: Большинство → Leader!

    loop Heartbeat
        N2->>N1: AppendEntries
        N2->>N3: AppendEntries
    end
```

### Raft: глубокое объяснение

Raft — алгоритм консенсуса, разработанный как более понятная альтернатива Paxos. Используется в etcd (Kubernetes), CockroachDB, TiKV, Consul.

**Три роли:**
- **Leader** — принимает все записи, реплицирует на followers
- **Follower** — пассивно получает данные от leader
- **Candidate** — промежуточное состояние при выборе нового leader

**Ключевые механизмы:**

**1. Leader Election (Выбор лидера)**
- Каждый node имеет **election timeout** (случайный, 150-300ms)
- Если follower не получает heartbeat от leader в течение timeout → становится candidate
- Candidate увеличивает term, голосует за себя, запрашивает голоса у остальных
- Получает большинство голосов → становится leader
- Случайный timeout предотвращает split vote

**2. Log Replication (Репликация лога)**
```
Leader Log:   [1:set x=1] [2:set y=2] [3:set x=3]
                    ↓ AppendEntries
Follower Log: [1:set x=1] [2:set y=2] [3:set x=3]
```
- Leader записывает команду в свой лог
- Отправляет AppendEntries всем followers
- Когда **большинство** подтвердило → запись committed
- Committed записи применяются к state machine

**3. Safety (Безопасность)**
- Leader никогда не перезаписывает свой лог
- Candidate не может стать leader, если его лог отстаёт от большинства
- Это гарантирует, что committed записи никогда не теряются

### Distributed Lock (Redis)

```java
RLock lock = redisson.getLock("processing:" + orderId);
try {
    if (lock.tryLock(5, 30, TimeUnit.SECONDS)) {
        processOrder(orderId);
    }
} finally {
    if (lock.isHeldByCurrentThread()) lock.unlock();
}
```

**Redlock (Martin Kleppmann controversy):** Redis single-node lock подходит для efficiency (предотвращение дублирования работы), но НЕ для correctness (где потеря блокировки = потеря данных). Для correctness используйте ZooKeeper или etcd (Raft-based).

| | Redis Lock | ZooKeeper/etcd Lock |
|-|-----------|-------------------|
| **Скорость** | Очень быстро | Медленнее |
| **Гарантии** | Best-effort | Строгие (linearizable) |
| **Для** | Efficiency (кэш, дедупликация) | Correctness (финансы, координация) |

---

## 14.6 Распределённые транзакции

### SAGA: Хореография vs Оркестрация

```mermaid
graph TD
    subgraph "Хореография (без координатора)"
        H1[Order Created] -->|event| H2[Stock Reserved]
        H2 -->|event| H3[Payment Done]
        H3 -->|event| H4[Order Confirmed ✅]
        H3 -->|failure event| H5[Release Stock 🔄]
        H5 -->|compensation| H6[Cancel Order 🔄]
    end
```

```mermaid
graph TD
    subgraph "Оркестрация (с координатором)"
        Orch[Saga Orchestrator]
        Orch -->|1. Reserve| Inv[Inventory]
        Inv -->|OK| Orch
        Orch -->|2. Charge| Pay[Payment]
        Pay -->|FAIL ❌| Orch
        Orch -->|3. Compensate| Inv
        Orch -->|4. Reject| Ord[Order]
    end
```

```java
// Saga Orchestrator (упрощённый пример)
@Service
public class OrderSagaOrchestrator {

    public OrderResult execute(CreateOrderRequest request) {
        String orderId = orderService.create(request);

        try {
            inventoryService.reserve(orderId, request.getItems());
        } catch (InsufficientStockException e) {
            orderService.reject(orderId, "Out of stock");
            return OrderResult.rejected();
        }

        try {
            paymentService.charge(orderId, request.getAmount());
        } catch (PaymentException e) {
            inventoryService.release(orderId);  // компенсация!
            orderService.reject(orderId, "Payment failed");
            return OrderResult.rejected();
        }

        orderService.confirm(orderId);
        notificationService.sendConfirmation(orderId);
        return OrderResult.confirmed(orderId);
    }
}
```

| | Хореография | Оркестрация |
|-|-------------|-------------|
| **Координатор** | Нет | Есть (orchestrator) |
| **Связность** | Низкая | Средняя |
| **Прозрачность** | Сложно отследить flow | Логика в одном месте |
| **SPOF** | Нет | Orchestrator |
| **Когда** | 3-5 шагов, простые flows | Много шагов, сложная логика |

### Пример: Uber SAGA

Uber использует SAGA-оркестрацию для управления поездками. Процесс включает:

1. **Создание поездки** (Trip Service)
2. **Подбор водителя** (Matching Service)
3. **Авторизация платежа** (Payment Service — hold на карте)
4. **Старт поездки** (Trip Service — статус IN_PROGRESS)
5. **Завершение и списание** (Payment Service — capture)

Если на любом шаге происходит сбой, оркестратор выполняет **компенсирующие транзакции** в обратном порядке:
- Отмена hold на карте
- Освобождение водителя
- Отмена поездки с уведомлением пользователя

Uber реализовал систему **Cadence** (ныне Temporal) — платформу для оркестрации долгоживущих workflow и SAGA. Temporal обеспечивает:
- Durable execution (workflow переживает перезапуск процесса)
- Автоматические retry
- Visibility (мониторинг состояния каждого workflow)

### 2PC (Two-Phase Commit)

```mermaid
sequenceDiagram
    participant Coord as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2

    rect rgb(255, 250, 230)
    Note over Coord,P2: Phase 1: PREPARE
    Coord->>P1: PREPARE
    Coord->>P2: PREPARE
    P1-->>Coord: YES ✅
    P2-->>Coord: YES ✅
    end

    rect rgb(230, 255, 230)
    Note over Coord,P2: Phase 2: COMMIT
    Coord->>P1: COMMIT
    Coord->>P2: COMMIT
    P1-->>Coord: ACK
    P2-->>Coord: ACK
    end
```

- ❌ Coordinator — SPOF
- ❌ Блокировка ресурсов на время протокола
- ❌ Если coordinator упадёт между фазами — участники заблокированы

**В современных системах 2PC почти не используется** из-за проблем с доступностью. SAGA — предпочтительная альтернатива для микросервисов.

### 3PC

Добавляет фазу **Pre-Commit** → снижает время блокировки, но сложнее и всё ещё не идеален при network partition.

---

## 14.7 Idempotent Consumers (Идемпотентные потребители)

### Проблема

В распределённых системах сообщения могут доставляться **более одного раза** (at-least-once delivery). Если consumer не идемпотентен, повторная обработка приведёт к дублированию (двойное списание, двойная отправка email).

```mermaid
graph TD
    Kafka[Kafka] -->|"OrderCreated {id: 123}"| Consumer["Consumer"]
    Consumer -->|"1. Обработал ✅"| DB[(Database)]
    Consumer -->|"2. ACK не дошёл ❌"| Kafka
    Kafka -->|"Повторная доставка!<br/>OrderCreated {id: 123}"| Consumer
    Consumer -->|"Обработал СНОВА?!"| DB
```

### Решение: Idempotency Key

```java
@Service
public class PaymentEventHandler {

    @Transactional
    public void handle(PaymentEvent event) {
        // Проверяем, обработано ли событие
        if (processedEventRepository.existsById(event.getEventId())) {
            log.info("Event {} already processed, skipping", event.getEventId());
            return;  // Идемпотентный пропуск
        }

        // Бизнес-логика
        paymentService.processPayment(event.getOrderId(), event.getAmount());

        // Сохраняем факт обработки (в той же транзакции!)
        processedEventRepository.save(new ProcessedEvent(
            event.getEventId(), Instant.now()));
    }
}

// CREATE TABLE processed_events (
//     event_id   VARCHAR(255) PRIMARY KEY,
//     processed_at TIMESTAMP NOT NULL
// );
```

### Стратегии идемпотентности

| Стратегия | Описание | Пример |
|-----------|----------|--------|
| **Idempotency Key** | Хранение ID обработанных событий | Таблица processed_events |
| **Natural Idempotency** | Операция по природе идемпотентна | `SET balance = 750` (не `+= 50`) |
| **Optimistic Lock** | Version-based проверка | `UPDATE ... WHERE version = N` |
| **Deduplication Window** | Хранение ключей за последние N минут | Redis с TTL |

### Best Practices

1. **Все consumer должны быть идемпотентными** — это не оптимизация, а требование
2. **event_id должен генерироваться producer** (а не consumer)
3. **Проверка и обработка в одной транзакции** — иначе race condition
4. **Периодическая очистка таблицы processed_events** — хранить только за последние 7-30 дней

---

## Сводная таблица паттернов

| Паттерн | Проблема | Решение |
|---------|----------|---------|
| **Event Notification** | Связность между сервисами | Минимальные события + callback |
| **Event-Carried State** | Зависимость от producer | Полные данные в событии |
| **Event Sourcing** | Потеря истории изменений | Хранение событий как source of truth |
| **CQRS** | Конфликт read/write моделей | Разделение на команды и запросы |
| **Outbox Pattern** | Dual write problem | Запись события в БД + async publish |
| **SAGA** | Распределённые транзакции | Компенсирующие транзакции |
| **Idempotent Consumer** | Дублирование обработки | Deduplication по event_id |

---

[⬅ Деплой](13-deployment-patterns.md) | [Далее: Асинхронные паттерны ➡](15-async-patterns.md)

# Глава 14. Событийно-ориентированная архитектура и консенсус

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

### Event Collaboration (Хореография)

```mermaid
graph LR
    OS[Order Service<br/>OrderCreated] -->|event| IS[Inventory<br/>InventoryReserved]
    IS -->|event| PS[Payment<br/>PaymentProcessed]
    PS -->|event| NS[Notification<br/>UserNotified]
    PS -->|failure| IS
    IS -->|compensation| OS
```

---

## 14.2 Консенсус и Leader Election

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

---

## 14.3 Распределённые транзакции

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

### 3PC

Добавляет фазу **Pre-Commit** → снижает время блокировки, но сложнее и всё ещё не идеален при network partition.

---

[⬅ Деплой](13-deployment-patterns.md) | [Далее: Асинхронные паттерны ➡](15-async-patterns.md)

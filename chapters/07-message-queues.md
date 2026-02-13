# Глава 7. Очереди сообщений

---

## 7.1 Зачем нужны очереди

```mermaid
graph LR
    subgraph "Без очереди"
        A1[Service A] -->|синхронный вызов<br/>⚠️ если B упал — A тоже| B1[Service B]
    end
    
    subgraph "С очередью"
        A2[Service A] -->|publish| Q[(Message Queue)]
        Q -->|consume| B2[Service B]
    end
```

**Сценарии:**
- **Decoupling** — producer не зависит от доступности consumer
- **Peak shaving** — буферизация пиковых нагрузок
- **Ordering** — гарантия порядка обработки
- **Fan-out** — одно событие → множество consumer-ов
- **Delayed processing** — отложенные задачи

---

## 7.2 Гарантии доставки

```mermaid
graph TD
    subgraph "At-most-once"
        P1[Producer] -->|fire & forget| Q1[(Queue)]
        Q1 -->|может потеряться| C1[Consumer]
    end
    
    subgraph "At-least-once"
        P2[Producer] -->|с подтверждением| Q2[(Queue)]
        Q2 -->|ACK после обработки<br/>возможны дубли| C2[Consumer]
    end
    
    subgraph "Exactly-once"
        P3[Producer] -->|transactional| Q3[(Queue)]
        Q3 -->|idempotent consumer<br/>дорого!| C3[Consumer]
    end
```

| Гарантия | Потеря | Дубликаты | Сложность | Когда |
|----------|:------:|:---------:|-----------|-------|
| **At-most-once** | Возможна | Нет | Простая | Метрики, аналитика |
| **At-least-once** | Нет | Возможны | Средняя | Большинство случаев |
| **Exactly-once** | Нет | Нет | Высокая | Финансы, Kafka Transactions |

---

## 7.3 Kafka vs RabbitMQ

```mermaid
graph TD
    subgraph "Apache Kafka"
        KP[Producer] --> KT[Topic]
        KT --> KP0[Partition 0]
        KT --> KP1[Partition 1]
        KT --> KP2[Partition 2]
        KP0 --> KCG1[Consumer Group A]
        KP1 --> KCG1
        KP2 --> KCG1
        KP0 --> KCG2[Consumer Group B]
        KP1 --> KCG2
        KP2 --> KCG2
    end
```

```mermaid
graph TD
    subgraph "RabbitMQ"
        RP[Producer] --> EX[Exchange]
        EX -->|routing key| Q1[Queue 1]
        EX -->|routing key| Q2[Queue 2]
        EX -->|routing key| Q3[Queue 3]
        Q1 --> RC1[Consumer 1]
        Q2 --> RC2[Consumer 2]
        Q3 --> RC3[Consumer 3]
    end
```

| Параметр | Kafka | RabbitMQ |
|----------|-------|----------|
| **Модель** | Distributed log (append-only) | Classic broker (smart routing) |
| **Хранение** | Retention на диске (дни/недели) | Удаление после ACK |
| **Порядок** | Внутри partition | Внутри queue |
| **Throughput** | Миллионы msg/sec | Десятки тысяч msg/sec |
| **Consumer Groups** | Нативная поддержка | Через plugin |
| **Routing** | По partition key | Flexible (direct, topic, fanout, headers) |
| **Replay** | Можно перечитать историю | Нельзя |
| **Когда** | Event streaming, high throughput, replay | Complex routing, priorities, low latency |

### Spring Boot + Kafka

```java
// Producer
@Component
public class OrderEventProducer {
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    public CompletableFuture<SendResult<String, OrderEvent>> send(OrderEvent event) {
        return kafkaTemplate.send("order-events", event.getOrderId(), event);
    }
}

// Consumer
@Component
public class OrderEventConsumer {
    @KafkaListener(topics = "order-events", groupId = "notification-service")
    public void handle(OrderEvent event, Acknowledgment ack) {
        try {
            notificationService.notify(event);
            ack.acknowledge(); // manual commit
        } catch (Exception e) {
            // не делаем ack → retry
            throw e;
        }
    }
}
```

---

## 7.4 Data Retention

```mermaid
graph LR
    subgraph "Kafka Retention"
        W[Write] --> P0[Partition<br/>Segment 1<br/>Segment 2<br/>Segment 3]
        P0 -->|retention.ms=7d<br/>или retention.bytes=1GB| DEL[Удаление<br/>старых сегментов]
    end
```

- **По времени:** `retention.ms` (default: 7 дней)
- **По размеру:** `retention.bytes`
- **Compaction:** хранить только последнее значение для каждого ключа (для changelog topics)

---

[⬅ Индексы и транзакции](06-indexes-transactions.md) | [Далее: Паттерны данных ➡](08-data-patterns.md)

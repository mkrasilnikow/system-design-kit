# Глава 18. Проектирование: мессенджер (WhatsApp)

---

## 18.1 Требования

**Функциональные:** 1-to-1 и групповые чаты, статусы доставки (sent/delivered/read), онлайн-статус, медиа.
**Нефункциональные:** DAU 100M, latency < 100ms, ~46K msg/s.

```
Messages/sec: 100M × 40 / 86400 ≈ 46 000 msg/s
Storage/day: 4B messages × 100B = 400 GB/day
WebSocket connections: до 100M одновременных
```

## 18.2 Архитектура

```mermaid
graph TD
    Alice[Alice<br/>Mobile App] <-->|WebSocket| GW1[WS Gateway 1]
    Bob[Bob<br/>Mobile App] <-->|WebSocket| GW2[WS Gateway 2]
    
    GW1 --> CS[Chat Service]
    GW2 --> CS
    
    CS --> Kafka[Kafka<br/>Message Queue]
    Kafka --> GW1
    Kafka --> GW2
    
    CS --> Cass[(Cassandra<br/>Messages)]
    
    GW1 --> Presence[(Redis<br/>Online Status)]
    GW2 --> Presence
    
    CS --> Push[Push Notification<br/>FCM / APNs]
    CS --> S3[S3 + CDN<br/>Media]
    
    Redis2[(Redis<br/>userId → gatewayId)] --> GW1
    Redis2 --> GW2
```

## 18.3 Доставка сообщений

```mermaid
sequenceDiagram
    participant Alice
    participant GW1 as Gateway 1
    participant Chat as Chat Service
    participant DB as Cassandra
    participant Redis as User-Gateway Map
    participant GW2 as Gateway 2
    participant Bob

    Alice->>GW1: Send "Hello Bob"
    GW1->>Chat: Route message
    Chat->>DB: Persist message
    Chat->>Redis: Где Bob? → Gateway 2
    Chat->>GW2: Deliver to Bob
    GW2->>Bob: "Hello" via WebSocket
    Bob-->>GW2: Delivered ACK ✅
    GW2-->>Chat: Delivered
    Chat-->>GW1: Delivered status
    GW1-->>Alice: ✅✅ Delivered
```

### Если Bob offline:
```mermaid
sequenceDiagram
    participant Chat as Chat Service
    participant Kafka
    participant Push as Push Notification

    Chat->>Kafka: Store in Bob's partition
    Chat->>Push: Send push notification
    Note over Kafka: Когда Bob подключится
    Kafka->>Chat: Deliver pending messages
```

## 18.4 Групповой чат

```mermaid
graph TD
    Sender[Alice] -->|"msg to group"| CS[Chat Service]
    CS -->|"fan-out"| M1[Member 1 Gateway]
    CS -->|"fan-out"| M2[Member 2 Gateway]
    CS -->|"fan-out"| M3[Member N Gateway]
```

## 18.5 Статусы доставки

| Статус | Момент | Инициатор |
|--------|--------|-----------|
| ✓ Sent | Сервер получил | Server → Sender |
| ✓✓ Delivered | Gateway получателя подтвердил | Receiver Gateway → Sender |
| ✓✓ Read (синий) | Клиент получателя подтвердил | Receiver App → Sender |

---

[⬅ Лента друзей](17-design-newsfeed.md) | [Далее: Booking ➡](19-design-booking.md)

# Глава 18. Проектирование: мессенджер (WhatsApp)

---

## 18.1 Уточнение требований

### Функциональные требования

- **1-to-1 чат**: обмен текстовыми сообщениями между двумя пользователями
- **Групповые чаты**: до 500 участников в группе
- **Статусы доставки**: sent (отправлено), delivered (доставлено), read (прочитано)
- **Presence (онлайн-статус)**: отображение online/offline/last seen
- **Медиа-сообщения**: фото, видео, аудио, документы (до 100MB)
- **История сообщений**: синхронизация между устройствами, поиск по истории
- **Typing indicator**: индикатор "печатает..."
- **Push-уведомления**: для offline-пользователей

### Нефункциональные требования

- **DAU**: 100 миллионов активных пользователей
- **Latency**: < 100ms для доставки сообщения (online-to-online)
- **Availability**: 99.99% (не более 52 минут простоя в год)
- **Durability**: ни одно сообщение не должно быть потеряно
- **Ordering**: сообщения в чате должны отображаться в правильном порядке
- **Consistency**: сообщение должно быть доставлено ровно один раз (exactly-once semantics на уровне приложения)

### Расчёты нагрузки

```
DAU = 100M пользователей

--- Сообщения ---
Среднее количество сообщений на пользователя: 40/день
Всего сообщений в день: 100M × 40 = 4B messages/day
Messages/sec = 4B / 86400 ≈ 46 000 msg/s
Пиковая нагрузка (×3): ~140 000 msg/s

--- WebSocket соединения ---
Одновременно онлайн: ~30% DAU = 30M concurrent connections
Каждое соединение: ~10KB RAM на gateway
RAM для соединений: 30M × 10KB = 300 GB

--- Хранилище ---
Средний размер сообщения: ~100 байт (текст)
Текстовые данные в день: 4B × 100B = 400 GB/day
За год: 400 GB × 365 = 146 TB
Медиа (10% сообщений, средний размер 500KB):
Медиа в день: 400M × 500KB = 200 TB/day

--- Bandwidth ---
Входящий: ~5 Gbps (сообщения + медиа-upload)
Исходящий: ~5 Gbps (доставка + медиа-download)
```

Ключевое наблюдение: мессенджер -- write-heavy система (в отличие от news feed). Каждое сообщение записывается один раз и читается 1-2 раза (получателем и, возможно, отправителем при синхронизации). Это определяет выбор Cassandra в качестве основной БД для сообщений.

---

## 18.2 API Design

### WebSocket Protocol

Мессенджер использует WebSocket для real-time двусторонней связи. HTTP не подходит, так как сервер не может инициировать отправку -- клиент должен постоянно опрашивать (polling). WebSocket устанавливает persistent connection, через которую и клиент, и сервер могут отправлять данные в любой момент.

```
# Установка соединения
WS CONNECT wss://chat.example.com/ws
Headers: Authorization: Bearer <token>
Response: 101 Switching Protocols

# Отправка сообщения
CLIENT -> SERVER:
{
    "type": "send",
    "message_id": "uuid-client-generated",
    "conversation_id": "conv-123",
    "recipient_id": "user-456",
    "content": "Привет!",
    "content_type": "text",
    "timestamp": 1705312000000
}

# ACK от сервера (sent)
SERVER -> CLIENT:
{
    "type": "ack",
    "message_id": "uuid-client-generated",
    "status": "sent",
    "server_timestamp": 1705312000050
}

# Доставка сообщения получателю
SERVER -> RECIPIENT:
{
    "type": "message",
    "message_id": "uuid-client-generated",
    "conversation_id": "conv-123",
    "sender_id": "user-789",
    "content": "Привет!",
    "content_type": "text",
    "timestamp": 1705312000050
}

# ACK доставки (delivered)
RECIPIENT -> SERVER:
{
    "type": "ack",
    "message_id": "uuid-client-generated",
    "status": "delivered"
}

# Прочтение (read receipt)
RECIPIENT -> SERVER:
{
    "type": "read",
    "conversation_id": "conv-123",
    "last_read_message_id": "uuid-client-generated"
}

# Typing indicator
CLIENT -> SERVER:
{
    "type": "typing",
    "conversation_id": "conv-123",
    "is_typing": true
}

# Presence update
SERVER -> CLIENT:
{
    "type": "presence",
    "user_id": "user-456",
    "status": "online",
    "last_seen": null
}
```

Клиент генерирует `message_id` (UUID v4) на своей стороне. Это обеспечивает идемпотентность: если сообщение отправлено повторно (из-за потери ACK), сервер дедуплицирует по `message_id`.

### REST API (для операций, не требующих real-time)

```
# Получение истории сообщений
GET /api/v1/conversations/{conv_id}/messages?cursor=<cursor>&limit=50
Response: {
    "messages": [...],
    "next_cursor": "eyJ0cyI6MTcwNTMxMjAwMH0="
}

# Список контактов
GET /api/v1/contacts

# Создание группового чата
POST /api/v1/groups
Body: {
    "name": "Команда разработки",
    "member_ids": ["user-1", "user-2", "user-3"]
}

# Управление группой
POST /api/v1/groups/{group_id}/members
Body: { "user_id": "user-4", "role": "member" }
DELETE /api/v1/groups/{group_id}/members/{user_id}
PUT /api/v1/groups/{group_id}
Body: { "name": "Новое название", "avatar_url": "..." }

# Загрузка медиа
POST /api/v1/media/upload
Response: {
    "media_id": "media-uuid",
    "upload_url": "https://s3.example.com/upload?...",
    "expires_in": 300
}

# Поиск по сообщениям
GET /api/v1/conversations/{conv_id}/search?q=встреча&limit=20

# Синхронизация (для нового устройства или восстановления)
GET /api/v1/sync?since=1705312000000
Response: {
    "conversations": [...],
    "messages": [...],
    "contacts": [...]
}
```

---

## 18.3 Детальная архитектура

```mermaid
graph TD
    Alice[Alice<br/>Mobile App] <-->|WebSocket| GW1[WS Gateway 1]
    Bob[Bob<br/>Mobile App] <-->|WebSocket| GW2[WS Gateway 2]
    Carol[Carol<br/>Web App] <-->|WebSocket| GW3[WS Gateway 3]

    GW1 & GW2 & GW3 --> CS[Chat Service<br/>Message Routing]

    CS --> Cass[(Cassandra Cluster<br/>Messages)]
    CS --> Kafka[Kafka<br/>Message Queue]

    Kafka --> GW1 & GW2 & GW3

    CS --> GroupSvc[Group Service<br/>Membership, Fan-out]
    GroupSvc --> GroupDB[(PostgreSQL<br/>Groups)]

    GW1 & GW2 & GW3 --> PresenceSvc[Presence Service]
    PresenceSvc --> PresenceRedis[(Redis<br/>Online Status)]

    CS --> PushSvc[Push Service<br/>FCM / APNs]

    CS --> MediaSvc[Media Service]
    MediaSvc --> S3[S3 + CDN<br/>Media Storage]

    RoutingRedis[(Redis<br/>userId → gatewayId)] --> CS

    CS --> UserSvc[User Service]
    UserSvc --> UserDB[(PostgreSQL<br/>Users, Contacts)]
```

### WebSocket Gateway Layer

WebSocket Gateway -- это точка входа для всех клиентских соединений. Каждый gateway-сервер поддерживает до 100K-500K одновременных WebSocket-соединений (зависит от RAM: ~10KB на соединение).

**Connection Management:**

1. Клиент устанавливает WebSocket-соединение с одним из gateway-серверов (выбор через DNS round-robin или load balancer)
2. Gateway аутентифицирует клиента (JWT token)
3. Gateway регистрирует маппинг `userId -> gatewayId` в Redis
4. При отключении (disconnect или heartbeat timeout) -- маппинг удаляется из Redis

**Horizontal Scaling:**

С 30M одновременных соединений и 500K соединений на gateway нужно 60+ gateway-серверов. Каждый gateway -- stateful (хранит WebSocket-соединения в памяти), но routing state (userId -> gatewayId) вынесен в Redis, что позволяет любому сервису найти правильный gateway для доставки.

```
# Redis: маппинг пользователь -> gateway
SET user:route:12345 "gateway-7" EX 300  # TTL обновляется heartbeat-ом
SET user:route:67890 "gateway-3" EX 300
```

**Heartbeat:**

Клиент отправляет ping каждые 30 секунд. Если gateway не получает ping в течение 90 секунд -- соединение считается потерянным, маппинг удаляется из Redis, Presence Service обновляет статус на offline.

### Chat Service

Chat Service -- центральный компонент, отвечающий за:

- Маршрутизацию сообщений между пользователями
- Персистентное хранение в Cassandra
- Определение gateway получателя через Redis lookup
- Триггер push-уведомлений для offline-пользователей
- Обработку ACK и обновление статусов доставки

### Presence Service

Выделенный сервис для отслеживания online/offline статуса (описан подробно в разделе 18.5).

### Group Service

Управление групповыми чатами: создание, добавление/удаление участников, роли (admin, member). При отправке сообщения в группу -- fan-out по участникам (подробнее в разделе 18.4).

### Media Service

Обработка медиа-файлов: загрузка через pre-signed URL в S3, генерация thumbnail, транскодирование видео. В сообщении хранится только media_id, фактические файлы -- в S3/CDN.

### Push Service

Отправка push-уведомлений через Firebase Cloud Messaging (Android) и Apple Push Notification Service (iOS) для offline-пользователей. Включает batching (объединение нескольких сообщений от одного собеседника) и throttling.

---

## 18.4 Message Flow

### 1-to-1: Alice отправляет сообщение Bob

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

Детальный порядок обработки:

1. Alice отправляет сообщение через WebSocket на Gateway 1
2. Gateway 1 пересылает сообщение в Chat Service
3. Chat Service немедленно отправляет ACK "sent" обратно Alice (через Gateway 1)
4. Chat Service параллельно: (a) записывает сообщение в Cassandra, (b) ищет gateway Bob в Redis
5. Если Bob online: Chat Service отправляет сообщение на Gateway 2, который доставляет его Bob через WebSocket
6. Bob's клиент отправляет ACK "delivered" через свой gateway
7. Chat Service обновляет статус сообщения и пересылает "delivered" Alice

### Если Bob offline

```mermaid
sequenceDiagram
    participant Chat as Chat Service
    participant DB as Cassandra
    participant Kafka
    participant Push as Push Notification

    Chat->>DB: Persist message (status: sent)
    Chat->>Kafka: Store in Bob's partition
    Chat->>Push: Send push notification
    Note over Kafka: Когда Bob подключится...

    Note over Chat: Bob comes online
    Kafka->>Chat: Deliver pending messages
    Chat->>DB: Update status: delivered
```

Когда Bob не найден в Redis routing table (offline):

1. Сообщение уже сохранено в Cassandra (шаг 3 выше)
2. Chat Service публикует событие в Kafka в партицию Bob
3. Push Service отправляет push-уведомление через FCM/APNs
4. Когда Bob подключается, его gateway регистрируется в Redis
5. Chat Service (или отдельный Sync Service) считывает pending-сообщения из Kafka и доставляет их Bob
6. Bob's клиент отправляет batch ACK для всех полученных сообщений

### Групповой чат

```mermaid
graph TD
    Sender[Alice] -->|"msg to group"| CS[Chat Service]
    CS --> GroupSvc[Group Service<br/>Get members]
    CS -->|"fan-out"| M1[Member 1 Gateway]
    CS -->|"fan-out"| M2[Member 2 Gateway]
    CS -->|"fan-out"| M3[Member N Gateway]
    CS -->|"offline members"| Push[Push Service]
```

Для групповых чатов fan-out выполняется на стороне сервера:

1. Alice отправляет сообщение в группу
2. Chat Service запрашивает список участников у Group Service
3. Для каждого online-участника: Chat Service находит его gateway в Redis и отправляет сообщение
4. Для offline-участников: сообщения буферизуются в Kafka и отправляется push

**Малые группы (до 500 участников)**: fan-out выполняется синхронно в Chat Service. При 500 участниках это ~500 Redis lookups + ~500 доставок, что занимает 10-50ms.

**Большие каналы (1000+ подписчиков)**: если система поддерживает каналы (как Telegram), fan-out становится дорогим. Альтернативный подход -- pull-модель: подписчики сами запрашивают новые сообщения канала. Или используется pub/sub на уровне gateway (gateway подписывается на топик канала).

---

## 18.5 Presence Service

### Heartbeat-based Detection

Presence Service отслеживает онлайн-статус пользователей. Наивный подход -- обновлять статус при каждом connect/disconnect WebSocket. Но это ненадёжно: при сбое gateway пользователь останется "онлайн" навсегда.

Вместо этого используется heartbeat-механизм:

1. Клиент отправляет heartbeat (ping) каждые 30 секунд
2. Presence Service записывает в Redis: `SET presence:{userId} "online" EX 90`
3. TTL 90 секунд (3 × heartbeat interval). Если 3 heartbeat подряд пропущены -- ключ автоматически удаляется, и пользователь считается offline
4. При переходе online -> offline: Presence Service уведомляет друзей пользователя

### Масштабирование Presence

Проблема: если у пользователя 500 друзей, каждое изменение статуса требует уведомления 500 человек. При 100M DAU это огромная нагрузка.

Оптимизации:

- **Lazy update**: не уведомлять всех друзей немедленно. Вместо этого, когда пользователь открывает чат, клиент запрашивает статус собеседника (pull, а не push).
- **Subscribe model**: клиент подписывается на presence только тех пользователей, которые видны на экране (список чатов). Подписка снимается при скролле.
- **Batching**: обновления статуса батчируются и отправляются раз в 5-10 секунд, а не мгновенно.
- **Redis Pub/Sub**: для рассылки обновлений используется Redis Pub/Sub. Gateway подписывается на каналы `presence:{userId}` для пользователей, которых отслеживают его клиенты.

```
# Redis: presence state
SET presence:12345 "online" EX 90        # TTL обновляется heartbeat-ом
SET last_seen:12345 "1705312000000"       # last seen timestamp

# Redis Pub/Sub: уведомление об изменении
PUBLISH presence:12345 '{"status":"offline","last_seen":1705312000}'
```

---

## 18.6 Data Model

### Cassandra: Messages

Cassandra выбрана для хранения сообщений по нескольким причинам:

- **Write-optimized**: LSM-tree обеспечивает быстрые записи (основной pattern мессенджера)
- **Linear scalability**: добавление узлов увеличивает пропускную способность линейно
- **Tunable consistency**: можно выбрать `QUORUM` для writes и `ONE` для reads
- **Time-series friendly**: данные сообщений по своей природе -- time series

```sql
-- Cassandra: сообщения
-- Partition key: conversation_id
-- Clustering key: message_id (TimeUUID для сортировки по времени)
CREATE TABLE messages (
    conversation_id UUID,
    message_id      TIMEUUID,
    sender_id       BIGINT,
    content         TEXT,
    content_type    TEXT,        -- 'text', 'image', 'video', 'audio', 'file'
    media_url       TEXT,
    status          TEXT,        -- 'sent', 'delivered', 'read'
    created_at      TIMESTAMP,
    PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC)
  AND default_time_to_live = 31536000;  -- опционально: TTL 1 год

-- Запрос: последние 50 сообщений в чате
-- SELECT * FROM messages WHERE conversation_id = ? LIMIT 50;
-- (сортировка по message_id DESC -- последние сообщения первыми)

-- Запрос: сообщения до определённого cursor (пагинация)
-- SELECT * FROM messages
-- WHERE conversation_id = ? AND message_id < ?
-- LIMIT 50;

-- Cassandra: conversations (список чатов пользователя)
CREATE TABLE user_conversations (
    user_id             BIGINT,
    last_message_at     TIMESTAMP,
    conversation_id     UUID,
    conversation_name   TEXT,        -- null для 1-to-1
    conversation_type   TEXT,        -- 'direct', 'group'
    last_message_preview TEXT,
    unread_count        INT,
    PRIMARY KEY (user_id, last_message_at, conversation_id)
) WITH CLUSTERING ORDER BY (last_message_at DESC, conversation_id ASC);

-- Запрос: список чатов пользователя (сортированный по последнему сообщению)
-- SELECT * FROM user_conversations WHERE user_id = ? LIMIT 20;
```

**Почему conversation_id как partition key?** Все сообщения одного чата хранятся на одной партиции. Это обеспечивает O(1) доступ для основного запроса "последние N сообщений в чате". Размер партиции ограничен (рекомендуется < 100MB, ~500K-1M сообщений на чат).

**TimeUUID**: message_id использует TimeUUID (UUID v1), который содержит встроенный timestamp. Это гарантирует глобально уникальные ID с хронологической сортировкой.

### PostgreSQL: Users, Contacts, Groups

```sql
-- PostgreSQL: пользователи
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    phone           VARCHAR(20) UNIQUE NOT NULL,
    username        VARCHAR(50) UNIQUE,
    display_name    VARCHAR(100),
    avatar_url      VARCHAR(500),
    status_text     VARCHAR(200),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- PostgreSQL: контакты (список контактов пользователя)
CREATE TABLE contacts (
    owner_id        BIGINT NOT NULL REFERENCES users(id),
    contact_id      BIGINT NOT NULL REFERENCES users(id),
    display_name    VARCHAR(100),  -- кастомное имя контакта
    is_blocked      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (owner_id, contact_id)
);

-- PostgreSQL: группы
CREATE TABLE groups (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    avatar_url      VARCHAR(500),
    created_by      BIGINT NOT NULL REFERENCES users(id),
    max_members     INT DEFAULT 500,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- PostgreSQL: участники группы
CREATE TABLE group_members (
    group_id        BIGINT NOT NULL REFERENCES groups(id),
    user_id         BIGINT NOT NULL REFERENCES users(id),
    role            VARCHAR(20) DEFAULT 'member',  -- admin | member
    joined_at       TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (group_id, user_id)
);
CREATE INDEX idx_group_members_user ON group_members (user_id);
```

### Redis: Presence, Routing, Unread Counts

```
# ============================================
# Routing: userId -> gatewayId
# ============================================
SET user:route:12345 "gateway-7" EX 300
# Обновляется каждым heartbeat-ом

# ============================================
# Presence: онлайн-статус
# ============================================
SET presence:12345 "online" EX 90
SET last_seen:12345 "1705312000000"

# ============================================
# Unread Counts: непрочитанные сообщения
# ============================================
# Hash: user_id -> { conversation_id: count }
HINCRBY unread:12345 "conv-abc" 1
HSET unread:12345 "conv-abc" 0    # сброс при прочтении
HGETALL unread:12345              # все непрочитанные

# ============================================
# Typing Indicator (очень короткий TTL)
# ============================================
SET typing:conv-abc:12345 "1" EX 5
# Проверка: EXISTS typing:conv-abc:12345

# ============================================
# Message Deduplication
# ============================================
SET dedup:msg:{client_message_id} "1" EX 300
# Если ключ уже существует -> сообщение-дубликат, игнорировать
```

---

## 18.7 End-to-End Encryption

### Зачем нужно E2E шифрование

В базовой архитектуре Chat Service видит содержимое всех сообщений (plaintext). Это означает, что:

- Компания-оператор может читать сообщения
- При взломе серверов атакующий получает все сообщения
- Правительственные запросы могут получить содержимое переписки

End-to-End Encryption (E2E) решает эту проблему: сообщение шифруется на устройстве отправителя и расшифровывается только на устройстве получателя. Сервер видит только зашифрованный blob.

### Signal Protocol (обзор)

WhatsApp использует Signal Protocol, разработанный Open Whisper Systems. Ключевые компоненты:

**1. Key Generation (при регистрации):**

Каждое устройство генерирует:
- Identity Key Pair (долгосрочная пара ключей, идентифицирует устройство)
- Signed Pre-Key (среднесрочная, подписана Identity Key)
- One-Time Pre-Keys (набор одноразовых ключей, ~100 штук)

Public-части всех ключей загружаются на сервер.

**2. Key Exchange (X3DH -- Extended Triple Diffie-Hellman):**

Когда Alice хочет начать чат с Bob:
1. Alice запрашивает у сервера public-ключи Bob (Identity Key + Signed Pre-Key + One-Time Pre-Key)
2. Alice выполняет X3DH: три DH-обмена генерируют shared secret
3. Из shared secret получается Session Key для шифрования

**3. Double Ratchet (шифрование сообщений):**

Каждое сообщение шифруется уникальным ключом. Double Ratchet обеспечивает:
- **Forward secrecy**: компрометация текущего ключа не раскрывает прошлые сообщения
- **Break-in recovery**: даже если ключ скомпрометирован, будущие сообщения снова защищены (после следующего DH ratchet step)

### Влияние на архитектуру

E2E шифрование меняет некоторые аспекты системы:

- **Поиск по сообщениям**: сервер не может индексировать зашифрованный контент. Поиск выполняется только на клиенте (локально).
- **Push-уведомления**: сервер не знает текст сообщения. Push содержит только "Новое сообщение от Alice", без preview.
- **Групповые чаты**: используется Sender Keys -- отправитель шифрует одним ключом, который распределён между участниками. Это эффективнее, чем шифровать N копий для N участников.
- **Multi-device**: каждое устройство имеет свою пару ключей. Сообщение шифруется отдельно для каждого устройства получателя.

---

## 18.8 Масштабирование и отказоустойчивость

### Масштабирование WebSocket Gateway

WebSocket Gateway -- stateful-компонент (хранит соединения в памяти). Масштабирование:

- **Horizontal scaling**: добавление gateway-серверов. Routing через Redis (userId -> gatewayId) позволяет любому Chat Service найти нужный gateway.
- **Connection draining**: при выводе gateway из эксплуатации -- graceful shutdown: перестать принимать новые соединения, дождаться переподключения существующих клиентов (клиент reconnect через 5-30 секунд).
- **Auto-scaling**: на основе количества соединений. Если загрузка превышает 80% -- scale out.

### Масштабирование Cassandra

- **Replication Factor 3**: каждое сообщение хранится на 3 узлах. Потеря одного узла не влияет на доступность.
- **Consistency Level**: QUORUM для writes (запись подтверждена 2 из 3 реплик), ONE для reads (быстрое чтение с одной реплики).
- **Linear Scaling**: добавление узлов автоматически перераспределяет данные (virtual nodes).
- **Compaction Strategy**: TimeWindowCompactionStrategy (TWCS) -- оптимизирован для time-series данных, эффективно удаляет устаревшие данные.

### Отказоустойчивость

| Компонент | Сценарий сбоя | Обработка |
|-----------|---------------|-----------|
| WebSocket Gateway | Crash | Клиент автоматически reconnect к другому gateway (exponential backoff). Routing в Redis обновляется. Pending-сообщения доставляются из Kafka. |
| Chat Service | Crash | Stateless-сервис, load balancer перенаправляет на здоровые инстансы. Kafka обеспечивает at-least-once delivery. |
| Cassandra node | Down | RF=3, QUORUM consistency. Данные доступны на 2 оставшихся репликах. Hinted handoff для восстановления. |
| Redis (routing) | Down | Sentinel/Cluster failover за 5-10 секунд. Во время failover -- клиенты reconnect, gateway re-register. |
| Kafka | Broker down | RF=3, ISR. Leader election за секунды. Сообщения не теряются. |
| Push Service | Down | Не критично для core функционала. Сообщения всё равно будут доставлены при следующем connect пользователя. |

### Ordering и Exactly-Once Delivery

**Message Ordering**: в пределах одного чата (conversation) порядок гарантируется через:
- TimeUUID как clustering key в Cassandra (хронологическая сортировка)
- Sequence number на уровне клиента (client-side monotonic counter per conversation)

**Exactly-Once**: на уровне приложения (не транспорта):
- Client генерирует уникальный `message_id` (UUID)
- Server дедуплицирует по `message_id` через Redis SET NX с TTL
- At-least-once delivery из Kafka + deduplication = exactly-once semantics

---

## 18.9 Статусы доставки

| Статус | Момент | Инициатор |
|--------|--------|-----------|
| ✓ Sent | Сервер получил и сохранил сообщение | Server → Sender |
| ✓✓ Delivered | Gateway получателя доставил сообщение в WebSocket | Receiver Gateway → Sender |
| ✓✓ Read (синий) | Клиент получателя открыл чат и отобразил сообщение | Receiver App → Sender |

Для групповых чатов: сообщение считается "delivered" когда все online-участники получили его. "Read" отслеживается per-member (в UI отображается "прочитано 5 из 8").

---

## 18.10 Примеры из реальных компаний

### WhatsApp

**Erlang/BEAM**: WhatsApp использует Erlang -- язык, созданный для телекоммуникаций. BEAM VM обеспечивает:
- Миллионы lightweight-процессов на одном сервере (каждый WebSocket-соединение = один Erlang-процесс)
- Hot code reloading (обновление кода без разрыва соединений)
- Fault tolerance через supervision trees

**Масштаб**: в 2014 году (на момент покупки Facebook) WhatsApp обслуживал 600M пользователей с командой из ~50 инженеров. Один сервер поддерживал до 2M одновременных соединений (Erlang).

**Mnesia**: WhatsApp использовал Mnesia (distributed Erlang database) для routing и presence. Позже частично мигрировали на CETS (Clustered Erlang Term Storage).

### Telegram

**MTProto Protocol**: Telegram использует собственный криптографический протокол MTProto вместо Signal Protocol. Ключевая особенность -- "Secret Chats" (E2E) являются opt-in, обычные чаты шифруются только client-server.

**Распределённая архитектура**: серверы Telegram распределены по 5 дата-центрам. Каждый пользователь привязан к ближайшему DC. Сообщения между пользователями из разных DC маршрутизируются через backbone.

**Каналы**: Telegram поддерживает каналы с миллионами подписчиков. Используется pub/sub модель (не fan-out): подписчики pull-ят контент при открытии канала.

### Discord

**Elixir (BEAM)**: Discord использует Elixir -- современный язык поверх BEAM VM (как Erlang, но с лучшим developer experience). Каждый сервер (guild) -- отдельный Elixir-процесс.

**ScyllaDB**: Discord мигрировал с Cassandra на ScyllaDB (C++ reimplementation Cassandra) для хранения сообщений. Причины: предсказуемая latency (нет JVM GC pauses), более эффективное использование ресурсов. Результат: p99 latency снизилась с 40-125ms до 5-15ms.

**Lazy Guilds**: большие серверы (миллионы участников) не держат все соединения в памяти. Используется lazy loading: при открытии канала клиент подписывается на него, при переключении -- отписывается.

### Slack

**Architecture**: Slack использует PHP (Hack) + MySQL + Redis + Kafka. Каждый workspace -- отдельная шардированная база данных.

**Searchable Messages**: в отличие от WhatsApp (E2E encryption), Slack хранит сообщения в plaintext, что позволяет серверный поиск (Elasticsearch). Это компромисс: меньше приватности, но полнотекстовый поиск -- ключевая функция для рабочего мессенджера.

**Shared Channels**: Slack поддерживает каналы между разными организациями (workspaces). Это технически сложно: сообщение должно быть записано в базы данных обоих workspaces с синхронизацией.

---

[⬅ Лента друзей](17-design-newsfeed.md) | [Далее: Booking ➡](19-design-booking.md)

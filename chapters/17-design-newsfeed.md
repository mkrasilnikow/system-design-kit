# Глава 17. Проектирование: лента друзей (VK / Facebook)

---

## 17.1 Уточнение требований

### Функциональные требования

- **Публикация постов**: текст, изображения, видео, ссылки
- **Лента новостей**: персонализированная лента из постов друзей и подписок
- **Лайки и реакции**: возможность ставить лайки и эмоции к постам
- **Комментарии**: древовидные комментарии к постам
- **Репосты (shares)**: возможность поделиться чужим постом
- **Подписки и дружба**: follow (односторонняя) и friend (двусторонняя) модели
- **Уведомления**: push-уведомления о лайках, комментариях, упоминаниях

### Нефункциональные требования

- **DAU**: 50 миллионов активных пользователей в день
- **Latency**: p99 < 500ms для загрузки ленты
- **Availability**: 99.99% (не более 52 минут простоя в год)
- **Consistency**: eventual consistency для ленты допустима (задержка до 5 секунд)
- **Durability**: ни один опубликованный пост не должен быть потерян

### Расчёты нагрузки

```
DAU = 50M пользователей

--- Чтение ленты ---
Среднее количество просмотров ленты на пользователя: 10 раз/день
Read RPS = 50M × 10 / 86400 ≈ 5 800 RPS
Пиковая нагрузка (×3): ~17 400 RPS

--- Публикация ---
Доля пользователей, публикующих посты: ~10% (5M)
Среднее количество постов на активного автора: 0.5/день
Write RPS = 50M × 0.5 / 86400 ≈ 290 RPS

--- Хранилище (в день) ---
Текстовые посты: 25M posts/day × 1KB ≈ 25 GB/day
Медиа (фото/видео): ~10% постов с медиа, средний размер 1MB
Медиа в день: 2.5M × 1MB ≈ 2.5 TB/day
За год: 25 GB × 365 ≈ 9 TB текст + 2.5 TB × 365 ≈ 900 TB медиа

--- Bandwidth ---
Входящий: ~3 Gbps (посты + медиа)
Исходящий: ~30 Gbps (чтение ленты с медиа, read:write = 60:1)
```

Ratio read:write составляет примерно 60:1 -- это типичная read-heavy система. Именно поэтому при проектировании основное внимание уделяется оптимизации чтения ленты.

---

## 17.2 API Design

### REST API

```
# Публикация поста
POST /api/v1/posts
Headers: Authorization: Bearer <token>
Body: {
    "content": "Привет, мир!",
    "media_ids": ["uuid-1", "uuid-2"],
    "visibility": "friends"  // public | friends | private
}
Response: 201 Created
{
    "id": "post-12345",
    "author_id": "user-789",
    "content": "Привет, мир!",
    "media_urls": ["https://cdn.example.com/img1.jpg"],
    "created_at": "2025-01-15T10:30:00Z"
}

# Загрузка медиа (pre-signed URL)
POST /api/v1/media/upload
Body: { "file_name": "photo.jpg", "content_type": "image/jpeg", "size": 2048000 }
Response: {
    "media_id": "uuid-1",
    "upload_url": "https://s3.example.com/upload?X-Amz-Signature=...",
    "expires_in": 300
}

# Получение ленты
GET /api/v1/feed?cursor=<cursor>&limit=20
Response: {
    "posts": [...],
    "next_cursor": "eyJ0cyI6MTcwNTMxMjAwMH0="
}

# Лайк
POST /api/v1/posts/{post_id}/likes
Body: { "type": "like" }  // like | love | haha | sad | angry

# Удаление лайка
DELETE /api/v1/posts/{post_id}/likes

# Комментарий
POST /api/v1/posts/{post_id}/comments
Body: { "text": "Отличный пост!", "reply_to": null }

# Репост
POST /api/v1/posts/{post_id}/shares
Body: { "comment": "Посмотрите на это!" }

# Подписка
POST /api/v1/users/{user_id}/follow
DELETE /api/v1/users/{user_id}/follow

# Дружба
POST /api/v1/friends/request
Body: { "user_id": "user-456" }
POST /api/v1/friends/request/{request_id}/accept
```

Для пагинации ленты используется cursor-based pagination, а не offset-based, поскольку лента постоянно обновляется. Cursor кодирует timestamp последнего загруженного поста, что обеспечивает стабильную навигацию даже при появлении новых постов.

---

## 17.3 Push vs Pull vs Hybrid

```mermaid
graph TD
    subgraph "Pull (Fan-out on Read)"
        U1[User открывает ленту] --> FS1[Feed Service]
        FS1 -->|"GET posts для друга 1"| PS1[Post Service]
        FS1 -->|"GET posts для друга 2"| PS1
        FS1 -->|"GET posts для друга N"| PS1
        FS1 -->|"Merge + Sort"| U1
    end

    subgraph "Push (Fan-out on Write)"
        Author[Автор публикует пост] --> FO[Fan-out Service]
        FO -->|"Записать в ленту подписчика 1"| T1[Timeline Cache]
        FO -->|"Записать в ленту подписчика 2"| T1
        FO -->|"Записать в ленту подписчика N"| T1
    end
```

| | Pull | Push | **Hybrid (рекомендуемый)** |
|-|------|------|--------------------------|
| **Write** | Быстрая | Медленная (fan-out) | Push для обычных, pull для celebrities |
| **Read** | Медленная (N запросов) | Быстрая (O(1)) | Быстрая |
| **Celebrity problem** | Нет | Миллионы записей | Решена |

### Pull (Fan-out on Read)

При подходе Pull лента формируется в момент запроса. Когда пользователь открывает ленту, Feed Service запрашивает список его друзей, затем для каждого друга получает последние посты из Post Service и производит merge-sort по времени. Преимущество подхода -- отсутствие лишней записи при публикации. Недостаток -- высокая latency при чтении: если у пользователя 500 друзей, необходимо выполнить 500 запросов и объединить результаты. Даже с кэшированием это занимает сотни миллисекунд. Кроме того, нагрузка на Post Service растёт пропорционально количеству друзей каждого читающего пользователя.

### Push (Fan-out on Write)

При подходе Push каждый новый пост немедленно «раздаётся» (fan-out) во все ленты подписчиков. Когда автор публикует пост, Fan-out Service считывает список его подписчиков и записывает post_id в кэш ленты (Redis Sorted Set) каждого подписчика. При чтении ленты достаточно одного запроса к Redis -- O(1). Запись поста для обычного пользователя (у которого 200-500 друзей) завершается за миллисекунды. Проблема возникает с «знаменитостями» (celebrity problem): если у пользователя 10 миллионов подписчиков, один пост требует 10M записей в Redis. Это создаёт огромную нагрузку и задержку публикации.

### Hybrid (рекомендуемый подход)

Гибридный подход сочетает лучшее из обоих моделей. Пользователи делятся на «обычных» (менее N подписчиков, например 10 000) и «знаменитостей» (более N подписчиков). Для обычных пользователей применяется push-модель: при публикации пост раздаётся во все ленты подписчиков. Для знаменитостей push не выполняется -- их посты «подтягиваются» (pull) в момент чтения ленты. При открытии ленты Feed Service берёт pre-computed timeline из Redis (посты обычных друзей) и дополнительно запрашивает последние посты знаменитостей, на которых подписан пользователь. Результаты объединяются и ранжируются. Поскольку знаменитостей обычно немного (у среднего пользователя 5-20 подписок на celebrities), pull-часть выполняется быстро.

---

## 17.4 Детальная архитектура

```mermaid
graph TD
    Client[Mobile / Web Client] --> CDN[CDN<br/>Cloudflare / CloudFront]
    Client --> LB[Load Balancer]
    CDN -->|статика, медиа| Client

    LB --> GW[API Gateway<br/>Rate Limit, Auth]

    GW --> PS[Post Service<br/>CRUD постов]
    GW --> FS[Feed Service<br/>Сборка ленты]
    GW --> US[User Service<br/>Профили, друзья]
    GW --> NS[Notification Service]

    PS --> PDB[(PostgreSQL<br/>Posts, Comments, Likes)]
    PS --> MediaPipeline[Media Pipeline]
    PS --> Kafka[Kafka]

    MediaPipeline --> S3[S3<br/>Object Storage]
    MediaPipeline --> Transcoder[Resize / Transcode<br/>Workers]
    Transcoder --> S3
    S3 --> CDN

    Kafka --> FOS[Fan-out Service]
    Kafka --> NS
    Kafka --> Analytics[Analytics Service]

    FOS --> FriendDB[(PostgreSQL<br/>Friendships)]
    FOS --> Redis[(Redis Cluster<br/>Timeline Cache)]

    FS --> Redis
    FS -->|pull celebrities| PostCache[(Redis<br/>Post Cache)]
    PostCache --> PDB

    FS --> Ranker[Ranking Service<br/>ML Model]

    US --> UserDB[(PostgreSQL<br/>Users)]
    US --> UserCache[(Redis<br/>User Cache)]

    NS --> FCM[FCM / APNs<br/>Push]
    NS --> Email[Email Service]
```

### Post Service

Post Service отвечает за полный жизненный цикл постов: создание, чтение, обновление, удаление. При создании поста с медиа-файлами процесс выглядит следующим образом:

1. Клиент запрашивает pre-signed URL для загрузки в S3
2. Клиент загружает файл напрямую в S3 (минуя сервер приложений)
3. Клиент отправляет запрос на создание поста с media_ids
4. Post Service сохраняет метаданные поста в PostgreSQL
5. Событие `PostCreated` отправляется в Kafka
6. Media Pipeline асинхронно обрабатывает загруженные файлы (resize для изображений, transcode для видео)
7. CDN кэширует обработанные медиа-файлы

Post Service хранит посты в PostgreSQL с шардированием по `author_id`. Это обеспечивает co-location всех постов одного автора на одном шарде, что оптимизирует запросы "все посты пользователя X".

### Feed Service

Feed Service собирает персонализированную ленту для пользователя. Алгоритм работы:

1. Читает pre-computed timeline из Redis (post_ids от обычных друзей, уже записанные Fan-out Service)
2. Дополнительно запрашивает последние посты знаменитостей, на которых подписан пользователь
3. Объединяет оба списка
4. Отправляет объединённый список в Ranking Service для ранжирования
5. Обогащает post_ids полными данными постов (из Post Cache / PostgreSQL)
6. Возвращает клиенту готовую ленту

Для горячих данных (посты не старше 7 дней) используется Post Cache в Redis. Для более старых постов -- fallback в PostgreSQL read replicas.

### Fan-out Service

Fan-out Service -- ключевой компонент push-модели. Он потребляет события `PostCreated` из Kafka и выполняет следующее:

1. Определяет, является ли автор «знаменитостью» (более 10K подписчиков). Если да -- пропускает fan-out.
2. Получает список друзей/подписчиков автора из Friend Service
3. Для каждого подписчика добавляет `(timestamp, post_id)` в Redis Sorted Set `timeline:{userId}`
4. Ограничивает размер каждого Sorted Set до 500 записей (ZREMRANGEBYRANK для удаления самых старых)

Fan-out Service горизонтально масштабируется: Kafka partitions разделяются между worker-ами. Каждый worker обрабатывает fan-out для подмножества авторов.

### Media Pipeline

Медиа-файлы обрабатываются асинхронно:

- **Изображения**: создание нескольких размеров (thumbnail 150x150, medium 600x600, original), конвертация в WebP
- **Видео**: транскодирование в несколько качеств (360p, 720p, 1080p), создание HLS-сегментов
- **Статус обработки**: клиент получает placeholder, пока медиа обрабатывается. По завершении -- webhook/push с финальными URL

### Notification Service

Notification Service потребляет события из Kafka (PostCreated, LikeAdded, CommentAdded, FriendRequest) и отправляет push-уведомления через FCM (Android) и APNs (iOS). Для предотвращения notification flood используется batching (объединение "20 человек лайкнули ваш пост" в одно уведомление) и throttling (не более N уведомлений в час для одного пользователя).

---

## 17.5 Data Model

### PostgreSQL Schemas

```sql
-- ============================================
-- Users (PostgreSQL, шардирование по id)
-- ============================================
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    username        VARCHAR(50) UNIQUE NOT NULL,
    display_name    VARCHAR(100),
    avatar_url      VARCHAR(500),
    bio             TEXT,
    is_celebrity    BOOLEAN DEFAULT FALSE,  -- >10K followers
    follower_count  BIGINT DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- Posts (PostgreSQL, шардирование по author_id)
-- ============================================
CREATE TABLE posts (
    id              BIGSERIAL PRIMARY KEY,
    author_id       BIGINT NOT NULL REFERENCES users(id),
    content         TEXT,
    media_urls      TEXT[],                 -- массив URL из CDN
    media_types     VARCHAR(20)[],          -- ['image', 'video']
    visibility      VARCHAR(20) DEFAULT 'public',  -- public | friends | private
    original_post_id BIGINT,                -- если это репост
    like_count      BIGINT DEFAULT 0,
    comment_count   BIGINT DEFAULT 0,
    share_count     BIGINT DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_posts_author ON posts (author_id, created_at DESC);
CREATE INDEX idx_posts_created ON posts (created_at DESC);

-- ============================================
-- Friendships (двусторонняя дружба)
-- ============================================
CREATE TABLE friendships (
    user_id_1       BIGINT NOT NULL,
    user_id_2       BIGINT NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',  -- pending | accepted | blocked
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id_1, user_id_2),
    CHECK (user_id_1 < user_id_2)  -- каноническая форма, избегаем дубликатов
);
CREATE INDEX idx_friendships_user1 ON friendships (user_id_1, status);
CREATE INDEX idx_friendships_user2 ON friendships (user_id_2, status);

-- ============================================
-- Follows (односторонняя подписка)
-- ============================================
CREATE TABLE follows (
    follower_id     BIGINT NOT NULL,
    followee_id     BIGINT NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id)
);
CREATE INDEX idx_follows_followee ON follows (followee_id);

-- ============================================
-- Likes
-- ============================================
CREATE TABLE likes (
    user_id         BIGINT NOT NULL,
    post_id         BIGINT NOT NULL,
    type            VARCHAR(10) DEFAULT 'like',  -- like | love | haha | sad | angry
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id, post_id)
);
CREATE INDEX idx_likes_post ON likes (post_id, created_at DESC);

-- ============================================
-- Comments (поддержка вложенных через parent_id)
-- ============================================
CREATE TABLE comments (
    id              BIGSERIAL PRIMARY KEY,
    post_id         BIGINT NOT NULL REFERENCES posts(id),
    author_id       BIGINT NOT NULL REFERENCES users(id),
    parent_id       BIGINT REFERENCES comments(id),  -- вложенные комментарии
    content         TEXT NOT NULL,
    like_count      BIGINT DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_comments_post ON comments (post_id, created_at);
CREATE INDEX idx_comments_parent ON comments (parent_id);
```

### Redis Data Model

```
# ============================================
# Timeline Cache (Sorted Set)
# ============================================
# Key:   timeline:{userId}
# Score: Unix timestamp (milliseconds)
# Value: postId
# TTL:   7 дней (неактивные пользователи)
# Размер: max 500 записей

ZADD timeline:12345 1705312000000 "post-99887"
ZADD timeline:12345 1705311500000 "post-99800"

# Получить последние 20 постов:
ZREVRANGEBYSCORE timeline:12345 +inf -inf LIMIT 0 20

# Получить посты с cursor (cursor = timestamp последнего загруженного):
ZREVRANGEBYSCORE timeline:12345 1705311500000 -inf LIMIT 0 20

# ============================================
# Post Cache (Hash)
# ============================================
# Key:   post:{postId}
# TTL:   24 часа (hot data)

HSET post:99887 author_id 789 content "Hello!" media_urls "[...]"
    like_count 42 comment_count 5 created_at 1705312000

# ============================================
# User Cache (Hash)
# ============================================
# Key:   user:{userId}
# TTL:   1 час

HSET user:789 username "ivan" display_name "Иван" avatar_url "https://..."

# ============================================
# Counters (для быстрого чтения)
# ============================================
# Key:   post:likes:{postId} -- количество лайков
# Key:   post:comments:{postId} -- количество комментариев
INCR post:likes:99887
```

### Стратегия шардирования

| Таблица | Ключ шардирования | Обоснование |
|---------|-------------------|-------------|
| posts | author_id | Co-location постов одного автора; оптимизация "все посты пользователя" |
| likes | post_id | Co-location всех лайков одного поста |
| comments | post_id | Co-location всех комментариев одного поста |
| friendships | user_id_1 | Быстрый поиск друзей пользователя |
| timeline (Redis) | user_id | Каждый пользователь -- один Sorted Set, равномерное распределение |

---

## 17.6 Feed Ranking

### EdgeRank-подобный алгоритм

Facebook исторически использовал EdgeRank -- формулу, учитывающую три фактора:

```
Score = Affinity × Weight × Time_Decay
```

- **Affinity (близость)**: насколько пользователь взаимодействует с автором. Рассчитывается на основе истории: лайки, комментарии, просмотры профиля, переписка. Если вы часто лайкаете посты друга -- его affinity score для вас высокий.

- **Weight (вес типа взаимодействия)**: разные действия имеют разный вес. Комментарий ценнее лайка, репост ценнее комментария. Видео-посты имеют больший вес, чем текстовые.

- **Time Decay (затухание по времени)**: чем старше пост, тем ниже его score. Используется экспоненциальное затухание: `decay = 1 / (1 + k × hours_since_post)`, где k -- параметр скорости затухания.

### ML-based Ranking (современный подход)

Современные системы заменили EdgeRank на ML-модели, которые предсказывают вероятность взаимодействия:

```
Final_Score = w1 × P(like) + w2 × P(comment) + w3 × P(share)
            + w4 × P(click) + w5 × P(long_view) - w6 × P(hide)
```

**Feature Engineering:**

- **User features**: возраст, локация, время активности, history of interactions
- **Post features**: тип контента, длина текста, количество медиа, автор, возраст поста
- **Cross features**: affinity score user-author, частота взаимодействий, общие друзья
- **Context features**: время суток, день недели, тип устройства, скорость соединения

**Model Serving:**

Ранжирование выполняется в два этапа:

1. **Candidate Generation**: из 500 postов в timeline выбираются ~100 кандидатов (лёгкая модель, bloom filter)
2. **Ranking**: тяжёлая ML-модель (gradient boosted trees или neural network) ранжирует 100 кандидатов, возвращает top-20

Модель обновляется ежедневно на основе логов взаимодействий. Для A/B тестирования используется feature flagging: 5% пользователей получают новую модель, остальные -- текущую.

### Diversity и Anti-patterns

Ранжирование корректируется правилами:

- Не показывать 3+ поста от одного автора подряд
- Чередовать типы контента (текст, фото, видео)
- Понижать clickbait (заголовки-приманки)
- Повышать оригинальный контент, понижать репосты

---

## 17.7 Масштабирование

### Многоуровневое кэширование

```mermaid
graph LR
    Client[Client] --> L1[L1: Local Cache<br/>In-process<br/>Caffeine, 10s TTL]
    L1 -->|miss| L2[L2: Redis Cluster<br/>Timeline + Post Cache<br/>TTL 24h]
    L2 -->|miss| L3[L3: PostgreSQL<br/>Read Replicas]
    L3 -->|miss| Primary[Primary DB]
```

- **L1 -- Local Cache (in-process)**: библиотека Caffeine (Java) или аналог. TTL 10 секунд. Защищает от thundering herd -- когда множество запросов одновременно обращаются к Redis за одним и тем же ключом. Размер ограничен 100MB на инстанс.

- **L2 -- Redis Cluster**: основной кэш. Timeline Sorted Sets (500 постов на пользователя) и Post Cache (hash с данными поста). TTL 24 часа для постов, 7 дней для timeline неактивных пользователей. Redis Cluster из 20+ узлов, 500GB+ RAM суммарно.

- **L3 -- PostgreSQL Read Replicas**: 5-10 read replicas для SELECT-запросов. Replication lag допустим до 1 секунды. Используется для cold data (посты старше 7 дней) и как fallback при промахе в Redis.

### CDN для медиа

Все изображения и видео раздаются через CDN (CloudFront, Akamai). Стратегия:

- Медиа загружается напрямую в S3 (клиент -> pre-signed URL -> S3)
- CDN кэширует файлы на edge-серверах (PoP ближайший к пользователю)
- Cache-Control: max-age=31536000 (1 год) -- медиа неизменяемы (versioned URLs)
- Origin shield для защиты S3 от thundering herd

### Масштабирование базы данных

- **Horizontal Sharding**: PostgreSQL шардируется по consistent hashing на `author_id`. 16-64 шарда. При росте -- reshard с помощью Vitess или Citus.
- **Read Replicas**: 5-10 реплик на каждый шард для read-heavy нагрузки.
- **Connection Pooling**: PgBouncer перед каждым шардом (ограничение 100 соединений на шард).

### Масштабирование Fan-out Service

Fan-out Service -- самый ресурсоёмкий компонент. Стратегии масштабирования:

- Kafka partitions: 100+ партиций для параллельной обработки
- Worker pool: 50+ worker-ов, каждый потребляет из своей партиции
- Batch writes: Redis pipeline (отправка 100+ команд за один round-trip)
- Rate limiting: ограничение скорости fan-out для celebrities (если автор превысил порог подписчиков, переключаем на pull)

---

## 17.8 Отказоустойчивость

### Сценарии сбоев и их обработка

| Компонент | Сценарий сбоя | Обработка |
|-----------|---------------|-----------|
| Redis Timeline Cache | Недоступен | Fallback на pull-модель: Feed Service запрашивает посты друзей напрямую из PostgreSQL. Latency возрастает, но сервис продолжает работать |
| Fan-out Service | Crash | Kafka сохраняет необработанные сообщения. После перезапуска worker продолжает с последнего offset. Посты появятся в лентах с задержкой, но не будут потеряны |
| PostgreSQL Primary | Недоступен | Automatic failover через Patroni/pg_auto_failover. Реплика промоутится в primary за 10-30 секунд. Writes временно недоступны |
| PostgreSQL Read Replica | Недоступен | Load balancer перенаправляет на другие реплики. При потере всех реплик -- чтение с primary |
| Kafka | Broker down | Replication factor = 3. При потере одного брокера -- automatic leader election. Данные не теряются |
| CDN | Edge server down | CDN провайдер автоматически перенаправляет на другой PoP. Клиент не замечает сбоя |
| Post Service | Crash | Horizontal scaling: load balancer перенаправляет на здоровые инстансы. Kubernetes restart policy обеспечивает автоматический перезапуск |

### Graceful Degradation (деградация сервиса)

При массовых сбоях система должна деградировать постепенно, а не падать целиком:

1. **Показ stale feed**: если Redis недоступен, показать последнюю кэшированную ленту из local cache (даже если она устарела на 5-10 минут). Пользователь получит контент, пусть и не самый свежий.

2. **Отключение ranking**: если Ranking Service недоступен, показать ленту в хронологическом порядке (по timestamp). Качество ленты снизится, но она будет работать.

3. **Отключение fan-out**: если Fan-out Service перегружен, временно переключить всех пользователей на pull-модель. Latency увеличится, но посты будут доступны.

4. **Circuit breaker**: если downstream-сервис возвращает ошибки, circuit breaker разрывает цепь и возвращает fallback-ответ (пустой или кэшированный).

### Идемпотентность

Fan-out Service может обработать одно сообщение дважды (at-least-once delivery в Kafka). Это безопасно: повторный ZADD в Redis с тем же score и value -- идемпотентная операция (перезаписывает существующую запись).

Для лайков используется составной первичный ключ `(user_id, post_id)`, что предотвращает дубликаты на уровне БД.

---

## 17.9 Примеры из реальных компаний

### Facebook

**TAO (The Associations and Objects)**: Facebook разработал TAO -- распределённый граф-кэш, оптимизированный для social graph. TAO хранит объекты (пользователи, посты, комментарии) и ассоциации (дружба, лайки) в шардированном кэше поверх MySQL. Архитектура: leader-follower с eventual consistency. TAO обрабатывает миллиарды запросов в секунду.

**Memcache at Scale**: Facebook использует Memcached как look-aside cache перед MySQL. Ключевые инженерные решения:

- Lease-based invalidation: при промахе клиент получает lease (токен). Только держатель lease может заполнить кэш, предотвращая thundering herd.
- McRouter: прокси перед Memcached, обеспечивающий routing, replication, failover.
- Regional pools: кэш в каждом дата-центре, MySQL master в одном DC.
- Invalidation через McSqueal: MySQL change events распространяются в Memcached всех регионов.

### Twitter

**Fan-out и Celebrity Problem**: Twitter исторически использовал push-модель (fan-out on write). Когда пользователь с 30M фолловерами публиковал твит, fan-out занимал минуты. Twitter перешёл на гибридную модель: для пользователей с менее 10K фолловерами используется push, для остальных -- pull at read time. Это описано в докладе Raffi Krikorian (VP Engineering Twitter, 2012).

**Timeline Service**: Twitter хранит timeline каждого пользователя в Redis (Sorted Set). Каждый инстанс Redis хранит ~300K timeline. Общий кластер -- тысячи Redis-инстансов. Timeline ограничен 800 твитами.

### Instagram

**Feed Ranking**: Instagram в 2016 году перешёл от хронологической ленты к ранжированной. Модель учитывает:

- Interest: предсказание вероятности взаимодействия (ML-модель)
- Recency: свежесть поста
- Relationship: близость к автору (взаимные лайки, DM, тег в stories)

Переход увеличил engagement на 5-8% (пользователи видели больше релевантного контента), но вызвал негативную реакцию у авторов (снижение organic reach).

---

[⬅ Отказоустойчивость](16-fault-tolerance.md) | [Далее: Мессенджер ➡](18-design-messenger.md)

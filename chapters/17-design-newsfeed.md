# Глава 17. Проектирование: лента друзей (VK / Facebook)

---

## 17.1 Уточнение требований

**Функциональные:** публикация постов, лента друзей, лайки, комментарии.
**Нефункциональные:** DAU 50M, p99 < 500ms, 99.99% availability.

```
Read RPS: 50M × 10 / 86400 ≈ 5 800 → пиковый: ~17 400 RPS
Write RPS: 50M × 0.5 / 86400 ≈ 290 RPS
Storage: 25M posts/day × 1KB ≈ 25 GB/day text, 2.5 TB/day media
```

## 17.2 Push vs Pull vs Hybrid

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

## 17.3 Высокоуровневая архитектура

```mermaid
graph TD
    Client[Mobile / Web] --> GW[API Gateway]
    GW --> PS[Post Service<br/>CRUD постов]
    GW --> FS[Feed Service<br/>Сборка ленты]
    
    PS --> PDB[(PostgreSQL<br/>Posts)]
    PS --> Kafka[Kafka]
    
    Kafka --> FOS[Fan-out Service]
    FOS --> Redis[(Redis<br/>Timeline Cache<br/>Sorted Set)]
    
    FS --> Redis
    FS -->|pull celebrities| PS
    
    PS --> S3[S3 + CDN<br/>Медиа]
    
    Kafka --> NS[Notification Service]
```

### Модель данных

```sql
-- Posts (PostgreSQL, шардирование по author_id)
CREATE TABLE posts (
    id          BIGSERIAL PRIMARY KEY,
    author_id   BIGINT NOT NULL,
    content     TEXT,
    media_urls  TEXT[],
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_posts_author ON posts (author_id, created_at DESC);

-- Timeline Cache (Redis Sorted Set)
-- Key: timeline:{userId}
-- Score: timestamp
-- Value: postId
-- Хранить последние 500 постов
```

---

[⬅ Отказоустойчивость](16-fault-tolerance.md) | [Далее: Мессенджер ➡](18-design-messenger.md)

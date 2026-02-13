# Глава 8. Паттерны хранения и поставки данных

---

## 8.1 Сжатие данных

```mermaid
graph LR
    Raw[Исходные данные<br/>100 MB] --> Compress{Алгоритм сжатия}
    Compress -->|Snappy| S[75 MB<br/>⚡ Очень быстро]
    Compress -->|LZ4| L[65 MB<br/>⚡ Быстро]
    Compress -->|Gzip| G[30 MB<br/>🐢 Медленно]
    Compress -->|Zstd| Z[25 MB<br/>⚡ Быстро + хорошее сжатие]
```

| Алгоритм | Степень сжатия | Скорость | Когда использовать |
|----------|---------------|----------|-------------------|
| **Snappy** | Средняя | Очень высокая | Kafka messages, real-time |
| **LZ4** | Средняя | Очень высокая | Hot data, low latency |
| **Gzip** | Высокая | Низкая | HTTP responses, cold storage |
| **Zstd** | Очень высокая | Высокая | Kafka (лучшая замена Gzip), архивы |

```java
// Kafka producer с Zstd сжатием
props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");
// PostgreSQL TOAST — автоматическое сжатие значений > 2KB
```

---

## 8.2 Охлаждение данных (Data Tiering)

```mermaid
graph TD
    subgraph "Hot Tier (0-30 дней)"
        H[SSD / RAM<br/>Быстрый доступ<br/>$$$/GB]
    end
    subgraph "Warm Tier (30-180 дней)"
        W[HDD<br/>Средний доступ<br/>$$/GB]
    end
    subgraph "Cold Tier (180+ дней)"
        C[Object Storage S3<br/>Редкий доступ<br/>$/GB]
    end
    subgraph "Archive (годы)"
        A[Glacier / Tape<br/>Очень редко<br/>¢/GB]
    end
    H -->|автоматический перенос| W
    W -->|автоматический перенос| C
    C -->|автоматический перенос| A
```

**Реализация через партиционирование PostgreSQL:**

```sql
-- Партиционирование по дате
CREATE TABLE events (
    id BIGSERIAL,
    created_at TIMESTAMPTZ NOT NULL,
    data JSONB
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2025_01 PARTITION OF events
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01')
    TABLESPACE fast_ssd;  -- hot

CREATE TABLE events_2024_07 PARTITION OF events
    FOR VALUES FROM ('2024-07-01') TO ('2024-08-01')
    TABLESPACE slow_hdd;  -- warm
    
-- Старые партиции можно detach и перенести в S3
```

---

## 8.3 Batch Writes (Запись батчами)

```mermaid
sequenceDiagram
    participant App
    participant DB
    
    rect rgb(255, 230, 230)
    Note over App,DB: ❌ По одной записи
    loop 10 000 раз
        App->>DB: INSERT INTO events VALUES (...)
        DB-->>App: OK
    end
    Note over App,DB: 10 000 round-trips = ~10 секунд
    end
    
    rect rgb(230, 255, 230)
    Note over App,DB: ✅ Батчами
    App->>DB: INSERT INTO events VALUES (...), (...), ... (1000 строк)
    DB-->>App: OK
    Note over App,DB: 10 round-trips = ~0.1 секунды
    end
```

```java
// Spring JDBC Batch Insert
@Repository
public class EventRepository {
    public void batchInsert(List<Event> events) {
        jdbcTemplate.batchUpdate(
            "INSERT INTO events (id, type, payload, created_at) VALUES (?, ?, ?::jsonb, ?)",
            events,
            1000, // batch size
            (ps, event) -> {
                ps.setObject(1, event.getId());
                ps.setString(2, event.getType());
                ps.setString(3, event.getPayload());
                ps.setTimestamp(4, Timestamp.from(event.getCreatedAt()));
            }
        );
    }
}
```

---

## 8.4 Materialized View

```mermaid
graph LR
    Q[Тяжёлый запрос<br/>JOIN + GROUP BY<br/>~5 сек] -->|CREATE MATERIALIZED VIEW| MV[(Materialized View<br/>Предвычисленный результат<br/>~5 мс чтение)]
    MV -->|REFRESH MATERIALIZED VIEW<br/>CONCURRENTLY| MV
```

```sql
CREATE MATERIALIZED VIEW daily_stats AS
SELECT 
    date_trunc('day', created_at) AS day,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_revenue,
    AVG(amount) AS avg_order
FROM orders
GROUP BY 1;

-- Обновление без блокировки чтения (нужен UNIQUE INDEX)
CREATE UNIQUE INDEX ON daily_stats (day);
REFRESH MATERIALIZED VIEW CONCURRENTLY daily_stats;
```

---

## 8.5 Расчёт железа

```
Формула для серверов:
  Серверы = Пиковый RPS / RPS-на-сервер × (1 + запас)
  Пример: 20000 / 5000 × 1.3 = 5.2 → 6 серверов

Формула для хранилища:
  Storage = Объекты/день × Размер × Дни_хранения × Replication_Factor / Коэффициент_сжатия
  Пример: 1M × 1KB × 365 × 3 / 2 = 547 GB

Формула для RAM (кэш):
  RAM = Рабочий набор × Размер_объекта
  Пример: 1M hot users × 1KB = 1 GB Redis
```

---

[⬅ Очереди сообщений](07-message-queues.md) | [Далее: Репликация ➡](09-replication.md)

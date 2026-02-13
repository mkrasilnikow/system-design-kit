# Глава 5. Виды баз данных

> Выбор базы данных — одно из ключевых архитектурных решений.  
> Разные типы БД оптимизированы для разных паттернов доступа к данным.

---

## Обзор типов БД

```mermaid
graph TD
    DB[Какие данные?]
    DB -->|Структурированные<br/>ACID нужен| RDBMS[Реляционные<br/>PostgreSQL, MySQL]
    DB -->|Вложенные документы<br/>Гибкая схема| Doc[Документоориентированные<br/>MongoDB, CouchDB]
    DB -->|Простые пары<br/>ключ-значение| KV[Key-Value<br/>Redis, Memcached]
    DB -->|Временные ряды<br/>IoT, метрики| TS[Time Series<br/>InfluxDB, VictoriaMetrics]
    DB -->|Аналитика<br/>агрегации по колонкам| Col[Колоночные<br/>ClickHouse, Vertica]
    DB -->|Огромные таблицы<br/>распределённая запись| WC[Wide-Column<br/>Cassandra, HBase]
    DB -->|Файлы, медиа<br/>бинарные данные| Obj[Object Storage<br/>S3, MinIO]
```

## 5.1 Реляционные (RDBMS)

**PostgreSQL, MySQL, Oracle, SQL Server**

```mermaid
erDiagram
    USERS ||--o{ POSTS : creates
    USERS {
        bigint id PK
        varchar name
        varchar email UK
        timestamp created_at
    }
    POSTS {
        bigint id PK
        bigint author_id FK
        text content
        timestamp created_at
    }
    POSTS ||--o{ COMMENTS : has
    COMMENTS {
        bigint id PK
        bigint post_id FK
        bigint user_id FK
        text body
    }
```

- ✅ ACID-транзакции, SQL, JOIN-ы, строгая схема
- ✅ Зрелая экосистема, отличная документация
- ❌ Горизонтальное масштабирование сложнее (шардирование)
- **Когда:** важна консистентность, сложные запросы, реляционная структура

## 5.2 Документоориентированные

**MongoDB, CouchDB, Amazon DocumentDB**

```json
{
  "_id": "user_42",
  "name": "Alice",
  "profile": {
    "avatar": "https://...",
    "bio": "Software Engineer"
  },
  "addresses": [
    {"city": "Moscow", "primary": true},
    {"city": "London", "primary": false}
  ]
}
```

- ✅ Гибкая схема, быстрое прототипирование
- ✅ Хорошая горизонтальная масштабируемость
- ❌ Нет JOIN-ов (денормализация → дублирование)
- **Когда:** вложенные данные, каталоги, профили, CMS

## 5.3 Key-Value

**Redis, Memcached, DynamoDB, etcd**

- ✅ O(1) чтение/запись, субмиллисекундная latency
- ✅ Простейшая модель
- **Когда:** кэш, сессии, rate limiting, очереди задач, counters

## 5.4 Time Series

**InfluxDB, TimescaleDB, VictoriaMetrics, Prometheus**

- ✅ Оптимизированы для append-only временных рядов
- ✅ Встроенные агрегации по времени, downsampling
- **Когда:** метрики мониторинга, IoT, финансовые данные

## 5.5 Колоночные

**ClickHouse, Apache Druid, Vertica, Redshift**

- ✅ Молниеносные агрегации по миллиардам строк
- ✅ Высокое сжатие (данные в колонке однотипные)
- ❌ Медленные точечные запросы и обновления
- **Когда:** OLAP, Data Warehouse, аналитика, BI-отчёты

## 5.6 Wide-Column

**Cassandra, HBase, ScyllaDB**

- ✅ Линейное масштабирование записи
- ✅ Нет single point of failure (leaderless)
- ❌ Ограниченные запросы (только по partition key)
- **Когда:** логи, рекомендации, время-серии с огромным write throughput

## 5.7 Object Storage

**Amazon S3, MinIO, Google Cloud Storage**

- ✅ Бесконечная масштабируемость, дёшево
- ❌ Только CRUD для файлов, нет запросов внутри
- **Когда:** изображения, видео, бэкапы, статика

---

## Характеристики баз данных

| Свойство | Описание |
|----------|----------|
| **ACID** | Atomicity, Consistency, Isolation, Durability — гарантии RDBMS |
| **BASE** | Basically Available, Soft state, Eventually consistent — NoSQL |
| **OLTP** | Online Transaction Processing — много коротких транзакций |
| **OLAP** | Online Analytical Processing — тяжёлые аналитические запросы |
| **HTAP** | Hybrid — OLTP + OLAP в одной системе (TiDB, SingleStore) |
| **In-Memory** | Все данные в RAM (Redis, VoltDB) — максимальная скорость |
| **Embedded** | Встроена в приложение (SQLite, H2, RocksDB) |

---

[⬅ Observability](04-observability.md) | [Далее: Индексы и транзакции ➡](06-indexes-transactions.md)

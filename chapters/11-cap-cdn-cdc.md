# Глава 11. CAP, PACELC, CDN, CDC, Бэкапы

---

## 11.1 CAP теорема

```mermaid
graph TD
    CAP[CAP Theorem]
    CAP --> C[Consistency<br/>Все узлы видят<br/>одни данные]
    CAP --> A[Availability<br/>Каждый запрос<br/>получает ответ]
    CAP --> P[Partition Tolerance<br/>Система работает<br/>при сетевых разделениях]
    
    C --- CP[CP Systems<br/>ZooKeeper, HBase<br/>etcd, MongoDB]
    A --- AP[AP Systems<br/>Cassandra, DynamoDB<br/>CouchDB]
    
    Note[При Network Partition<br/>выбор: CP или AP<br/>В нормальном режиме — и C и A]
```

> **Важно:** P (Partition Tolerance) — не выбор, а неизбежность в распределённых системах. Выбор только между C и A.

## 11.2 PACELC теорема

```mermaid
graph TD
    Q{Network Partition?}
    Q -->|Yes| PA{Выбор}
    PA --> PAa[Availability<br/>Cassandra, DynamoDB]
    PA --> PAc[Consistency<br/>HBase, BigTable]
    
    Q -->|No — Else| EL{Выбор}
    EL --> ELl[Latency<br/>Cassandra, DynamoDB]
    EL --> ELc[Consistency<br/>HBase, BigTable]
```

| Система | Partition → | Else → | Классификация |
|---------|------------|--------|---------------|
| Cassandra | A | L | PA/EL |
| DynamoDB | A | L | PA/EL |
| BigTable | C | C | PC/EC |
| PostgreSQL (single) | C | C | PC/EC |
| MongoDB | A (по умолчанию) | C | PA/EC |

## 11.3 CDN (Content Delivery Network)

```mermaid
graph TD
    subgraph "Без CDN"
        U1[User Moscow] -->|500ms| Origin1[Origin Server<br/>US West]
        U2[User Tokyo] -->|300ms| Origin1
    end
    
    subgraph "С CDN"
        U3[User Moscow] -->|20ms| Edge1[CDN Edge<br/>Moscow]
        U4[User Tokyo] -->|15ms| Edge2[CDN Edge<br/>Tokyo]
        Edge1 -.->|miss| Origin2[Origin Server]
        Edge2 -.->|miss| Origin2
    end
```

| Тип | Описание | Когда |
|-----|----------|-------|
| **Pull CDN** | Контент загружается при первом запросе | Большие сайты, непредсказуемый контент |
| **Push CDN** | Контент загружается заранее | Статика, известный набор файлов |

## 11.4 CDC (Change Data Capture)

```mermaid
graph LR
    DB[(PostgreSQL<br/>WAL)] -->|Debezium| Kafka[Kafka]
    Kafka --> ES[Elasticsearch<br/>Поисковый индекс]
    Kafka --> Cache[Redis<br/>Инвалидация кэша]
    Kafka --> DW[ClickHouse<br/>Аналитика]
    Kafka --> Other[Другой сервис]
```

```yaml
# Debezium connector config
connector.class: io.debezium.connector.postgresql.PostgresConnector
database.hostname: postgres
database.port: 5432
database.dbname: orders_db
table.include.list: public.orders,public.payments
topic.prefix: cdc
plugin.name: pgoutput
slot.name: debezium_slot
```

## 11.5 Бэкапы

```mermaid
graph LR
    subgraph "Стратегия бэкапов"
        Full[Full Backup<br/>Воскресенье] --> Inc1[Incremental<br/>Понедельник]
        Inc1 --> Inc2[Incremental<br/>Вторник]
        Inc2 --> Inc3[Incremental<br/>...]
        Inc3 --> Full2[Full Backup<br/>Воскресенье]
    end
    
    subgraph "PITR"
        Base[Base Backup] --> WAL1[WAL Segment 1]
        WAL1 --> WAL2[WAL Segment 2]
        WAL2 --> Target[Восстановление<br/>на любой момент времени]
    end
```

---

[⬅ Шардирование](10-partitioning-sharding.md) | [Далее: Архитектура ➡](12-architecture.md)

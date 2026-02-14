# Глава 11. CAP, PACELC, CDN, CDC, Бэкапы

> Эта глава объединяет несколько важнейших концепций распределённых систем: теоремы о фундаментальных ограничениях (CAP, PACELC), инфраструктуру доставки контента (CDN), механизмы отслеживания изменений (CDC) и стратегии резервного копирования.

Понимание этих концепций необходимо для проектирования надёжных и производительных систем. CAP теорема объясняет, почему невозможно одновременно обеспечить консистентность и доступность при сетевых разделениях. CDN позволяет обслуживать миллиарды запросов с минимальной задержкой. CDC обеспечивает синхронизацию данных между системами в реальном времени. А правильная стратегия бэкапов может спасти компанию от катастрофы.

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

CAP теорема, доказанная Сетом Гилбертом и Нэнси Линч в 2002 году (на основе гипотезы Эрика Брюера 2000 года), утверждает: распределённая система при сетевом разделении (partition) может обеспечить либо консистентность (C), либо доступность (A), но не оба свойства одновременно. Это не просто теоретическое ограничение — оно определяет архитектурные решения в каждой распределённой системе.

### Практические импликации CAP

На практике CAP теорема часто понимается неправильно. Система не "выбирает" CP или AP навсегда — это решение принимается для каждого запроса в момент partition. Более того, многие системы позволяют настраивать этот выбор:

**CP система (выбираем Consistency):**

```
Сценарий: Network partition между Node A и Node B

Client → Node A: WRITE x = 42
Node A: Не могу связаться с Node B для подтверждения
Node A → Client: ERROR 503 (Unavailable)

Результат: Данные консистентны (x не записан нигде),
           но система недоступна для записи.

Пример: ZooKeeper при потере кворума отклоняет все запросы.
        etcd при потере лидера — read-only до нового выбора.
        MongoDB с writeConcern: "majority" при partition вернёт ошибку.
```

**AP система (выбираем Availability):**

```
Сценарий: Network partition между DC-1 и DC-2

Client → DC-1: WRITE x = 42  → OK ✅
Client → DC-2: WRITE x = 99  → OK ✅ (конфликт!)

Результат: Оба DC отвечают (Available),
           но x имеет разные значения (Not Consistent).
           После восстановления сети — conflict resolution.

Пример: Cassandra с CL=ONE — всегда доступна, eventual consistency.
        DynamoDB — по умолчанию eventually consistent reads.
        CouchDB — multi-master с conflict detection.
```

### Уровни консистентности — спектр, а не бинарный выбор

| Уровень | Гарантия | Пример |
|---------|----------|--------|
| **Strong (Linearizability)** | Чтение всегда возвращает последнюю запись | Spanner, CockroachDB |
| **Sequential** | Все видят одинаковый порядок операций | ZooKeeper |
| **Causal** | Причинно-связанные операции упорядочены | MongoDB causal sessions |
| **Eventual** | Все реплики когда-нибудь сойдутся | Cassandra, DynamoDB default |
| **Read-your-writes** | Вы видите свои записи | Session consistency |

На практике большинство систем работают с eventual consistency и дополнительными гарантиями (read-your-writes, monotonic reads) на уровне приложения. Strong consistency требуется только для критических операций: финансовые транзакции, выбор лидера, distributed locks.

### Как выбирать: практическое руководство

- **Баланс счёта, инвентарь товаров:** CP (лучше отказ, чем двойное списание)
- **Лента новостей, рекомендации:** AP (лучше показать чуть устаревшие данные, чем ничего)
- **Корзина покупок:** AP с merge (Amazon Dynamo — объединение конфликтующих корзин)
- **Распределённый lock:** CP (ZooKeeper, etcd — блокировка должна быть строгой)
- **Счётчик просмотров:** AP (потеря нескольких просмотров некритична)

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

PACELC расширяет CAP, добавляя важный вопрос: что происходит, когда partition нет (Else)? Даже в нормальном режиме работы система должна выбирать между latency (L) и consistency (C). Синхронная репликация на 3 узла обеспечивает консистентность, но добавляет latency (ждём ответа от самого медленного узла). Асинхронная — быстрая, но eventual consistent.

Это объясняет, почему Cassandra и DynamoDB предпочитают latency даже без partition: они оптимизированы для скорости, а не для строгой консистентности. Google Spanner — уникальный случай PC/EC системы с низкой latency благодаря TrueTime API и атомным часам в каждом дата-центре, что позволяет определить порядок событий без дополнительных раундов коммуникации.

---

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

CDN — распределённая сеть серверов, кэширующих контент ближе к конечным пользователям. Основная идея проста: вместо того чтобы каждый запрос летел через океан на origin-сервер, контент раздаётся с ближайшего edge-сервера. Для статического контента (изображения, CSS, JS, видео) CDN снижает latency в 10-50 раз и разгружает origin-сервер.

Современные CDN-провайдеры (Cloudflare, AWS CloudFront, Akamai, Fastly) предоставляют не только кэширование, но и DDoS-защиту, WAF (Web Application Firewall), edge computing (выполнение кода на edge-серверах), автоматическую оптимизацию изображений и TLS-терминацию.

### Как работает CDN: жизненный цикл запроса

```mermaid
sequenceDiagram
    participant User
    participant DNS
    participant Edge as CDN Edge (Moscow)
    participant Origin

    User->>DNS: cdn.example.com
    DNS-->>User: IP ближайшего Edge (Anycast)
    User->>Edge: GET /image.jpg

    alt Cache HIT
        Edge-->>User: 200 OK (из кэша, 5ms)
    else Cache MISS
        Edge->>Origin: GET /image.jpg
        Origin-->>Edge: 200 OK + Cache-Control: max-age=86400
        Edge->>Edge: Сохранить в кэш
        Edge-->>User: 200 OK (100ms total)
    end
```

### Netflix Open Connect: собственная CDN

Netflix — крупнейший источник интернет-трафика (15-20% мирового трафика в вечерние часы). Вместо использования коммерческих CDN, Netflix построил собственную CDN — Open Connect. Серверы Open Connect (OCA — Open Connect Appliances) устанавливаются непосредственно в сети интернет-провайдеров (ISP). Каждый OCA — это сервер с десятками терабайт SSD, который хранит наиболее популярный контент для данного региона.

Ночью, когда трафик минимален, Netflix "прогревает" OCA: заполняет их контентом, который, по прогнозам ML-моделей, будет популярен на следующий день. Когда пользователь нажимает Play, контент раздаётся с OCA в сети его провайдера, часто в пределах одного хопа. Это обеспечивает стабильный 4K streaming без буферизации.

### Cloudflare: архитектура anycast CDN

Cloudflare использует anycast — технологию, при которой один IP-адрес анонсируется из множества дата-центров. Маршрутизация BGP автоматически направляет пользователя к ближайшему дата-центру. Cloudflare имеет более 300 дата-центров в 100+ странах. Каждый дата-центр — полнофункциональный edge-node, способный обрабатывать все типы запросов (кэширование, WAF, Workers).

### Cache Invalidation на уровне CDN

Cache invalidation — одна из двух сложнейших проблем в computer science (вместе с naming things). Для CDN это особенно сложно: контент закэширован на сотнях edge-серверов по всему миру.

**Стратегии инвалидации:**

| Стратегия | Описание | Когда использовать |
|-----------|----------|--------------------|
| **TTL (Time-to-Live)** | Контент устаревает через N секунд | Статика, где задержка обновления допустима |
| **Purge** | Явная команда на удаление из кэша | При обновлении контента (deploy, CMS publish) |
| **Stale-While-Revalidate** | Отдать устаревший контент, обновить в фоне | Баланс скорости и свежести |
| **Versioned URLs** | `/style.v2.css` или `/style.css?v=abc123` | Статические ассеты (CSS, JS) |
| **Cache Tags** | Привязка контента к тегам, purge по тегу | Сложные зависимости (CMS страницы) |

```
# Cache-Control примеры

# Статический ассет (immutable, кэшировать навсегда)
Cache-Control: public, max-age=31536000, immutable

# HTML страница (кэшировать, но проверять свежесть)
Cache-Control: public, max-age=0, must-revalidate
ETag: "abc123"

# API ответ (не кэшировать на CDN, только в браузере)
Cache-Control: private, max-age=60

# Stale-While-Revalidate (Cloudflare, Fastly)
Cache-Control: public, max-age=300, stale-while-revalidate=60
```

**Best practices CDN:**

- **Используйте versioned URLs для статики.** `app.3f4a2b.js` вместо `app.js`. Можно ставить `max-age=31536000` (1 год) — при деплое URL изменится.
- **Настройте Stale-While-Revalidate.** Пользователь получает ответ мгновенно из кэша, а edge в фоне обновляет контент с origin.
- **Мониторьте cache hit ratio.** Хороший показатель — 90%+. Если меньше — проверьте Cache-Control заголовки, vary-заголовки и размер кэша на edge.
- **Используйте Origin Shield.** Промежуточный кэширующий слой между edge-серверами и origin. Вместо 100 edge-серверов, обращающихся к origin при cache miss, они обращаются к shield-серверу. Это снижает нагрузку на origin в 10-50 раз.

---

## 11.4 CDC (Change Data Capture)

```mermaid
graph LR
    DB[(PostgreSQL<br/>WAL)] -->|Debezium| Kafka[Kafka]
    Kafka --> ES[Elasticsearch<br/>Поисковый индекс]
    Kafka --> Cache[Redis<br/>Инвалидация кэша]
    Kafka --> DW[ClickHouse<br/>Аналитика]
    Kafka --> Other[Другой сервис]
```

CDC — механизм отслеживания изменений в базе данных и передачи их в другие системы в реальном времени. Вместо периодического polling (который создаёт нагрузку на БД и даёт задержку) CDC подписывается на WAL (Write-Ahead Log) и стримит каждое изменение как событие. Это гарантирует, что ни одно изменение не будет пропущено, и обеспечивает порядок событий (ordering).

CDC решает фундаментальную проблему синхронизации данных между системами. Когда заказ создаётся в PostgreSQL, нужно обновить поисковый индекс в Elasticsearch, инвалидировать кэш в Redis, отправить данные в аналитическую систему. Без CDC приходится либо использовать dual writes (запись в несколько систем из приложения, что ненадёжно), либо polling (что медленно и нагружает БД).

### Debezium: стандарт де-факто для CDC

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

Debezium — open-source CDC платформа, работающая поверх Kafka Connect. Поддерживает PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, Cassandra. Debezium читает WAL/binlog базы данных и публикует каждое изменение (INSERT, UPDATE, DELETE) как событие в Kafka topic.

**Формат события Debezium:**

```json
{
  "before": null,
  "after": {
    "id": 1001,
    "user_id": 42,
    "amount": 99.99,
    "status": "created",
    "created_at": 1700000000000
  },
  "source": {
    "version": "2.4.0",
    "connector": "postgresql",
    "db": "orders_db",
    "schema": "public",
    "table": "orders",
    "lsn": 234567890,
    "txId": 555
  },
  "op": "c",
  "ts_ms": 1700000000123
}
```

**Best practices Debezium:**

- **Мониторьте replication slot.** Если consumer отстаёт, WAL-файлы накапливаются и могут заполнить диск. Настройте алерт на `pg_replication_slots` с `active = false`.
- **Используйте `pgoutput` вместо `decoderbufs`.** `pgoutput` — нативный плагин PostgreSQL (начиная с версии 10), не требует установки расширений.
- **Настройте `heartbeat.interval.ms`.** Debezium периодически пишет heartbeat, чтобы продвигать replication slot даже если нет изменений в отслеживаемых таблицах.
- **Используйте schema registry (Confluent Schema Registry или Apicurio).** Эволюция схемы (добавление/удаление колонок) должна обрабатываться корректно.
- **Идемпотентность consumers.** CDC может доставить одно событие дважды (at-least-once). Consumers должны обрабатывать дублирование.

### Outbox Pattern: надёжная публикация событий

Outbox Pattern решает проблему dual writes: как атомарно записать данные в БД и опубликовать событие? Если записать в БД и потом в Kafka — при сбое между операциями событие будет потеряно. Если сначала в Kafka — может быть опубликовано событие для данных, которые не сохранились.

```mermaid
sequenceDiagram
    participant App
    participant DB as PostgreSQL
    participant Debezium
    participant Kafka

    App->>DB: BEGIN TRANSACTION
    App->>DB: INSERT INTO orders (id, ...) VALUES (1, ...)
    App->>DB: INSERT INTO outbox (id, aggregate_type, payload)<br/>VALUES (uuid, 'Order', '{"id":1, "status":"created"}')
    App->>DB: COMMIT

    Note over DB: Обе записи в одной транзакции — атомарно!

    Debezium->>DB: Читает WAL (outbox table)
    Debezium->>Kafka: Публикует событие
    Debezium->>DB: Опционально: DELETE FROM outbox WHERE id = uuid
```

**Реализация outbox table:**

```sql
CREATE TABLE outbox (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(255) NOT NULL,  -- 'Order', 'Payment'
    aggregate_id VARCHAR(255) NOT NULL,     -- ID сущности
    event_type VARCHAR(255) NOT NULL,       -- 'OrderCreated', 'OrderPaid'
    payload JSONB NOT NULL,                 -- данные события
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Debezium Outbox Event Router автоматически:
-- 1. Читает записи из outbox через CDC
-- 2. Маршрутизирует в Kafka topic по aggregate_type
-- 3. Устанавливает aggregate_id как ключ сообщения (для ordering)
```

**LinkedIn Databus** — одна из первых production CDC систем, предшественница Debezium. LinkedIn разработал Databus для синхронизации данных из Oracle/MySQL в Espresso (их NoSQL хранилище), поисковые индексы и графовые базы. Databus читает binlog MySQL и предоставляет pub-sub интерфейс для consumers. Опыт LinkedIn с Databus повлиял на дизайн Debezium и Kafka Connect.

---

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

Бэкапы — последняя линия обороны. Репликация не является бэкапом: если разработчик выполнит `DROP TABLE users`, эта команда мгновенно реплицируется на все реплики, уничтожая данные повсюду. Бэкап — это снимок данных в определённый момент времени, хранящийся отдельно (желательно в другом регионе или облачном провайдере).

### RPO и RTO: ключевые метрики

```mermaid
graph LR
    subgraph "Временная шкала инцидента"
        LB[Последний бэкап<br/>02:00] --> Failure[Сбой<br/>14:00]
        Failure --> Recovery[Восстановление<br/>16:00]
    end

    LB -.->|RPO = 12 часов<br/>Потерянные данные| Failure
    Failure -.->|RTO = 2 часа<br/>Время простоя| Recovery
```

| Метрика | Описание | Как уменьшить |
|---------|----------|---------------|
| **RPO (Recovery Point Objective)** | Максимально допустимая потеря данных | Частые бэкапы, WAL-archiving, CDC |
| **RTO (Recovery Time Objective)** | Максимально допустимое время восстановления | Hot standby, автоматизация, тестирование |

**Примеры RPO/RTO для разных типов систем:**

| Система | RPO | RTO | Стратегия |
|---------|-----|-----|-----------|
| **Финансовая (банк)** | 0 (zero data loss) | < 1 минута | Synchronous replication + hot standby |
| **E-commerce** | < 1 час | < 15 минут | WAL archiving + warm standby |
| **Аналитика** | < 24 часа | < 4 часа | Daily full backup |
| **Dev/staging** | < 1 неделя | < 1 день | Weekly backup |

### Типы бэкапов

| Тип | Описание | Размер | Время восстановления |
|-----|----------|--------|---------------------|
| **Full** | Полная копия всех данных | 100% | Быстрое (одна операция) |
| **Incremental** | Только изменения с последнего бэкапа | 5-20% | Медленное (нужна цепочка) |
| **Differential** | Изменения с последнего FULL бэкапа | 10-50% | Среднее (full + один diff) |
| **PITR (Point-in-Time)** | Base backup + WAL replay | Base + WAL | Гибкое (до конкретной секунды) |

### PITR (Point-in-Time Recovery) — золотой стандарт

```sql
-- PostgreSQL: настройка WAL archiving
-- postgresql.conf
archive_mode = on
archive_command = 'aws s3 cp %p s3://backups/wal/%f'

-- Восстановление на конкретный момент
-- postgresql.conf (на новом сервере)
restore_command = 'aws s3 cp s3://backups/wal/%f %p'
recovery_target_time = '2025-03-15 14:30:00 UTC'
recovery_target_action = 'promote'
```

PITR позволяет восстановить базу данных на любой момент времени: до секунды, до конкретной транзакции, до конкретного LSN. Это критически важно для recovery после человеческих ошибок: разработчик удалил данные в 14:32, PITR позволяет восстановить состояние на 14:31.

### Disaster Recovery: стратегии

```mermaid
graph TD
    subgraph "Cold Standby"
        CS1[Бэкап в S3<br/>другой регион] -->|Восстановление 4-8 часов| CS2[Новый сервер]
    end

    subgraph "Warm Standby"
        WS1[Async Replica<br/>другой регион] -->|Promote 5-15 мин| WS2[Новый мастер]
    end

    subgraph "Hot Standby (Multi-Region)"
        HS1[Active DC-1<br/>US East] <-->|Sync replication| HS2[Active DC-2<br/>US West]
        HS1 -->|Failover 30 сек| HS2
    end
```

| Стратегия | RTO | Стоимость | Когда |
|-----------|-----|-----------|-------|
| **Backup & Restore** | Часы | Низкая | Dev, некритичные системы |
| **Pilot Light** | Минуты-час | Средняя | Предварительно развёрнутая минимальная инфраструктура |
| **Warm Standby** | Минуты | Высокая | Production с SLA 99.9% |
| **Multi-Region Active-Active** | Секунды | Очень высокая | Mission-critical, SLA 99.99% |

### Best practices бэкапов

- **Правило 3-2-1:** 3 копии данных, на 2 разных типах носителей, 1 копия offsite (в другом регионе/облаке).
- **Тестируйте восстановление регулярно.** Бэкап, из которого невозможно восстановиться — это не бэкап. GitLab в 2017 году потерял 6 часов данных, когда обнаружилось, что 5 из 5 методов бэкапа были сломаны.
- **Автоматизируйте.** `pgBackRest` для PostgreSQL, `Percona XtraBackup` для MySQL — автоматизируйте full + incremental бэкапы, верификацию и retention.
- **Шифруйте бэкапы.** Бэкап содержит все данные, включая персональные данные пользователей и секреты.
- **Мониторьте.** Алерт если бэкап не выполнялся более N часов. Алерт если размер бэкапа подозрительно маленький (может означать пустую базу).
- **Храните бэкапы вне зоны поражения.** Если production в AWS us-east-1, бэкапы должны быть в us-west-2 или в другом облаке. Полный outage региона AWS — реальный сценарий (us-east-1, декабрь 2021).

---

[⬅ Шардирование](10-partitioning-sharding.md) | [Далее: Архитектура ➡](12-architecture.md)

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

### Как выбрать алгоритм сжатия

Выбор алгоритма сжатия — это всегда компромисс между **степенью сжатия** (насколько сильно уменьшается размер) и **скоростью** (сколько CPU тратится на сжатие/распаковку). Для hot path (обработка запросов в реальном времени) критична скорость, поэтому используются LZ4 или Snappy. Для cold storage (бэкапы, архивы) критичен размер, поэтому используются Gzip или Zstd с высоким уровнем компрессии.

**Zstd (Zstandard)** — относительно новый алгоритм, разработанный Facebook, который стал де-факто стандартом для многих случаев. Zstd поддерживает **22 уровня компрессии**: на уровне 1 он быстрее LZ4 с лучшим сжатием, на уровне 19 он сравним с Gzip по степени сжатия, но в 5-10 раз быстрее. Zstd также поддерживает **dictionary compression** — предварительно обученный словарь для сжатия маленьких данных (< 1 KB), что критически важно для Kafka сообщений.

**Snappy** был разработан Google для внутренних систем (Bigtable, MapReduce). Его главное преимущество — стабильно высокая скорость распаковки (~500 MB/s), что важно для read-heavy workloads. Snappy не сжимает так хорошо, как Gzip или Zstd, но его скорость делает его идеальным для real-time систем.

### Бенчмарки (типичные для JSON-данных)

| Алгоритм | Степень сжатия | Скорость сжатия (MB/s) | Скорость распаковки (MB/s) |
|----------|---------------|------------------------|---------------------------|
| **Snappy** | 2.1x | 500 | 1700 |
| **LZ4** | 2.1x | 780 | 4200 |
| **LZ4 HC** | 2.7x | 40 | 4200 |
| **Gzip -6** | 3.3x | 35 | 400 |
| **Zstd -1** | 2.9x | 520 | 1600 |
| **Zstd -3** | 3.1x | 350 | 1500 |
| **Zstd -19** | 3.5x | 8 | 1400 |

Примечание: конкретные цифры зависят от типа данных, CPU и версии библиотеки. JSON/CSV-данные сжимаются лучше, чем уже сжатые бинарные данные (изображения, видео).

### Когда НЕ нужно сжатие

- **Уже сжатые данные**: JPEG, PNG, MP4, ZIP — повторное сжатие не уменьшает размер, но тратит CPU.
- **Очень маленькие сообщения** (< 100 байт): overhead от заголовков сжатия может увеличить размер. Решение — batch compression (сжимать группу сообщений вместе).
- **CPU-bound системы**: если CPU — bottleneck, сжатие усугубит ситуацию. Однако часто сжатие уменьшает I/O настолько, что общая производительность улучшается (I/O обычно bottleneck, а не CPU).

### Сжатие в Kafka

Kafka поддерживает сжатие на уровне batch: producer сжимает весь batch сообщений перед отправкой. Broker хранит данные в сжатом виде. Consumer распаковывает при чтении. Это экономит: сеть (меньше трафика producer→broker), диск (меньше данных на broker), сеть (меньше трафика broker→consumer). Рекомендация: используйте `compression.type=zstd` для наилучшего соотношения сжатие/скорость, или `lz4` если latency критична.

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

Data Tiering — это стратегия хранения данных, при которой данные автоматически перемещаются на более дешёвые (и медленные) носители по мере старения. Принцип прост: 90% запросов обращаются к данным последних 30 дней, поэтому только эти данные нужно хранить на дорогих быстрых SSD. Остальные 70-80% данных по объёму — это "холодные" данные, к которым обращаются редко, и их можно хранить на HDD или в S3 с минимальными затратами.

Экономический эффект Data Tiering значителен: стоимость SSD NVMe (~$0.10/GB/month) в 100 раз выше, чем S3 Glacier (~$0.001/GB/month). Для компании с 100 TB данных переход с "всё на SSD" на tiered storage экономит десятки тысяч долларов в месяц.

### Как Facebook управляет холодным хранилищем

Facebook (Meta) разработал систему **f4** для хранения "тёплых" фотографий (к которым обращаются реже 1 раза в день). Ранее Facebook использовал Haystack — систему, оптимизированную для горячих данных с тройной репликацией. Но 82% фотографий обрабатывали менее 1 запроса в день, и тройная репликация для них была расточительной.

f4 использует **erasure coding** (Reed-Solomon 10-of-14) вместо тройной репликации: данные разбиваются на 10 блоков, из них вычисляются 4 блока чётности. Для восстановления достаточно любых 10 из 14 блоков. Это обеспечивает durability, сравнимую с тройной репликацией, но при **overhead всего 1.4x** вместо 3x. Это сэкономило Facebook 53% дискового пространства для холодных данных.

Для ультра-холодных данных (архивные фотографии удалённых аккаунтов) Meta использует специальные cold storage дата-центры с минимальным охлаждением и высокой плотностью дисков, оптимизированные для стоимости, а не для latency.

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

### Tiered Storage в Kafka

Kafka 3.6+ поддерживает **Tiered Storage** — автоматическое перемещение старых сегментов логов из локальных дисков broker-ов в S3/GCS/HDFS. Это позволяет хранить данные в Kafka неделями или месяцами без увеличения локального дискового пространства broker-ов. При чтении старых данных Kafka автоматически загружает нужные сегменты из S3. Это критически важно для use cases, где нужен длительный replay (audit log, regulatory compliance).

### Реальные примеры Data Tiering

- **Netflix** использует трёхуровневую архитектуру хранения: EVCache (in-memory, hot) для персонализации и рекомендаций, Cassandra (SSD, warm) для viewing history и метаданных, S3 (cold) для мастер-копий контента и бэкапов. Данные автоматически мигрируют между уровнями на основе паттернов доступа.
- **Uber** использует HDFS для тёплого хранения и S3/Google Cloud Storage для холодного архива поездок. Через Apache Hudi Uber управляет инкрементальной загрузкой данных из Kafka в HDFS и S3.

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

### Почему batch writes так эффективны

Ускорение от batch writes обусловлено несколькими факторами. Во-первых, **network round-trips**: каждый отдельный INSERT требует отправки SQL-запроса, ожидания его обработки и получения ответа. При latency 0.5 мс между приложением и базой данных 10 000 отдельных INSERT = 5 секунд только на network. Один batch INSERT = 0.5 мс network.

Во-вторых, **транзакционный overhead**: каждый отдельный INSERT — это отдельная транзакция (BEGIN, WAL write, fsync, COMMIT). fsync — это самая дорогая операция (0.5-5 мс на SSD). 10 000 fsync = 5-50 секунд. При batch INSERT все записи — одна транзакция, один fsync.

В-третьих, **оптимизация на уровне БД**: PostgreSQL оптимизирует multi-row INSERT, записывая все строки в буфер и flush-ая один раз. MySQL с `rewriteBatchedStatements=true` в JDBC переписывает отдельные INSERT в один multi-row INSERT.

### Best Practices для Batch Writes

- **Оптимальный размер batch**: 1000-10000 строк. Слишком маленький batch не даёт выигрыша, слишком большой может вызвать lock contention и long-running transaction.
- **Используйте COPY** в PostgreSQL вместо INSERT для массовой загрузки (в 5-10 раз быстрее batch INSERT).
- **Отключите индексы** при массовой загрузке и пересоздайте после — это быстрее, чем обновлять индексы на каждый INSERT.
- **Для Kafka** используйте `batch.size` (по умолчанию 16KB) и `linger.ms` (по умолчанию 0) для группировки сообщений. `linger.ms=5` добавит 5 мс задержки, но значительно увеличит throughput.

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

### Когда использовать Materialized Views

Materialized Views (MV) идеальны для **тяжёлых аналитических запросов**, которые выполняются часто, но данные меняются относительно редко. Классический пример — дашборды, где тысячи пользователей запрашивают одну и ту же агрегацию. Без MV каждый запрос выполняет полный scan + JOIN + GROUP BY. С MV результат вычисляется один раз и переиспользуется.

Ключевое ограничение MV в PostgreSQL — отсутствие **инкрементального обновления**. REFRESH MATERIALIZED VIEW пересчитывает **весь** результат заново. Для таблицы с миллиардом строк это может занять минуты. REFRESH CONCURRENTLY не блокирует чтение, но требует UNIQUE INDEX и использует временную таблицу для swap, что удваивает использование диска.

Альтернативы Materialized Views для real-time агрегаций:
- **ClickHouse Materialized Views** — вычисляются инкрементально при INSERT, не требуют REFRESH.
- **Kafka Streams + KTable** — real-time агрегация потока событий с хранением результата в state store.
- **Redis** — инкрементальные счётчики (INCRBY) и sorted sets для топов.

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

### Практические примеры расчёта

При проектировании системы важно не только знать формулы, но и уметь делать **back-of-the-envelope calculations** — быстрые приблизительные расчёты для определения масштаба.

**Пример: Instagram-подобная система (100M DAU)**

Запись: 100M DAU * 2 фото/день = 200M фото/день = 2315 фото/секунду
Хранение фото: 200M * 2MB (среднее фото) = 400 TB/день = 146 PB/год
Метаданные: 200M * 500 байт = 100 GB/день в PostgreSQL
Чтение: 100M DAU * 50 просмотров/день = 5B просмотров/день = 57870 RPS чтения метаданных
Кэш: если 20% данных покрывают 80% запросов, нужно ~20 GB Redis

**Пример: Kafka кластер для event streaming**

Поток: 500K msg/sec * 1KB avg = 500 MB/sec
Retention: 7 дней * 500 MB/sec * 86400 sec = 302 TB raw данных
Replication Factor 3: 302 TB * 3 = 906 TB
Сжатие Zstd 3x: 906 TB / 3 = 302 TB дискового пространства
Серверы: при 10 TB на сервер = 31 сервер (с запасом 40% = 44 сервера)

---

## 8.6 Data Lake vs Data Warehouse

Data Lake и Data Warehouse — два фундаментально различных подхода к хранению и анализу данных. Понимание их различий критически важно для проектирования data-intensive систем.

### Data Warehouse

**Data Warehouse** — это централизованное хранилище **структурированных** данных, оптимизированное для аналитических запросов. Данные проходят через ETL (Extract, Transform, Load): извлекаются из source-систем, трансформируются (очищаются, нормализуются, обогащаются) и загружаются в warehouse в определённой **схеме** (Star Schema, Snowflake Schema).

Характеристики:
- **Schema-on-write**: схема определяется до загрузки данных. Данные структурированы и очищены.
- **Оптимизировано для чтения**: колоночное хранение, materialized views, предагрегации.
- **SQL-native**: аналитики работают через SQL, BI-инструменты (Tableau, Looker, Metabase).
- **Дорого**: хранение стоит больше, чем в Data Lake, но запросы быстрее.

Примеры: Snowflake, Amazon Redshift, Google BigQuery, ClickHouse.

### Data Lake

**Data Lake** — это хранилище данных **в сыром виде**: структурированных, полуструктурированных и неструктурированных. Данные загружаются "как есть" (ELT — Extract, Load, Transform), а трансформация происходит при чтении.

Характеристики:
- **Schema-on-read**: схема определяется при чтении данных, не при загрузке.
- **Дёшево**: обычно построен на S3/HDFS — стоимость хранения минимальна.
- **Гибко**: хранит любые данные — JSON, CSV, Parquet, Avro, изображения, логи.
- **Медленнее для запросов**: данные не оптимизированы, нет индексов.

Примеры: Amazon S3 + Athena, Azure Data Lake, Databricks Delta Lake, Apache Iceberg.

### Data Lakehouse

**Data Lakehouse** — гибридный подход, объединяющий дешевизну Data Lake с производительностью Data Warehouse. Данные хранятся в open formats (Parquet) на S3, но поверх добавляются:
- **ACID-транзакции** (Apache Iceberg, Delta Lake, Apache Hudi)
- **Индексы и statistics** для ускорения запросов
- **Schema enforcement** и schema evolution
- **Time travel** — возможность запрашивать данные на любой момент в прошлом

| Аспект | Data Warehouse | Data Lake | Data Lakehouse |
|--------|---------------|-----------|----------------|
| **Формат данных** | Структурированные | Любые | Любые + метаданные |
| **Схема** | Schema-on-write | Schema-on-read | Оба варианта |
| **Стоимость хранения** | Высокая | Низкая | Низкая |
| **Скорость запросов** | Высокая | Низкая-средняя | Средняя-высокая |
| **ACID** | Да | Нет | Да (Iceberg/Delta) |
| **Типичный стек** | Snowflake, Redshift | S3 + Athena | Iceberg + Trino |

### Реальные примеры

- **Netflix** построил одну из крупнейших Data Lake систем в мире на базе Amazon S3. Netflix использует Apache Iceberg как table format для обеспечения ACID-транзакций и schema evolution. Data pipeline Netflix: Kafka → Flink (real-time) → S3 (Iceberg tables) → Trino/Spark (analytics). Netflix обрабатывает более 1.5 петабайта новых данных ежедневно, а общий объём Data Lake превышает 60 петабайт.

- **Uber** разработал **Apache Hudi** (Hadoop Upserts Deletes and Incrementals) для решения проблемы инкрементальной загрузки данных в Data Lake. До Hudi каждый ETL-job перезаписывал целую партицию (overwrite), что было медленно и дорого для петабайтных датасетов. Hudi позволяет делать upsert на уровне строк в Parquet-файлах на S3, обеспечивая near-real-time freshness данных (5-15 минут latency вместо часов).

- **Airbnb** мигрировал с традиционного Data Warehouse (Hive) на архитектуру Lakehouse с Apache Iceberg. Это позволило обеспечить time travel (аналитики могут запрашивать данные "как они были вчера"), schema evolution без переписывания данных, и уменьшить стоимость хранения на 30%.

- **Spotify** использует Google BigQuery как Data Warehouse для бизнес-аналитики (revenue, subscribers, trends) и Google Cloud Storage + Apache Beam как Data Lake для обработки потоковых данных (play events, user behaviour).

### Стратегия хранения Uber

Uber оперирует одной из самых сложных data-платформ в мире, обрабатывая данные о миллиардах поездок:

1. **Operational layer**: MySQL (Schemaless) и Cassandra для OLTP — обслуживание запросов в реальном времени.
2. **Streaming layer**: Kafka — все события (поездки, ценообразование, ETA) публикуются в Kafka-топики.
3. **Batch processing layer**: HDFS + Apache Hudi — данные из Kafka инкрементально загружаются в Data Lake через Hudi. Apache Spark используется для batch-обработки.
4. **Analytics layer**: Presto/Trino — ad-hoc SQL-запросы аналитиков по Data Lake. Apache Pinot — real-time OLAP для дашбордов (surge pricing, supply/demand).
5. **Cold storage**: Google Cloud Storage / S3 — архивные данные для regulatory compliance (хранение данных о поездках 7+ лет).

Эта архитектура позволяет Uber обрабатывать петабайты данных ежедневно при стоимости в разы ниже, чем если бы всё хранилось в одном хранилище.

### Best Practices

- **Начните с Data Warehouse** (Snowflake, BigQuery), если у вас структурированные данные и SQL-аналитика — это проще в операционном плане.
- **Data Lake нужен**, когда у вас неструктурированные данные (логи, ML training data, raw events) или объём данных делает Warehouse слишком дорогим.
- **Используйте open table formats** (Apache Iceberg, Delta Lake) для Data Lake — они обеспечивают ACID, schema evolution и time travel.
- **Parquet** — стандартный формат для аналитических данных в Data Lake. Колоночный формат с отличным сжатием и поддержкой pushdown predicates.
- **Не создавайте "data swamp"**: без каталогизации, governance и quality checks Data Lake быстро превращается в свалку, где никто не может найти нужные данные.

---

[⬅ Очереди сообщений](07-message-queues.md) | [Далее: Репликация ➡](09-replication.md)

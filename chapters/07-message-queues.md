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

Очереди сообщений (message queues) и системы потоковой обработки (streaming platforms) — это фундаментальные компоненты распределённых систем. Они обеспечивают **асинхронное взаимодействие** между сервисами, что критически важно для надёжности и масштабируемости. Без очередей отказ одного сервиса каскадно распространяется на все зависимые сервисы. С очередью сообщения буферизуются, и consumer обработает их, когда восстановится.

В микросервисной архитектуре очереди решают ещё одну критическую проблему — **temporal coupling** (временная связанность). При синхронном вызове оба сервиса должны быть доступны одновременно. При асинхронном — producer отправляет сообщение и продолжает работу, не дожидаясь обработки. Это позволяет сервисам масштабироваться независимо: если consumer не справляется с нагрузкой, сообщения накапливаются в очереди (peak shaving), а не приводят к HTTP 503 ошибкам.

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

### Подробнее о гарантиях

**At-most-once** — самая простая гарантия: producer отправляет сообщение без ожидания подтверждения (fire-and-forget). Если broker упал или сеть потерялась — сообщение утеряно. В Kafka это `acks=0`. Подходит для метрик и аналитики, где потеря нескольких точек данных некритична, но throughput максимален.

**At-least-once** — наиболее распространённая гарантия. Producer ждёт подтверждения от broker, а consumer подтверждает обработку (ACK) после выполнения бизнес-логики. Если consumer упал до ACK — сообщение будет доставлено повторно. Это означает, что consumer должен быть **идемпотентным**: повторная обработка одного и того же сообщения не должна приводить к побочным эффектам. Типичный паттерн — хранить `message_id` в базе данных и проверять перед обработкой (deduplication table).

**Exactly-once** — теоретически невозможна в распределённой системе (Two Generals Problem), но Kafka реализует **effective exactly-once** через комбинацию: idempotent producer (дедупликация на стороне broker по sequence number), transactional producer (атомарная запись в несколько топиков) и read_committed consumer (чтение только закоммиченных транзакций). Это добавляет ~3-5% overhead к throughput, но гарантирует, что каждое сообщение обработано ровно один раз в рамках Kafka ecosystem (Kafka Streams, ksqlDB).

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

### Архитектура Kafka: глубокое погружение

**Kafka как распределённый лог.** В основе Kafka лежит простая, но мощная абстракция — **append-only log**. Каждый topic разделён на partitions, а каждая partition — это упорядоченная, неизменяемая последовательность записей. Каждая запись имеет уникальный **offset** — монотонно растущий номер внутри partition. Producer добавляет записи в конец лога, consumer читает последовательно, запоминая свой offset. Эта архитектура позволяет Kafka достигать огромного throughput: запись — это один sequential append на диск, а чтение — sequential read с использованием **zero-copy** (sendfile syscall), где данные передаются напрямую из page cache ОС в сетевой сокет, минуя user space.

**ISR (In-Sync Replicas).** Каждая partition имеет одного **leader** и несколько **followers** (replicas). ISR — это набор реплик, которые полностью синхронизированы с leader (отстают не более чем на `replica.lag.time.max.ms`, по умолчанию 30 секунд). Когда producer отправляет сообщение с `acks=all`, leader ждёт подтверждения от ВСЕХ реплик в ISR. Если реплика отстаёт — она исключается из ISR. Если leader падает, новый leader выбирается из ISR, что гарантирует отсутствие потери данных. Параметр `min.insync.replicas` (рекомендуется 2 при RF=3) определяет минимальное количество ISR-реплик для успешной записи.

**Consumer Rebalancing.** Когда consumer присоединяется к или покидает consumer group, Kafka перераспределяет partitions между consumers — это называется **rebalance**. Во время rebalance ВСЕ consumers в группе приостанавливают чтение, что вызывает всплеск latency. Kafka поддерживает несколько стратегий назначения:

- **RangeAssignor** (по умолчанию) — назначает partitions диапазонами, может быть неравномерным.
- **RoundRobinAssignor** — равномерное круговое распределение.
- **StickyAssignor** — минимизирует количество перемещений partitions при rebalance.
- **CooperativeStickyAssignor** — **cooperative rebalancing** (Kafka 2.4+), при котором только затронутые partitions приостанавливаются, а остальные продолжают работать. Это значительно уменьшает влияние rebalance на latency.

**Exactly-Once Semantics (EOS).** Kafka реализует exactly-once через три механизма:

1. **Idempotent Producer** (`enable.idempotence=true`): каждый producer получает уникальный PID (Producer ID), а каждое сообщение — sequence number. Broker отклоняет дубликаты по (PID, sequence number). Это предотвращает дублирование при retry producer.
2. **Transactional Producer**: позволяет атомарно записать сообщения в несколько partitions/topics. Producer вызывает `beginTransaction()`, отправляет сообщения, затем `commitTransaction()`. Если commit не произошёл — все сообщения откатываются.
3. **Read Committed Consumer** (`isolation.level=read_committed`): consumer видит только сообщения из закоммиченных транзакций, игнорируя незавершённые.

### RabbitMQ: типы Exchange

RabbitMQ использует модель **AMQP** (Advanced Message Queuing Protocol) с тремя ключевыми компонентами: Exchange (принимает сообщения от producer), Queue (хранит сообщения для consumer), Binding (правила маршрутизации от Exchange к Queue).

**Direct Exchange** — самый простой тип. Сообщение направляется в queue, у которой binding key точно совпадает с routing key сообщения. Пример: сообщение с routing key `order.created` попадает только в queue, привязанную с ключом `order.created`. Используется для point-to-point коммуникации.

**Topic Exchange** — поддерживает шаблоны в binding key. `*` соответствует одному слову, `#` — нулю или более словам. Пример: binding key `order.*` получит сообщения `order.created` и `order.cancelled`, но не `order.item.added`. Binding key `order.#` получит все три. Используется для гибкой маршрутизации по категориям событий.

**Fanout Exchange** — игнорирует routing key и направляет сообщение во ВСЕ привязанные queues. Аналог broadcast. Используется для fan-out: одно событие → все подписчики (например, публикация обновления → notification service, analytics service, cache invalidation service).

**Headers Exchange** — маршрутизация на основе заголовков сообщения (не routing key). Поддерживает `x-match: all` (все заголовки должны совпасть) и `x-match: any` (хотя бы один). Используется редко, когда маршрутизация зависит от метаданных сообщения.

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

### Log Compaction подробнее

Log Compaction — это альтернативная политика retention, при которой Kafka хранит **последнее значение для каждого ключа**, а не все сообщения за определённый период. Это идеально для changelog-топиков: например, топик `user-profiles` содержит обновления профилей, и при compaction остаётся только последняя версия каждого профиля.

Compaction работает в фоне: Kafka сканирует сегменты лога, находит дубликаты ключей и удаляет старые версии. Tombstone (сообщение с key != null, value = null) означает удаление — после compaction запись с этим ключом будет удалена. Log compaction гарантирует, что consumer, начавший чтение с offset=0, увидит актуальное состояние всех ключей.

Типичные случаи использования compacted topics:
- **Changelog** для Kafka Streams (KTable state stores)
- **CDC (Change Data Capture)** — Debezium публикует изменения из БД в compacted topic
- **Configuration** — последняя версия конфигурации для каждого сервиса
- **Consumer offsets** — внутренний топик `__consumer_offsets` использует compaction

---

## 7.5 Гарантии порядка сообщений

Порядок сообщений — одна из самых сложных тем в распределённых системах обмена сообщениями. Гарантировать **глобальный порядок** (все сообщения обрабатываются в порядке отправки) на практике невозможно при горизонтальном масштабировании, поскольку это требует единой точки сериализации.

### Порядок в Kafka

Kafka гарантирует порядок **внутри partition**. Сообщения с одинаковым partition key попадают в одну partition и обрабатываются одним consumer из consumer group — поэтому порядок сохраняется. Это ключевой паттерн: используйте `orderId` как partition key для событий заказа, `userId` для событий пользователя. Все события одной сущности будут обработаны последовательно.

Однако есть подводные камни:
- **Retry с `max.in.flight.requests.per.connection > 1`** может нарушить порядок: если batch 1 провалился и повторяется, а batch 2 уже отправлен — batch 2 запишется раньше. Решение: `enable.idempotence=true` (автоматически ставит `max.in.flight.requests.per.connection=5` с гарантией порядка через sequence numbers).
- **Rebalance** может привести к тому, что partition перейдёт к другому consumer. Важно обрабатывать `ConsumerRebalanceListener.onPartitionsRevoked()` — коммитить offsets перед потерей partition.
- **Увеличение числа partitions** (repartitioning) меняет маппинг ключей к partitions. Сообщения с одним ключом могут оказаться в разных partitions. Планируйте количество partitions заранее.

### Порядок в RabbitMQ

RabbitMQ гарантирует порядок **внутри одной queue** при одном consumer. С несколькими consumers порядок теряется, так как сообщения обрабатываются параллельно. Для сохранения порядка при масштабировании используйте **Consistent Hash Exchange** — аналог partition key в Kafka, распределяющий сообщения по queues на основе хэша routing key.

### Best Practices

- Для строгого порядка используйте Kafka с partition key = entity ID.
- Включите `enable.idempotence=true` на producer — это бесплатно и гарантирует порядок при retry.
- Не увеличивайте количество partitions в production без крайней необходимости — это нарушит порядок для существующих ключей.
- Если порядок критичен только для связанных событий (например, create → update → delete одной сущности), а не глобально — partition key по entity ID решает задачу.

---

## 7.6 Schema Registry и эволюция схем

При передаче данных через очереди сообщений producer и consumer должны согласовать формат сообщений. В простых случаях используется JSON, но он неэффективен (текстовый формат, нет схемы) и хрупок (typo в имени поля не обнаруживается до runtime).

### Confluent Schema Registry

**Schema Registry** — это централизованное хранилище схем сообщений, которое работает с **Apache Avro**, **Protobuf** или **JSON Schema**. Producer регистрирует схему при первой отправке, а каждое сообщение содержит только ID схемы (4 байта) + бинарные данные. Consumer получает схему из Registry по ID и десериализует данные.

Ключевая фича — **compatibility checks** (проверки совместимости):

| Режим | Что можно | Что нельзя | Пример |
|-------|----------|-----------|--------|
| **BACKWARD** | Удалить поле, добавить optional поле | Добавить required поле | Новый consumer читает старые данные |
| **FORWARD** | Добавить поле, удалить optional поле | Удалить required поле | Старый consumer читает новые данные |
| **FULL** | Добавить/удалить optional поля | Менять required поля | Оба направления совместимы |
| **NONE** | Всё | — | Нет проверок (опасно) |

### Avro vs Protobuf vs JSON

| Формат | Размер | Скорость сериализации | Схема обязательна | Backward compatible |
|--------|--------|-----------------------|-------------------|---------------------|
| **JSON** | Большой (~100%) | Медленная | Нет | Нет гарантий |
| **Avro** | Малый (~30%) | Быстрая | Да | Да (Schema Registry) |
| **Protobuf** | Малый (~30%) | Быстрая | Да (.proto) | Да (field numbers) |

Avro особенно хорош для Kafka: schema evolution без изменения кода consumer, компактный бинарный формат, native интеграция с Confluent Platform. Protobuf предпочтительнее для gRPC и когда нужна строгая типизация в разных языках.

### Реальные примеры

- **LinkedIn** создал Apache Kafka в 2011 году для решения проблемы передачи данных между системами. До Kafka LinkedIn использовал point-to-point интеграции между десятками систем (Oracle, MySQL, Espresso, Voldemort), что привело к N*N connections. Kafka стал единым хабом: каждая система публикует события в Kafka, и любая другая система может их прочитать. Сейчас LinkedIn обрабатывает более 7 триллионов сообщений в день через Kafka.

- **Netflix** использует Kafka как основу своего Data Pipeline. Каждое действие пользователя (play, pause, search, rate) публикуется в Kafka, откуда данные потребляются: real-time рекомендательной системой, A/B testing platform, аналитикой, и ETL-процессами в data warehouse. Netflix обрабатывает более 1 петабайта данных через Kafka в день. Для управления сотнями кластеров Netflix разработал собственный инструмент управления Kafka кластерами.

- **Uber** использует Kafka для event sourcing: каждая поездка генерирует десятки событий (request, match, start, end, payment), которые хранятся в Kafka и обрабатываются различными сервисами. Uber оперирует одним из крупнейших Kafka-кластеров в мире — триллионы сообщений в день.

- **Spotify** использует RabbitMQ для внутренних уведомлений и обработки user events с приоритетами. RabbitMQ выбран благодаря встроенной поддержке priority queues и dead letter exchanges для обработки ошибок.

### Best Practices

- **Используйте Kafka** для event streaming, high throughput, audit log, replay. **Используйте RabbitMQ** для task queues, complex routing, priority processing.
- **Schema Registry обязателен** в production — без него breaking changes в формате сообщений приводят к runtime ошибкам.
- **Размер сообщения**: Kafka по умолчанию лимитирует 1 MB. Для больших payload используйте **claim check pattern** — сохраните данные в S3, а в сообщение положите ссылку.
- **Dead Letter Queue (DLQ)**: всегда настраивайте DLQ для сообщений, которые не удалось обработать после N retry. Без DLQ "ядовитое" сообщение будет бесконечно блокировать consumer.
- **Monitoring**: отслеживайте consumer lag (разница между последним offset в partition и offset consumer). Растущий lag означает, что consumer не справляется с нагрузкой.
- **Партиции и параллелизм**: количество partitions = максимальный параллелизм consumer group. Планируйте с запасом, но не переусердствуйте (каждая partition — это файловый дескриптор, память для index).

---

[⬅ Индексы и транзакции](06-indexes-transactions.md) | [Далее: Паттерны данных ➡](08-data-patterns.md)

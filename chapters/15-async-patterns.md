# Глава 15. Асинхронные паттерны

---

## 15.1 Point-to-Point

```mermaid
graph LR
    P[Producer] -->|message| Q[(Queue)]
    Q -->|один consumer| C[Consumer]
    Note[Каждое сообщение<br/>обрабатывается<br/>ровно одним consumer]
```

Используется для задач, которые нельзя обработать дважды (оплата, отправка email).

## 15.2 Pub/Sub

```mermaid
graph TD
    P[Publisher] -->|publish| T[Topic / Exchange]
    T --> Q1[Consumer Group A<br/>Все получают копию]
    T --> Q2[Consumer Group B<br/>Все получают копию]
    T --> Q3[Consumer Group C<br/>Все получают копию]
```

В Kafka: каждая consumer group получает ВСЕ сообщения. Внутри группы — распределение по partition.

## 15.3 Request-Response через очередь

```mermaid
sequenceDiagram
    participant Client
    participant RequestQ as Request Queue
    participant Worker
    participant ReplyQ as Reply Queue

    Client->>RequestQ: {correlationId: "abc",<br/>replyTo: "reply-queue",<br/>payload: {...}}
    RequestQ->>Worker: Обработка
    Worker->>ReplyQ: {correlationId: "abc",<br/>result: {...}}
    ReplyQ->>Client: Получение результата<br/>по correlationId
```

## 15.4 Отложенное выполнение

```mermaid
graph TD
    App[Application] -->|score = executeAt| Redis[(Redis Sorted Set<br/>delayed:tasks)]
    Poller[Scheduled Poller<br/>каждую секунду] -->|ZRANGEBYSCORE 0..now| Redis
    Poller -->|execute| Worker[Task Worker]
```

```java
// Добавление отложенной задачи
public void schedule(String taskId, Instant executeAt, String payload) {
    redisTemplate.opsForZSet()
        .add("delayed:tasks", taskId + ":" + payload, executeAt.toEpochMilli());
}

// Поллер
@Scheduled(fixedRate = 1000)
public void pollDelayedTasks() {
    double now = Instant.now().toEpochMilli();
    Set<String> tasks = redisTemplate.opsForZSet()
        .rangeByScore("delayed:tasks", 0, now);
    for (String task : tasks) {
        if (redisTemplate.opsForZSet().remove("delayed:tasks", task) > 0) {
            // Атомарное удаление → только один worker обработает
            taskExecutor.execute(task);
        }
    }
}
```

## 15.5 Dead Letter Queue (DLQ)

```mermaid
graph TD
    P[Producer] --> Q[Main Queue]
    Q --> C[Consumer]
    C -->|Ошибка, retry 1| Q
    C -->|Ошибка, retry 2| Q
    C -->|Ошибка, retry 3| Q
    C -->|Max retries exceeded!| DLQ[Dead Letter Queue ☠️]
    DLQ --> Admin[Анализ и ручная обработка]
```

```java
// Spring Kafka DLQ
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
    DeadLetterPublishingRecoverer recoverer = 
        new DeadLetterPublishingRecoverer(template,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition()));
    
    return new DefaultErrorHandler(recoverer, 
        new FixedBackOff(1000L, 3)); // 3 попытки с интервалом 1 сек
}
```

**DLQ обязателен в production** — без него проблемные сообщения блокируют обработку всей очереди.

---

[⬅ Событийная архитектура](14-event-driven-consensus.md) | [Далее: Отказоустойчивость ➡](16-fault-tolerance.md)

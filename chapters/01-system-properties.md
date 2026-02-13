# Глава 1. Свойства информационных систем

> Прежде чем проектировать систему, нужно определить, какие свойства она должна обеспечивать.  
> На System Design интервью **первое, что ожидает интервьюер** — уточнение нефункциональных требований.

---

## 1.1 Scalability (Масштабируемость)

Способность системы обрабатывать возрастающую нагрузку путём добавления ресурсов.

```mermaid
graph LR
    subgraph "Vertical Scaling (Scale Up)"
        A1[Server 4 CPU<br/>8 GB RAM] -->|upgrade| A2[Server 16 CPU<br/>64 GB RAM]
    end
    
    subgraph "Horizontal Scaling (Scale Out)"
        B1[Server 1] 
        B2[Server 2]
        B3[Server 3]
        B4[Server N...]
        LB[Load Balancer] --> B1
        LB --> B2
        LB --> B3
        LB --> B4
    end
```

### Vertical Scaling (Scale Up)
- Увеличение мощности одного сервера: больше CPU, RAM, дисков
- ✅ Простота: нет изменений в коде
- ❌ Физический потолок
- ❌ Single Point of Failure

### Horizontal Scaling (Scale Out)
- Добавление новых серверов в пул
- ✅ Практически неограниченное масштабирование
- ✅ Нет единой точки отказа
- ❌ Требует архитектурных решений (балансировка, репликация, шардирование)

> **На собеседовании:** объясните, какой тип масштабирования подходит для каждого компонента и почему. Например: база данных — сначала vertical (проще), потом horizontal (шардирование); stateless-сервисы — сразу horizontal.

---

## 1.2 Availability (Доступность)

Процент времени, в течение которого система способна обслуживать запросы.

```mermaid
graph TD
    subgraph "Повышение Availability"
        R[Redundancy<br/>Избыточность] --> FT[Fault Tolerance<br/>Отказоустойчивость]
        FT --> FO[Failover<br/>Автопереключение]
        FO --> HA[High Availability<br/>99.99%+]
    end
```

| Уровень | Процент | Downtime в год | Downtime в месяц |
|---------|---------|----------------|-------------------|
| 2 nines | 99% | 3.65 дня | 7.3 часа |
| 3 nines | 99.9% | 8.76 часов | 43.8 минут |
| 4 nines | 99.99% | 52.6 минут | 4.38 минут |
| 5 nines | 99.999% | 5.26 минут | 26.3 секунд |

**Формула:**

```
Availability = Uptime / (Uptime + Downtime)

Availability последовательных компонентов:
A_total = A1 × A2 × A3
Пример: 99.9% × 99.9% × 99.9% = 99.7%

Availability параллельных (redundant) компонентов:
A_total = 1 - (1 - A1) × (1 - A2)
Пример: 1 - (1 - 0.999) × (1 - 0.999) = 99.9999%
```

---

## 1.3 Reliability (Надёжность)

Способность системы корректно выполнять функции при заданных условиях.

```mermaid
graph LR
    F1[Отказ 1] -->|MTTR| R1[Восстановление]
    R1 -->|MTBF| F2[Отказ 2]
    F2 -->|MTTR| R2[Восстановление]
    
    style F1 fill:#ff6b6b,color:#fff
    style F2 fill:#ff6b6b,color:#fff
    style R1 fill:#51cf66,color:#fff
    style R2 fill:#51cf66,color:#fff
```

| Метрика | Расшифровка | Формула |
|---------|-------------|---------|
| **MTBF** | Mean Time Between Failures | Общее время работы / Число отказов |
| **MTTR** | Mean Time To Recover | Общее время простоя / Число отказов |
| **MTTF** | Mean Time To Failure | Для невосстанавливаемых компонентов |

---

## 1.4 Fault Tolerance (Отказоустойчивость)

Система продолжает работать (возможно, с деградацией) при выходе из строя отдельных компонентов.

```mermaid
graph TD
    Client[Client] --> LB[Load Balancer]
    LB --> S1[Service Instance 1<br/>✅ Active]
    LB --> S2[Service Instance 2<br/>✅ Active]
    LB -.->|failover| S3[Service Instance 3<br/>🔄 Standby]
    
    S1 --> DB_Primary[(Primary DB)]
    S2 --> DB_Primary
    DB_Primary -->|replication| DB_Replica[(Replica DB)]
    DB_Primary -.->|failover| DB_Replica
```

Механизмы достижения:
- **Redundancy** — избыточные компоненты (active-active, active-passive)
- **Graceful degradation** — отключение некритичных функций
- **Circuit breaker** — предохранитель от каскадных сбоев
- **Health checks** — автоматическое обнаружение проблем

---

## 1.5 Performance (Производительность)

```mermaid
graph LR
    subgraph "Ключевые метрики"
        L[Latency<br/>p50, p95, p99]
        T[Throughput<br/>RPS / QPS]
        B[Bandwidth<br/>Мбит/с]
    end
```

| Метрика | Что измеряет | Типичные значения |
|---------|-------------|-------------------|
| **Latency p50** | Медианное время ответа | 10–50 ms для API |
| **Latency p99** | 99-й перцентиль | < 500 ms для веба |
| **Throughput** | Запросов в секунду | Зависит от системы |
| **Bandwidth** | Пропускная способность | 1–10 Gbps серверный |

### Latency числа, которые стоит знать

| Операция | Время |
|----------|-------|
| L1 cache reference | ~1 ns |
| L2 cache reference | ~4 ns |
| RAM reference | ~100 ns |
| SSD random read | ~100 μs |
| HDD seek | ~10 ms |
| Round trip в дата-центре | ~500 μs |
| Round trip cross-continent | ~150 ms |

---

## 1.6 Back-of-the-Envelope Estimation (Расчёт нагрузки)

На собеседовании **обязательно** делают расчёт. Типичный подход:

```mermaid
graph TD
    A[DAU — Daily Active Users] --> B[Среднее кол-во действий<br/>на пользователя в день]
    B --> C[Средний RPS = DAU × actions / 86400]
    C --> D[Пиковый RPS = Средний × 2..5]
    D --> E[Серверы = Пиковый RPS / RPS на сервер]
    
    A --> F[Средний размер объекта]
    F --> G[Хранилище/день = Объекты/день × Размер]
    G --> H[Хранилище/год = × 365 + replication factor]
```

### Пример: социальная сеть

```
DAU = 10 000 000 пользователей
Действий/день на пользователя = 20

Средний RPS = 10M × 20 / 86400 ≈ 2 300 RPS
Пиковый RPS = 2 300 × 3 ≈ 7 000 RPS
Если один сервер = 1000 RPS → нужно 7 серверов + 30% запас ≈ 10 серверов

Постов/день = 1 000 000
Размер поста: ~1 KB текст + ~500 KB медиа = ~501 KB
Хранилище/день = 1M × 501KB ≈ 500 GB/день
Хранилище/год = 500GB × 365 ≈ 180 TB/год
С replication factor 3: 180 × 3 = 540 TB/год
```

### Полезные числа для запоминания

| Единица | Значение | Примечание |
|---------|----------|------------|
| 1 KB | 10³ bytes | Текстовое сообщение |
| 1 MB | 10⁶ bytes | Фото среднего качества |
| 1 GB | 10⁹ bytes | Фильм SD |
| 1 TB | 10¹² bytes | ~1000 часов видео |
| Секунд в дне | ~86 400 | ≈ 10⁵ |
| Секунд в месяце | ~2.6 × 10⁶ | |
| 1 Gbps сеть | ~125 MB/s | Реальная пропускная |

---

## 1.7 Consistency (Консистентность)

```mermaid
graph TD
    subgraph "Strong Consistency"
        W1[Write: x=5] --> R1[Read: x=5 ✅]
        R1 --> Note1[Всегда свежие данные<br/>Высокая latency записи]
    end
    
    subgraph "Eventual Consistency"
        W2[Write: x=5] --> R2[Read: x=3 ⏳]
        R2 -->|через время| R3[Read: x=5 ✅]
        R3 --> Note2[Временно устаревшие данные<br/>Низкая latency]
    end
    
    subgraph "Causal Consistency"
        W3[Write A: x=5] --> W4[Write B зависит от A]
        W4 --> R4[Read: видит A и B<br/>в правильном порядке]
        Note3[Причинный порядок сохранён]
    end
```

| Модель | Гарантия | Цена | Когда использовать |
|--------|----------|------|-------------------|
| **Strong** | Все видят одинаковые данные | Высокая latency | Банковские транзакции, инвентарь |
| **Eventual** | Со временем все данные сойдутся | Низкая latency | Лайки, просмотры, аналитика |
| **Causal** | Причинно-связанные операции упорядочены | Средняя | Комментарии, чаты |

---

## Чек-лист для собеседования

```
☐ Уточнить DAU и паттерн нагрузки (read-heavy / write-heavy)
☐ Определить требуемую availability (сколько nines)
☐ Определить модель consistency для каждого компонента
☐ Рассчитать RPS (средний и пиковый)
☐ Рассчитать объём хранилища (с учётом репликации)
☐ Рассчитать bandwidth
☐ Определить допустимую latency (p50, p99)
```

---

[⬅ Назад к содержанию](../README.md) | [Далее: Кэширование ➡](02-caching.md)

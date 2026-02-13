# Глава 9. Репликация

> Репликация — копирование данных на несколько серверов.  
> Цели: повышение availability, масштабирование чтения, уменьшение latency.

---

## 9.1 Режимы синхронизации

```mermaid
sequenceDiagram
    participant Client
    participant Master
    participant Replica1
    participant Replica2

    rect rgb(230, 245, 255)
    Note over Client,Replica2: Синхронная репликация
    Client->>Master: WRITE x=5
    Master->>Replica1: Replicate x=5
    Master->>Replica2: Replicate x=5
    Replica1-->>Master: ACK ✅
    Replica2-->>Master: ACK ✅
    Master-->>Client: OK (после всех ACK)
    end
    
    rect rgb(255, 245, 230)
    Note over Client,Replica2: Асинхронная репликация
    Client->>Master: WRITE x=5
    Master-->>Client: OK (сразу!)
    Master->>Replica1: Replicate x=5 (позже)
    Master->>Replica2: Replicate x=5 (позже)
    Note over Replica1,Replica2: ⚠️ Replication lag
    end
    
    rect rgb(230, 255, 230)
    Note over Client,Replica2: Полусинхронная
    Client->>Master: WRITE x=5
    Master->>Replica1: Replicate x=5
    Master->>Replica2: Replicate x=5
    Replica1-->>Master: ACK ✅
    Master-->>Client: OK (после 1 ACK)
    Note over Replica2: Остальные — async
    end
```

| Режим | Latency записи | Consistency | Потеря данных | Когда |
|-------|---------------|-------------|---------------|-------|
| **Synchronous** | Высокая | Strong | Нет | Финансы, critical data |
| **Asynchronous** | Низкая | Eventual | Возможна | Большинство случаев |
| **Semi-synchronous** | Средняя | Средняя | Минимальная | Баланс цены и надёжности |

---

## 9.2 Топологии репликации

### Single-Leader (Master-Slave)

```mermaid
graph TD
    Client_W[Write Client] --> Master[(Master<br/>✏️ Read + Write)]
    Master -->|async replication| R1[(Replica 1<br/>📖 Read-only)]
    Master -->|async replication| R2[(Replica 2<br/>📖 Read-only)]
    Master -->|async replication| R3[(Replica 3<br/>📖 Read-only)]
    
    Client_R1[Read Client] --> R1
    Client_R2[Read Client] --> R2
    Client_R3[Read Client] --> R3
```

- ✅ Простота, один источник правды
- ❌ Single point of failure для записи
- ❌ Replication lag → stale reads

### Multi-Leader (Master-Master)

```mermaid
graph LR
    subgraph "DC Europe"
        M1[(Master 1<br/>✏️ R+W)]
    end
    subgraph "DC US"
        M2[(Master 2<br/>✏️ R+W)]
    end
    subgraph "DC Asia"
        M3[(Master 3<br/>✏️ R+W)]
    end
    M1 <-->|replication| M2
    M2 <-->|replication| M3
    M1 <-->|replication| M3
```

- ✅ Запись в любом DC, низкая latency для geo-distributed
- ❌ **Конфликты записи** — нужна стратегия разрешения:
  - Last-Write-Wins (LWW) — просто, но может терять данные
  - Vector clocks — сложно, но корректно
  - CRDT — conflict-free replicated data types

### Leaderless (Cassandra, DynamoDB)

```mermaid
graph TD
    Client[Client] --> N1[(Node 1)]
    Client --> N2[(Node 2)]
    Client --> N3[(Node 3)]
    
    N1 <--> N2
    N2 <--> N3
    N1 <--> N3
    
    Note1[W=2, R=2, N=3<br/>W+R > N → strong consistency]
```

**Кворумное чтение/запись:**
- N = общее число реплик
- W = число подтверждений записи
- R = число ответов чтения
- **W + R > N** → гарантия чтения свежих данных

---

## 9.3 Логическая vs Физическая репликация

| Тип | Что передаётся | Плюсы | Минусы |
|-----|---------------|-------|--------|
| **SBR** (Statement-Based) | SQL-запросы | Компактно | NOW(), RANDOM() — недетерминизм |
| **RBR** (Row-Based) | Изменённые строки | Детерминистично | Больший объём |
| **Физическая** | WAL записи | Быстро, точно | Привязка к версии СУБД |

---

## 9.4 Split Brain

```mermaid
graph TD
    subgraph "Network Partition!"
        subgraph "Partition A"
            M1[(Node 1<br/>Считает себя Master!)]
            C1[Clients] --> M1
        end
        subgraph "Partition B"
            M2[(Node 2<br/>Тоже считает себя Master!)]
            C2[Clients] --> M2
        end
    end
    
    M1 -.->|❌ Сеть разорвана| M2
    
    Note1[⚠️ Оба принимают запись<br/>→ расхождение данных!]
```

**Решения:**
- **Fencing (STONITH)** — "Shoot The Other Node In The Head" — физическое отключение конкурента
- **Quorum-based election** — лидером становится узел с большинством голосов
- **Consensus protocols** — Raft, Paxos, ZAB

---

## 9.5 Failover

```mermaid
sequenceDiagram
    participant App
    participant Master
    participant Sentinel as Sentinel / Patroni
    participant Replica

    Note over Master: ❌ Master упал!
    Sentinel->>Master: Health check FAIL
    Sentinel->>Master: Health check FAIL (подтверждение)
    Sentinel->>Replica: PROMOTE to Master
    Replica-->>Sentinel: OK, я новый Master
    Sentinel->>App: Новый Master: replica:5432
    App->>Replica: Запросы идут сюда
```

- **Hot Standby** — реплика принимает read-запросы, мгновенный failover
- **Warm Standby** — реплика не обслуживает запросов, нужно время на промоушен
- **Инструменты:** Patroni (PostgreSQL), Redis Sentinel, MySQL Group Replication

---

[⬅ Паттерны данных](08-data-patterns.md) | [Далее: Шардирование ➡](10-partitioning-sharding.md)

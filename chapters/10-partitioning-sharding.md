# Глава 10. Партиционирование и шардирование

---

## 10.1 Партиционирование (внутри одного сервера)

```mermaid
graph TD
    subgraph "Вертикальное партиционирование"
        T1[Users Table] --> T1a[users_main<br/>id, name, email]
        T1 --> T1b[users_profile<br/>id, bio, avatar_url<br/>settings JSONB]
    end
    
    subgraph "Горизонтальное партиционирование"
        T2[Events Table] --> T2a[events_2025_01<br/>Январские события]
        T2 --> T2b[events_2025_02<br/>Февральские события]
        T2 --> T2c[events_2025_03<br/>Мартовские события]
    end
```

### Стратегии горизонтального партиционирования

| Стратегия | Принцип | Плюсы | Минусы |
|-----------|---------|-------|--------|
| **Range-based** | По диапазону ключа (дата, ID) | Partition pruning, архивация | Неравномерность (hot partition) |
| **Hash-based** | hash(key) % N | Равномерное распределение | Нет range-запросов |
| **Directory-based** | Lookup table: key → partition | Гибко | Lookup table — bottleneck |

---

## 10.2 Шардирование (между серверами)

```mermaid
graph TD
    Client[Client] --> Router{Shard Router}
    Router -->|user_id 1-1M| S1[(Shard 1<br/>DB Server A)]
    Router -->|user_id 1M-2M| S2[(Shard 2<br/>DB Server B)]
    Router -->|user_id 2M-3M| S3[(Shard 3<br/>DB Server C)]
    
    S1 -->|replica| S1R[(Replica)]
    S2 -->|replica| S2R[(Replica)]
    S3 -->|replica| S3R[(Replica)]
```

### Consistent Hashing

```mermaid
graph TD
    subgraph "Hash Ring (0 — 2³²)"
        direction TB
        N1[Node A<br/>позиция: 1000]
        N2[Node B<br/>позиция: 4000]
        N3[Node C<br/>позиция: 7000]
        
        K1[Key X → hash=500<br/>→ Node A ✅]
        K2[Key Y → hash=3500<br/>→ Node B ✅]
        K3[Key Z → hash=5000<br/>→ Node C ✅]
    end
    
    Note[При добавлении Node D на позицию 2000:<br/>перемещаются только ключи между 1000-2000<br/>≈ 1/N данных]
```

- Серверы и ключи размещаются на кольце (hash space)
- Ключ обслуживается **ближайшим по часовой стрелке** сервером
- При добавлении/удалении узла перемещается **только ~1/N данных**
- **Virtual nodes** — каждый сервер занимает несколько позиций для равномерности

### Rendezvous Hashing

```
Для каждого ключа:
  score(key, server_i) = hash(key + server_i)
  Выбирается сервер с МАКСИМАЛЬНЫМ score

Плюсы: при удалении узла его ключи распределяются РАВНОМЕРНО
Минусы: O(N) вычислений на запрос (N = кол-во серверов)
```

---

## 10.3 Virtual Buckets (Перебалансировка)

```mermaid
graph TD
    subgraph "Virtual Buckets"
        VB1[Bucket 0-99]
        VB2[Bucket 100-199]
        VB3[Bucket 200-299]
        VB4[Bucket 300-399]
        VB5[Bucket 400-511]
    end
    
    VB1 --> S1[Server 1]
    VB2 --> S1
    VB3 --> S2[Server 2]
    VB4 --> S2
    VB5 --> S3[Server 3]
    
    Note[При добавлении Server 4:<br/>перемещаем Bucket 400-511 → Server 4<br/>Минимальное перемещение данных]
```

---

## 10.4 Routing запросов

```mermaid
graph TD
    subgraph "Client-Side Routing"
        C1[Client<br/>знает маппинг шардов] -->|hash(key)| S1a[Shard 1]
        C1 -->|hash(key)| S2a[Shard 2]
    end
    
    subgraph "Proxy Routing"
        C2[Client] --> P[Proxy<br/>Vitess / ProxySQL]
        P --> S1b[Shard 1]
        P --> S2b[Shard 2]
    end
    
    subgraph "Coordinator Routing"
        C3[Client] --> Any[Любой узел]
        Any -->|перенаправляет| S1c[Shard с данными]
    end
```

| Подход | Плюсы | Минусы |
|--------|-------|--------|
| **Client-side** | Нет лишнего hop | Клиент усложняется, обновление маппинга |
| **Proxy** | Прозрачно для клиента | +1 hop, proxy — bottleneck |
| **Coordinator** | Гибко (Cassandra) | Координатор может перегрузиться |

---

[⬅ Репликация](09-replication.md) | [Далее: CAP, CDN, CDC ➡](11-cap-cdn-cdc.md)

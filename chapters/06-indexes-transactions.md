# Глава 6. Индексы и транзакции

---

## 6.1 Типы индексов

```mermaid
graph TD
    Index[Нужен индекс для...]
    Index -->|Диапазон, сортировка<br/>WHERE price BETWEEN 10 AND 50| BTree[B-Tree ✅<br/>По умолчанию]
    Index -->|Точное совпадение<br/>WHERE id = 42| Hash[Hash Index]
    Index -->|Малая кардинальность<br/>WHERE status IN| Bitmap[Bitmap Index]
    Index -->|Геоданные<br/>ST_Distance| Spatial[GiST / R-Tree]
    Index -->|Полнотекстовый поиск<br/>JSONB, массивы| GIN[GIN Index]
    Index -->|Огромная таблица<br/>данные упорядочены| BRIN[BRIN Index]
```

### B-Tree — универсальный индекс

```
                    [30, 60]
                   /    |    \
            [10, 20]  [40, 50]  [70, 80, 90]
            /  |  \   /  |  \   /  |  |   \
          [1] [15] [25] [35] [45] [55] [65] [75] [85] [95]
```

- Поддерживает: `=`, `<`, `>`, `BETWEEN`, `LIKE 'prefix%'`, `ORDER BY`
- Сложность: O(log n)
- **Самый используемый** тип индекса

### Важные концепции индексов

```mermaid
graph LR
    subgraph "Кластерный индекс"
        CI[Данные физически<br/>упорядочены по индексу<br/>InnoDB Primary Key]
        CI -->|Только 1 на таблицу| T1[Быстрый range scan]
    end
    
    subgraph "Некластерный индекс"
        NCI[Отдельная структура<br/>с указателями на строки]
        NCI -->|Много на таблицу| T2[Нужен lookup в таблицу]
    end
    
    subgraph "Covering Index"
        COV[Индекс содержит<br/>ВСЕ колонки запроса]
        COV --> T3[Index-only scan<br/>Не трогаем таблицу!]
    end
```

```sql
-- Покрывающий индекс
CREATE INDEX idx_covering ON orders (user_id, status, created_at);

-- Этот запрос не обращается к таблице вообще (index-only scan):
SELECT status, created_at FROM orders WHERE user_id = 42;

-- Функциональный индекс
CREATE INDEX idx_email_lower ON users (LOWER(email));
-- Теперь работает: WHERE LOWER(email) = 'alice@example.com'

-- Частичный индекс (PostgreSQL)
CREATE INDEX idx_active_users ON users (email) WHERE active = true;
-- Индексирует только активных пользователей
```

| Тип | Поддерживает | Когда использовать |
|-----|-------------|-------------------|
| **B-Tree** | `=`, `<`, `>`, `BETWEEN`, `ORDER BY` | По умолчанию для большинства случаев |
| **Hash** | Только `=` | Точные совпадения (id = X) |
| **Bitmap** | `=`, `IN`, AND/OR | Малая кардинальность (статус, пол) |
| **GiST** | Содержит, пересекает, ближайший | Геоданные, диапазоны |
| **GIN** | Содержит элемент, @>, полнотекст | JSONB, массивы, tsvector |
| **BRIN** | `<`, `>`, `BETWEEN` | Огромные таблицы с естественным порядком |

**Селективность** = уникальные значения / общее кол-во строк. Высокая (close to 1.0) → индекс эффективен. Низкая → index scan может быть хуже sequential scan.

---

## 6.2 WAL (Write-Ahead Log)

```mermaid
sequenceDiagram
    participant Client
    participant WAL as WAL (disk)
    participant Buffer as Buffer Pool (RAM)
    participant Data as Data Files (disk)
    
    Client->>Buffer: 1. UPDATE row
    Buffer->>WAL: 2. Write WAL record (fsync)
    WAL-->>Client: 3. OK (commit!)
    
    Note over Buffer,Data: Позже (checkpoint)
    Buffer->>Data: 4. Flush dirty pages
    
    Note over WAL,Data: При сбое: replay WAL
```

- **Durability**: изменения сначала записываются в WAL, потом в файлы данных
- **Recovery**: при сбое — replay WAL для восстановления состояния
- **Основа** для репликации (логическая/физическая)

---

## 6.3 Уровни изоляции транзакций

```mermaid
graph LR
    RU[READ UNCOMMITTED<br/>❌ Dirty Read<br/>❌ Non-Repeatable<br/>❌ Phantom] -->|stricter| RC
    RC[READ COMMITTED<br/>✅ No Dirty Read<br/>❌ Non-Repeatable<br/>❌ Phantom] -->|stricter| RR
    RR[REPEATABLE READ<br/>✅ No Dirty Read<br/>✅ Repeatable<br/>❌ Phantom*] -->|stricter| S
    S[SERIALIZABLE<br/>✅ No Dirty Read<br/>✅ Repeatable<br/>✅ No Phantom]
    
    style RU fill:#ff6b6b
    style RC fill:#ffd43b
    style RR fill:#69db7c
    style S fill:#4dabf7
```

| Аномалия | Описание | Пример |
|----------|----------|--------|
| **Dirty Read** | Чтение незакоммиченных данных другой транзакции | T1 обновляет баланс, T2 читает, T1 откатывает |
| **Non-Repeatable Read** | Повторное чтение даёт другой результат | T1 читает баланс=100, T2 обновляет на 200 и коммитит, T1 читает снова=200 |
| **Phantom Read** | Появляются новые строки при повторном запросе | T1: SELECT WHERE age>20 → 5 строк, T2 INSERT, T1 повторяет → 6 строк |

> **PostgreSQL по умолчанию:** READ COMMITTED. **MySQL InnoDB:** REPEATABLE READ.

---

## 6.4 MVCC (Multi-Version Concurrency Control)

```mermaid
sequenceDiagram
    participant T1 as Transaction 1 (Read)
    participant DB as PostgreSQL
    participant T2 as Transaction 2 (Write)
    
    T1->>DB: BEGIN (snapshot at time=100)
    T2->>DB: BEGIN
    T2->>DB: UPDATE users SET name='Bob' WHERE id=1
    
    Note over T1,DB: T1 видит snapshot time=100<br/>(старое значение 'Alice')
    T1->>DB: SELECT name FROM users WHERE id=1
    DB-->>T1: 'Alice' ← snapshot!
    
    T2->>DB: COMMIT
    
    Note over T1,DB: T1 всё ещё видит snapshot time=100
    T1->>DB: SELECT name FROM users WHERE id=1
    DB-->>T1: 'Alice' ← всё ещё старый snapshot!
    T1->>DB: COMMIT
```

- Каждая строка хранит `xmin` (создавшая транзакция) и `xmax` (удалившая/обновившая)
- Читатели **не блокируют** писателей и наоборот
- Старые версии строк удаляются VACUUM-ом

---

## 6.5 2PL (Two-Phase Locking)

```mermaid
graph LR
    subgraph "Growing Phase"
        A1[Lock A] --> A2[Lock B] --> A3[Lock C]
    end
    subgraph "Shrinking Phase"
        B1[Unlock C] --> B2[Unlock B] --> B3[Unlock A]
    end
    A3 --> B1
```

- Гарантирует SERIALIZABLE
- Может приводить к **deadlock** (T1 ждёт lock T2, T2 ждёт lock T1)
- Deadlock detection: timeout-based или wait-for graph

---

[⬅ Базы данных](05-databases.md) | [Далее: Очереди сообщений ➡](07-message-queues.md)

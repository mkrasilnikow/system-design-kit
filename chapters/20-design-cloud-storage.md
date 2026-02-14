# Глава 20. Проектирование: облачное хранилище (Google Drive)

---

## 20.1 Уточнение требований

### Функциональные требования

| Функция | Описание |
|---------|----------|
| Upload / Download | Загрузка и скачивание файлов любого размера (до 10 GB) |
| Папки | Иерархическая структура каталогов |
| Синхронизация | Автоматическая синхронизация между устройствами |
| Совместный доступ | Шаринг файлов и папок с другими пользователями |
| Версионирование | Хранение истории изменений файла |
| Поиск | Поиск файлов по имени и содержимому |
| Корзина | Мягкое удаление с возможностью восстановления (30 дней) |

### Нефункциональные требования

- **DAU:** 10 миллионов активных пользователей в день
- **Доступность:** 99.99% (не более 52 минут простоя в год)
- **Консистентность:** strong consistency для метаданных
- **Durability:** не менее 99.999999999% (11 девяток) для данных
- **Latency:** upload confirmation < 2 секунды для файла 1 MB

### Расчёты (Envelope Estimation)

```
DAU:              10,000,000
Uploads/день:     2 файла на пользователя = 20,000,000 файлов/день
Uploads/sec:      20,000,000 / 86,400 ≈ 230 uploads/sec
Средний файл:     500 KB
Трафик/день:      230 × 500 KB = 115 MB/sec ≈ 10 TB/day
Хранение/год:     10 TB × 365 = 3.65 PB/year (без dedup)
С dedup (≈40%):   ~2.2 PB/year
Метаданные:       ~500 bytes/файл × 20M = 10 GB/day
```

---

## 20.2 API Design

### Upload API

```
# Simple upload (файлы до 5 MB)
POST /api/v1/files/upload
Headers: Authorization: Bearer <token>
         Content-Type: multipart/form-data
Body: file=<binary>, parentFolderId=<id>, name=<string>
Response: { fileId, name, size, version, createdAt }

# Resumable upload (файлы > 5 MB)
# Шаг 1: инициализация
POST /api/v1/files/upload/resumable
Body: { name, size, parentFolderId, mimeType }
Response: { uploadUrl, uploadId }

# Шаг 2: загрузка чанков
PUT /api/v1/files/upload/resumable/{uploadId}
Headers: Content-Range: bytes 0-4194303/16777216
Body: <binary chunk>
Response: { bytesReceived, status: "incomplete" | "complete" }
```

### Download API

```
# Скачивание файла
GET /api/v1/files/{fileId}/download
Headers: Authorization: Bearer <token>
         Range: bytes=0-4194303  (поддержка partial download)
Response: 200 OK | 206 Partial Content + binary

# Скачивание конкретной версии
GET /api/v1/files/{fileId}/versions/{versionId}/download
```

### Sync API

```
# Получение изменений (delta sync)
GET /api/v1/sync/changes?cursor={cursor}&limit=500
Response: {
  changes: [
    { fileId, action: "created"|"modified"|"deleted", version, timestamp },
    ...
  ],
  nextCursor: "abc123",
  hasMore: false
}

# Long polling для ожидания новых изменений
GET /api/v1/sync/listen?cursor={cursor}&timeout=60
Response: { changes: [...] }  // или пустой массив по таймауту
```

### Sharing API

```
# Предоставление доступа
POST /api/v1/files/{fileId}/share
Body: { email: "user@example.com", role: "viewer"|"editor"|"owner" }

# Создание публичной ссылки
POST /api/v1/files/{fileId}/share/link
Body: { role: "viewer", expiresAt: "2025-12-31T00:00:00Z" }
Response: { shareLink: "https://drive.example.com/s/abc123xyz" }

# Список доступов
GET /api/v1/files/{fileId}/permissions
```

---

## 20.3 Детальная архитектура

```mermaid
graph TD
    Client[Desktop / Mobile Client] --> LB[Load Balancer]
    LB --> GW[API Gateway<br/>Rate Limit, Auth]

    GW --> Meta[Metadata Service]
    GW --> Block[Block Service]
    GW --> Sharing[Sharing Service]
    GW --> Search[Search Service<br/>Elasticsearch]

    Block --> ChunkSvc[Chunk Service<br/>Split + Hash]
    ChunkSvc --> Dedup{Блок уже<br/>существует?}
    Dedup -->|Нет| S3[(Object Storage S3<br/>File Blocks)]
    Dedup -->|Да| Skip[Пропустить загрузку]

    Meta --> MetaDB[(PostgreSQL<br/>metadata, versions)]
    Meta --> Cache[(Redis Cache<br/>hot metadata)]

    Meta -->|file changed| Kafka[Kafka]
    Kafka --> Sync[Sync Service]
    Sync -->|WebSocket / Long Poll| Client2[Other Devices]

    Kafka --> IndexWorker[Index Worker]
    IndexWorker --> ES[(Elasticsearch)]

    Sharing --> ShareDB[(PostgreSQL<br/>permissions)]
```

### Описание компонентов

| Компонент | Ответственность | Хранилище |
|-----------|----------------|-----------|
| **API Gateway** | Аутентификация, rate limiting, маршрутизация | — |
| **Metadata Service** | CRUD для файлов, папок, версий | PostgreSQL + Redis |
| **Block Service** | Приём чанков, дедупликация, S3 upload | S3 |
| **Chunk Service** | Разбиение файла на блоки, вычисление хэшей | In-memory |
| **Sync Service** | Уведомление устройств об изменениях | Kafka + WebSocket |
| **Sharing Service** | ACL, приглашения, публичные ссылки | PostgreSQL |
| **Search Service** | Полнотекстовый поиск по именам и содержимому | Elasticsearch |

---

## 20.4 Chunking и Deduplication

### Зачем разбивать файл на блоки?

1. **Resumable upload** — при обрыве сети загружаем только оставшиеся блоки
2. **Deduplication** — одинаковые блоки хранятся один раз
3. **Delta sync** — при изменении файла загружаются только изменённые блоки
4. **Параллельная загрузка** — несколько блоков загружаются одновременно
5. **Параллельное скачивание** — клиент собирает файл из нескольких потоков

### Процесс chunking

```mermaid
graph LR
    File["report.pdf<br/>16 MB"] --> Chunker[Chunker<br/>4 MB blocks]
    Chunker --> B1["Block 1<br/>sha256: a1b2c3...<br/>4 MB"]
    Chunker --> B2["Block 2<br/>sha256: d4e5f6...<br/>4 MB"]
    Chunker --> B3["Block 3<br/>sha256: 78a9b0...<br/>4 MB"]
    Chunker --> B4["Block 4<br/>sha256: c1d2e3...<br/>4 MB"]

    B1 -->|"new"| S3[(S3)]
    B2 -->|"exists, skip"| Skip[Dedup: skip]
    B3 -->|"new"| S3
    B4 -->|"new"| S3
```

### Размер блока

| Размер | Плюсы | Минусы |
|--------|-------|--------|
| **1 MB** | Мелкий delta sync, хорошая dedup | Много метаданных, много S3 объектов |
| **4 MB** | Хороший баланс (выбор Dropbox) | — |
| **8 MB** | Меньше метаданных | Грубый delta sync |
| **64 MB** | Минимум overhead | Плохая dedup, большие retransmit |

**Оптимальный выбор:** 4 MB — баланс между dedup-эффективностью и количеством метаданных.

### Идентификация блоков: SHA-256

```java
public String computeBlockHash(byte[] blockData) {
    MessageDigest digest = MessageDigest.getInstance("SHA-256");
    byte[] hash = digest.digest(blockData);
    return HexFormat.of().formatHex(hash);  // "a1b2c3d4e5..."
}
```

SHA-256 выбран потому что:
- Криптографически стойкий (коллизии практически невозможны)
- Быстрый для вычисления (hardware acceleration на современных CPU)
- 256 бит — достаточно для уникальной идентификации в масштабе эксабайтов

### Fixed-size vs Content-Defined Chunking

**Fixed-size chunking (простой подход):**
```
Файл: [0..4MB] [4MB..8MB] [8MB..12MB] [12MB..16MB]
```
Проблема: вставка 1 байта в начало сдвигает все границы — все блоки меняются.

**Content-Defined Chunking (Rabin fingerprint):**
```
Скользящее окно по файлу:
  if hash(window) mod D == 0 → граница блока

D определяет средний размер блока:
  D = 4096 → средний блок ~4 KB
  D = 4194304 → средний блок ~4 MB
```

Rabin fingerprint — скользящий хэш, который при вставке/удалении данных сдвигает только одну границу. Это даёт значительно лучшую dedup-эффективность для часто редактируемых файлов.

```java
public class RabinChunker {
    private static final long MOD = (1L << 31) - 1;  // Mersenne prime
    private static final long BASE = 257;
    private static final long MASK = (1L << 22) - 1;  // avg chunk ~4MB

    public List<byte[]> chunk(byte[] data) {
        List<byte[]> chunks = new ArrayList<>();
        int start = 0;
        long hash = 0;

        for (int i = 0; i < data.length; i++) {
            hash = ((hash * BASE) + data[i]) % MOD;

            if ((hash & MASK) == 0 || (i - start) >= MAX_CHUNK_SIZE) {
                chunks.add(Arrays.copyOfRange(data, start, i + 1));
                start = i + 1;
                hash = 0;
            }
        }
        if (start < data.length) {
            chunks.add(Arrays.copyOfRange(data, start, data.length));
        }
        return chunks;
    }
}
```

### Deduplication

```mermaid
graph TD
    Upload["Пользователь A<br/>загружает report.pdf"] --> Hash["Вычислить SHA-256<br/>для каждого блока"]
    Hash --> Check{"Блок уже в S3?"}
    Check -->|"Нет"| Store["Загрузить в S3<br/>Записать в block_index"]
    Check -->|"Да"| Ref["Добавить ссылку<br/>(reference count++)"]

    Upload2["Пользователь B<br/>загружает report.pdf"] --> Hash2["SHA-256"]
    Hash2 --> Check2{"Блок уже в S3?"}
    Check2 -->|"Да (от User A)"| Ref2["reference count++<br/>0 байт загружено!"]
```

**Cross-user dedup:** один физический блок хранится в S3 единожды, даже если его загрузили 10,000 пользователей. В block_index хранится reference count.

**Экономия на практике:**
- Корпоративные среды: 40-60% dedup ratio (общие шаблоны, документы)
- Фото: 10-20% (уникальный контент)
- Исходный код + зависимости: 50-70% (node_modules, .jar)

---

## 20.5 Sync Service

### Обнаружение изменений

**На клиенте (Desktop):**
- File System Watcher (inotify на Linux, FSEvents на macOS, ReadDirectoryChangesW на Windows)
- Периодический scan (fallback, каждые 60 секунд)

**На сервере:**
- Каждое изменение метаданных записывается в Kafka
- Sync Service потребляет события и уведомляет подключённые устройства

### Sync протокол

```mermaid
sequenceDiagram
    participant Device1 as Desktop
    participant API as API Gateway
    participant Sync as Sync Service
    participant Kafka
    participant Device2 as Mobile
    participant Device3 as Laptop

    Device1->>API: File changed: upload blocks [A, B*, C, D]
    API->>API: Upload only changed block B*
    API->>API: Update metadata: version++
    API->>Kafka: FileChanged event

    Kafka->>Sync: FileChanged event

    Note over Device2,Device3: Long Polling / WebSocket
    Sync->>Device2: Notification: file updated
    Sync->>Device3: Notification: file updated

    Device2->>API: GET /sync/changes?cursor=...
    API-->>Device2: Changed blocks: [B*]
    Device2->>Device2: Download B*, reassemble file

    Device3->>API: GET /sync/changes?cursor=...
    API-->>Device3: Changed blocks: [B*]
    Device3->>Device3: Download B*, reassemble file
```

### Long Polling vs WebSocket

| Критерий | Long Polling | WebSocket |
|----------|-------------|-----------|
| Latency | Хорошая (< 1s) | Отличная (< 100ms) |
| Серверные ресурсы | Средние (держим соединение) | Высокие (persistent connection) |
| Через NAT/Proxy | Работает везде | Может блокироваться |
| Реализация | Простая | Сложнее |
| **Выбор для Drive** | **Основной** (Dropbox использует) | Для real-time collaboration |

### Обнаружение и разрешение конфликтов

Конфликт возникает, когда два устройства изменяют один файл offline или одновременно.

```mermaid
graph TD
    V1["Version 1<br/>Blocks: A, B, C"] --> Edit1["Desktop: edit B → B'"]
    V1 --> Edit2["Mobile: edit B → B''"]
    Edit1 --> Upload1["Upload B' → Version 2"]
    Edit2 --> Upload2["Upload B'' → Conflict!"]

    Upload2 --> Strategy{Стратегия?}
    Strategy -->|"Last-Writer-Wins"| LWW["Version 2 = B'<br/>(проигравшая правка потеряна)"]
    Strategy -->|"Conflict Copy"| CC["Version 2 = B'<br/>+ report (conflict).pdf = B''"]
    Strategy -->|"CRDT Merge"| CRDT["Автоматическое слияние<br/>(для документов)"]
```

**Стратегии разрешения:**

1. **Last-Writer-Wins (LWW):** простая, но теряет данные. Используется для бинарных файлов.
2. **Conflict Copy (Dropbox):** создаётся копия «файл (conflict copy).ext». Пользователь решает вручную.
3. **Operational Transform / CRDT:** для документов (Google Docs). Автоматическое слияние правок.

**Выбор:** Conflict Copy — безопасно, пользователь не теряет данные.

### Delta Sync (загрузка только изменённых блоков)

```
Файл v1: [Block_A] [Block_B] [Block_C] [Block_D]
Файл v2: [Block_A] [Block_B'] [Block_C] [Block_D]
                     ^^^^^^^^
                     Изменён только B

Upload: только Block_B' (4 MB вместо 16 MB)
Bandwidth saving: 75%
```

Для текстовых файлов и документов можно передавать rsync-style дельту внутри блока, экономя ещё больше.

---

## 20.6 Versioning

### Цепочка версий

```mermaid
graph LR
    V1["Version 1<br/>Blocks: A, B, C<br/>2024-01-15"] -->|"edit"| V2["Version 2<br/>Blocks: A, B', C<br/>2024-01-16"]
    V2 -->|"edit"| V3["Version 3<br/>Blocks: A, B', C'<br/>2024-01-17"]
    V3 -->|"edit"| V4["Version 4<br/>Blocks: A', B', C'<br/>2024-01-20"]

    style V4 fill:#4CAF50,color:white
```

**Ключевой принцип:** блоки переиспользуются между версиями. Если Block A не изменился, все версии ссылаются на один и тот же физический блок в S3.

### Хранение версий (экономия)

```
Version 1: [A] [B] [C]     → хранится: A, B, C     (3 блока)
Version 2: [A] [B'] [C]    → хранится: B'           (1 новый блок)
Version 3: [A] [B'] [C']   → хранится: C'           (1 новый блок)

Без dedup: 9 блоков × 4 MB = 36 MB
С dedup:   5 уникальных блоков × 4 MB = 20 MB
Экономия: 44%
```

### Retention Policy

| Политика | Описание |
|----------|----------|
| **Бесплатный план** | Хранить 30 последних версий или 30 дней |
| **Business план** | Хранить все версии за 180 дней |
| **Compliance** | Хранить навсегда (WORM — Write Once Read Many) |

### Garbage Collection

```mermaid
graph TD
    GC["Garbage Collector<br/>(cron: ежедневно)"] --> Scan["Сканировать block_index"]
    Scan --> Check{"reference_count == 0?"}
    Check -->|"Да"| Grace["Ожидание grace period<br/>(72 часа)"]
    Grace --> Delete["DELETE из S3"]
    Check -->|"Нет"| Keep["Оставить"]
```

**Reference counting:**
- Каждый блок имеет `reference_count` — сколько файловых версий на него ссылаются
- При удалении версии: `reference_count--` для каждого её блока
- При `reference_count == 0`: блок помечается для удаления
- Grace period 72 часа: защита от race condition при параллельных операциях

---

## 20.7 Sharing and Permissions

### ACL-модель

```mermaid
graph TD
    Owner["Owner<br/>(полный контроль)"] --> Editor["Editor<br/>(чтение + запись)"]
    Editor --> Viewer["Viewer<br/>(только чтение)"]

    File["report.pdf"] --> P1["alice@: owner"]
    File --> P2["bob@: editor"]
    File --> P3["team@company: viewer"]
    File --> P4["link: viewer (public)"]
```

### Наследование прав (Permission Propagation)

```
/Projects (alice: owner, bob: editor)
  /Projects/Q1 (наследует: alice: owner, bob: editor)
    /Projects/Q1/report.pdf (наследует + carol: viewer)
```

При шаринге папки все вложенные файлы и подпапки наследуют права. Явные права на вложенный объект переопределяют унаследованные.

### Share by Link

```java
public class ShareLink {
    String linkId;         // случайный UUID (base62 encoded)
    String fileId;
    String role;           // "viewer" | "editor"
    Instant expiresAt;     // null = бессрочная
    String password;       // optional, bcrypt hash
    boolean allowDownload; // можно ли скачивать
}
```

URL вида: `https://drive.example.com/s/3kTx9vBmQ2`

Проверка при обращении:
1. Декодировать linkId → найти ShareLink
2. Проверить expiresAt
3. Проверить password (если установлен)
4. Применить role (viewer / editor)

---

## 20.8 Data Model

### PostgreSQL: файлы и папки

```sql
-- Файлы
CREATE TABLE files (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    owner_id    BIGINT NOT NULL REFERENCES users(id),
    parent_id   BIGINT REFERENCES folders(id),
    size_bytes  BIGINT NOT NULL,
    mime_type   VARCHAR(128),
    is_trashed  BOOLEAN DEFAULT FALSE,
    trashed_at  TIMESTAMP,
    created_at  TIMESTAMP DEFAULT NOW(),
    updated_at  TIMESTAMP DEFAULT NOW()
);

-- Папки
CREATE TABLE folders (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    owner_id    BIGINT NOT NULL REFERENCES users(id),
    parent_id   BIGINT REFERENCES folders(id),  -- NULL = root
    created_at  TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_folders_parent ON folders(parent_id);
CREATE INDEX idx_files_parent ON files(parent_id);
CREATE INDEX idx_files_owner ON files(owner_id);
```

### PostgreSQL: блоки и версии

```sql
-- Блоки (физические данные в S3)
CREATE TABLE blocks (
    hash            CHAR(64) PRIMARY KEY,  -- SHA-256
    size_bytes      INTEGER NOT NULL,
    s3_key          VARCHAR(512) NOT NULL,
    reference_count INTEGER DEFAULT 1,
    created_at      TIMESTAMP DEFAULT NOW()
);

-- Связь файл-версия-блоки
CREATE TABLE file_versions (
    id          BIGSERIAL PRIMARY KEY,
    file_id     BIGINT NOT NULL REFERENCES files(id),
    version_num INTEGER NOT NULL,
    size_bytes  BIGINT NOT NULL,
    created_at  TIMESTAMP DEFAULT NOW(),
    created_by  BIGINT REFERENCES users(id),
    UNIQUE(file_id, version_num)
);

CREATE TABLE version_blocks (
    version_id  BIGINT NOT NULL REFERENCES file_versions(id),
    block_hash  CHAR(64) NOT NULL REFERENCES blocks(hash),
    block_order INTEGER NOT NULL,  -- порядок блока в файле
    PRIMARY KEY (version_id, block_order)
);
```

### PostgreSQL: права доступа

```sql
CREATE TABLE permissions (
    id          BIGSERIAL PRIMARY KEY,
    resource_id BIGINT NOT NULL,            -- file_id или folder_id
    resource_type VARCHAR(10) NOT NULL,     -- 'file' | 'folder'
    grantee_id  BIGINT REFERENCES users(id), -- NULL для ссылок
    role        VARCHAR(10) NOT NULL,       -- 'owner' | 'editor' | 'viewer'
    share_link  VARCHAR(64) UNIQUE,         -- для публичных ссылок
    password    VARCHAR(256),               -- bcrypt hash
    expires_at  TIMESTAMP,
    created_at  TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_perm_resource ON permissions(resource_type, resource_id);
CREATE INDEX idx_perm_grantee ON permissions(grantee_id);
CREATE INDEX idx_perm_link ON permissions(share_link) WHERE share_link IS NOT NULL;
```

### S3 структура

```
s3://drive-blocks/
  ├── a1/b2/a1b2c3d4e5f6...  (SHA-256 prefix для distribution)
  ├── d4/e5/d4e5f6789abc...
  └── ...

Naming convention: first 2 chars / next 2 chars / full hash
Это обеспечивает равномерное распределение по S3 партициям.
```

### Redis: sync sessions и кэш

```
# Активные sync-сессии
sync:user:{userId}:cursor → "2024-01-20T15:30:00Z"
sync:user:{userId}:devices → Set<deviceId>

# Кэш горячих метаданных
file:meta:{fileId} → JSON { name, size, version, parentId }
TTL: 5 минут

# Кэш дерева папок
folder:tree:{userId}:{folderId} → JSON [children]
TTL: 2 минуты
```

---

## 20.9 Масштабирование и отказоустойчивость

### Object Storage (S3)

- **Durability:** 99.999999999% (11 девяток) — потеря 1 объекта из 100 миллиардов за год
- **Availability:** 99.99%
- **Репликация:** данные реплицируются минимум в 3 AZ (Availability Zones)
- **Versioning:** S3 native versioning как дополнительная защита

### Metadata (PostgreSQL)

```mermaid
graph TD
    Write[Write запросы] --> Primary["Primary<br/>PostgreSQL"]
    Primary -->|"streaming replication"| R1["Read Replica 1"]
    Primary -->|"streaming replication"| R2["Read Replica 2"]
    Primary -->|"streaming replication"| R3["Read Replica 3"]

    Read[Read запросы] --> PgPool["PgPool / ProxySQL"]
    PgPool --> R1
    PgPool --> R2
    PgPool --> R3

    Primary -->|"WAL archiving"| Backup["S3 WAL Archive<br/>Point-in-time recovery"]
```

- **Шардирование:** по `owner_id` (каждый пользователь на одном шарде)
- **Read replicas:** 3+ реплики для read-heavy нагрузки
- **Backup:** WAL streaming + daily base backup + PITR

### Клиентская офлайн-работа

```
1. Клиент хранит локальную SQLite БД с метаданными
2. При офлайн-режиме изменения записываются в локальный журнал
3. При восстановлении сети:
   a. Клиент отправляет накопленные изменения
   b. Сервер отдаёт изменения, произошедшие за время офлайн
   c. Конфликты разрешаются по стратегии Conflict Copy
```

### Rate Limiting

```
Лимиты per user:
  - Upload: 100 запросов/минуту
  - Download: 200 запросов/минуту
  - API calls: 1000 запросов/минуту
  - Upload bandwidth: 100 MB/sec

Лимиты per file:
  - Max file size: 10 GB
  - Max versions per file: 100 (free), unlimited (business)
```

### CDN для скачивания

Для часто запрашиваемых файлов (shared publicly) можно использовать CDN:
- Пользователь запрашивает файл
- API Gateway генерирует signed URL с TTL 15 минут
- Клиент скачивает напрямую с CDN/S3 (bypass API Gateway)

---

## 20.10 Примеры из практики

### Dropbox

- **Magic Pocket:** собственное объектное хранилище (мигрировали с S3 в 2016)
- **Block-level sync:** пионеры chunking + delta sync подхода
- **Размер блока:** 4 MB
- **Smart Sync:** файлы отображаются в FS, но загружаются по требованию (cloud-only)
- **Edgestore:** внутренняя метадата-система на MySQL
- **500 петабайт** данных (2023)

### Google Drive

- **Colossus:** распределённая файловая система Google (наследник GFS)
- **Real-time collaboration:** Google Docs использует OT (Operational Transform)
- **Spanner:** глобально распределённая БД для метаданных
- **2+ миллиарда** пользователей

### OneDrive (Microsoft)

- **Azure Blob Storage:** backend для хранения
- **Differential Sync:** для Office-документов передаются только дельты
- **Known Folder Move:** автоматическое перенаправление Desktop/Documents в облако
- **Files On-Demand:** аналог Dropbox Smart Sync

### Общие паттерны

| Паттерн | Dropbox | Google Drive | OneDrive |
|---------|---------|-------------|----------|
| Chunking | 4 MB fixed | Variable | Variable |
| Dedup | Cross-user | Per-user | Per-user |
| Sync | Long polling | WebSocket | WebSocket |
| Конфликты | Conflict copy | Auto-merge (Docs) | Conflict copy |
| Offline | SQLite journal | Chrome cache | SQLite journal |

---

[⬅ Booking](19-design-booking.md) | [Далее: Такси ➡](21-design-ride-hailing.md)

# Глава 20. Проектирование: облачное хранилище (Google Drive)

---

## 20.1 Требования

**Функциональные:** upload/download, синхронизация, совместный доступ, версии.
**Нефункциональные:** DAU 10M, 230 uploads/s, 10 TB/day, 3.65 PB/year.

## 20.2 Архитектура

```mermaid
graph TD
    Client[Desktop / Mobile Client] --> GW[API Gateway]
    GW --> Meta[Metadata Service<br/>PostgreSQL]
    GW --> Block[Block Service]
    
    Block --> S3[(Object Storage S3<br/>File Blocks)]
    Block -->|"hash dedup"| S3
    
    Meta --> MetaDB[(PostgreSQL<br/>file metadata, versions)]
    
    Meta -->|file changed| Kafka[Kafka]
    Kafka --> Sync[Sync Service]
    Sync -->|WebSocket / Long Poll| Client2[Other Devices]
    
    GW --> Sharing[Sharing Service<br/>ACL, permissions]
```

## 20.3 Chunking (Разбиение на блоки)

```mermaid
graph LR
    File["report.pdf<br/>16 MB"] --> Chunker[Chunker]
    Chunker --> B1["Block 1<br/>sha256: a1b2...<br/>4 MB"]
    Chunker --> B2["Block 2<br/>sha256: c3d4...<br/>4 MB"]
    Chunker --> B3["Block 3<br/>sha256: e5f6...<br/>4 MB"]
    Chunker --> B4["Block 4<br/>sha256: g7h8...<br/>4 MB"]
    
    B1 --> S3[(S3)]
    B2 --> S3
    B3 --> S3
    B4 --> S3
```

**Преимущества:**
- При изменении файла загружаются **только изменённые блоки**
- **Deduplication:** если блок с таким SHA-256 уже есть — не загружаем
- **Параллельная загрузка** нескольких блоков

## 20.4 Синхронизация

```mermaid
sequenceDiagram
    participant Device1 as Desktop
    participant Server
    participant Device2 as Mobile

    Device1->>Server: File changed: blocks [A, B*, C, D]<br/>(B modified)
    Server->>Server: Upload only block B*
    Server->>Server: Update metadata: version++
    Server->>Device2: Notification: file updated
    Device2->>Server: GET changed blocks
    Server-->>Device2: Block B* (only changed!)
    Device2->>Device2: Reassemble file locally
```

**Конфликты:** два устройства изменили один файл → создаются две версии → пользователь решает.

## 20.5 Версионирование

```mermaid
graph TD
    V1["Version 1<br/>Blocks: A, B, C"] -->|"edit"| V2["Version 2<br/>Blocks: A, B', C"]
    V2 -->|"edit"| V3["Version 3<br/>Blocks: A, B', C'"]
    
    Note["Блоки A — переиспользуются<br/>Хранятся только УНИКАЛЬНЫЕ блоки"]
```

Garbage Collector: удаляет осиротевшие блоки (на которые нет ссылок ни из одной версии).

---

[⬅ Booking](19-design-booking.md) | [Далее: Такси ➡](21-design-ride-hailing.md)

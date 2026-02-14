# 📘 System Design — Полный учебник для подготовки к собеседованию

> Учебник по проектированию высоконагруженных систем с примерами на Java/Spring Boot.  
> Составлено на основе программы курса доступной в свободном доступе по адресу: [balun.courses/courses/system_design](https://balun.courses/courses/system_design).  
> Сгенерирован Claude Code, без использования контента курса. 
---

## 📑 Содержание

### Часть I — Основы
| # | Тема | Описание |
|---|------|----------|
| 1 | [Свойства информационных систем](chapters/01-system-properties.md) | Scalability, Availability, Reliability, Performance, Consistency |
| 2 | [Кэширование](chapters/02-caching.md) | Eviction policies, invalidation, thundering herd, cache-aside/through/behind |
| 3 | [Проектирование API](chapters/03-api-design.md) | REST, gRPC, GraphQL, Polling, WebSocket, SSE, идемпотентность |
| 4 | [Observability](chapters/04-observability.md) | Метрики, логи, трейсы, алертинг, continuous profiling |

### Часть II — Хранение данных
| # | Тема | Описание |
|---|------|----------|
| 5 | [Виды баз данных](chapters/05-databases.md) | RDBMS, Document, Key-Value, Time Series, Columnar, Wide-Column, Object Storage |
| 6 | [Индексы и транзакции](chapters/06-indexes-transactions.md) | B-Tree, Hash, Bitmap, MVCC, 2PL, уровни изоляции, WAL |
| 7 | [Очереди сообщений](chapters/07-message-queues.md) | Kafka vs RabbitMQ, гарантии доставки, data retention |
| 8 | [Паттерны хранения и поставки данных](chapters/08-data-patterns.md) | Сжатие, охлаждение, batch writes, materialized views |

### Часть III — Распределённые системы
| # | Тема | Описание |
|---|------|----------|
| 9 | [Репликация](chapters/09-replication.md) | Sync/Async, Single/Multi-Leader, Leaderless, failover, split brain |
| 10 | [Партиционирование и шардирование](chapters/10-partitioning-sharding.md) | Range/Hash/Directory, consistent hashing, rendezvous hashing, routing |
| 11 | [CAP, PACELC, CDN, CDC](chapters/11-cap-cdn-cdc.md) | Теоремы, Content Delivery Network, Change Data Capture, бэкапы |

### Часть IV — Архитектура и паттерны
| # | Тема | Описание |
|---|------|----------|
| 12 | [Архитектура систем](chapters/12-architecture.md) | Монолит, SOA, Микросервисы, Client-Server, P2P |
| 13 | [Паттерны развёртывания](chapters/13-deployment-patterns.md) | Rolling, Blue-Green, Canary deployment |
| 14 | [Событийная архитектура и консенсус](chapters/14-event-driven-consensus.md) | Event notification/state transfer/collaboration, SAGA, 2PC, 3PC |
| 15 | [Асинхронные паттерны](chapters/15-async-patterns.md) | Point-to-Point, Pub/Sub, Request-Response, DLQ, delayed tasks |
| 16 | [Паттерны отказоустойчивости](chapters/16-fault-tolerance.md) | Circuit Breaker, Retry, Rate Limiting, Bulkhead, Backpressure и др. |

### Часть V — Проектирование реальных систем
| # | Тема | Описание |
|---|------|----------|
| 17 | [Лента друзей (VK / Facebook)](chapters/17-design-newsfeed.md) | Push vs Pull, Fan-out, Ranking |
| 18 | [Мессенджер (WhatsApp)](chapters/18-design-messenger.md) | WebSocket, presence, delivery statuses |
| 19 | [Система бронирования (Booking)](chapters/19-design-booking.md) | Double-booking, optimistic locking, SAGA |
| 20 | [Облачное хранилище (Google Drive)](chapters/20-design-cloud-storage.md) | Chunking, sync, deduplication, versioning |
| 21 | [Сервис такси (Uber / Яндекс.Такси)](chapters/21-design-ride-hailing.md) | Geohash, matching, surge pricing, real-time tracking |
| 22 | [Платформа задач (LeetCode)](chapters/22-design-leetcode.md) | Sandboxed execution, judge system, leaderboard |

---

## 🎯 Как пользоваться

1. **Готовишься к собеседованию** — читай последовательно от главы 1 до 22
2. **Повторяешь конкретную тему** — переходи по ссылке в содержании
3. **Тренируешься на задачах** — начинай с глав 17–22 (проектирование)

## 🛠 Стек примеров

- **Java 17+** / **Spring Boot 3**
- **Redis** / **Kafka** / **PostgreSQL**
- **Resilience4j** / **Micrometer** / **Debezium**

## 📊 Схемы

Все архитектурные схемы выполнены в формате [Mermaid](https://mermaid.js.org/) и рендерятся прямо в GitHub.

---

*Составлено в 2025 году.*

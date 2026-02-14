# Глава 19. Проектирование: система бронирования (Booking)

---

## 19.1 Уточнение требований

### Функциональные требования

- **Поиск отелей**: по городу, датам, количеству гостей, фильтрам (цена, рейтинг, звёзды, удобства)
- **Проверка доступности**: отображение доступных номеров на выбранные даты
- **Бронирование**: выбор номера, заполнение данных гостя, подтверждение
- **Оплата**: интеграция с платёжными системами (Stripe, PayPal)
- **Отмена бронирования**: с refund согласно политике отмены
- **Отзывы**: оценки и текстовые отзывы от гостей
- **Управление отелем**: panel для владельцев (добавление номеров, цен, фотографий, описаний)

### Нефункциональные требования

- **DAU**: 5 миллионов активных пользователей
- **Read:Write ratio**: 100:1 (пользователи просматривают гораздо больше, чем бронируют)
- **ZERO double bookings**: абсолютно недопустимо забронировать занятый номер
- **Consistency**: strong consistency для операций бронирования
- **Availability**: 99.99% для поиска, 99.9% для бронирования (допустим кратковременный retry)
- **Latency**: поиск < 500ms, бронирование < 2s

### Расчёты нагрузки

```
DAU = 5M пользователей

--- Поиск ---
Среднее количество поисков на пользователя: 10/день
Search RPS = 5M × 10 / 86400 ≈ 580 RPS
Пиковая нагрузка (×3): ~1 740 RPS
Каждый поиск возвращает 20-50 результатов

--- Просмотр деталей отеля ---
Из 10 поисков пользователь кликает на 5 отелей
Detail View RPS = 5M × 5 / 86400 ≈ 290 RPS

--- Бронирование ---
Конверсия: ~1% пользователей бронирует
Bookings/day = 5M × 0.01 = 50K bookings/day
Booking RPS = 50K / 86400 ≈ 0.6 RPS (пиковая: ~5 RPS)

--- Хранилище ---
Отели в системе: 500K
Средн. номеров на отель: 50 → 25M номеров
Бронирований в год: 50K × 365 = 18M записей
Availability records: 25M номеров × 365 дней = 9B records/year

--- Bandwidth ---
Search results с фото: ~500KB per page
Search bandwidth: 1740 × 500KB = 870 MB/s пиковая
```

Ключевое наблюдение: система крайне read-heavy (search и browse) с редкими, но критичными writes (бронирование). Поиск допускает eventual consistency, но бронирование требует strong consistency и защиты от double booking.

---

## 19.2 API Design

### Search API

```
# Поиск отелей
GET /api/v1/search/hotels?city=moscow&check_in=2025-06-01&check_out=2025-06-05
    &guests=2&min_price=3000&max_price=15000&stars=4,5
    &amenities=wifi,pool&sort=price_asc&page=1&limit=20

Response: {
    "total": 342,
    "hotels": [
        {
            "id": "hotel-123",
            "name": "Grand Hotel Moscow",
            "stars": 5,
            "rating": 4.7,
            "review_count": 1243,
            "location": { "lat": 55.7558, "lon": 37.6173 },
            "address": "Тверская ул., 1",
            "thumbnail_url": "https://cdn.example.com/hotel-123/thumb.jpg",
            "min_price_per_night": 8500,
            "amenities": ["wifi", "pool", "spa", "parking"]
        },
        ...
    ],
    "filters": {
        "price_range": { "min": 2000, "max": 50000 },
        "available_stars": [3, 4, 5],
        "available_amenities": ["wifi", "pool", "spa", ...]
    }
}

# Детали отеля с доступными номерами
GET /api/v1/hotels/{hotel_id}?check_in=2025-06-01&check_out=2025-06-05&guests=2
Response: {
    "hotel": { ... },
    "rooms": [
        {
            "room_type_id": "room-type-1",
            "name": "Стандартный двухместный",
            "description": "...",
            "max_guests": 2,
            "photos": ["url1", "url2"],
            "price_per_night": 8500,
            "total_price": 34000,
            "available_count": 5,
            "cancellation_policy": "free_until_24h"
        },
        ...
    ]
}

# Autocomplete для городов/отелей
GET /api/v1/search/suggest?q=моск&type=city,hotel
Response: {
    "suggestions": [
        { "type": "city", "name": "Москва", "country": "Россия", "hotel_count": 4200 },
        { "type": "hotel", "name": "Moscow Marriott Grand Hotel", "city": "Москва" }
    ]
}
```

### Booking API

```
# Создание бронирования
POST /api/v1/bookings
Headers: Authorization: Bearer <token>
Body: {
    "hotel_id": "hotel-123",
    "room_type_id": "room-type-1",
    "check_in": "2025-06-01",
    "check_out": "2025-06-05",
    "guests": 2,
    "guest_info": {
        "first_name": "Иван",
        "last_name": "Петров",
        "email": "ivan@example.com",
        "phone": "+7-999-123-4567"
    },
    "payment_method_id": "pm-stripe-123",
    "idempotency_key": "uuid-client-generated"
}
Response: 201 Created
{
    "booking_id": "booking-789",
    "status": "confirmed",
    "confirmation_code": "ABC123XYZ",
    "total_price": 34000,
    "currency": "RUB",
    "check_in": "2025-06-01T14:00:00",
    "check_out": "2025-06-05T12:00:00"
}

# Отмена бронирования
POST /api/v1/bookings/{booking_id}/cancel
Body: { "reason": "change_of_plans" }
Response: {
    "booking_id": "booking-789",
    "status": "cancelled",
    "refund_amount": 34000,
    "refund_status": "processing"
}

# Мои бронирования
GET /api/v1/users/me/bookings?status=upcoming
```

### Hotel Management API

```
# Управление отелем (для владельцев)
POST /api/v1/management/hotels
PUT /api/v1/management/hotels/{hotel_id}
POST /api/v1/management/hotels/{hotel_id}/rooms
PUT /api/v1/management/hotels/{hotel_id}/rooms/{room_type_id}

# Управление доступностью и ценами
PUT /api/v1/management/hotels/{hotel_id}/rooms/{room_type_id}/availability
Body: {
    "dates": [
        { "date": "2025-06-01", "available": 10, "price": 8500 },
        { "date": "2025-06-02", "available": 10, "price": 9000 },
        ...
    ]
}

# Отзывы
POST /api/v1/hotels/{hotel_id}/reviews
Body: { "rating": 5, "title": "Отличный отель!", "text": "...", "booking_id": "booking-789" }
GET /api/v1/hotels/{hotel_id}/reviews?sort=recent&page=1
```

---

## 19.3 Детальная архитектура

```mermaid
graph TD
    Client[Web / Mobile Client] --> CDN[CDN<br/>Фото отелей]
    Client --> LB[Load Balancer]

    LB --> GW[API Gateway<br/>Auth, Rate Limit]

    GW --> SearchSvc[Search Service]
    GW --> HotelSvc[Hotel Service]
    GW --> BookSvc[Booking Service]
    GW --> PaySvc[Payment Service]
    GW --> ReviewSvc[Review Service]

    SearchSvc --> ES[(Elasticsearch<br/>Hotels Index)]
    SearchSvc --> SearchCache[(Redis<br/>Search Cache)]

    HotelSvc --> HotelDB[(PostgreSQL<br/>Hotels, Rooms)]
    HotelSvc --> S3[S3 + CDN<br/>Photos]
    HotelSvc -->|CDC / Debezium| ES

    BookSvc --> AvailDB[(PostgreSQL<br/>Availability<br/>Bookings)]
    BookSvc --> PaySvc
    BookSvc --> NotifySvc[Notification Service]

    PaySvc --> Stripe[Stripe / PayPal]

    BookSvc -->|events| Kafka[Kafka]
    Kafka --> NotifySvc
    Kafka --> AnalyticsSvc[Analytics]
    Kafka -->|sync availability| ES

    ReviewSvc --> ReviewDB[(PostgreSQL<br/>Reviews)]
```

### Search Service

Search Service отвечает за полнотекстовый и фасетный поиск отелей. Использует Elasticsearch для индексирования и поиска. Данные из PostgreSQL (Hotel Service) синхронизируются через CDC (Change Data Capture) -- Debezium считывает WAL PostgreSQL и публикует изменения в Kafka, откуда Search Service обновляет Elasticsearch. Подробнее -- в разделе 19.4.

### Hotel Service

Hotel Service управляет данными отелей: информация, фотографии, типы номеров, цены, удобства. Данные хранятся в PostgreSQL. Фотографии загружаются в S3 и раздаются через CDN. Hotel Service -- source of truth для всех данных отелей.

### Booking Service

Booking Service -- самый критичный компонент. Обрабатывает бронирования, проверяет доступность, предотвращает double booking, координирует с Payment Service. Работает с PostgreSQL (strong consistency, transactions, row-level locks). Подробнее -- в разделах 19.5 и 19.6.

### Payment Service

Payment Service интегрируется с платёжными провайдерами (Stripe, PayPal). Обрабатывает:
- Authorization (блокировка средств)
- Capture (списание)
- Refund (возврат при отмене)

Идемпотентность: каждый запрос к Payment Service содержит `idempotency_key`. Повторный запрос с тем же ключом вернёт результат первого вызова, а не создаст новый платёж.

### Notification Service

Потребляет события из Kafka (BookingConfirmed, BookingCancelled, PaymentReceived) и отправляет:
- Email-подтверждение бронирования
- SMS с confirmation code
- Push-уведомления о статусе

---

## 19.4 Search Service

### Elasticsearch Index Design

```json
{
    "mappings": {
        "properties": {
            "hotel_id":     { "type": "keyword" },
            "name":         { "type": "text", "analyzer": "russian",
                              "fields": { "keyword": { "type": "keyword" } } },
            "description":  { "type": "text", "analyzer": "russian" },
            "city":         { "type": "keyword" },
            "country":      { "type": "keyword" },
            "location":     { "type": "geo_point" },
            "stars":        { "type": "integer" },
            "rating":       { "type": "float" },
            "review_count": { "type": "integer" },
            "price_min":    { "type": "float" },
            "price_max":    { "type": "float" },
            "amenities":    { "type": "keyword" },
            "room_types": {
                "type": "nested",
                "properties": {
                    "room_type_id": { "type": "keyword" },
                    "name":         { "type": "text" },
                    "max_guests":   { "type": "integer" },
                    "price":        { "type": "float" }
                }
            },
            "photos":       { "type": "keyword", "index": false },
            "updated_at":   { "type": "date" }
        }
    }
}
```

### Geo-запросы

Elasticsearch поддерживает geo-запросы, что критично для Booking-системы:

```json
{
    "query": {
        "bool": {
            "must": [
                { "term": { "city": "moscow" } },
                { "range": { "price_min": { "gte": 3000, "lte": 15000 } } },
                { "terms": { "stars": [4, 5] } },
                { "terms": { "amenities": ["wifi", "pool"] } }
            ],
            "filter": [
                {
                    "geo_distance": {
                        "distance": "5km",
                        "location": { "lat": 55.7558, "lon": 37.6173 }
                    }
                }
            ]
        }
    },
    "sort": [
        { "price_min": "asc" },
        { "rating": "desc" }
    ],
    "aggs": {
        "price_histogram": {
            "histogram": { "field": "price_min", "interval": 1000 }
        },
        "stars_count": {
            "terms": { "field": "stars" }
        }
    }
}
```

### Autocomplete

Для autocomplete используется `search_as_you_type` или `completion` suggester в Elasticsearch:

```json
{
    "suggest": {
        "city_suggest": {
            "prefix": "моск",
            "completion": {
                "field": "name.suggest",
                "size": 5,
                "fuzzy": { "fuzziness": "AUTO" }
            }
        }
    }
}
```

### Ranking результатов поиска

По умолчанию результаты ранжируются по комбинации факторов:

```
Score = w1 × relevance + w2 × rating + w3 × review_count
      + w4 × price_competitiveness + w5 × conversion_rate + w6 × commission
```

- **relevance**: текстовая релевантность (BM25 score из Elasticsearch)
- **rating**: средний рейтинг отеля (нормализованный)
- **review_count**: количество отзывов (log scale)
- **price_competitiveness**: насколько цена конкурентна для данного сегмента
- **conversion_rate**: исторический CTR и booking rate
- **commission**: коммерческий фактор (отели с более высокой комиссией могут продвигаться)

### Синхронизация данных (CDC)

```mermaid
graph LR
    PG[(PostgreSQL<br/>Hotels)] -->|WAL| Debezium[Debezium<br/>CDC Connector]
    Debezium --> Kafka[Kafka<br/>hotel.changes topic]
    Kafka --> ESSync[ES Sync Service]
    ESSync --> ES[(Elasticsearch)]
```

Debezium читает Write-Ahead Log (WAL) PostgreSQL и публикует каждое изменение (INSERT, UPDATE, DELETE) в Kafka topic. ES Sync Service потребляет эти события и обновляет Elasticsearch-индекс. Задержка синхронизации обычно < 1 секунды.

Преимущества CDC перед dual-write (запись в PG и ES одновременно):
- Нет проблемы inconsistency (если одна запись прошла, а вторая -- нет)
- Нет влияния на latency основного write path
- Elasticsearch может отставать при нагрузке и догнать позже

---

## 19.5 Предотвращение двойного бронирования (CORE)

Это самая критичная часть системы. Двойное бронирование -- когда два пользователя одновременно бронируют один и тот же номер на одну и ту же дату -- абсолютно недопустимо. Рассмотрим проблему и четыре подхода к её решению.

### Проблема: Race Condition

```mermaid
sequenceDiagram
    participant User1
    participant User2
    participant BookingService
    participant DB

    par Одновременно
        User1->>BookingService: Book Room 101, Jan 15
        User2->>BookingService: Book Room 101, Jan 15
    end

    BookingService->>DB: SELECT available WHERE room=101 AND date='Jan 15'
    DB-->>BookingService: available=true
    BookingService->>DB: SELECT available WHERE room=101 AND date='Jan 15'
    DB-->>BookingService: available=true

    BookingService->>DB: UPDATE available=false (User 1)
    BookingService->>DB: UPDATE available=false (User 2)
    Note over DB: ⚠️ Оба забронировали!
```

Проблема в том, что между SELECT (проверка доступности) и UPDATE (бронирование) проходит время, за которое другая транзакция может выполнить тот же SELECT и получить тот же результат. Это классический TOCTOU (Time-of-Check to Time-of-Use) race condition.

### Подход 1: Pessimistic Lock (SELECT FOR UPDATE)

```sql
BEGIN;
SELECT * FROM room_availability
WHERE room_id = 101 AND date = '2025-01-15'
FOR UPDATE;  -- блокирует строку до COMMIT/ROLLBACK

-- Проверяем available
-- Если available = true:
UPDATE room_availability SET available = false WHERE room_id = 101 AND date = '2025-01-15';
INSERT INTO bookings (room_id, user_id, check_in, check_out, status)
VALUES (101, 789, '2025-01-15', '2025-01-16', 'confirmed');
COMMIT;

-- Если available = false:
ROLLBACK;
-- Вернуть ошибку пользователю
```

**Как это работает**: `FOR UPDATE` берёт эксклюзивную блокировку на строку. Вторая транзакция будет ждать (block) на SELECT FOR UPDATE, пока первая не завершится (COMMIT или ROLLBACK). После этого вторая транзакция прочитает уже обновлённое значение `available = false` и не сможет забронировать.

| Плюсы | Минусы |
|-------|--------|
| Простая реализация | Блокировки снижают throughput |
| Гарантированная защита от race condition | Risk of deadlocks (при блокировке нескольких строк) |
| Подходит для single-database setup | Не работает в distributed setup (cross-shard) |
| | Lock contention при высокой нагрузке на популярные номера |

### Подход 2: Optimistic Lock (Version-based)

```java
@Entity
public class RoomAvailability {
    @Id private Long id;
    private Long roomId;
    private LocalDate date;
    private boolean available;

    @Version
    private Long version; // Hibernate auto-checks on UPDATE
}

// Service:
@Transactional
public Booking book(Long roomId, LocalDate date, Long userId) {
    RoomAvailability avail = repository.findByRoomIdAndDate(roomId, date);
    if (!avail.isAvailable()) {
        throw new RoomNotAvailableException();
    }

    avail.setAvailable(false);
    repository.save(avail);  // Hibernate generates:
    // UPDATE room_availability SET available=false, version=version+1
    // WHERE id=? AND version=?
    // Если version изменилась → OptimisticLockException

    return bookingRepository.save(new Booking(roomId, userId, date, "confirmed"));
}

// Controller:
@PostMapping("/bookings")
public ResponseEntity<?> createBooking(@RequestBody BookingRequest req) {
    try {
        Booking booking = bookingService.book(req.getRoomId(), req.getDate(), req.getUserId());
        return ResponseEntity.status(201).body(booking);
    } catch (OptimisticLockException e) {
        // Retry или вернуть ошибку
        return ResponseEntity.status(409).body("Room is no longer available");
    }
}
```

**Как это работает**: при UPDATE Hibernate (или вручную) проверяет, что version строки не изменилась с момента SELECT. Если другая транзакция уже обновила строку (version увеличилась), UPDATE вернёт 0 rows affected, и Hibernate бросит OptimisticLockException.

| Плюсы | Минусы |
|-------|--------|
| Нет блокировок -- высокий throughput | Retry при конфликте (дополнительная сложность) |
| Отлично работает при low contention | При high contention -- много retry (waste) |
| Подходит для Booking (low write rate) | Не подходит для hot spots (один номер, тысячи запросов) |

### Подход 3: Unique Constraint

```sql
-- Вместо флага available используем уникальный индекс на бронированиях
CREATE UNIQUE INDEX idx_booking_unique
ON bookings (room_id, check_in_date)
WHERE status = 'CONFIRMED';

-- При бронировании просто INSERT:
INSERT INTO bookings (room_id, user_id, check_in_date, check_out_date, status)
VALUES (101, 789, '2025-01-15', '2025-01-16', 'CONFIRMED');
-- Если номер уже забронирован → unique constraint violation → ошибка
```

**Как это работает**: база данных гарантирует уникальность на уровне индекса. Два конкурирующих INSERT -- один успешен, второй получает constraint violation error. Это самый надёжный подход, так как защита реализована на самом низком уровне (DB engine).

| Плюсы | Минусы |
|-------|--------|
| Максимально надёжно -- DB-level гарантия | Сложнее для multi-night bookings (нужен constraint per date) |
| Нет race conditions по определению | Partial index (WHERE status = ...) не все DB поддерживают |
| Нет блокировок | Constraint violation -- не самый user-friendly error |

**Для multi-night bookings**: создаём отдельную строку на каждую ночь:

```sql
-- Разворачиваем бронирование в отдельные даты:
-- Booking: room 101, check_in Jan 15, check_out Jan 18 (3 ночи)
INSERT INTO room_date_bookings (room_id, date, booking_id) VALUES
    (101, '2025-01-15', 'booking-789'),
    (101, '2025-01-16', 'booking-789'),
    (101, '2025-01-17', 'booking-789');

CREATE UNIQUE INDEX idx_room_date ON room_date_bookings (room_id, date);
-- Любое пересечение дат → constraint violation
```

### Подход 4: Distributed Lock (Redis / ZooKeeper)

```java
public Booking bookWithDistributedLock(Long roomId, LocalDate date, Long userId) {
    String lockKey = "lock:room:" + roomId + ":date:" + date;

    // Получаем распределённую блокировку (Redisson)
    RLock lock = redissonClient.getLock(lockKey);

    try {
        // Ждём до 5 секунд, lock auto-expires через 10 секунд
        if (lock.tryLock(5, 10, TimeUnit.SECONDS)) {
            try {
                // Внутри lock -- safe zone
                RoomAvailability avail = repository.findByRoomIdAndDate(roomId, date);
                if (!avail.isAvailable()) {
                    throw new RoomNotAvailableException();
                }
                avail.setAvailable(false);
                repository.save(avail);
                return bookingRepository.save(new Booking(roomId, userId, date));
            } finally {
                lock.unlock();
            }
        } else {
            throw new RuntimeException("Could not acquire lock, try again");
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new RuntimeException("Lock interrupted");
    }
}
```

| Плюсы | Минусы |
|-------|--------|
| Работает в distributed setup | Дополнительная зависимость (Redis/ZK) |
| Контроль timeout и retry | Сложность: lock expiration, clock drift |
| Можно лочить кросс-сервисные операции | Redis single point of failure (нужен Redlock или ZK) |

### Рекомендуемый подход

Для системы бронирования рекомендуется **комбинация Optimistic Lock + Unique Constraint**:

1. **Optimistic Lock** на уровне приложения: быстрый happy path, retry при конфликте
2. **Unique Constraint** на уровне БД: safety net на случай, если application-level check пропустил race condition
3. Double defense: даже если Optimistic Lock сломается из-за бага -- Unique Constraint предотвратит double booking

---

## 19.6 SAGA для бронирования

Бронирование -- это распределённая транзакция, включающая несколько шагов: резервирование номера, оплата, подтверждение. Классический ACID не работает через границы сервисов. Вместо этого используется паттерн SAGA с компенсирующими действиями.

### Choreography SAGA

```mermaid
graph LR
    S1["1. Reserve Room<br/>(TTL 10 min)"] -->|OK| S2["2. Process Payment"]
    S2 -->|OK| S3["3. Confirm Booking ✅"]
    S3 -->|OK| S4["4. Send Notification 📧"]
    S2 -->|FAIL| C1["Compensate:<br/>Release Room 🔄"]
    S1 -->|"Timeout 10 min"| C2["Auto-release<br/>Room 🔄"]
```

### Детальный flow

```java
public BookingResult book(BookingRequest req) {
    // ========================================
    // Шаг 1: Временная резервация (10 минут)
    // ========================================
    // Статус номера: AVAILABLE -> RESERVED
    // TTL: 10 минут (если не подтверждён -- auto-release)
    String reservationId = availabilityService.reserve(
        req.getRoomId(), req.getDates(), Duration.ofMinutes(10));

    if (reservationId == null) {
        return BookingResult.failed("Room not available for selected dates");
    }

    try {
        // ========================================
        // Шаг 2: Оплата
        // ========================================
        // Payment Service: authorize (block funds) → capture (charge)
        PaymentResult payment = paymentService.authorize(
            req.getUserId(),
            req.getAmount(),
            req.getPaymentMethodId(),
            req.getIdempotencyKey()  // идемпотентность!
        );

        if (!payment.isSuccess()) {
            // Компенсация: освобождаем номер
            availabilityService.release(reservationId);
            return BookingResult.failed("Payment failed: " + payment.getError());
        }

        try {
            // ========================================
            // Шаг 3: Подтверждение бронирования
            // ========================================
            // Статус номера: RESERVED -> BOOKED
            // Статус бронирования: PENDING -> CONFIRMED
            Booking booking = bookingService.confirm(reservationId, payment.getTransactionId());

            // Capture payment (списать средства)
            paymentService.capture(payment.getTransactionId());

            // ========================================
            // Шаг 4: Уведомление (async через Kafka)
            // ========================================
            eventBus.publish(new BookingConfirmedEvent(booking));

            return BookingResult.confirmed(booking.getId(), booking.getConfirmationCode());

        } catch (Exception e) {
            // Компенсация: refund + release
            paymentService.refund(payment.getTransactionId());
            availabilityService.release(reservationId);
            return BookingResult.failed("Booking confirmation failed");
        }

    } catch (PaymentException e) {
        // Компенсация: освобождаем номер
        availabilityService.release(reservationId);
        return BookingResult.failed("Payment failed");
    }
}
```

### Обработка timeout

```java
// Scheduled job: каждую минуту проверяем expired reservations
@Scheduled(fixedRate = 60000)
public void releaseExpiredReservations() {
    List<Reservation> expired = reservationRepository.findByStatusAndExpiresAtBefore(
        ReservationStatus.RESERVED,
        Instant.now()
    );

    for (Reservation reservation : expired) {
        reservation.setStatus(ReservationStatus.EXPIRED);
        reservationRepository.save(reservation);

        // Возвращаем доступность
        availabilityService.incrementAvailable(
            reservation.getRoomId(),
            reservation.getDates()
        );

        log.info("Released expired reservation: {}", reservation.getId());
    }
}
```

### Идемпотентность

Каждый шаг SAGA должен быть идемпотентным:

- **Reserve**: повторный вызов с тем же `idempotency_key` возвращает существующую резервацию
- **Payment authorize**: Stripe и другие провайдеры поддерживают `idempotency_key` нативно
- **Confirm**: проверка, что бронирование уже не подтверждено (по reservationId)
- **Release**: вызов release на уже released резервацию -- no-op

---

## 19.7 Data Model

### PostgreSQL Schemas

```sql
-- ============================================
-- Hotels
-- ============================================
CREATE TABLE hotels (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    description     TEXT,
    stars           SMALLINT CHECK (stars BETWEEN 1 AND 5),
    address         VARCHAR(500),
    city            VARCHAR(100) NOT NULL,
    country         VARCHAR(100) NOT NULL,
    latitude        DECIMAL(9, 6),
    longitude       DECIMAL(9, 6),
    rating          DECIMAL(2, 1) DEFAULT 0,
    review_count    INT DEFAULT 0,
    amenities       TEXT[],             -- ['wifi', 'pool', 'spa', ...]
    photos          TEXT[],             -- URLs
    owner_id        BIGINT NOT NULL,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_hotels_city ON hotels (city);
CREATE INDEX idx_hotels_location ON hotels USING GIST (
    ST_SetSRID(ST_MakePoint(longitude, latitude), 4326)
);

-- ============================================
-- Room Types (типы номеров в отеле)
-- ============================================
CREATE TABLE room_types (
    id              BIGSERIAL PRIMARY KEY,
    hotel_id        BIGINT NOT NULL REFERENCES hotels(id),
    name            VARCHAR(100) NOT NULL,  -- "Стандартный двухместный"
    description     TEXT,
    max_guests      SMALLINT NOT NULL,
    bed_type        VARCHAR(50),            -- single, double, twin, king
    photos          TEXT[],
    amenities       TEXT[],
    total_rooms     INT NOT NULL,            -- всего номеров этого типа
    base_price      DECIMAL(10, 2) NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_room_types_hotel ON room_types (hotel_id);

-- ============================================
-- Room Availability (доступность по датам)
-- Ключевая таблица для предотвращения double booking
-- ============================================
CREATE TABLE room_availability (
    id              BIGSERIAL PRIMARY KEY,
    room_type_id    BIGINT NOT NULL REFERENCES room_types(id),
    date            DATE NOT NULL,
    total_rooms     INT NOT NULL,        -- всего номеров этого типа
    booked_rooms    INT DEFAULT 0,       -- забронировано
    price           DECIMAL(10, 2),      -- цена на эту дату (dynamic pricing)
    version         BIGINT DEFAULT 0,    -- для optimistic locking
    UNIQUE (room_type_id, date)
);
CREATE INDEX idx_availability_lookup ON room_availability (room_type_id, date);

-- Constraint: booked_rooms не может превысить total_rooms
ALTER TABLE room_availability ADD CONSTRAINT chk_availability
    CHECK (booked_rooms <= total_rooms AND booked_rooms >= 0);

-- ============================================
-- Bookings
-- ============================================
CREATE TABLE bookings (
    id                  BIGSERIAL PRIMARY KEY,
    confirmation_code   VARCHAR(20) UNIQUE NOT NULL,
    user_id             BIGINT NOT NULL,
    hotel_id            BIGINT NOT NULL REFERENCES hotels(id),
    room_type_id        BIGINT NOT NULL REFERENCES room_types(id),
    check_in            DATE NOT NULL,
    check_out           DATE NOT NULL,
    guests              SMALLINT NOT NULL,
    total_price         DECIMAL(10, 2) NOT NULL,
    currency            VARCHAR(3) DEFAULT 'RUB',
    status              VARCHAR(20) DEFAULT 'pending',
        -- pending | reserved | confirmed | cancelled | completed | no_show
    guest_first_name    VARCHAR(100),
    guest_last_name     VARCHAR(100),
    guest_email         VARCHAR(200),
    guest_phone         VARCHAR(20),
    payment_id          VARCHAR(100),
    idempotency_key     UUID UNIQUE,
    reserved_until      TIMESTAMPTZ,     -- TTL для резервации
    cancelled_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_bookings_user ON bookings (user_id, created_at DESC);
CREATE INDEX idx_bookings_hotel ON bookings (hotel_id, check_in);
CREATE INDEX idx_bookings_status ON bookings (status) WHERE status IN ('reserved', 'confirmed');

-- ============================================
-- Payments
-- ============================================
CREATE TABLE payments (
    id                  BIGSERIAL PRIMARY KEY,
    booking_id          BIGINT NOT NULL REFERENCES bookings(id),
    amount              DECIMAL(10, 2) NOT NULL,
    currency            VARCHAR(3) DEFAULT 'RUB',
    status              VARCHAR(20) DEFAULT 'pending',
        -- pending | authorized | captured | refunded | failed
    provider            VARCHAR(50),          -- stripe | paypal
    provider_tx_id      VARCHAR(200),         -- ID транзакции у провайдера
    idempotency_key     UUID UNIQUE,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_payments_booking ON payments (booking_id);

-- ============================================
-- Reviews
-- ============================================
CREATE TABLE reviews (
    id              BIGSERIAL PRIMARY KEY,
    hotel_id        BIGINT NOT NULL REFERENCES hotels(id),
    user_id         BIGINT NOT NULL,
    booking_id      BIGINT REFERENCES bookings(id),
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title           VARCHAR(200),
    text            TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (user_id, booking_id)    -- один отзыв на бронирование
);
CREATE INDEX idx_reviews_hotel ON reviews (hotel_id, created_at DESC);
```

### Стратегия шардирования

| Таблица | Ключ шардирования | Обоснование |
|---------|-------------------|-------------|
| hotels | id (region-based) | Отели группируются по регионам для locality |
| room_availability | room_type_id | Co-location доступности одного типа номера |
| bookings | user_id | Быстрый запрос "мои бронирования" |
| payments | booking_id | Co-location с бронированием |
| reviews | hotel_id | Быстрый запрос "отзывы об отеле" |

Для room_availability critical path (double booking prevention) все даты одного room_type живут на одном шарде, что позволяет использовать локальные транзакции.

---

## 19.8 Масштабирование и отказоустойчивость

### Масштабирование Search

- **Elasticsearch Cluster**: 3+ master nodes, 10+ data nodes. Index sharded по city/region.
- **Search Cache (Redis)**: кэшируем популярные поисковые запросы (ключ = hash(city + dates + filters), TTL = 5 минут). Hit rate ~60-70% для популярных направлений.
- **Read replicas**: Elasticsearch natively supports replica shards. Каждый shard имеет 1-2 реплики для fault tolerance и read scaling.

### Масштабирование Booking Service

Booking Service -- low throughput (~5 RPS пиковая), но high criticality. Масштабирование не в пропускной способности, а в надёжности:

- **Active-passive deployment**: primary instance + hot standby
- **Database**: PostgreSQL с synchronous replication (для zero data loss). Automatic failover через Patroni.
- **Retry with backoff**: при optimistic lock conflict -- retry с exponential backoff (100ms, 200ms, 400ms, max 3 attempts)

### Кэширование

```mermaid
graph LR
    Client --> CDN[CDN<br/>Hotel photos<br/>Static content]
    Client --> API[API Gateway]
    API --> Cache1[Redis Cache<br/>Search results<br/>TTL 5 min]
    Cache1 -->|miss| ES[Elasticsearch]
    API --> Cache2[Redis Cache<br/>Hotel details<br/>TTL 1 hour]
    Cache2 -->|miss| PG[PostgreSQL]
    API --> NoCacheZone[Booking Service<br/>NO CACHE<br/>Always fresh data]
    NoCacheZone --> PG
```

Критически важно: данные о доступности номеров (room_availability) НИКОГДА не кэшируются. Бронирование всегда работает с PostgreSQL напрямую для strong consistency. Stale cache для availability может привести к double booking.

### Отказоустойчивость

| Компонент | Сценарий | Обработка |
|-----------|----------|-----------|
| Elasticsearch | Cluster down | Поиск недоступен. Fallback: показать cached results или "Поиск временно недоступен". Бронирование существующих результатов продолжает работать. |
| Payment Service | Timeout | Retry с idempotency_key. Если provider недоступен: "Попробуйте позже". Резервация сохраняется (TTL 10 min). |
| PostgreSQL (booking DB) | Primary down | Patroni promotes replica. Downtime 10-30 секунд. Резервации в процессе могут потребовать retry. |
| Kafka | Down | Уведомления не отправляются. Бронирование всё равно подтверждено (Kafka не в critical path). Уведомления отправятся после восстановления. |
| CDN | Edge down | Fallback на другой PoP или origin (S3). Фотографии загружаются медленнее. |
| Notification Service | Down | Бронирование подтверждено, уведомление отправится позже (events буферизуются в Kafka). |

### Обработка пиковых нагрузок

В периоды пиковых нагрузок (праздники, распродажи) поисковый трафик может вырасти в 10x:

- **Rate limiting на API Gateway**: ограничение запросов per user (10 search/sec, 1 booking/sec)
- **Queue для бронирований**: при пиковой нагрузке бронирования ставятся в очередь. Пользователь видит "Обрабатываем ваше бронирование..." с прогресс-баром.
- **Auto-scaling Search Service**: Kubernetes HPA на основе RPS и latency

---

## 19.9 Примеры из реальных компаний

### Booking.com

**Масштаб**: 28+ миллионов размещений (listings), 1.5+ миллиона бронирований в сутки.

**A/B Testing Culture**: Booking.com славится культурой A/B тестирования. Одновременно запущено 1000+ экспериментов. Каждое изменение UI, алгоритмов ранжирования, цен -- тестируется на подмножестве пользователей. Это позволяет принимать data-driven решения и непрерывно оптимизировать конверсию.

**Availability Cache**: Booking.com использует многоуровневую систему кэширования для доступности. Результаты поиска показывают "примерную" доступность (eventual consistency). Точная проверка выполняется только при попытке бронирования (strong consistency). Это позволяет масштабировать поиск без нагрузки на transactional database.

**Microservices**: система разбита на сотни микросервисов. Search, Pricing, Availability, Booking, Payment, Review -- отдельные команды и сервисы. Межсервисная коммуникация через REST и Kafka.

### Airbnb

**Search Ranking (Nebula)**: Airbnb использует ML-модель для ранжирования результатов поиска. Модель учитывает:
- Качество листинга (фотографии, описание, response rate хоста)
- Price competitiveness (сравнение с аналогичными листингами)
- Guest preferences (история бронирований, wishlist)
- Location relevance (близость к points of interest)

**Double Booking Prevention**: Airbnb использует Instant Book (бронирование без подтверждения хостом) и Calendar Sync (синхронизация календаря с другими платформами). Для предотвращения race conditions используется комбинация optimistic locking и database constraints.

**Payments**: Airbnb обрабатывает платежи в 190+ валютах. Payment Service разделён на:
- Payment Collection (от гостя)
- Payment Payout (хосту, через 24 часа после check-in)
- Refund/Resolution (при отменах и спорах)

### Авиакомпании: Overbooking

Авиакомпании намеренно продают больше билетов, чем мест в самолёте (overbooking на 5-15%). Статистически ~10% пассажиров не появляются на рейс (no-show). Это бизнес-решение, а не техническая ошибка.

**Как это реализовано технически:**

```
Capacity: 200 мест
Overbooking limit: 215 билетов (7.5% overbooking)
Sold: 210 билетов
Expected no-shows: ~20 пассажиров
Expected passengers: ~190 → все сядут
```

Если no-shows меньше ожидаемого и все пассажиры появились -- авиакомпания предлагает добровольный denied boarding (компенсация + перебронирование). Это математическая оптимизация: потери от пустых мест > потери от компенсаций за overbooking.

В отличие от авиакомпаний, отельные системы бронирования (Booking.com, Hotels.com) не допускают overbooking -- это разрушает доверие и создаёт серьёзные проблемы для гостя ("вы приехали, а номера нет").

---

[⬅ Мессенджер](18-design-messenger.md) | [Далее: Cloud Storage ➡](20-design-cloud-storage.md)

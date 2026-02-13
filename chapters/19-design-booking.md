# Глава 19. Проектирование: система бронирования (Booking)

---

## 19.1 Требования

**Функциональные:** поиск отелей, проверка доступности, бронирование, оплата, отмена.
**Нефункциональные:** read:write ≈ 100:1, **нельзя забронировать занятый номер**, DAU 5M, поиск 50K RPS.

## 19.2 Архитектура

```mermaid
graph TD
    Client[Client] --> GW[API Gateway]
    GW --> Search[Search Service<br/>Elasticsearch]
    GW --> Hotel[Hotel Service<br/>PostgreSQL]
    GW --> Book[Booking Service]
    
    Book --> Avail[(PostgreSQL<br/>Availability)]
    Book --> Pay[Payment Service]
    Book --> Notify[Notification Service]
    
    Hotel --> S3[S3 + CDN<br/>Photos]
    Hotel -->|CDC / Debezium| ES[(Elasticsearch)]
    
    Book -->|events| Kafka[Kafka]
    Kafka --> Notify
```

## 19.3 Проблема двойного бронирования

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

### Решения

**Pessimistic Lock:**
```sql
BEGIN;
SELECT * FROM room_availability 
WHERE room_id = 101 AND date = '2025-01-15'
FOR UPDATE;  -- блокирует строку!
-- проверяем available, обновляем
UPDATE room_availability SET available = false WHERE ...;
COMMIT;
```

**Optimistic Lock (рекомендуемый):**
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

// UPDATE room_availability SET available=false, version=version+1
// WHERE id=? AND version=? ← если version изменилась → OptimisticLockException
```

**Unique Constraint:**
```sql
CREATE UNIQUE INDEX idx_booking_unique 
ON bookings (room_id, check_in_date, check_out_date)
WHERE status = 'CONFIRMED';
-- Дублирующее бронирование → constraint violation
```

## 19.4 SAGA для бронирования

```mermaid
graph LR
    S1["1. Reserve<br/>(TTL 10 min)"] -->|OK| S2["2. Payment"]
    S2 -->|OK| S3["3. Confirm Booking ✅"]
    S2 -->|FAIL| C1["Compensate:<br/>Release Room 🔄"]
    S1 -->|"Timeout 10 min"| C2["Auto-release<br/>Room 🔄"]
```

```java
public BookingResult book(BookingRequest req) {
    // 1. Временная резервация (10 минут)
    String reservationId = availabilityService.reserve(
        req.getRoomId(), req.getDates(), Duration.ofMinutes(10));
    
    try {
        // 2. Оплата
        paymentService.charge(req.getUserId(), req.getAmount());
    } catch (PaymentException e) {
        availabilityService.release(reservationId); // компенсация
        return BookingResult.failed("Payment failed");
    }
    
    // 3. Подтверждение
    Booking booking = bookingService.confirm(reservationId);
    notificationService.sendConfirmation(booking);
    return BookingResult.confirmed(booking.getId());
}
```

---

[⬅ Мессенджер](18-design-messenger.md) | [Далее: Cloud Storage ➡](20-design-cloud-storage.md)

# Глава 21. Проектирование: сервис такси (Uber / Яндекс.Такси)

---

## 21.1 Требования

**Функциональные:** заказ, matching, real-time tracking, pricing, оплата.
**Нефункциональные:** миллионы водителей, matching < 5s, координаты каждые 3-5с.

## 21.2 Архитектура

```mermaid
graph TD
    Rider[Rider App] --> GW[API Gateway]
    Driver[Driver App] --> GW
    
    GW --> Trip[Trip Service]
    GW --> Loc[Location Service<br/>Redis GEO]
    GW --> Match[Matching Service]
    GW --> Price[Pricing Service]
    GW --> ETA[ETA Service]
    
    Trip --> TripDB[(PostgreSQL)]
    Loc --> Redis[(Redis<br/>GEOADD / GEORADIUS)]
    Match --> Redis
    
    Trip --> Kafka[Kafka]
    Kafka --> Pay[Payment Service]
    Kafka --> Notify[Notification Service]
    
    Driver -->|"координаты каждые 3-5с"| Loc
```

## 21.3 Хранение геоданных

```mermaid
graph TD
    subgraph "Geohash + Redis"
        GH["Geohash: 9q8yyk → ячейка ~150m"]
        GH --> Redis2["Redis GEO<br/>GEOADD drivers:active lon lat driverId<br/>GEORADIUS drivers:active lon lat 3km"]
    end
    
    subgraph "QuadTree"
        QT["Рекурсивное деление<br/>на 4 квадранта"]
        QT --> Leaf["Leaf: ≤ N водителей"]
        QT --> Split["Split при overflow"]
    end
    
    subgraph "H3 (Uber)"
        H3["Гексагональная сетка<br/>Равномерное покрытие"]
    end
```

```java
// Redis GEO для поиска ближайших водителей
// Обновление позиции
redisTemplate.opsForGeo().add("drivers:active",
    new Point(longitude, latitude), driverId);

// TTL через EXPIRE для автоматического удаления неактивных
redisTemplate.expire("driver:location:" + driverId, Duration.ofSeconds(30));

// Поиск в радиусе 3 км
GeoResults<RedisGeoCommands.GeoLocation<String>> results =
    redisTemplate.opsForGeo().radius("drivers:active",
        new Circle(new Point(lon, lat), new Distance(3, Metrics.KILOMETERS)),
        GeoRadiusCommandArgs.newGeoRadiusArgs()
            .limit(10)
            .sortAscending()
            .includeDistance());
```

## 21.4 Matching

```mermaid
sequenceDiagram
    participant Rider
    participant Trip as Trip Service
    participant Match as Matching Service
    participant Redis as Redis GEO
    participant Driver

    Rider->>Trip: Request ride (pickup, destination)
    Trip->>Match: Find driver
    Match->>Redis: GEORADIUS(pickup, 3km, LIMIT 10)
    Redis-->>Match: [Driver A: 0.5km, Driver B: 1.2km, ...]
    Match->>Match: Score: ETA, rating, car type, direction
    Match->>Driver: Offer ride (15 sec timeout)
    alt Accepted
        Driver-->>Match: Accept ✅
        Match-->>Trip: Matched!
        Trip-->>Rider: Driver found!
    else Timeout / Decline
        Driver-->>Match: Decline / Timeout
        Match->>Match: Try next driver
    end
```

## 21.5 Surge Pricing

```mermaid
graph TD
    Cells["Geohash ячейки"] --> Calc["Для каждой ячейки:<br/>demand = requests / min<br/>supply = available drivers"]
    Calc --> Ratio["surge = demand / supply"]
    Ratio -->|"> 2.0"| High["Surge × 2.5"]
    Ratio -->|"1.0-2.0"| Med["Surge × 1.5"]
    Ratio -->|"< 1.0"| Low["Surge × 1.0"]
```

## 21.6 Real-time Tracking

```mermaid
sequenceDiagram
    participant Driver
    participant LocService as Location Service
    participant Redis
    participant Rider

    loop Каждые 3-5 секунд
        Driver->>LocService: GPS: {lat, lon, timestamp}
        LocService->>Redis: GEOADD + PUBLISH channel
        Redis-->>Rider: SSE / WebSocket update
    end
```

---

[⬅ Cloud Storage](20-design-cloud-storage.md) | [Далее: LeetCode ➡](22-design-leetcode.md)

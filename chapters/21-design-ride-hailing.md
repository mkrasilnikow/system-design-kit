# Глава 21. Проектирование: сервис такси (Uber / Яндекс.Такси)

---

## 21.1 Уточнение требований

### Функциональные требования

| Функция | Описание |
|---------|----------|
| Заказ поездки | Пассажир указывает точку А и точку Б |
| Matching | Автоматический подбор ближайшего водителя |
| Real-time tracking | Отслеживание водителя на карте в реальном времени |
| Pricing (Surge) | Динамическое ценообразование на основе спроса/предложения |
| Payment | Оплата картой, наличными, кошельком |
| Рейтинг | Взаимная оценка водителя и пассажира после поездки |
| ETA | Расчёт времени прибытия водителя и времени поездки |
| История | Просмотр прошлых поездок, чеков |

### Нефункциональные требования

- **Matching:** < 5 секунд от запроса до назначения водителя
- **Водители:** миллионы одновременно активных водителей
- **Location updates:** координаты от каждого водителя каждые 3-5 секунд
- **Доступность:** 99.99%
- **Latency:** отображение водителя на карте < 1 секунда задержки
- **Consistency:** eventual consistency для location, strong для trip state

### Расчёты (Envelope Estimation)

```
Активные водители:        1,000,000 одновременно
Location updates:         1M / 4 sec = 250,000 updates/sec
Поездки/день:             10,000,000
Поездки/sec:              10M / 86400 ≈ 115 trips/sec
Matching requests/sec:    115 (peak × 3 = 345)

Location data per update:  ~200 bytes (driverId, lat, lon, heading, speed, ts)
Location bandwidth:        250K × 200 B = 50 MB/sec ingest
Location storage/день:     50 MB/sec × 86400 = 4.3 TB/day (hot data)
```

---

## 21.2 API Design

### Rider API (REST)

```
# Запрос поездки
POST /api/v1/trips
Body: {
  pickupLat: 55.7558, pickupLon: 37.6173,
  destLat: 55.7312, destLon: 37.6289,
  rideType: "economy" | "comfort" | "premium"
}
Response: { tripId, estimatedFare, estimatedETA, surgeMultiplier }

# Отмена поездки
DELETE /api/v1/trips/{tripId}
Response: { cancellationFee: 0 | 50 }

# Оценка водителя
POST /api/v1/trips/{tripId}/rating
Body: { rating: 5, comment: "Great driver" }

# История поездок
GET /api/v1/trips?page=1&limit=20
Response: { trips: [...], totalCount, nextPage }

# Расчёт стоимости (preview)
POST /api/v1/trips/estimate
Body: { pickupLat, pickupLon, destLat, destLon, rideType }
Response: { estimatedFare: { min: 350, max: 450 }, estimatedETA: 240, surge: 1.5 }
```

### Driver API (REST + WebSocket)

```
# Выход на линию
POST /api/v1/drivers/online
Response: { status: "online" }

# Обновление координат (высокочастотное, через WebSocket или UDP)
WS /api/v1/drivers/location
Message: { lat: 55.7558, lon: 37.6173, heading: 45, speed: 30, ts: 1706123456 }

# Принятие/отклонение заказа
POST /api/v1/trips/{tripId}/accept
POST /api/v1/trips/{tripId}/decline

# Обновление статуса поездки
POST /api/v1/trips/{tripId}/status
Body: { status: "arrived" | "started" | "completed" }
```

### WebSocket / SSE для real-time

```
# Пассажир подключается для отслеживания
WS /api/v1/trips/{tripId}/track
→ Server pushes: { driverId, lat, lon, heading, eta, timestamp }
   каждые 3-5 секунд

# Водитель получает предложение заказа
WS /api/v1/drivers/offers
→ Server pushes: { tripId, pickupLat, pickupLon, destLat, destLon, fare, timeout: 15 }
```

---

## 21.3 Детальная архитектура

```mermaid
graph TD
    Rider[Rider App] --> LB[Load Balancer]
    Driver[Driver App] --> LB

    LB --> GW[API Gateway<br/>Auth, Rate Limit]

    GW --> Trip[Trip Service<br/>PostgreSQL]
    GW --> Loc[Location Service<br/>Redis GEO + Kafka]
    GW --> Match[Matching Service]
    GW --> Price[Pricing Service]
    GW --> ETA[ETA Service]

    Trip --> TripDB[(PostgreSQL<br/>trips, users)]

    Driver -->|"GPS каждые 3-5с"| LocIngest[Location Ingestion<br/>Kafka]
    LocIngest --> Loc
    Loc --> Redis[(Redis Cluster<br/>GEOADD / GEOSEARCH)]

    Match --> Loc
    Match --> ETA
    Match --> Price

    Trip --> Kafka[Kafka]
    Kafka --> Pay[Payment Service]
    Kafka --> Notify[Notification Service<br/>Push / SMS]
    Kafka --> Analytics[Analytics Service<br/>ClickHouse]

    ETA --> MapService[Map / Routing<br/>OSRM / Google Maps]
```

### Описание компонентов

| Компонент | Ответственность | Хранилище |
|-----------|----------------|-----------|
| **Trip Service** | Жизненный цикл поездки (CRUD, state machine) | PostgreSQL |
| **Location Service** | Приём, хранение и запрос геопозиций водителей | Redis GEO + Kafka |
| **Matching Service** | Поиск оптимального водителя для пассажира | Redis (read) |
| **Pricing Service** | Расчёт стоимости, surge-множитель | Redis + PostgreSQL |
| **ETA Service** | Расчёт времени прибытия и времени поездки | Map API (OSRM) |
| **Payment Service** | Списание/начисление, refunds | PostgreSQL + Stripe |
| **Notification Service** | Push, SMS, email | FCM / APNs / SMS gateway |

---

## 21.4 Location Service (DEEP DIVE)

### Проблема

Нужно отвечать на вопрос: **"Какие водители находятся в радиусе 3 км от точки X?"** при 250,000 обновлениях позиций в секунду.

Наивный подход (SQL с WHERE + distance formula) не масштабируется. Нужны специализированные пространственные индексы.

### Geohash

**Принцип работы:** рекурсивное деление карты на ячейки с кодированием в base32 строку.

```
Мир → [0-9, a-z] без a,i,l,o

Длина   Ширина ячейки    Высота ячейки     Пример
1       ~5000 km         ~5000 km          "9"
2       ~1250 km         ~625 km           "9q"
3       ~156 km          ~156 km           "9q8"
4       ~39 km           ~19.5 km          "9q8y"
5       ~4.9 km          ~4.9 km           "9q8yy"
6       ~1.2 km          ~0.6 km           "9q8yyk"
7       ~153 m           ~153 m            "9q8yykm"
```

**Поиск соседей:** общий префикс = рядом. Но есть проблема edge case: две точки рядом на границе ячеек имеют разные хэши. Решение: искать в текущей ячейке + 8 соседних.

```java
// Пример: поиск водителей через Geohash + Redis
public List<String> findNearbyDrivers(double lat, double lon, double radiusKm) {
    String geohash = Geohash.encode(lat, lon, 6); // precision 6 = ~1.2 km
    Set<String> cells = new HashSet<>();
    cells.add(geohash);
    cells.addAll(Geohash.neighbors(geohash)); // 8 соседних ячеек

    List<String> drivers = new ArrayList<>();
    for (String cell : cells) {
        // Redis SET: "geo:cell:{geohash}" → Set<driverId>
        drivers.addAll(redisTemplate.opsForSet().members("geo:cell:" + cell));
    }
    // Фильтруем по точному расстоянию
    return drivers.stream()
        .filter(d -> haversine(lat, lon, getDriverLat(d), getDriverLon(d)) <= radiusKm)
        .collect(Collectors.toList());
}
```

**Плюсы Geohash:**
- Простая реализация (строка → индекс)
- Легко шардировать по префиксу
- Хорошо ложится на Redis

**Минусы Geohash:**
- Прямоугольные ячейки (неравномерные расстояния до соседей)
- Edge case на границах ячеек
- Неравномерное покрытие около полюсов

### QuadTree

**Принцип:** рекурсивное деление пространства на 4 квадранта. Когда в квадранте > N объектов, он делится на 4.

```mermaid
graph TD
    Root["Весь город<br/>15,000 водителей"] --> NW["Северо-Запад<br/>4,200"]
    Root --> NE["Северо-Восток<br/>3,800"]
    Root --> SW["Юго-Запад<br/>2,000"]
    Root --> SE["Юго-Восток<br/>5,000"]

    SE --> SE_NW["SE-NW<br/>1,200"]
    SE --> SE_NE["SE-NE<br/>1,800"]
    SE --> SE_SW["SE-SW<br/>800"]
    SE --> SE_SE["SE-SE<br/>1,200"]

    NW --> NW_NW["NW-NW<br/>300"]
    NW --> NW_NE["NW-NE<br/>3,500"]
    NW --> NW_SW["NW-SW<br/>100 ✓"]
    NW --> NW_SE["NW-SE<br/>300"]
```

**Динамическая балансировка:** плотные районы (центр города) имеют мелкие ячейки, пригороды — крупные. Автоматически адаптируется к плотности водителей.

**Поиск:** спускаемся по дереву до leaf node, содержащего точку запроса, затем проверяем соседние ячейки.

**Плюсы:** адаптивная гранулярность, эффективный поиск.
**Минусы:** сложная реализация, обновление дерева при перемещении водителей, не тривиально распределить по серверам.

### H3 (Uber)

**Принцип:** гексагональная сетка, покрывающая всю поверхность Земли. Разработана Uber.

```mermaid
graph TD
    subgraph "H3 - Гексагональная сетка"
        H0["Resolution 0<br/>~1107 km edge"]
        H0 --> H4["Resolution 4<br/>~22 km edge"]
        H4 --> H7["Resolution 7<br/>~1.2 km edge<br/>(для matching)"]
        H7 --> H9["Resolution 9<br/>~174 m edge<br/>(для tracking)"]
        H9 --> H12["Resolution 12<br/>~9 m edge"]
    end
```

**Почему гексагоны лучше квадратов?**

1. **Равноудалённые соседи:** у шестиугольника 6 соседей на одинаковом расстоянии. У квадрата 4 смежных + 4 диагональных (на разных расстояниях).
2. **Лучшая аппроксимация круга:** гексагон ближе к кругу, чем квадрат. Для задачи "поиск в радиусе" это эффективнее.
3. **Нет edge-case проблем:** меньше артефактов на границах ячеек.

```java
// H3 Java API
import com.uber.h3core.H3Core;

H3Core h3 = H3Core.newInstance();

// Координаты → H3 индекс (resolution 7)
long h3Index = h3.latLngToCell(55.7558, 37.6173, 7);
// → 871f24c41ffffff

// Поиск в радиусе (k-ring = все ячейки в k шагах)
List<Long> ring = h3.gridDisk(h3Index, 2); // 2 кольца = ~19 ячеек
// Запрос водителей из всех ячеек ring

// Расстояние между ячейками (в количестве шагов)
int distance = h3.gridDistance(cell1, cell2);
```

**Uber использует H3 для:**
- Surge pricing (demand/supply per cell)
- Matching (поиск водителей в k-ring)
- ETA estimation (предвычисленные ETA между ячейками)
- Analytics и визуализация

### Redis GEO — практическая реализация

```java
// Обновление позиции водителя (250K раз/сек суммарно)
public void updateDriverLocation(String driverId, double lat, double lon) {
    // GEOADD — O(log N), N = количество водителей
    redisTemplate.opsForGeo().add(
        "drivers:active",
        new Point(lon, lat),  // ВНИМАНИЕ: Redis GEO принимает (lon, lat)!
        driverId
    );

    // TTL для автоматического удаления неактивных водителей
    // Используем отдельный ключ, т.к. EXPIRE на GEO удалит всех
    redisTemplate.opsForValue().set(
        "driver:heartbeat:" + driverId, "1",
        Duration.ofSeconds(30)
    );
}

// Поиск ближайших водителей
public List<DriverDistance> findNearby(double lat, double lon,
                                       double radiusKm, int limit) {
    GeoResults<RedisGeoCommands.GeoLocation<String>> results =
        redisTemplate.opsForGeo().search(
            "drivers:active",
            GeoReference.fromCoordinate(lon, lat),
            new Distance(radiusKm, Metrics.KILOMETERS),
            GeoSearchCommandArgs.newGeoSearchArgs()
                .limit(limit)
                .sortAscending()
                .includeDistance()
                .includeCoordinates()
        );

    return results.getContent().stream()
        .map(r -> new DriverDistance(
            r.getContent().getName(),      // driverId
            r.getDistance().getValue(),      // distance in km
            r.getContent().getPoint()       // coordinates
        ))
        .collect(Collectors.toList());
}
```

### Обработка миллионов updates/sec

```mermaid
graph LR
    D1["Driver 1"] --> K1[Kafka Partition 0]
    D2["Driver 2"] --> K2[Kafka Partition 1]
    D3["Driver N"] --> KN[Kafka Partition N]

    K1 --> LS1[Location Service<br/>Instance 1]
    K2 --> LS2[Location Service<br/>Instance 2]
    KN --> LSN[Location Service<br/>Instance N]

    LS1 --> Redis1[(Redis Shard 1)]
    LS2 --> Redis2[(Redis Shard 2)]
    LSN --> RedisN[(Redis Shard N)]
```

**Pipeline:**
1. Водитель отправляет координаты → API Gateway
2. Gateway → Kafka (партиционирование по `driverId`)
3. Location Service consumers (по одному на партицию) → batch GEOADD в Redis
4. Redis шардирован по городу/региону (Moscow, SPb, etc.)

**Оптимизации:**
- Batch writes: накапливаем 100 updates → один pipeline GEOADD
- Фильтрация: если водитель не сдвинулся > 5 метров, не обновляем
- Compression: протобуф вместо JSON (200 → 80 bytes)

---

## 21.5 Matching Service

### Алгоритм matching

```mermaid
sequenceDiagram
    participant Rider
    participant Trip as Trip Service
    participant Match as Matching Service
    participant Redis as Redis GEO
    participant ETA as ETA Service
    participant Driver

    Rider->>Trip: Request ride (pickup, destination)
    Trip->>Trip: Create trip (status: REQUESTED)
    Trip->>Match: Find driver

    Match->>Redis: GEOSEARCH(pickup, 3km, LIMIT 20)
    Redis-->>Match: [Driver A: 0.5km, B: 1.2km, C: 1.5km, ...]

    Match->>Match: Filter: online, not in trip, correct car type
    Match->>ETA: Batch ETA for filtered drivers to pickup
    ETA-->>Match: [A: 3min, B: 5min, C: 7min]

    Match->>Match: Score each driver
    Note over Match: score = w1/ETA + w2*rating<br/>+ w3*acceptance_rate + w4*heading_bonus

    Match->>Driver: Offer ride to best driver (timeout: 15 sec)

    alt Accepted
        Driver-->>Match: Accept
        Match-->>Trip: Matched! (driverId)
        Trip->>Trip: status: MATCHED
        Trip-->>Rider: Driver found! ETA: 3 min
    else Timeout / Decline
        Driver-->>Match: Decline / Timeout
        Match->>Match: Try next best driver
        Match->>Driver: Offer to driver #2
    end
```

### Scoring formula

```
score(driver) = w1 * (1 / eta_minutes)         // ближе = лучше
              + w2 * driver_rating              // выше рейтинг = лучше
              + w3 * acceptance_rate             // надёжнее = лучше
              + w4 * heading_bonus(driver, pickup) // едет в сторону = бонус
              + w5 * vehicle_match              // тип авто совпадает = бонус

Weights (пример):
  w1 = 0.4, w2 = 0.2, w3 = 0.15, w4 = 0.15, w5 = 0.1
```

**heading_bonus:** если водитель движется в направлении точки подбора (угол между heading и направлением к pickup < 45 градусов), добавляется бонус. Это уменьшает U-развороты.

### Batch Matching (подход Uber)

Вместо жадного подхода (назначить первому свободному водителю), Uber использует **глобальную оптимизацию:**

```
Каждые 2 секунды:
  1. Собрать все неназначенные запросы (riders)
  2. Собрать всех доступных водителей (drivers)
  3. Построить матрицу ETA(rider_i, driver_j)
  4. Решить задачу назначения (Hungarian algorithm / min-cost matching)
  5. Назначить оптимальные пары

Преимущество: минимизирует суммарное время ожидания,
а не каждое отдельное.
```

---

## 21.6 Pricing (Surge)

### Динамическое ценообразование

```mermaid
graph TD
    subgraph "Каждые 1-2 минуты"
        Cells["H3 ячейки (resolution 7)"] --> Calc["Для каждой ячейки:<br/>demand = ride_requests / min<br/>supply = available_drivers"]
        Calc --> Ratio["surge_ratio = demand / supply"]
    end

    Ratio -->|"> 3.0"| Extreme["Surge x3.0 (cap)"]
    Ratio -->|"2.0 - 3.0"| High["Surge x2.0-3.0"]
    Ratio -->|"1.0 - 2.0"| Med["Surge x1.2-2.0"]
    Ratio -->|"< 1.0"| Low["Surge x1.0 (base)"]
```

```java
public class SurgePricingService {

    // Расчёт surge-множителя для ячейки
    public double calculateSurge(String h3Cell) {
        int demand = getRecentRequests(h3Cell, Duration.ofMinutes(5));
        int supply = getAvailableDrivers(h3Cell);

        if (supply == 0) return MAX_SURGE; // 3.0

        double ratio = (double) demand / supply;

        // Плавная функция surge (не ступенчатая)
        double surge = 1.0 + Math.log1p(Math.max(0, ratio - 1.0)) * SURGE_SENSITIVITY;

        return Math.min(surge, MAX_SURGE); // cap at 3.0
    }
}
```

### Расчёт стоимости поездки

```
fare = base_fare
     + (distance_km × price_per_km)
     + (duration_min × price_per_min)
     + booking_fee

final_fare = fare × surge_multiplier

Пример (Москва, economy):
  base_fare = 99 руб
  price_per_km = 15 руб
  price_per_min = 8 руб
  booking_fee = 49 руб

  Поездка 10 км, 25 мин:
  fare = 99 + 150 + 200 + 49 = 498 руб
  При surge 1.5: 498 × 1.5 = 747 руб
```

### Fare Estimation (до заказа)

- Показывается диапазон (min-max), т.к. реальный маршрут может отличаться
- Используется исторические данные + текущий трафик
- Upfront pricing: фиксированная цена до поездки (Uber Upfront)

---

## 21.7 ETA Service

### Расчёт времени прибытия

```mermaid
graph LR
    Request["(from, to)"] --> Router["Routing Engine<br/>OSRM / Valhalla"]
    Router --> Graph["Road Graph<br/>с весами рёбер"]
    Graph --> Dijkstra["Dijkstra / A*"]
    Traffic["Real-time Traffic<br/>(от водителей GPS)"] --> Graph
    Dijkstra --> ETA["ETA: 7 мин<br/>Distance: 3.2 км"]
```

### Road Graph

- **Узлы:** перекрёстки
- **Рёбра:** дорожные сегменты с весами (время проезда)
- **Веса:** обновляются на основе реальных GPS-данных водителей

### Алгоритмы

| Алгоритм | Описание | Время |
|----------|----------|-------|
| **Dijkstra** | Классический shortest path | O(V log V + E) |
| **A*** | Dijkstra с эвристикой (haversine) | Быстрее на практике |
| **Contraction Hierarchies** | Предвычисленные shortcut-рёбра | O(log V) запрос! |
| **ML-based** | Нейросеть на исторических данных | ~1ms, нужно обучение |

**На практике:**
- Для короткого ETA (< 15 мин): предвычисленные таблицы между H3 ячейками
- Для длинного маршрута: Contraction Hierarchies (OSRM)
- Коррекция: ML-модель учитывает время суток, погоду, события

### Учёт трафика

```
1. GPS-данные от 1M водителей → средняя скорость на каждом сегменте
2. Обновление весов рёбер графа каждые 2-5 минут
3. При расчёте ETA используются актуальные веса

Пример:
  Сегмент "Тверская 15-20":
    без пробок: 60 км/ч → вес = 30 сек
    в час пик:  10 км/ч → вес = 180 сек
```

---

## 21.8 Trip Lifecycle

### State Machine

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: Пассажир заказывает
    REQUESTED --> MATCHING: Поиск водителя
    MATCHING --> MATCHED: Водитель найден
    MATCHING --> CANCELLED: Водитель не найден / отмена
    MATCHED --> EN_ROUTE: Водитель едет к пассажиру
    MATCHED --> CANCELLED: Отмена (пассажир/водитель)
    EN_ROUTE --> ARRIVED: Водитель на месте
    ARRIVED --> IN_PROGRESS: Поездка началась
    ARRIVED --> CANCELLED: No-show (timeout 5 мин)
    IN_PROGRESS --> COMPLETED: Поездка завершена
    COMPLETED --> [*]
    CANCELLED --> [*]
```

### Полный Sequence Diagram поездки

```mermaid
sequenceDiagram
    participant R as Rider App
    participant GW as API Gateway
    participant T as Trip Service
    participant M as Matching
    participant D as Driver App
    participant L as Location
    participant P as Payment
    participant N as Notification

    R->>GW: POST /trips (pickup, dest)
    GW->>T: Create trip
    T->>T: Calculate fare estimate
    T->>M: Find driver
    M->>L: GEOSEARCH nearby drivers
    L-->>M: [driver candidates]
    M->>M: Score & rank
    M->>D: Offer ride (15s timeout)
    D-->>M: Accept
    M-->>T: Matched (driverId)
    T-->>R: Driver found! (push notification)

    Note over D,R: EN_ROUTE - водитель едет к пассажиру

    loop Каждые 3-5 сек
        D->>L: GPS update
        L->>R: Location update (WebSocket)
    end

    D->>T: Status: ARRIVED
    T->>N: Push to rider: "Driver arrived"
    N-->>R: "Водитель на месте"

    D->>T: Status: IN_PROGRESS (trip started)

    Note over D,R: IN_PROGRESS - поездка

    loop Каждые 3-5 сек
        D->>L: GPS update (маршрут записывается)
    end

    D->>T: Status: COMPLETED
    T->>T: Calculate final fare
    T->>P: Charge rider
    P-->>T: Payment success
    T->>N: Push receipt to rider & driver
    T-->>R: Trip summary + receipt
    T-->>D: Earnings summary
```

---

## 21.9 Real-time Tracking

### Архитектура трекинга

```mermaid
sequenceDiagram
    participant D as Driver App
    participant K as Kafka
    participant LS as Location Service
    participant Redis
    participant WS as WebSocket Server
    participant R as Rider App

    loop Каждые 3-5 секунд
        D->>K: GPS: {lat, lon, heading, speed, ts}
        K->>LS: Consume location update
        LS->>Redis: GEOADD + PUBLISH trip:{tripId}
        Redis-->>WS: Subscription notification
        WS-->>R: WebSocket frame: {lat, lon, heading, eta}
    end
```

### Map Snapping

Сырые GPS-координаты часто "прыгают" (точность GPS = 5-15 метров). Map snapping привязывает точку к ближайшей дороге.

```
Raw GPS:     (55.75583, 37.61735)  ← может быть "на здании"
Snapped:     (55.75580, 37.61750)  ← на дороге

Алгоритм:
1. Найти ближайшие дорожные сегменты (< 50 м)
2. Спроецировать точку на каждый сегмент
3. Выбрать проекцию с минимальным расстоянием
4. Учесть heading (направление движения) для выбора полосы
```

### Оптимизации клиента

- **Интерполяция:** между обновлениями (каждые 3-5 сек) клиент интерполирует позицию водителя, чтобы движение на карте было плавным
- **Prediction:** если обновление не пришло вовремя, клиент экстраполирует позицию по heading + speed
- **Batching:** несколько обновлений в одном WebSocket-фрейме

---

## 21.10 Data Model и масштабирование

### PostgreSQL: поездки

```sql
CREATE TABLE trips (
    id              BIGSERIAL PRIMARY KEY,
    rider_id        BIGINT NOT NULL REFERENCES users(id),
    driver_id       BIGINT REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'REQUESTED',
    ride_type       VARCHAR(20) NOT NULL,  -- economy, comfort, premium

    pickup_lat      DECIMAL(10, 7) NOT NULL,
    pickup_lon      DECIMAL(10, 7) NOT NULL,
    pickup_address  VARCHAR(500),
    dest_lat        DECIMAL(10, 7) NOT NULL,
    dest_lon        DECIMAL(10, 7) NOT NULL,
    dest_address    VARCHAR(500),

    estimated_fare  DECIMAL(10, 2),
    final_fare      DECIMAL(10, 2),
    surge_multiplier DECIMAL(3, 2) DEFAULT 1.00,

    distance_km     DECIMAL(8, 2),
    duration_min    DECIMAL(8, 2),

    requested_at    TIMESTAMP DEFAULT NOW(),
    matched_at      TIMESTAMP,
    started_at      TIMESTAMP,
    completed_at    TIMESTAMP,
    cancelled_at    TIMESTAMP,
    cancel_reason   VARCHAR(100),

    rider_rating    SMALLINT CHECK (rider_rating BETWEEN 1 AND 5),
    driver_rating   SMALLINT CHECK (driver_rating BETWEEN 1 AND 5)
);

CREATE INDEX idx_trips_rider ON trips(rider_id, requested_at DESC);
CREATE INDEX idx_trips_driver ON trips(driver_id, requested_at DESC);
CREATE INDEX idx_trips_status ON trips(status) WHERE status NOT IN ('COMPLETED', 'CANCELLED');
```

### PostgreSQL: пользователи

```sql
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    type            VARCHAR(10) NOT NULL,  -- 'rider' | 'driver'
    name            VARCHAR(255) NOT NULL,
    phone           VARCHAR(20) UNIQUE NOT NULL,
    email           VARCHAR(255),
    rating_avg      DECIMAL(3, 2) DEFAULT 5.00,
    rating_count    INTEGER DEFAULT 0,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE driver_profiles (
    user_id         BIGINT PRIMARY KEY REFERENCES users(id),
    license_plate   VARCHAR(20) NOT NULL,
    vehicle_model   VARCHAR(100),
    vehicle_color   VARCHAR(50),
    vehicle_type    VARCHAR(20),  -- economy, comfort, premium
    is_online       BOOLEAN DEFAULT FALSE,
    is_in_trip      BOOLEAN DEFAULT FALSE
);
```

### Redis: location и surge

```
# Позиции водителей (GEO)
drivers:active:moscow → GEO SET {driverId → (lon, lat)}

# Surge-множители (обновляются каждые 1-2 мин)
surge:{h3_cell} → "1.5"    TTL: 5 min

# Активные поездки водителей
driver:trip:{driverId} → tripId    TTL: 4 hours
```

### Масштабирование

| Компонент | Стратегия |
|-----------|-----------|
| **Location Service** | Шардирование Redis по городам/регионам |
| **Trip Service** | Шардирование PostgreSQL по `rider_id` |
| **Matching** | Stateless, горизонтальное масштабирование |
| **Kafka** | Партиции по `driverId` (ordering guarantee) |
| **ETA** | Кэширование предвычисленных ETA между H3 ячейками |

### Отказоустойчивость

- **Location Service:** если Redis-шард недоступен, matching в этом регионе деградирует, но не падает (fallback на соседние шарды)
- **Trip Service:** PostgreSQL с synchronous replication для active trips
- **Matching:** если не удалось найти водителя за 60 секунд — уведомить пассажира, предложить retry
- **Payment:** idempotency keys, retry с exponential backoff, saga pattern для сложных транзакций
- **GPS outage:** клиент кэширует маршрут, экстраполирует позицию

---

## 21.11 Примеры из практики

### Uber

- **H3:** гексагональная система индексации (open source)
- **Ringpop:** consistent hashing для распределения Location Service
- **Schemaless:** собственная NoSQL-система на MySQL (для trip data)
- **Peloton:** resource manager для инфраструктуры
- **13,000 trips/min** в пике (2023)
- **6.3 миллиарда** поездок в год

### Lyft

- **Amundsen:** data discovery (open source)
- **Matching:** использует линейное программирование для batch-оптимизации
- **AWS-native:** в отличие от Uber, полностью на AWS

### Яндекс.Такси

- **YT (YTsaurus):** собственная MapReduce система для аналитики
- **Catboost:** ML-модель для ETA (open source)
- **Surge:** собственная модель динамического ценообразования
- **Комбо-заказы:** объединение поездок нескольких пассажиров по пути
- **40+ стран**, 26 миллионов MAU (2023)

### Сравнение

| Аспект | Uber | Яндекс.Такси | Lyft |
|--------|------|-------------|------|
| Geo-индекс | H3 | Geohash + собств. | QuadTree |
| Matching | Batch (global opt.) | Greedy + ML | Batch (LP) |
| ETA | ML + Contraction H. | Catboost | ML + OSRM |
| Инфра | Multi-cloud | Yandex Cloud | AWS |
| Surge | Per H3 cell | Per zone | Per region |

---

[⬅ Cloud Storage](20-design-cloud-storage.md) | [Далее: LeetCode ➡](22-design-leetcode.md)

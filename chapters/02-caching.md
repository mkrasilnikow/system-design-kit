# Глава 2. Кэширование

> Кэширование — один из самых эффективных способов повышения производительности.  
> Суть: хранение результатов дорогостоящих операций в быстродоступной памяти.

---

## 2.1 Внутренний vs Внешний кэш

```mermaid
graph TD
    Client[Client] --> App1[App Instance 1]
    Client --> App2[App Instance 2]
    
    subgraph "In-Process Cache (L1)"
        App1 --> LC1[Caffeine<br/>~0 ms latency]
        App2 --> LC2[Caffeine<br/>~0 ms latency]
    end
    
    subgraph "Distributed Cache (L2)"
        LC1 -.->|miss| Redis[(Redis / Memcached<br/>~1-2 ms latency)]
        LC2 -.->|miss| Redis
    end
    
    subgraph "Database (L3)"
        Redis -.->|miss| DB[(PostgreSQL<br/>~5-50 ms latency)]
    end
```

### In-Process Cache (Caffeine)

```java
// Caffeine — рекомендуемый in-process кэш для Java
Cache<String, User> cache = Caffeine.newBuilder()
    .maximumSize(10_000)                   // макс. записей
    .expireAfterWrite(Duration.ofMinutes(5)) // TTL
    .expireAfterAccess(Duration.ofMinutes(1)) // idle timeout
    .recordStats()                          // для мониторинга
    .build();

// Синхронное получение с загрузкой при промахе
User user = cache.get(userId, key -> userRepository.findById(key));

// Проверка hit rate
CacheStats stats = cache.stats();
double hitRate = stats.hitRate(); // должен быть > 0.8
```

### Distributed Cache (Redis + Spring)

```java
@Configuration
@EnableCaching
public class RedisConfig {
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeValuesWith(
                SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()));
        return RedisCacheManager.builder(cf)
            .cacheDefaults(config)
            .build();
    }
}

@Service
public class UserService {
    @Cacheable(value = "users", key = "#userId")
    public User getUserById(String userId) {
        return userRepository.findById(userId).orElseThrow();
    }
    
    @CacheEvict(value = "users", key = "#userId")
    public void updateUser(String userId, UpdateRequest req) {
        // при обновлении — инвалидируем кэш
    }
}
```

---

## 2.2 Cache Hit Rate и эффективность

```
Hit Rate = Cache Hits / (Cache Hits + Cache Misses)

Хороший Hit Rate: > 80%
Отличный Hit Rate: > 95%
```

Если Hit Rate низкий — причины:
- **Кэш слишком мал** → увеличить `maximumSize`
- **TTL слишком короткий** → увеличить время жизни
- **Данные слишком уникальны** → кэшировать на более высоком уровне (агрегаты)
- **Cold start** → pre-warm кэш при старте

---

## 2.3 Negative Caching (Кэширование ошибок)

```mermaid
sequenceDiagram
    participant C as Client
    participant Cache as Redis
    participant DB as PostgreSQL

    C->>Cache: GET user:999
    Cache-->>C: MISS
    C->>DB: SELECT * FROM users WHERE id=999
    DB-->>C: NOT FOUND
    C->>Cache: SET user:999 = NULL (TTL=60s)
    
    Note over C,Cache: Следующие 60 секунд
    C->>Cache: GET user:999
    Cache-->>C: NULL (не идём в DB!)
```

Без negative caching злоумышленник может запрашивать несуществующие ключи, каждый раз нагружая базу (**cache penetration attack**).

```java
@Cacheable(value = "users", key = "#userId", unless = "#result == null")
// ❌ НЕПРАВИЛЬНО — null не кэшируется, каждый запрос идёт в DB

// ✅ ПРАВИЛЬНО — оборачиваем в Optional или специальный объект
@Cacheable(value = "users", key = "#userId")
public Optional<User> findUser(String userId) {
    return userRepository.findById(userId); // Optional.empty() тоже кэшируется
}
```

---

## 2.4 Thundering Herd Problem

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant T2 as Thread 2
    participant T3 as Thread N...
    participant Cache as Redis
    participant DB as PostgreSQL

    Note over Cache: TTL для ключа "hot:data" истёк!
    
    par Все одновременно
        T1->>Cache: GET hot:data → MISS
        T2->>Cache: GET hot:data → MISS
        T3->>Cache: GET hot:data → MISS
    end
    
    par Все идут в DB
        T1->>DB: SELECT ... 💥
        T2->>DB: SELECT ... 💥
        T3->>DB: SELECT ... 💥
    end
    
    Note over DB: Нагрузка × N!
```

### Решение 1: Distributed Lock

```java
public User getUserCached(String userId) {
    String cacheKey = "user:" + userId;
    User cached = redisTemplate.opsForValue().get(cacheKey);
    if (cached != null) return cached;

    String lockKey = "lock:" + cacheKey;
    RLock lock = redisson.getLock(lockKey);
    try {
        // Только один поток обновляет кэш
        if (lock.tryLock(5, 10, TimeUnit.SECONDS)) {
            // Double-check после получения блокировки
            cached = redisTemplate.opsForValue().get(cacheKey);
            if (cached != null) return cached;

            User user = userRepository.findById(userId).orElseThrow();
            redisTemplate.opsForValue().set(cacheKey, user, Duration.ofMinutes(5));
            return user;
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    } finally {
        if (lock.isHeldByCurrentThread()) lock.unlock();
    }
    // Если не получили lock — fallback в DB
    return userRepository.findById(userId).orElseThrow();
}
```

### Решение 2: Probabilistic Early Expiration

```java
// Каждый запрос с вероятностью обновляет кэш ДО истечения TTL
public User getUserWithEarlyRefresh(String userId) {
    String key = "user:" + userId;
    UserWithExpiry entry = redisTemplate.opsForValue().get(key);
    
    if (entry != null) {
        long ttlRemaining = entry.expiresAt - System.currentTimeMillis();
        double probability = Math.exp(-ttlRemaining / 30_000.0); // beta = 30s
        
        if (Math.random() < probability) {
            // Обновляем в фоне
            CompletableFuture.runAsync(() -> refreshCache(userId));
        }
        return entry.user;
    }
    return refreshCache(userId);
}
```

---

## 2.5 Алгоритмы вытеснения (Eviction Policies)

```mermaid
graph TD
    subgraph "LRU — Least Recently Used"
        direction LR
        LRU1[A используется часто] 
        LRU2[B используется редко]
        LRU3[C не используется давно ❌]
    end
    
    subgraph "LFU — Least Frequently Used"
        direction LR
        LFU1[A: 100 обращений]
        LFU2[B: 5 обращений]
        LFU3[C: 1 обращение ❌]
    end
    
    subgraph "FIFO — First In First Out"
        direction LR
        FIFO1[A: добавлен 3 мин назад ❌]
        FIFO2[B: добавлен 2 мин назад]
        FIFO3[C: добавлен 1 мин назад]
    end
```

| Алгоритм | Принцип | Когда использовать | Сложность |
|----------|---------|-------------------|-----------|
| **LRU** | Удаляет наименее недавно использованный | Универсальный, по умолчанию | O(1) с HashMap + LinkedList |
| **LFU** | Удаляет наименее часто используемый | Есть явные «горячие» ключи | O(1) с двумя HashMap |
| **FIFO** | Удаляет самый старый | Данные с коротким TTL | O(1) очередь |
| **SLRU** | Два сегмента: probation + protected | Защита от cache pollution | Средняя |
| **2Q** | Входной FIFO + основной LRU | Устойчивость к scan-атакам | Средняя |
| **MRU** | Удаляет самый недавний | Циклический / sequential доступ | O(1) |
| **Random** | Случайный элемент | Нет явного паттерна | O(1) |
| **Clock** | Аппроксимация LRU с bit reference | OS page replacement | O(1) amortized |
| **Белади (OPT)** | Удаляет элемент, не нужный дольше всех | Теоретический оптимум, невозможен на практике | — |

---

## 2.6 Стратегии инвалидации

```mermaid
graph TD
    subgraph "По TTL"
        TTL1[Запись в кэш<br/>TTL=5min] -->|5 мин| TTL2[Автоудаление]
    end
    
    subgraph "По событию"
        EV1[Update в DB] -->|CDC / Event| EV2[Инвалидация кэша]
    end
    
    subgraph "Версионирование"
        VER1["user:42:v1"] -->|update| VER2["user:42:v2"]
        VER1 -.->|вытесняется сам| GONE[🗑]
    end
    
    subgraph "Тегирование"
        TAG1["user:42 [tag:users]"] 
        TAG2["user:43 [tag:users]"]
        TAG3[Invalidate tag:users] --> TAG1
        TAG3 --> TAG2
    end
```

| Стратегия | Плюсы | Минусы |
|-----------|-------|--------|
| **TTL** | Простота, автоматическая очистка | Устаревшие данные до истечения |
| **По событию** | Быстрая актуализация | Сложность реализации |
| **Версионирование** | Нет явного удаления | Накопление старых версий |
| **Тегирование** | Групповая инвалидация | Overhead на хранение тегов |

---

## 2.7 Паттерны взаимодействия с кэшем

### Cache-Aside (Lazy Loading)

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB
    
    App->>Cache: 1. GET key
    alt Cache HIT
        Cache-->>App: 2a. Данные ✅
    else Cache MISS
        Cache-->>App: 2b. null
        App->>DB: 3. SELECT ...
        DB-->>App: 4. Данные
        App->>Cache: 5. SET key = данные
    end
```

**Самый популярный паттерн.** Приложение управляет кэшем явно.

### Read-Through / Write-Through

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB
    
    Note over App,Cache: Read-Through
    App->>Cache: 1. GET key
    Cache->>DB: 2. SELECT (кэш сам ходит в DB!)
    DB-->>Cache: 3. Данные
    Cache-->>App: 4. Данные + сохранено в кэш
    
    Note over App,Cache: Write-Through
    App->>Cache: 5. SET key = value
    Cache->>DB: 6. UPDATE ... (синхронно)
    DB-->>Cache: 7. OK
    Cache-->>App: 8. OK
```

**Кэш берёт на себя ответственность** за взаимодействие с DB.

### Write-Behind (Write-Back)

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant Queue
    participant DB
    
    App->>Cache: 1. SET key = value
    Cache-->>App: 2. OK (мгновенно!)
    Cache->>Queue: 3. Асинхронная запись
    Queue->>DB: 4. Batch INSERT/UPDATE
    
    Note over Cache,DB: ⚠️ Риск потери данных<br/>при падении кэша до flush
```

| Паттерн | Latency чтения | Latency записи | Консистентность | Сложность |
|---------|---------------|----------------|-----------------|-----------|
| **Cache-Aside** | Средняя (cold miss) | N/A (пишет в DB) | Eventual | Низкая |
| **Read/Write-Through** | Низкая | Высокая (синхронно) | Strong | Средняя |
| **Write-Behind** | Низкая | Очень низкая | Eventual, риск потери | Высокая |

---

## 2.8 Многоуровневый кэш (Multi-Layer Cache)

```mermaid
graph TD
    Client[Client Request] --> L1
    
    subgraph "L1: In-Process (Caffeine)"
        L1[Latency: ~0 ms<br/>Size: 10K entries<br/>TTL: 1 min]
    end
    
    L1 -->|miss| L2
    
    subgraph "L2: Distributed (Redis)"
        L2[Latency: ~1-2 ms<br/>Size: 1M entries<br/>TTL: 10 min]
    end
    
    L2 -->|miss| L3
    
    subgraph "L3: Database"
        L3[Latency: 5-50 ms]
    end
```

```java
@Component
public class MultiLayerCache<K, V> {
    private final Cache<K, V> localCache;  // Caffeine
    private final RedisTemplate<K, V> redis;
    private final Function<K, V> dbLoader;

    public V get(K key) {
        // L1
        V value = localCache.getIfPresent(key);
        if (value != null) return value;
        
        // L2
        value = redis.opsForValue().get(key);
        if (value != null) {
            localCache.put(key, value); // backfill L1
            return value;
        }
        
        // L3
        value = dbLoader.apply(key);
        redis.opsForValue().set(key, value, Duration.ofMinutes(10)); // fill L2
        localCache.put(key, value);                                   // fill L1
        return value;
    }
}
```

---

[⬅ Свойства систем](01-system-properties.md) | [Далее: API Design ➡](03-api-design.md)

# Глава 2. Кэширование

> Кэширование — один из самых эффективных способов повышения производительности.
> Суть: хранение результатов дорогостоящих операций в быстродоступной памяти.

---

## 2.1 Внутренний vs Внешний кэш

Выбор между in-process (внутренним) и distributed (внешним) кэшем — одно из первых архитектурных решений при проектировании кэширования. In-process кэш живёт в памяти процесса приложения, обращение к нему не требует сетевого вызова — latency практически нулевая (~0 ns overhead сверх обращения к RAM). Однако каждый инстанс приложения содержит свою копию кэша: данные не разделяются между инстансами, что ведёт к дублированию и потенциальной inconsistency. При горизонтальном масштабировании (10+ инстансов) это становится проблемой: один инстанс может инвалидировать запись, а другой продолжит отдавать старые данные.

Distributed кэш (Redis, Memcached) — единое хранилище, доступное всем инстансам. Данные консистентны, объём кэша значительно больше (не ограничен heap одного процесса). Но каждое обращение — это сетевой вызов (~1-2 ms), сериализация/десериализация, и зависимость от доступности кэш-кластера. На практике лучшее решение — многоуровневый кэш (L1 in-process + L2 distributed): горячие данные хранятся локально, а при промахе — запрос идёт в Redis, и только при промахе в Redis — в базу данных.

Когда использовать in-process: справочные данные (конфигурация, словари, catalog), которые редко меняются и помещаются в память. Когда distributed: пользовательские данные, сессии, результаты поиска — то, что должно быть общим для всех инстансов и быстро инвалидироваться.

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

### Best practices

- **Мониторьте hit rate каждого уровня отдельно** — L1 hit rate 95% + L2 hit rate 80% дают совокупный miss rate ~1%
- **Устанавливайте TTL L1 короче, чем L2** — L1 = 1 мин, L2 = 10 мин; это снижает inconsistency между инстансами
- **Ограничивайте размер in-process кэша** — слишком большой Caffeine кэш увеличивает GC pressure и может вызывать паузы
- **Используйте Redis Cluster для масштабирования** — один Redis-инстанс ограничен ~25GB эффективной памяти; кластер позволяет шардировать данные
- **Настройте serialization** — избегайте Java serialization (медленный, небезопасный); используйте JSON или Protobuf
- **Подписывайтесь на Redis Pub/Sub для инвалидации L1** — при обновлении записи в Redis рассылайте уведомление, чтобы все инстансы очистили L1

### Примеры из реальных компаний

- **Facebook TAO** — это распределённый кэш для социального графа. TAO хранит объекты (пользователи, посты) и ассоциации (друзья, лайки) в Memcached-кластерах, с MySQL как persistent storage. TAO обслуживает миллиарды запросов в секунду с latency < 1ms. Ключевая идея — read-through cache с write-through инвалидацией: при записи в MySQL кэш обновляется синхронно, реплики получают инвалидацию асинхронно.
- **Twitter Twemcache** — форк Memcached, оптимизированный для workload Twitter. Основное улучшение — более эффективное управление памятью (slab rebalancing) и поддержка structured logging для диагностики проблем. Twitter хранит в кэше таймлайны, счётчики и результаты поиска.
- **Netflix EVCache** — распределённый кэш на базе Memcached, развёрнутый в нескольких AWS-регионах. EVCache реплицирует данные между регионами для disaster recovery. Netflix кэширует всё: каталог фильмов, рекомендации, пользовательские настройки — суммарно триллионы обращений в день.

---

## 2.2 Cache Hit Rate и эффективность

Hit rate — главная метрика эффективности кэша. Она показывает, какой процент запросов обслуживается кэшем без обращения к более медленному хранилищу. Hit rate напрямую влияет на latency и нагрузку на базу данных. Если hit rate = 95%, база получает только 5% от всего трафика. Если hit rate падает до 50%, нагрузка на базу увеличивается в 10 раз — это может привести к каскадному отказу.

Анализ hit rate нужно проводить не только в среднем, но и по сегментам: по ключам, по времени суток, по типу данных. Часто бывает, что глобальный hit rate 90%, но для конкретного набора ключей (например, «длинный хвост» уникальных запросов) hit rate 10%. Такие ключи лучше не кэшировать или кэшировать на более высоком уровне абстракции (агрегированные результаты).

Cold start — особая проблема при деплое новых инстансов или перезапуске Redis. Сразу после старта кэш пуст, и все запросы идут в БД. Для критичных систем применяют cache warming: при старте приложения предварительно загружаются самые популярные ключи. Это можно сделать из логов запросов или из отдельного хранилища «горячих ключей».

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

### Best practices

- **Отслеживайте hit rate в Grafana/Prometheus** — настройте алерт, если hit rate падает ниже 70%
- **Разделяйте кэши по назначению** — отдельный кэш для users, отдельный для products; это упрощает мониторинг и настройку TTL
- **Cache warming при деплое** — загружайте top-1000 ключей из логов запросов предыдущего инстанса
- **Не кэшируйте то, что не повторяется** — одноразовые запросы (по уникальному correlation ID) загрязняют кэш и снижают hit rate
- **A/B тестируйте TTL** — оптимальный TTL зависит от частоты обновления данных и допустимой staleness

### Примеры из реальных компаний

- **Amazon** мониторит hit rate ElastiCache-кластеров в реальном времени. При падении hit rate ниже порога автоматически увеличивается количество нод в кластере (auto-scaling). Для Prime Day кэши прогреваются за несколько часов до начала распродажи.
- **Pinterest** достигает hit rate 99%+ для кэша пинов, используя многоуровневый подход: локальный кэш (Caffeine) → Memcached → MySQL. Ключевой инсайт — пины редко меняются после создания, поэтому длинный TTL безопасен.
- **GitHub** при деплое новой версии использует progressive rollout: новые инстансы медленно получают трафик (canary), что позволяет кэшу прогреться до полной нагрузки.

---

## 2.3 Negative Caching (Кэширование ошибок)

Negative caching — это кэширование факта отсутствия данных. Без него каждый запрос к несуществующему ключу проходит через весь стек до базы данных. В обычных условиях это приемлемо, но при целенаправленной атаке (cache penetration) злоумышленник генерирует запросы к гарантированно несуществующим ключам (например, отрицательные ID), каждый из которых нагружает БД. Если атака достаточно масштабная, база данных может упасть, утащив за собой всю систему.

Решение простое: при получении «NOT FOUND» из БД кэшировать специальное значение (null, Optional.empty(), sentinel object) с коротким TTL (30-120 секунд). Следующие запросы к тому же ключу получат ответ из кэша. Важно использовать короткий TTL для negative cache: если данные будут созданы позже, пользователь не должен долго ждать. Альтернативный подход — Bloom filter перед кэшем: он с вероятностной точностью отвечает, существует ли ключ вообще, и отсекает заведомо несуществующие ключи без обращения к кэшу или БД.

Дополнительная защита — ограничение количества уникальных ключей в negative cache. Если злоумышленник генерирует миллионы уникальных несуществующих ключей, negative cache может переполниться и вытеснить полезные записи. Решение: rate limiting на уровне API Gateway по IP/user + Bloom filter фиксированного размера.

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

### Best practices

- **Используйте короткий TTL для negative cache** — 30-120 секунд; данные могут быть созданы
- **Рассмотрите Bloom filter** — для очень большого пространства ключей Bloom filter эффективнее, чем кэширование каждого отсутствующего ключа
- **Ограничивайте размер negative cache** — не позволяйте negative entries вытеснять positive entries
- **Валидируйте ключи на входе** — если ID должен быть UUID, отсекайте невалидные запросы на уровне API Gateway
- **Логируйте ratio negative/positive** — высокий ratio может указывать на атаку или баг в клиенте

### Примеры из реальных компаний

- **Facebook** использует Bloom filter перед TAO cache для отсечения запросов к несуществующим объектам. При миллиардах запросов в секунду даже 0.1% «пустых» запросов создаёт серьёзную нагрузку на MySQL.
- **Cloudflare** кэширует DNS-ответы NXDOMAIN (домен не существует) с TTL, указанным в SOA-записи. Это предотвращает повторные запросы к авторитетным DNS-серверам для несуществующих доменов.
- **Amazon DynamoDB** внутренне использует negative caching для запросов к несуществующим partition keys, чтобы снизить нагрузку на storage nodes.

---

## 2.4 Thundering Herd Problem

Thundering herd (проблема «громового стада») возникает, когда TTL популярного ключа истекает, и сотни или тысячи запросов одновременно обнаруживают промах кэша и идут в базу данных. Вместо одного запроса к БД происходит N одинаковых запросов, где N — количество одновременных клиентов. Для «горячих» ключей (популярный товар, главная страница, данные знаменитости) N может быть тысячами. Результат — spike нагрузки на БД, который может вызвать каскадный отказ.

Проблема усугубляется тем, что thundering herd может быть самовосстанавливающимся: когда первый запрос обновляет кэш, нагрузка падает. Но если БД не справилась и отвечает с ошибками, кэш не обновляется, и следующая волна запросов снова идёт в БД — образуется порочный круг. Обнаружить thundering herd можно по характерному паттерну в метриках: периодические spike-и нагрузки на БД с интервалом, совпадающим с TTL кэша.

Как обнаружить thundering herd: мониторьте метрику «количество одновременных DB-запросов по одному и тому же ключу». Если видите, что один ключ генерирует > 10 одновременных запросов к БД — это thundering herd. Инструменты: добавьте в cache-miss лог запись с ключом и timestamp, затем агрегируйте по ключу с окном в 1 секунду.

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

### Best practices

- **Используйте distributed lock для критичных ключей** — Redisson, Redis SETNX, или ZooKeeper
- **Probabilistic early expiration для high-throughput** — не создаёт bottleneck на lock, но менее детерминирован
- **Stale-while-revalidate** — отдавайте устаревшие данные, пока один поток обновляет кэш; для большинства сценариев stale данные за несколько секунд допустимы
- **Разнесите TTL** — добавляйте случайный jitter к TTL (например, 5 мин + random(0-60s)); это предотвращает одновременную экспирацию множества ключей
- **Используйте background refresh** — отдельный поток/cron обновляет горячие ключи до истечения TTL
- **Мониторьте DB query rate per key** — настройте алерт на spike одинаковых запросов

### Примеры из реальных компаний

- **Instagram** столкнулся с thundering herd при кэшировании данных профилей знаменитостей (миллионы подписчиков просматривают профиль одновременно). Решение — lease-based подход: при cache miss только первый запрос получает «lease» (право загрузки из БД), остальные ждут или получают stale-данные. Это уменьшило пиковую нагрузку на PostgreSQL в 100 раз.
- **Memcached at Facebook** реализует механизм «lease»: при cache miss возвращается специальный lease token, и только запрос с этим токеном может записать значение обратно в кэш. Остальные запросы либо ждут (с коротким timeout), либо получают stale-данные.
- **Reddit** сталкивается с thundering herd на популярных постах. Их решение — pre-computation: горячие посты обновляются в кэше background-воркером каждые N секунд, не дожидаясь истечения TTL.
- **Wikipedia** использует Varnish с grace mode: при истечении TTL один backend-запрос обновляет контент, остальные клиенты получают stale-версию из кэша.

---

## 2.5 Алгоритмы вытеснения (Eviction Policies)

Когда кэш заполнен и нужно добавить новую запись, алгоритм вытеснения решает, какую существующую запись удалить. Выбор алгоритма существенно влияет на hit rate и, как следствие, на производительность всей системы. Неправильный алгоритм может привести к тому, что кэш будет вытеснять полезные данные и хранить бесполезные — эффект, известный как cache pollution.

LRU (Least Recently Used) — самый популярный алгоритм, используемый по умолчанию в большинстве систем. Он хорошо работает, когда доступ к данным имеет temporal locality: если данные были запрошены недавно, вероятно, будут запрошены снова. Однако LRU уязвим к scan-атакам: если пройтись по большому набору данных один раз (full table scan, batch job), все «горячие» записи будут вытеснены. Для защиты от этого используют SLRU (Segmented LRU): записи сначала попадают в probation-сегмент и только при повторном доступе переходят в protected-сегмент.

LFU (Least Frequently Used) вытесняет записи с наименьшим количеством обращений. Он отлично подходит для workload-ов с ярко выраженными «горячими» ключами (top-100 товаров, профили знаменитостей). Но у LFU есть проблема: элементы, которые были популярны давно, но уже неактуальны, могут «застрять» в кэше из-за высокого счётчика. Решение — time-decay: счётчик постепенно уменьшается со временем. Именно так работает TinyLFU в Caffeine, который считается state-of-the-art для in-process кэширования.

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

### Когда использовать каждый алгоритм — практические сценарии

| Сценарий | Рекомендуемый алгоритм | Почему |
|----------|----------------------|--------|
| Кэш пользовательских сессий | **LRU** | Неактивные сессии вытесняются первыми |
| Каталог товаров e-commerce | **LFU / W-TinyLFU** | Топ-товары должны оставаться, редкие — вытесняться |
| DNS-кэш | **TTL-based + LRU** | Записи имеют собственный TTL, LRU как fallback |
| Batch processing / ETL | **FIFO** | Данные обрабатываются последовательно, повторный доступ маловероятен |
| Кэш страниц OS | **Clock (аппроксимация LRU)** | Эффективен по CPU, хорошо работает для page replacement |
| CDN-кэш статики | **LFU с decay** | Популярный контент остаётся, вирусный контент со временем вытесняется |

### Best practices

- **По умолчанию выбирайте W-TinyLFU (Caffeine)** — он сочетает преимущества LRU и LFU и показывает лучший hit rate в большинстве сценариев
- **Redis по умолчанию использует approximated LRU** — для включения LFU используйте `maxmemory-policy allkeys-lfu` (доступно с Redis 4.0)
- **Тестируйте на реальном трафике** — запишите access log и проверьте hit rate разных алгоритмов с помощью симулятора
- **Для Redis: не используйте noeviction в production** — при заполнении памяти Redis начнёт отвергать записи, что может сломать приложение
- **Отслеживайте eviction rate** — высокий eviction rate означает, что кэш слишком мал для рабочего набора данных

### Примеры из реальных компаний

- **Caffeine (используется в Spring, Apache Spark, Neo4j)** реализует Window-TinyLFU — адаптивный алгоритм, который комбинирует admission filter (TinyLFU на основе count-min sketch) с LRU eviction. Benchmark-и показывают, что W-TinyLFU превосходит LRU на 5-30% по hit rate.
- **Redis** с версии 4.0 поддерживает LFU policy с configurable decay factor (`lfu-decay-time`). Facebook использует Redis LFU для кэширования результатов ML-моделей, где есть чёткое различие между «горячими» и «холодными» предсказаниями.
- **CDN Akamai** использует собственный адаптивный алгоритм, который учитывает размер объектов: большие редко запрашиваемые файлы вытесняются первыми, потому что они занимают место, которое могло бы обслужить сотни мелких популярных объектов.

---

## 2.6 Стратегии инвалидации

Инвалидация кэша — одна из «двух сложных задач в компьютерных науках» (наряду с наименованием вещей и ошибками на единицу). Суть проблемы: когда данные в источнике (БД) изменились, кэш содержит устаревшую версию. Если не инвалидировать вовремя — пользователи видят старые данные. Если инвалидировать слишком агрессивно — теряется смысл кэширования.

TTL-based инвалидация — самая простая: каждая запись автоматически удаляется через заданное время. Подходит для данных, где допустима временная staleness (каталог товаров, профили пользователей). Инвалидация по событию (event-driven) — более точная: при изменении данных в БД отправляется событие (через Kafka, CDC, или application-level event), которое инвалидирует соответствующий ключ в кэше. Это даёт near-real-time актуальность, но сложнее в реализации и требует надёжной доставки событий.

Версионирование — элегантный подход, при котором ключ кэша содержит номер версии. При обновлении данных создаётся новая версия ключа, а старая вытесняется естественным образом через TTL или eviction. Преимущество — нет необходимости явно удалять старую запись, что устраняет race condition при инвалидации. Тегирование позволяет группировать записи и инвалидировать их разом: например, при изменении цен на категорию товаров инвалидируются все записи с тегом «prices:electronics».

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

### Best practices

- **Комбинируйте TTL + event-driven** — TTL как safety net, события для быстрой инвалидации; если событие потеряется, TTL гарантирует, что данные не будут stalе вечно
- **Используйте CDC (Change Data Capture)** для event-driven инвалидации — Debezium + Kafka читает binlog MySQL/PostgreSQL WAL и генерирует события без изменений в application code
- **Будьте осторожны с каскадной инвалидацией** — изменение одного объекта может инвалидировать тысячи кэш-записей (например, изменение имени пользователя → все посты, комментарии)
- **Инвалидируйте, а не обновляйте** — при изменении данных удаляйте ключ из кэша (delete), а не записывайте новое значение (set); это проще и устраняет race condition
- **Используйте версию схемы в ключе** — при изменении структуры данных меняйте префикс ключа (v1:user:42 → v2:user:42); это предотвращает deserialization errors

### Примеры из реальных компаний

- **Facebook** использует McRouter (роутер для Memcached) с механизмом инвалидации через MySQL replication stream. Когда данные меняются в MySQL, mcsqueal daemon читает binlog и отправляет инвалидации в Memcached-кластеры по всем регионам.
- **Amazon** в DynamoDB Accelerator (DAX) применяет write-through инвалидацию: при записи в DynamoDB данные автоматически обновляются в DAX. TTL используется как дополнительная защита.
- **Shopify** использует тегирование для инвалидации кэша витрины: при обновлении товара инвалидируются все страницы с тегом этого товара (страница товара, категория, поиск, главная).

---

## 2.7 Паттерны взаимодействия с кэшем

Паттерн взаимодействия определяет, кто управляет кэшем — приложение или сам кэш-слой. Это фундаментальное архитектурное решение, которое влияет на consistency, latency и сложность кода. Неправильный выбор паттерна может привести к трудно отлаживаемым race condition, потере данных или неэффективному использованию кэша.

При выборе паттерна нужно учитывать: какой тип workload доминирует (read-heavy vs write-heavy), какая модель consistency требуется, допустима ли потеря данных, и кто владеет кодом (можно ли модифицировать ORM/framework). Для большинства веб-приложений с read-heavy workload оптимален Cache-Aside. Для систем с высокой частотой записи и допустимой eventual consistency — Write-Behind. Для систем, где кэш должен быть прозрачным для приложения — Read/Write-Through.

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

**Самый популярный паттерн.** Приложение управляет кэшем явно. Приложение сначала проверяет кэш; при промахе загружает данные из БД и самостоятельно записывает в кэш. Этот паттерн даёт полный контроль над тем, что кэшируется и когда. Недостаток — дублирование логики кэширования во всех сервисах и потенциальная inconsistency при concurrent updates (две записи могут создать race condition).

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

**Кэш берёт на себя ответственность** за взаимодействие с DB. Приложение работает только с кэшем, не зная о существовании БД. Read-Through: при промахе кэш сам загружает данные из источника. Write-Through: при записи кэш синхронно пишет и к себе, и в БД. Преимущество — приложение проще (нет логики cache miss), consistency гарантируется. Недостаток Write-Through — повышенная latency записи (ждём подтверждения от БД).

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

Write-Behind (Write-Back) — самый быстрый паттерн для записи. Приложение пишет только в кэш и сразу получает ответ. Кэш асинхронно накапливает записи и batch-ом отправляет их в БД. Это резко снижает latency записи и нагрузку на БД (10 записей сливаются в один batch UPDATE). Но есть серьёзный risk: если кэш упадёт до flush, данные будут потеряны. Поэтому Write-Behind используют для некритичных данных (аналитика, счётчики, метрики) или с дополнительным WAL (write-ahead log).

| Паттерн | Latency чтения | Latency записи | Консистентность | Сложность |
|---------|---------------|----------------|-----------------|-----------|
| **Cache-Aside** | Средняя (cold miss) | N/A (пишет в DB) | Eventual | Низкая |
| **Read/Write-Through** | Низкая | Высокая (синхронно) | Strong | Средняя |
| **Write-Behind** | Низкая | Очень низкая | Eventual, риск потери | Высокая |

### Best practices

- **Cache-Aside — выбор по умолчанию** для большинства веб-приложений; он прост, гибок и не создаёт жёсткой зависимости от кэша
- **Write-Through используйте для данных, где consistency критична** — заказы, баланс, инвентарь; latency записи выше, но данные всегда консистентны
- **Write-Behind только для некритичных данных** — views count, analytics, logging; потеря нескольких секунд данных допустима
- **Не смешивайте паттерны для одного entity** — если users используют Cache-Aside, не переключайтесь на Write-Through для отдельных полей
- **При Cache-Aside инвалидируйте (delete), а не обновляйте (set)** — это предотвращает race condition при конкурентных записях
- **Тестируйте failover** — что происходит, когда Redis недоступен? Приложение должно работать (медленнее), а не падать

### Примеры из реальных компаний

- **Amazon ElastiCache** рекомендует Cache-Aside (Lazy Loading) как основной паттерн и предоставляет built-in поддержку Write-Through для DynamoDB через DAX. В документации Amazon подробно описаны trade-offs: Lazy Loading не заполняет кэш данными, которые не запрашиваются, что экономит память, но первый запрос всегда медленный (cold miss).
- **Netflix** использует EVCache (Memcached-based) с паттерном Cache-Aside. При записи в Cassandra данные инвалидируются в EVCache. Netflix не использует Write-Through, потому что Cassandra eventual consistent — Write-Through не добавил бы гарантий.
- **Uber** применяет Write-Behind для обновления позиций водителей: координаты записываются в Redis с высокой частотой (каждые 4 секунды от каждого водителя), а Redis асинхронно сливает данные в Cassandra для хранения. Потеря нескольких обновлений координат допустима.
- **LinkedIn** использует Read-Through Caching через Espresso (их собственная БД), где кэш встроен в storage layer и приложение не управляет кэшированием явно.

---

## 2.8 Многоуровневый кэш (Multi-Layer Cache)

Многоуровневый кэш — стандартная архитектура для высоконагруженных систем. Идея заимствована из архитектуры CPU (L1/L2/L3 cache): каждый уровень больше, медленнее и дешевле предыдущего. L1 (in-process) обслуживает самые горячие запросы с нулевой latency. L2 (distributed cache) хранит больший объём данных с latency 1-2ms. L3 (database) — источник истины с latency 5-50ms.

Ключевая сложность многоуровневого кэша — поддержание consistency между уровнями. Когда данные обновляются в БД, нужно инвалидировать и L2 (Redis), и L1 (Caffeine на каждом инстансе). С L2 это просто (один Redis-кластер). С L1 сложнее: нужно уведомить все инстансы приложения. Обычно для этого используют Redis Pub/Sub или Kafka: при инвалидации ключа в Redis отправляется сообщение, и каждый инстанс удаляет ключ из своего L1.

При проектировании важно правильно настроить TTL на каждом уровне: L1 TTL должен быть значительно короче L2 TTL. Типичная конфигурация: L1 = 30-60 секунд, L2 = 5-10 минут. Это обеспечивает баланс между производительностью и свежестью данных. Максимальная staleness = L1 TTL (в худшем случае инстанс прочитал данные из L1 за 1 ms до экспирации).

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

### Best practices

- **L1 TTL < L2 TTL** — всегда; типично L1 = 1 мин, L2 = 10 мин
- **Используйте Redis Pub/Sub для инвалидации L1** — при удалении ключа из L2 рассылайте сообщение всем инстансам
- **Ограничивайте L1 по размеру, а не только по TTL** — предотвращает OOM при неожиданном росте рабочего набора
- **Мониторьте hit rate на каждом уровне отдельно** — это помогает понять, какой уровень недоразмерен
- **Graceful degradation** — если Redis недоступен, приложение должно работать с увеличенной нагрузкой на БД; L1 продолжает работать
- **Не кэшируйте в L1 большие объекты** — они увеличивают GC pressure; для объектов > 1MB используйте только L2

### Примеры из реальных компаний

- **Wikipedia** использует трёхуровневый кэш: Varnish (HTTP cache, L1) → Memcached (application cache, L2) → MariaDB (database, L3). Varnish обслуживает ~90% запросов, Memcached — ~9%, и только ~1% доходит до базы данных.
- **Netflix** применяет аналогичную схему: EVCache (L1 in-region Memcached) → EVCache (L2 cross-region) → Cassandra. В каждом регионе есть свой кэш-кластер, а cross-region replication обеспечивает disaster recovery.
- **Alibaba** во время Singles' Day (11.11, крупнейшая распродажа в мире) использует четырёхуровневый кэш: JVM cache → Tair (distributed) → HBase → MySQL. Это позволяет обрабатывать пиковые 500K+ заказов в секунду.

---

[⬅ Свойства систем](01-system-properties.md) | [Далее: API Design ➡](03-api-design.md)

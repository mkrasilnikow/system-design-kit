# Глава 12. Архитектура информационных систем

> Выбор архитектуры определяет скорость разработки, масштабируемость, отказоустойчивость и стоимость эксплуатации системы на годы вперёд.

Архитектура — это не просто выбор между монолитом и микросервисами. Это набор решений о том, как компоненты системы взаимодействуют, как обнаруживают друг друга, как обрабатывают отказы, и как команды организуют свою работу. Закон Конвея гласит: организации проектируют системы, которые копируют структуру коммуникации самой организации. Amazon с его "two-pizza teams" (команда, которую можно накормить двумя пиццами) создал архитектуру из сотен независимых микросервисов. Shopify, напротив, выбрал модульный монолит, потому что их организационная структура это позволяет.

В этой главе мы рассмотрим не только основные архитектурные стили, но и паттерны, необходимые для их работы: Service Discovery, API Gateway, Service Mesh. Также обсудим стратегии миграции и типичные антипаттерны.

---

## 12.1 Модели взаимодействия

```mermaid
graph LR
    subgraph "Client-Server"
        CS_C[Client] -->|Request| CS_S[Server]
        CS_S -->|Response| CS_C
    end

    subgraph "P2P (Peer-to-Peer)"
        P1[Peer A] <--> P2[Peer B]
        P2 <--> P3[Peer C]
        P1 <--> P3
    end
```

**Client-Server** — доминирующая модель для веб-приложений. Клиент (браузер, мобильное приложение) отправляет запрос серверу, который обрабатывает его и возвращает ответ. Сервер может быть монолитом, набором микросервисов за load balancer или serverless функцией. Преимущества: централизованное управление данными, простая авторизация, контроль бизнес-логики. Недостатки: сервер — потенциальное узкое место (bottleneck), требует масштабирования при росте нагрузки.

**P2P (Peer-to-Peer)** — каждый узел одновременно клиент и сервер. BitTorrent использует P2P для распределения файлов: чем больше пользователей скачивают файл, тем быстрее он распространяется (в противоположность client-server, где нагрузка растёт). WebRTC обеспечивает P2P видеозвонки в браузере. Блокчейн-сети (Bitcoin, Ethereum) — P2P системы без центрального сервера. На практике многие "P2P" системы гибридные: BitTorrent использует tracker-серверы для обнаружения пиров, WebRTC — STUN/TURN серверы для установки соединения.

---

## 12.2 Монолит vs SOA vs Микросервисы

```mermaid
graph TD
    subgraph "Монолит"
        M[Единое приложение<br/>Одна DB<br/>Один деплой]
    end

    subgraph "SOA"
        S1[Service A] <-->|ESB| S2[Service B]
        S1 <-->|ESB| S3[Service C]
        ESB[Enterprise Service Bus]
    end

    subgraph "Микросервисы"
        MS1[User Service<br/>PostgreSQL] -->|REST/gRPC| MS2[Order Service<br/>MongoDB]
        MS2 -->|Kafka| MS3[Payment Service<br/>PostgreSQL]
        MS2 -->|Kafka| MS4[Notification Service<br/>Redis]
    end
```

| Характеристика | Монолит | SOA | Микросервисы |
|----------------|---------|-----|--------------|
| **Размер** | Единое приложение | Крупные сервисы | Мелкие сервисы |
| **БД** | Одна общая | Может быть общая | Своя у каждого |
| **Деплой** | Всё вместе | По сервису | Независимо |
| **Коммуникация** | In-process | ESB, SOAP | REST, gRPC, Kafka |
| **Команды** | Одна большая | Несколько | Маленькие автономные |
| **Когда** | MVP, < 5 разработчиков | Enterprise legacy | Большие команды, масштаб |

**Монолит** — не антипаттерн. Для стартапов и команд до 10-15 человек монолит обеспечивает максимальную скорость разработки. Нет overhead на межсервисную коммуникацию, нет distributed transactions, нет сложности деплоя десятков сервисов. Basecamp (Hey.com) осознанно остаётся на монолите Ruby on Rails, обслуживая миллионы пользователей. Stack Overflow работает на монолитном .NET приложении, обрабатывая 1.3 миллиарда page views в месяц двумя серверами.

**SOA (Service-Oriented Architecture)** — предшественник микросервисов, популярный в enterprise 2000-х. Ключевое отличие от микросервисов — Enterprise Service Bus (ESB), через который проходит вся коммуникация. ESB содержит логику маршрутизации, трансформации и оркестрации. Это создаёт центральную точку отказа и bottleneck. Микросервисы решили эту проблему через "smart endpoints, dumb pipes" — логика в сервисах, а не в транспорте.

**Микросервисы** — архитектура, где каждый сервис отвечает за один bounded context (в терминах DDD), имеет свою базу данных и деплоится независимо. Netflix, Amazon, Uber, Spotify — классические примеры. Однако микросервисы привносят огромную операционную сложность: distributed tracing, service discovery, circuit breakers, eventual consistency, distributed transactions (Saga).

### Когда переходить на микросервисы

```mermaid
graph TD
    A{Команда > 10 человек?} -->|Да| B{Разные части требуют<br/>разного масштабирования?}
    B -->|Да| C{Деплой монолита > 1 часа?}
    C -->|Да| D[Пора на микросервисы!]
    A -->|Нет| E[Оставайся на монолите]
    B -->|Нет| E
    C -->|Нет| F[Подумай, но не обязательно]
```

> **На собеседовании:** не начинайте с микросервисов. Покажите, что понимаете trade-offs. Для MVP монолит лучше.

---

## 12.3 Modular Monolith — золотая середина

Modular Monolith — архитектура, в которой код организован в строго изолированные модули внутри одного deployable unit. Каждый модуль имеет чётко определённый публичный API, свою часть базы данных (отдельная schema или набор таблиц) и не может напрямую обращаться к internal классам другого модуля.

```mermaid
graph TD
    subgraph "Modular Monolith (один процесс, один деплой)"
        subgraph "Module: Users"
            UA[Users API<br/>public interface] --> UD[(users schema)]
        end
        subgraph "Module: Orders"
            OA[Orders API<br/>public interface] --> OD[(orders schema)]
        end
        subgraph "Module: Payments"
            PA[Payments API<br/>public interface] --> PD[(payments schema)]
        end

        OA -->|через API| UA
        PA -->|через API| OA
    end
```

**Преимущества перед классическим монолитом:**
- Чёткие границы модулей (enforced через ArchUnit, Kotlin internal, Java modules)
- Каждый модуль может быть вынесен в микросервис при необходимости
- Нет overhead межсервисной коммуникации (всё в одном процессе)
- Простой деплой, простой debugging, простые транзакции

**Преимущества перед микросервисами:**
- Нет сетевой latency между модулями
- Нет distributed transactions (Saga не нужен)
- Один процесс — простой мониторинг, logging, debugging
- Значительно проще инфраструктура (нет Service Discovery, Service Mesh)

### Shopify: Modular Monolith в масштабе

Shopify — один из крупнейших Rails-монолитов в мире (более 3 миллионов строк кода Ruby). Вместо миграции на микросервисы, Shopify в 2019 году начал проект по модуляризации монолита. Они разработали инструмент `packwerk`, который анализирует зависимости между модулями и enforce'ит boundaries на уровне CI.

Каждый модуль ("component" в терминологии Shopify):
- Имеет `public/` папку с публичным API
- Не может require файлы из `private/` папки другого модуля
- Packwerk проверяет нарушения на каждый PR

Результат: более 300 модулей, каждый из которых может быть вынесен в отдельный сервис при необходимости, но пока работает в одном процессе с минимальной операционной сложностью.

---

## 12.4 Service Discovery

В микросервисной архитектуре сервисы динамически масштабируются: новые инстансы появляются и исчезают. Жёстко прописанные адреса (hardcoded URLs) не работают. Service Discovery решает задачу: как сервис A находит адрес сервиса B?

```mermaid
graph TD
    subgraph "Client-Side Discovery"
        SA[Service A] -->|1. Где Service B?| Registry1[Service Registry<br/>Consul / Eureka]
        Registry1 -->|2. instances: B1, B2, B3| SA
        SA -->|3. Запрос| SB1[Service B instance 1]
    end

    subgraph "Server-Side Discovery"
        SA2[Service A] -->|1. Запрос| LB[Load Balancer<br/>/ DNS]
        LB -->|2. Маршрутизация| SB2[Service B instance 2]
        SB3[Service B] -->|Register| Registry2[Service Registry]
        LB -->|Query| Registry2
    end
```

### Подходы к Service Discovery

| Подход | Инструмент | Механизм | Плюсы | Минусы |
|--------|-----------|----------|-------|--------|
| **DNS-based** | Kubernetes DNS, AWS Cloud Map | DNS A/SRV записи | Простота, стандарт | TTL кэширование, нет health checks |
| **Client-side** | Netflix Eureka, Consul | Клиент запрашивает registry | Клиент выбирает инстанс (load balancing) | Логика в каждом клиенте |
| **Server-side** | Kubernetes Service, AWS ALB | Load balancer перед сервисом | Прозрачно для клиента | Дополнительный hop |
| **Service Mesh** | Istio, Linkerd | Sidecar proxy перехватывает трафик | Прозрачно + advanced routing | Сложность, overhead |

**Consul** — распределённый service registry от HashiCorp. Сервисы регистрируются в Consul, указывая свой адрес и порт. Consul выполняет health checks (HTTP, TCP, gRPC, script) и исключает нездоровые инстансы. Клиенты могут обнаруживать сервисы через DNS (`service-b.service.consul`) или HTTP API. Consul также предоставляет distributed KV store и service mesh (Consul Connect).

**Kubernetes Service** — встроенный механизм service discovery в Kubernetes. Каждый Service получает стабильный DNS-имя (`service-b.namespace.svc.cluster.local`) и виртуальный IP (ClusterIP). kube-proxy маршрутизирует трафик к здоровым подам. Для большинства Kubernetes-приложений дополнительный service registry не нужен.

**Netflix Eureka** — client-side service discovery, широко используемый в Java/Spring экосистеме. Каждый сервис регистрируется в Eureka Server при старте и отправляет heartbeat каждые 30 секунд. Клиент получает список инстансов из Eureka и выбирает один (обычно round-robin). Eureka оптимизирована для availability (AP по CAP): при partition Eureka-серверы продолжают отдавать последний известный список, даже если он может быть устаревшим.

---

## 12.5 API Gateway

API Gateway — единая точка входа для всех клиентских запросов. Вместо того чтобы клиент знал адреса десятков микросервисов, все запросы идут через Gateway, который маршрутизирует их к нужному сервису.

```mermaid
graph TD
    Mobile[Mobile App] --> GW[API Gateway<br/>Kong / Spring Cloud Gateway]
    Web[Web App] --> GW
    Third[3rd Party] --> GW

    GW -->|/users/**| US[User Service]
    GW -->|/orders/**| OS[Order Service]
    GW -->|/payments/**| PS[Payment Service]

    GW -.->|Rate limiting<br/>Authentication<br/>Logging<br/>Request transformation| GW
```

### Функции API Gateway

| Функция | Описание | Пример |
|---------|----------|--------|
| **Routing** | Маршрутизация по URL path | `/api/users → user-service` |
| **Authentication** | Проверка JWT/OAuth tokens | Отклонение запроса без валидного токена |
| **Rate Limiting** | Ограничение числа запросов | 100 req/sec per API key |
| **Request/Response transformation** | Изменение формата | Агрегация нескольких backend-ответов |
| **Circuit Breaker** | Защита от каскадных отказов | Отключение нездорового upstream |
| **Logging/Monitoring** | Централизованное наблюдение | Metrics, distributed tracing headers |
| **Caching** | Кэширование ответов | Кэш GET-запросов |
| **TLS termination** | Обработка HTTPS | SSL offloading |

### BFF (Backend For Frontend) паттерн

Вместо одного универсального API Gateway создаётся отдельный gateway для каждого типа клиента. Mobile BFF оптимизирует ответы для мобильных устройств (меньше данных, агрегация запросов), Web BFF — для web-приложений.

```mermaid
graph TD
    Mobile[Mobile App] --> MobileBFF[Mobile BFF]
    Web[Web App] --> WebBFF[Web BFF]
    TV[Smart TV] --> TVBFF[TV BFF]

    MobileBFF --> US[User Service]
    MobileBFF --> OS[Order Service]
    WebBFF --> US
    WebBFF --> OS
    WebBFF --> AS[Analytics Service]
    TVBFF --> US
    TVBFF --> CS[Content Service]
```

**Популярные API Gateway решения:**

| Решение | Язык | Особенности | Когда использовать |
|---------|------|-------------|-------------------|
| **Kong** | Lua/Nginx | Plugin ecosystem, high performance | Production, любой стек |
| **Spring Cloud Gateway** | Java | Интеграция со Spring ecosystem | Java/Spring приложения |
| **AWS API Gateway** | Managed | Serverless, Lambda integration | AWS-based инфраструктура |
| **Envoy** | C++ | L7 proxy, gRPC native, Service Mesh | High-performance, Kubernetes |
| **Traefik** | Go | Auto-discovery, Let's Encrypt | Kubernetes, Docker |

---

## 12.6 Service Mesh

Service Mesh — инфраструктурный слой для управления межсервисной коммуникацией. Вместо того чтобы каждый сервис реализовывал retry, circuit breaker, mTLS, tracing, Service Mesh перехватывает весь сетевой трафик через sidecar proxy и добавляет эти возможности прозрачно.

```mermaid
graph TD
    subgraph "Pod A"
        SA[Service A] <-->|localhost| PA[Envoy Proxy<br/>Sidecar]
    end
    subgraph "Pod B"
        SB[Service B] <-->|localhost| PB[Envoy Proxy<br/>Sidecar]
    end

    PA <-->|mTLS, retry,<br/>circuit breaker| PB

    CP[Control Plane<br/>Istio / Linkerd] -->|Config| PA
    CP -->|Config| PB
```

### Что даёт Service Mesh

| Возможность | Без Service Mesh | С Service Mesh |
|-------------|-----------------|----------------|
| **mTLS** | Каждый сервис настраивает TLS | Автоматически, zero-config |
| **Retry + Circuit Breaker** | Библиотека в каждом сервисе (Resilience4j) | Конфигурация в YAML |
| **Distributed Tracing** | Инструментирование кода | Автоматическая propagation |
| **Traffic splitting** | Custom load balancer | Canary: 5% на v2, 95% на v1 |
| **Observability** | Metrics в каждом сервисе | Golden signals из proxy |
| **Authorization** | Middleware в каждом сервисе | Policy на уровне mesh |

### Istio vs Linkerd

| Характеристика | Istio | Linkerd |
|----------------|-------|---------|
| **Sidecar proxy** | Envoy (C++) | linkerd2-proxy (Rust) |
| **Сложность** | Высокая (много CRDs) | Низкая (простая установка) |
| **Resource overhead** | ~100MB RAM per sidecar | ~20MB RAM per sidecar |
| **Features** | Максимум (traffic mgmt, security, observability) | Essentials (проще, но достаточно) |
| **Когда** | Крупные enterprise с advanced requirements | Большинство компаний, Kubernetes |

**Когда Service Mesh нужен:**
- Более 20-30 микросервисов
- Требования к mTLS между всеми сервисами (compliance, security)
- Сложные стратегии деплоя (canary, blue-green, traffic shifting)
- Polyglot environment (Go, Java, Python — нет единой библиотеки для retry/circuit breaker)

**Когда Service Mesh избыточен:**
- Менее 10 сервисов — overhead не окупается
- Все сервисы на одном языке — используйте библиотеку (Resilience4j для Java)
- Монолит или модульный монолит — Service Mesh не нужен

---

## 12.7 Strangler Fig Pattern: миграция с монолита

Strangler Fig (паттерн удушающей фигии) — стратегия постепенной миграции с монолита на микросервисы. Вместо big-bang переписывания, новая функциональность создаётся в микросервисах, а старая постепенно выносится из монолита. Название происходит от фигии-удушителя — растения, которое обвивает дерево и постепенно замещает его.

```mermaid
graph TD
    subgraph "Этап 1: Монолит"
        Client1[Client] --> Mon1[Monolith<br/>Users + Orders + Payments]
    end

    subgraph "Этап 2: Proxy + первый сервис"
        Client2[Client] --> Proxy1[API Proxy / Gateway]
        Proxy1 -->|/users/**| Mon2[Monolith<br/>Users + Orders]
        Proxy1 -->|/payments/**| PS1[Payment Service<br/>NEW]
    end

    subgraph "Этап 3: Большинство вынесено"
        Client3[Client] --> Proxy2[API Gateway]
        Proxy2 -->|/users/**| US1[User Service]
        Proxy2 -->|/orders/**| OS1[Order Service]
        Proxy2 -->|/payments/**| PS2[Payment Service]
        Proxy2 -->|/legacy/**| Mon3[Monolith<br/>Legacy only]
    end
```

### Шаги миграции

1. **Установить proxy/gateway перед монолитом.** Все запросы проходят через него. На этом этапе proxy просто проксирует всё в монолит.

2. **Выделить первый сервис.** Выбрать наименее связанный модуль (обычно notifications, billing, analytics). Создать микросервис, направить трафик через proxy.

3. **Постепенно выносить модули.** Каждый модуль выносится по принципу: создать новый сервис, настроить routing в proxy, проверить, отключить модуль в монолите.

4. **Удалить монолит** (или оставить как legacy для сложно выносимых частей).

### Реальный пример: Amazon

Amazon — один из первых примеров успешной миграции. В 2001 году Amazon был монолитом, который деплоился раз в несколько недель. К 2006 году, после нескольких лет постепенной миграции, Amazon перешёл на сотни микросервисов. Каждая команда (two-pizza team, 6-8 человек) владела одним или несколькими сервисами с полной ответственностью: разработка, деплой, on-call. Это привело к появлению AWS: внутренние инфраструктурные сервисы были вынесены наружу как публичные облачные продукты.

---

## 12.8 Антипаттерны

### Distributed Monolith

Самый опасный антипаттерн: система разбита на "микросервисы", но они настолько связаны, что деплоить и менять их нужно вместе. Вы получаете все недостатки микросервисов (сеть, eventual consistency, сложность) без преимуществ (независимый деплой, масштабирование).

```mermaid
graph TD
    subgraph "Distributed Monolith ❌"
        A[Service A] -->|sync HTTP| B[Service B]
        B -->|sync HTTP| C[Service C]
        C -->|sync HTTP| A
        A -.->|shared DB!| DB[(Shared Database)]
        B -.->|shared DB!| DB
        C -.->|shared DB!| DB
    end
```

**Признаки distributed monolith:**
- Сервисы используют общую базу данных
- Изменение в одном сервисе требует деплоя нескольких
- Синхронные цепочки вызовов (A → B → C → D) — один сбой роняет всю цепочку
- Общие библиотеки с бизнес-логикой (shared models, shared DTOs)
- Нет возможности деплоить один сервис независимо

### Другие антипаттерны

| Антипаттерн | Описание | Решение |
|-------------|----------|---------|
| **Shared Database** | Несколько сервисов читают/пишут в одну БД | Database per service + CDC/API |
| **Chatty services** | Десятки sync-вызовов на один запрос | Агрегация, BFF, async communication |
| **Nano-services** | Слишком мелкие сервисы (одна функция) | Объединить в bounded context |
| **Golden Hammer** | "Всё через Kafka" или "всё через REST" | Выбирать подход под задачу |
| **No Circuit Breaker** | Каскадный отказ при падении downstream | Resilience4j, Service Mesh, timeouts |

---

## 12.9 Реальные примеры архитектур

### Netflix: микросервисы в масштабе

Netflix — эталон микросервисной архитектуры. Более 1000 микросервисов обслуживают 200+ миллионов подписчиков. Ключевые компоненты:
- **Zuul** — API Gateway, обрабатывающий миллиарды запросов в день
- **Eureka** — Service Discovery (client-side)
- **Hystrix** (ныне Resilience4j) — Circuit Breaker для защиты от каскадных отказов
- **Ribbon** — Client-side load balancing
- **Chaos Monkey** — случайное отключение production-сервисов для проверки устойчивости

Netflix вложил огромные ресурсы в инфраструктуру: собственная CDN (Open Connect), chaos engineering, advanced deployment (canary с автоматическим rollback по метрикам). Этот уровень инвестиций оправдан для компании такого масштаба, но не для большинства организаций.

### Amazon: two-pizza teams

Amazon формализовал принцип: каждый сервис принадлежит маленькой команде (6-8 человек). Команда полностью отвечает за свой сервис: проектирование, разработка, деплой, мониторинг, on-call. Это требует высокой зрелости DevOps: каждая команда должна уметь управлять инфраструктурой. Внутренний мандат Безоса (2002): все команды должны взаимодействовать только через API; никакого прямого доступа к чужим данным; все API должны быть спроектированы для внешнего использования. Этот мандат заложил основу для AWS.

### Shopify: Modular Monolith

Shopify осознанно выбрал модульный монолит вместо микросервисов. Их аргументы:
- Команда из ~3000 разработчиков успешно работает с одним монолитом
- `packwerk` enforce'ит boundaries между модулями на CI
- Нет overhead на сеть, distributed tracing, service mesh
- При необходимости любой модуль может стать отдельным сервисом
- Black Friday трафик обрабатывается горизонтальным масштабированием (больше подов), а не сложной микросервисной архитектурой

Shopify показывает, что микросервисы — не единственный путь к масштабированию. Правильно структурированный монолит может обслуживать миллиарды долларов GMV (Gross Merchandise Value).

---

## 12.10 Выбор архитектуры: decision framework

```mermaid
graph TD
    Start{Стадия проекта?} -->|MVP, 1-5 разработчиков| Mono[Монолит]
    Start -->|Растущий, 5-30 разработчиков| MM{Можно enforce boundaries?}
    MM -->|Да| ModMono[Modular Monolith]
    MM -->|Нет, части требуют<br/>разного масштабирования| Micro[Микросервисы]
    Start -->|Enterprise, 30+ разработчиков<br/>разные команды| Team{Команды автономны?}
    Team -->|Да, полная DevOps зрелость| Micro
    Team -->|Нет| ModMono
```

| Фактор | Монолит | Modular Monolith | Микросервисы |
|--------|---------|-----------------|--------------|
| **Скорость старта** | Максимальная | Высокая | Низкая (infra overhead) |
| **Operational complexity** | Минимальная | Минимальная | Очень высокая |
| **Independent deployment** | Нет | Нет (но можно вынести) | Да |
| **Team autonomy** | Ограничена | Средняя | Максимальная |
| **Масштабирование записи** | Вертикальное | Вертикальное | Горизонтальное per-service |
| **Consistency** | ACID транзакции | ACID транзакции | Eventual (Saga) |
| **Debugging** | Простое | Простое | Сложное (distributed tracing) |
| **Стоимость инфраструктуры** | Низкая | Низкая | Высокая |

> **Ключевой вывод:** начинайте с монолита (или modular monolith). Выносите в микросервисы только те компоненты, для которых есть конкретная причина: независимое масштабирование, разные технологии, разные команды с разными циклами деплоя.

---

[⬅ CAP, CDN, CDC](11-cap-cdn-cdc.md) | [Далее: Деплой ➡](13-deployment-patterns.md)

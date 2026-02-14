# Глава 22. Проектирование: платформа задач (LeetCode)

---

## 22.1 Уточнение требований

### Функциональные требования

| Функция | Описание |
|---------|----------|
| Каталог задач | Просмотр задач по темам, сложности, тегам |
| Редактор кода | Web-based IDE с подсветкой синтаксиса |
| Submit решения | Отправка кода на проверку |
| Автопроверка (Judge) | Запуск кода в sandbox, сравнение output с эталоном |
| Leaderboard | Рейтинг пользователей по количеству решённых задач |
| Контесты | Соревнования с реальным временем, рейтингом |
| Обсуждения | Разборы задач, комментарии |

### Нефункциональные требования

- **DAU:** 500,000 активных пользователей в день
- **Submissions:** до 10,000 submissions/min в пике (во время контеста)
- **Judge latency:** результат проверки < 10 секунд
- **Безопасность:** пользовательский код не может навредить системе
- **Consistency:** результат проверки детерминирован (одинаковый код = одинаковый результат)
- **Доступность:** 99.9% (контесты критичны ко времени)

### Расчёты (Envelope Estimation)

```
DAU:                  500,000
Submissions/день:     3 на пользователя = 1,500,000
Submissions/sec:      1,500,000 / 86,400 ≈ 17 submissions/sec (avg)
Peak (contest):       10,000/min = 167 submissions/sec (10x avg)

Среднее время judge:  5 секунд
Workers needed (avg):  17 × 5 = 85 workers
Workers needed (peak): 167 × 5 = 835 workers

Storage:
  Code per submission:  ~2 KB
  Submissions/year:     1.5M × 365 = 547M submissions
  Code storage/year:    547M × 2 KB = ~1 TB
  Test cases:           3000 задач × 50 KB avg = 150 MB (negligible)
```

---

## 22.2 API Design

### Problems API

```
# Список задач (с фильтрацией)
GET /api/v1/problems?difficulty=medium&tags=array,dp&page=1&limit=50
Response: {
  problems: [
    { id: 1, title: "Two Sum", difficulty: "easy", acceptance: 49.2,
      tags: ["array", "hash-table"], solved: true },
    ...
  ],
  total: 3200, page: 1, totalPages: 64
}

# Детали задачи
GET /api/v1/problems/{problemId}
Response: {
  id: 1,
  title: "Two Sum",
  description: "Given an array of integers...",   // Markdown
  examples: [ { input: "[2,7,11,15], target=9", output: "[0,1]" } ],
  constraints: "2 <= nums.length <= 10^4",
  difficulty: "easy",
  tags: ["array", "hash-table"],
  supportedLanguages: ["java", "python", "cpp", "go", "rust"],
  codeTemplates: { "java": "class Solution {...}", ... }
}
```

### Submission API

```
# Отправка решения
POST /api/v1/problems/{problemId}/submit
Body: { language: "java", code: "class Solution { ... }" }
Response: { submissionId: "sub_abc123", status: "pending" }

# Запуск на примерах (Run, не Submit)
POST /api/v1/problems/{problemId}/run
Body: { language: "java", code: "...", customInput: "[2,7,11,15]\n9" }
Response: { runId: "run_xyz", status: "pending" }

# Результат проверки
GET /api/v1/submissions/{submissionId}
Response: {
  submissionId: "sub_abc123",
  status: "accepted",         // accepted, wrong_answer, tle, mle, re, ce
  runtime: 45,                // ms
  memory: 12.3,               // MB
  testCasesPassed: 50,
  totalTestCases: 50,
  runtimePercentile: 87.5,    // быстрее 87.5% решений
  memoryPercentile: 65.2
}

# История submissions
GET /api/v1/problems/{problemId}/submissions?page=1
```

### Contest API

```
# Список контестов
GET /api/v1/contests?status=upcoming|active|past

# Регистрация на контест
POST /api/v1/contests/{contestId}/register

# Задачи контеста (доступны после старта)
GET /api/v1/contests/{contestId}/problems

# Submit в контесте
POST /api/v1/contests/{contestId}/problems/{problemId}/submit
Body: { language: "python", code: "..." }

# Leaderboard контеста
GET /api/v1/contests/{contestId}/leaderboard?page=1&limit=100
Response: {
  rankings: [
    { rank: 1, userId: "user123", username: "tourist",
      solved: 4, penalty: 45, finishTime: "00:32:15",
      problems: [
        { problemId: 1, solved: true, attempts: 1, time: "00:05:12" },
        ...
      ] },
    ...
  ],
  totalParticipants: 25000
}
```

---

## 22.3 Детальная архитектура

```mermaid
graph TD
    Client[Web App<br/>Monaco Editor] --> LB[Load Balancer]
    LB --> GW[API Gateway<br/>Auth, Rate Limit]

    GW --> Problem[Problem Service]
    GW --> Submit[Submission Service]
    GW --> Contest[Contest Service]
    GW --> Leader[Leaderboard Service]
    GW --> User[User Service]

    Problem --> ProblemDB[(PostgreSQL<br/>problems, tags)]
    Problem --> ProblemCache[(Redis Cache)]
    Problem --> ES[(Elasticsearch<br/>problem search)]

    Submit --> SubmitDB[(PostgreSQL<br/>submissions)]
    Submit --> Kafka[Kafka<br/>Judge Queue]

    Kafka --> W1[Judge Worker 1<br/>gVisor Sandbox]
    Kafka --> W2[Judge Worker 2<br/>gVisor Sandbox]
    Kafka --> WN[Judge Worker N<br/>gVisor Sandbox]

    W1 --> S3[(S3<br/>Test Cases)]
    W1 --> ResultQ[Kafka<br/>Results]

    ResultQ --> Result[Result Service]
    Result --> SubmitDB
    Result -->|WebSocket| Client
    Result --> Leader

    Leader --> LeaderRedis[(Redis<br/>Sorted Sets)]

    Contest --> ContestDB[(PostgreSQL)]
    Contest --> Leader
```

### Описание компонентов

| Компонент | Ответственность | Хранилище |
|-----------|----------------|-----------|
| **Problem Service** | CRUD задач, шаблоны кода, теги | PostgreSQL + Redis + ES |
| **Submission Service** | Приём решений, валидация, отправка в очередь | PostgreSQL + Kafka |
| **Judge Workers** | Компиляция и запуск кода в sandbox | S3 (test cases) |
| **Result Service** | Обработка результатов, уведомление клиента | PostgreSQL + WebSocket |
| **Leaderboard Service** | Рейтинги, ранжирование | Redis Sorted Sets |
| **Contest Service** | Управление соревнованиями, таймингами | PostgreSQL |
| **User Service** | Профили, статистика решённых задач | PostgreSQL |

---

## 22.4 Judge System (CORE - DEEP DIVE)

### Требования к sandbox

Пользователь отправляет произвольный код. Этот код может быть вредоносным:
- Fork bomb: `while(true) { fork(); }`
- Бесконечный цикл: `while(true) {}`
- Чтение файловой системы: `cat /etc/passwd`
- Сетевые запросы: `curl attacker.com`
- Исчерпание памяти: `new byte[Integer.MAX_VALUE]`
- Запись на диск: `dd if=/dev/zero of=/tmp/bomb bs=1G count=100`

### Уровни изоляции

```mermaid
graph TD
    subgraph "Level 1: Docker Container"
        D["Отдельный контейнер<br/>на каждый submission"]
        D --> NS["Linux Namespaces<br/>(PID, NET, MNT, USER)"]
        D --> CG["cgroups v2<br/>CPU, Memory limits"]
    end

    subgraph "Level 2: Security Policies"
        SC["seccomp<br/>Whitelist системных вызовов"]
        AA["AppArmor / SELinux<br/>Ограничение доступа к FS"]
        NI["Network: none<br/>Полная изоляция сети"]
    end

    subgraph "Level 3: Micro-VM (production)"
        GV["gVisor (Google)<br/>User-space kernel"]
        FC["Firecracker (AWS)<br/>Lightweight micro-VM"]
    end
```

### Docker vs gVisor vs Firecracker

| Критерий | Docker + seccomp | gVisor | Firecracker |
|----------|-----------------|--------|-------------|
| Изоляция | Средняя (shared kernel) | Высокая (user-space kernel) | Очень высокая (VM) |
| Overhead | ~50 ms startup | ~100 ms startup | ~125 ms startup |
| Безопасность | seccomp + AppArmor | Intercepted syscalls | Hardware isolation |
| Используют | HackerRank | Google Code Jam | AWS Lambda, Codeforces |

**Рекомендация для production:** gVisor (runsc) — баланс между безопасностью и производительностью.

### Judge Pipeline

```mermaid
sequenceDiagram
    participant K as Kafka Queue
    participant W as Judge Worker
    participant S3 as S3 (Test Cases)
    participant R as Result Service

    K->>W: Dequeue: {submissionId, code, lang, problemId}

    W->>W: 1. Создать sandbox (gVisor container)
    W->>W: 2. Записать code в /sandbox/Solution.java

    W->>W: 3. Compile (timeout: 30 sec)
    alt Compilation Error
        W->>R: {submissionId, verdict: "CE", error: "..."}
    end

    W->>S3: 4. Fetch test cases for problemId
    S3-->>W: [{input: "...", expected: "..."}, ...]

    loop Для каждого test case
        W->>W: 5. Run: java Solution < input
        W->>W: (timeout: 2 sec per test, memory: 256 MB)

        alt Time Limit Exceeded
            W->>R: {verdict: "TLE", testCase: i}
            Note over W: Прервать остальные тесты
        else Memory Limit Exceeded
            W->>R: {verdict: "MLE", testCase: i}
        else Runtime Error
            W->>R: {verdict: "RE", testCase: i, error: "..."}
        else Output != Expected
            W->>R: {verdict: "WA", testCase: i}
        end
    end

    W->>R: {verdict: "AC", runtime: 45ms, memory: 12MB}
    W->>W: 6. Destroy sandbox
```

### Multi-language Support

Каждый язык имеет свой Docker-образ с предустановленными компиляторами/рантаймами:

```yaml
# Docker images для каждого языка
judge-images:
  java:
    image: judge-java:17
    compile: "javac -encoding UTF-8 Solution.java"
    run: "java -Xmx200m -Xss8m Solution"
    timeout_compile: 30s
    timeout_run: 2s  # per test case

  python:
    image: judge-python:3.11
    compile: "python3 -m py_compile Solution.py"
    run: "python3 Solution.py"
    timeout_compile: 10s
    timeout_run: 5s  # Python медленнее, больше timeout

  cpp:
    image: judge-cpp:gcc13
    compile: "g++ -O2 -std=c++17 -o solution Solution.cpp"
    run: "./solution"
    timeout_compile: 30s
    timeout_run: 1s  # C++ быстрый, строгий timeout

  go:
    image: judge-go:1.21
    compile: "go build -o solution Solution.go"
    run: "./solution"
    timeout_compile: 30s
    timeout_run: 2s

  rust:
    image: judge-rust:1.75
    compile: "rustc -O Solution.rs -o solution"
    run: "./solution"
    timeout_compile: 60s  # Rust компилирует долго
    timeout_run: 1s
```

### Ограничения ресурсов (cgroups v2)

```yaml
# Ограничения для каждого sandbox
resources:
  cpu:
    cores: 1                    # Один CPU core
    period: 100000              # 100ms period
    quota: 100000               # 100% of 1 core

  memory:
    limit: 256Mi                # Hard limit
    swap: 0                     # Без swap
    oom_kill: true              # Kill при превышении

  pids:
    max: 64                     # Max 64 процесса (anti fork bomb)

  io:
    read_bps: 10485760          # 10 MB/s read
    write_bps: 1048576          # 1 MB/s write

  filesystem:
    root: read-only             # Основная FS read-only
    tmpfs: 64Mi                 # /tmp ограничен 64 MB

  network:
    mode: none                  # Полная изоляция
```

### Special Judges

Не все задачи имеют единственный правильный ответ:

**1. Interactive Judge:** программа общается с checker-ом в реальном времени.

```
Пример: "Угадай число от 1 до 1000 за 10 вопросов"

Ваша программа          Checker
    |                      |
    |--- "500" ---------->|
    |<--- "higher" -------|
    |--- "750" ---------->|
    |<--- "lower" --------|
    |--- "625" ---------->|
    |<--- "correct" ------|
```

**2. Approximate Judge:** ответ принимается, если погрешность < epsilon.

```
Задача: "Найти площадь фигуры"
Expected: 3.14159
Accepted: |answer - expected| / expected < 1e-6
```

**3. Multiple Correct Answers:** checker проверяет корректность, а не совпадение.

```
Задача: "Найти любой путь из A в B"
Checker: verify(path) → is valid path AND starts at A AND ends at B
```

---

## 22.5 Contest System

### Архитектура контеста

```mermaid
graph TD
    Timer["Contest Timer<br/>start: 2024-01-20 10:00 UTC<br/>end: 2024-01-20 11:30 UTC"] --> Contest["Contest Service"]

    Contest -->|"before start"| Hidden["Задачи скрыты<br/>Leaderboard пуст"]
    Contest -->|"during"| Active["Задачи доступны<br/>Leaderboard обновляется"]
    Contest -->|"after end"| Frozen["Submissions закрыты<br/>Final leaderboard"]

    Active --> Submit["Submissions<br/>(priority queue)"]
    Submit --> Judge["Judge Workers<br/>(auto-scaled)"]
    Judge --> LB["Leaderboard Update<br/>Redis Sorted Set"]
```

### Real-time Leaderboard (Redis Sorted Sets)

```java
public class ContestLeaderboardService {

    private final StringRedisTemplate redis;

    // Обновление leaderboard после AC
    public void onAccepted(String contestId, String userId,
                           int problemIndex, long submissionTime, int attempts) {
        String key = "contest:" + contestId + ":leaderboard";
        String problemKey = "contest:" + contestId + ":user:" + userId;

        // Проверяем, не решена ли уже эта задача
        Boolean alreadySolved = redis.opsForHash()
            .hasKey(problemKey, "p" + problemIndex);
        if (Boolean.TRUE.equals(alreadySolved)) return;

        // Отмечаем задачу как решённую
        redis.opsForHash().put(problemKey, "p" + problemIndex,
            submissionTime + ":" + attempts);

        // Подсчёт score
        // ICPC style: score = solved * 1_000_000 - totalPenalty
        Map<Object, Object> problems = redis.opsForHash().entries(problemKey);
        int solved = problems.size();
        long totalPenalty = 0;
        for (Object val : problems.values()) {
            String[] parts = ((String) val).split(":");
            long time = Long.parseLong(parts[0]); // minutes from start
            int att = Integer.parseInt(parts[1]);  // failed attempts
            totalPenalty += time + (att - 1) * 20; // 20 min penalty per wrong
        }

        double score = solved * 1_000_000.0 - totalPenalty;
        redis.opsForZSet().add(key, userId, score);
    }

    // Получение leaderboard (top N)
    public List<LeaderboardEntry> getLeaderboard(String contestId,
                                                  int offset, int limit) {
        String key = "contest:" + contestId + ":leaderboard";
        Set<ZSetOperations.TypedTuple<String>> results = redis.opsForZSet()
            .reverseRangeWithScores(key, offset, offset + limit - 1);

        List<LeaderboardEntry> entries = new ArrayList<>();
        int rank = offset + 1;
        for (var tuple : results) {
            entries.add(new LeaderboardEntry(
                rank++,
                tuple.getValue(),   // userId
                tuple.getScore()    // score
            ));
        }
        return entries;
    }

    // Ранг конкретного пользователя
    public Long getUserRank(String contestId, String userId) {
        String key = "contest:" + contestId + ":leaderboard";
        Long rank = redis.opsForZSet().reverseRank(key, userId);
        return rank != null ? rank + 1 : null;  // 0-indexed → 1-indexed
    }
}
```

### Системы оценивания

**ICPC Style (LeetCode Weekly Contest):**
```
Score = количество решённых задач (primary)
Penalty = сумма времён AC + 20 минут за каждую неудачную попытку (tiebreaker)

Пример:
  Задача 1: AC на 5-й минуте, 1 попытка → penalty = 5
  Задача 2: AC на 20-й минуте, 3 попытки → penalty = 20 + 2×20 = 60
  Задача 3: не решена → 0
  Total: solved=2, penalty=65
```

**Codeforces Style (Рейтинговые контесты):**
```
Score per problem = max_points - decay × time_minutes - penalty × wrong_attempts

Пример (задача на 1000 баллов):
  AC на 30-й минуте, 2 WA:
  score = 1000 - 2×30 - 50×2 = 840

Рейтинг: Elo-подобная система (expected vs actual performance)
```

### Anti-cheat (Plagiarism Detection)

```mermaid
graph TD
    Sub["Все submissions<br/>по задаче"] --> Normalize["Нормализация:<br/>- Удалить комментарии<br/>- Унифицировать имена<br/>- Убрать whitespace"]
    Normalize --> AST["Построить AST<br/>(Abstract Syntax Tree)"]
    AST --> Hash["Token hashing<br/>(Winnowing algorithm)"]
    Hash --> Compare["Попарное сравнение<br/>fingerprints"]
    Compare --> Sim{"Similarity > 80%?"}
    Sim -->|"Да"| Flag["Пометить для<br/>ручной проверки"]
    Sim -->|"Нет"| OK["OK"]
```

**Методы обнаружения:**
1. **MOSS (Measure of Software Similarity):** стандарт для академического plagiarism detection
2. **Winnowing:** k-gram hashing с минимальным окном
3. **AST Comparison:** сравнение структуры кода, устойчиво к переименованию переменных
4. **Timing analysis:** подозрительно быстрое решение сложной задачи

---

## 22.6 Data Model

### PostgreSQL: задачи

```sql
CREATE TABLE problems (
    id              SERIAL PRIMARY KEY,
    title           VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) UNIQUE NOT NULL,    -- "two-sum"
    description     TEXT NOT NULL,                    -- Markdown
    difficulty      VARCHAR(10) NOT NULL,             -- easy, medium, hard
    acceptance_rate DECIMAL(5, 2) DEFAULT 0,
    total_accepted  INTEGER DEFAULT 0,
    total_submitted INTEGER DEFAULT 0,
    is_premium      BOOLEAN DEFAULT FALSE,
    contest_id      INTEGER REFERENCES contests(id), -- NULL если не контестная
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE problem_tags (
    problem_id  INTEGER REFERENCES problems(id),
    tag         VARCHAR(50) NOT NULL,
    PRIMARY KEY (problem_id, tag)
);

CREATE TABLE code_templates (
    problem_id  INTEGER REFERENCES problems(id),
    language    VARCHAR(20) NOT NULL,
    template    TEXT NOT NULL,                       -- "class Solution { ... }"
    PRIMARY KEY (problem_id, language)
);

CREATE TABLE test_cases (
    id          SERIAL PRIMARY KEY,
    problem_id  INTEGER NOT NULL REFERENCES problems(id),
    input       TEXT NOT NULL,
    expected    TEXT NOT NULL,
    is_sample   BOOLEAN DEFAULT FALSE,  -- показывается пользователю
    order_num   INTEGER NOT NULL,
    s3_key      VARCHAR(512),           -- для больших test cases (> 1 MB)
    created_at  TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_problems_difficulty ON problems(difficulty);
CREATE INDEX idx_test_cases_problem ON test_cases(problem_id, order_num);
```

### PostgreSQL: submissions

```sql
CREATE TABLE submissions (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL REFERENCES users(id),
    problem_id      INTEGER NOT NULL REFERENCES problems(id),
    contest_id      INTEGER REFERENCES contests(id),
    language        VARCHAR(20) NOT NULL,
    code            TEXT NOT NULL,
    code_hash       CHAR(64) NOT NULL,       -- SHA-256 для dedup

    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- pending, judging, accepted, wrong_answer, tle, mle, re, ce

    runtime_ms      INTEGER,
    memory_mb       DECIMAL(8, 2),
    tests_passed    INTEGER,
    tests_total     INTEGER,

    runtime_pct     DECIMAL(5, 2),           -- percentile
    memory_pct      DECIMAL(5, 2),

    error_message   TEXT,

    submitted_at    TIMESTAMP DEFAULT NOW(),
    judged_at       TIMESTAMP
);

CREATE INDEX idx_sub_user_problem ON submissions(user_id, problem_id, submitted_at DESC);
CREATE INDEX idx_sub_status ON submissions(status) WHERE status IN ('pending', 'judging');
CREATE INDEX idx_sub_contest ON submissions(contest_id, problem_id)
    WHERE contest_id IS NOT NULL;
CREATE INDEX idx_sub_hash ON submissions(code_hash, problem_id);
```

### PostgreSQL: контесты

```sql
CREATE TABLE contests (
    id              SERIAL PRIMARY KEY,
    title           VARCHAR(255) NOT NULL,
    start_time      TIMESTAMP NOT NULL,
    end_time        TIMESTAMP NOT NULL,
    duration_min    INTEGER NOT NULL,
    scoring_type    VARCHAR(20) NOT NULL,    -- 'icpc' | 'codeforces'
    is_rated        BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE TABLE contest_registrations (
    contest_id  INTEGER REFERENCES contests(id),
    user_id     BIGINT REFERENCES users(id),
    registered_at TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (contest_id, user_id)
);

CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    username        VARCHAR(50) UNIQUE NOT NULL,
    email           VARCHAR(255) UNIQUE NOT NULL,
    rating          INTEGER DEFAULT 1500,
    problems_solved INTEGER DEFAULT 0,
    streak_days     INTEGER DEFAULT 0,
    is_premium      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP DEFAULT NOW()
);
```

### Хранилище по типу данных

| Данные | Хранилище | Причина |
|--------|-----------|---------|
| Задачи, submissions, users | **PostgreSQL** | ACID, сложные запросы |
| Test cases (большие) | **S3** | Файлы до 100 MB |
| Leaderboards | **Redis Sorted Sets** | O(log N) update/query |
| Поиск задач | **Elasticsearch** | Full-text search по description |
| Код шаблоны, описания | **Redis Cache** | Горячие данные, TTL 10 мин |
| Session, rate limit | **Redis** | Быстрый доступ |

---

## 22.7 Масштабирование

### Worker Auto-scaling

```mermaid
graph LR
    subgraph "Нормальный режим (17 sub/sec)"
        KN["Kafka<br/>lag: ~0"] --> WN1["Worker 1"]
        KN --> WN2["Worker 2"]
        KN --> WN3["..."]
        KN --> WN50["Worker 50"]
    end

    subgraph "Контест (167 sub/sec)"
        KC["Kafka<br/>lag: growing!"] --> WC1["Worker 1"]
        KC --> WC2["Worker 2"]
        KC --> WC3["..."]
        KC --> WC500["Worker 500"]

        HPA["K8s HPA<br/>metric: kafka_lag"] -->|"scale up"| WC3
    end
```

**Kubernetes HPA конфигурация:**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: judge-worker-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: judge-worker
  minReplicas: 50
  maxReplicas: 1000
  metrics:
    - type: External
      external:
        metric:
          name: kafka_consumer_group_lag
          selector:
            matchLabels:
              topic: judge-queue
        target:
          type: AverageValue
          averageValue: "5"    # Scale up если lag > 5 per worker
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30   # Быстрый scale up
      policies:
        - type: Percent
          value: 100
          periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300  # Медленный scale down (5 мин)
      policies:
        - type: Percent
          value: 25
          periodSeconds: 60
```

### Pre-warmed контейнеры

Создание нового sandbox занимает 100-500 ms. Для уменьшения latency используется пул pre-warmed контейнеров:

```
Pool Manager:
  1. Поддерживать пул из N готовых контейнеров для каждого языка
  2. Когда worker берёт контейнер → Pool Manager создаёт новый (async)
  3. Размер пула = max(50, current_submissions_rate × avg_judge_time)

Языки по популярности (определяют распределение пула):
  Python: 40% → 200 контейнеров
  Java:   25% → 125 контейнеров
  C++:    20% → 100 контейнеров
  Go:      8% → 40 контейнеров
  Other:   7% → 35 контейнеров
```

### Submission Deduplication

```java
// Одинаковый код для одной задачи = одинаковый результат
public SubmissionResult submit(String userId, int problemId,
                                String language, String code) {
    String codeHash = sha256(code);

    // Проверяем: был ли уже такой submission (от любого пользователя)?
    Optional<Submission> existing = submissionRepo
        .findByProblemIdAndLanguageAndCodeHash(problemId, language, codeHash);

    if (existing.isPresent() && existing.get().getStatus() != Status.PENDING) {
        // Копируем результат без повторного запуска
        return copyResult(existing.get(), userId);
    }

    // Отправляем на judge
    return enqueueForJudging(userId, problemId, language, code, codeHash);
}
```

**Экономия:** в среднем 15-20% submissions дублируются (особенно для популярных задач с "стандартными" решениями).

### Test Case Caching

```
Test cases загружаются из S3 → кэшируются в памяти worker-а:
  - LRU cache: 1000 задач × 50 KB = ~50 MB per worker
  - TTL: 1 час
  - Invalidation: при обновлении задачи → Kafka event → workers сбрасывают cache

Для контестных задач: pre-warm cache на всех workers за 5 мин до старта.
```

---

## 22.8 Безопасность

### Threat Model и защита

| Угроза | Защита |
|--------|--------|
| **Fork bomb** (`while(true) fork()`) | cgroups: `pids.max = 64` |
| **Бесконечный цикл** | Timeout: 2 sec per test, 10 sec total |
| **Исчерпание памяти** | cgroups: `memory.max = 256MB`, OOM killer |
| **Чтение /etc/passwd** | Read-only FS + AppArmor profile |
| **Сетевые запросы** | `--network=none` (Docker), no network namespace |
| **Запись на диск** | Read-only root FS + tmpfs 64 MB |
| **Чтение чужих test cases** | Test cases в отдельной директории, недоступной пользователю |
| **Escape из sandbox** | gVisor/Firecracker (не shared kernel) |
| **Crypto mining** | CPU limit 1 core × 10 sec max |

### seccomp Profile

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    {
      "names": [
        "read", "write", "open", "close", "stat", "fstat",
        "mmap", "mprotect", "munmap", "brk",
        "rt_sigaction", "rt_sigprocmask",
        "exit", "exit_group",
        "futex", "clock_gettime",
        "getpid", "gettid"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

Только ~30 системных вызовов из ~400+ разрешены. Это блокирует:
- `fork`, `clone` (ограничено через pids)
- `socket`, `connect`, `bind` (нет сети)
- `mount`, `umount` (нет доступа к FS)
- `ptrace` (нет отладки)
- `reboot`, `shutdown` (нет управления системой)

### AppArmor Profile

```
# /etc/apparmor.d/judge-sandbox
profile judge-sandbox flags=(attach_disconnected) {
  # Только чтение из /sandbox и /usr/lib
  /sandbox/** r,
  /usr/lib/** r,
  /usr/bin/java rx,
  /usr/bin/python3 rx,

  # Запись только в /tmp
  /tmp/** rw,

  # Запрет всего остального
  deny /etc/** rw,
  deny /proc/** rw,
  deny /sys/** rw,
  deny /home/** rw,
}
```

### Дополнительные меры

```
1. Каждый submission — новый контейнер (не переиспользуется)
2. Контейнер запускается от непривилегированного пользователя (uid 1000)
3. Все capabilities убраны: --cap-drop=ALL
4. No new privileges: --security-opt=no-new-privileges
5. Логирование всех попыток нарушения (seccomp audit mode)
6. Мониторинг: alert если > 5% submissions завершаются с security violation
```

---

## 22.9 Примеры из практики

### LeetCode

- **2,800+** задач, **15+ языков**
- **Weekly Contest:** каждое воскресенье, 4 задачи, 90 минут
- **Biweekly Contest:** каждые 2 недели, ночной формат
- **Sandbox:** Docker + cgroups (предположительно)
- **CDN:** CloudFlare для статики, Monaco Editor для code editing
- **Premium:** доступ к эксклюзивным задачам, sorting по частоте на интервью
- **~15 миллионов** зарегистрированных пользователей

### Codeforces

- **Основатель:** Михаил Миркин
- **2,000+** раундов проведено
- **Polygon:** система подготовки задач (generators, validators, checkers)
- **Рейтинговая система:** Elo-подобная (от "Newbie" до "Legendary Grandmaster")
- **Hack system:** во время контеста можно пытаться "сломать" чужие решения, подобрав контрпример
- **Sandbox:** изолированные Linux-контейнеры, собственная judge-система
- **Задачи:** часто с interactive judge и special checker

### HackerRank

- **Фокус:** hiring platform (компании тестируют кандидатов)
- **CodePair:** real-time collaborative coding (interviewer видит код кандидата)
- **Sandbox:** Docker + Firecracker
- **Multi-file support:** проекты из нескольких файлов
- **Custom test cases:** пользователь может вводить свои test cases

### Google Code Jam (завершён в 2023)

- **Sandbox:** gVisor (Google Sandbox)
- **Distributed judge:** запуск на Google Cloud infrastructure
- **Большие test cases:** "visible" (можно скачать) + "hidden" (проверяются на сервере)
- **Формат:** download input → upload output (не real-time execution)

### Сравнение платформ

| Аспект | LeetCode | Codeforces | HackerRank |
|--------|----------|-----------|------------|
| Фокус | Interview prep | Competitive programming | Hiring |
| Задачи | 2,800+ | 8,000+ | 2,000+ |
| Языки | 15+ | 50+ | 35+ |
| Рейтинг | Contest rating | Elo-like | HackerRank score |
| Hack system | Нет | Да | Нет |
| Real-time collab | Нет | Нет | Да (CodePair) |
| Sandbox | Docker | Custom | Firecracker |
| Pricing | Freemium ($35/mo) | Бесплатно | B2B |

---

[⬅ Такси](21-design-ride-hailing.md) | [🏠 К содержанию](../README.md)

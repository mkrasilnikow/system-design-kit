# Глава 22. Проектирование: платформа задач (LeetCode)

---

## 22.1 Требования

**Функциональные:** каталог задач, редактор кода, submit, автопроверка, лидерборд, контесты.
**Нефункциональные:** DAU 500K, до 10K submissions/min при контесте, безопасное выполнение кода.

## 22.2 Архитектура

```mermaid
graph TD
    Client[Web App<br/>Code Editor] --> GW[API Gateway]
    GW --> Problem[Problem Service<br/>PostgreSQL]
    GW --> Submit[Submission Service]
    GW --> Leader[Leaderboard Service<br/>Redis Sorted Set]
    
    Submit --> Kafka[Kafka<br/>Judge Queue]
    Kafka --> W1[Judge Worker 1<br/>Docker Sandbox]
    Kafka --> W2[Judge Worker 2<br/>Docker Sandbox]
    Kafka --> W3[Judge Worker N<br/>Docker Sandbox]
    
    W1 --> S3[(S3<br/>Test Cases)]
    W1 --> Result[Result Service<br/>PostgreSQL]
    
    Result -->|WebSocket / Polling| Client
    Result --> Leader
```

## 22.3 Sandboxed Execution

```mermaid
graph TD
    subgraph "Judge Worker"
        Code[User Code] --> Docker[Docker Container]
        Docker --> Limits["Ограничения:<br/>CPU: 1 core<br/>RAM: 256 MB<br/>Time: 5 sec<br/>Network: disabled<br/>FS: read-only"]
        Docker --> Compile[Compile]
        Compile --> Run["Run с test cases"]
        Run -->|"каждый test case"| Check{Output == Expected?}
        Check -->|All pass| AC[Accepted ✅]
        Check -->|Wrong| WA[Wrong Answer ❌]
        Run -->|timeout| TLE[Time Limit Exceeded ⏰]
        Run -->|OOM| MLE[Memory Limit Exceeded 💾]
    end
```

```yaml
# Docker run с ограничениями
docker run --rm \
  --memory=256m \
  --cpus=1 \
  --network=none \
  --read-only \
  --tmpfs /tmp:size=64m \
  --timeout 10 \
  judge-java:17 \
  java -Xmx200m Solution.java < input.txt
```

## 22.4 Процесс проверки

```mermaid
sequenceDiagram
    participant User
    participant Submit as Submission Service
    participant Kafka
    participant Worker as Judge Worker
    participant Result as Result Service

    User->>Submit: Submit code (Java, Python, ...)
    Submit->>Submit: Validate (size, language)
    Submit->>Kafka: Enqueue {submissionId, code, problemId}
    Submit-->>User: submissionId (pending)
    
    Kafka->>Worker: Dequeue
    Worker->>Worker: Create Docker container
    Worker->>Worker: Compile code
    
    loop Для каждого test case
        Worker->>Worker: Run with input → compare output
    end
    
    Worker->>Result: {submissionId, verdict: "AC", runtime: 45ms, memory: 12MB}
    Result-->>User: Результат через WebSocket/Polling
    Result->>Result: Update leaderboard if AC
```

## 22.5 Масштабирование при контестах

```mermaid
graph TD
    subgraph "Нормальный режим"
        W1a[Worker 1]
        W2a[Worker 2]
        W3a[Worker 3]
    end
    
    subgraph "Контест (auto-scale)"
        W1b[Worker 1]
        W2b[Worker 2]
        W3b[Worker 3]
        W4b[Worker 4 🆕]
        W5b[Worker 5 🆕]
        W6b[Worker N... 🆕]
    end
    
    HPA[Kubernetes HPA<br/>Scale on queue depth] --> W4b
    HPA --> W5b
    HPA --> W6b
```

**Стратегии:**
- **Pre-warm** Docker контейнеры (пул готовых контейнеров)
- **Auto-scaling** workers по глубине очереди (Kafka lag)
- **Priority queue:** контестные submissions выше обычных
- **Кэширование:** одинаковые решения → одинаковый результат

## 22.6 Leaderboard

```java
// Redis Sorted Set для лидерборда
// Score = solved * 10000 - penalty_minutes
public void updateLeaderboard(String contestId, String userId, 
                               int solved, int penaltyMinutes) {
    double score = solved * 10000.0 - penaltyMinutes;
    redisTemplate.opsForZSet().add(
        "contest:" + contestId + ":leaderboard", userId, score);
}

// Топ-100
public List<LeaderboardEntry> getTop100(String contestId) {
    Set<ZSetOperations.TypedTuple<String>> top = redisTemplate.opsForZSet()
        .reverseRangeWithScores("contest:" + contestId + ":leaderboard", 0, 99);
    // ...
}
```

---

[⬅ Такси](21-design-ride-hailing.md) | [🏠 К содержанию](../README.md)

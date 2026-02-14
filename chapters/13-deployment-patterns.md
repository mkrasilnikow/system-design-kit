# Глава 13. Паттерны развёртывания

---

Развёртывание (deployment) — один из самых рискованных этапов жизненного цикла приложения. Неудачный деплой может привести к downtime, потере данных, деградации производительности и финансовым потерям. В этой главе рассматриваются проверенные стратегии, которые минимизируют риски и обеспечивают безопасное обновление production-систем.

> **Ключевой принцип:** Деплой должен быть скучным. Если каждый деплой — стресс, значит, процесс нуждается в улучшении.

---

## 13.1 Rolling Deployment

```mermaid
graph LR
    subgraph "Шаг 1"
        R1a[v1 ✅]
        R1b[v1 ✅]
        R1c[v1 → v2 🔄]
        R1d[v1 ✅]
    end
    subgraph "Шаг 2"
        R2a[v1 ✅]
        R2b[v1 → v2 🔄]
        R2c[v2 ✅]
        R2d[v1 ✅]
    end
    subgraph "Финал"
        R3a[v2 ✅]
        R3b[v2 ✅]
        R3c[v2 ✅]
        R3d[v2 ✅]
    end
```

- ✅ Нет downtime, экономно по ресурсам
- ❌ Во время деплоя работают 2 версии одновременно
- ❌ Медленный откат

### Как это работает

Rolling deployment последовательно обновляет экземпляры приложения: старая версия заменяется новой по одному (или по несколько) инстансу за раз. В каждый момент часть кластера работает на v1, часть — на v2.

**Пошаговый процесс:**

1. **Выбор batch size** — определяется, сколько инстансов обновлять одновременно (например, 25% кластера).
2. **Drain connections** — выбранные инстансы выводятся из балансировщика, существующие запросы завершаются (graceful shutdown).
3. **Обновление** — на инстансе разворачивается новая версия.
4. **Health check** — после запуска проверяется readiness probe. Если инстанс здоров, он возвращается в балансировщик.
5. **Следующий batch** — повторяется для следующей группы инстансов.

**Инфраструктурные требования:**
- Load balancer с поддержкой health checks (ALB, Nginx, Envoy)
- Graceful shutdown в приложении (обработка SIGTERM)
- Backward-compatible API между v1 и v2

**Процедура отката:** Запуск rolling deployment с предыдущей версией. Это занимает столько же времени, сколько прямой деплой — основной недостаток.

**Kubernetes реализация:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-service
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # максимум 1 дополнительный pod
      maxUnavailable: 0   # все старые pod работают пока новый не готов
```

**Когда использовать:** Stateless-сервисы, где допустимо одновременное существование двух версий, и ресурсы ограничены (нет возможности держать второй кластер).

---

## 13.2 Blue-Green Deployment

```mermaid
graph TD
    LB[Load Balancer]

    subgraph "Blue (текущее)"
        B1[v1]
        B2[v1]
        B3[v1]
    end

    subgraph "Green (новое)"
        G1[v2]
        G2[v2]
        G3[v2]
    end

    LB -->|100% трафика| B1
    LB -->|100% трафика| B2
    LB -->|100% трафика| B3
    LB -.->|переключение| G1
    LB -.->|переключение| G2
    LB -.->|переключение| G3
```

- ✅ Мгновенное переключение и откат
- ❌ Удвоенные ресурсы
- ❌ Миграции БД должны быть backward-compatible

### Как это работает

Поддерживаются два идентичных production-окружения: Blue (текущее) и Green (новое). В любой момент только одно из них обслуживает трафик.

**Пошаговый процесс:**

1. **Подготовка Green** — разворачивается новая версия на неактивном окружении.
2. **Smoke-тесты** — на Green запускаются автоматические тесты (не на production-трафике).
3. **Переключение DNS/LB** — балансировщик перенаправляет 100% трафика с Blue на Green.
4. **Мониторинг** — в течение определённого периода (15-30 минут) Blue сохраняется в готовности.
5. **Очистка или ротация** — Blue становится площадкой для следующего деплоя.

**Инфраструктурные требования:**
- Два полностью идентичных окружения (удвоение cost)
- DNS с низким TTL или load balancer с мгновенным переключением
- Shared storage / база данных (или механизм синхронизации)

**Процедура отката:** Мгновенная — переключение трафика обратно на Blue. Занимает секунды.

**Пример из реальной жизни:** Amazon использует blue-green deployment для своих сервисов. AWS Elastic Beanstalk и AWS CodeDeploy нативно поддерживают эту стратегию. При переключении URL swap между двумя окружениями занимает менее 1 секунды.

**Критический момент — база данных:** Blue и Green обычно работают с одной БД. Это означает, что миграции должны быть backward-compatible (подробнее в разделе 13.7).

---

## 13.3 Canary Deployment

```mermaid
graph TD
    LB[Load Balancer]

    subgraph "Stable (95%)"
        S1[v1]
        S2[v1]
        S3[v1]
    end

    subgraph "Canary (5%)"
        C1[v2 🐤]
    end

    LB -->|95%| S1
    LB -->|95%| S2
    LB -->|95%| S3
    LB -->|5%| C1

    C1 --> Mon{Мониторинг OK?}
    Mon -->|Да| Expand[Постепенно → 100%]
    Mon -->|Нет| Rollback[Откат canary]
```

- ✅ Минимальный blast radius
- ✅ A/B тестирование на реальном трафике
- ❌ Сложная настройка routing (Istio, Nginx weighted)

### Как это работает

Новая версия деплоится на небольшое подмножество инстансов (canary — "канарейка в шахте"), которое получает малую долю production-трафика. Метрики canary сравниваются с baseline (stable).

**Пошаговый процесс:**

1. **Деплой canary** — 1-5% инстансов обновляются до v2.
2. **Направление трафика** — canary получает 1-5% production-трафика.
3. **Сбор метрик** — latency, error rate, CPU, memory, бизнес-метрики (конверсия, revenue).
4. **Автоматический анализ** — система сравнивает метрики canary vs baseline.
5. **Решение** — если метрики в норме, постепенно увеличиваем долю (5% → 25% → 50% → 100%). Если нет — откат canary.

**Инфраструктурные требования:**
- Traffic splitting (Istio VirtualService, Nginx weighted upstream, AWS ALB weighted target groups)
- Observability stack (Prometheus + Grafana, Datadog)
- Автоматический анализ метрик (Kayenta, Flagger)

### Netflix Canary Analysis (реальный пример)

Netflix — пионер canary deployments. Их инструмент **Kayenta** (open-source) автоматически анализирует canary:

```
Canary Score = f(latency_diff, error_rate_diff, cpu_diff, custom_metrics_diff)

Score > 80  → Promote (расширить canary)
Score 50-80 → Продолжить наблюдение
Score < 50  → Rollback
```

Netflix деплоит сотни раз в день. Каждый деплой проходит через canary pipeline:
- **Regional canary** — сначала деплой в один регион (us-east-1)
- **Bake time** — минимум 3 часа наблюдения
- **Automated promotion** — если Kayenta даёт зелёный свет, деплой расширяется на остальные регионы

**Istio VirtualService для canary:**

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-service
spec:
  hosts:
    - my-service
  http:
    - route:
        - destination:
            host: my-service
            subset: stable
          weight: 95
        - destination:
            host: my-service
            subset: canary
          weight: 5
```

---

## 13.4 Shadow / Dark Launch (Теневое развёртывание)

```mermaid
graph TD
    LB[Load Balancer]

    subgraph "Production"
        S1[v1 — обслуживает трафик]
    end

    subgraph "Shadow"
        SH1[v2 — получает копию трафика]
    end

    LB -->|"100% трафика (ответ клиенту)"| S1
    LB -.->|"копия трафика (ответ игнорируется)"| SH1

    SH1 --> Compare["Сравнение ответов v1 vs v2"]
```

### Как это работает

Production-трафик дублируется (mirror) на shadow-окружение с новой версией. Ответы shadow-окружения **не отправляются клиентам** — они используются только для сравнения с production.

**Пошаговый процесс:**

1. **Деплой shadow** — v2 разворачивается в отдельном окружении.
2. **Traffic mirroring** — 100% (или часть) production-запросов копируется на shadow.
3. **Сравнение** — ответы v1 и v2 сравниваются (correctness, latency, errors).
4. **Анализ** — если v2 даёт корректные ответы с приемлемой latency, переходим к canary или blue-green.

**Когда использовать:**
- Рефакторинг критичных сервисов (платёжные системы, поисковые движки)
- Миграция на новый технологический стек
- Тестирование ML-моделей на реальных данных

**Ограничения:**
- ❌ Нельзя использовать для операций с side effects (запись в БД, отправка email, списание денег)
- ❌ Удвоенная нагрузка на downstream-сервисы
- Требуется фильтрация мутирующих запросов

**Пример:** Twitter использовал shadow/dark launch при миграции с Ruby on Rails на Scala (проект Diffy). Production-трафик зеркалировался на новый стек, и ответы автоматически сравнивались.

**Istio traffic mirroring:**

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-service
spec:
  hosts:
    - my-service
  http:
    - route:
        - destination:
            host: my-service
            subset: stable
      mirror:
        host: my-service
        subset: shadow
      mirrorPercentage:
        value: 100.0
```

---

## 13.5 A/B Testing Deployment

```mermaid
graph TD
    LB[Load Balancer / Feature Flag]

    subgraph "Группа A (50%)"
        A1["v1 — старый checkout flow"]
    end

    subgraph "Группа B (50%)"
        B1["v2 — новый checkout flow"]
    end

    LB -->|"user_id % 2 == 0"| A1
    LB -->|"user_id % 2 == 1"| B1

    A1 --> Metrics["Метрики: конверсия, revenue, bounce rate"]
    B1 --> Metrics
    Metrics --> Decision["Статистический анализ → решение"]
```

### Отличие от Canary

| | Canary | A/B Testing |
|-|--------|-------------|
| **Цель** | Техническая валидация (ошибки, latency) | Бизнес-валидация (конверсия, revenue) |
| **Routing** | Случайный процент трафика | Детерминированный (по user/segment) |
| **Длительность** | Часы | Дни-недели |
| **Метрики** | Error rate, latency, CPU | Conversion, CTR, ARPU |

**Ключевой принцип:** один и тот же пользователь всегда должен видеть одну и ту же версию (sticky routing), иначе результаты эксперимента будут недостоверны.

**Пример: Facebook Progressive Rollout**

Facebook использует систему **Gatekeeper** для управления A/B тестами и progressive rollout:

1. **Внутренний dogfooding** — новая фича доступна только сотрудникам Facebook (~100K пользователей)
2. **1% rollout** — открытие для 1% пользователей в одном регионе
3. **10% rollout** — расширение при положительных метриках
4. **50% A/B тест** — полноценный эксперимент с контрольной группой
5. **100% rollout** — полное развёртывание

За одну неделю в Facebook параллельно работают ~10,000 экспериментов. Система автоматически обнаруживает конфликты между экспериментами.

---

## 13.6 CI/CD Pipeline

```mermaid
graph LR
    Dev[Developer] -->|git push| CI["CI Pipeline"]

    subgraph "Continuous Integration"
        CI --> Build["Build & Unit Tests"]
        Build --> Integration["Integration Tests"]
        Integration --> SAST["Security Scan (SAST)"]
        SAST --> Artifact["Build Artifact<br/>(Docker Image)"]
    end

    Artifact --> CD["CD Pipeline"]

    subgraph "Continuous Delivery"
        CD --> Staging["Deploy to Staging"]
        Staging --> SmokeTest["Smoke Tests"]
        SmokeTest --> Approval{"Manual Approval<br/>(опционально)"}
        Approval --> Canary["Canary Deploy"]
        Canary --> FullDeploy["Full Rollout"]
    end
```

### Этапы CI Pipeline

| Этап | Что проверяется | Время | Инструменты |
|------|----------------|-------|-------------|
| **Compile / Build** | Код компилируется | ~1 мин | Maven, Gradle, npm |
| **Unit Tests** | Бизнес-логика корректна | ~3 мин | JUnit, Jest, pytest |
| **Integration Tests** | Взаимодействие компонентов | ~10 мин | Testcontainers, WireMock |
| **Security Scan** | Нет уязвимостей | ~5 мин | SonarQube, Snyk, Trivy |
| **Build Artifact** | Docker image создан | ~2 мин | Docker, Buildpacks |
| **Push to Registry** | Артефакт сохранён | ~1 мин | ECR, GCR, Docker Hub |

### Этапы CD Pipeline

1. **Deploy to Staging** — автоматический деплой в staging-окружение
2. **Smoke/E2E Tests** — проверка критических user flows
3. **Canary / Blue-Green** — деплой по выбранной стратегии
4. **Automated Rollback** — откат при превышении error budget

### Best Practices

- **Trunk-based development** — короткоживущие ветки, частые мержи в main
- **Immutable artifacts** — один Docker image для всех окружений
- **Infrastructure as Code** — Terraform, Pulumi для управления инфраструктурой
- **GitOps** — ArgoCD / Flux для декларативных деплоев в Kubernetes
- **Build once, deploy many** — один артефакт проходит все окружения

**Пример: Google Borg Deployments**

Google деплоит ~тысячи сервисов ежедневно через систему Borg (предшественник Kubernetes):

- **Automated canary analysis** — каждый деплой проходит через автоматический canary
- **Progressive rollout** — деплой по зонам (cell → cluster → datacenter → region)
- **Error budgets** — если сервис уже израсходовал error budget (SLO), деплой блокируется автоматически
- **Rollback** — автоматический откат при превышении порога ошибок в любой зоне

---

## 13.7 Миграции базы данных при деплое

Миграции БД — самая сложная часть deployment, потому что базу данных **нельзя откатить так же легко**, как код.

### Expand-Contract Pattern

```mermaid
graph LR
    subgraph "Фаза 1: Expand"
        E1["Добавить новый столбец<br/>email_new VARCHAR(255)"]
        E2["Деплой v2:<br/>пишет в оба столбца"]
        E3["Backfill:<br/>копирование старых данных"]
    end

    subgraph "Фаза 2: Contract"
        C1["Деплой v3:<br/>читает только из email_new"]
        C2["Удалить старый столбец<br/>email"]
        C3["Переименовать email_new → email"]
    end

    E1 --> E2 --> E3 --> C1 --> C2 --> C3
```

**Пример: переименование столбца `email` → `email_address`**

Нельзя просто сделать `ALTER TABLE RENAME COLUMN` — во время деплоя часть инстансов будет искать старое имя.

**Шаг 1 (Expand):** Добавляем новый столбец
```sql
ALTER TABLE users ADD COLUMN email_address VARCHAR(255);
```

**Шаг 2:** Деплоим код, который **пишет в оба столбца, читает из нового** (с fallback на старый)
```java
public void updateEmail(long userId, String email) {
    jdbcTemplate.update(
        "UPDATE users SET email = ?, email_address = ? WHERE id = ?",
        email, email, userId);
}

public String getEmail(long userId) {
    return jdbcTemplate.queryForObject(
        "SELECT COALESCE(email_address, email) FROM users WHERE id = ?",
        String.class, userId);
}
```

**Шаг 3:** Backfill — копируем данные из старого столбца в новый
```sql
UPDATE users SET email_address = email WHERE email_address IS NULL;
```

**Шаг 4 (Contract):** Когда все инстансы на новой версии — удаляем старый столбец
```sql
ALTER TABLE users DROP COLUMN email;
```

### Правила безопасных миграций

| Операция | Безопасно? | Как делать правильно |
|----------|:---------:|---------------------|
| Добавить столбец | ✅ | С DEFAULT NULL, без NOT NULL |
| Удалить столбец | ❌ напрямую | Expand-Contract (2 деплоя) |
| Переименовать столбец | ❌ напрямую | Expand-Contract (3 деплоя) |
| Добавить индекс | ⚠️ | `CREATE INDEX CONCURRENTLY` (Postgres) |
| Изменить тип столбца | ❌ напрямую | Создать новый столбец + backfill |
| Добавить таблицу | ✅ | Безопасно |

**Инструменты:** Flyway, Liquibase (Java), Alembic (Python), gh-ost (MySQL online schema migration от GitHub).

**Пример из реальной жизни:** GitHub разработал **gh-ost** — инструмент для zero-downtime миграций MySQL. Вместо `ALTER TABLE` (который блокирует таблицу) gh-ost создаёт ghost-таблицу, копирует данные через binlog replication и атомарно подменяет таблицы.

---

## 13.8 Сравнительная таблица стратегий

| Стратегия | Downtime | Ресурсы | Откат | Blast Radius | Сложность |
|-----------|:--------:|:-------:|:-----:|:------------:|:---------:|
| **Rolling** | Нет | 1x + surge | Медленный | Высокий | Низкая |
| **Blue-Green** | Нет | 2x | Мгновенный | Полный (при ошибке) | Средняя |
| **Canary** | Нет | 1x + canary | Быстрый | Минимальный | Высокая |
| **Shadow/Dark** | Нет | 2x | Не требуется | Нулевой | Высокая |
| **A/B Testing** | Нет | 1x + variant | Быстрый | Контролируемый | Высокая |
| **Recreate** | Да | 1x | Медленный | Полный | Низкая |

### Как выбрать стратегию

```mermaid
graph TD
    Start["Выбор стратегии деплоя"] --> Q1{"Допустим ли downtime?"}
    Q1 -->|Да| Recreate["Recreate<br/>(самая простая)"]
    Q1 -->|Нет| Q2{"Нужна бизнес-валидация?"}
    Q2 -->|Да| AB["A/B Testing"]
    Q2 -->|Нет| Q3{"Ресурсы ограничены?"}
    Q3 -->|Да| Rolling["Rolling Deployment"]
    Q3 -->|Нет| Q4{"Нужен мгновенный откат?"}
    Q4 -->|Да| BlueGreen["Blue-Green"]
    Q4 -->|Нет| Canary["Canary Deployment"]
```

---

## 13.9 Best Practices

1. **Деплоите часто, маленькими порциями** — чем меньше изменений в одном деплое, тем проще найти проблему и откатить.
2. **Автоматизируйте всё** — ручной деплой = человеческие ошибки. CI/CD pipeline обязателен.
3. **Feature flags вместо feature branches** — деплойте код без включения фичи, включайте через toggle.
4. **Backward-compatible changes** — новая версия должна уметь работать со старой схемой БД и старым форматом сообщений.
5. **Observability** — метрики, логи, трейсы. Без них невозможно принять решение о promote/rollback.
6. **Automated rollback** — настройте автоматический откат при превышении error rate.
7. **Decouple deploy from release** — деплой (код на сервере) и релиз (фича доступна пользователям) — разные вещи.

---

[⬅ Архитектура](12-architecture.md) | [Далее: Событийная архитектура ➡](14-event-driven-consensus.md)

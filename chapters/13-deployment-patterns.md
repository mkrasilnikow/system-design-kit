# Глава 13. Паттерны развёртывания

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

---

[⬅ Архитектура](12-architecture.md) | [Далее: Событийная архитектура ➡](14-event-driven-consensus.md)

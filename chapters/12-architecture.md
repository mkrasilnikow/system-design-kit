# Глава 12. Архитектура информационных систем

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

[⬅ CAP, CDN, CDC](11-cap-cdn-cdc.md) | [Далее: Деплой ➡](13-deployment-patterns.md)

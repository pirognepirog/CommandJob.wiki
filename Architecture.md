# Архитектура

## Компонентная диаграмма

```mermaid
flowchart TB
    Client[Клиент]
    TG[Telegram]
    ExtSys[Внешняя система]

    subgraph App["Recommendation Service (Spring Boot)"]
        API[Recommendation API]
        Bot[Telegram Bot Handler]
        Admin[Admin API<br/>управление правилами]
        StatsAPI[Statistics API]
        RecSvc[Recommendation Service]
        RuleEngine[Rule Engine<br/>динамические + статические правила]
        StatsSvc[Statistics Service]
    end

    DB[(PostgreSQL)]
    Cache[(Redis Cache)]

    Client -->|HTTP| API
    TG -->|long polling| Bot
    ExtSys -->|HTTP| StatsAPI
    ExtSys -->|HTTP| Admin

    API --> RecSvc
    Bot --> RecSvc
    Admin --> RuleEngine
    StatsAPI --> StatsSvc

    RecSvc --> RuleEngine
    RecSvc --> Cache
    RecSvc --> DB
    RuleEngine --> DB
    StatsSvc --> DB

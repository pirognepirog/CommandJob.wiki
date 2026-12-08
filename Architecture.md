## Компонентная диаграмма

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 50, 'rankSpacing': 50, 'padding': 15}}}%%
flowchart TB
    Client[Клиент]
    TG[Telegram]
    ExtSys[Внешняя система]

    subgraph App["Recommendation Service (Spring Boot)"]
        API[Recommendation API]
        Bot[Telegram Bot<br/>Handler]
        Admin[Admin API<br/>управление<br/> правилами]
        StatsAPI[Statistics API]
        RecSvc[Recommendation<br/>Service]
        RuleEngine[Rule Engine<br/>динамические +<br/>статические правила]
        StatsSvc[Statistics<br/>Service]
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
```
## Activity Diagram
```mermaid
flowchart TD
    A([Запрос <br/>рекомендаций]) --> B{Есть в кеше?}
    B -- Да --> C[Вернуть из кеша]
    C --> Z([Ответ])

    B -- Нет --> D[Загрузить <br/>динамические <br/>правила из БД]
    D --> E[Применить <br/>динамические <br/>правила]
    E --> F[Применить <br/>статические правила<br/>из ТЗ-1]
    F --> G[Сохранить <br/>результат в кеш]
    G --> H[Обновить <br/>статистику]
    H --> Z
## Переменные среды Spring Boot

Для подключения к базе данных PostgreSQL в рабочей среде приложение использует внешние переменные среды. 
Spring Boot автоматически сопоставляет свойства из `application.properties` с переменными среды (в верхнем регистре, точки заменяются на подчеркивания).

| Свойство в `application.properties` | Переменная среды |
|-------------------------------------|------------------|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` |

### Пример запуска с переменными среды (Linux/macOS)

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/command_job_db
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=postgres

java -jar target/CommandJob-1.0-SNAPSHOT.jar
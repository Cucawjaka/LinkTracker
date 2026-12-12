# LinkTracker

LinkTracker — микросервисное приложение для отслеживания обновлений на GitHub и Stack Overflow с отправкой уведомлений пользователям через Telegram-бота.

Проект состоит из двух самостоятельных микросервисов, объединённых в данном репозитории с помощью Git Submodules для удобства ознакомления с проектом.

## Архитектура

- **[bot-service](https://github.com/Cucawjaka/bot-service)** — микросервис, отвечающий за взаимодействие с пользователями через Telegram, управление подписками и отправку уведомлений об обновлениях.
- **[scrapper-service](https://github.com/Cucawjaka/scrapper-service)** — микросервис, отвечающий за хранение отслеживаемых ссылок, периодическую проверку обновлений на внешних ресурсах и передачу событий в Bot Service.

Для межсервисного взаимодействия предусмотрены REST API, gRPC и Apache Kafka.

## Технологический стек

- **Backend:** Python 3.12, FastAPI, Aiogram, Dishka.
- **Хранение данных:** PostgreSQL, SQLAlchemy, asyncpg, Alembic, Valkey.
- **Межсервисное взаимодействие:** REST, gRPC, Apache Kafka.
- **Мониторинг:** Prometheus, Grafana, Structlog.
- **Тестирование:** Pytest, Testcontainers, k6.
- **Инфраструктура:** Docker, Docker Compose, GitLab CI/CD, Poetry.

## Клонирование репозитория

```bash
git clone --recurse-submodules git@github.com:Cucawjaka/LinkTracker.git
```

Каждый микросервис имеет собственный README с инструкциями по настройке, запуску и тестированию.

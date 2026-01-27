![banner](https://placehold.co/1200x300?text=Sbor+Event+Platform)

# Sbor — Event Platform 🎟️

Микросервисная платформа для организации мероприятий: пользователи, события, билеты и уведомления. Проект демонстрирует построение распределённой системы на Go с API Gateway, JWT‑авторизацией и асинхронными событиями через Kafka.

## Основные возможности
- API Gateway с проверкой JWT и проксированием запросов
- CRUD для пользователей, событий и билетов
- Асинхронные уведомления через Kafka
- Разделение на сервисы: user, event, ticket, notification
- Конфигурация и запуск через Docker Compose

## Стек технологий
- Go 1.24 — основной язык
- Gin — HTTP‑фреймворк
- PostgreSQL — хранение данных
- Kafka — событийное взаимодействие сервисов
- Docker / Docker Compose — инфраструктура
- JWT — аутентификация

## Быстрый старт
**Требования**
- Docker + Docker Compose

**Установка**
```bash
git clone <repo-url>
cd sbor
cp .env.example .env
```

**Запуск**
```bash
docker compose up --build
```

## Дополнительные команды
```bash
docker compose down      # остановка сервисов
make lint               # линтинг Go‑кода
make tidy               # обновление зависимостей
```

## Команда разработчиков
- Dzhambulat - https://github.com/dzhambazbiev-ux — Backend Developer 👨‍💻
- Suleiman - https://github.com/makaziev - Backend Developer 👨‍💻
- Vakha - https://github.com/Strannik-chr- Backend Developer 👨‍💻
- Dzhabrail - https://github.com/wiwiieie011- Backend Developer 👨‍💻

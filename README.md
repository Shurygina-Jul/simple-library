# Simple Library — полный стек

Monorepo: бэкенд, фронт и Docker Compose в одной папке.

```
simple-library/
├── simple-compose.yml   ← общий запуск
├── simple-be/           ← API (Fastify + Prisma)
└── simple-fe/           ← фронт (Vue 3 + Tailwind)
```

## Быстрый старт

```bash
docker compose -f simple-compose.yml up --build
```

| Сервис | URL |
| --- | --- |
| Фронт | http://localhost:5173 |
| API | http://localhost:3000 |
| Swagger | http://localhost:3000/docs |
| PostgreSQL | `localhost:5432` |

Только база:

```bash
docker compose -f simple-compose.yml up db
```

Остановка:

```bash
docker compose -f simple-compose.yml down
```

## Локальная разработка без Docker для API/FE

```bash
docker compose -f simple-compose.yml up db
```

Далее в `simple-be` и `simple-fe` — см. README в каждой папке.
# simple-library

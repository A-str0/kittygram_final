# Kittygram: контейнеры и CI/CD

Проект поднимается локально в Docker на `http://localhost:9000`, отдельный
сервер не нужен. Публикация образов и деплой по SSH в workflow отключены и
включаются переменной `DEPLOY_ENABLED=true` — на случай, если позже появится
удалённая машина.

## 1. Запуск локально

```bash
docker compose up -d --build
```

- приложение: http://localhost:9000
- админка: http://localhost:9000/admin/
- суперпользователь: `docker compose exec backend python manage.py createsuperuser`
- логи: `docker compose logs -f backend gateway`
- остановка: `docker compose down` (с удалением БД: `docker compose down -v`)

Проверка API:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:9000/
curl -s -X POST http://localhost:9000/api/users/ \
  -H 'Content-Type: application/json' -d '{"username":"x","password":"y"}'
```

Второй запрос должен вернуть `400` и JSON с ключом `password`.

## 2. Как это устроено

| Сервис | Роль |
|---|---|
| `db` | PostgreSQL 13, данные в volume `pg_data`, healthcheck `pg_isready` |
| `backend` | gunicorn на 8000; entrypoint делает `migrate` и `collectstatic` |
| `frontend` | собирает CRA и копирует `build/` в volume `static`, затем завершается |
| `gateway` | nginx: `/api/` и `/admin/` → backend, `/static/` и `/media/` → volumes |

Статика: `frontend` кладёт в volume `index.html` и `static/` (js/css),
`collectstatic` — в `static/static/` (админка, DRF). gateway отдаёт
`/static/` из `static/static/`, поэтому работают оба набора файлов.

Переменные окружения — в `.env` (см. `.env.example`). Для локального запуска
достаточно значений по умолчанию: `DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1`,
`DJANGO_CSRF_TRUSTED_ORIGINS=http://localhost:9000`.

## 3. CI на GitHub Actions

Пуш в `main` запускает:

1. `lint` — `ruff check backend/`;
2. `backend_tests` — `python backend/manage.py test` (SQLite, без БД);
3. `frontend_tests` — `CI=true npm test`;
4. `build_and_push` — сборка и пуш `kittygram_backend`, `kittygram_frontend`,
   `kittygram_gateway` в Docker Hub;
5. `deploy` — `docker compose pull && up -d` по SSH;
6. `notify` — сообщение в Telegram после успешной сборки (или после деплоя,
   если он включён).

### Публикация образов на Docker Hub

1. Создайте access token: Docker Hub → Account settings → Security → New
   access token (права Read & Write).
2. Добавьте секреты: `DOCKER_USERNAME` (логин) и `DOCKER_PASSWORD` (токен).
3. Включите шаг сборки:

   ```
   Settings → Secrets and variables → Actions → Variables → New variable
   PUBLISH_IMAGES = true
   ```

4. Запушьте в `main` — workflow соберёт и отправит
   `<логин>/kittygram_backend`, `..._frontend`, `..._gateway` с тегом `latest`.
5. Сделайте репозитории **публичными** в Docker Hub (Settings → Visibility),
   иначе приёмочный тест не увидит образы.

Проверка: `docker pull <логин>/kittygram_backend:latest`.

### Деплой на сервер (необязательно)

Шаги `deploy` и `notify` включаются переменной `DEPLOY_ENABLED=true`. Для них
нужны секреты `HOST`, `USER`, `SSH_KEY`, `SSH_PASSPHRASE`, `PROJECT_DIR`,
`TELEGRAM_TO`, `TELEGRAM_TOKEN`. На сервере в `PROJECT_DIR` должны лежать
`docker-compose.production.yml` и production-`.env`; gateway слушает только
`127.0.0.1:9000`, наружу его публикует host-nginx с TLS.

Без сервера оставьте `DEPLOY_ENABLED` незаданной: CI будет зелёным, а
`deploy` — пропущен.

### Telegram

Добавьте секреты `TELEGRAM_TOKEN` (токен бота от @BotFather) и `TELEGRAM_TO`
(chat_id получателя). Пока их нет, шаг уведомления просто пропускается, сборка
остаётся зелёной.

## 4. Файл `tests.yml`

Приёмочные тесты (`pytest`) проверяют живой стенд, поэтому для локального
запуска их значения не нужны. Если стенд появится, заполните:

- `repo_owner` — логин GitHub (`A-str0`);
- `kittygram_domain`, `taski_domain` — полные `https://...` адреса, один IP;
- `dockerhub_username` — логин Docker Hub;
- `EDU_PROVISIONING_ID` — идентификатор учебного облачного ресурса из консоли
  практикума (начинается с `s`); `s000000` — заглушка, тест её не принимает.

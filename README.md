# Helpdesk CI

Учебный HTTP-сервис регистрации обращений в IT-поддержку. Пример проблемы: корпоративный сервис недоступен, поэтому обращению нужен приоритет `critical` со сроком реакции 15 минут.

## Данные для сдачи

- ФИО: **Абдулкеримов Али Арсенович**
- Группа: **3р1**
- Репозиторий GitHub: [XzSuven/DevOps-cp3](https://github.com/XzSuven/DevOps-cp3)
- PR `feature/pipeline` → `develop`: [PR #1](https://github.com/XzSuven/DevOps-cp3/pull/1)
- PR `feature/critical-priority` → `develop`: [PR #2](https://github.com/XzSuven/DevOps-cp3/pull/2)
- Красный запуск Actions для critical до исправления: [красный run #3](https://github.com/XzSuven/DevOps-cp3/actions/runs/49152349738)
- Зелёный запуск Actions после исправления: [зелёный run #4](https://github.com/XzSuven/DevOps-cp3/actions/runs/49152477765)
- PR `release/1.0.0` → `main`: [PR #4](https://github.com/XzSuven/DevOps-cp3/pull/4)
- PR `release/1.0.0` → `develop`: [PR #3](https://github.com/XzSuven/DevOps-cp3/pull/3)
- Полный SHA коммита выпуска в `main`: [`3c2826d77532334f0ff37d28ec57038813c7522b`](https://github.com/XzSuven/DevOps-cp3/commit/3c2826d77532334f0ff37d28ec57038813c7522b)
- Опубликованный пакет GHCR: [страница пакета](https://github.com/XzSuven/DevOps-cp3/pkgs/container/devops-cp3), `ghcr.io/xzsuven/devops-cp3` (публичный)

GitHub Release: [v1.0.0](https://github.com/XzSuven/DevOps-cp3/releases/tag/v1.0.0). Успешная публикация образа: [Actions run #10](https://github.com/XzSuven/DevOps-cp3/actions/runs/49153411202).

## Локальный запуск

Нужны Node.js 22.13+ и Docker Compose. Выполняйте команды из корня проекта в Bash.

```bash
npm ci
npm run lint
npm test
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"Corporate service unavailable","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

### Запуск опубликованного GHCR-образа

Пакет публичный, `docker login` не нужен. Используйте тот же Compose с образом из main:

```bash
APP_IMAGE=ghcr.io/xzsuven/devops-cp3:3c2826d77532334f0ff37d28ec57038813c7522b docker compose pull app
APP_IMAGE=ghcr.io/xzsuven/devops-cp3:3c2826d77532334f0ff37d28ec57038813c7522b docker compose up -d --wait --no-build
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"Corporate service unavailable","priority":"critical"}' http://localhost:3000/tickets
APP_IMAGE=ghcr.io/xzsuven/devops-cp3:3c2826d77532334f0ff37d28ec57038813c7522b docker compose down
```

Ожидаемый ответ на создание critical-заявки содержит `"priority":"critical"` и `"response_minutes":15`. Именованный том `helpdesk_data` сохраняет локальную базу. Для сброса данных потребуется отдельно удалить этот том; не используйте `down -v`, если хотите сохранить заявки.

## Интеграционные тесты с PostgreSQL

Используется отдельная одноразовая база `helpdesk_test` на порту 55432. Рабочая БД `helpdesk` не затрагивается.

```bash
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down
```

Интеграционные тесты поднимают HTTP API, проверяют health, создание заявки, ответ API и сохранённую SQL-запись. Защитная проверка не позволяет запустить их с именем рабочей базы.

## CI/CD

Workflow находится в `.github/workflows/ci-cd.yml`.

1. `lint` запускает ESLint.
2. `test` зависит от `lint`, поднимает PostgreSQL 16 с отдельной базой и запускает unit и API/SQL интеграционные тесты.
3. `build-and-push` зависит от `test` и выполняется только для события `push` в `main`. Он собирает контейнер и публикует в GHCR теги `latest` и полный SHA коммита. GitHub предоставляет `GITHUB_TOKEN` автоматически; секрет вручную не создаётся.

**CI** автоматически проверяет изменения при push и PR в `main`/`develop`. **Continuous Delivery** здесь — сборка и публикация проверенного контейнера в GHCR после попадания релиза в `main`. **Deployment** — запуск образа в окружении; в этой работе автоматического production-деплоя нет. Образ из GHCR запускается локально вручную с Compose и настоящей БД.

Защита `main` и `develop` требует PR и успешные `lint`/`test`. Путь выполнен feature → develop → release → main. Для доказательства бага test-only PR #2 дал красный run #3; после добавления `critical: 15` run #4 прошёл lint, unit и PostgreSQL integration. Публикация SHA/latest подтверждена успешным Actions run #10. Локальную проверку опубликованного образа с Docker Desktop выполните командами выше перед защитой.

## Связанные материалы для защиты

Сохраните реальные подтверждения шести этапов: локальные проверки и Compose; первый PR с зелёными lint/test и пропущенной публикацией; красный PR critical с блокировкой слияния; зелёное исправление; push в main с публикацией SHA/latest и PR релиза; запуск SHA-образа GHCR с ответом API `critical=15`.


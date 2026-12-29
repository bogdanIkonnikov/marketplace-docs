---
sidebar_position: 1
title: Деплой и устройство production
description: Как выпустить изменения из main, проверить сервисы и восстановить работу после неудачного релиза.
---

Для релиза влейте PR в `main` нужного репозитория. В GitHub Actions дождитесь успешных **Build** и **Deploy** для одного SHA. Проверьте сайт и сценарий из PR. Ветка `develop` сама по себе production не обновляет.

| Что | Где смотреть |
| --- | --- |
| Backend | [Actions](https://github.com/feodrjob/marketplace-Backend-/actions) · [workflows](https://github.com/feodrjob/marketplace-Backend-/tree/main/.github/workflows) · [скрипт деплоя](https://github.com/feodrjob/marketplace-Backend-/blob/main/deploy/deploy-backend.sh) |
| Frontend | [Actions](https://github.com/feodrjob/marketplace-frontend-/actions) · [workflows](https://github.com/feodrjob/marketplace-frontend-/tree/main/.github/workflows) · [скрипт деплоя](https://github.com/feodrjob/marketplace-frontend-/blob/main/deploy/deploy-frontend.sh) |

## Как коммит попадает в production

1. **Проверки.** PR в main запускает CI. После push в main или ручного запуска Build на main workflow `build.yml` снова вызывает `ci.yml`. Backend проверяет обработку конфигурации и выполняет Gradle build с тестами на Java 21 и PostgreSQL 17. Frontend использует Node 22 и pnpm 10, проверяет типы и стиль, сборку, зависимости, синтаксис скрипта и Docker-сборку.
2. **Публикация.** Buildx собирает `linux/amd64` и публикует в GitHub Container Registry (GHCR) через `GITHUB_TOKEN`. Backend собирает матрицу `auth`, `catalog`, `media`, `minio`, `commerce`, `gateway`. Frontend выпускает свой образ. У каждого есть теги `latest` и полный SHA коммита.
3. **Выбор релиза.** `deploy-swarm.yml` реагирует на завершение Build в main через `workflow_run`. Job использует environment `production`, проверяет успех сборки и совпадение её SHA с текущей вершиной main. Сообщение `Build is no longer the main tip` означает, что нужно проверить более новый запуск. Повтор старого Deploy для отката не сработает.
4. **Запуск на сервере.** GitHub Actions запускает скрипт из релизного коммита на виртуальной машине (ВМ). Оба репозитория используют общую блокировку с ожиданием до пяти минут. Порядок одновременных релизов не гарантирован.
5. **Обновление.** ВМ скачивает образ по SHA. Скрипт фиксирует его точный идентификатор (digest) и после обновления сверяет образ в Docker Swarm с ожидаемым.

Если меняется контракт API, сначала выпустите обратно совместимый backend. Проверьте его со старым клиентом и только затем выпускайте новый frontend.

### Что меняет backend

[Скрипт конфигурации](https://github.com/feodrjob/marketplace-Backend-/blob/main/deploy/runtime_config.py) сверяет параметры базы данных и подготавливает окружение. Скрипт деплоя сравнивает контрольную сумму исходников и текущий образ каждого сервиса с результатом предыдущего выпуска. Если совпали оба значения, образ пропускается. Поэтому у сервисов могут быть разные SHA после успешного релиза.

- В расчёт входят каталог модуля и общие файлы Gradle. Для commerce дополнительно учитывается `infra/commerce-stack.yml`, для gateway — `infra/gateway-stack.yml`, для MinIO берётся только `infra/minio/`. При изменении общих файлов вне этих путей проверьте список `inputs` в workflow.
- Все нужные образы скачиваются до замены контейнеров. Если media и MinIO отсутствуют вместе, скрипт создаёт их из `infra/media-stack.yml`. Если отсутствует только один, деплой останавливается.
- На каждом релизе отдельно применяются определения `commerce` и `gateway`. Затем по очереди обновляются изменившиеся `auth`, `catalog`, `minio` и `media`. Скрипт ждёт `healthy` до 48 проверок с интервалом 5 секунд и записывает результат по каждому сервису.
- Даже при неизменных образах выполняется `sync` для управляемых переменных и правил Traefik. Затем `verify-routing` проверяет через локальный HTTPS маршруты cart, wallet, orders, favorites и favorites/ids. Без токена ожидается 401 с JSON-полем `detail`, равным `Access token required`. Другой 401 может вернуть резервный маршрут через auth.

### Что меняет frontend

Скрипт обновляет только frontend, сверяет образ, проверяет по HTTPS корень сайта через Traefik на самой ВМ и сохраняет версию успешного релиза. Доступ из интернета проверяйте отдельно.

## Куда идёт запрос

Traefik перенаправляет HTTP на HTTPS, получает сертификаты Let's Encrypt и направляет запросы к трём точкам входа:
- `/api/` (`priority=150`) → **API Gateway** (`marketplace_gateway:8080`, модуль `gateway/` на Spring Cloud Gateway Server WebMVC);
- остальные запросы к сайту → `frontend` (nginx раздаёт SPA, для клиентских маршрутов возвращает `index.html`);
- отдельный домен `s3.<APP_DOMAIN>` → MinIO (прямая загрузка из браузера по подписанному URL).

Дальше **API Gateway** маршрутизирует `/api/v1/...` по правилам из [`gateway/resources/application.yml`](https://github.com/feodrjob/marketplace-Backend-/blob/main/gateway/resources/application.yml), добавляет заголовок `X-Request-Id`, логирует запрос и единообразно обрабатывает CORS (заголовок `Origin` срезается перед проксированием, чтобы downstream-сервисы не дублировали CORS-заголовки). Неизвестные пути `/api/...` и любые `/internal/**` возвращают `404 application/problem+json`.

| Префикс относительно `/api/v1/` | Целевой сервис (внутри `app-net`) |
| --- | --- |
| `auth`, `users`, `sellers`, `admin/users`, `admin/sellers` | `auth` (`:8081`) |
| `catalog`, `products`, `categories`, `seller/products`, `seller/moderation`, `admin/products`, `admin/moderation`, `admin/reports`, `admin/reviews`, `favorites`, `reviews`, `reports` | `catalog` (`:8083`) |
| `media` | `media` (`:8082`) |
| `cart`, `wallet`, `orders`, `seller/orders`, `admin/orders`, `admin/wallets` | `commerce` (`:8084`) |

**При добавлении нового API** добавьте префикс в `gateway/resources/application.yml` — менять Swarm-лейблы или `app-stack.yml` больше не требуется. Локальный Vite dev-сервер также проксирует весь `/api` через одно правило на `DEV_API_PROXY_TARGET` (по умолчанию `http://localhost:8080`, т.е. `gateway`).

## Сервисы и данные

Docker Swarm запускает Traefik и приложение на одной ВМ. При обновлении используется `stop-first` — старый контейнер останавливается до запуска нового. При одной реплике возможен краткий перерыв в работе сервиса.

- **PostgreSQL** хранит данные в отдельных схемах auth, catalog, media и commerce. При запуске сервисов Flyway применяет миграции из `<модуль>/resources/db/migration/`.
- **Catalog** взаимодействует с auth, media и commerce. Для поиска по товарам используется Elasticsearch.
- **Media** хранит метаданные в PostgreSQL, а файлы в MinIO. Для работы внутри приложения и для запросов из браузера используются разные адреса S3.

Данные PostgreSQL, Elasticsearch, MinIO и состояние сертификатов сохраняются в Docker-томах. Перед несовместимыми миграциями проверьте резервные копии и способ восстановления. Откат образа не отменяет SQL-миграции.

## Как менять настройки

| Что изменилось | Что запустить |
| --- | --- |
| Публичный путь API `VITE_API_URL` | Измените переменную репозитория frontend и запустите Build на main. Vite встраивает значение в браузерный JS |
| Параметры сервисов, которыми управляет backend Deploy | Обновите настройки окружения production в GitHub и повторите backend Deploy для текущего коммита main |
| Домен приложения | Согласуйте настройки обоих репозиториев, DNS сайта и S3, правила Traefik, CORS и сертификаты |

Не помещайте секреты в `VITE_*`, Git, логи и скриншоты. Изменение пароля в GitHub Secrets само по себе не меняет пароль существующей базы. При расхождении деплой остановится.

## Проверка после релиза

Задайте `APP_DOMAIN` в терминале без схемы и завершающего слеша. Команды выполняют GET-запросы без авторизации и выводят код ответа и тип содержимого.

```bash
domain=${APP_DOMAIN:?Укажите домен приложения}
for url in "http://$domain/" "https://$domain/" \
  "https://$domain/api/v1/cart" "https://$domain/api/v1/favorites" \
  "https://s3.$domain/minio/health/live"; do
  curl -sS --max-time 10 -o /dev/null -w '%{http_code} %{content_type} req=%header{X-Request-Id} %{url_effective}\n' "$url"
done
```

Ожидайте перенаправление HTTP на HTTPS (301), страницу сайта (200), два ответа 401 для защищённых маршрутов (с заполненным `X-Request-Id` — подтверждение, что запрос прошёл через `gateway`) и 200 от MinIO. Для 401 сверьте поле `detail` с проверкой backend выше. В браузере проверьте вход, открытие каталога и сценарий из PR под нужной ролью. Для изменений media загрузите изображение тестового товара и проверьте его отображение.

### Проверка версии в Swarm

Оператор с доступом к Docker может проверить реплики, фактический образ и историю задач. В примере выбран catalog.

```bash
docker service ls
service=marketplace_catalog
docker service inspect "$service" --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}'
docker service ps --no-trunc "$service"
docker service logs --since 15m --tail 100 "$service"
```

Сверяйте версию с `ContainerSpec.Image`. После точечного обновления сервиса в файлах окружения и метке `com.docker.stack.image` может остаться старый образ. Не применяйте стартовый стек для штатного релиза. Перед передачей логов удалите токены, персональные данные и подписанные ссылки.

## Если релиз не прошёл

| Симптом | Что проверить |
| --- | --- |
| Build упал или Deploy пропущен | Откройте логи checks и сборки каждого образа. Сверьте ветку и SHA с main |
| Скрипт ждёт блокировку | Проверьте Actions обоих репозиториев. Дождитесь завершения другого деплоя. Наличие файла lock само по себе не означает занятую блокировку |
| Ошибка pull | Проверьте публикацию тега SHA в GHCR, доступ ВМ к пакету и свободный диск. Скрипт делает до трёх попыток |
| 502/503 или сервис перезапускается | Посмотрите историю задач, healthcheck, логи миграций и доступность зависимостей. Учитывайте окно stop-first |
| Неожиданный 401, 404 или HTML вместо JSON | Сверьте Host, путь и метку маршрута, проверьте access log Traefik. Для S3 дополнительно проверьте домен подписанной ссылки и CORS |

### Восстановление

1. Зафиксируйте SHA обоих релизов, фактические образы затронутых сервисов и последний успешный шаг. Релиз не атомарный. Swarm настроен на rollback, скрипты также пытаются восстановить отдельные сервисы при ошибках. Уже обновлённые соседи, env-файлы и миграции могут остаться новыми.
2. Если причина временная, устраните её и повторите Deploy актуального main. Если ошибка в коде, создайте PR с revert или исправлением и дождитесь штатного релиза. Для ошибки настройки восстановите корректные GitHub Variables/Secrets и повторите соответствующий workflow.
3. Если нужен срочный откат отдельного сервиса, оператор сначала исключает параллельный деплой и проверяет предыдущую спецификацию Swarm. Она может содержать тот же образ с другими настройками. Убедитесь в совместимости с текущей схемой БД.
4. После восстановления повторите проверки Swarm и HTTPS. Закрепите исправление в GitHub, чтобы следующий релиз не вернул ошибку.

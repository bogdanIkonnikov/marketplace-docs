---
sidebar_position: 2
---

# Контракт Auth Service

[Скачать спецификацию OpenAPI 3.1 (YAML)](/openapi/auth.yaml)

Спецификация описывает реализованный HTTP API для [разделов 2.1 и 2.2 REST-спецификации](./api_specification.md#2-auth-service).
В backend `main` (`945adab`) Auth связан с PostgreSQL, JWT и HTTP-контроллерами.
Копия OpenAPI синхронизирована с `auth/resources/static/openapi/auth.yaml` backend.

## Согласовано для MVP

- Аккаунт имеет одну роль и уникальный email. Публичные маршруты создают аккаунты BUYER и SELLER. После регистрации продавец сразу получает доступ к своей роли. ADMIN назначается вне публичного API.
- Пароль при регистрации содержит не менее 8 символов. При входе проверяются наличие пароля и учётные данные. ИНН передаётся строкой из 10 или 12 цифр и задаётся при регистрации.
- Access JWT передаётся в JSON и используется в заголовке `Authorization: Bearer …`. Refresh JWT хранится в cookie `refreshToken` с атрибутами `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth`. Записи refresh-сессий в БД отсутствуют.
- Refresh выпускает новую пару токенов и обновляет cookie. Logout проверяет access JWT и сбрасывает cookie. Ранее выпущенный refresh JWT остаётся действительным до истечения своего срока, если его подпись и аккаунт по-прежнему действительны.
- Некорректный JSON даёт `400`, занятый email — `409`, ошибки полей — `422`. Ошибки передаются как `application/problem+json`. В `422` поле `details` содержит одно сообщение на поле в формате `Record<string, string>`.

## Как контракт соотносится с кодом

| Источник | Состояние |
|---|---|
| Backend `main` (`945adab`) | Реализованы регистрация BUYER/SELLER, login, refresh, logout, GET/PATCH `/api/v1/users/me`, локальная проверка JWT, Flyway и JPA. Пароль регистрации не короче 8 символов; email и ИНН уникальны. |
| Публичный магазин | GET `/api/v1/sellers/{sellerId}/shop` доступен гостю, возвращает только `sellerId`, `companyName`, `description`. `sellerId` — UUID `auth.users`, совпадающий с `sub` JWT. Невалидный UUID — `400`, неизвестный продавец — `404`. |
| Frontend | Актуальные требования к маршрутам и DTO приведены в [контракте frontend/backend](../frontend/api_contracts.md). Состояние frontend-веток в этой проверке не переоценивалось. |

Вход и обе регистрации возвращают `{ accessToken, user }`, refresh — `{ accessToken }`.
Профиль читается через `/api/v1/users/me` и содержит скалярный `role` и реквизиты
соответствующей роли. `roles[]`, баланс и идентификаторы организаций не входят в DTO.
Auth слушает порт `8081`; в Compose наружу по умолчанию опубликован `8080`.

[ER-модель](./database_er_diagrams.md), backend и [контракт frontend/backend](../frontend/api_contracts.md)
используют одну роль аккаунта. [User Stories](./user_stories.md) и
[матрица доступа](../qa/access-matrix.md#аккаунты-и-профили) ещё содержат сценарии
совмещения ролей; их критерии требуют отдельного продуктового согласования.

## Открытые вопросы

- **Хранение access-токена на клиенте.** Ветка форм использует `localStorage`, основные ветки — память. HTTP-контракт поддерживает оба варианта через Bearer JWT.
- **Уникальность ИНН.** Backend реализует `UNIQUE` и возвращает `409` при повторном ИНН, как и при занятом email.

## Проверка

Выполните из корня репозитория документации.

~~~powershell
python -m pip install openapi-spec-validator==0.9.0
python -m openapi_spec_validator static/openapi/auth.yaml
npm ci
npm run build
~~~

YAML можно открыть в Swagger Editor как отдельный файл. Проверка синтаксиса OpenAPI и сборка сайта не требуют запущенного API.

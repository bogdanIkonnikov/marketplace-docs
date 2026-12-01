# Контракт Catalog Service — US-2.1 и US-2.2

Машиночитаемый [OpenAPI Catalog](/openapi/catalog.yaml) описывает реализованную
публичную витрину. Источник: `catalog/resources/static/openapi/catalog.yaml`
в backend, сгенерированный springdoc из контроллеров и DTO.
Версия контракта — `1.0.0`, OpenAPI 3.1. Все операции доступны без JWT.

| Метод | Путь | Успех | Ошибки |
| --- | --- | --- | --- |
| GET | `/api/v1/catalog/categories` | 200, массив категорий | 400, 404, 503 |
| GET | `/api/v1/catalog/products` | 200, `items/page/size/total` | 400, 503 |
| GET | `/api/v1/catalog/products/{id}` | 200, карточка | 400, 404, 503 |

Параметры, JSON-примеры, nullable-поля, связь с Auth/Media и поведение
Elasticsearch приведены в [контракте frontend/backend](../frontend/api_contracts.md).
Seller/admin CRUD, Media и Commerce не входят в OpenAPI Catalog.

Для локальной проверки: `http://localhost:8083/swagger-ui.html`.
Текущий генерируемый контракт: `http://localhost:8083/v3/api-docs.yaml`.
Сохранённая копия: `http://localhost:8083/openapi/catalog.yaml`.

Изменения контракта в backend проверяет `PublicCatalogApiTest`: маршруты,
параметры, схемы, ограничения страниц и равенство YAML генерируемому документу.
При обновлении backend нужно переносить сохранённый YAML и в этот репозиторий.

Публичный магазин Auth: `GET /api/v1/sellers/{sellerId}/shop` возвращает ровно
`sellerId`, `companyName`, `description`. `sellerId` — `auth.users.id`, совпадающий
с `sub` JWT. Невалидный UUID даёт `400`, неизвестный аккаунт или роль не SELLER — `404`.
Личные email, ИНН и телефон в публичный ответ не входят.

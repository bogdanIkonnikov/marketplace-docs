# Контракт взаимодействия Frontend и Backend — API v1

Контракт описывает реализованную витрину US-2.1/US-2.2 и подготовленную реализацию
Media US-3.1. Изменения Media находятся в рабочих ветках backend и требуют слияния
перед использованием на общем стенде. Управление товарами US-3.3 и Commerce остаются
планируемыми API из [спецификации](../analytics/api_specification.md).

## 1. Источники и адреса

| Сервис | Контракт | Порт приложения |
| --- | --- | --- |
| Auth | [Описание](../analytics/auth_contract.md), [OpenAPI](/openapi/auth.yaml) | 8081; в Compose снаружи 8080 |
| Catalog | [Описание](../analytics/catalog_contract.md), [OpenAPI](/openapi/catalog.yaml) | 8083 |
| Media | [OpenAPI](/openapi/media.yaml), сценарий ниже | 8082 |

На каждом сервисе доступны `/swagger-ui.html`, `/v3/api-docs`, `/v3/api-docs.yaml`.
Даты — ISO 8601, идентификаторы — UUID, цена — **целые бонусы**.

## 2. Auth и роли

Применяется [актуальный контракт Auth](../analytics/auth_contract.md): одна учётная
запись имеет одну роль `BUYER`, `SELLER` или `ADMIN`. `sellerId` в каталоге равен
`auth.users.id` и `sub` access JWT. Организации и членство сотрудников не реализованы.

Access JWT действует 15 минут, передаётся как `Authorization: Bearer <accessToken>`.
Refresh JWT действует 30 дней и передаётся через HttpOnly cookie с
`Path=/api/v1/auth`, `SameSite=Strict`, `Secure`. Для refresh браузеру нужен
`credentials: 'include'` и соответствующая HTTPS/CORS-конфигурация среды.
Refresh нельзя передавать вместо access JWT в Media.

Выбор хранилища accessToken на фронтенде не меняет API. Сервер не предоставляет
отзыв уже выпущенных JWT: logout очищает refresh-cookie. После истечения access
фронтенд вызывает `POST /api/v1/auth/refresh`, обновляет токен и повторяет запрос
один раз. При неуспешном refresh очищает локальную сессию.

## 3. Ошибки

Ожидаемые ошибки возвращаются с `Content-Type: application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Image is attached to a product",
  "instance": "/api/v1/media/00000000-0000-0000-0000-000000000001",
  "timestamp": "2026-12-01T10:00:00Z"
}
```

Auth дополнительно возвращает `422` с `details: Record<string, string>` для
валидации полей. Catalog и Media используют `400` для некорректных входных данных;
Media использует `413` для размера и `415` для неподдерживаемого типа файла.
`401` означает отсутствие действующего access JWT; `403` — недостаточные права.
При `503` следует показать ошибку зависимости и разрешить повторить запрос.

## 4. Публичный каталог

Все три маршрута доступны без JWT:

| Метод | Путь | Результат |
| --- | --- | --- |
| GET | `/api/v1/catalog/categories` | Массив узлов категорий |
| GET | `/api/v1/catalog/products` | Объект страницы |
| GET | `/api/v1/catalog/products/{id}` | Одна карточка |

Категории: `tree=true|false` (по умолчанию true), `parentId=<UUID>`.
Узел имеет `id`, `name`, `slug`, `parentId`, `sortOrder`, `children`.
`parentId` nullable; в плоском списке `children` — пустой массив.
Видимы только активные ветки; неизвестный/недоступный родитель даёт `404`.

### Поиск, фильтрация и пагинация

```http
GET /api/v1/catalog/products?q=книга&f[category]=books&f[price]=100,500&sort=price,asc&page=0&size=20
```

| Параметр | Значение |
| --- | --- |
| `q` | Текст поиска Elasticsearch по названию и описанию |
| `f[category]` | Один slug или несколько через запятую |
| `f[categoryId]` | UUID категории |
| `f[sellerId]` | UUID аккаунта продавца |
| `f[price]` | `min,max`, границы включены; возможна пустая граница |
| `f[category]!`, `f[categoryId]!`, `f[sellerId]!` | Отрицание: например `f[sellerId]!=<UUID>` |
| `sort` | `price,asc`, `price,desc`, `createdAt,asc`, `createdAt,desc` |
| `page` | Начиная с 0, по умолчанию 0 |
| `size` | 1–100, по умолчанию 20 |

Ограничение глубины страницы: `(page + 1) * size <= 10000`.
Без явной сортировки используется релевантность при `q`, иначе дата создания.
Неизвестный или повторный параметр, некорректный UUID, обратный диапазон и
недопустимые значения возвращают `400`. Cursor-пагинация и сортировка по рейтингу
не поддерживаются. Скобки и `!` передаются через `URLSearchParams`.

```json
{ "items": [], "page": 0, "size": 20, "total": 0 }
```

Карточка содержит `id`, `title`, `description`, `price`, `categoryId`,
`categoryName`, `categorySlug`, `images`, `sellerId`, `companyName`,
`sellerDescription`, `createdAt`, `updatedAt`. Nullable-поля присутствуют с `null`;
точная схема находится в OpenAPI. `images` — упорядоченный массив
`{ mediaId, sortOrder }`, без изображений — `[]`.

Товар должен иметь статус `ACTIVE` и активную ветку категорий.
Недоступная карточка возвращает `404`. Данные магазина Catalog получает через
публичный `GET /api/v1/sellers/{sellerId}/shop` Auth. `404` Auth оставляет поля
магазина `null`; сбой Auth приводит к `503` Catalog.
`total` относится к поисковому индексу: при устаревшем индексе карточек может быть
меньше. Индекс сейчас обновляется при запуске сервиса.

## 5. Загрузка изображений US-3.1

Media принимает JSON, бинарные данные отправляются напрямую в MinIO.
Разрешены JPEG/PNG/WEBP, `1 <= sizeBytes <= 10485760` (10 MiB).
Фронтенд может сжать изображение в WebP; в запросе указывает размер и тип
**результирующего** файла. Загрузка выполняется отдельно от создания товара.

1. Продавец или админ вызывает `POST /api/v1/media/upload` с access JWT:

```json
{ "fileName": "photo.webp", "contentType": "image/webp", "sizeBytes": 153600 }
```

Ответ `200`:

```json
{
  "mediaId": "00000000-0000-0000-0000-000000000001",
  "uploadUrl": "http://localhost:9000/marketplace-media/pending/...?X-Amz-Signature=...",
  "expiresAt": "2026-12-01T10:15:00Z"
}
```

2. Фронтенд выполняет `PUT uploadUrl`, передаёт `File`/`Blob` телом и исходный
`Content-Type`. JWT, refresh-cookie и multipart-обёртка этому PUT не нужны.
Ссылка живёт 15 минут. `uploadUrl` нельзя изменять или использовать как URL фото.

3. После успешного PUT вызывает `POST /api/v1/media/{mediaId}/confirm` с access JWT.
Media проверяет объект, размер, content-type и сигнатуру JPEG/PNG/WEBP.
Подтверждать может автор или админ. Повторный confirm идемпотентен.

```json
{
  "id": "00000000-0000-0000-0000-000000000001",
  "publicUrl": "http://localhost:9000/marketplace-media/images/00000000-0000-0000-0000-000000000001",
  "status": "CONFIRMED"
}
```

4. Для показа карточки фронтенд разрешает каждый `images[].mediaId` через
публичный `GET /api/v1/media/{mediaId}`. Ответ содержит `id`, `fileName`,
`contentType`, `sizeBytes`, `status`, `publicUrl`. У PENDING файла `publicUrl=null`.
Автор, ключ хранилища и ссылка PUT в публичном ответе отсутствуют.
Показывать нужно `publicUrl` подтверждённого файла.

5. Автор или админ может вызвать `DELETE /api/v1/media/{mediaId}`: `204` при
удалении, `409` при наличии ссылки хотя бы из одного товара (в любом статусе),
`404` при отсутствии метаданных. Недоступность проверки Catalog возвращает `503`
и блокирует удаление.

При создании/изменении товара US-3.3 фронтенд будет передавать подтверждённые
`mediaId` в `imageIds`. Эти seller/admin методы ещё не реализованы. Проверка
владения файлами и защита конкурентного прикрепления/удаления должны быть
реализованы вместе с US-3.3.

## 6. Кэш фронтенда и CORS

Ключи TanStack Query: `['products', parameters]`, `['products', productId]`,
`['categories', parameters]`, `['media', mediaId]`, `['user', 'profile']`.
После confirm инвалидируется `['media', mediaId]`; после будущего изменения
товара — карточка и соответствующие списки.

При прямом обращении с другого origin Media и MinIO должны разрешать origin
фронтенда. Локально разрешены `http://localhost:5173` и `http://localhost:3000`;
значение настраивается `MEDIA_CORS_ALLOWED_ORIGINS`. Публичный S3 endpoint должен
быть доступен браузеру и совпадать с адресом, для которого подписана ссылка PUT.

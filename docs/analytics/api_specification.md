# Спецификация REST API микросервисов — Мобильный маркетплейс

**Проект:** Мобильный маркетплейс (Т-Образование, JDEPH-93)  
**Архитектура:** API Gateway (`gateway`, `:8080`) + 4 микросервиса (`Auth`, `Media`, `Catalog & Search`, `Commerce`) + PostgreSQL (Database-per-Service через логические схемы/базы) + Elasticsearch + MinIO (S3)  
**Точка входа:** Все внешние запросы `/api/v1/**` проходят через **API Gateway** (единый CORS, `X-Request-Id`, маршрутизация в `gateway/resources/application.yml`). Внутренние маршруты `/internal/**` доступны только внутри Docker-сети.  
**Формат обмена:** Только REST API (JSON). Взаимодействие через gRPC и GraphQL исключено требованиями ТЗ.  
**Модель ролей:** Отдельные аккаунты для каждой роли (`BUYER`, `SELLER`, `ADMIN`). Одна учётная запись в таблице `users` имеет строго одну роль, определяемую полем `role`.

---

## 1. Общие стандарты и конвенции API

### 1.1. Аутентификация и авторизация (JWT + HttpOnly Cookie)
В соответствии с лучшими практиками безопасности (OWASP) и требованиями ИБ:
- **`accessToken`** действует 15 минут.
  - Возвращается в поле `accessToken` в JSON-теле ответа.
  - Способ хранения access-токена на фронтенде остаётся открытым.
  - Передаётся в заголовке запросов: `Authorization: Bearer <access_token>`.
- **`refreshToken`** действует 30 дней.
  - Передаётся бэкендом через заголовок **`Set-Cookie`** с атрибутами:  
    `Set-Cookie: refreshToken=<token>; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=2592000`
  - Атрибут `HttpOnly` исключает чтение cookie через `document.cookie`.
  - Браузер отправляет cookie в пределах `Path=/api/v1/auth` с учётом `Secure` и `SameSite`. Эндпоинт `/api/v1/auth/refresh` использует её для обновления сессии.
- **Payload токена Access JWT:**
  ```json
  {
    "sub": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "role": "ROLE_SELLER",
    "email": "seller@mail.ru",
    "exp": 1730000000
  }
  ```

### 1.2. Идемпотентность (Idempotency-Key)
- Заголовок `Idempotency-Key: <UUID>` **строго обязателен** для мутирующих финансовых операций:
  - `POST /api/v1/orders/checkout` (R-01)
  - `POST /api/v1/wallet/top-up`
  - `POST /api/v1/admin/wallets/{userId}/top-up` (R-05)
- Повторный запрос с тем же ключом и тем же пользователем возвращает сохранённый ответ без повторного списания или начисления средств.

### 1.3. Фильтрация, сортировка и пагинация списков
В соответствии с требованиями ТЗ:
- **Фильтрация:** `f[<поле>]=<значение>` (диапазон через запятую: `f[price]=100,500`; отрицание: `f[sellerId]!=...`).
- **Сортировка:** `sort=<поле>,<asc|desc>` (например, `sort=price,asc` или `sort=createdAt,desc`).
- **Пагинация:** `page=0&size=20` (нумерация с 0) либо курсорная пагинация `limit=20&cursor=...`.
- **Ошибки параметров:** При невалидном диапазоне (`min > max`), неизвестном поле или отрицательном `page` возвращается `400 Bad Request` (US-2.2 AC 4).

### 1.4. Формат ошибок (RFC 7807 Problem Details)
Все ошибки возвращаются в едином формате:
```json
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "Недостаточно бонусов на счете",
  "instance": "/api/v1/orders/checkout",
  "timestamp": "2026-11-07T20:30:00Z"
}
```

---

## 2. Auth Service
**Порт по умолчанию:** `8081`  
**Префикс пути:** `/api/v1`  
**Схема БД:** `auth`

[Контракт Auth Service](./auth_contract.md) содержит OpenAPI, примеры и статус реализации.

### Роль и взаимодействие

Auth ведёт учётные записи и сессию. Сервис регистрирует покупателя и продавца, выпускает и обновляет JWT, хранит одну роль аккаунта и реквизиты профиля: для покупателя имя и телефон, для продавца название магазина, ИНН и описание. Баланс, корзину, заказы, товары и файлы Auth не хранит.

Связи с остальными сервисами:

- Media, Catalog и Commerce не вызывают Auth на каждый запрос. Они проверяют подпись access JWT и читают из него `sub` и `role`.
- Идентификатор из `sub` другие сервисы сохраняют у себя как `buyer_id`, `seller_id` или `admin_id`. Между схемами PostgreSQL внешнего ключа нет.
- Бонусный счёт покупателя открывает и ведёт Commerce. Auth баланс не меняет и в Commerce при регистрации не обращается.

### 2.1. Регистрация и управление сессией
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `POST` | `/auth/register/buyer` | Гость | Создаёт аккаунт `BUYER` по `email` и `password`. `fullName` и `phone` необязательны. Возвращает `accessToken` и `user`, устанавливает refresh-cookie. | US-1.1 | `201`, `400`, `409`, `422` |
| `POST` | `/auth/register/seller` | Гость | Создаёт активный аккаунт `SELLER` по `email`, `password`, `companyName` и `inn`. `description` необязательно. Возвращает `accessToken` и `user`, устанавливает refresh-cookie. | US-1.2 | `201`, `400`, `409`, `422` |
| `POST` | `/auth/login` | Гость | Вход по `email` и `password`. Возвращает `accessToken` и `user`, устанавливает refresh-cookie. | US-1.3 | `200`, `400`, `401`, `422` |
| `POST` | `/auth/refresh` | Refresh-cookie | Читает `refreshToken` из cookie, возвращает новый `accessToken` в JSON и обновляет refresh-cookie. | US-1.3 | `200 OK`, `401 Unauthorized` |
| `POST` | `/auth/logout` | Bearer JWT | Сбрасывает refresh-cookie с `Max-Age=0`. Уже выпущенные JWT сохраняют свой срок действия. | Безопасность | `204 No Content`, `401 Unauthorized` |

### 2.2. Личный кабинет пользователя
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/users/me` | Авторизован | Получение информации о текущем аккаунте (email, роль, а также реквизиты покупателя/продавца). | US-1.3, US-1.4 | `200 OK`, `401 Unauthorized` |
| `PATCH` | `/users/me` | Авторизован | Покупатель меняет `fullName` и `phone`. Продавец меняет `companyName` и `description`. | US-1.4 | `200`, `400`, `401`, `422` |
| `GET` | `/sellers` | Гость / Все | Поиск публичных магазинов продавцов по подстроке `companyName` (`q`, `page`, `size`) без раскрытия `email`. | MAR-104 | `200 OK`, `400 Bad Request` |
| `GET` | `/sellers/{sellerId}/shop` | Гость / Все | Получение публичных данных магазина продавца (`sellerId`, `companyName`, `description`). | US-2.1, MAR-104 | `200 OK`, `400 Bad Request`, `404 Not Found` |

---

## 3. Media Service
**Порт по умолчанию:** `8082`  
**Префикс пути:** `/api/v1/media`  
**Схема БД:** `media`  
**Хранилище:** MinIO (S3 bucket: `marketplace-media`)  
**Архитектура загрузки:** Прямая загрузка в S3 через Presigned URLs (снижает нагрузку на сеть и память бэкенда).

### Роль и взаимодействие

Media хранит метаданные изображений товара и выдаёт временную ссылку на загрузку в MinIO. Бинарный файл идёт от клиента сразу в бакет `marketplace-media`. После `confirm` сервис проверяет объект в хранилище и отдаёт публичный URL.

Связи с остальными сервисами:

- Право на загрузку и удаление берётся из JWT Auth: продавец, автор файла или админ. Auth при этом не вызывается.
- Catalog хранит у товара идентификаторы этих изображений. При создании и правке товара нельзя прикрепить файл без права доступа к нему.
- Удаление файла, который ещё привязан к товару, возвращает `409 Conflict`. 
- Чтение метаданных по `mediaId` доступно без роли. Commerce к Media не обращается: в заказе остаётся снимок URL изображения.

| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `POST` | `/upload` | Продавец, Админ | **Инициализация загрузки:** клиент передаёт `{ fileName, contentType, sizeBytes }`. Валидация формата (JPEG/PNG/WEBP, до 10MB). Создаётся запись со статусом `PENDING`, генерируется временный S3 Presigned PUT URL. Возвращает `{ mediaId, uploadUrl, expiresAt }`. | US-3.1, CT-04 | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `413 Payload Too Large`, `415 Unsupported Media Type` |
| `POST` | `/{mediaId}/confirm` | Автор файла, Админ | **Подтверждение загрузки:** вызывается после прямого `PUT` файла фронтендом в MinIO. Сервис проверяет наличие файла в S3 через `HeadObject`, переводит статус в `CONFIRMED` и возвращает `{ id, publicUrl, status }`. | US-3.1 | `200 OK`, `400 Bad Request`, `404 Not Found` (файл не найден в MinIO) |
| `GET` | `/{mediaId}` | Любой | Получение метаданных изображения (URL, размер, content-type, статус). | US-3.1 | `200 OK`, `404 Not Found` |
| `DELETE` | `/{mediaId}` | Автор файла, Админ | Удаление изображения из MinIO и метаданных (если не привязано к товарам). | US-3.1 AC 4 | `204 No Content`, `403 Forbidden`, `404 Not Found`, `409 Conflict` |

---

## 4. Catalog & Search Service
**Порт по умолчанию:** `8083`  
**Префикс пути:** `/api/v1`  
**Схема БД:** `catalog`

### Роль и взаимодействие

Catalog ведёт витрину и ассортимент. Публично отдаёт только товары в статусе `ACTIVE`, ищет их средствами PostgreSQL и хранит жизненный цикл `ACTIVE`, `HIDDEN`, `ARCHIVED`. Продавец управляет своими товарами, админ — товарами любого продавца.

Связи с остальными сервисами:

- Витрина работает без JWT. Методы кабинета читают роль и `sub` из токена Auth. `seller_id` товара — это идентификатор аккаунта продавца.
- Карточка ссылается на изображения Media по идентификатору. Catalog проверяет, что вызывающий вправе прикрепить эти файлы.
- Перед физическим удалением спрашивает Commerce: `GET /internal/orders/has-product/{productId}`. Если товар уже был в заказах, строка не удаляется и товар переходит в `ARCHIVED`.
- Для чекаута и корзины отдаёт Commerce сверку цен, статусов и остатков (`POST /internal/products/validate-batch`), а также атомарно резервирует/возвращает остаток (`POST /internal/products/reserve-stock`, `POST /internal/products/release-stock`).

### 4.1. Публичная витрина (неавторизованная зона)
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/catalog/categories` | Гость / Все | Получение списка и дерева активных категорий (`is_active = true`) для табов витрины из Figma. Поддерживает плоский список или иерархическую структуру. Отсортировано по `sort_order ASC, name ASC`. <br />**Параметры:** `tree=true|false` (по умолчанию `true`), `parentId=uuid` (фильтр по подкатегориям конкретного родителя). | US-2.1 | `200 OK` |
| `GET` | `/catalog/products` | Гость / Все | Поиск и каталог товаров только в статусе `ACTIVE` и активной ветке категорий через Elasticsearch (`russian` analyzer + `fuzziness: AUTO`), с добором карточек из PostgreSQL. <br />**Параметры:** `q`, `f[category]=slug`, `f[categoryId]=uuid`, `f[price]=min,max`, `f[sellerId]=uuid` (а также отрицания `f[field]!=`), `sort=price,asc|createdAt,desc`, `page`, `size`. Фильтр по категории поддерживает множественный выбор (например, `f[category]=electronics,books`). | US-2.1, US-2.2, CT-01, CT-02 | `200 OK`, `400 Bad Request` |
| `GET` | `/catalog/products/{id}` | Гость / Все | Просмотр детальной карточки активного товара (название, категория, описание, цена, остаток `stock`, фото, данные магазина продавца). | US-2.1, MAR-108 | `200 OK`, `404 Not Found` (если товар скрыт, архивный или удалён) |
| `GET` | `/catalog/sellers` | Гость / Все | Публичный поиск/список продавцов по названию магазина (`q`, `page`, `size`) без раскрытия `email` для фильтрации витрины и перехода на страницу продавца. | MAR-104 | `200 OK`, `400 Bad Request`, `503 Service Unavailable` |
| `GET` | `/catalog/sellers/{sellerId}` | Гость / Все | Публичные данные магазина продавца (`sellerId`, `companyName`, `description`). | MAR-104 | `200 OK`, `400 Bad Request`, `404 Not Found`, `503 Service Unavailable` |
| `GET` | `/catalog/sellers/{sellerId}/products` | Гость / Все | Витрина товаров конкретного продавца (`ACTIVE`, активные категории) с поиском `q`, фильтрами `f[category]`, `f[categoryId]`, `f[price]`, отрицаниями, сортировкой и пагинацией. | MAR-104 | `200 OK`, `400 Bad Request`, `404 Not Found`, `503 Service Unavailable` |

### 4.2. Управление товарами (Продавец и Админ)
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/seller/products` | Продавец | Просмотр товаров собственного магазина (`seller_id = current_user.id`) во всех статусах (`ACTIVE`, `HIDDEN`, `ARCHIVED`). Поддерживает фильтр `f[category]=...`, `f[categoryId]=...`, `f[status]=...`. | US-3.2, CT-03 | `200 OK`, `403 Forbidden` |
| `POST` | `/seller/products` | Продавец | Создание товара (`title`, `categoryId`, `price > 0`, `stock >= 0`, `description`, `imageIds`). При `stock > 0` создаётся `ACTIVE`, при `stock = 0` — `HIDDEN`. | US-3.3, MAR-108 | `201 Created`, `400 Bad Request`, `403 Forbidden`, `422 Unprocessable Entity` |
| `PUT` | `/seller/products/{id}` | Продавец | Полное обновление своего товара (включая `categoryId`, `stock`). При `stock = 0` переводит товар в `HIDDEN`. Попытка изменить чужой товар отклоняется. | US-3.3, MAR-108 | `200 OK`, `400 Bad Request`, `403 Forbidden`, `404 Not Found` |
| `PATCH` | `/seller/products/{id}/status` | Продавец | Скрытие или повторная публикация: `ACTIVE ↔ HIDDEN`. Публикация с `stock = 0` и перевод `ARCHIVED` запрещены (`409`). | US-3.4, MAR-108 | `200 OK`, `403 Forbidden`, `409 Conflict` |
| `PATCH` | `/seller/products/{id}/stock` | Продавец | Быстрое обновление остатка (`{ stock }` или `{ delta }`). При достижении `stock = 0` товар становится `HIDDEN`; при пополнении с `0` до `> 0` скрытый товар возвращается в `ACTIVE`. | MAR-108 | `200 OK`, `400 Bad Request`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity` |
| `DELETE` | `/seller/products/{id}` | Продавец | Физическое удаление товара. Если товар встречался в заказах (проверяется через Commerce Service), возвращается `409 Conflict` и товар переводится в `ARCHIVED`. | US-3.4, CT-09, CT-10, R-04, R-07 | `204 No Content` (физически удалён), `409 Conflict` (переведён в `ARCHIVED`) |
| `GET` | `/admin/products` | Админ | Просмотр товаров всех продавцов с фильтрами по статусам, категориям и мерчантам. | US-3.2, CT-03 | `200 OK`, `403 Forbidden` |
| `POST` | `/admin/products` | Админ | Создание товара от имени любого продавца (`sellerId`, `categoryId`, `stock >= 0`). | US-3.3, MAR-108 | `201 Created`, `400 Bad Request`, `422 Unprocessable Entity` |
| `PUT` | `/admin/products/{id}` | Админ | Редактирование любого товара в системе (включая `categoryId`, `stock`). | US-3.3, MAR-108 | `200 OK`, `400 Bad Request`, `404 Not Found` |
| `PATCH` | `/admin/products/{id}/stock` | Админ | Установка или корректировка остатка (`{ stock }` / `{ delta }`) с автоматическим переключением видимости на границе `0`. | MAR-108 | `200 OK`, `400 Bad Request`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity` |
| `DELETE` | `/admin/products/{id}` | Админ | Удаление или архивирование любого товара. | US-3.4, CT-09 | `204 No Content`, `409 Conflict` |

### 4.3. Межсервисный API (Internal REST)
| Метод | Путь | Вызывающий | Описание |
|---|---|---|---|
| `POST` | `/internal/products/validate-batch` | Commerce Service | Пакетная валидация товаров для корзины и чекаута. Принимает список `productIds`, возвращает актуальные цены, остаток `stock`, статусы, флаг `available`, `sellerId`, `companyName` и `imageMediaId`. |
| `POST` | `/internal/products/reserve-stock` | Commerce Service | Атомарное (`FOR UPDATE`) списание остатков при оформлении заказа; при исчерпании остатка до `0` переводит товар в `HIDDEN`. При нехватке возвращает `409 Conflict`. |
| `POST` | `/internal/products/release-stock` | Commerce Service | Компенсационный возврат остатков при отмене заказа (`ORDER_REFUND`) или сбое чекаута; скрытый с нулевым остатком товар возвращается в `ACTIVE`. |

---

## 5. Commerce Service (Cart, Wallet, Orders)
**Порт по умолчанию:** `8084`  
**Префикс пути:** `/api/v1`  
**Схема БД:** `commerce`

[Контракт Commerce Service](./commerce_contract.md) содержит OpenAPI 3.1 и детали реализации.

### Роль и взаимодействие

Commerce ведёт покупку: корзину покупателя, бонусный счёт и журнал операций, оформление заказа и его статусы. Заказ из корзины с несколькими продавцами делится на отдельный заказ каждому продавцу. Списание, возврат и запись в журнал проходят в одной транзакции.

Связи с остальными сервисами:

- Покупатель, продавец и админ определяются по JWT Auth. Счёт, корзина и заказы привязаны к идентификатору аккаунта.
- На чекауте и просмотре корзины сверяет товары с Catalog: `POST /internal/products/validate-batch`. В заказ записывает снимки названия, цены, `imageMediaIdSnapshot` и продавца. Поздние правки каталога эти снимки не меняют.
- Отвечает Catalog на `GET /internal/orders/has-product/{productId}`, чтобы каталог не удалил товар, который уже попадал в заказы.
- Auth и Media бонусы не начисляют и не списывают. В Media Commerce не ходит (в корзине и заказе хранится/передаётся только `imageMediaId` / `imageMediaIdSnapshot`).

### 5.1. Корзина покупателя
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/cart` | Покупатель | Просмотр своей корзины: список позиций, количество, актуальные цены, предупреждения о скрытых товарах, общая стоимость. | US-4.1, CB-01 | `200 OK`, `401 Unauthorized` |
| `POST` | `/cart/items` | Покупатель | Добавление товара в корзину (`productId`, `quantity > 0`). Проверяется статус `ACTIVE`. Доступно только аккаунтам с ролью `BUYER`. | US-4.1, CB-03, CB-04 | `201 Created`, `400 Bad Request`, `403 Forbidden`, `422 Unprocessable Entity` (товар не ACTIVE) |
| `PATCH` | `/cart/items/{productId}` | Покупатель | Изменение количества товара. Если `quantity == 0` — позиция удаляется. | US-4.1 AC 6 | `200 OK`, `400 Bad Request` |
| `DELETE` | `/cart/items/{productId}` | Покупатель | Удаление конкретной позиции из корзины. | US-4.1 | `204 No Content` |
| `DELETE` | `/cart` | Покупатель | Полная очистка корзины покупателя. | US-4.1 | `204 No Content` |

### 5.2. Бонусный кошелёк
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/wallet` | Покупатель | Получение текущего баланса бонусов авторизованного покупателя (`user_id = current_user.id`). | US-5.2, CB-05 | `200 OK`, `401 Unauthorized` |
| `GET` | `/wallet/transactions` | Покупатель | История операций по бонусному счёту с пагинацией и фильтром `f[operationType]` (`SELF_TOPUP`, `ADMIN_TOPUP`, `ORDER_PAYMENT`, `ORDER_REFUND`). | US-5.2, R-14 | `200 OK`, `400 Bad Request` |
| `POST` | `/wallet/top-up` | Покупатель | Самостоятельное пополнение баланса (`amount` 1..50 000, `method: FAKE_SBP`). Заголовок `Idempotency-Key` обязателен. Создаёт запись `SELF_TOPUP`. | US-5.1, R-05 | `200 OK`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `409 Conflict`, `422 Unprocessable Entity` |
| `POST` | `/admin/wallets/{userId}/top-up` | Админ | Начисление бонусов покупателю (`amount` 1..50 000, `reason`). Заголовок `Idempotency-Key` обязателен. Фиксирует `admin_id` в транзакции. Самоначисление запрещено (`403`). | US-5.1, CB-07, R-05, TC-20 | `200 OK`, `400 Bad Request`, `403 Forbidden`, `409 Conflict`, `422 Unprocessable Entity` |

### 5.3. Оформление заказа (Checkout)
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `POST` | `/orders/checkout` | Покупатель | Оформление заказа из корзины. **Заголовок `Idempotency-Key` обязателен.** <br />Атомарная транзакция (`SELECT ... FOR UPDATE` кошелька + резервирование остатка в Catalog): <br />1. Проверка доступности и достаточного остатка всех товаров (`stock >= quantity`); <br />2. Сверка опциональной `expectedTotalAmount` с актуальной суммой каталога (R-02); <br />3. Проверка баланса (`balance >= total`) и отказ при пустой корзине (R-08); <br />4. Резервирование остатков через `POST /internal/products/reserve-stock`; <br />5. Сплит на N заказов по продавцам, снимки позиций, списание бонусов, записи `ORDER_PAYMENT`, очистка корзины. | US-5.3, MAR-108 | `201 Created` (заказы, итог, остаток, `transactions[]`), `400 Bad Request`, `409 Conflict` (изменились цены / нехватка остатка / скрыты товары), `422 Unprocessable Entity` (нехватка средств / пустая корзина) |

### 5.4. Сопровождение и управление заказами
| Метод | Путь | Доступ | Описание | US / Риск | Коды ответов |
|---|---|---|---|---|---|
| `GET` | `/orders` | Покупатель | Список своих заказов (`buyer_id = current_user.id`). Поиск по номеру заказа и названию товара, фильтр `f[status]`, пагинация, сортировка. | US-6.1, OR-02 | `200 OK`, `400 Bad Request` |
| `GET` | `/orders/{id}` | Покупатель | Детальная информация по своему заказу со снимками цен и составом. | US-6.1 | `200 OK`, `403 Forbidden`, `404 Not Found` |
| `POST` | `/orders/{id}/cancel` | Покупатель | Отмена своего заказа в статусах `PAID` или `IN_PROGRESS`. Атомарно переводит заказ в `CANCELLED`, начисляет возврат (`ORDER_REFUND`) на сумму этого заказа и возвращает списанные остатки в Catalog (`POST /internal/products/release-stock`). Повторная отмена не удваивает возврат. | US-6.2, MAR-108 | `200 OK`, `403 Forbidden`, `404 Not Found`, `409 Conflict` (если заказ уже `COMPLETED` или `CANCELLED`) |
| `GET` | `/seller/orders` | Продавец | Список заказов своего магазина (`seller_id = current_user.id`) с фильтрацией `f[status]`, сортировкой и пагинацией. | US-6.3, OR-03 | `200 OK`, `403 Forbidden` |
| `GET` | `/seller/orders/stats` | Продавец | Статистика заказов магазина (`completedOrders`, `earnedAmount`, `activeOrders`). | US-6.3 | `200 OK`, `403 Forbidden` |
| `GET` | `/seller/orders/{id}` | Продавец | Детальная карточка заказа своего магазина. | US-6.3, OR-03 | `200 OK`, `403 Forbidden`, `404 Not Found` |
| `PATCH` | `/seller/orders/{id}/status` | Продавец | Смена статуса заказа своего магазина: `PAID → IN_PROGRESS → COMPLETED`. Недопустимые переходы отклоняются. | US-6.3, OR-04, R-06 | `200 OK`, `403 Forbidden`, `404 Not Found`, `409 Conflict` |
| `GET` | `/admin/orders` | Админ | Просмотр всех заказов маркетплейса с фильтрами `f[sellerId]`, `f[buyerId]`, `f[createdAt]`, `f[status]`. | US-6.3, OR-03 | `200 OK`, `403 Forbidden` |
| `GET` | `/admin/orders/{id}` | Админ | Детальная карточка любого заказа маркетплейса. | US-6.3, OR-03 | `200 OK`, `403 Forbidden`, `404 Not Found` |
| `PATCH` | `/admin/orders/{id}/status` | Админ | Смена статуса любого заказа в системе (`PAID → IN_PROGRESS → COMPLETED`). | US-6.3, OR-04 | `200 OK`, `404 Not Found`, `409 Conflict` |

### 5.5. Межсервисный API (Internal REST)
| Метод | Путь | Вызывающий | Описание |
|---|---|---|---|
| `GET` | `/internal/orders/has-product/{productId}` | Catalog Service | Проверка, покупался ли когда-либо товар (`order_items.product_id`). Если `true`, физическое удаление в каталоге блокируется. |

---

## 6. Матрица статус-кодов для типичных сценариев
- `200 OK` — Успешное чтение или обновление ресурса.
- `201 Created` — Успешное создание ресурса (содержит заголовок `Location` или созданную сущность в теле).
- `204 No Content` — Успешное удаление без тела ответа.
- `400 Bad Request` — Синтаксическая ошибка входных параметров (неверный формат фильтра, min > max).
- `401 Unauthorized` — Отсутствует или просрочен JWT токен.
- `403 Forbidden` — Токен валиден, но прав роли недостаточно (например, продавец пытается купить товар или покупатель лезет в ЛК селлера).
- `404 Not Found` — Запрашиваемый ресурс не найден.
- `409 Conflict` — Конфликт бизнес-состояния (повторная регистрация занятого email; недопустимый переход статуса заказа; удаление товара с заказами; попытка изменить цену на лету).
- `422 Unprocessable Entity` — Семантическая ошибка валидации (нехватка бонусов на чекауте; неверный формат ИНН; сумма начисления &le; 0).

---

## 7. Диаграмма взаимодействия микросервисов

![Диаграмма взаимодействия микросервисов](./img/services_interaction.svg)

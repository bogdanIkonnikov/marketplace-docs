---
sidebar_position: 3
---

# Контракт Commerce Service

[Скачать спецификацию OpenAPI 3.1 (YAML)](/openapi/commerce.yaml)

Спецификация описывает целевой HTTP API для [раздела 5 REST-спецификации](./api_specification.md#5-commerce-service-cart-wallet-orders): корзину покупателя, бонусный кошелёк, чекаут и управление заказами.

## Согласовано для MVP

- **Корзина (`ROLE_BUYER`):** доступ к `/api/v1/cart/**` только по `accessToken` покупателя. При отображении корзины позиции обогащаются актуальными данными из Catalog (`POST /internal/products/validate-batch`), включая `imageMediaId` (без обращения в Media Service). Недоступные/скрытые/архивные/удалённые товары помечаются `available: false` и не входят в `totalAmount`.
- **Пополнение кошелька и лимиты:** покупатель может пополнять свой кошелёк через `POST /api/v1/wallet/top-up` (`method: FAKE_SBP`, запись `SELF_TOPUP`), админ — начислять бонусы другим пользователям через `POST /api/v1/admin/wallets/{userId}/top-up` (`ADMIN_TOPUP`, самоначисление запрещено `403`). Для обеих операций обязателен заголовок `Idempotency-Key` (UUID) и действует ограничение суммы `1..50 000` бонусов за операцию.
- **Чекаут и сплитование:** `POST /api/v1/orders/checkout` требует `Idempotency-Key` (UUID) и поддерживает опциональное `expectedTotalAmount` для защиты от изменения цены между экраном корзины и оплатой (`409 Conflict`). В одной транзакции с блокировкой кошелька (`FOR UPDATE`) создаётся по заказу на каждого продавца (`PAID`), сохраняются снимки `titleSnapshot`, `priceSnapshot`, `imageMediaIdSnapshot`, `sellerNameSnapshot`, создаётся по записи `ORDER_PAYMENT` на каждый заказ (`CheckoutResponse.transactions[]`) и очищается корзина.
- **Заказы и статистика:** отмена покупателем (`POST /api/v1/orders/{id}/cancel`) разрешена в `PAID` и `IN_PROGRESS` и возвращает бонусы только за отменённый заказ (`ORDER_REFUND`). Продавец и админ переводят статусы `PAID → IN_PROGRESS → COMPLETED`; продавец также имеет `GET /api/v1/seller/orders/stats` и `GET /api/v1/seller/orders/{id}`, админ — `GET /api/v1/admin/orders/{id}`.
- **Ошибки:** формат RFC 7807 / RFC 9457 (`application/problem+json`), для ошибок полей `422` возвращается `ValidationProblemResponse` с `details: Record<string, string>`.

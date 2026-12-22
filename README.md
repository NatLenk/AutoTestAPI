# Автотесты API kilbil

API-тесты на Playwright. Для первого запуска настройте окружение и подготовьте данные в личном кабинете.

## Запуск тестов

Установите Node.js 22 или новее и выполните `npm ci` в корне проекта.

Для DEV создайте `.env.dev.local` в корне проекта. Для PROD используется `.env.prod.local`. Заполните файл значениями выбранного окружения.

```dotenv
BASE_URL=https://your-api-host/api/
API_TOKEN=your-token
PROMOCODE_GROUP_ID=
GOODS_GROUP_ID=
```

Замените URL, токен и ID на реальные значения. Если `BASE_URL` содержит путь, добавьте завершающий `/`. Перед запуском проверьте `TEST_ENVIRONMENT` в [api.config.ts](api.config.ts). По его значению загружается файл настроек DEV или PROD. Запуск на PROD требует явного согласования, поскольку тесты могут менять данные.

Проверить TypeScript и загрузку конфигурации без API-запросов можно командами `npm run typecheck` и `npm run test:config`.

### Подготовка личного кабинета

**Перед любым запуском включите тестовый режим отправки СМС.** Остальные настройки зависят от запускаемых тестов.

| Тесты | Что подготовить |
| --- | --- |
| `giftcard` | Создайте тестовую программу подарочных сертификатов с `generate_gift_card: true`. |
| `legal_info` | Опубликуйте правовую информацию. |
| `replacecard` | Создайте диапазон карт от `99900000000` до `99900009999` включительно. Для замены нужна неиспользованная карта. Для `blockcard` и `getclientcards` предварительная настройка карт не нужна. |
| `tags` | Создайте теги и группы тегов. Тесты берут первый тег из `tags_list`. Для `updateclienttag` у него должен быть `tag_type: counter`. |
| `promocode` | Создайте группу промокодов с диапазоном от `99900000000` до `99999999999`. Запишите ID группы в `PROMOCODE_GROUP_ID`. |
| `loyaltyinfo` | Создайте акцию на изменение цены товара с кодом `1234`. |
| `goodslist` | Создайте группу товаров и запишите её ID в `GOODS_GROUP_ID`. |
| `generatecard` | Настройте интеграцию CardsMobile. |

Для полного прогона также включите QR-коды.

### Команды Playwright

| Что запустить | Команда |
| --- | --- |
| Один файл | `npx playwright test tests/clients/searchclient.spec.ts` |
| Один домен | `npx playwright test tests/clients` |
| Весь набор | `npm test` |
| Открыть HTML-отчёт | `npx playwright show-report` |

## Как устроен API-тест

Спеки лежат в `tests/<domain>/` и названы по эндпоинтам. API-вызовы и подготовка данных вынесены в `helpers/`. Формы запросов и ответов описаны в [types/RequestTypes.ts](types/RequestTypes.ts). В некоторых тестах схема из `schemas/` дополнительно проверяет тело реального ответа.

В [getwalletlink.spec.ts](tests/wallet/getwalletlink.spec.ts) тест делает три вещи.

1. `createTestClient(request)` ищет свободный телефон, создаёт клиента в выбранном окружении и возвращает `{ phone, clientId }`. Для теста со своим клиентом можно передать готовый `clientId` прямо в Wallet-хелпер. [clientsHelper.ts](helpers/clientsHelper.ts)
2. `getWalletLink(request, clientId)` собирает тело `{ client_id: clientId }` через `buildGetWalletLinkBody` и отправляет POST на `getwalletlink` через общий `sendApiRequest`. [walletHelper.ts](helpers/walletHelper.ts)
3. `response.status()` используется для проверки HTTP-статуса, а `getWalletLinkSchema.parse(responseBody)` проверяет структуру ответа. [walletSchema.ts](schemas/walletSchema.ts)

[sendApiRequest](api.config.ts) собирает URL, маскирует токен в логе и возвращает `{ body, response, responseBody }`. По умолчанию тело ответа разбирается как JSON. Ожидаемый HTTP-статус проверяется в спеке. Для GET и HEAD передавайте параметры через `params`, указывая `payload: undefined`.

## Как выбрать хелпер для тестовых данных

| Задача | Что использовать |
| --- | --- |
| Создать клиента со своими значениями полей | Передайте `overrides` в `createTestClient(request, overrides)`. Для проверки самого добавления клиента используйте `addClient` и проверяйте его ответ в спеке. |
| Получить номер новой карты | `generateCardCode` создаёт случайный 11-значный номер с префиксом `998`. Номер используется как код и баркод. Функция не проверяет, свободен ли он в API. |
| Найти карту для замены | `findUnusedReplacementCard` проверяет номера из настроенного диапазона `99900000000`–`99900009999`. Если за 20 попыток карта не найдена, ошибка возникает на подготовке данных. |
| Собрать товары для продажи | `buildGoodsData` из [clientsHelper.ts](helpers/clientsHelper.ts) готовит список товаров, который используется в [operationHelper.ts](helpers/operationHelper.ts). |
| Получить ID программы сертификатов | `getGiftCardProgramId` из [giftcardHelper.ts](helpers/giftcardHelper.ts) выбирает первую программу с включённой генерацией. |

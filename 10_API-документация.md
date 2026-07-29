- **Цель:** Предоставить полное описание внешнего **API** для клиентских приложений.

- **Содержание:** Спецификация в формате **OpenAPI (Swagger)**, описание конечных точек (endpoints), модели запросов/ответов, примеры, коды ошибок, аутентификация.

- **Статус:** В разработке 🚧 — Auth, Users, Dishes, Media и Subscriptions реализованы; Notifications, Social и Orders — в очереди.

- **Последнее обновление:** 2026-07-19 — добавлен модуль Subscriptions (эндпоинты и коды ошибок), уточнено описание ролей.

---

## 🎯 Общие принципы проектирования API

**API GastronomePlatform** спроектирован в соответствии с принципами **REST**:

| Принцип | Описание |
|---------|---------|
| **RESTful** | HTTP методы (GET, POST, PUT, DELETE) и стандартные статус-коды |
| **Stateless** | Сервер не хранит состояние сессии. Вся информация о клиенте передаётся в каждом запросе через JWT |
| **Resource-oriented** | URL отражают сущности: `/api/users`, `/api/dishes`, `/api/orders` |
| **Content-Type** | Все запросы и ответы в формате JSON (`application/json`) |
| **HTTPS only** | В продакшене все запросы только по защищённому протоколу |

> ⚠️ **Версионирование:** в текущей реализации версия в URL отсутствует (`/api/auth`, не `/api/v1/auth`). Версионирование будет добавлено при необходимости на Этапе 8.

---

## 🔐 Аутентификация и авторизация

### JWT (JSON Web Token)

API использует **JWT Bearer** аутентификацию. Токен передаётся в заголовке:

```
Authorization: Bearer <access_token>
```

**Параметры токена:**
- Алгоритм: HMAC-SHA256
- Срок жизни access token: 15 минут
- Срок жизни refresh token: 30 дней
- `ClockSkew = TimeSpan.Zero` — допуска на расхождение времени нет

**Состав claim-ов:** `sub` (идентификатор пользователя), `email`, `role`, `jti`, стандартные `exp`/`iss`/`aud`. Имена короткие, без Microsoft-URI.

У пользователя может быть **несколько ролей одновременно**, тогда `role` в полезной нагрузке — массив:

```json
{ "sub": "...", "email": "user@example.com", "role": ["User", "Premium"], "jti": "..." }
```

Роли попадают в токен в момент выпуска. Изменение ролей в системе на уже выданный токен не влияет — нужен повторный вход или обновление пары через `/api/auth/refresh`.

### Роли пользователей

| Роль | Что даёт |
|------|--------|
| **Guest** (анонимный) | Публичные эндпоинты: каталог блюд, витрина тарифов, `GET /api/users/{id}` |
| **User** | + управление собственным профилем, оформление подписки |
| **Premium** | Выдаётся при активации базовой подписки. Сама по себе доступа к платным возможностям **не открывает** — см. ниже |
| **Chef** | Порог для покупки бизнес-планов; подтверждается верификацией (Этап 6) |
| **Restaurant** | То же для планов ресторана (Этап 6) |
| **Admin** | + наполнение справочников и каталога, модерация, аудит |

**Роль и доступ к платным возможностям — разные вещи.** Доступ определяется не ролью, а набором услуг (грантов) активных подписок пользователя: эндпоинты рецепта и калькулятора порций проверяют наличие соответствующего гранта, а не роли `Premium`. По окончании оплаченного периода гранты перестают действовать автоматически, при этом роль у пользователя сохраняется.

Обратной зависимости нет: истечение или отмена подписки роль не снимают. Роль работает в другом направлении — как порог для покупки планов с ограничением (`Chef`, `Restaurant`). Подробнее — политика `POL-004`.

---

## 📦 Форматы ответов API

### Успешный ответ с данными (200 OK)

Данные возвращаются **напрямую** в теле ответа без обёрточного объекта:

```json
{
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "userName": "john_doe",
  "firstName": "Иван",
  "createdAt": "2026-03-01T10:00:00+00:00"
}
```

### Успешный ответ без данных (204 No Content)

Операции изменения (`PUT`, `POST` без создания ресурса) возвращают `204 No Content` с пустым телом.

### Ответ с ошибкой — Problem Details (RFC 7807)

Ошибки бизнес-логики (404, 409, 403) возвращаются в формате Problem Details:

```json
{
  "type": "https://tools.ietf.org/html/rfc7231",
  "title": "Профиль пользователя не найден.",
  "status": 404,
  "detail": "Профиль пользователя не найден.",
  "instance": "/api/users/me",
  "traceId": "0HMTQ3V7GQH6G:00000001"
}
```

| Поле | Описание |
|------|---------|
| `type` | URI с описанием типа ошибки |
| `title` | Краткое описание ошибки |
| `status` | HTTP статус-код |
| `detail` | Детальное описание (из доменной ошибки) |
| `instance` | Путь запроса |
| `traceId` | CorrelationId для отладки (из заголовка `X-Correlation-ID`) |

### Ответ с ошибкой валидации (400 Bad Request)

> ⚠️ **Известное расхождение с документацией.** Ошибки FluentValidation возвращают сериализованный объект `Error` напрямую, а не Problem Details:

```json
{
  "code": "VALIDATION.ERROR",
  "message": "Email обязателен.; Некорректный формат email.",
  "type": 1
}
```

`type: 1` — числовое значение `ErrorType.Validation` enum. Это отличается от формата Problem Details выше.

**Для дипломного проекта приемлемо** — клиент получает `code` и `message`. Улучшение запланировано: добавить маппинг `Error → ProblemDetails` в `GlobalExceptionHandlingMiddleware` или `MapError` для единообразия всех ответов с ошибками.

---

## 🆔 Correlation ID

Каждый запрос получает уникальный идентификатор для трассировки:

```
X-Correlation-ID: <uuid>
```

Клиент может передать свой ID — иначе сервер генерирует автоматически. ID пробрасывается во все логи и возвращается в заголовке ответа.

---

## HTTP статус-коды

| Код | Ситуация |
|-----|---------|
| **200 OK** | Запрос выполнен, данные в теле |
| **204 No Content** | Запрос выполнен, данных нет |
| **400 Bad Request** | Ошибка валидации или бизнес-правила |
| **401 Unauthorized** | Токен отсутствует, истёк или невалиден |
| **403 Forbidden** | Недостаточно прав |
| **404 Not Found** | Ресурс не найден |
| **409 Conflict** | Конфликт (email/username уже занят) |
| **500 Internal Server Error** | Необработанное исключение |

---

## 🔢 Коды ошибок

Формат: `МОДУЛЬ.ЧТО_СЛУЧИЛОСЬ` (всегда UPPER_CASE).

### Модуль Auth

| Код | Описание |
|-----|---------|
| `AUTH.INVALID_CREDENTIALS` | Неверный логин или пароль |
| `AUTH.EMAIL_ALREADY_TAKEN` | Email уже используется |
| `AUTH.USERNAME_ALREADY_TAKEN` | Никнейм уже используется |
| `AUTH.PHONE_ALREADY_TAKEN` | Телефон уже используется |
| `AUTH.USER_NOT_FOUND` | Пользователь не найден |
| `AUTH.TOKEN_EXPIRED` | Refresh token истёк |
| `AUTH.INVALID_TOKEN` | Refresh token невалиден |
| `AUTH.REGISTRATION_FAILED` | Ошибка при регистрации |

### Модуль Users

| Код | Описание |
|-----|---------|
| `USERS.PROFILE_NOT_FOUND` | Профиль пользователя не найден |
| `USERS.PROFILE_ALREADY_EXISTS` | Профиль уже существует |
| `USERS.NOT_AUTHORIZED` | Недостаточно прав |

### Модуль Dishes

| Код | Описание |
|-----|---------|
| `DISHES.DISH_NOT_FOUND` | Блюдо не найдено |
| `DISHES.NOT_DISH_OWNER` | Пользователь не автор и не Admin (POL-001) |
| `DISHES.DISH_ALREADY_PUBLISHED` | Блюдо уже опубликовано |
| `DISHES.DISH_ALREADY_ARCHIVED` | Блюдо уже архивировано |
| `DISHES.DISH_NOT_PUBLISHED` | Блюдо не опубликовано (операция требует опубликованного) |
| `DISHES.CANNOT_PUBLISH_ARCHIVED_DISH` | Нельзя опубликовать архивированное блюдо |
| `DISHES.MAIN_IMAGE_REQUIRED_FOR_PUBLISH` | Для публикации нужно главное фото |
| `DISHES.STEPS_REQUIRED_FOR_PUBLISH` | Для публикации нужны шаги рецепта |
| `DISHES.INGREDIENTS_REQUIRED_FOR_PUBLISH` | Для публикации нужны ингредиенты |
| `DISHES.TIMING_REQUIRED_FOR_PUBLISH` | Для публикации нужен заданный тайминг |
| `DISHES.INVALID_SERVINGS_DEFAULT` | Некорректное значение `ServingsDefault` |
| `DISHES.INVALID_TIMING` | Некорректные значения тайминга |
| `DISHES.INVALID_YIELD` | Некорректные значения выхода |
| `DISHES.STEP_NOT_FOUND` | Шаг рецепта не найден |
| `DISHES.INVALID_TEMPERATURE` | Некорректная температура шага |
| `DISHES.INVALID_TIMER_MINUTES` | Некорректные минуты таймера шага |
| `DISHES.INVALID_STEP_ORDER` | Некорректный порядок шагов |
| `DISHES.RECIPE_INGREDIENT_NOT_FOUND` | Позиция рецепта не найдена |
| `DISHES.INVALID_INGREDIENT_COMPOSITION` | Некорректный состав позиции (catalog/freeform) |
| `DISHES.DIET_LABELS_CONFLICT_WITH_COMPOSITION` | Диетические метки несовместимы с ингредиентами |
| `DISHES.INVALID_QUANTITY` | Некорректное количество ингредиента |
| `DISHES.INVALID_INGREDIENT_ORDER` | Некорректный порядок ингредиентов |
| `DISHES.CATEGORY_LIMIT_EXCEEDED` | Превышен лимит категорий блюда |
| `DISHES.TAG_LIMIT_EXCEEDED` | Превышен лимит тегов блюда |
| `DISHES.DUPLICATE_CATEGORY_ID` | Дубликат категории в наборе |
| `DISHES.DUPLICATE_TAG_ID` | Дубликат тега в наборе |
| `DISHES.CATEGORY_NOT_FOUND` | Категория не найдена |
| `DISHES.TAG_NOT_FOUND` | Тег не найден |
| `DISHES.INGREDIENT_NAME_TAKEN` | Имя ингредиента уже занято (admin) |
| `DISHES.CATEGORY_PARENT_NOT_FOUND` | Родительская категория не найдена |
| `DISHES.CATEGORY_DEPTH_EXCEEDED` | Превышена допустимая глубина иерархии (3) |
| `DISHES.CATEGORY_SLUG_TAKEN` | Slug категории уже занят |
| `DISHES.CATEGORY_MOVE_TO_OWN_DESCENDANT` | Попытка переместить категорию внутрь собственного поддерева |
| `DISHES.SLUG_GENERATION_EXHAUSTED` | Не удалось сгенерировать уникальный slug |
| `DISHES.INGREDIENT_NOT_FOUND` | Ингредиент справочника не найден |
| `DISHES.INGREDIENT_INACTIVE` | Ингредиент деактивирован |
| `DISHES.INGREDIENT_SPEC_NOT_FOUND` | Спецификация ингредиента не найдена |
| `DISHES.INGREDIENT_SPEC_MISMATCH` | Спецификация не соответствует ингредиенту |
| `DISHES.MEASURE_UNIT_NOT_FOUND` | Единица измерения не найдена |

### Модуль Media

| Код | Описание |
|-----|---------|
| `MEDIA.NOT_FOUND` | Медиафайл не найден |
| `MEDIA.NOT_READY` | Медиафайл ещё не готов к использованию |
| `MEDIA.UNAUTHORIZED` | Доступ к файлу запрещён (POL-002) |
| `MEDIA.FORBIDDEN_NOT_OWNER` | Пользователь не владелец файла (POL-003) |
| `MEDIA.FORBIDDEN_SYSTEM_FILE` | Запрет операций пользователя над системным файлом |
| `MEDIA.STILL_ATTACHED` | Файл всё ещё привязан к сущности |
| `MEDIA.ALREADY_DELETED` | Файл уже удалён |
| `MEDIA.INVALID_FILE_TYPE` | Недопустимый тип файла (MIME / magic bytes) |
| `MEDIA.FILE_TOO_LARGE` | Файл превышает лимит размера |
| `MEDIA.INVALID_DIMENSIONS` | Недопустимые размеры изображения |
| `MEDIA.UPLOAD_FAILED` | Сбой при загрузке файла в хранилище |
| `MEDIA.ENTITY_REFS_MUST_MATCH_NULLITY` | Несогласованность `EntityType`/`EntityId` |
| `MEDIA.PERSONAL_REQUIRES_OWNER` | Личный файл требует владельца |
| `MEDIA.UNKNOWN_ENTITY_TYPE` | Неизвестный тип сущности при привязке |
| `MEDIA.ALREADY_ATTACHED` | Файл уже привязан к этой сущности |
| `MEDIA.NOT_OWNED` | Файл не принадлежит ожидаемому владельцу |
| `MEDIA.NOT_ATTACHED` | Файл не привязан к указанной сущности |
| `MEDIA.INVALID_STATUS_TRANSITION` | Недопустимый переход статуса файла |
| `MEDIA.INVALID_THUMBNAIL_DIMENSIONS` | Недопустимые размеры миниатюры |
| `MEDIA.DUPLICATE_THUMBNAIL` | Миниатюра такого размера/формата уже существует |
| `MEDIA.THUMBNAIL_REQUIRES_READY_SOURCE` | Источник миниатюры должен быть в готовом статусе |

### Модуль Subscriptions

Правила авторизации — политика `POL-004 Subscription Access`.

| Код | Описание |
|-----|---------|
| `SUBS.NOT_FOUND` | Подписка не найдена |
| `SUBS.PLAN_NOT_FOUND` | Тарифный план не найден |
| `SUBS.PRICE_NOT_FOUND` | Оффер каталога не найден |
| `SUBS.FORBIDDEN_NOT_OWNER` | Актор не владелец подписки и не Admin |
| `SUBS.FORBIDDEN_ROLE_REQUIRED` | План требует роль, не подтверждённую у пользователя |
| `SUBS.FEATURE_NOT_GRANTED` | Запрошенная услуга не входит в эффективный набор грантов |
| `SUBS.ALREADY_HAS_BASE` | У пользователя уже есть активная Base-подписка |
| `SUBS.OFFER_NOT_PURCHASABLE` | Оффер недоступен к покупке (флаги или окно доступности) |
| `SUBS.CANNOT_CANCEL_IN_STATUS` | Отмена возможна только из статусов `Trialing`/`Active` |
| `SUBS.CANNOT_EXPIRE_IN_STATUS` | Истечение возможно только из `Trialing`/`Active`/`Canceled` |
| `SUBS.ADDON_CANNOT_HAVE_ROLE` | У AddOn-плана не может быть покупочного роль-гейта |
| `SUBS.TECHNICAL_NAME_TAKEN` | План с таким системным именем уже существует |
| `SUBS.PLAN_GRANT_QUOTA_NOT_APPLICABLE` | Квота задана для гранта, к которому неприменима |
| `SUBS.PRICE_NEGATIVE_AMOUNT` | Сумма оффера отрицательна |
| `SUBS.PRICE_TRIAL_REQUIRES_FREE_WITH_DAYS` | Пробный оффер обязан иметь нулевую сумму и заданный период |
| `SUBS.PRICE_NON_RECURRING_CANNOT_TRANSITION` | У непродляющегося оффера не может быть переходов продления/понижения |
| `SUBS.TRANSITION_PRICE_NOT_FOUND` | Целевой оффер перехода не найден |
| `SUBS.TRANSITION_PRICE_CROSS_PLAN` | Целевой оффер перехода принадлежит другому плану |
| `SUBS.ACTIVATE_TRIAL_REQUIRES_TRIAL_DAYS` | Для активации триала оффер должен содержать длительность пробного периода |
| `SUBS.ACTIVATE_PAID_REQUIRES_DURATION_DAYS` | Для активации платного оффера должна быть задана длительность периода |
| `SUBS.PAYMENT_INVALID_TRANSITION` | Недопустимый переход статуса платежа |

---

## Эндпоинты

### Auth — Аутентификация

Базовый путь: `/api/auth`

#### POST /api/auth/register

Регистрация нового пользователя. Создаёт учётную запись в Auth и профиль в Users (через `UserRegisteredEvent`).

**Request:**
```json
{
  "email": "user@example.com",
  "userName": "john_doe",
  "password": "SecurePass123!",
  "phone": "+79001234567"
}
```

| Поле | Тип | Обязательно | Описание |
|------|-----|:-----------:|---------|
| `email` | string | ✅ | Адрес электронной почты (уникальный) |
| `userName` | string | ✅ | Никнейм (уникальный) |
| `password` | string | ✅ | Пароль (мин. 8 символов, буквы верхнего/нижнего регистра, цифра, спецсимвол) |
| `phone` | string | ❌ | Номер телефона (уникальный если указан) |

**Responses:**
- `204 No Content` — регистрация успешна
- `409 Conflict` — email, никнейм или телефон уже заняты
- `400 Bad Request` — ошибка валидации

---

#### POST /api/auth/login

Аутентификация пользователя. Принимает email, никнейм или телефон как логин.

**Request:**
```json
{
  "login": "user@example.com",
  "password": "SecurePass123!"
}
```

| Поле | Тип | Описание |
|------|-----|---------|
| `login` | string | Email, никнейм или номер телефона |
| `password` | string | Пароль |

**Response 200 OK:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "d5f1e8a2-3c7b-4f9d-8a1e-6b2c3d4e5f6a",
  "expiresAt": "2026-04-12T11:15:00+00:00"
}
```

**Responses:**
- `200 OK` — токены в теле ответа
- `400 Bad Request` — неверные учётные данные

---

#### POST /api/auth/refresh

Обновление пары токенов (Token Rotation). Старый refresh token отзывается.

**Request:**
```json
{
  "refreshToken": "d5f1e8a2-3c7b-4f9d-8a1e-6b2c3d4e5f6a"
}
```

**Response 200 OK:** аналогично `/login`

**Responses:**
- `200 OK` — новая пара токенов
- `400 Bad Request` — токен невалиден или истёк

---

#### POST /api/auth/logout

Завершение сессии. Отзывает refresh token. Требует авторизации.

**Request:**
```json
{
  "refreshToken": "d5f1e8a2-3c7b-4f9d-8a1e-6b2c3d4e5f6a"
}
```

**Responses:**
- `204 No Content` — токен отозван
- `404 Not Found` — токен не найден

---

### Users — Профили пользователей

Базовый путь: `/api/users`

Все эндпоинты (кроме `GET /api/users/{id}`) требуют авторизации.

#### GET /api/users/me

Профиль текущего авторизованного пользователя.

**Response 200 OK:**
```json
{
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "user@example.com",
  "userName": "john_doe",
  "isPublic": true,
  "phone": "+79001234567",
  "firstName": "Иван",
  "lastName": "Иванов",
  "middleName": null,
  "displayName": "Иван из Краснодара",
  "bio": "Люблю готовить борщ",
  "gender": "Male",
  "dateOfBirth": "1990-05-15",
  "avatarMediaId": null,
  "country": "Россия",
  "region": "Краснодарский край",
  "city": "Краснодар",
  "createdAt": "2026-03-01T10:00:00+00:00"
}
```

---

#### GET /api/users/{id}

Публичный профиль пользователя по идентификатору. **Не требует авторизации.**

**Path параметры:**

| Параметр | Тип | Описание |
|----------|-----|---------|
| `id` | uuid | Идентификатор пользователя |

**Responses:**
- `200 OK` — профиль пользователя (аналогично `/me`)
- `404 Not Found` — профиль не найден

---

#### GET /api/users/me/roles

Список ролей текущего пользователя.

**Response 200 OK:**
```json
["User", "Premium"]
```

---

#### PUT /api/users/me/personal-info

Обновление персональных данных, биографии и дополнительной информации.

**Request:**
```json
{
  "firstName": "Иван",
  "lastName": "Иванов",
  "middleName": null,
  "displayName": "Иван из Краснодара",
  "bio": "Люблю готовить борщ",
  "gender": 0,
  "dateOfBirth": "1990-05-15"
}
```

| Поле | Тип | Значения `gender` |
|------|-----|------------------|
| все поля | опциональные | 0=Male, 1=Female, 2=Other, 3=PreferNotToSay |

**Responses:** `204 No Content` / `404 Not Found`

---

#### PUT /api/users/me/location

**Request:**
```json
{
  "country": "Россия",
  "region": "Краснодарский край",
  "city": "Краснодар"
}
```

**Responses:** `204 No Content` / `404 Not Found`

---

#### PUT /api/users/me/avatar

**Request:**
```json
{
  "avatarMediaId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

`avatarMediaId: null` — удалить аватар.

**Responses:** `204 No Content` / `404 Not Found`

---

#### PUT /api/users/me/visibility

**Request:**
```json
{
  "isPublic": false
}
```

**Responses:** `204 No Content` / `404 Not Found`

---

#### PUT /api/users/me/email

Изменение email. Проверяет уникальность в модуле Auth.

**Request:**
```json
{
  "newEmail": "newemail@example.com"
}
```

**Responses:** `204 No Content` / `404 Not Found` / `409 Conflict`

---

#### PUT /api/users/me/phone

**Request:**
```json
{
  "newPhone": "+79009876543"
}
```

**Responses:** `204 No Content` / `404 Not Found` / `409 Conflict`

---

#### PUT /api/users/me/username

**Request:**
```json
{
  "newUserName": "new_username"
}
```

**Responses:** `204 No Content` / `404 Not Found` / `409 Conflict`

---

### Dishes — Блюда и рецепты

Базовый путь: `/api/dishes`. Авторизация — атрибут `[Authorize(Policy = VALID_ACTOR)]` или анонимный доступ. Детали моделей запросов/ответов смотрите в Swagger UI.

#### Получение / поиск

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/dishes/{id}` | ❌ | UC-DSH-050 | Карточка опубликованного блюда по идентификатору |
| GET | `/api/dishes/by-slug/{slug}` | ❌ | UC-DSH-051 | Карточка опубликованного блюда по slug |
| GET | `/api/dishes/search` | ❌ | UC-DSH-054 | Каталожный поиск по фильтрам (категории, теги, диета, и т.д.) |
| GET | `/api/dishes/by-author/{authorUserId}` | ❌ | UC-DSH-055 | Список блюд по автору |
| GET | `/api/dishes/{id}/recipe` | ✅ | UC-DSH-052 | Полный рецепт блюда |
| GET | `/api/dishes/{id}/recipe/scaled` | ✅ | UC-DSH-056 | Пересчёт ингредиентов на другое число порций |
| GET | `/api/dishes/my-drafts` | ✅ | UC-DSH-053 | Постраничный список черновиков текущего пользователя |

#### Жизненный цикл и базовая правка

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| POST | `/api/dishes` | ✅ | UC-DSH-001 | Создать черновик блюда |
| PATCH | `/api/dishes/{id}` | ✅ | UC-DSH-002 | Обновить публичную карточку (заголовок, описание, сложность и т.д.) |
| POST | `/api/dishes/{id}/publish` | ✅ | UC-DSH-004 | Опубликовать (пересборка снепшота) |
| POST | `/api/dishes/{id}/unpublish` | ✅ | UC-DSH-005 | Снять с публикации |
| POST | `/api/dishes/{id}/archive` | ✅ | UC-DSH-006 | Архивировать (мягкое удаление) |
| POST | `/api/dishes/{id}/views` | ❌ | UC-DSH-070 | Инкремент счётчика просмотров |

#### Рецепт — общие поля

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| PUT | `/api/dishes/{id}/recipe` | ✅ | UC-DSH-003 | Обновить простые поля рецепта (описание, заметки) |
| PUT | `/api/dishes/{id}/recipe/timing` | ✅ | UC-DSH-040 | Тайминг (подготовка, готовка, общий) |
| PUT | `/api/dishes/{id}/recipe/yield` | ✅ | UC-DSH-041 | Выход (число порций / масса / объём) |
| PUT | `/api/dishes/{id}/recipe/nutrition` | ✅ | UC-DSH-042 | КБЖУ (опционально) |

#### Шаги рецепта

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| POST | `/api/dishes/{id}/recipe/steps` | ✅ | UC-DSH-020 | Добавить шаг |
| PUT | `/api/dishes/{id}/recipe/steps/{stepId}` | ✅ | UC-DSH-021 | Обновить шаг |
| DELETE | `/api/dishes/{id}/recipe/steps/{stepId}` | ✅ | UC-DSH-022 | Удалить шаг |
| PUT | `/api/dishes/{id}/recipe/steps/order` | ✅ | UC-DSH-023 | Переупорядочить шаги |

#### Ингредиенты рецепта

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| POST | `/api/dishes/{id}/recipe/ingredients/catalog` | ✅ | UC-DSH-030 | Добавить ингредиент из справочника |
| POST | `/api/dishes/{id}/recipe/ingredients/freeform` | ✅ | UC-DSH-030 | Добавить ингредиент свободным текстом |
| PUT | `/api/dishes/{id}/recipe/ingredients/{recipeIngredientId}` | ✅ | UC-DSH-031 | Обновить позицию рецепта |
| DELETE | `/api/dishes/{id}/recipe/ingredients/{recipeIngredientId}` | ✅ | UC-DSH-032 | Удалить позицию рецепта |
| PUT | `/api/dishes/{id}/recipe/ingredients/order` | ✅ | UC-DSH-033 | Переупорядочить позиции |

#### Связки и атрибуты карточки

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| PUT | `/api/dishes/{id}/categories` | ✅ | UC-DSH-007 | Заменить набор категорий (replace-семантика) |
| PUT | `/api/dishes/{id}/tags` | ✅ | UC-DSH-008 | Заменить набор тегов |
| PATCH | `/api/dishes/{id}/diet-labels` | ✅ | UC-DSH-009 | Битовая маска диетических меток |
| PATCH | `/api/dishes/{id}/history` | ✅ | UC-DSH-010 | Историко-культурное описание |
| PATCH | `/api/dishes/{id}/main-image` | ✅ | UC-DSH-011 | Сменить главное фото блюда |

---

### Categories — Справочник категорий

Базовый путь: `/api/categories`.

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/categories/tree` | ❌ | UC-DSH-057 | Полное дерево активных категорий |
| GET | `/api/categories/{id}` | ❌ | UC-DSH-058 | Категория по идентификатору с детьми |
| GET | `/api/categories/by-slug/{slug}` | ❌ | UC-DSH-059 | Категория по slug с детьми |
| POST | `/api/categories` | Admin | UC-DSH-101 | Создать категорию (slug автогенерация, глубина ≤ 3) |
| PUT | `/api/categories/{id}` | Admin | UC-DSH-102 | Обновить `Name`, `Order`, `IconMediaId`, `IsActive` |
| DELETE | `/api/categories/{id}` | Admin | UC-DSH-103 | Hard / soft delete (`wasDeleted` в ответе) |
| PUT | `/api/categories/{id}/move` | Admin | UC-DSH-104 | Сменить `ParentId` (проверка циклов и глубины) |
| POST | `/api/categories/{id}/regenerate-slug` | Admin | UC-DSH-105 | Перегенерировать slug по текущему имени |

---

### Tags — Справочник тегов

Базовый путь: `/api/tags`.

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/tags/search` | ❌ | UC-DSH-060 | Автокомплит по префиксу (ранжирование по `UsageCount`) |
| GET | `/api/tags/popular` | ❌ | UC-DSH-061 | Топ-N верифицированных тегов |
| POST | `/api/tags/{id}/verify` | Admin | UC-DSH-130 | Верифицировать тег |
| DELETE | `/api/tags/{id}` | Admin | UC-DSH-131 | Hard delete тега и всех связок |

---

### Ingredients — Справочник ингредиентов

Базовый путь: `/api/ingredients`.

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/ingredients/search` | ❌ | UC-DSH-062 | Поиск по префиксу (case-insensitive) |
| GET | `/api/ingredients/{id}` | ❌ | UC-DSH-063 | Карточка ингредиента по идентификатору |
| POST | `/api/ingredients` | Admin | UC-DSH-110 | Создать запись справочника |
| PUT | `/api/ingredients/{id}` | Admin | UC-DSH-111 | Обновить запись справочника |
| POST | `/api/ingredients/{id}/deactivate` | Admin | UC-DSH-112 | Деактивировать (`IsActive = false`) |

---

### MeasureUnits — Единицы измерения

Базовый путь: `/api/measure-units`.

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/measure-units` | ❌ | UC-DSH-064 | Полный справочник единиц |

---

### Media — Медиафайлы

Базовый путь: `/api/media`. Загрузки — `multipart/form-data`. Внутренние сценарии UC-MED-200..204 доступны через `IMediaService` (не публичный HTTP).

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| POST | `/api/media/upload` | ✅ | UC-MED-001 | Загрузить пользовательский файл (multipart) |
| GET | `/api/media/{id}` | ❌ | UC-MED-002 | Скачать файл по идентификатору |
| GET | `/api/media/{id}/thumbnail` | ❌ | UC-MED-003 | Получить миниатюру (с параметрами размера) |
| GET | `/api/media/{id}/metadata` | ❌ | UC-MED-004 | Метаданные без содержимого |
| DELETE | `/api/media/{id}` | ✅ | UC-MED-005 | Мягко удалить свой файл |
| POST | `/api/media/system/upload` | Admin | UC-MED-101 | Загрузить системный файл (multipart, SVG-санация) |
| DELETE | `/api/media/admin/{id}` | Admin | UC-MED-102 | Принудительно мягко удалить любой файл |
| GET | `/api/media/admin/users/{userId}/files` | Admin | UC-MED-103 | Аудит: постраничный список файлов пользователя |

---

### Subscriptions — Подписки и монетизация

Два ресурса: **каталог** (`/api/subscription-plans` — что продаётся) и **подписки пользователя** (`/api/user-subscriptions` — что куплено). Разделение отражает доменное деление модуля на каталог-продукт и биллинг-процесс.

Правила доступа — политика `POL-004`: операции над подпиской доступны владельцу или администратору, наполнение каталога — только администратору, витрина публична.

#### Каталог

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| GET | `/api/subscription-plans` | ❌ | UC-SUB-040 | Витрина: планы, доступные к покупке, с составом услуг и офферами |
| POST | `/api/subscription-plans` | Admin | UC-SUB-001 | Создать тарифный план |
| PUT | `/api/subscription-plans/{planId}/grants` | Admin | UC-SUB-007 | Заменить состав услуг плана |
| POST | `/api/subscription-plans/{planId}/prices` | Admin | UC-SUB-004 | Добавить оффер (период, цена, условия продления) |

Витрина возвращает только планы, которые предлагаются к покупке и имеют хотя бы один покупаемый оффер. Служебные поля каталога — системное имя, внутренние заметки, флаги активности и окна доступности — наружу не отдаются.

Планы с покупочным роль-гейтом показываются всем, с указанием требуемой роли в поле `requiredRole`: витрина информирует, но не авторизует. Право на покупку проверяется при оформлении.

#### Подписки пользователя

| Метод | Путь | Авторизация | UC | Описание |
|-------|------|:-----------:|:--:|---------|
| POST | `/api/user-subscriptions` | ✅ | UC-SUB-020 | Оформить подписку по выбранному офферу |
| GET | `/api/user-subscriptions/my` | ✅ | UC-SUB-026 | Все подписки текущего пользователя (для личного кабинета) |
| GET | `/api/user-subscriptions/{id}` | ✅ | UC-SUB-021 | Карточка своей подписки (Owner или Admin) |
| POST | `/api/user-subscriptions/{id}/cancel` | ✅ | UC-SUB-022 | Отменить автопродление |

Идентификатор пользователя берётся из JWT — передать чужой нельзя. Список `/my` возвращает подписки от новых к старым; «текущую» клиент выбирает по статусу и границе оплаченного периода, остальные записи — история.

**Отмена не прекращает доступ немедленно:** подписка переходит в статус `Canceled`, но услуги продолжают действовать до конца оплаченного периода. По его окончании фоновый сборщик переводит подписку в `Expired`.

**Проверка доступа к платным возможностям** выполняется не через HTTP, а межмодульным вызовом `ISubscriptionAccessService` (UC-SUB-050/051) — так её используют, например, эндпоинты рецепта и калькулятора порций в модуле Dishes.

#### Платёжный шлюз

Провайдер скрыт за портом `IPaymentGateway`; работает адаптер-заглушка, авторизующая списания синтетически. Боевая интеграция с ЮKassa и связанные с ней сценарии — webhook, reconciliation, антифрод, dunning — вынесены за пределы текущего объёма работ. Целевая архитектура зафиксирована в `ADR-0017`.

Публичного webhook-эндпоинта в API нет и не будет до подключения боевого шлюза.

---

## Swagger UI

Доступен в режиме разработки: `https://localhost:{port}/swagger`

Позволяет интерактивно тестировать все эндпоинты без сторонних инструментов.

---

## 📚 Сводная таблица эндпоинтов

| Метод | Путь | Авторизация | Статус | Модуль |
|-------|------|:-----------:|:------:|--------|
| POST | `/api/auth/register` | ❌ | ✅ | Auth |
| POST | `/api/auth/login` | ❌ | ✅ | Auth |
| POST | `/api/auth/refresh` | ❌ | ✅ | Auth |
| POST | `/api/auth/logout` | ✅ | ✅ | Auth |
| GET | `/api/users/me` | ✅ | ✅ | Users |
| GET | `/api/users/{id}` | ❌ | ✅ | Users |
| GET | `/api/users/me/roles` | ✅ | ✅ | Users |
| PUT | `/api/users/me/personal-info` | ✅ | ✅ | Users |
| PUT | `/api/users/me/location` | ✅ | ✅ | Users |
| PUT | `/api/users/me/avatar` | ✅ | ✅ | Users |
| PUT | `/api/users/me/visibility` | ✅ | ✅ | Users |
| PUT | `/api/users/me/email` | ✅ | ✅ | Users |
| PUT | `/api/users/me/phone` | ✅ | ✅ | Users |
| PUT | `/api/users/me/username` | ✅ | ✅ | Users |
| GET | `/api/dishes/{id}` | ❌ | ✅ | Dishes |
| GET | `/api/dishes/by-slug/{slug}` | ❌ | ✅ | Dishes |
| GET | `/api/dishes/by-author/{authorUserId}` | ❌ | ✅ | Dishes |
| GET | `/api/dishes/search` | ❌ | ✅ | Dishes |
| GET | `/api/dishes/{id}/recipe` | ✅ | ✅ | Dishes |
| GET | `/api/dishes/{id}/recipe/scaled` | ✅ | ✅ | Dishes |
| GET | `/api/dishes/my-drafts` | ✅ | ✅ | Dishes |
| POST | `/api/dishes` | ✅ | ✅ | Dishes |
| PATCH | `/api/dishes/{id}` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/publish` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/unpublish` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/archive` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/views` | ❌ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/timing` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/yield` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/nutrition` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/recipe/steps` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/steps/{stepId}` | ✅ | ✅ | Dishes |
| DELETE | `/api/dishes/{id}/recipe/steps/{stepId}` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/steps/order` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/recipe/ingredients/catalog` | ✅ | ✅ | Dishes |
| POST | `/api/dishes/{id}/recipe/ingredients/freeform` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/ingredients/{recipeIngredientId}` | ✅ | ✅ | Dishes |
| DELETE | `/api/dishes/{id}/recipe/ingredients/{recipeIngredientId}` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/recipe/ingredients/order` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/categories` | ✅ | ✅ | Dishes |
| PUT | `/api/dishes/{id}/tags` | ✅ | ✅ | Dishes |
| PATCH | `/api/dishes/{id}/diet-labels` | ✅ | ✅ | Dishes |
| PATCH | `/api/dishes/{id}/history` | ✅ | ✅ | Dishes |
| PATCH | `/api/dishes/{id}/main-image` | ✅ | ✅ | Dishes |
| GET | `/api/categories/tree` | ❌ | ✅ | Dishes |
| GET | `/api/categories/{id}` | ❌ | ✅ | Dishes |
| GET | `/api/categories/by-slug/{slug}` | ❌ | ✅ | Dishes |
| POST | `/api/categories` | Admin | ✅ | Dishes |
| PUT | `/api/categories/{id}` | Admin | ✅ | Dishes |
| DELETE | `/api/categories/{id}` | Admin | ✅ | Dishes |
| PUT | `/api/categories/{id}/move` | Admin | ✅ | Dishes |
| POST | `/api/categories/{id}/regenerate-slug` | Admin | ✅ | Dishes |
| GET | `/api/tags/search` | ❌ | ✅ | Dishes |
| GET | `/api/tags/popular` | ❌ | ✅ | Dishes |
| POST | `/api/tags/{id}/verify` | Admin | ✅ | Dishes |
| DELETE | `/api/tags/{id}` | Admin | ✅ | Dishes |
| GET | `/api/ingredients/search` | ❌ | ✅ | Dishes |
| GET | `/api/ingredients/{id}` | ❌ | ✅ | Dishes |
| POST | `/api/ingredients` | Admin | ✅ | Dishes |
| PUT | `/api/ingredients/{id}` | Admin | ✅ | Dishes |
| POST | `/api/ingredients/{id}/deactivate` | Admin | ✅ | Dishes |
| GET | `/api/measure-units` | ❌ | ✅ | Dishes |
| POST | `/api/media/upload` | ✅ | ✅ | Media |
| GET | `/api/media/{id}` | ❌ | ✅ | Media |
| GET | `/api/media/{id}/thumbnail` | ❌ | ✅ | Media |
| GET | `/api/media/{id}/metadata` | ❌ | ✅ | Media |
| DELETE | `/api/media/{id}` | ✅ | ✅ | Media |
| POST | `/api/media/system/upload` | Admin | ✅ | Media |
| DELETE | `/api/media/admin/{id}` | Admin | ✅ | Media |
| GET | `/api/media/admin/users/{userId}/files` | Admin | ✅ | Media |
| GET | `/api/subscription-plans` | ❌ | ✅ | Subscriptions |
| POST | `/api/subscription-plans` | Admin | ✅ | Subscriptions |
| PUT | `/api/subscription-plans/{planId}/grants` | Admin | ✅ | Subscriptions |
| POST | `/api/subscription-plans/{planId}/prices` | Admin | ✅ | Subscriptions |
| POST | `/api/user-subscriptions` | ✅ | ✅ | Subscriptions |
| GET | `/api/user-subscriptions/my` | ✅ | ✅ | Subscriptions |
| GET | `/api/user-subscriptions/{id}` | ✅ | ✅ | Subscriptions |
| POST | `/api/user-subscriptions/{id}/cancel` | ✅ | ✅ | Subscriptions |

---

## Связанные страницы
- [[11_Наблюдаемость]] — логирование и мониторинг запросов
- [[12_Безопасность]] — детали защиты данных
- [[08_Разработка-(Development-Guide)]] — стандарты кода и архитектура

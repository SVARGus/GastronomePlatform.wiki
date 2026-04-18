- **Цель:** Предоставить полное описание внешнего **API** для клиентских приложений.

- **Содержание:** Спецификация в формате **OpenAPI (Swagger)**, описание конечных точек (endpoints), модели запросов/ответов, примеры, коды ошибок, аутентификация.

- **Статус:** В разработке 🚧 — Auth и Users реализованы, остальные модули в очереди.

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

### Роли пользователей

| Роль | Доступ |
|------|--------|
| **Guest** (анонимный) | Только публичные эндпоинты (`GET /api/users/{id}`, каталог блюд) |
| **User** | + управление профилем, комментарии |
| **Premium** | + полные рецепты, калькулятор ингредиентов |
| **Chef** | + бизнес-профиль, приём заказов |
| **Restaurant** | + управление меню ресторана |
| **Admin** | + модерация, управление пользователями |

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

## Swagger UI

Доступен в режиме разработки: `https://localhost:{port}/swagger`

Позволяет интерактивно тестировать все эндпоинты без сторонних инструментов.

---

## 📚 Сводная таблица эндпоинтов

| Метод | Путь | Авторизация | Статус | Описание |
|-------|------|:-----------:|--------|---------|
| POST | `/api/auth/register` | ❌ | ✅ | Регистрация |
| POST | `/api/auth/login` | ❌ | ✅ | Вход |
| POST | `/api/auth/refresh` | ❌ | ✅ | Обновление токенов |
| POST | `/api/auth/logout` | ✅ | ✅ | Выход |
| GET | `/api/users/me` | ✅ | ✅ | Мой профиль |
| GET | `/api/users/{id}` | ❌ | ✅ | Профиль по ID |
| GET | `/api/users/me/roles` | ✅ | ✅ | Мои роли |
| PUT | `/api/users/me/personal-info` | ✅ | ✅ | Личные данные |
| PUT | `/api/users/me/location` | ✅ | ✅ | Местоположение |
| PUT | `/api/users/me/avatar` | ✅ | ✅ | Аватар |
| PUT | `/api/users/me/visibility` | ✅ | ✅ | Видимость профиля |
| PUT | `/api/users/me/email` | ✅ | ✅ | Email |
| PUT | `/api/users/me/phone` | ✅ | ✅ | Телефон |
| PUT | `/api/users/me/username` | ✅ | ✅ | Никнейм |
| GET | `/api/dishes` | ❌ | ⏳ | Каталог блюд |
| GET | `/api/dishes/{id}` | ❌ | ⏳ | Карточка блюда |
| POST | `/api/dishes` | ✅ | ⏳ | Создать блюдо |
| POST | `/api/media/upload` | ✅ | ⏳ | Загрузить файл |
| GET | `/api/subscriptions/plans` | ❌ | ⏳ | Тарифы |
| POST | `/api/subscriptions/subscribe` | ✅ | ⏳ | Оформить подписку |

---

## Связанные страницы
- [[11_Наблюдаемость]] — логирование и мониторинг запросов
- [[12_Безопасность]] — детали защиты данных
- [[08_Разработка-(Development-Guide)]] — стандарты кода и архитектура

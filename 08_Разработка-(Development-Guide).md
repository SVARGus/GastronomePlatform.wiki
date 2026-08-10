- **Цель:** Установить стандарты кода и процессы для команды (даже если она состоит из одного человека).

- **Содержание:** Правила именования веток (**Git Flow**), формат коммитов (**Conventional Commits**), стиль кода C# (соглашения, `.editorconfig`), процесс код-ревью (если будет), инструкции по добавлению нового модуля или события.

- **Статус:** Актуально. Стиль кода кодифицирован в `.editorconfig`.

---

# Branching Strategy (стратегия ветвления)

> **Последнее обновление:** 2026-08-10 — схема введена в действие вместе с CI.

## Принятый процесс (с 2026-08-10)

```
feature/* ──PR──▶ develop ──релизный PR──▶ master ──тег vX.Y.Z──▶ деплой (вручную)
```

- **master** — то, что развёрнуто (или готово к развёртыванию) на проде. Прямые пуши избегаем — изменения приходят релизным PR из `develop`.
- **develop** — интеграционная ветка: сюда мержатся PR из `feature/*`, здесь тестируется сборка перед релизом.
- **feature/*** (а также `bugfix/`, `docs/`, `refactor/` и пр. по категориям ниже) — одна задача = одна ветка от `develop`.
- **Релиз**: PR `develop → master`; в релизном PR (или последним коммитом в develop) поднимается `<Version>` в `Directory.Build.props` + `version` в `package.json`; после merge — тег `vX.Y.Z` и ручной деплой (см. раздел «Версионирование и релизы»).
- **hotfix/** — от `master`, мержится в `master` (патч-релиз) и обратно в `develop`.
- **CI** (GitHub Actions, `.github/workflows/ci.yml`): на каждый push/PR в `master`/`develop` — сборка backend с тестами и сборка frontend. Мерж при красном CI не выполняем. Деплой намеренно ручной — переносимость на другой хостинг/сервер.

## Общие принципы

Название ветки должно быть:
- Описательным и содержательным
- Пишется строчными буквами
- Используйте дефисы для разделения слов
- Начинайте с префикса категории/типа
- Указывайте номер задачи (версии и другие типы) для идентификации, если это применимо

### Основные категории:

- **main** — Всегда готовый и рабочий проект, готовый к релизу
- **develop** — Интеграционная ветка для разработки и pull request
- **feature/** — Для новых функций или улучшений
- **release/** — Подготовка продукта к релизу с указанием версии
- **bugfix/** — Исправление ошибок
- **hotfix/** — Срочные исправления продакшен-ошибок к существующей версии
- **docs/** — Обновление документации
- **style/** — Работа над кодстайлом и форматированием
- **test/** — Изменения, связанные с тестированием
- **refactor/** — Рефакторинг кода

При ветвлении руководствоваться в первую очередь правилами в проекте и дополнительно правилами, описанными в [модель ветвления для Git](https://habr.com/ru/articles/106912/).

## Пример именования

```
<type>/<ticket-number>-<brief-description>
```

## Примеры

Хорошие названия веток:
- `feature/user-authentication`
- `feature/JIRA-123-add-login-page`
- `bugfix/broken-footer-links`
- `hotfix/security-vulnerability`
- `release/v2.1.0`
- `docs/api-documentation`
- `refactor/payment-processing`

Плохие названия веток:
- `new-stuff` (не понятно о чём ветка)
- `bug` (нет описания ветки)
- `johns-feature` (некорректно)
- `Feature_User_Login` (неправильный разделитель)
- `quick-fix` (недостаточное описание)

## Дополнительные рекомендации

1. Давайте краткое, но описательное имя.
   - В описании используйте 2-4 слова
   - Максимум 50 символов

2. Используйте номера задач, если они есть
   - Размещайте их после префикса категории
   - Формат согласно выбранному инструменту

3. Используйте простые и значимые глаголы в именовании
   - `add-`, `update-`, `fix-`, `remove-`, и другие
   - Пример: `feature/add-password-reset`

4. При работе над определенным компонентом
   - Укажите название компонента
   - Пример: `bugfix/navbar-dropdown-alignment`

Не забудьте удалить ветки после слияния, чтобы сохранить репозиторий чистым и управляемым.

---

# Правила Pull Request

> Введены 2026-08-10 вместе с переходом на ветки.

1. **PR из `feature/*` — в `develop`**, релизный PR — из `develop` в `master`. Феатуры в `master` напрямую не мержатся (иначе ветки расходятся).
2. **Зелёный CI обязателен** для merge (build + тесты backend, сборка frontend).
3. **Заголовок PR** — как заголовок коммита: `тип(scope): краткое описание`.
4. **Описание PR** — что сделано и почему (сюда — обоснования и контекст, которым не место в коммитах), скриншоты для UI-правок, ссылка на issue-постановку.
5. **Документация в том же PR**: правки `docs/public/` (UC-реестры, domain-model), затрагиваемые кодом, идут вместе с кодом (правило `documentation-conventions.md`).
6. **Релизный PR** дополнительно: поднятая версия (`Directory.Build.props` + `package.json`), список вошедших изменений; после merge — тег `vX.Y.Z` и запись в [[07_Версии-проекта]].
7. После merge ветка удаляется.

---

# Commit Message Guidelines (Правила написания коммитов)

В целях единообразия и удобочитаемости истории проекта **GastronomePlatform** придерживайтесь следующих правил при написании сообщений коммитов.

## 1. Общая структура

```
<type>(<scope>): <subject>
<body>
<footer>
```

> **Пример:**
>
> feat(auth): добавить OAuth2 через Google
>
> Реализована авторизация через Google OAuth2
> Обновлены зависимости в package.json
>
> Closes #123

## 2. Обязательные элементы

### a. Тип (type)

| Тип       | Описание                                      |
|-----------|-----------------------------------------------|
| `feat`    | Новая функциональность                        |
| `fix`     | Исправление ошибки                            |
| `docs`    | Изменения в документации                      |
| `style`   | Форматирование, пробелы, линтеры (не логика)  |
| `refactor`| Рефакторинг без изменения функционала         |
| `test`    | Добавление/изменение тестов                   |
| `chore`   | Обновление зависимостей, конфигов             |
| `ci`      | Изменения CI/CD                               |
| `perf`    | Улучшение производительности                  |
| `revert`  | Откат предыдущего коммита                     |

### b. Область (scope)

Указывает компонент системы, который затронут:
`auth`, `users`, `dishes`, `orders`, `api`, `infra`, `config` и т.д.
Если изменения затрагивают несколько областей, укажите `*`.

### c. Заголовок (subject)
- **Императив**: `add`, `fix`, `update`, `remove`, `refactor`, `optimize`
- **Краткость**: ≤50 символов
- **Без точки в конце**
- **Все type в lowercase**

### d. Тело (body)
- Описание **что** и **почему** изменено (не «как» — это видно в коде)
- Каждый пункт с новой строки через дефис
- ≤72 символа в строке

### e. Подвал (footer)
- Ссылки на задачи: `Closes #123`, `Refs JIRA-456`
- Breaking changes: `BREAKING CHANGE: удален метод X`

## 3. Запрещено
- ❌ Общие сообщения: «update», «fix», «wip»
- ❌ Смешивание несвязанных изменений в одном коммите
- ❌ Коммиты без указания типа/области

## 4. Рекомендации
1. **Размер коммита:** Один коммит = одно логическое изменение. Избегайте мега-коммитов с десятками файлов.
2. **Синхронизация:** Перед коммитом всегда делайте `git pull --rebase`.

---

# C# Code Style Guide

Стиль кода проекта **GastronomePlatform** основан на [рекомендациях Microsoft .NET Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) и кодифицирован в файле `.editorconfig` в корне репозитория. IDE автоматически подхватывает правила и подсвечивает нарушения.

## 1. Именование

| Сущность | Стиль | Пример |
|----------|-------|--------|
| Классы, структуры, enum | PascalCase | `DishService`, `OrderStatus` |
| Интерфейсы | PascalCase с префиксом I | `IRepository`, `IDomainEvent` |
| Методы | PascalCase | `CalculateTotal()` |
| Async-методы | PascalCase с суффиксом Async | `GetDishAsync()`, `CreateOrderAsync()` |
| Свойства | PascalCase | `public string Name { get; }` |
| Публичные поля | PascalCase | `public int Count;` (избегать, использовать свойства) |
| Приватные поля | _camelCase | `private readonly IRepository _repository;` |
| Параметры, локальные переменные | camelCase | `int retryCount`, `var userName` |
| Константы | UPPER_CASE | `public const string HEADER_NAME = "...";` |
| Type parameters | PascalCase с префиксом T | `Entity<TId>`, `ICommand<TResponse>` |
| Пространства имён | PascalCase | `GastronomePlatform.Common.Domain` |

## 2. Форматирование

- **Отступы:** 4 пробела, без табуляции
- **Максимальная длина строки:** 120 символов (рекомендация)
- **Кодировка:** UTF-8 без BOM
- **Конец строки:** CRLF (Windows)
- **Пустая строка в конце файла:** да

### Фигурные скобки (Allman style)

Открывающая `{` **всегда** на новой строке. `else`, `catch`, `finally` — тоже на новой строке:

```csharp
public class DishService
{
    public Result<Guid> Create(string name)
    {
        if (string.IsNullOrEmpty(name))
        {
            return Error.Validation("DISH.EMPTY_NAME", "Название не может быть пустым");
        }
        else
        {
            return CreateInternal(name);
        }
    }
}
```

### Пустые строки

Свойства можно группировать компактно, между методами — одна пустая строка:

```csharp
public class Dish : Entity<Guid>
{
    public string Name { get; private set; }
    public string Description { get; private set; }
    public decimal Price { get; private set; }

    public void UpdateName(string name)
    {
        Name = name;
    }

    public void UpdatePrice(decimal price)
    {
        Price = price;
    }
}
```

## 3. Использование var

Сбалансированный подход:

```csharp
// Явный тип для встроенных типов:
int count = 5;
string name = "Борщ";
bool isActive = true;

// var когда тип очевиден из правой части:
var service = new DishService();
var tags = new List<string>();

// Явный тип когда неочевидно:
Result<Guid> result = await _mediator.Send(command);
IReadOnlyCollection<string> roles = GetUserRoles();

// Target-typed new (предпочтительно когда тип указан слева):
DishService service = new();
List<string> tags = new();
```

## 4. Expression-bodied members

```csharp
// Свойства и accessors — предпочтительно =>
public bool IsFailure => !IsSuccess;
public string FullName => $"{FirstName} {LastName}";

// Методы — => только для однострочных
public override string ToString() => $"{Code}: {Message}";

// Многострочные методы — блок
public async Task<Result<Guid>> Handle(CreateDishCommand command, CancellationToken ct)
{
    var dish = new Dish(Guid.NewGuid(), command.Name);
    await _repository.AddAsync(dish);
    return dish.Id;
}

// Конструкторы — всегда блок
public DishService(IRepository repository)
{
    _repository = repository;
}
```

## 5. Модификаторы

Всегда указывать модификатор доступа явно. Порядок модификаторов:

```csharp
public static readonly string DefaultName;
private static async Task<r> ExecuteAsync();
protected internal override void OnCreated();
```

> ⚠️ **Исключение для интерфейсов:** члены интерфейса всегда публичны по определению языка C#. В `.editorconfig` установлено `dotnet_style_require_accessibility_modifiers = for_non_interface_members` — модификатор доступа для членов интерфейса **не указывается**.

```csharp
// Правильно — без модификатора в интерфейсе:
public interface IUserRepository
{
    Task<bool> ExistsByEmailAsync(string email, CancellationToken ct = default);
}

// Неправильно — избыточный public:
public interface IUserRepository
{
    public Task<bool> ExistsByEmailAsync(string email, CancellationToken ct = default);
}
```

## 6. Квалификация this

Не использовать `this.` — подчёркивание `_` в именах приватных полей делает обращение однозначным:

```csharp
// Правильно:
_repository.Add(entity);

// Неправильно:
this._repository.Add(entity);
```

## 7. Организация using

`System.*` всегда первыми, без разделения пустыми строками:

```csharp
using System;
using System.Collections.Generic;
using GastronomePlatform.Common.Domain.Results;
using MediatR;
```

## 8. Паттерн-матчинг

Использовать современный паттерн-матчинг вместо старых конструкций:

```csharp
// Правильно:
if (obj is DishDto dish)
{
    Use(dish);
}

if (error is not null)
{
    Handle(error);
}

// Неправильно:
var dish = obj as DishDto;
if (dish != null) { ... }

if (error != null) { ... }
```

## 9. Упрощения кода

```csharp
// Null propagation:
var name = user?.Profile?.DisplayName;

// Null coalescing:
var name = userName ?? "Guest";

// Throw expression:
_repository = repository ?? throw new ArgumentNullException(nameof(repository));

// Inline variable declaration:
if (int.TryParse(input, out var result)) { ... }
```

## 10. Суффикс Async

Все асинхронные методы должны заканчиваться на `Async`:

```csharp
public async Task<Result<DishDto>> GetDishAsync(Guid id) { ... }
public async Task DeleteOrderAsync(Guid orderId) { ... }
```

## 11. Временные метки — DateTimeOffset

**Во всём проекте используется `DateTimeOffset` вместо `DateTime`** для всех полей хранящих момент времени (`CreatedAt`, `ExpiresAt`, `RevokedAt`, `OccurredOn` и т.д.).

`DateTimeOffset` всегда несёт смещение вместе со значением — невозможно случайно смешать UTC и Local. В PostgreSQL соответствует типу `timestamp with time zone` (`timestamptz`), который хранит значение в UTC.

```csharp
// Правильно:
public DateTimeOffset CreatedAt { get; set; }
public DateTimeOffset? RevokedAt { get; set; }

// Неправильно:
public DateTime CreatedAt { get; set; }
```

> **Исключение:** библиотека `System.IdentityModel.Tokens.Jwt` принимает `DateTime` в параметре `expires` — это вынужденное использование `DateTime.UtcNow` только в `JwtService`.

## 12. Уровни серьёзности в .editorconfig

| Уровень | Правила |
|---------|---------|
| **warning** | Неиспользуемые using, поля, переменные; именование; this; nullable |
| **suggestion** | var стиль, expression body, target-typed new, XML-документация |
| **none** | Правила, не применимые на текущем этапе |


## 13. Структура файла C# (#region)

Регионы группируют членов класса по смыслу. Порядок строго фиксированный — «читать как книгу»:

| № | Регион | Что содержит | Применяется |
|---|--------|-------------|------------|
| 1 | `#region Limits` | `public const` лимиты длины полей и числовых диапазонов сущности (`MIN_/MAX_*`) | Entity, AggregateRoot — когда есть ≥1 пользовательское поле с ограничением |
| 2 | `#region Properties` | Все `public` и `protected` свойства | Entity, AggregateRoot, ValueObject, Settings |
| 3 | `#region Constructors` | EF Core конструктор → параметрический | Entity, AggregateRoot, ValueObject |
| 4 | `#region Factory Methods` | `public static Create(...)` и аналоги | Entity, AggregateRoot, Error, Result |
| 5 | `#region Update Methods` | Публичные методы изменения состояния | Entity, AggregateRoot |
| 6 | `#region Domain Methods` | Бизнес-логика не связанная с обновлением полей | Entity, AggregateRoot с правилами |
| 7 | `#region Equality Members` | `Equals`, `GetHashCode`, операторы | Только в `Entity<TId>` |

**Специализированные регионы** (после стандартных, только в конкретных классах):

| Регион | Где используется |
|--------|----------------|
| `#region Auth Mirror Methods` | `UserProfile` — методы синхронизации зеркальных данных из Auth |
| `#region Operators` | `Entity<TId>` — операторы `==` и `!=` |
| `#region Existence Checks` | Интерфейсы с группой проверок (например `IAuthUserService`) |
| `#region Credential Changes` | Интерфейсы с группой изменений учётных данных |
| `#region Request Models` | Контроллеры — вложенные Request record'ы |
| `#region GET Endpoints` | Контроллеры — GET методы |
| `#region PUT Endpoints` | Контроллеры — PUT методы |
| `#region POST Endpoints` | Контроллеры — POST методы |

**Правила применения:**
- Регион создаётся если в нём **более одного** члена — одиночный метод не требует региона
- Если класс маленький (до 5 членов) — регионы не нужны (`AssemblyReference`, простые DTO)
- `async` **не выделяется** в отдельный регион — это деталь реализации, не смысловая группа

## 14. Валидация через FluentValidation + MediatR Pipeline Behavior

Валидация реализуется через `IPipelineBehavior<TRequest, TResponse>` — перехватчик который запускается автоматически **до** вызова любого Handler'а. Не нужно вызывать валидацию вручную.

**Цепочка вызовов:**
```
HTTP Request
    ↓
Controller (маппинг Request → Command)
    ↓
MediatR Pipeline
    ├── ValidationBehavior         ← перехватывает ВСЕ команды и запросы
    │   ├── если валидатор не найден → пропускает, идёт дальше
    │   ├── если валидация прошла → идёт дальше
    │   └── если ошибки → Result.Failure(ErrorType.Validation), Handler НЕ вызывается
    ↓
CommandHandler / QueryHandler
    ↓
HTTP Response: 204 / 200 / 400 / 404
```

**Что нужно реализовать (после модуля Users):**

1. `Common.Application/Behaviors/ValidationBehavior.cs` — реализует `IPipelineBehavior<TRequest, TResponse>`
2. Валидаторы в каждом модуле (`Application` слой), рядом с командой:
```
Commands/UpdatePersonalInfo/
    ├── UpdatePersonalInfoCommand.cs
    ├── UpdatePersonalInfoCommandHandler.cs
    └── UpdatePersonalInfoCommandValidator.cs   ← здесь
```
3. Регистрация в DI — `AddValidatorsFromAssembly()` в каждом `Add{ModuleName}Module()`

**Пример валидатора:**
```csharp
public sealed class UpdatePersonalInfoCommandValidator
    : AbstractValidator<UpdatePersonalInfoCommand>
{
    public UpdatePersonalInfoCommandValidator()
    {
        RuleFor(x => x.UserId).NotEmpty();
        RuleFor(x => x.FirstName)
            .MaximumLength(UserProfile.MAX_FIRST_NAME_LENGTH)
            .When(x => x.FirstName is not null);
        RuleFor(x => x.LastName)
            .MaximumLength(UserProfile.MAX_LAST_NAME_LENGTH)
            .When(x => x.LastName is not null);
        RuleFor(x => x.Bio)
            .MaximumLength(UserProfile.MAX_BIO_LENGTH)
            .When(x => x.Bio is not null);
    }
}
```

> Лимиты длины (`MAX_FIRST_NAME_LENGTH` и т.п.) объявлены в Domain — единый источник правды. См. раздел **«15. Размещение констант лимитов (Domain)»**.

**NuGet пакеты:**
- `FluentValidation` — в каждый `*.Application` проект
- `FluentValidation.DependencyInjectionExtensions` — в каждый `*.Infrastructure` проект

**Три уровня валидации:**
- **Controller/Pipeline** — длина строк, обязательность, формат (FluentValidation)
- **Domain** — бизнес-инварианты в методах сущности
- **БД** — ограничения схемы как последняя линия защиты от багов

> ⚠️ **Известное расхождение формата:** ошибки FluentValidation (400) сериализуют объект `Error` напрямую (`{"code": "VALIDATION.ERROR", "message": "...", "type": 1}`), тогда как остальные ошибки используют Problem Details (RFC 7807). `type: 1` — числовое значение `ErrorType.Validation` enum. Для дипломного проекта приемлемо. Улучшение: добавить маппинг `Error → ProblemDetails` в `MapError` или `GlobalExceptionHandlingMiddleware`.

## 15. Размещение констант лимитов (Domain)

Лимиты длины полей (`MAX_NAME_LENGTH`, `MIN_DESCRIPTION_LENGTH` и т.п.) и числовые диапазоны (`MIN_TEMPERATURE_CELSIUS`, `MAX_TIMER_MINUTES`) хранятся в Domain как `public const`. Application-валидаторы и Infrastructure (например, EF Core Configurations) ссылаются на эти константы — единый источник правды на весь проект.

### Правило размещения

| Где живёт константа | Когда применяется |
|---|---|
| **Внутри entity** в `#region Limits` (первый регион) | Константа описывает свойство этой entity. Стандартный случай. |
| **В `Domain/Constants/<Name>.cs`** как `public static class` | Константа описывает домен в целом, либо у модуля нет подходящей entity. |
| **В `Common.Domain.Constants/`** | Константа общая для всех модулей. |
| **В `*Options` (IOptions&lt;T&gt;)** через DI | Значение должно настраиваться через `appsettings.json` без перекомпиляции. |
| **Локально в Validator/Query как `private const`** | UX-параметр API (например, `MAX_PAGE_SIZE` пагинации), не доменное правило. |

### Примеры

**Внутри entity — стандартный случай:**

```csharp
public sealed class Dish : AggregateRoot<Guid>
{
    #region Limits

    /// <summary>Минимальная длина <see cref="Name"/>.</summary>
    public const int MIN_NAME_LENGTH = 3;

    /// <summary>Максимальная длина <see cref="Name"/>.</summary>
    public const int MAX_NAME_LENGTH = 200;

    /// <summary>Максимальная длина <see cref="ShortDescription"/>.</summary>
    public const int MAX_SHORT_DESCRIPTION_LENGTH = 500;

    #endregion

    #region Properties

    public string Name { get; private set; } = string.Empty;
    public string? ShortDescription { get; private set; }

    #endregion
}
```

**В `Domain/Constants/` — когда у модуля нет entity для этого поля:**

```csharp
// Auth.Domain/Constants/AuthLimits.cs
namespace GastronomePlatform.Modules.Auth.Domain.Constants
{
    public static class AuthLimits
    {
        public const int MAX_EMAIL_LENGTH = 256;
        public const int MIN_USER_NAME_LENGTH = 3;
        public const int MAX_USER_NAME_LENGTH = 100;
        public const int MIN_PASSWORD_LENGTH = 8;
        public const int MAX_PASSWORD_LENGTH = 100;
        public const int MAX_PHONE_LENGTH = 50;
    }
}
```

У Auth Domain нет entity для пользователя (`ApplicationUser` живёт в Infrastructure / Identity), поэтому константы вынесены в отдельный класс. Аналогично — `Media.Domain.Constants.MediaEntityTypes`: константы описывают домен в целом, а не свойство одной entity.

### Использование из Application-валидатора

```csharp
RuleFor(x => x.Name)
    .NotEmpty().WithMessage("Название блюда обязательно.")
    .MinimumLength(Dish.MIN_NAME_LENGTH)
        .WithMessage($"Название блюда должно содержать минимум {Dish.MIN_NAME_LENGTH} символа.")
    .MaximumLength(Dish.MAX_NAME_LENGTH)
        .WithMessage($"Название блюда не должно превышать {Dish.MAX_NAME_LENGTH} символов.");
```

При изменении лимита достаточно поправить одно место в Domain — все валидаторы автоматически согласуются.

### Зеркальные константы между модулями

Если одно и то же поле имеет своё представление в нескольких модулях (например, `Email` в Auth и в `UserProfile` Users), каждая доменная область держит свой `public const` с одинаковым значением. Дублирование значения — допустимо: у каждой доменной области свой источник правды, а изоляция модулей важнее DRY на двух числах.

### Соглашение по именам

UPPER_CASE — по `.editorconfig` для `const` полей.

| Тип значения | Шаблон | Пример |
|---|---|---|
| Длина строки | `MIN_<FIELD>_LENGTH`, `MAX_<FIELD>_LENGTH` | `MAX_DESCRIPTION_LENGTH` |
| Диапазон числа | `MIN_<FIELD>`, `MAX_<FIELD>` | `MIN_TEMPERATURE_CELSIUS` |
| Лимит количества | `MIN_<FIELD>`, `MAX_<FIELD>` | `MAX_CATEGORIES`, `MAX_TAGS` |

### Что НЕ выносить в Domain

- **Размер загружаемого файла, дефолтные значения пагинации, параметры внешних сервисов** — динамическая конфигурация, живёт в `*Options` и читается через `IOptions<T>`.
- **Локальные UX-пределы валидаторов** (например, верхняя граница `pageSize = 25` в `GetMyDraftsQueryValidator`) — `private const` внутри Validator. Не доменное правило.
- **Регулярные выражения для форматов** (regex для пароля, телефона и т.п.) — пока остаются в валидаторе как `Matches(@"...")`. Если переиспользуются — выносить в `Common.Application/Validation/` как именованные хелперы.

---

# Инструкция по добавлению нового модуля

> **Статус:** Создана при реализации модуля **Auth** (Этап 1). Является эталоном для всех последующих модулей.

## 1. Структура модуля

Каждый модуль состоит из **трёх `.csproj` проектов** и папки контроллеров в WebAPI.

```
src/Modules/{ModuleName}/
│
├── GastronomePlatform.Modules.{ModuleName}.Domain/
│   ├── Entities/
│   │   └── {Entity}.cs
│   ├── ValueObjects/
│   │   └── {ValueObject}.cs
│   ├── Events/
│   │   └── {ModuleName}Events.cs         # доменные события (→ IDomainEvent)
│   ├── Errors/
│   │   └── {ModuleName}Errors.cs         # статические Error-константы модуля
│   ├── Repositories/
│   │   └── I{Entity}Repository.cs        # интерфейс репозитория (в Domain!)
│   └── AssemblyReference.cs
│
├── GastronomePlatform.Modules.{ModuleName}.Application/
│   ├── Abstractions/
│   │   └── I{Service}.cs                 # интерфейсы сервисов модуля (JWT, Email и т.д.)
│   ├── Commands/
│   │   └── {UseCase}/
│   │       ├── {UseCase}Command.cs
│   │       └── {UseCase}CommandHandler.cs
│   ├── Queries/
│   │   └── {UseCase}/
│   │       ├── {UseCase}Query.cs
│   │       └── {UseCase}QueryHandler.cs
│   ├── DTOs/
│   │   └── {ModuleName}Dto.cs
│   ├── EventHandlers/                    # только если модуль подписан на события других модулей
│   │   └── {EventName}Handler.cs         # именование: {EventName}Handler, не EventHandler
│   └── AssemblyReference.cs
│
└── GastronomePlatform.Modules.{ModuleName}.Infrastructure/
    ├── Persistence/
    │   ├── {ModuleName}DbContext.cs       # отдельный DbContext модуля
    │   ├── Configurations/                # IEntityTypeConfiguration<T>
    │   │   └── {Entity}Configuration.cs
    │   └── Migrations/                    # EF Core migrations (auto-generated)
    ├── Repositories/
    │   └── {Entity}Repository.cs          # реализация интерфейса из Domain
    └── Extensions/
        └── ServiceCollectionExtensions.cs # Add{ModuleName}Module()

# В WebAPI:
src/GastronomePlatform.WebAPI/
└── Controllers/
    └── {ModuleName}/
        └── {ModuleName}Controller.cs
```

### Разделение Abstractions и Repositories

| Папка | Что хранится | Пример |
|-------|-------------|--------|
| `Domain/Repositories/` | Интерфейсы доступа к данным | `IRefreshTokenRepository` |
| `Application/Abstractions/` | Интерфейсы сервисов | `IJwtService`, `IEmailService` |

## 2. Зависимости между проектами

```
{ModuleName}.Domain         → Common.Domain
{ModuleName}.Application    → {ModuleName}.Domain
                            → Common.Application
{ModuleName}.Infrastructure → {ModuleName}.Application
                            → Common.Infrastructure
WebAPI                      → {ModuleName}.Infrastructure
```

**Запрещено:** Domain → Application, Domain → Infrastructure, Application → Infrastructure.

### Межмодульные зависимости

Модули общаются двумя способами, и выбор между ними не произвольный.

**Событиями (асинхронно)** — когда модуль-источник не должен знать о потребителе. Домен поднимает событие, подписчик в другом модуле на него реагирует. Так работает выдача роли при активации подписки: Subscriptions не знает, что кто-то следит за активациями.

**Прямым вызовом (синхронно)** — когда потребителю нужен ответ здесь и сейчас, чтобы принять решение. Так работает проверка доступа: обработчику в Dishes нужно знать *до* формирования ответа, есть ли у пользователя нужный грант.

Для синхронного вызова контракт размещается в **Domain модуля-провайдера**, а потребитель ссылается на этот Domain:

```
{Consumer}.Application → {Provider}.Domain     ← разрешено для межмодульных контрактов
```

Действующие примеры:

| Ребро | Контракт | Зачем |
|-------|----------|-------|
| `Users.Application → Auth.Domain` | `IAuthUserService` | Управление учётной записью и ролями |
| `Dishes.Application → Subscriptions.Domain` | `ISubscriptionAccessService` | Проверка гранта подписки (POL-004) |

**Почему контракт в Domain, а не в Application провайдера.** Ссылка на `{Provider}.Application` притянула бы весь его прикладной слой — команды, запросы, валидаторы — и превратила бы внутренние типы провайдера в его публичную поверхность. Domain-контракт содержит только интерфейс и типы, которыми обмениваются модули. Реализация при этом остаётся в Application провайдера и подключается через DI, поэтому потребитель видит интерфейс, но не реализацию.

**Что это даёт при переходе к микросервисам.** Интерфейс заменяется на HTTP- или gRPC-клиент, код модулей-потребителей не меняется. Именно ради этого контракт держат узким: чем меньше в нём типов, тем дешевле замена.

**Чего делать нельзя:**

- ссылаться на `{Provider}.Application` или `{Provider}.Infrastructure`;
- обращаться к `DbContext` чужого модуля;
- ставить FK-constraint в БД на таблицу чужой схемы (кросс-модульные ссылки хранятся по идентификатору, целостность проверяется в Application).

## 3. Пошаговое создание модуля

### Шаг 1 — Создать три проекта в Visual Studio

В папке `src/Modules/{ModuleName}/` создать три **Class Library (.NET 8)**:

- `GastronomePlatform.Modules.{ModuleName}.Domain`
- `GastronomePlatform.Modules.{ModuleName}.Application`
- `GastronomePlatform.Modules.{ModuleName}.Infrastructure`

> ⚠️ **Важно:** после создания каждого проекта Visual Studio автоматически добавляет в `.csproj` блок:
> ```xml
> <PropertyGroup>
>   <TargetFramework>net8.0</TargetFramework>
>   <ImplicitUsings>enable</ImplicitUsings>
>   <Nullable>enable</Nullable>
> </PropertyGroup>
> ```
> Этот блок нужно **удалить вручную** — все эти свойства уже унаследованы из `Directory.Build.props` в корне репозитория.

### Шаг 2 — Проставить ссылки между проектами

Через UI Visual Studio или вручную в `.csproj` согласно графу из п. 2. Пример итогового вида:

```xml
<!-- {ModuleName}.Domain.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\..\..\Common\GastronomePlatform.Common.Domain\GastronomePlatform.Common.Domain.csproj" />
  </ItemGroup>
</Project>

<!-- {ModuleName}.Application.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\GastronomePlatform.Modules.{ModuleName}.Domain\GastronomePlatform.Modules.{ModuleName}.Domain.csproj" />
    <ProjectReference Include="..\..\..\Common\GastronomePlatform.Common.Application\GastronomePlatform.Common.Application.csproj" />
  </ItemGroup>
</Project>

<!-- {ModuleName}.Infrastructure.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\GastronomePlatform.Modules.{ModuleName}.Application\GastronomePlatform.Modules.{ModuleName}.Application.csproj" />
    <ProjectReference Include="..\..\..\Common\GastronomePlatform.Common.Infrastructure\GastronomePlatform.Common.Infrastructure.csproj" />
  </ItemGroup>
</Project>
```

### Шаг 3 — Создать AssemblyReference.cs

Создаётся в **Domain** и **Application**. В Infrastructure **не нужен** — MediatR её не сканирует.

```csharp
// {ModuleName}.Domain/AssemblyReference.cs
namespace GastronomePlatform.Modules.{ModuleName}.Domain
{
    /// <summary>
    /// Маркерный класс для ссылки на сборку {ModuleName}.Domain.
    /// Используется при регистрации MediatR domain event handlers.
    /// </summary>
    public static class AssemblyReference { }
}
```

```csharp
// {ModuleName}.Application/AssemblyReference.cs
namespace GastronomePlatform.Modules.{ModuleName}.Application
{
    /// <summary>
    /// Маркерный класс для ссылки на сборку {ModuleName}.Application.
    /// Используется при регистрации MediatR command/query handlers.
    /// </summary>
    public static class AssemblyReference { }
}
```

### Шаг 4 — Создать {ModuleName}Errors.cs в Domain

```csharp
// {ModuleName}.Domain/Errors/{ModuleName}Errors.cs
using GastronomePlatform.Common.Domain.Results;

namespace GastronomePlatform.Modules.{ModuleName}.Domain.Errors
{
    /// <summary>
    /// Доменные ошибки модуля {ModuleName}.
    /// </summary>
    public static class {ModuleName}Errors
    {
        public static readonly Error NotFound =
            Error.NotFound("{MODULE}.NOT_FOUND", "Ресурс не найден.");

        public static readonly Error AlreadyExists =
            Error.Conflict("{MODULE}.ALREADY_EXISTS", "Ресурс уже существует.");
    }
}
```

Формат кода ошибки: `МОДУЛЬ.ЧТО_СЛУЧИЛОСЬ` — всегда UPPER_CASE, без пробелов. Таблица префиксов — см. п. 4.

### Шаг 5 — Создать ServiceCollectionExtensions.cs в Infrastructure

```csharp
// {ModuleName}.Infrastructure/Extensions/ServiceCollectionExtensions.cs
using FluentValidation;
using GastronomePlatform.Modules.{ModuleName}.Infrastructure.Persistence;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace GastronomePlatform.Modules.{ModuleName}.Infrastructure.Extensions
{
    /// <summary>
    /// Расширение для регистрации модуля {ModuleName} в DI-контейнере.
    /// Вызывается один раз из WebAPI/Program.cs.
    /// </summary>
    public static class ServiceCollectionExtensions
    {
        /// <summary>
        /// Регистрирует все зависимости модуля {ModuleName}.
        /// </summary>
        public static IServiceCollection Add{ModuleName}Module(
            this IServiceCollection services,
            IConfiguration configuration)
        {
            // MediatR: сканирует Application-сборку — там лежат command/query/event handlers.
            services.AddMediatR(cfg =>
                cfg.RegisterServicesFromAssembly(
                    typeof(GastronomePlatform.Modules.{ModuleName}.Application.AssemblyReference).Assembly));

            // FluentValidation: валидаторы лежат рядом с командами в Application.
            services.AddValidatorsFromAssembly(
                typeof(GastronomePlatform.Modules.{ModuleName}.Application.AssemblyReference).Assembly);

            // DbContext: схема для модуля задана в OnModelCreating через HasDefaultSchema.
            services.AddDbContext<{ModuleName}DbContext>(options =>
                options.UseNpgsql(configuration.GetConnectionString("Database")));

            // Repositories: добавлять по мере появления сущностей:
            // services.AddScoped<I{Entity}Repository, {Entity}Repository>();

            // Специфичные сервисы модуля — по необходимости.

            return services;
        }
    }
}
```

> ⚠️ **Правило:** MediatR handlers модуля регистрируются **здесь**, а не в `Program.cs`. `Program.cs` только вызывает `Add{ModuleName}Module()`.

### Шаг 6 — Подключить NuGet-пакеты, создать DbContext и DbContextFactory

Шаг состоит из трёх под-задач: пакеты → DbContext → DbContextFactory.

#### 6.1. Добавить NuGet-пакеты в `{ModuleName}.Infrastructure.csproj`

```xml
<ItemGroup>
  <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.11" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.25">
    <PrivateAssets>all</PrivateAssets>
    <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
  </PackageReference>
</ItemGroup>
```

`Microsoft.EntityFrameworkCore` явно не подключаем — приходит транзитивно через `Npgsql.EntityFrameworkCore.PostgreSQL`.

`Microsoft.EntityFrameworkCore.Design` с `<PrivateAssets>all</PrivateAssets>` — нужен только для `dotnet ef` CLI (design-time). Дальше не пробрасывается.

> ⚠️ **Важно:** `Microsoft.EntityFrameworkCore.Design` должен быть и в `WebAPI.csproj` тоже (с теми же атрибутами `<PrivateAssets>all</PrivateAssets>`) — это требование `dotnet ef` CLI для startup-проекта.

Если ставишь через VS UI (Manage NuGet Packages), `<PrivateAssets>` и `<IncludeAssets>` для Design-пакета добавляются автоматически — он помечен как `developmentDependency`. После установки **проверь, что эти атрибуты появились в `.csproj`**.

#### 6.2. Создать `{ModuleName}DbContext.cs`

```csharp
// {ModuleName}.Infrastructure/Persistence/{ModuleName}DbContext.cs
using GastronomePlatform.Modules.{ModuleName}.Domain.Entities;
using Microsoft.EntityFrameworkCore;

namespace GastronomePlatform.Modules.{ModuleName}.Infrastructure.Persistence
{
    /// <summary>
    /// DbContext модуля {ModuleName}.
    /// Работает со схемой <c>{modulename}</c> базы данных PostgreSQL.
    /// </summary>
    public sealed class {ModuleName}DbContext : DbContext
    {
        // DbSet-ы добавляются по мере появления сущностей:
        // public DbSet<{Entity}> {Entities} => Set<{Entity}>();

        public {ModuleName}DbContext(DbContextOptions<{ModuleName}DbContext> options)
            : base(options) { }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.ApplyConfigurationsFromAssembly(typeof({ModuleName}DbContext).Assembly);
            modelBuilder.HasDefaultSchema("{modulename}");
        }
    }
}
```

`ApplyConfigurationsFromAssembly` автоматически найдёт все `IEntityTypeConfiguration<T>` в Infrastructure-сборке. `HasDefaultSchema` определяет схему модуля в PostgreSQL.

#### 6.3. Создать `{ModuleName}DbContextFactory.cs`

Фабрика нужна для работы EF Core CLI инструментов (`dotnet ef migrations add`, `dotnet ef database update`). При запуске приложения **не используется** — только CLI.

```csharp
// {ModuleName}.Infrastructure/Persistence/{ModuleName}DbContextFactory.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;
using Microsoft.Extensions.Configuration;

namespace GastronomePlatform.Modules.{ModuleName}.Infrastructure.Persistence
{
    /// <summary>
    /// Фабрика DbContext для EF Core CLI (dotnet ef migrations, dotnet ef database update).
    /// При запуске приложения не используется — только для инструментов разработки.
    /// </summary>
    public sealed class {ModuleName}DbContextFactory : IDesignTimeDbContextFactory<{ModuleName}DbContext>
    {
        public {ModuleName}DbContext CreateDbContext(string[] args)
        {
            string basePath = Directory.GetCurrentDirectory();

            IConfigurationRoot configuration = new ConfigurationBuilder()
                .SetBasePath(basePath)
                .AddJsonFile("appsettings.json", optional: false)
                .AddJsonFile("appsettings.Development.json", optional: true)
                .AddEnvironmentVariables()
                .Build();

            string connectionString = configuration.GetConnectionString("Database")
                ?? throw new InvalidOperationException(
                    "Строка подключения 'Database' не найдена. " +
                    "Проверьте appsettings.Development.json в проекте WebAPI.");

            DbContextOptionsBuilder<{ModuleName}DbContext> optionsBuilder = new();
            optionsBuilder.UseNpgsql(connectionString);

            return new {ModuleName}DbContext(optionsBuilder.Options);
        }
    }
}
```

### Шаг 7 — Создать контроллер в WebAPI

```csharp
// WebAPI/Controllers/{ModuleName}/{ModuleName}Controller.cs
[ApiController]
[Route("api/{modulename}")]
public sealed class {ModuleName}Controller : ApiController
{
    public {ModuleName}Controller(ISender sender) : base(sender) { }

    // Методы эндпоинтов...
}
```

Контроллер наследуется от `ApiController` (базовый класс в WebAPI) — получает `ISender` и `MapResult()` бесплатно.

### Шаг 8 — Подключить модуль в WebAPI/Program.cs

> ⚠️ **Важно:** перед добавлением вызова `Add{ModuleName}Module()` убедись что `WebAPI.csproj` содержит `<ProjectReference>` на `{ModuleName}.Infrastructure`. Без этого компилятор не найдёт метод расширения.

```csharp
// В секции регистрации модулей:
builder.Services.Add{ModuleName}Module(builder.Configuration);
```

### Шаг 9 — Создать и применить миграцию

Из корня репозитория. При наличии нескольких DbContext в solution — обязателен флаг `--context`:

```powershell
# Создать миграцию
dotnet ef migrations add Initial{ModuleName}Schema `
  --project src/Modules/{ModuleName}/GastronomePlatform.Modules.{ModuleName}.Infrastructure `
  --startup-project src/GastronomePlatform.WebAPI `
  --output-dir Persistence/Migrations `
  --context {ModuleName}DbContext        # обязательно при нескольких DbContext в solution

# Применить миграцию
dotnet ef database update `
  --project src/Modules/{ModuleName}/GastronomePlatform.Modules.{ModuleName}.Infrastructure `
  --startup-project src/GastronomePlatform.WebAPI `
  --context {ModuleName}DbContext        # обязательно при нескольких DbContext в solution
```

#### Известный артефакт: `HostAbortedException` в логах

EF Core 8+ при запуске `dotnet ef`-команд использует `IHostFactoryResolver`: запускает `Program.cs`, перехватывает событие `Build()`, забирает себе `IServiceProvider` и бросает `HostAbortedException`, чтобы остановить дальнейший запуск приложения. EF этот exception сам ловит, но если в `Program.cs` стоит `try-catch (Exception ex)` вокруг bootstrap (например, для Serilog) — он перехватит первым и залогирует как `Fatal`.

**Симптом:** в выводе команды появляется `[FTL] Приложение завершилось с ошибкой при старте` со стеком `HostAbortedException`. Миграция при этом **успешно создаётся/применяется** — это ложный лог.

**Фикс:** добавить exception filter в catch-блок `Program.cs`:

```csharp
catch (Exception ex) when (ex is not Microsoft.Extensions.Hosting.HostAbortedException)
{
    Log.Fatal(ex, "Приложение завершилось с ошибкой при старте");
}
```

#### Известный артефакт: `IDE0005` на `using System;` в файлах миграций

При связке `<ImplicitUsings>enable</ImplicitUsings>` + `<EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>` + `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` из `Directory.Build.props` лишний `using System;`, который EF автоматически добавляет в миграции при использовании `Guid` или `DateTimeOffset`, ломает сборку с ошибкой `IDE0005: Директива using не нужна`.

**Фикс:** добавить в `.editorconfig` блок:

```ini
# Auto-generated EF Core migrations — отключить style-правила
[**/Migrations/*.cs]
generated_code = true
dotnet_diagnostic.IDE0005.severity = none
```

Помечает файлы в папках `Migrations` как сгенерированный код и подавляет IDE-правила. Достаточно сделать **один раз** — действует на все будущие миграции всех модулей.

#### Известный артефакт: пустая миграция, если в DbContext нет DbSet

Если на момент создания первой миграции в DbContext-е модуля нет ни одного `DbSet<T>` — EF сгенерирует **пустую миграцию** с пустыми `Up()` и `Down()`. Применение такой миграции **не создаст физическую схему** в PostgreSQL даже при `HasDefaultSchema("...")` — схема создаётся только при появлении первой таблицы.

Если нужна именно «пустая схема» (например, чтобы зарезервировать имя для последующих миграций), добавь руками в `Up()`:

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.EnsureSchema(name: "{modulename}");
}
```

`Down()` оставить пустым — каскадное удаление схемы рискованно и обычно не требуется при откате.

### Шаг 10 — Пересобрать solution

```powershell
dotnet build
```

Все проекты должны собраться без ошибок и предупреждений.

---

## 4. Правила именования ошибок

| Модуль | Префикс | Пример |
|--------|---------|--------|
| Auth | `AUTH.` | `AUTH.INVALID_CREDENTIALS` |
| Users | `USERS.` | `USERS.NOT_FOUND` |
| Dishes | `DISHES.` | `DISHES.NOT_FOUND` |
| Media | `MEDIA.` | `MEDIA.UPLOAD_FAILED` |
| Subscriptions | `SUBS.` | `SUBS.PLAN_NOT_FOUND` |
| Notifications | `NOTIFY.` | `NOTIFY.SEND_FAILED` |
| Social | `SOCIAL.` | `SOCIAL.COMMENT_NOT_FOUND` |
| Orders | `ORDERS.` | `ORDERS.INVALID_STATE` |

---

## 5. Что НЕ делать

- ❌ Не регистрировать MediatR-сборки модуля в `Program.cs` — только через `Add{ModuleName}Module()`
- ❌ Не создавать `AssemblyReference.cs` в Infrastructure — MediatR её не сканирует
- ❌ Не оставлять `<TargetFramework>` и другие общие свойства в `.csproj` после создания проекта
- ❌ Не ссылаться из Domain на Application или Infrastructure
- ❌ Не оставлять пустые теги XML-документации (`<returns></returns>`)
- ❌ Не указывать `public` у членов интерфейса — это избыточно и нарушает `.editorconfig`
- ❌ Не использовать `DateTime` для временных меток — только `DateTimeOffset`
- ❌ Не использовать init-свойства в record классах — только positional параметры (исключение: кастомные атрибуты на свойствах)

---

# Документация

В проекте есть две системы документации с разными ролями:

| Источник | Назначение | Аудитория |
|----------|-----------|-----------|
| **GitHub Wiki** | Высокоуровневые, относительно стабильные обзорные документы | Внешние читатели (комиссия по диплому, контрибьюторы) |
| **`docs/public/`** в репозитории | Рабочие технические артефакты, эволюционирующие вместе с кодом | Разработчики |

**Правило разграничения:** в Wiki — что и зачем (концепции, обзоры), в `docs/public/` — как именно (модели, контракты, конкретные сценарии).

## Где документировать новый модуль

При добавлении нового модуля (см. раздел «Инструкция по добавлению нового модуля» выше):

1. Создать `docs/public/modules/<name>/domain-model.md` — описание сущностей, полей, инвариантов, методов агрегата.
2. Создать `docs/public/modules/<name>/use-cases/README.md` — таблица всех UC модуля со ссылками на отдельные файлы.
3. Зафиксировать префикс модуля (3 буквы) в `docs/public/documentation-conventions.md` (раздел 4.1).
4. По мере реализации каждого UC — создавать отдельный файл `UC-<MOD>-<NNN>-<Name>.md` по шаблону `docs/public/DocTemplates/UseCase-template.md`.

## Полные соглашения

Структура папки `docs/public/`, правила именования файлов, форматы идентификаторов (UC, ADR, POL, EVT, BR), шаблоны документов — см. **`docs/public/documentation-conventions.md`** в репозитории проекта.

---

# Архитектурные решения (Этап 1)

## Константы ролей — PlatformRoles в Common.Domain

Константы ролей пользователей (`PlatformRoles`) размещены в `Common.Domain/Constants/` — не в модуле Auth.

**Обоснование:** роли используются во всех модулях где есть авторизация. Размещение в конкретном модуле создало бы зависимость других модулей от Auth.

**Путь эволюции при переходе к микросервисам:** каждый сервис определяет нужные ему роли **локально**. Это осознанное дублирование — сервисы независимы и могут по-разному эволюционировать. NuGet-пакет для внутреннего использования одной команды является избыточным: при изменении константы всё равно требуется обновление каждого сервиса, версионирование через NuGet не даёт реального преимущества.

```
Монолит сейчас:
Common.Domain/Constants/PlatformRoles.cs  ← единая точка

Микросервисы потом:
Auth Service:   private const string ROLE_ADMIN = "Admin";  ← локально
Orders Service: private const string ROLE_ADMIN = "Admin";  ← дублирование намеренное
```

## Очистка устаревших refresh-токенов

**Сейчас (Этап 1):** при каждом `Login` удаляются неактивные токены пользователя через `DeleteInactiveByUserIdAsync`. Просто, без дополнительной инфраструктуры.

**Этап 8 (продакшен):** добавить фоновую задачу через `IHostedService` которая периодически удаляет истёкшие и отозванные токены всех пользователей. Предотвращает накопление мусора при больших объёмах данных.

## Защита от брутфорса — двухуровневый подход

### Уровень 1 — Identity Lockout (реализован в Этапе 1)

Настроен в `AddAuthModule()` через `IdentityOptions`:

```csharp
options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
options.Lockout.MaxFailedAccessAttempts = 5;
options.Lockout.AllowedForNewUsers = true;
```

В `UserRepository.CheckPasswordAsync` реализовано:
- `_userManager.AccessFailedAsync(user)` при неверном пароле — увеличивает счётчик, при достижении `MaxFailedAccessAttempts = 5` Identity автоматически блокирует аккаунт на `DefaultLockoutTimeSpan = 15 минут`.
- `_userManager.ResetAccessFailedCountAsync(user)` при успешном входе — обнуляет счётчик, чтобы случайные ошибки набора не накапливались.

### Уровень 2 — HTTP Rate Limiting (планируется после Users)

ASP.NET Core Rate Limiting middleware ограничивает количество запросов к эндпоинту за период времени на уровне HTTP — до бизнес-логики. Пример: не более 5 попыток логина в минуту с одного IP.

Реализуется через `builder.Services.AddRateLimiter()` и атрибут `[EnableRateLimiting("policy")]` на контроллере. Будет добавлен после модуля Users.

## Решение — смена email, телефона и никнейма пользователя

**Выбран Вариант 2 — публичный контракт `IAuthUserService` в `Auth.Domain/Contracts/`.**

Email, телефон и никнейм хранятся в `auth.AspNetUsers` и используются как логин. При смене этих данных из Users необходима координация с Auth — проверка уникальности и фактическое изменение.

**Схема взаимодействия:**
```
Пользователь меняет email
    → ChangeEmailCommandHandler (Users)
    → IAuthUserService.ChangeEmailAsync() — проверка уникальности + изменение в Auth
    → если успех → profile.UpdateAuthMirrorData() — синхронизация в Users
    → SaveChangesAsync()
```

**Зависимость:** `Users.Domain → Auth.Domain` (только интерфейс, не реализация).

**При переходе Auth в микросервис:** `AuthUserService` (in-process) заменяется на `AuthHttpClient` — изменение только в `ServiceCollectionExtensions`, код Users не трогается. Подробнее — в `docs/_private/notes/notes_auth_intermodule_interaction.md`.

## UserProfile — архитектурные решения

### Одна таблица UserProfiles

NULL-поля в PostgreSQL хранятся через null bitmap и не занимают значительного места (~150-200 байт пустая запись). При 100 000 пользователей — ~20 МБ. Разделение на `UserProfile + UserProfileExtended` — при необходимости на Этапе 8.

### Entity vs AggregateRoot

Сейчас `UserProfile : Entity<Guid>` — доменных событий не требуется. На Этапе 5 при добавлении уведомлений и социальных функций — одна строка:
```csharp
// Этап 1:
public sealed class UserProfile : Entity<Guid>
// Этап 5:
public sealed class UserProfile : AggregateRoot<Guid>  // ← одна строка изменения
```

### Отложенные поля (добавить при необходимости)

**Этап 5 (Notifications + Social):**
- `UserSocialLinks` — отдельная таблица `users.UserSocialLinks` (Id, UserId, Network enum, Url)
- `FollowersCount`, `FollowingCount` — вычисляются из `users.UserFollowers`, не хранятся в профиле

**Этап 6 (Orders):**
- `BusinessProfile` — отдельная сущность (UserId, INN, BusinessName, LegalAddress, BankDetails). Только для ролей CHEF и RESTAURANT.

## Domain Events vs Integration Events

**Domain Event** — внутреннее событие монолита, передаётся через MediatR (in-process):
```csharp
// Auth.Domain/Events/UserRegisteredEvent.cs : IDomainEvent
// Обрабатывается внутри того же процесса через INotificationHandler<T>
```

**Integration Event** — публичный контракт между сервисами, передаётся через RabbitMQ:
```csharp
// Common.Domain/IntegrationEvents/UserRegisteredIntegrationEvent.cs
// Публикуется в RabbitMQ, подписчик — отдельный сервис
```

**Текущее состояние:** все межмодульные события — Domain Events, доставляются через MediatR in-process. Интеграционных событий через RabbitMQ пока нет.

| Событие | Источник | Подписчик | Действие |
|---------|----------|-----------|----------|
| `UserRegisteredEvent` | `Auth.Domain` | Users | Создание профиля пользователя |
| `SubscriptionActivatedEvent` | `Subscriptions.Domain` | Users | Повышение роли до `Premium` (только для `Base`-планов) |
| `SubscriptionExpiredEvent` | `Subscriptions.Domain` | — | Подписчиков пока нет; ожидается Notifications |

Зависимости `Users.Domain → Auth.Domain` и `Users.Application → Subscriptions.Domain` — допустимые исключения для монолита: подписчику нужен тип события, который объявлен в Domain источника.

**Важно:** событие описывает произошедший факт, а не задачу для конкретного подписчика. Поэтому фильтрация выполняется на стороне потребителя: `SubscriptionActivatedEvent` поднимается для подписок любого рода, а обработчик роли сам отбирает `Base`. Отсев в источнике лишил бы будущих подписчиков части событий.

**При выделении Auth в микросервис:**
1. Создать `UserRegisteredIntegrationEvent` в `Common.Domain/IntegrationEvents/`
2. Auth публикует IntegrationEvent в RabbitMQ
3. Users подписывается через RabbitMQ Consumer
4. Убрать `Users.Domain → Auth.Domain` зависимость
5. `UserRegisteredEventHandler` меняет тип события — логика не меняется

## Outbox Pattern — гарантия доставки событий

**Проблема:** Auth и Users используют разные DbContext. При падении `UserRegisteredEventHandler` — запись в `auth.AspNetUsers` уже создана, профиль в `users.UserProfiles` — нет.

**Текущее решение (Этап 1):** принимаем риск — единая БД, вероятность минимальна. Idempotency в `UserRegisteredEventHandler` защищает от дублей.

**Правильное решение (Этап 8):** Outbox Pattern — событие сохраняется в `auth.OutboxMessages` в той же транзакции что и `auth.AspNetUsers`. Фоновый `IHostedService` читает и публикует события. Библиотеки: MassTransit Outbox, Wolverine.

## Record классы — стиль positional параметров

Все record классы (события, команды, запросы, DTO) используют **positional параметры**:
```csharp
// Правильно — positional record:
public sealed record UserRegisteredEvent(
    Guid UserId,
    string Email,
    string UserName,
    string? PhoneNumber) : IDomainEvent
{
    public Guid EventId { get; } = Guid.NewGuid();    // не входные данные — отдельно
    public DateTimeOffset OccurredOn { get; } = DateTimeOffset.UtcNow;
}

// Неправильно — init-свойства (избегать):
public sealed record UserRegisteredEvent : IDomainEvent
{
    public Guid UserId { get; init; }
    public string Email { get; init; } = string.Empty;  // многословно
}
```

`init`-свойства допустимы только при наличии кастомных атрибутов на свойствах.

**Рефакторинг:** `Auth.Domain/Events/UserRegisteredEvent.cs` и `Auth.Domain/Entities/AuthUserInfo.cs` написаны в старом стиле. Привести к positional record отдельным коммитом `style/refactor-record-style` после Этапа 1.

---

## Repository-реализации создаются лениво

Интерфейсы репозиториев объявляются в `{Module}.Domain/Repositories/` сразу при создании сущности — они часть контракта Domain-слоя и нужны для проектирования. Реализации в `{Module}.Infrastructure/Repositories/` **не создаются превентивно** — они добавляются только в момент, когда появляется первый use case (Command/Query Handler), который их использует. Это защищает от накопления «мёртвого» кода в Infrastructure на этапе, когда Application-слой ещё пуст, и держит инфраструктурный код в актуальном соответствии с реальными сценариями. При этом на каждом интерфейсе присутствует `Task SaveChangesAsync(CancellationToken)` для единообразия — даже если репозиторий на текущем этапе read-only, будущие admin-команды не потребуют переделки контракта.

---

## Unit-тесты модуля Dishes — техдолг

В отличие от `Common`, `Auth` и `Users`, для которых поддерживается unit-покрытие (28 тест-файлов, ~240 тестов к концу Этапа 2), модули **Dishes и Media сознательно оставлены без unit-тестов на Этапе 2**. Причина — приоритеты ВКР: время направлено на функциональную полноту (16 таблиц модели Dishes + модуль Media), а не на покрытие. Это осознанный технический долг, а не небрежность; при появлении времени его следует закрыть, начиная с тестов Domain-инвариантов агрегата `Dish` (правила публикации, статусные переходы) и тестов CHECK-constraints через integration-тесты EF Core.

---

# Версионирование и релизы

Проект использует **единую версию на всё решение** (SemVer `MAJOR.MINOR.PATCH`): модульный монолит собирается в один образ и деплоится как одно целое, поэтому раздельные версии модулей не имеют смысла до выделения модулей в самостоятельные сервисы.

## Правила

| Компонент | Когда увеличивать |
|---|---|
| `MAJOR` | Ломающие изменения публичного API или архитектуры |
| `MINOR` | Новый функционал: новый use case, новая страница, новый модуль |
| `PATCH` | Исправления ошибок, косметика, обновления зависимостей |

## Точки правды

- **`Directory.Build.props` → `<Version>`** — единственное место, где меняется номер; его наследуют все csproj решения.
- **`src/GastronomePlatform.Web/package.json` → `version`** — синхронизируется вручную с версией решения при релизе (SPA релизится в том же образе).
- **Git-тег `vX.Y.Z`** ставится на релизный коммит (то, что развёрнуто на прод). История релизов — история тегов.
- **`GET /api/version`** — анонимный эндпоинт, возвращает версию развёрнутой сборки: всегда видно, что именно крутится на сервере.

## Процесс релиза

1. Поднять `<Version>` в `Directory.Build.props` и `version` в `package.json`.
2. Обновить страницу [[07_Версии-проекта]] (что вошло в релиз).
3. Коммит + тег: `git tag vX.Y.Z && git push --tags`.
4. Деплой на сервере: `git pull && docker compose -f docker-compose.prod.yml up -d --build api`.
5. Проверка: `GET /api/version` возвращает новый номер.

---

## Связанные страницы
- [[13_Структура-проекта]] — Организация кодовой базы
- [[04_Тестирование]] — Стратегия тестирования
- [[10_API-документация]] — Стандарты API
- `docs/public/documentation-conventions.md` (в репозитории) — Полные соглашения по работе с документацией

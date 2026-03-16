- **Цель:** Установить стандарты кода и процессы для команды (даже если она состоит из одного человека).

- **Содержание:** Правила именования веток (**Git Flow**), формат коммитов (**Conventional Commits**), стиль кода C# (соглашения, `.editorconfig`), процесс код-ревью (если будет), инструкции по добавлению нового модуля или события.

- **Статус:** Актуально. Стиль кода кодифицирован в `.editorconfig`.

---

# Branching Strategy (стратегия ветвления)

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

Данные правила будут описаны при переходе к работе с ветками (Этап 1).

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
private static async Task<Result> ExecuteAsync();
protected internal override void OnCreated();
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

## 11. Уровни серьёзности в .editorconfig

| Уровень | Правила |
|---------|---------|
| **warning** | Неиспользуемые using, поля, переменные; именование; this; nullable |
| **suggestion** | var стиль, expression body, target-typed new, XML-документация |
| **none** | Правила, не применимые на текущем этапе |

---

# Инструкция по добавлению нового модуля

Будет создана при реализации первого модуля Auth (Этап 1) и станет шаблоном для всех последующих модулей.

---

## Связанные страницы
- [[13_Структура-проекта]] — Организация кодовой базы
- [[04_Тестирование]] — Стратегия тестирования
- [[10_API-документация]] — Стандарты API

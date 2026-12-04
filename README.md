# BookLibrary

Учебный проект: веб-API для управления библиотекой книг + простой веб-клиент на HTML/CSS/JS.

## Стек

- ASP.NET Core 9 (minimal APIs)
- Entity Framework Core + SQL Server
- Swashbuckle.AspNetCore 10.2.3 — генерация OpenAPI-документации и Swagger UI
- xUnit — модульные тесты репозитория
- Статический веб-клиент (`wwwroot`: `index.html`, `style.css`, `app.js`)

## Структура решения

```
BookLibrary/
├── BookLibrary.Api/        # веб-API + веб-клиент (wwwroot)
├── BookLibrary.Tests/      # тесты репозитория (xUnit)
└── BookTracker/            # отдельный консольный клиент на ADO.NET (WIP)
```

## Быстрый старт

**Требования:** .NET SDK 9+, запущенный SQL Server (порт 1433).

1. Проверь строку подключения в `BookLibrary.Api/appsettings.json`:

   ```
   Server=localhost,1433;Database=library2;User Id=<логин>;Password=<пароль>;Encrypt=False;TrustServerCertificate=True
   ```

   Параметры `Encrypt=False; TrustServerCertificate=True` обязательны для локального SQL Server при использовании драйвера `Microsoft.Data.SqlClient`.

2. Запуск:

   ```powershell
   dotnet run --project BookLibrary.Api
   ```

3. Открой в браузере:
   - веб-клиент: <http://localhost:5255>
   - Swagger UI: <http://localhost:5255/swagger>
   - OpenAPI JSON: <http://localhost:5255/swagger/v1/swagger.json>

Порт берётся из `Properties/launchSettings.json` и применяется только при запуске через `dotnet run` / Visual Studio.

## API

| Метод | Маршрут | Описание |
|-------|---------|----------|
| GET | `/api/books` | Список всех книг |
| POST | `/api/books` | Добавить книгу |
| PUT | `/api/books/{id}` | Обновить книгу |
| DELETE | `/api/books/{id}` | Удалить книгу |
| GET | `/api/readers` | Список читателей |
| GET | `/api/loans` | Список выдач книг |
| POST | `/api/loans` | Выдать книгу читателю |
| GET | `/api/loans/active` | Текущие (невозвращённые) выдачи |
| POST | `/api/loans/{loanId:int}/return` | Вернуть книгу (закрыть выдачу) |
| GET | `/api/history` | История выдач |

> Методы сверены по Swagger UI (`http://localhost:5255/swagger`).

## База данных (library2)

SQL Server, доступ через EF Core. Схема — три основные таблицы:

```
books                readers               loans
├─ Id (PK)           ├─ Id (PK)            ├─ Id (PK)
├─ Title             ├─ FullName           ├─ BookId (FK → books)
├─ Author            └─ ...                ├─ ReaderId (FK → readers)
└─ ...                                     ├─ LoanDate
                                           ├─ ReturnDate (NULL — книга на руках)
                                           └─ ...
```

### Создание схемы

```sql
CREATE TABLE Books (
    Id     INT IDENTITY PRIMARY KEY,
    Title  NVARCHAR(200) NOT NULL,
    Author NVARCHAR(100) NOT NULL
);

CREATE TABLE Readers (
    Id       INT IDENTITY PRIMARY KEY,
    FullName NVARCHAR(150) NOT NULL
);

CREATE TABLE Loans (
    Id         INT IDENTITY PRIMARY KEY,
    BookId     INT NOT NULL REFERENCES Books(Id),
    ReaderId   INT NOT NULL REFERENCES Readers(Id),
    LoanDate   DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    ReturnDate DATETIME2 NULL
);
```

### Примеры запросов

```sql
-- Все книги
SELECT Id, Title, Author FROM Books;

-- Книги, находящиеся на руках, с читателем
SELECT b.Title, r.FullName, l.LoanDate
FROM Loans l
JOIN Books b ON b.Id = l.BookId
JOIN Readers r ON r.Id = l.ReaderId
WHERE l.ReturnDate IS NULL;

-- История выдач конкретной книги
SELECT r.FullName, l.LoanDate, l.ReturnDate
FROM Loans l
JOIN Readers r ON r.Id = l.ReaderId
WHERE l.BookId = @bookId
ORDER BY l.LoanDate DESC;
```

## Публикация и запуск без Visual Studio

```powershell
dotnet publish BookLibrary.Api -c Release -o BookLibrary.Api\publish
```

Запуск exe (папка `publish` содержит и `wwwroot`, и `appsettings.json`):

```powershell
& "BookLibrary.Api\publish\BookLibrary.Api.exe" --urls http://localhost:5255
```

Для запуска по клику — ярлык на exe с аргументом `--urls` и рабочей папкой `publish`.

> При запуске exe напрямую порт из `launchSettings.json` не применяется (по умолчанию 5000), поэтому аргумент `--urls` нужен.

## Тесты

```powershell
dotnet test
```

## Скриншоты

![Swagger UI](screenshots/swagger.png)

![Веб-клиент](screenshots/web-client.png)

## Решение проблем (из реальной практики)

- **«Файл используется другим процессом» при сборке** — запущенный сервер держит DLL из `bin`. Гасим: `taskkill /PID <pid> /F` (PID указан в тексте ошибки) или ищем по порту: `netstat -ano | findstr :5255`.
- **`TypeLoadException: OpenApiDocument`** — в проекте два генератора OpenAPI (`Microsoft.AspNetCore.OpenApi` + Swashbuckle) требуют разные версии `Microsoft.OpenApi`. Оставлен один — Swashbuckle; `AddOpenApi()`/`MapOpenApi()` из `Program.cs` и пакет из csproj удалены.
- **Версии Swashbuckle**: 11.x собирается под .NET 10+ и несовместима с net9.0; для .NET 9 используется 10.2.3.

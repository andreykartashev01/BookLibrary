# Library — система учёта книг

Полноценная клиент-серверная система библиотечного учёта: десктоп-приложение,
REST API и веб-интерфейс поверх единой базы данных и общего слоя бизнес-логики.

> Учебный проект, доведённый до состояния «как в проде»: миграции БД, слои,
> MVVM, документированный API.

## Скриншоты

| Десктоп (WPF) | Веб-интерфейс |
|---|---|
| ![Десктоп](docs/screens/desktop.png) | ![Веб](docs/screens/web.png) |

*(пока скриншоты не добавлены — удали эту таблицу или поставь свои)*

## Стек

- **.NET 9** (C# 13)
- **WPF** — десктоп-клиент, паттерн **MVVM** (RelayCommand, INotifyPropertyChanged — без внешних библиотек)
- **ASP.NET Core Web API** — minimal APIs + OpenAPI/Swagger
- **Entity Framework Core 9** + миграции
- **Microsoft SQL Server** (Express/Developer, порт 1433)
- **Vanilla JS + CSS** — веб-клиент без фреймворков (`fetch`, ES-модули)

## Архитектура

```
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  WPF-клиент  │   │  Веб-клиент  │   │ Swagger UI   │
│   (MVVM)     │   │ (HTML/JS/CSS)│   │  (/swagger)  │
└──────┬───────┘   └──────┬───────┘   └──────┬───────┘
       │                  │  HTTP/JSON       │
       │ (EF Core         └────────┬─────────┘
       │  напрямую)                │
       │                  ┌────────▼─────────┐
       │                  │  ASP.NET Core    │
       │                  │  BookLibrary.Api │
       │                  └────────┬─────────┘
       └────────────┬──────────────┘
              ┌─────▼──────────────┐
              │  LibraryRepository │  ← единый слой данных
              │  (общий код)       │
              └─────┬──────────────┘
              ┌─────▼──────────────┐
              │  EF Core → MS SQL  │
              │  БД: library2      │
              └────────────────────┘
```

Ключевое решение: **один репозиторий, три клиента**. Модели и слой данных
не дублируются — API-проект подключает их через `Compile Include` (shared
sources), поэтому правка бизнес-логики в одном файле мгновенно видна всем
клиентам.

## Возможности

- Каталог книг: добавление, поиск по названию и автору, статусы
  («Доступна», «Все на руках», «Просрочено: N») с цветовой подсветкой строк
- Выдача книг читателям с контролем свободных экземпляров
- Возврат книг, журнал всех выдач
- Справочник читателей
- Отслеживание просроченных выдач (срок — 14 дней)
- REST API с валидацией и осмысленными ошибками (400 + JSON)

## Структура решения

```
BookLibrary/          # WPF-приложение (net9.0-windows)
├── Models/           # доменные модели (Book, Reader, Loan)
├── Data/             # AppDbContext, LibraryRepository
├── ViewModels/       # MainViewModel, ReadersViewModel, RelayCommand
└── MainWindow.xaml   # UI с привязками (без кода логики)

BookLibrary.Api/      # веб-сервер (net9.0)
├── Program.cs        # minimal API: 8 эндпоинтов
└── wwwroot/          # веб-клиент: index.html, style.css, app.js
```

## Запуск

### Требования

- [.NET SDK 9.0+](https://dotnet.microsoft.com/download)
- SQL Server (Express достаточно) на `localhost,1433` — либо свой сервер, см. ниже
- (опционально) [SQL Server Management Studio](https://aka.ms/ssms) для просмотра базы

### 1. Настроить строку подключения

В `BookLibrary.Api/appsettings.json` и в конфиге WPF-проекта:

```json
{
  "ConnectionStrings": {
    "Library": "Server=localhost,1433;Database=library2;User Id=Andrey;Password=1;Encrypt=False;TrustServerCertificate=True"
  }
}
```

### 2. Применить миграции

```powershell
dotnet ef database update --project BookLibrary
```

Тестовые данные (3 книги, 2 читателя) засеются автоматически при первом запуске,
если база пуста.

### 3. Запустить десктоп

```powershell
dotnet run --project BookLibrary
```

### 4. Запустить API + веб-клиент

```powershell
dotnet run --project BookLibrary.Api
```

- Веб-интерфейс: `http://localhost:5255/`
- Swagger: `http://localhost:5255/swagger`
- Порт смотреть в выводе `dotnet run` (строка `Now listening on`) или задать
  фиксированный в `BookLibrary.Api/Properties/launchSettings.json`.

## API

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/books?search=...` | список книг с фильтром по названию/автору |
| GET | `/api/loans/active` | активные выдачи |
| GET | `/api/history` | журнал всех выдач |
| GET | `/api/readers` | список читателей |
| POST | `/api/books` | добавить книгу |
| POST | `/api/readers` | добавить читателя |
| POST | `/api/loans` | выдать книгу (bookId, readerId) |
| POST | `/api/loans/{id}/return` | вернуть книгу |

## Что дальше в планах

- [ ] Unit-тесты репозитория (xUnit + EF InMemory)
- [ ] Перевод WPF на HttpClient (тонкий клиент вместо прямого доступа к БД)
- [ ] docker-compose с SQL Server для запуска одной командой
- [ ] Telegram-бот поверх API
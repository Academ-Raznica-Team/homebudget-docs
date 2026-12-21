# Архитектура и применение ООП

## Общая архитектура

Модульный монолит: один сервер приложений, одна реляционная БД и отдельный веб-клиент. Этот подход уменьшает трудозатраты для одного разработчика, сохраняя разделение ответственности.

```mermaid
flowchart TD
    U["Пользователь"] --> F["React + TypeScript"]
    F <-->|REST API / JSON| A["FastAPI"]
    subgraph Backend
        A --> S["Сервисы / доменная логика"]
        S --> R["Репозитории"]
        R --> O["SQLAlchemy"]
    end
    O <--> D[("PostgreSQL")]
```

API принимает и валидирует запросы, сервисы реализуют бизнес-правила и управляют транзакциями БД, репозитории выполняют операции чтения и записи. ORM связывает модели с таблицами. Клиент отображает данные, но не является доверенным источником правил доступа и баланса.

## Структура Backend (план)
```text
app/
  api/
  models/
  schemas/
  services/
  domain/
  repositories/
  core/
  database/
  main.py
migrations/
tests/
requirements.txt
Dockerfile
README.md
```

Основные сервисы: AuthService, HouseholdService, AccountService, CategoryService, TransactionService, BudgetService, GoalService, RecurringPaymentService, CounterpartyService, NotificationService, AnalyticsService, ReportService.

## Диаграмма классов операций

```mermaid
classDiagram
    class OperationPolicy {
        <<abstract>>
        +validate(operation)
        +calculate_deltas(operation)
    }
    class IncomePolicy {
        +validate(operation)
        +calculate_deltas(operation)
    }
    class ExpensePolicy {
        +validate(operation)
        +calculate_deltas(operation)
    }
    class TransferPolicy {
        +validate(operation)
        +calculate_deltas(operation)
    }
    class TransactionService {
        +create()
        +update()
        +delete()
    }
    class TransactionRepository {
        +save()
        +find_by_id()
        +delete()
    }
    OperationPolicy <|-- IncomePolicy
    OperationPolicy <|-- ExpensePolicy
    OperationPolicy <|-- TransferPolicy
    TransactionService ..> OperationPolicy
    TransactionService --> TransactionRepository
```

- Инкапсуляция: правила каждого типа операции находятся внутри соответствующей политики.
- Наследование: три конкретные политики реализуют общий абстрактный класс.
- Полиморфизм: сервис вызывает одинаковые методы политики для разных типов; хранение остаётся в одной таблице transactions.
- Абстракция: сервис опирается на интерфейс репозитория и не содержит SQL-запросов.
- Разделение ответственности: сервис отвечает за сценарий, репозиторий — за хранение, политика — за тип операции.

## Диаграмма последовательности: создание операции

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant F as Frontend
    participant A as API
    participant S as TransactionService
    participant R as Repository
    participant D as PostgreSQL
    U->>F: Заполнение формы
    F->>A: POST /households/id/transactions
    A->>S: Проверенные данные пользователя
    S->>R: Проверить доступ и заблокировать счета
    R->>D: Чтение и блокировка в транзакции
    D-->>R: Данные
    R-->>S: Остатки и полномочия
    alt Операция допустима
        S->>R: Сохранить операцию
        R->>D: INSERT
        S->>D: COMMIT
        D-->>S: Успех
        S-->>A: Созданная операция
        A-->>F: 201 Created
        F-->>U: Операция добавлена
    else Операция недопустима
        S->>D: ROLLBACK
        S-->>A: Ошибка бизнес-логики
        A-->>F: Ответ с ошибкой
        F-->>U: Сообщение об ошибке
    end
```

Сервис управляет границами одной транзакции (через сессию ORM); репозитории выполняют запросы внутри неё. Для изменения и удаления проверяется доступ и влияние операции на остатки исходных и новых счетов. В дальнейшем модули можно разделять, но для учебного проекта отдельных микросервисов не требуется.

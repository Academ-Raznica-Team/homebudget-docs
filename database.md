# Модель базы данных

СУБД — PostgreSQL 17. Модель содержит 13 сущностей. Предметные объекты: пользователи, домохозяйства, участники, приглашения, счета, финансовые операции, бюджеты, финансовые цели, регулярные платежи, контрагенты, категории и уведомления. Таблица лимитов дополняет модель бюджета.

## ERD

```mermaid
erDiagram
    USERS ||--o{ HOUSEHOLD_MEMBERS : joins
    USERS ||--o{ INVITATIONS : receives
    USERS ||--o{ TRANSACTIONS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    HOUSEHOLD_MEMBERS ||--o{ TRANSACTIONS : authorizes
    HOUSEHOLDS ||--o{ HOUSEHOLD_MEMBERS : includes
    HOUSEHOLDS ||--o{ INVITATIONS : issues
    HOUSEHOLDS ||--o{ ACCOUNTS : owns
    HOUSEHOLDS ||--o{ CATEGORIES : defines
    HOUSEHOLDS ||--o{ TRANSACTIONS : records
    HOUSEHOLDS ||--o{ BUDGETS : plans
    HOUSEHOLDS ||--o{ FINANCIAL_GOALS : sets
    HOUSEHOLDS ||--o{ RECURRING_PAYMENTS : schedules
    HOUSEHOLDS ||--o{ COUNTERPARTIES : stores
    HOUSEHOLDS ||--o{ NOTIFICATIONS : generates
    ACCOUNTS ||--o{ TRANSACTIONS : primary_account
    ACCOUNTS o|--o{ TRANSACTIONS : destination
    CATEGORIES o|--o{ TRANSACTIONS : classifies
    COUNTERPARTIES o|--o{ TRANSACTIONS : participates
    BUDGETS ||--o{ BUDGET_LIMITS : contains
    CATEGORIES ||--o{ BUDGET_LIMITS : limits
    ACCOUNTS ||--o| FINANCIAL_GOALS : funds
    ACCOUNTS ||--o{ RECURRING_PAYMENTS : assigned
    CATEGORIES ||--o{ RECURRING_PAYMENTS : classifies
    RECURRING_PAYMENTS o|--o{ TRANSACTIONS : generates
```

## Атрибуты
PK — первичный ключ, FK — внешний ключ. Атрибуты соответствуют ORM-моделям. Полные физические типы, составные внешние ключи, ограничения и индексы находятся в миграции Alembic и моделях Backend. Служебная таблица alembic_version не включена в 13 предметных сущностей.

| Таблица | Атрибуты |
| --- | --- |
| users | id PK, name, email, password_hash, created_at |
| households | id PK, name, created_at |
| household_members | id PK, household_id FK, user_id FK, role, status, joined_at |
| invitations | id PK, household_id FK, user_id FK, status, expires_at |
| accounts | id PK, household_id FK, name, type, initial_balance, is_archived |
| categories | id PK, household_id FK, name, type, is_archived |
| transactions | id PK, household_id FK, user_id FK, account_id FK, destination_account_id FK (необязательный), category_id FK (необязательный для перевода), counterparty_id FK (необязательный), type, amount, date, comment, recurring_payment_id FK (необязательный), planned_date (необязательная) |
| budgets | id PK, household_id FK, month, total_amount |
| budget_limits | id PK, household_id (часть составных FK), budget_id FK, category_id FK, amount |
| financial_goals | id PK, household_id FK, account_id FK, name, target_amount, target_date (необязательный), status |
| recurring_payments | id PK, household_id FK, account_id FK, category_id FK, name, type, amount, frequency, next_date, is_active |
| counterparties | id PK, household_id FK, name, description |
| notifications | id PK, household_id FK, user_id FK, type, message, is_read, created_at |

## Целостность и правила
- Уникальный нормализованный email, уникальная пара (household_id, user_id) членства. Один активный владелец на домохозяйство. При выходе членство деактивируется, историческое авторство сохраняется.
- Суммы NUMERIC(14,2), суммы операций и цели строго положительны; бюджет и лимиты неотрицательны.
- Все ресурсы операции, цели, бюджета или регулярного платежа принадлежат тому же домохозяйству; проверка в сервисах и ограничения БД там, где они применимы.
- Одна запись бюджета на месяц (household_id, month), один лимит на пару (budget_id, category_id).
- Для INCOME/EXPENSE обязательна категория соответствующего типа, счёт назначения отсутствует. Для TRANSFER обязателен отличный от основного счёт назначения, категория и контрагент отсутствуют.
- Счета не уходят в отрицательный остаток. При изменении и удалении операций проверяется итоговый баланс затронутых счетов; конкурентные изменения сериализуются блокировками счетов в транзакции БД.
- Счета и категории с историей архивируются; архивные ресурсы не используются в новых операциях. Не допускается архивирование ресурсов, необходимых активной цели или регулярному платежу, без предварительного изменения зависимости.
- Связь финансовой цели с накопительным счётом уникальна. Прогресс — остаток счёта / целевая сумма.
- Регулярные платежи не создают операции автоматически: после подтверждения создаётся операция и сдвигается next_date в одной транзакции. Повторное подтверждение той же плановой даты не создаёт дубликат: действует уникальность пары (recurring_payment_id, planned_date).

## Баланс
Баланс счёта выводится из истории: начальный остаток + доходы − расходы + входящие переводы − исходящие переводы. Переводы не включаются в общую статистику доходов и расходов домохозяйства. Баланс не дублируется отдельным обновляемым полем.

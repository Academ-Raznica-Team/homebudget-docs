# Контракты REST API (версия 1.0.0)

Базовый префикс: `/api/v1`. Формат JSON; экспорт — CSV (UTF-8). Денежные суммы передаются десятичными строками, даты — YYYY-MM-DD. Идентификаторы — целые числа. Для защищённых запросов требуется авторизация.

## Глобальные маршруты

| Метод | Путь | Назначение |
| --- | --- | --- |
| GET | /health | Проверка HTTP-доступности API |
| POST | /auth/register | Регистрация |
| POST | /auth/login | Вход |
| POST | /auth/logout | Выход |
| GET | /users/me | Профиль |
| PATCH | /users/me | Изменение профиля |
| GET, POST | /households | Список, создание |
| GET, PATCH, DELETE | /households/{id} | Просмотр, изменение, удаление |
| GET | /invitations | Мои приглашения |
| POST | /invitations/{id}/accept | Принять |
| POST | /invitations/{id}/decline | Отклонить |

## Маршруты домохозяйства

К каждому пути ниже добавляется `/api/v1/households/{household_id}`.

| Метод | Путь | Назначение |
| --- | --- | --- |
| GET, POST | /accounts | Список, создание |
| GET, PATCH | /accounts/{id} | Просмотр, изменение или архивирование |
| GET, POST | /categories | Список, создание |
| GET, PATCH | /categories/{id} | Просмотр, изменение или архивирование |
| GET, POST | /transactions | История, создание дохода/расхода/перевода |
| GET, PATCH, DELETE | /transactions/{id} | Просмотр, изменение, удаление |
| POST | /defaults | Добавить недостающие стандартные счета и категории (владелец) |
| GET | /members | Участники |
| DELETE | /members/{id} | Исключение участника |
| DELETE | /members/me | Выход из домохозяйства |
| POST | /invitations | Приглашение зарегистрированного пользователя |
| GET | /budgets | Список бюджетов |
| GET, PUT | /budgets/{month} | Получение или сохранение бюджета целиком, включая лимиты; month = YYYY-MM |
| GET, POST | /goals | Список и создание целей |
| GET, PATCH | /goals/{id} | Просмотр, изменение цели |
| GET, POST | /recurring-payments | Список и создание платежей |
| GET, PATCH, DELETE | /recurring-payments/{id} | Просмотр, изменение, удаление |
| POST | /recurring-payments/{id}/confirm | Подтверждение платежа с planned_date |
| GET, POST | /counterparties | Список, создание |
| GET, PATCH, DELETE | /counterparties/{id} | Просмотр, изменение, удаление неиспользуемого |
| GET | /notifications | Мои уведомления в домохозяйстве |
| POST | /notifications/refresh | Обновление уведомлений по текущим лимитам и расписанию |
| PATCH | /notifications/{id} | Отметка о прочтении |
| GET | /analytics | Аналитика по периоду |
| GET | /reports/export | Экспорт CSV |

Списки операций поддерживают параметры date_from, date_to, account_id, category_id, type, counterparty_id, search, limit (1–200), offset, sort_by (date/amount/id) и sort_order (asc/desc). Аналитика и экспорт поддерживают date_from/date_to: не более 366 дней включительно, по умолчанию с начала месяца по текущий день. Право на изменение операции определяется ролью и авторством.

## Примеры основных контрактов

Регистрация: POST /api/v1/auth/register

```json
{"name":"Иван","email":"ivan@example.test","password":"example-password"}
```
201 — созданный профиль без пароля и его хеша. Повторный email — 409.

Вход: POST /api/v1/auth/login — email и password; 200 и установка cookie авторизации; 401 при неверных данных. Logout очищает cookie. Используется подписанный JWT в HttpOnly cookie homebudget_session (путь /api/v1) с ограниченным сроком действия. Login возвращает csrf_token и cookie homebudget_csrf, изменяющие защищённые запросы передают X-CSRF-Token, совпадающий с cookie и токеном в сессии. Сервер проверяет разрешённые origin; при HTTPS используется Secure, для localhost HTTP отключено. Logout очищает cookie, но отдельная копия JWT действительна до истечения срока. Пароль никогда не возвращается в API.

Создание домохозяйства: POST /api/v1/households

```json
{"name":"Семейный бюджет","with_defaults":true}
```
201 — id, name, created_at, role; автор получает OWNER. with_defaults по умолчанию false на API; интерфейс по умолчанию включает стартовое наполнение. POST /defaults возвращает accounts_added и categories_added.

Создание счёта: POST /api/v1/households/3/accounts

```json
{"name":"Наличные","type":"CASH","initial_balance":"10000.00"}
```
201 — id, household_id, name, type, initial_balance, balance, is_archived.

Расход: POST /api/v1/households/3/transactions

```json
{
  "type": "EXPENSE",
  "account_id": 1,
  "category_id": 4,
  "amount": "1500.00",
  "date": "2026-12-21",
  "comment": "Покупка продуктов"
}
```

201 Created:

```json
{
  "id": 42,
  "household_id": 3,
  "user_id": 7,
  "type": "EXPENSE",
  "account_id": 1,
  "category_id": 4,
  "amount": "1500.00",
  "date": "2026-12-21",
  "comment": "Покупка продуктов",
  "destination_account_id": null,
  "counterparty_id": null,
  "recurring_payment_id": null,
  "planned_date": null
}
```
Поля household_id и user_id определяет сервер. Для перевода type = TRANSFER, обязательны account_id и destination_account_id; категория и контрагент не передаются. Сервер проверяет доступ, сумму и доступные средства.

Бюджет: PUT /api/v1/households/3/budgets/2026-12

```json
{
  "total_amount": "40000.00",
  "limits": [
    {"category_id":4,"amount":"12000.00"}
  ]
}
```
200 — сохранённый бюджет с лимитами. Сумма лимитов не может превышать общий бюджет.

Подтверждение регулярного платежа: POST /api/v1/households/3/recurring-payments/5/confirm

```json
{"planned_date":"2026-12-21"}
```
201 — созданная операция; если плановая дата уже подтверждена, 409. Дата проверяется на соответствие next_date.

## Коды ответов и ошибки
- 200 — успешно; 201 — создан ресурс; 204 — успешно без тела ответа.
- 400 — нарушение бизнес-правила; 401 — не авторизован; 403 — недостаточно прав; 404 — ресурс не найден.
- 409 — конфликт состояния или дубликат; 415 — неподдерживаемый тип содержимого; 422 — ошибка валидации; 500 — серверная ошибка.

Пример ответа:

```json
{"error":{"code":"INSUFFICIENT_FUNDS","message":"Недостаточно средств на счёте"}}
```

Актуальная интерактивная документация — http://localhost:8080/docs, полная схема — http://localhost:8080/openapi.json. OpenAPI генерируется из маршрутов и Pydantic-схем непосредственно при запуске.

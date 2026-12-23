# Установка и эксплуатация HomeBudget 1.0.0

## Требования

- Linux или Windows с WSL2, работающий Docker Engine и Docker Compose v2.
- Современный браузер. Для коробочного режима устанавливать Python и Node.js на компьютер не требуется.
- При первой сборке нужен доступ к registry и репозиториям пакетов. После сборки приложение не обращается к банковским или облачным сервисам.

Проверено на Windows/WSL и Ubuntu GitHub Actions. Отдельная проверка Arch Linux и потребления памяти на ПК с 8 ГБ ОЗУ остаётся за пределами подтверждённых результатов.

## Установка с нуля

В Linux/WSL:

```bash
mkdir -p HomeBudget
cd HomeBudget
git clone https://github.com/Academ-Raznica-Team/homebudget-backend.git
git clone https://github.com/Academ-Raznica-Team/homebudget-frontend.git
cd homebudget-backend
cp .env.example .env
openssl rand -hex 32
```

В .env задай собственный пароль PostgreSQL и вставь сгенерированный JWT_SECRET_KEY. Для существующей установки не меняй действующий пароль, не заменяй файл .env и не создавай новый проект Compose без необходимости. Не публикуй .env.

```bash
docker compose up -d --build --wait --wait-timeout 180
docker compose ps
```

Должны быть здоровы сервисы db, backend и frontend. Приложение: http://localhost:8080. OpenAPI: http://localhost:8080/docs. API health: http://localhost:8080/api/v1/health.

Для воспроизводимой установки опубликованного релиза вместо обычного клонирования используй `git clone --branch v1.0.0 <URL репозитория>` для backend и frontend после появления тегов в обоих репозиториях.

## Работа с приложением

Зарегистрируй пользователя, войди, создай домохозяйство со стартовым набором, при необходимости настрой начальные остатки. Затем доступны доходы, расходы, переводы, бюджет, цели, регулярные платежи, уведомления и аналитика.

## Управление

| Команда (в каталоге backend) | Назначение |
| --- | --- |
| `docker compose ps` | Состояние контейнеров |
| `docker compose logs --tail=100 backend` | Диагностика API |
| `docker compose stop` | Остановка без удаления данных |
| `docker compose up -d --wait` | Повторный запуск |
| `docker compose up -d --build --wait` | Пересборка после обновления исходников |

Данные хранятся в именованном томе postgres_data. Обновляй оба репозитория, затем пересобирай Compose в той же папке с тем же именем проекта. Не выполняй `docker compose down -v` для рабочей установки.

## Резервное копирование

В каталоге backend:

```bash
bash scripts/backup.sh
```

Скрипт сохраняет custom-архив pg_dump в backups/ с проверкой оглавления pg_restore. Он не меняет исходную БД. Копии содержат персональные и финансовые сведения; папка исключена из Git.

### Проверка восстановления (отдельная база)

Не восстанавливай архив поверх действующей базы. Сначала выбери конкретный существующий .dump, проверь его оглавление и восстанови в новую тестовую БД. Выполни из WSL:

```bash
# В первой строке подставь точный путь к своей резервной копии.
BACKUP='backups/ИМЯ_ФАЙЛА.dump'
test -s "$BACKUP" || exit 1
docker compose exec -T db pg_restore --list < "$BACKUP"
docker compose exec -T db sh -c 'createdb -U "$POSTGRES_USER" homebudget_restore_check' || exit 1
docker compose exec -T db sh -c 'pg_restore --exit-on-error --no-owner -U "$POSTGRES_USER" -d homebudget_restore_check' < "$BACKUP"
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d homebudget_restore_check -c "\dt"'
```

Имя homebudget_restore_check должно быть свободно; при ошибке создания БД остановись и выбери другое имя. Сравни состав таблиц и ожидаемые данные с исходным архивом. Это инструкция проверки восстановления, а не утверждение о проведённом тесте. Для переключения рабочей системы нужна отдельная проверка и резервная копия.

## Безопасность

Конфигурация предназначена для локального HTTP-режима. UI привязан к 127.0.0.1:8080, БД — к 127.0.0.1:5432, порт API доступен только в сети контейнеров. Не публикуй приложение напрямую в Интернет: сетевому варианту нужны HTTPS, Secure cookie, отдельная настройка origin, контроль доступа к БД и резервным копиям. Доступ через localhost в WSL зависит от режима сетевой интеграции Windows.

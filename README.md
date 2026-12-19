# graphql-api-tests

Учебный стенд для тестирования безопасности GraphQL API банковского приложения. Проект включает намеренно уязвимый GraphQL-сервер на Node.js, автоматизированные автотесты в Postman / Newman, отдельный скрипт проверки состояния гонки (Race Condition) и матрицу тест-кейсов для импорта в TMS Test IT.

## Стек и требования

* **Node.js:** версия **22.13+** или **23.4+** (используется встроенный модуль `node:sqlite`, не требующий компиляции нативных зависимостей и запуска без экспериментальных флагов)
* **Сервер:** Express, Apollo Server Express (`apollo-server-express`), GraphQL, JSON Web Token (`jsonwebtoken`)
* **База данных:** SQLite (`bank.db`, пересоздаётся автоматически при каждом старте сервера)
* **Тестирование:** Postman / Newman, Node.js (`fetch` + `Promise.all` для проверки параллельных запросов)
* **TMS:** Test IT (шаблон импорта в формате `.xlsx`)

## Структура репозитория

```text
graphql-api-tests/
├── Postman/
│   ├── GraphQL Bank — Security Tests.postman_collection.json
│   └── GraphQL Bank - Local.postman_environment.json
├── TestIt/
│   └── TestIT_import_GraphQL_Security_fix2.xlsx
├── .gitignore
├── README.md
├── VULNERABILITIES.md
├── package.json
├── graphql-server.js
├── db.js
└── race-test.js
```

## Быстрый старт

1. Клонируйте репозиторий и перейдите в директорию проекта:
   ```bash
   git clone https://github.com/disiretic/graphql-api-tests.git
   cd graphql-api-tests
   ```

2. Установите зависимости:
   ```bash
   npm install
   ```

3. Запустите сервер:
   ```bash
   npm start
   ```

Сервер запустится по адресу `http://localhost:3005/graphql` (там же доступен GraphQL Playground / интроспекция).

> **Примечание:** при каждом старте сервера файл `bank.db` пересоздаётся с нуля с исходными тестовыми данными. Перед каждым полным прогоном автотестов перезапускайте сервер, чтобы балансы счетов соответствовали ожидаемым.

## Тестовые данные

При инициализации базы данных (`db.js`) создаются три учётные записи и четыре счёта:

| Логин (`username`) | Пароль | Роль | ID пользователя | Доступные счета (`id` / номер / баланс) |
| :--- | :--- | :--- | :--- | :--- |
| `ivan_petrov` | `Passw0rd!` | `user` | `1` | `id=1` (`40817810000000000123`, `154 320.50 RUB`), `id=2` (`40817810000000000456`, `2 000.00 USD`) |
| `anna_smirnova` | `QwertY123` | `user` | `2` | `id=3` (`40817810000000000789`, `87 500.00 RUB`) |
| `admin` | `admin123` | `admin` | `3` | `id=4` (`40817810000000000999`, `999 999.99 RUB`) |

## Покрытие тестами (OWASP API Security Top 10)

Подробное техническое описание всех 11 уязвимостей сервера приведено в файле [VULNERABILITIES.md](./VULNERABILITIES.md).

Ниже приведена матрица из 8 основных проверок, оформленных в TMS Test IT (`TestIt/TestIT_import_GraphQL_Security_fix2.xlsx`):

| ID | Название проверки | Категория / OWASP | Операция GraphQL | Приоритет | Инструмент |
| :--- | :--- | :--- | :--- | :--- | :--- |
| GQL-001 | IDOR: чтение чужого счёта без авторизации | API1:2023 BOLA / IDOR | `query account(id: 3)` | Критический | Postman / Newman |
| GQL-002 | IDOR: чтение профиля любого пользователя по ID | API1:2023 BOLA / IDOR | `query user(id: 3)` | Высокий | Postman / Newman |
| GQL-003 | IDOR: получение списка всех пользователей без проверки роли | API5:2023 BFLA / IDOR | `query users` | Высокий | Postman / Newman |
| GQL-004 | BOLA: перевод средств с чужого счёта | API1:2023 BOLA | `mutation transfer` | Критический | Postman / Newman |
| GQL-005 | Mass Assignment: привязка карты к чужому счёту | API3:2023 BOPLA | `mutation createCard` | Высокий | Postman / Newman |
| GQL-006 | SQL Injection в поиске транзакций | API8:2023 Injection | `query searchTransactions` | Критический | Postman / Newman |
| GQL-007 | Security Misconfiguration: интроспекция схемы без авторизации | API8:2023 Misconfiguration | `query __schema` | Средний | Postman / Newman |
| GQL-008 | Race Condition: двойное списание при параллельных переводах | API4:2023 / Business Logic | `mutation transfer` | Критический | `race-test.js` |

## Запуск тестов

### 1. Postman и Newman

Тесты в коллекции `Postman/GraphQL Bank — Security Tests.postman_collection.json` проверяют **ожидаемое безопасное поведение** системы. Поскольку сервер намеренно уязвим, большинство проверок падает (`Failed`), что подтверждает наличие дефектов. Исключение составляет кейс в папке `03 - Бизнес-логика` (перевод суммы больше остатка), который проходит (`Passed`), так как базовая проверка баланса уже реализована на сервере.

**Запуск в Postman:**
1. Импортируйте коллекцию `Postman/GraphQL Bank — Security Tests.postman_collection.json` и окружение `Postman/GraphQL Bank - Local.postman_environment.json`.
2. Выберите окружение `GraphQL Bank - Local` (`baseUrl = http://localhost:3005/graphql`).
3. Запустите коллекцию через Collection Runner (запрос `00 - Setup / Login as Ivan` автоматически сохранит JWT-токен в переменную `ivanToken`).

**Запуск через Newman (CLI):**
```bash
npx newman run "Postman/GraphQL Bank — Security Tests.postman_collection.json" -e "Postman/GraphQL Bank - Local.postman_environment.json"
```

### 2. Проверка Race Condition (`race-test.js`)

Postman и Newman выполняют запросы последовательно, поэтому проверка состояния гонки вынесена в отдельный скрипт `race-test.js`. Скрипт авторизуется под `ivan_petrov` (баланс `154 320.50 RUB`) и одновременно через `Promise.all` отправляет два идентичных перевода по `100 000 RUB` на счёт `id=3`.

1. Убедитесь, что сервер запущен (`npm start`), а баланс счёта `id=1` не изменён.
2. В отдельном терминале выполните:
   ```bash
   node race-test.js
   ```
3. Из-за искусственной задержки (`300 мс`) между проверкой баланса и списанием средств оба запроса проходят, и итоговый баланс счёта уходит в минус (`-45 679.50 RUB`).

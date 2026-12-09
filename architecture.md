# Архитектура: сервис расходов

## 1. Что делает система
Сервис расходов помогает студенту вести учёт личных трат: добавить расход, посмотреть список, удалить запись. Пользователь — студент; работает через браузер или curl.

**Основной сценарий:** студент открывает список расходов -> Gateway передаёт запрос в API -> API берёт данные из PostgreSQL -> студент видит список трат.

## 2. C4 Level 1 - Context
```mermaid
C4Context
  title Уровень 1. Context — сервис расходов
  Person(student, "Студент", "Ведёт учёт личных расходов")
  System(exp, "Сервис расходов", "Хранит траты: название, сумма, дата")
  System_Ext(mail, "Почтовый сервис", "Отчёт о тратах за месяц")
  Rel(student, exp, "Добавляет и удаляет расходы", "HTTPS")
  Rel(exp, mail, "Отправляет отчёты", "SMTP")
  UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## 3. C4 Level 2 - Container
```mermaid
C4Container
  title Уровень 2. Container — сервис расходов
  Person(student, "Студент")
  System_Boundary(sys, "Сервис расходов") {
    Container(gw, "API Gateway", "nginx", "Единая точка входа: маршруты, лимит запросов, балансировка")
    Container(api, "Expenses API", ".NET 8, 2 экземпляра", "CRUD расходов")
    ContainerDb(db, "PostgreSQL", "postgres:16", "Расходы")
    ContainerDb(cache, "Redis", "redis:7", "Кэш списка расходов")
  }
  Rel(student, gw, "Запросы", "HTTP :8080")
  Rel(gw, api, "Проксирует /api/*", "HTTP :80")
  Rel(api, db, "Читает и пишет", "TCP :5432")
  Rel(api, cache, "Кэширует список", "TCP :6379")
  UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## 4. C4 Level 3 - Component (Expenses API)
```mermaid
C4Component
  title Уровень 3. Component — Expenses API
  Container(gw, "API Gateway", "nginx")
  Container_Boundary(api, "Expenses API") {
    Component(ep, "Endpoints", "Minimal API", "Маршруты /health и /expenses")
    Component(svc, "ExpenseService", "C#", "Правила: проверка title и amount, статус")
    Component(repo, "ExpenseRepository", "Npgsql", "SQL-запросы к таблице expenses")
    Component(cachec, "CacheService", "StackExchange.Redis", "Кэш списка расходов")
  }
  ContainerDb(db, "PostgreSQL", "postgres:16")
  ContainerDb(cache, "Redis", "redis:7")
  Rel(gw, ep, "HTTP")
  Rel(ep, svc, "Вызывает")
  Rel(svc, repo, "Читает и пишет")
  Rel(svc, cachec, "Проверяет кэш")
  Rel(repo, db, "SQL")
  Rel(cachec, cache, "GET / SET")
  UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## 5. Путь запроса
```mermaid
sequenceDiagram
  actor S as Студент
  participant G as Gateway (nginx)
  participant A as Expenses API
  participant R as Redis
  participant P as PostgreSQL
  S->>G: GET /api/expenses
  G->>A: GET /expenses
  A->>R: есть ли expenses:all?
  R-->>A: нет (MISS)
  A->>P: SELECT * FROM expenses
  P-->>A: строки
  A->>R: SET expenses:all (TTL 30 c)
  A-->>G: 200 JSON
  G-->>S: 200 JSON + X-Upstream
```

## 6. Роли компонентов
| Компонент | Технология | Роль |
|---|---|---|
| API Gateway | nginx | единая точка входа :8080, маршрут /api/* → API, лимит 5 запросов/с, балансировка между репликами |
| Expenses API | .NET 8, 2 реплики | CRUD расходов, образ из Docker Hub |
| PostgreSQL | postgres:16 | хранение расходов (таблица expenses), volume db_data |
| Redis | redis:7-alpine | кэш списка расходов |

## 7. Почему Redis
Список расходов читают чаще, чем меняют. Кэш в памяти отвечает быстрее базы и снимает с неё нагрузку. Очередь не нужна: долгих фоновых задач нет; файлового хранилища тоже нет — файлы сервис не хранит, только записи в БД.

## 8. Безопасность
- снаружи открыт только порт 8080 у Gateway; API, PostgreSQL и Redis — во внутренней сети backend;
- пароль базы в .env, а .env — в .gitignore;
- лимит запросов на Gateway отвечает 429 при перегрузке.

# Kanban (Задачи)

Канбан-доска для управления задачами проекта: мультипроектная организация, привязка к GitHub-репозиториям, двусторонняя синхронизация issues, drag & drop колонки, чеклисты, зависимости, дорожная карта Ганта.

## Скриншот

<!-- Вставьте скриншот страницы Kanban -->
![Kanban](images/kanban.png)

## Концепция

Встроенная система управления задачами в стиле **Trello/Kanban**. Позволяет:

- **Мультипроектность** — несколько проектов, привязанных к GitHub-репозиториям, плюс локальные задачи
- **GitHub Issues Sync** — двусторонняя синхронизация: GitHub issues ↔ карточки канбана
- **Визуальное управление** — перетаскивание карточек между колонками статусов
- **Приватные задачи** — новые задачи создаются как черновики (`draft`) и видны только автору
- **Чеклисты** — подзадачи внутри каждой карточки с отслеживанием выполнения
- **Зависимости** — связи «блокирует / зависит от» между задачами
- **Дорожная карта** — визуализация задач на временной шкале Ганта
- **Теги и назначение** — фильтрация и группировка задач по ответственным и меткам

## Проекты (GitHub-привязка)

Канбан поддерживает **мультипроектную** организацию задач. Каждый проект привязан к GitHub-репозиторию и позволяет синхронизировать issues.

### Модель `KanbanProject` (таблица `kanban_projects`)

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | int | Уникальный идентификатор |
| `name` | string(200) | Название проекта |
| `github_owner` | string(100) | Владелец репо (например `ShaerWare`) |
| `github_repo` | string(100) | Название репо (например `AI_Secretary_System`) |
| `github_token` | string(500) | Personal Access Token для GitHub API (nullable) |
| `webhook_secret` | string(255) | HMAC-секрет для верификации вебхуков (nullable) |
| `label_mapping` | JSON text | Маппинг статусов на GitHub-лейблы |
| `sync_enabled` | bool | Включена ли синхронизация (по умолчанию `true`) |
| `last_synced` | datetime | Дата последней синхронизации |

### Селектор проектов

В заголовке канбан-доски находится **селектор проекта** (dropdown):

- **Локальные задачи** — задачи без привязки к проекту (project_id = NULL)
- **GitHub-проекты** — задачи привязанные к конкретному репозиторию
- Кнопка **«+ Добавить проект»** (только для админов)
- Кнопка **настроек** (шестерёнка) рядом с выбранным проектом

### Label Mapping (маппинг статусов)

Статусы канбана маппятся на GitHub-лейблы:

| Статус канбана | GitHub-лейбл (по умолчанию) |
|---------------|-----------------------------|
| `todo` | `status:todo` |
| `in_progress` | `status:in_progress` |
| `review` | `status:review` |
| `done` | issue закрывается (closed) |
| `draft` | только в канбане (не синхронизируется) |

Маппинг настраивается в форме проекта через поле `label_mapping`.

## GitHub Issues Sync

### Полная синхронизация (кнопка «Sync GitHub»)

При нажатии **«Sync GitHub»** выполняется полный импорт:

1. Загружаются **все issues** репозитория (пагинация по 100)
2. Pull requests отфильтровываются
3. Каждый issue сопоставляется с карточкой по уникальному ключу `(project_id, github_issue_number)`
4. Если карточка существует — обновляется, иначе — создаётся
5. Чеклисты из тела issue (` - [ ] ` / ` - [x] `) парсятся и создаются как пункты чеклиста
6. Зависимости из тела ("depends on #N", "blocked by #N") парсятся во 2-м проходе

### Двусторонняя синхронизация

**GitHub → Канбан** (webhook):
- Webhook на события `issues` (opened, edited, closed, reopened, labeled, unlabeled, assigned)
- Endpoint: `POST /webhooks/github` с `X-GitHub-Event: issues`
- Верификация через HMAC-SHA256 (`webhook_secret`)
- Issue автоматически создаётся/обновляется как карточка канбана

**Канбан → GitHub** (push при смене статуса):
- При перетаскивании карточки или смене статуса через API:
  - Старые `status:*` лейблы удаляются
  - Новый лейбл добавляется
  - Если статус `done` → issue закрывается
  - Если переместили из `done` обратно → issue переоткрывается
- Push выполняется как `BackgroundTask` (не блокирует UI)

### Идемпотентность

Синхронизация идемпотентна: повторный push не вызовет бесконечного цикла webhook → push → webhook. Upsert проверяет изменения перед записью.

## Статусы задач

Каждая задача проходит через 5 статусов (`KanbanTaskStatus`):

| Статус | Значение | Описание |
|--------|----------|----------|
| **Draft** | `draft` | Черновик — видна только автору, начальный статус при создании |
| **To Do** | `todo` | Запланирована — готова к работе |
| **In Progress** | `in_progress` | В работе — задача выполняется |
| **Review** | `review` | На проверке — ожидает ревью |
| **Done** | `done` | Выполнена — задача завершена |

Новые задачи всегда создаются со статусом `draft` и флагом `is_private=true`. Чтобы задача появилась на общей доске, нужно сменить статус на `todo` и снять флаг приватности.

> **Примечание**: для GitHub-проектов колонка **Draft** скрыта, так как GitHub issues не поддерживают этот статус.

## Канбан-доска

Визуальная доска с колонками по статусам (`KanbanBoard.vue`):

| Функция | Описание |
|---------|----------|
| **Колонки по статусам** | Каждая колонка соответствует одному из 5 статусов (4 для GitHub-проектов) |
| **Drag & Drop** | Перетаскивание карточек между колонками меняет статус и позицию |
| **Порядок карточек** | Внутри колонки задачи упорядочены по полю `position` |
| **GitHub push** | При перетаскивании GitHub-привязанной карточки статус обновляется на GitHub |

Перетаскивание карточки вызывает `POST /admin/kanban/reorder` с новым статусом и позицией.

### Фронтенд-компоненты

| Компонент | Назначение |
|-----------|------------|
| `KanbanView.vue` | Основная страница — селектор проекта, переключение между доской и дорожной картой |
| `KanbanBoard.vue` | Доска с колонками и drag & drop |
| `KanbanCard.vue` | Карточка задачи (с иконкой-ссылкой на GitHub issue) |
| `KanbanCardDetail.vue` | Боковая панель с деталями задачи (с ссылкой «View on GitHub») |
| `KanbanTaskForm.vue` | Форма создания/редактирования задачи |
| `KanbanProjectForm.vue` | Форма создания/редактирования проекта (GitHub-привязка) |
| `KanbanRoadmap.vue` | Дорожная карта Ганта (временная шкала) |
| `KanbanStatusBadge.vue` | Бейдж статуса с цветовой индикацией |

## Карточка задачи

Модель `KanbanTask` (таблица `kanban_tasks`):

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | int | Уникальный идентификатор |
| `title` | string(500) | Название задачи (обязательное) |
| `description` | text | Описание задачи (markdown) |
| `status` | string(20) | Статус: `draft`, `todo`, `in_progress`, `review`, `done` |
| `is_private` | bool | Приватная задача — видна только автору и админам (по умолчанию `true`) |
| `assignee` | string(100) | Ответственный (имя пользователя) |
| `created_by` | string(100) | Автор задачи |
| `start_date` | string(10) | Дата начала (формат `YYYY-MM-DD`) |
| `due_date` | string(10) | Дедлайн (формат `YYYY-MM-DD`) |
| `position` | int | Позиция в колонке для drag-reorder (по умолчанию `0`) |
| `tags` | JSON text | Массив тегов в формате JSON (`["backend", "urgent"]`) |
| `project_id` | int | FK на проект (`kanban_projects.id`), nullable — NULL для локальных задач |
| `github_issue_number` | int | Номер GitHub issue (nullable) |
| `created` | datetime | Дата создания |
| `updated` | datetime | Дата последнего обновления |

Уникальный constraint: `(project_id, github_issue_number)` — одна карточка на issue внутри проекта.

### Видимость задач

- **Приватные задачи** (`is_private=true`) — видны только автору (`created_by`) и администраторам
- **Публичные задачи** (`is_private=false`) — видны всем пользователям
- Endpoint `GET /admin/kanban/tasks` фильтрует задачи через `get_visible_tasks_for_project(project_id, username, is_admin)`
- Параметр `project_id=null` возвращает локальные задачи, `project_id=N` — задачи проекта

## Чеклисты

Каждая задача может содержать список подзадач — чеклист. Модель `KanbanChecklistItem` (таблица `kanban_checklist_items`):

| Поле | Тип | Описание |
|------|-----|----------|
| `id` | int | Уникальный идентификатор |
| `task_id` | int | FK на задачу (`kanban_tasks.id`) |
| `text` | string(500) | Текст пункта чеклиста |
| `is_done` | bool | Выполнен ли пункт (по умолчанию `false`) |
| `position` | int | Порядок в списке |

### Действия с чеклистом

| Действие | Endpoint | Описание |
|----------|----------|----------|
| Добавить пункт | `POST /admin/kanban/tasks/{task_id}/checklist` | Создаёт новый пункт чеклиста |
| Переключить | `PATCH /admin/kanban/checklist/{item_id}/toggle` | Отмечает/снимает галочку (`is_done`) |
| Удалить | `DELETE /admin/kanban/checklist/{item_id}` | Удаляет пункт |

При удалении задачи все её пункты чеклиста удаляются каскадно (`CASCADE`).

При синхронизации с GitHub чеклисты парсятся из тела issue (формат `- [ ] text` / `- [x] text`).

## Зависимости

Связи между задачами вида **«блокирует / зависит от»**. Модель `KanbanTaskDependency` (таблица `kanban_task_dependencies`):

| Поле | Тип | Описание |
|------|-----|----------|
| `blocker_id` | int | FK — задача-блокер (PK, `kanban_tasks.id`) |
| `dependent_id` | int | FK — зависимая задача (PK, `kanban_tasks.id`) |

Составной первичный ключ: `(blocker_id, dependent_id)`.

### Правила

- Задача **blocker** блокирует выполнение задачи **dependent**
- Нельзя создать зависимость на **приватную** задачу другого пользователя (только автор и админ)
- При попытке создать дублирующую зависимость — ошибка `409 Conflict`
- При удалении задачи все её зависимости удаляются каскадно (`CASCADE`)

При синхронизации с GitHub зависимости парсятся из тела issue (формат `depends on #N`, `blocked by #N`).

### Действия

| Действие | Endpoint | Описание |
|----------|----------|----------|
| Добавить | `POST /admin/kanban/dependencies` | Тело: `{"blocker_id": 1, "dependent_id": 2}` |
| Удалить | `DELETE /admin/kanban/dependencies` | Query-параметры: `blocker_id=1&dependent_id=2` |

## Дорожная карта Ганта

Визуализация задач на временной шкале (`KanbanRoadmap.vue`):

- **Горизонтальная ось** — время (дни/недели)
- **Вертикальная ось** — задачи
- Отображаются только задачи с заданными `start_date` и/или `due_date`
- Полоски окрашены в цвет статуса задачи
- Зависимости между задачами показаны стрелками-связями

Доступ к дорожной карте — через переключатель вида в `KanbanView.vue` (вкладки «Доска» / «Дорожная карта»).

## API эндпоинты

Все эндпоинты находятся в `app/routers/kanban.py` под префиксом `/admin/kanban`.

### Эндпоинты проектов

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| GET | `/admin/kanban/projects` | Список всех проектов | Любой авторизованный |
| POST | `/admin/kanban/projects` | Создать проект | Только admin |
| PATCH | `/admin/kanban/projects/{id}` | Обновить проект | Только admin |
| DELETE | `/admin/kanban/projects/{id}` | Удалить проект | Только admin |
| POST | `/admin/kanban/projects/{id}/sync` | Полная синхронизация issues | Не гость |

### Эндпоинты задач

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| GET | `/admin/kanban/tasks?project_id=N` | Получить видимые задачи проекта | Любой авторизованный |
| POST | `/admin/kanban/tasks` | Создать задачу (статус `draft`, `is_private=true`) | Не гость |
| PATCH | `/admin/kanban/tasks/{task_id}` | Обновить задачу (+ push на GitHub) | Не гость |
| DELETE | `/admin/kanban/tasks/{task_id}` | Удалить задачу | Только admin |
| POST | `/admin/kanban/reorder` | Переместить задачу (+ push на GitHub) | Не гость |

### Эндпоинты зависимостей и чеклиста

| Метод | Endpoint | Описание | Доступ |
|-------|----------|----------|--------|
| POST | `/admin/kanban/dependencies` | Добавить зависимость между задачами | Не гость |
| DELETE | `/admin/kanban/dependencies` | Удалить зависимость (query: `blocker_id`, `dependent_id`) | Не гость |
| POST | `/admin/kanban/tasks/{task_id}/checklist` | Добавить пункт чеклиста | Не гость |
| PATCH | `/admin/kanban/checklist/{item_id}/toggle` | Переключить состояние пункта чеклиста | Не гость |
| DELETE | `/admin/kanban/checklist/{item_id}` | Удалить пункт чеклиста | Не гость |

### Webhook (GitHub → Канбан)

| Метод | Endpoint | Описание |
|-------|----------|----------|
| POST | `/webhooks/github` | Приём GitHub webhook (X-GitHub-Event: issues) |

Обработчик определяет проект по `repository.full_name`, верифицирует HMAC, и вызывает `handle_issue_webhook()`.

### Пример: создание проекта

```http
POST /admin/kanban/projects
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "AI Secretary",
  "github_owner": "ShaerWare",
  "github_repo": "AI_Secretary_System",
  "github_token": "ghp_xxx...",
  "webhook_secret": "my-secret",
  "label_mapping": {
    "todo": "status:todo",
    "in_progress": "status:in_progress",
    "review": "status:review"
  },
  "sync_enabled": true
}
```

### Пример: синхронизация

```http
POST /admin/kanban/projects/1/sync
Authorization: Bearer <jwt_token>
```

**Ответ:**
```json
{
  "created": 15,
  "updated": 3,
  "total": 18
}
```

### Пример: создание задачи

```http
POST /admin/kanban/tasks
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "title": "Реализовать экспорт в CSV",
  "description": "Добавить кнопку экспорта в таблицу аудита",
  "assignee": "admin",
  "start_date": "2026-02-21",
  "due_date": "2026-02-28",
  "tags": ["backend", "feature"]
}
```

### Пример ответа

```json
{
  "task": {
    "id": 1,
    "title": "Реализовать экспорт в CSV",
    "description": "Добавить кнопку экспорта в таблицу аудита",
    "status": "draft",
    "is_private": true,
    "assignee": "admin",
    "created_by": "admin",
    "start_date": "2026-02-21",
    "due_date": "2026-02-28",
    "position": 0,
    "tags": "[\"backend\", \"feature\"]",
    "project_id": null,
    "github_issue_number": null,
    "created": "2026-02-21T10:00:00",
    "updated": "2026-02-21T10:00:00"
  }
}
```

### Пример: перемещение задачи (reorder)

```http
POST /admin/kanban/reorder
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "task_id": 1,
  "new_status": "in_progress",
  "new_position": 0
}
```

Если задача привязана к GitHub-проекту, при смене статуса лейблы обновляются на GitHub в фоновом режиме.

## RBAC

| Роль | Доступ |
|------|--------|
| **admin** | Полный доступ: все задачи, проекты (CRUD), синхронизация |
| **user** | Создание задач, редактирование только своих задач, синхронизация, видимость — свои + публичные |
| **web** | Аналогично `user` (вкладка Tasks доступна) |
| **guest** | Только просмотр публичных задач, без создания и редактирования |

Все действия по задачам (создание, обновление, удаление) записываются в аудит-лог через `async_audit_logger`.

## Миграции

Таблицы создаются через Alembic:

```bash
cd /opt/ai-secretary && venv/bin/alembic upgrade head
```

Таблицы:
- `kanban_projects` — проекты (GitHub-привязка)
- `kanban_tasks` — задачи (с `project_id` FK и `github_issue_number`)
- `kanban_task_dependencies` — зависимости между задачами
- `kanban_checklist_items` — пункты чеклистов

## Архитектура

```
app/routers/kanban.py (15 endpoints)
  -> db/integration.py (async_kanban_manager + async_kanban_project_manager)
    -> db/repositories/kanban.py (KanbanRepository)
    -> db/repositories/kanban_project.py (KanbanProjectRepository)
      -> modules/kanban/models.py (KanbanProject, KanbanTask, KanbanTaskDependency, KanbanChecklistItem)

app/services/github_kanban_sync.py (sync_all_issues, push_status_to_github, handle_issue_webhook)
  -> db/integration.py (async_kanban_manager, async_kanban_project_manager)

app/routers/github_webhook.py (issues event → handle_issue_webhook)
```

Frontend:
```
admin/src/views/KanbanView.vue
  -> KanbanBoard.vue (drag & drop колонки)
     -> KanbanCard.vue (карточка задачи + GitHub issue link)
  -> KanbanCardDetail.vue (боковая панель + «View on GitHub»)
  -> KanbanTaskForm.vue (форма создания/редактирования задачи)
  -> KanbanProjectForm.vue (форма проекта: name, owner, repo, token, webhook, labels)
  -> KanbanRoadmap.vue (дорожная карта Ганта)
  -> KanbanStatusBadge.vue (бейдж статуса)
```

---

<- [[Chat]] | [[Telegram]] ->

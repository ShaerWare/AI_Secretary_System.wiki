# RBAC (Роли и права доступа)

Динамическая система ролей с матрицей прав: 16 модулей × 3 уровня доступа.

**Доступ:** admin (управление ролями) / все (просмотр своих прав)

## Архитектура

### Два слоя доступа

| Слой | Где живёт | Что контролирует |
|------|-----------|-----------------|
| **Legacy роли** | `users.role` (guest/user/web/admin) | Эндпоинт-уровень (`require_admin`, `require_not_guest`) |
| **RBAC роли** | `roles` + `role_permissions` таблицы | Модуль-уровень (16 модулей × 3 уровня) |

Legacy роли продолжают работать. RBAC-роли — параллельный слой, который сопоставляется с legacy через маппинг:

| Legacy роль | RBAC роль |
|-------------|-----------|
| `admin` | admin |
| `user` | operator |
| `web` | operator |
| `guest` | viewer |

### Уровни доступа

| Уровень | Числовое значение | Описание |
|---------|-------------------|----------|
| `view` | 1 | Только просмотр |
| `edit` | 2 | Просмотр + редактирование |
| `manage` | 3 | Полное управление (включая удаление, настройку) |

Уровни иерархические: `manage` включает `edit` и `view`. Функция `level_gte(user_level, required_level)` в `auth_manager.py` сравнивает уровни.

### 16 модулей

| Модуль | Описание |
|--------|----------|
| `dashboard` | Главная панель |
| `chat` | Чат с ИИ |
| `llm` | Настройки LLM |
| `speech` | TTS/STT (только full mode) |
| `faq` | FAQ система |
| `wiki` | Wiki RAG, база знаний |
| `channels` | Telegram, WhatsApp, виджеты |
| `sales` | Воронка продаж |
| `kanban` | Kanban-доска |
| `gsm` | GSM телефония (только full mode) |
| `system` | Системные настройки (только full mode) |
| `audit` | Журнал аудита |
| `usage` | Статистика использования |
| `settings` | Настройки пользователя |
| `users` | Управление пользователями |
| `claude_code` | Claude Code терминал |

В облачном режиме (`DEPLOYMENT_MODE=cloud`) модули `speech`, `gsm`, `system` автоматически фильтруются из ответа `GET /admin/auth/permissions`.

## Системные роли

При первом запуске система создаёт 4 системных роли (идемпотентно):

### Owner (Владелец)

Все 16 модулей → `manage`. Полный контроль над системой.

### Admin (Администратор)

Все 16 модулей → `manage`. Идентичен owner по правам, отличается по назначению (owner — собственник, admin — технический специалист).

### Operator (Оператор)

| Модули | Уровень |
|--------|---------|
| chat, llm, speech, faq, wiki, channels, sales, kanban | `edit` |
| audit, usage, dashboard | `view` |

Для повседневной работы с контентом и каналами. Не имеет доступа к системным настройкам, управлению пользователями, Claude Code.

### Viewer (Наблюдатель)

| Модули | Уровень |
|--------|---------|
| dashboard, chat, llm, faq, wiki, kanban, audit | `view` |

Только чтение ключевых модулей. Для демо-доступа и мониторинга.

## Пользовательские роли

Администраторы могут создавать свои роли с произвольным набором прав через API. Пользовательские роли (в отличие от системных) можно удалять.

## API

### Права текущего пользователя

```bash
GET /admin/auth/permissions
Authorization: Bearer <token>
```

**Ответ:**
```json
{
  "dashboard": "manage",
  "chat": "manage",
  "llm": "manage",
  "faq": "manage",
  "wiki": "manage",
  "channels": "manage",
  "sales": "manage",
  "kanban": "manage",
  "audit": "manage",
  "usage": "manage",
  "settings": "manage",
  "users": "manage",
  "claude_code": "manage"
}
```

В облачном режиме модули `speech`, `gsm`, `system` не включаются в ответ.

### Управление ролями (только admin)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| GET | `/admin/roles` | Список всех ролей с правами |
| POST | `/admin/roles` | Создать пользовательскую роль |
| GET | `/admin/roles/{id}` | Получить роль по ID |
| PUT | `/admin/roles/{id}` | Обновить роль (системные: можно менять права, нельзя удалять) |
| DELETE | `/admin/roles/{id}` | Удалить роль (только пользовательские, 400 для системных) |

### Создать роль

```bash
POST /admin/roles
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "support",
  "display_name": "Поддержка",
  "description": "Роль для сотрудников техподдержки",
  "permissions": {
    "chat": "edit",
    "faq": "edit",
    "wiki": "view",
    "channels": "view",
    "audit": "view"
  }
}
```

**Ответ (201):**
```json
{
  "id": 5,
  "name": "support",
  "display_name": "Поддержка",
  "description": "Роль для сотрудников техподдержки",
  "is_system": false,
  "created_at": "2026-02-22T07:00:00",
  "permissions": {
    "chat": "edit",
    "faq": "edit",
    "wiki": "view",
    "channels": "view",
    "audit": "view"
  }
}
```

### Обновить права роли

```bash
PUT /admin/roles/3
Authorization: Bearer <token>
Content-Type: application/json

{
  "permissions": {
    "chat": "manage",
    "faq": "edit",
    "wiki": "edit",
    "channels": "edit",
    "sales": "edit",
    "kanban": "edit",
    "audit": "view",
    "usage": "view",
    "dashboard": "view"
  }
}
```

При обновлении `permissions` старые записи полностью заменяются новыми.

## БД-структура

### Таблица `roles`

| Колонка | Тип | Описание |
|---------|-----|----------|
| `id` | INTEGER PK | Автоинкремент |
| `name` | VARCHAR(50) UNIQUE | Уникальное имя роли |
| `display_name` | VARCHAR(200) | Отображаемое имя |
| `description` | TEXT | Описание |
| `is_system` | BOOLEAN | Системная роль (нельзя удалить) |
| `created_at` | DATETIME | Время создания |

### Таблица `role_permissions`

| Колонка | Тип | Описание |
|---------|-----|----------|
| `id` | INTEGER PK | Автоинкремент |
| `role_id` | INTEGER FK → roles.id | Ссылка на роль (CASCADE DELETE) |
| `module` | VARCHAR(50) | Имя модуля |
| `level` | VARCHAR(10) | Уровень: view / edit / manage |

Уникальный индекс: `(role_id, module)` — один модуль на роль.

## Технические детали

### Backend

- **Модели**: `Role`, `RolePermission` в `db/models.py`
- **Репозиторий**: `RoleRepository` в `db/repositories/role.py`
- **Менеджер**: `AsyncRoleManager` в `db/integration.py`
- **Auth-хелперы**: `level_gte()`, `get_role_for_legacy()`, `get_user_permissions()` в `auth_manager.py`
- **Роутер**: `app/routers/roles.py` (5 CRUD-эндпоинтов, все `require_admin`)
- **Сидирование**: `_seed_system_roles()` в `orchestrator.py` (идемпотентно, при старте)
- **Миграция**: `alembic/versions/20260222_0003_create_roles_permissions.py`

### Проверка прав

```python
from auth_manager import get_user_permissions, level_gte

# Получить все права пользователя
permissions = await get_user_permissions(user)
# → {"chat": "edit", "faq": "edit", "audit": "view", ...}

# Проверить уровень
if level_gte(permissions.get("chat", ""), "edit"):
    # Пользователь может редактировать чат
    ...
```

---

← [[Settings]] | [[Home]] | [[API-Reference]] →

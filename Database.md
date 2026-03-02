# Database (База данных)

Система использует SQLite в качестве основной СУБД через async SQLAlchemy + aiosqlite. Три независимых файла БД:

| База данных | Путь | Назначение |
|-------------|------|------------|
| **Основная** | `data/secretary.db` | Пользователи, сессии, чаты, боты, виджеты, CRM, канбан и т.д. |
| **Telegram Sales** | `data/sales_{bot_id}.db` | Воронка продаж Telegram-бота (пользователи, события, discovery, платежи) |
| **WhatsApp Sales** | `data/wa_sales_{instance_id}.db` | Воронка продаж WhatsApp-бота (пользователи, события, discovery) |

## PRAGMA-инициализация

При подключении к каждой базе данных автоматически устанавливаются оптимальные PRAGMA:

| PRAGMA | Значение | Назначение |
|--------|----------|------------|
| `journal_mode` | `WAL` | Конкурентное чтение во время записи (вместо полной блокировки) |
| `foreign_keys` | `ON` | Включение проверки внешних ключей и `ON DELETE CASCADE` |
| `busy_timeout` | `5000` | 5 секунд ожидания при блокировке (вместо мгновенной ошибки) |
| `synchronous` | `NORMAL` | Оптимальный баланс скорости и надёжности для WAL-режима |

### Основная БД (SQLAlchemy)

PRAGMA устанавливаются через event listener на `engine.sync_engine`:

```python
# db/database.py
@event.listens_for(engine.sync_engine, "connect")
def _set_sqlite_pragmas(dbapi_conn, connection_record):
    cursor = dbapi_conn.cursor()
    cursor.execute("PRAGMA journal_mode=WAL")
    cursor.execute("PRAGMA foreign_keys=ON")
    cursor.execute("PRAGMA busy_timeout=5000")
    cursor.execute("PRAGMA synchronous=NORMAL")
    cursor.close()
```

С `StaticPool` (единственное постоянное соединение) listener срабатывает ровно 1 раз.

### Sales БД (aiosqlite)

PRAGMA устанавливаются напрямую в `SalesDatabase.init()`:

```python
# telegram_bot/sales/database.py, whatsapp_bot/sales/database.py
await self._db.execute("PRAGMA journal_mode=WAL")
await self._db.execute("PRAGMA foreign_keys=ON")
await self._db.execute("PRAGMA busy_timeout=5000")
await self._db.execute("PRAGMA synchronous=NORMAL")
```

## WAL-режим

**Write-Ahead Logging (WAL)** — режим журналирования, который позволяет читателям не блокироваться при записи. Особенности:

- При WAL появляются дополнительные файлы: `secretary.db-wal` и `secretary.db-shm`
- При корректном завершении (`close_db()`) выполняется `PRAGMA wal_checkpoint(TRUNCATE)` — данные из WAL переносятся в основной файл
- **Важно для бэкапов**: при копировании `.db`-файла нужно также копировать `-wal` и `-shm` файлы, иначе данные могут быть потеряны

## Health Check

Эндпоинт `GET /health` возвращает информацию о БД, включая PRAGMA-конфигурацию:

```json
{
  "database": {
    "status": "ok",
    "path": "/app/data/secretary.db",
    "size_mb": 2.45,
    "journal_mode": "wal",
    "foreign_keys_enabled": true
  }
}
```

Если `journal_mode` не `"wal"` или `foreign_keys_enabled` не `true` — это признак проблемы с инициализацией.

## Миграции

Две системы миграций:

| Система | Использование |
|---------|---------------|
| **Alembic** (предпочтительно) | `alembic upgrade head` — новые миграции |
| **Legacy скрипты** | `python scripts/migrate_*.py` — старые миграции |

Новые таблицы создаются автоматически через `Base.metadata.create_all` при старте. **Изменения схемы существующих таблиц** требуют миграционных скриптов.

```bash
# Применить все миграции
alembic upgrade head

# Создать новую миграцию из изменений моделей
alembic revision --autogenerate -m "description"

# Посмотреть историю миграций
alembic history
```

## Диагностика

### Проверка PRAGMA

```bash
# Внутри Docker
docker exec ai-secretary python -c "
import asyncio
from db.database import AsyncSessionLocal, init_db
from sqlalchemy import text

async def check():
    await init_db()
    async with AsyncSessionLocal() as s:
        for p in ['journal_mode', 'foreign_keys', 'busy_timeout', 'synchronous']:
            r = (await s.execute(text(f'PRAGMA {p}'))).scalar()
            print(f'{p} = {r}')

asyncio.run(check())
"
```

Ожидаемый вывод:
```
journal_mode = wal
foreign_keys = 1
busy_timeout = 5000
synchronous = 1
```

### Проверка целостности

```bash
sqlite3 data/secretary.db "PRAGMA integrity_check;"
# Ответ: ok
```

### Проверка FK

```bash
sqlite3 data/secretary.db "PRAGMA foreign_key_check;"
# Пустой вывод = нет нарушений FK
```

## Тесты

8 тестов в `tests/unit/test_sqlite_pragmas.py`:

```bash
pytest tests/unit/test_sqlite_pragmas.py -v
```

| Тест | Что проверяет |
|------|---------------|
| `test_main_engine_pragmas` | Все 4 PRAGMA значения после init |
| `test_pragmas_persist_across_sessions` | PRAGMA сохраняются между сессиями (StaticPool) |
| `test_foreign_keys_enforced` | INSERT с невалидным FK вызывает IntegrityError |
| `test_wal_checkpoint_on_close` | WAL checkpoint очищает WAL-файл |
| `test_event_listener_fires_once_with_static_pool` | Listener вызывается ровно 1 раз |
| `test_telegram_sales_db_pragmas` | PRAGMA в Telegram sales DB |
| `test_whatsapp_sales_db_pragmas` | PRAGMA в WhatsApp sales DB |
| `test_sales_db_fk_enforced` | FK enforcement в sales DB |

---

← [[Backup]] | [[Wiki-RAG]] →

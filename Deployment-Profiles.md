# Deployment Profiles (Профили развёртывания)

Управление режимом работы системы через переменную окружения `DEPLOYMENT_MODE`. Позволяет запускать один и тот же код на GPU-сервере (полный набор) и в облаке (только облачные LLM, без тяжёлых GPU-зависимостей).

## Зачем это нужно

Без профилей развёртывания система **всегда** загружает все сервисы — XTTS, Piper, OpenVoice, STT, GSM, GPU-мониторинг. На облачном сервере без GPU это:
- Лишние ошибки в логах при попытке инициализации
- Бессмысленные вкладки в админке (TTS, Models, Monitoring)
- Ненужные роутеры и эндпоинты в API

Deployment Profiles решают это на уровне **инфраструктуры**, ортогонально ролям пользователей (которые контролируют **права доступа**).

## Три режима

| Режим | Переменная | Что загружается |
|-------|-----------|-----------------|
| **Full** (по умолчанию) | `DEPLOYMENT_MODE=full` | Все сервисы: GPU, TTS, STT, GSM, облачные LLM |
| **Cloud** | `DEPLOYMENT_MODE=cloud` | Только облачные LLM, боты, виджеты, FAQ, Wiki RAG |
| **Local** | `DEPLOYMENT_MODE=local` | То же что Full (явный opt-in для ясности конфигурации) |

## Настройка

### Docker

Добавьте в `.env`:

```bash
DEPLOYMENT_MODE=cloud    # Для облачного сервера без GPU
```

Затем пересоберите:

```bash
docker compose build && docker compose up -d
```

### Локальная установка

Добавьте в `.env` или экспортируйте перед запуском:

```bash
export DEPLOYMENT_MODE=cloud
./start_cpu.sh
```

### Проверка

```bash
# Health endpoint покажет текущий режим
curl -s http://localhost:8002/health | python3 -m json.tool

# Или напрямую
curl -s http://localhost:8002/admin/deployment-mode
# → {"mode": "cloud"}
```

## Что отключается в Cloud-режиме

### Backend (orchestrator.py)

**Роутеры, которые НЕ регистрируются:**
- `services.router` — управление vLLM (start/stop/restart)
- `monitor.router` — GPU-метрики, логи
- `gsm.router` — GSM-телефония (SIM7600E-H)
- `stt.router` — распознавание речи (Vosk/Whisper)
- `tts.router` — пресеты голосов (XTTS/Piper)

**Сервисы, которые НЕ инициализируются:**
- Piper TTS
- OpenVoice v2
- XTTS v2 (Анна и Марина)
- STT (Vosk/Whisper)
- GSM Service

**Что работает в Cloud-режиме:**
- Облачные LLM (Gemini, OpenAI, Claude, DeepSeek, Kimi, OpenRouter)
- Чат (с облачными LLM)
- Telegram боты
- WhatsApp боты
- Веб-виджеты
- FAQ система
- Wiki RAG (база знаний)
- amoCRM интеграция
- Аудит и использование
- Воронка продаж и платежи
- Бэкапы и настройки

**Health endpoint** — в Cloud-режиме статус `healthy` не требует TTS (только LLM).

**RBAC permission filtering** — `GET /admin/auth/permissions` автоматически исключает модули `speech`, `gsm`, `system` в Cloud-режиме.

### Frontend (админ-панель)

Cloud-фильтрация работает на двух уровнях:

1. **Backend** (`GET /admin/auth/permissions`) — модули `speech`, `gsm`, `system` не включаются в ответ → фронтенд не получает прав на эти модули
2. **Frontend** (`localOnly` meta) — маршруты и nav items с `localOnly: true` скрыты при `isCloudMode`

**Скрытые маршруты в Cloud-режиме** (через `localOnly`):

| Маршрут | Модуль | Причина |
|---------|--------|---------|
| Dashboard | `dashboard` | GPU-спарклайны бессмысленны без GPU |
| Services | `system` | vLLM start/stop недоступен |
| TTS | `speech` | Пресеты XTTS/Piper не нужны |
| Monitoring | `system` | GPU/CPU-метрики нерелевантны |
| Models | `system` | HuggingFace модели не загружаются |
| GSM | `gsm` | Аппаратный модем отсутствует |

При попытке прямого перехода по URL на скрытый маршрут — редирект на `/chat`.

## Deployment Mode vs RBAC-права

Это два **ортогональных** механизма:

| Аспект | Deployment Mode | RBAC (модули × уровни) |
|--------|----------------|------------------------|
| **Контролирует** | Что **существует** | Кто **может делать** |
| **Уровень** | Инфраструктура | Авторизация |
| **Где настраивается** | `.env` файл | БД ролей (`roles` + `role_permissions`) |
| **Влияет на** | Роутеры, сервисы, permissions API | Права доступа, видимость UI |

Backend фильтрует `GET /admin/auth/permissions` по deployment mode — модули `speech`, `gsm`, `system` исключаются в Cloud-режиме. Frontend использует `localOnly` meta для маршрутов, привязанных к локальному оборудованию.

Примеры:
- `DEPLOYMENT_MODE=cloud` + роль `admin` — полный доступ к облачным функциям, но модулей GPU нет в permissions
- `DEPLOYMENT_MODE=full` + роль `operator` — GPU-сервисы загружены, но у оператора только `view` на `system`
- `DEPLOYMENT_MODE=cloud` + роль `viewer` — только демо-чат и FAQ

## API

### GET /admin/deployment-mode

Возвращает текущий режим развёртывания.

**Ответ:**

```json
{
  "mode": "cloud"
}
```

Не требует авторизации. Используется фронтендом для определения видимости вкладок.

### GET /health

Включает `deployment_mode` в ответ:

```json
{
  "status": "healthy",
  "deployment_mode": "cloud",
  "services": {
    "voice_clone_xtts_anna": false,
    "voice_clone_xtts_marina": false,
    "piper_tts": false,
    "stt": false,
    "llm": true,
    "llm_backend": "cloud (gemini: gemini-2.5-flash)"
  }
}
```

### GET /admin/auth/me

Включает `deployment_mode` в ответ пользователя:

```json
{
  "id": 1,
  "username": "admin",
  "role": "admin",
  "deployment_mode": "cloud"
}
```

## Типичные сценарии развёртывания

### Облачный VPS (2 CPU, 4GB RAM)

```bash
DEPLOYMENT_MODE=cloud
LLM_BACKEND=cloud:1          # Gemini/OpenAI
```

Минимальные ресурсы, только облачные LLM и боты.

### Локальная рабочая станция с GPU

```bash
DEPLOYMENT_MODE=full          # или просто не задавать
LLM_BACKEND=vllm
```

Полный набор: vLLM + XTTS + STT + GSM.

### Демо-сервер

```bash
DEPLOYMENT_MODE=cloud
VITE_DEMO_MODE=true
```

Облачный LLM для демонстрации. Гости видят только чат и FAQ.

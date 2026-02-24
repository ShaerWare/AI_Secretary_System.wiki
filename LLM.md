# LLM (Языковые модели)

Настройка языковых моделей, персон, параметров генерации и облачных провайдеров.

## Скриншот

<!-- Вставьте скриншот страницы LLM -->
![LLM](images/llm.png)

## Выбор бэкенда

### Доступные бэкенды

| Бэкенд | Описание | Требования |
|--------|----------|------------|
| **vLLM** | Локальная модель | GPU 12GB+ |
| **Cloud AI** | Облачные провайдеры | API ключ |

### Переключение бэкенда

1. Выберите бэкенд из выпадающего списка
2. При выборе Cloud AI — выберите конкретного провайдера
3. Нажмите "Применить"

## Персоны

Система поддерживает несколько персон (личностей) ИИ-ассистента:

| Персона | Имя | Описание |
|---------|-----|----------|
| **anna** | Анна | Дружелюбная секретарь |
| **marina** | Марина | Профессиональный ассистент |

### Выбор персоны

- Выберите персону из списка
- Каждая персона имеет свой системный промпт
- Можно редактировать промпт для каждой персоны

## Параметры генерации

| Параметр | Описание | Диапазон | По умолчанию |
|----------|----------|----------|--------------|
| **Temperature** | Креативность ответов | 0.0 - 2.0 | 0.7 |
| **Max Tokens** | Макс. длина ответа | 1 - 4096 | 2048 |
| **Top P** | Nucleus sampling | 0.0 - 1.0 | 0.9 |
| **Repetition Penalty** | Штраф за повторы | 1.0 - 2.0 | 1.1 |

## Облачные провайдеры

> **Workspace-фильтрация:** Провайдеры изолированы по `workspace_id`. Пользователи видят только провайдеров своего workspace. Подробнее: [[Cloud-LLM-Providers]].

### Настроенные провайдеры

Список всех добавленных облачных LLM провайдеров:
- Статус (включен/выключен)
- Провайдер по умолчанию (⭐)
- Кнопки: Тест / Редактировать / Удалить

### Добавление провайдера

1. Нажмите "Добавить провайдер"
2. Выберите тип провайдера
3. Введите API ключ
4. Выберите модель
5. (Опционально) Настройте VLESS прокси для Gemini
6. Нажмите "Сохранить"

### Поддерживаемые провайдеры

| Провайдер | Бесплатные модели | Платные модели |
|-----------|-------------------|----------------|
| **OpenRouter** | nemotron-3-nano, trinity-large, solar-pro-3 | gemini-2.0-flash, gpt-4o-mini |
| **Google Gemini** | — | gemini-2.0-flash, gemini-2.5-pro |
| **OpenAI** | — | gpt-4o, gpt-4o-mini |
| **Anthropic** | — | claude-opus-4-5, claude-sonnet-4 |
| **DeepSeek** | — | deepseek-chat, deepseek-coder |
| **Kimi** | — | kimi-k2, moonshot-v1-128k |

### VLESS прокси для Gemini

Для регионов с ограниченным доступом к Google API:

1. В модальном окне провайдера найдите секцию "VLESS Proxy"
2. Вставьте VLESS URL
3. Нажмите "Тест прокси" для проверки
4. Сохраните — все запросы к Gemini пойдут через прокси

Подробнее: [[VLESS-Proxy]]

## API

Все эндпоинты LLM защищены через `require_permission("llm", level)`. Уровни: `view` (просмотр), `edit` (изменение), `manage` (инфраструктура).

### Промпты, модель, параметры

| Endpoint | Уровень | Описание |
|----------|---------|----------|
| `GET /admin/llm/prompt` | `view` | Текущий системный промпт |
| `POST /admin/llm/prompt` | `edit` | Установить системный промпт |
| `GET /admin/llm/model` | `view` | Текущая модель |
| `POST /admin/llm/model` | `edit` | Сменить модель |
| `GET /admin/llm/history` | `view` | История диалога |
| `DELETE /admin/llm/history` | `edit` | Очистить историю |
| `GET /admin/llm/params` | `view` | Параметры генерации |
| `POST /admin/llm/params` | `edit` | Установить параметры |

### Бэкенд и модели

| Endpoint | Уровень | Описание |
|----------|---------|----------|
| `GET /admin/llm/backend` | `view` | Текущий бэкенд (vllm/cloud) |
| `POST /admin/llm/backend` | `edit` | Переключить бэкенд |
| `GET /admin/llm/models` | `view` | Доступные модели |
| `GET /admin/llm/vllm-model` | `manage` | Настроенная модель vLLM |
| `POST /admin/llm/vllm-model` | `manage` | Сменить модель vLLM (Docker) |

### Облачные провайдеры

| Endpoint | Уровень | Описание |
|----------|---------|----------|
| `GET /admin/llm/providers` | `view` | Список провайдеров (`manage` видит все) |
| `GET /admin/llm/providers/{id}` | `view` | Детали провайдера |
| `POST /admin/llm/providers` | `edit` | Создать провайдер |
| `PUT /admin/llm/providers/{id}` | `edit` | Обновить провайдер |
| `DELETE /admin/llm/providers/{id}` | `edit` | Удалить провайдер |
| `POST /admin/llm/providers/{id}/test` | `edit` | Тест провайдера |
| `POST /admin/llm/providers/{id}/set-default` | `edit` | Назначить по умолчанию |

### Персоны и пресеты

| Endpoint | Уровень | Описание |
|----------|---------|----------|
| `GET /admin/llm/personas` | `view` | Список персон |
| `GET /admin/llm/persona` | `view` | Текущая персона |
| `POST /admin/llm/persona` | `edit` | Установить персону |
| `GET /admin/llm/prompt/{persona}` | `view` | Промпт персоны |
| `POST /admin/llm/prompt/{persona}` | `edit` | Установить промпт персоны |
| `POST /admin/llm/prompt/{persona}/reset` | `edit` | Сбросить к дефолтному |
| `GET /admin/llm/presets` | `view` | Все пресеты |
| `GET /admin/llm/presets/{id}` | `view` | Конкретный пресет |
| `GET /admin/llm/presets/current` | `view` | Активный пресет |
| `POST /admin/llm/presets` | `edit` | Создать пресет |
| `PUT /admin/llm/presets/{id}` | `edit` | Обновить пресет |
| `DELETE /admin/llm/presets/{id}` | `edit` | Удалить пресет |
| `POST /admin/llm/presets/{id}/activate` | `edit` | Активировать пресет |

### Bridge и Proxy

| Endpoint | Уровень | Описание |
|----------|---------|----------|
| `GET /admin/llm/bridge/status` | `view` | Статус Claude Bridge |
| `POST /admin/llm/bridge/start` | `edit` | Запустить Bridge |
| `POST /admin/llm/bridge/stop` | `edit` | Остановить Bridge |
| `GET /admin/llm/proxy/status` | `view` | Статус VLESS прокси |
| `POST /admin/llm/proxy/test` | `manage` | Тест прокси |
| `GET /admin/llm/proxy/validate` | `manage` | Валидация VLESS URL |
| `POST /admin/llm/proxy/test-multiple` | `manage` | Тест нескольких прокси |
| `POST /admin/llm/proxy/reset` | `manage` | Сброс прокси |
| `POST /admin/llm/proxy/switch-next` | `manage` | Переключить прокси |

Подробнее о системе прав: [[RBAC]]

## Системный промпт

### Редактирование

1. Выберите персону
2. Отредактируйте промпт в текстовом поле
3. Нажмите "Сохранить"

### Сброс

Кнопка "Сбросить" возвращает промпт к значению по умолчанию для выбранной персоны.

---

← [[Services]] | [[TTS]] →

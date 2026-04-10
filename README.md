# Lua Agent Backend

Backend-часть локального AI-агента для генерации Lua-кода без внешних LLM API.

## Соответствие ТЗ

- Локальная open-source модель через Ollama
- Без внешних AI-вендоров в runtime
- Генерация Lua-кода по естественному языку
- Проверка результата через validator pipeline
- Одна итерация self-correction при неуспешной валидации
- История генераций и статистика в PostgreSQL

## Рекомендуемая модель

Для демо-контуров под ограничение `8 GB VRAM`:

```bash
ollama pull qwen2.5-coder:7b
```

Параметры запуска зафиксированы в `config/config.yaml`:

- `num_ctx=4096`
- `num_predict=256`
- `batch=1`
- `parallel=1`

## Структура

- `cmd/agent` — HTTP сервер и graceful shutdown
- `config/config.yaml` — конфиг сервиса
- `internal/api` — `POST /generate`, `GET /history`, `GET /stats`, `GET /health`
- `internal/agent` — plan -> generate -> validate -> correct
- `internal/llm` — клиенты к Ollama и embed API
- `internal/storage` — PostgreSQL storage layer
- `internal/validator` — syntax, security, MWS, sandbox, pipeline
- `migrations` — SQL миграции
- `docs/lua-agent-local-llm-task.md` — исходное ТЗ

## Быстрый старт

```powershell
cd lua-agent-backend
go mod tidy
go test ./...
go run ./cmd/agent
```

## API

### `POST /generate`

```json
{
  "session_id": "optional-session-id",
  "prompt": "Напиши Lua-скрипт, который суммирует массив чисел"
}
```

### `GET /history?limit=10`

Возвращает последние успешные генерации.

### `GET /stats`

Возвращает агрегированную статистику по генерациям.

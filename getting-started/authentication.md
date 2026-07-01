---
description: API-ключи sdv_*, переменные окружения и scopes chat / ws:run / ws:admin
icon: key
---

# Аутентификация и scopes

## API-ключ

SDK использует один ключ `sdv_*` для HTTP и WebSocket.

**Создание ключа:**

1. UI sdvordesk → Profile → API / SDK
2. Или `POST /api/api-keys` (нужна сессия пользователя)

```bash
curl -X POST https://your-desk.example.com/api/api-keys \
  -H "Authorization: Bearer <session-token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "my-bot", "scopes": ["chat", "ws:run"]}'
```

## Разрешение credentials в SDK

Порядок для **API key:**

1. Явный аргумент `api_key=`
2. `SDESK_API_KEY`

Порядок для **base URL:**

1. Явный `base_url=`
2. `SDESK_BASE_URL`
3. Дефолт: `https://sdvordesk-main.llmlabs.itlabs.io`

```bash
export SDESK_API_KEY="sdv_..."
# локальный сервер:
export SDESK_BASE_URL="http://localhost:3000"
```

Скопируйте `.env.example` → `.env` в проекте.

## Scopes

| Scope | Протокол | Что разрешено |
| --- | --- | --- |
| `chat` | HTTP | `/v1/chat/completions`, conversations, `/api/files*` |
| `ws:run` | WebSocket | `session.start/continue`, стрим, `/goal`, `agent.skills.list()` |
| `ws:admin` | WebSocket | MCP (`mcp.*`), install/toggle skills, marketplace admin |

{% hint style="info" %}
Минимум для полноценного агента с tools: **`chat` + `ws:run`**. Для программной настройки MCP при старте: **`ws:admin`**.
{% endhint %}

## Передача ключа в коде

{% tabs %}
{% tab title="Явно (рекомендуется в production)" %}
```python
from sddesk import Agent

with Agent.create(api_key="sdv_...", base_url="https://desk.example.com") as agent:
    ...
```
{% endtab %}

{% tab title="Из окружения" %}
```python
import os
from sddesk import Agent

with Agent.create(
    api_key=os.environ["SDESK_API_KEY"],
    base_url=os.environ.get("SDESK_BASE_URL"),
) as agent:
    ...
```
{% endtab %}

{% tab title="Локальный bridge (без ключа)" %}
```python
from sddesk import Agent, LocalAgentOptions

with Agent.create(local=LocalAgentOptions(cwd="/path/to/repo")) as agent:
    # bridge выдаёт ephemeral api_key автоматически
    ...
```
{% endtab %}
{% endtabs %}

## Ошибки аутентификации

| Симптом | Исключение | `is_retryable` |
| --- | --- | --- |
| Неверный ключ | `AuthError` | `False` |
| Истёкший ключ | `AuthError` | `False` |
| Нет scope для WS | `InsufficientScopeError` | `False` |
| 429 rate limit | `CursorAgentError` | `True` + `retry_after` |

См. [Обработка ошибок](../guides/error-handling.md).

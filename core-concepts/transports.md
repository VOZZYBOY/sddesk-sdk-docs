---
description: HTTP vs WebSocket — когда какой транспорт выбирать
icon: network-wired
---

# Транспорты: HTTP и WebSocket

## Сравнение

| | HTTP | WebSocket (`ws=True`) |
| --- | --- | --- |
| Endpoint | `POST /v1/chat/completions` | `wss://host/ws` |
| Scope | `chat` | `ws:run` / `ws:admin` |
| One-shot | `Agent.prompt` | — |
| Multi-turn | `session_id` как `conversation_id` | `session.start` / `session.continue` |
| Streaming | SSE (`stream=True`) | `session.partial`, `stream.message` |
| Thinking | нет отдельного канала | `StreamEvent.type == "thinking"` |
| Tools в стриме | ограничено | `type == "tool"` |
| Permissions | нет | `permission.request` |
| `/goal` | нет | `agent.set_goal()` |
| Skills / MCP API | HTTP skills через `skill_ids` | `agent.skills`, `agent.mcp` |
| Cancel | нет | `run.cancel()` |

## Когда HTTP

* Простой чат-бот без tools
* Интеграция с OpenAI-compatible клиентами
* Минимальные зависимости (без `[ws]`)

```python
result = Agent.prompt("Вопрос", model="auto")
```

## Когда WebSocket

* Нужны tools, permissions, автономный `/goal`
* Отдельный поток reasoning (`thinking`)
* Управление MCP/skills из кода

```python
with Agent.create(ws=True) as agent:
    agent.auto_approve_permissions()
    run = agent.send("Задача", stream=True)
```

## URL normalization

SDK нормализует base URL:

| Ввод | WebSocket URL |
| --- | --- |
| `https://desk.example.com` | `wss://desk.example.com/ws` |
| `http://localhost:3000` | `ws://localhost:3000/ws` |
| `wss://.../ws` | без изменений |

## Local bridge

`LocalAgentOptions` всегда использует WebSocket:

1. SDK spawn'ит headless Node (`SDVORD_HEADLESS=1`)
2. Читает JSON `sdvord_bridge` из stdout
3. Подключается с ephemeral `api_key`

Prefix session id: `local-*`.

## Протокол и версия

SDK содержит `PROTOCOL_VERSION` в `sddesk/protocol/_version.py`. Сверяйте с полем версии в `/api/health` сервера — при расхождении обновите SDK.

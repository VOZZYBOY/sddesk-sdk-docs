---
description: Агент с памятью сессии и MCP meet-viewer
icon: video
---

# Агент с памятью и meet-viewer

Пример: `examples/meet_viewer_memory_agent.py`

Демонстрирует:

* **Память** — `session_id` сохраняется в `~/.sddesk/meet_viewer_agent.json`, между запусками вызывается `Agent.resume`
* **MCP meet-viewer** — сервер marketplace sdvordesk (`meet_viewer_default`), tools для поиска записей Jitsi
* **WebSocket** — стриминг, tool events, `auto_approve_permissions`

## Требования

```bash
pip install "sddesk[ws]"
export SDESK_API_KEY="sdv_..."   # scopes: chat, ws:run (+ ws:admin для mcp.list)
```

1. API-ключ в [sdvordesk UI → API keys](https://sdvordesk-main.llmlabs.itlabs.io)
2. **OAuth meet-viewer**: UI → MCP → meet-viewer → Connect

## Запуск

```bash
# интерактивный REPL (/history, /new, /exit)
python examples/meet_viewer_memory_agent.py

# один запрос
python examples/meet_viewer_memory_agent.py \
  "Найди в meet-viewer записи комнаты TEAM-DAILY за 2026-06-30"

# сброс памяти
python examples/meet_viewer_memory_agent.py --new-session
```

{% hint style="warning" %}
`search_recordings` в meet-viewer требует **название комнаты и дату**. Запрос «покажи все встречи» без комнаты часто вернёт пустой результат.
{% endhint %}

## Как устроена память

```python
# Файл ~/.sddesk/meet_viewer_agent.json
{"session_id": "uuid-..."}
```

| Запуск | Поведение |
| --- | --- |
| Без `--new-session`, файл есть | `Agent.resume(session_id, ws=True)` |
| `--new-session` или файла нет | `Agent.create(ws=True)` — новая сессия |

После каждого turn `session_id` обновляется на диске.

## MCP meet-viewer

Скрипт вызывает `agent.mcp.list()` / `refresh()` и включает `meet_viewer_default`, если выключен (нужен `ws:admin`).

Агент получает system-hint использовать meet-viewer для вопросов про встречи.

Типичные tools: `mcp__meet-viewer__search_recordings`.

## HTTP fallback

```bash
python examples/meet_viewer_memory_agent.py --http
```

Только scope `chat`, память через HTTP-сессию, **без MCP tools**.

## Связанные страницы

* [MCP-серверы](../features/mcp.md)
* [Agent.resume](resume-sessions.md)
* [Каталог примеров](../examples/examples-index.md)

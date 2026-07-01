---
description: Python SDK для агента sdvordesk — Agent/Run поверх HTTP и WebSocket
icon: python
layout:
  width: wide
---

# sddesk Python SDK

**sddesk** — официальный Python SDK для [sdvordesk](https://gl.sdvor.com/ds/llmlabs/sdvordesk/sdvordesk-main). Модель `Agent` → `Run` → `RunResult` с паттернами one-shot, durable-сессий и resume.

{% hint style="info" %}
Агент выполняется **на сервере sdvordesk**, а не на вашей машине. Локальный runtime (`LocalAgentOptions`) поднимает headless-сервер в вашем `cwd`, но runner всё равно работает в subprocess sdvordesk.
{% endhint %}

**Версия SDK:** `0.4.0` · **Python:** `>=3.10` · **Лицензия:** MIT

## Что умеет SDK

| Возможность | Транспорт | Минимальный scope |
| --- | --- | --- |
| One-shot чат | HTTP | `chat` |
| Многоходовый диалог + SSE-стрим | HTTP | `chat` |
| Tools, thinking, permissions, `/goal` | WebSocket | `ws:run` |
| Skills marketplace, MCP admin | WebSocket | `ws:admin` |
| Локальный headless без Postgres | WS bridge | — (bridge key) |

## Установка за 30 секунд

```bash
pip install "sddesk[ws]"
export SDESK_API_KEY="sdv_..."
```

```python
from sddesk import Agent

result = Agent.prompt("Кратко опиши репозиторий")
print(result.status, result.content)
```

## Три паттерна вызова

<table data-view="cards">
  <thead>
    <tr>
      <th>Паттерн</th>
      <th data-card-target data-type="content-ref">Страница</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Agent.prompt(...)</code> — разовый запрос</td>
      <td><a href="guides/one-shot.md">One-shot</a></td>
    </tr>
    <tr>
      <td><code>Agent.create</code> + <code>send</code> — диалог, стрим</td>
      <td><a href="guides/durable-sessions.md">Durable sessions</a></td>
    </tr>
    <tr>
      <td><code>Agent.resume(session_id)</code> — продолжить сессию</td>
      <td><a href="guides/resume-sessions.md">Resume</a></td>
    </tr>
  </tbody>
</table>

## Архитектура

```
Ваш скрипт / CI / бот
        │
        ▼  HTTP  /v1/chat/completions
        │  или  WebSocket  /ws
        ▼
   sdvordesk server
        ├── LLM + ProcessRunner (tools)
        ├── workspace пользователя
        ├── skills (marketplace)
        ├── MCP (per-user store)
        └── sessions (история, goal state)
```

## Дальше

{% stepper %}
{% step %}
## Установка и ключ

[Установка](getting-started/installation.md) · [Аутентификация](getting-started/authentication.md)
{% endstep %}

{% step %}
## Быстрый старт

[Quickstart с примерами](getting-started/quickstart.md)
{% endstep %}

{% step %}
## Глубже: стрим, goal, MCP

[Стриминг](guides/streaming.md) · [Goal loop](guides/goal-loop.md) · [MCP](features/mcp.md)
{% endstep %}
{% endstepper %}

<a href="getting-started/quickstart.md" class="button primary">Быстрый старт</a>
<a href="reference/agent.md" class="button secondary">Справочник Agent</a>

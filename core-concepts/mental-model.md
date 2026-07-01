---
description: Agent, Run, RunResult, StreamEvent — иерархия SDK
icon: sitemap
---

# Ментальная модель Agent / Run

## Три уровня

```
Agent          — долгоживущее соединение (HTTP client или WS)
  └── Run      — один ход: prompt → ответ
        └── StreamEvent — куски стрима (text, thinking, tool, …)
```

### Agent

* Создаётся через `Agent.create`, `Agent.resume` или неявно в `Agent.prompt`
* Хранит `session_id` между вызовами `send()`
* Должен закрываться: `with Agent.create(...) as agent:` или `agent.close()`

### Run

* Возвращается из `agent.send(prompt, stream=...)`
* Один turn; может стримить события или блокироваться на `wait()`
* `run.cancel()` — только WS

### RunResult

* Финальный результат после `run.wait()` или `Agent.prompt`
* Поля: `status`, `content`, `session_id`, `model`, `error`, `iterations`

## Два вида «сессии»

| Термин SDK | На wire | Описание |
| --- | --- | --- |
| `session_id` / `conversation_id` | `session.id` | UUID диалога на сервере |
| `agent.session_id` | то же | Текущая привязка `Agent` |

После первого `send()` без явного id SDK захватывает `session_id` из ответа сервера и переиспользует его.

## Два вида ошибок

{% columns %}
{% column %}
### CursorAgentError (исключение)

Run **не начался**: auth, config, network.

```python
except CursorAgentError as e:
    if e.is_retryable:
        ...
```
{% endcolumn %}

{% column %}
### RunResult.status == "error"

Run **начался и упал**: tool error, runner error.

```python
result = run.wait()
if result.status == "error":
    print(result.error)
```
{% endcolumn %}
{% endcolumns %}

## Жизненный цикл (durable)

```mermaid
sequenceDiagram
    participant App
    participant Agent
    participant Server

    App->>Agent: create(ws=True)
    Agent->>Server: WS auth
    App->>Agent: send("task", stream=True)
    Agent->>Server: session.start
    Server-->>Agent: stream events
    App->>Agent: run.stream()
    App->>Agent: run.wait()
    Agent-->>App: RunResult
    App->>Agent: send("follow-up")
    Agent->>Server: session.continue
```

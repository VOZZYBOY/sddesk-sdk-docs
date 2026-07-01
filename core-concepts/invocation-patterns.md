---
description: Agent.prompt vs Agent.create+send vs Agent.resume
icon: code-branch
---

# Три паттерна вызова

Почти любая интеграция сводится к одному из трёх паттернов.

## 1. `Agent.prompt` — one-shot

**Когда:** скрипт, cron, CI step — «спросить и выйти».

```python
from sddesk import Agent

result = Agent.prompt(
    "Сгенерируй release notes",
    api_key="sdv_...",
    model="auto",
    skill_ids=["writing-plans"],
    conversation_id=None,  # новая сессия
)
```

* Автоматически закрывает HTTP-клиент
* `stream=False` всегда (blocking JSON)
* Возвращает `RunResult`, не `Run`

{% hint style="info" %}
Если сразу после `prompt` нужен второй ход — вы выбрали не тот паттерн. Используйте `create` + `send` или `resume` с `result.session_id`.
{% endhint %}

## 2. `Agent.create` + `send` — durable

**Когда:** стриминг, follow-up, goal, MCP.

```python
with Agent.create(api_key="sdv_...", ws=True) as agent:
    run = agent.send("Шаг 1", stream=True)
    for e in run.stream():
        ...
    run.wait()

    run2 = agent.send("Шаг 2")  # тот же session_id
    run2.wait()
```

**Обязательно:** context manager или `agent.close()`.

## 3. `Agent.resume` — через границу процесса

**Когда:** cron продолжает вчерашнюю сессию, webhook, CLI с сохранённым id.

```python
with Agent.resume("uuid-from-db", ws=True) as agent:
    agent.send("Продолжи").wait()
```

Для `local-*` sessions:

```python
with Agent.resume("local-abc", local=LocalAgentOptions(cwd="/same/path")) as agent:
    ...
```

## Матрица выбора

| Нужно | Паттерн |
| --- | --- |
| Один ответ, exit | `Agent.prompt` |
| Несколько реплик | `create` + `send` |
| Стрим + tools | `create(ws=True)` + `send(stream=True)` |
| Продолжить по id | `resume` |
| `/goal` | `create(ws=True)` + `set_goal` |
| Локально без API key | `create(local=...)` |

## Антипаттерны

| Плохо | Почему | Лучше |
| --- | --- | --- |
| `prompt` в цикле | новый HTTP client каждый раз | `create` + `send` |
| Стрим без `wait()` | неизвестен terminal status | всегда `wait()` |
| Забыть `close()` | утечка WS/HTTP | `with` |
| `resume` local без `cwd` | `CursorAgentError` | `LocalAgentOptions` |

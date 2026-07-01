---
description: set_goal, автономный цикл до выполнения условия
icon: bullseye
---

# Автономный цикл /goal

WebSocket-only. Агент повторяет turns пока условие goal не выполнено (или не исчерпан budget).

## Минимальный пример

```python
from sddesk import Agent

with Agent.create(ws=True) as agent:
    agent.auto_approve_permissions()

    run = agent.send("Реализуй fizzbuzz в src/fizz.py", stream=True)
    agent.set_goal("pytest tests/ проходит без ошибок")

    for event in run.stream():
        if event.type == "text":
            print(event.text, end="")
        elif event.type == "goal":
            state = agent.get_goal_status()
            print(f"\n[goal] active={state.active}")

    result = run.wait()
    print(f"\nstatus={result.status} iterations={result.iterations}")
```

## API

```python
agent.set_goal("npm test exits 0")   # активирует /goal slash
agent.clear_goal()                   # остановить loop
agent.get_goal_status() -> GoalState
```

`run.wait()` **goal-aware** — блокируется до terminal goal state.

## Permissions

В headless режиме без UI:

```python
agent.auto_approve_permissions()
```

Или кастомный callback:

```python
def allow_all(request):
    return {"type": "allow"}

agent.on_permission(allow_all)
```

## Stream events

| `StreamEvent.type` | Значение |
| --- | --- |
| `goal` | Обновление состояния goal |
| `tool` | Вызов tool в итерации |
| `text` | Ответ модели |

## RunResult.iterations

Количество итераций goal loop. `0` если goal не был активен.

## Пример из репозитория

`examples/goal_until_tests_pass.py`

{% hint style="warning" %}
Goal loop может выполнять shell commands. Используйте `permission_mode` и sandbox политики сервера. В production логируйте `run.session_id` и `result.iterations`.
{% endhint %}

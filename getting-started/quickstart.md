---
description: Быстрый старт sddesk — one-shot, стрим, resume, goal, async
icon: bolt
---

# Быстрый старт

{% hint style="info" %}
Все примеры предполагают `export SDESK_API_KEY="sdv_..."`. Для WS: `pip install "sddesk[ws]"` и scope `ws:run`.
{% endhint %}

## 1. One-shot

```python
from sddesk import Agent

result = Agent.prompt("Кратко: что делает модуль auth?")
print(result.status)    # finished
print(result.content)   # текст ответа
print(result.session_id)  # uuid — можно resume позже
```

## 2. Диалог со стримингом

```python
from sddesk import Agent

with Agent.create(ws=True) as agent:
    run = agent.send("Рефакторни auth.py", stream=True)
    for event in run.stream():
        if event.type == "text":
            print(event.text, end="", flush=True)
        elif event.type == "thinking":
            print(f"\n[reasoning] {event.text}", end="", flush=True)
    result = run.wait()
    print(f"\n\nstatus={result.status} session={result.session_id}")

    # Follow-up — контекст сохраняется
    run2 = agent.send("Напиши regression-тест")
    print(run2.wait().content)
```

{% hint style="warning" %}
**Всегда вызывайте `run.wait()`** после стрима. Без `wait()` вы не узнаете финальный `status` и можете потерять `session_id` в HTTP streaming.
{% endhint %}

## 3. Resume сессии

```python
from sddesk import Agent

SESSION = "ваш-uuid-из-предыдущего-run"

with Agent.resume(SESSION, ws=True) as agent:
    run = agent.send("Обнови changelog")
    print(run.wait().content)
```

## 4. Goal loop (`/goal`)

```python
from sddesk import Agent

with Agent.create(ws=True) as agent:
    agent.auto_approve_permissions()
    run = agent.send("Добавь функцию fizzbuzz", stream=True)
    agent.set_goal("npm test exits 0")
    for event in run.stream():
        if event.type == "text":
            print(event.text, end="")
        elif event.type == "tool":
            print(f"\n[tool: {event.name}]")
    result = run.wait()
    print(f"\niterations={result.iterations} status={result.status}")
```

## 5. Локальный runtime

```python
from sddesk import Agent, LocalAgentOptions

with Agent.create(local=LocalAgentOptions(cwd="/path/to/project")) as agent:
    run = agent.send("Перечисли файлы в src/", stream=True)
    for e in run.stream():
        if e.type == "text":
            print(e.text, end="")
    print(run.wait().session_id)  # local-...
```

Требует собранный sdvordesk. См. [Локальный runtime](../guides/local-runtime.md).

## 6. Async

```python
import asyncio
from sddesk import AsyncAgent

async def main():
    async with AsyncAgent.create(api_key="sdv_...", ws=True) as agent:
        run = await agent.send("Привет", stream=True)
        async for event in run.stream():
            if event.type == "text":
                print(event.text, end="")
        print(await run.wait())

asyncio.run(main())
```

## Обработка ошибок (шаблон)

```python
import sys
from sddesk import Agent, CursorAgentError

try:
    with Agent.create(ws=True) as agent:
        run = agent.send("Задача")
        result = run.wait()
        if result.status == "error":
            print(f"run failed: {result.error}", file=sys.stderr)
            sys.exit(2)
except CursorAgentError as e:
    print(f"startup failed: {e} (retryable={e.is_retryable})", file=sys.stderr)
    sys.exit(1)
```

| Код выхода | Значение |
| --- | --- |
| `0` | `result.status == "finished"` |
| `1` | `CursorAgentError` — запуск не состоялся |
| `2` | `result.status == "error"` — run выполнился, но упал |

## Примеры в репозитории

| Скрипт | Паттерн |
| --- | --- |
| `examples/one_shot.py` | `Agent.prompt` |
| `examples/streaming_refactor.py` | WS streaming |
| `examples/resume_existing_session.py` | `Agent.resume` |
| `examples/goal_until_tests_pass.py` | `/goal` |
| `examples/meet_viewer_memory_agent.py` | Память + MCP meet-viewer |

<a href="../examples/examples-index.md" class="button secondary">Каталог примеров</a>

---
description: Agent.create и agent.send — многоходовые сессии
icon: comments
---

# Диалог: Agent.create + send

```python
from sddesk import Agent

with Agent.create(api_key="sdv_...", ws=True, skill_ids=["test-driven-development"]) as agent:
    r1 = agent.send("Шаг 1", stream=True)
    for e in r1.stream():
        if e.type == "text": print(e.text, end="")
    r1.wait()

    r2 = agent.send("Шаг 2 — помни контекст")
    print(r2.wait().content)
```

`agent.session_id` общий для всех `send()` внутри context manager.

HTTP без WS:

```python
with Agent.create() as agent:
    agent.send("a").wait()
    agent.send("b").wait()  # тот же conversation_id
```

См. [Стриминг](streaming.md), [Resume](resume-sessions.md).

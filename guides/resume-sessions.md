---
description: Agent.resume — продолжение по session_id
icon: rotate-right
---

# Продолжение сессии: Agent.resume

```python
from sddesk import Agent

SESSION_ID = "550e8400-e29b-41d4-a716-446655440000"

with Agent.resume(SESSION_ID, ws=True) as agent:
    run = agent.send("Продолжи с того места")
    print(run.wait().content)
```

Сохраняйте `RunResult.session_id` после каждого turn:

```python
result = Agent.prompt("start")
db.save(user_id, result.session_id)

# позже:
with Agent.resume(db.load(user_id), ws=True) as agent:
    ...
```

Local: см. [Локальный runtime](local-runtime.md).

`examples/resume_existing_session.py`

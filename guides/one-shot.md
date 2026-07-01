---
description: Agent.prompt — разовый HTTP запрос
icon: message
---

# One-shot: Agent.prompt

См. [Быстрый старт](../getting-started/quickstart.md#1-one-shot) и `examples/one_shot.py`.

```python
from sddesk import Agent, CursorAgentError
import sys

try:
    result = Agent.prompt(
        "Что такое sdvordesk?",
        model="auto",
        skill_ids=["using-superpowers"],
        temperature=0.2,
    )
except CursorAgentError as e:
    sys.exit(1)

if result.status != "finished":
    sys.exit(2)
print(result.content)
```

Параметры: `conversation_id` для продолжения в one-shot, `project_id`, `system` prompt.

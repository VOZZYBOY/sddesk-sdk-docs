---
description: CursorAgentError, RunResult errors, retry policy
icon: triangle-exclamation
---

# Обработка ошибок

## Две категории ошибок

{% tabs %}
{% tab title="Startup failure — исключение" %}
Run **не выполнился**.

```python
from sddesk import CursorAgentError, AuthError

try:
    agent = Agent.create(api_key="bad")
except AuthError as e:
    assert e.is_retryable is False
except CursorAgentError as e:
    ...
```
{% endtab %}

{% tab title="Run failure — RunResult" %}
Run **выполнился и упал**.

```python
result = run.wait()
if result.status == "error":
    print(result.error)
    sys.exit(2)
```
{% endtab %}
{% endtabs %}

## Иерархия исключений

```
CursorAgentError
├── AuthError
├── ConnectionError
└── InsufficientScopeError
```

### Поля `CursorAgentError`

| Поле | Тип | Описание |
| --- | --- | --- |
| `message` | `str` | Текст ошибки |
| `is_retryable` | `bool` | Можно ли retry |
| `retry_after` | `float \| None` | Секунды (HTTP 429) |
| `status_code` | `int \| None` | HTTP status |

## Retry policy (HTTP)

| Status | `is_retryable` |
| --- | --- |
| 401, 403 | `False` |
| 429 | `True` + `retry_after` |
| 5xx | `True` |
| Network timeout | `True` |

SDK автоматически retry с exponential backoff для retryable HTTP errors.

## Invalid model

Несуществующая модель → `CursorAgentError(is_retryable=False)` (не бесконечный retry).

## Production template

```python
import sys
from sddesk import Agent, CursorAgentError

def run_agent_turn(prompt: str) -> int:
    try:
        with Agent.create(ws=True) as agent:
            run = agent.send(prompt, stream=True)
            for _ in run.stream():
                pass
            result = run.wait(timeout=300)
    except CursorAgentError as e:
        if e.is_retryable and e.retry_after:
            time.sleep(e.retry_after)
            # один retry...
        print(f"startup: {e}", file=sys.stderr)
        return 1

    if result.status == "finished":
        print(result.content)
        return 0
    if result.status == "cancelled":
        return 130
    print(f"run error: {result.error}", file=sys.stderr)
    return 2
```

## WS-specific

| Событие | Эффект |
| --- | --- |
| `auth.error` | `CursorAgentError` при connect |
| `runner.error` | `RunResult.status == "error"` |
| `session.status: error` | terminal error |

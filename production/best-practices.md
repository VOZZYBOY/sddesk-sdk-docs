---
description: Production checklist для sddesk интеграций
icon: shield-halved
---

# Лучшие практики

## 1. Всегда dispose

```python
with Agent.create(...) as agent:
    ...
```

## 2. Два exit code

| Code | Причина |
| --- | --- |
| 1 | `CursorAgentError` |
| 2 | `result.status == "error"` |
| 0 | `finished` |

## 3. Логируйте session_id

```python
run = agent.send(prompt)
logger.info("run started session=%s", agent.session_id)
result = run.wait()
```

## 4. Явный api_key в shared infra

Не полагайтесь на ambient env в multi-tenant сервисах.

## 5. wait() после stream

Обязательно вызывайте `run.wait()` после `run.stream()` — иначе финальный `status` и `session_id` могут быть недоступны.

## 6. Retry только is_retryable

```python
except CursorAgentError as e:
    if e.is_retryable:
        time.sleep(e.retry_after or 2)
```

## 7. WS scope planning

| Use case | Scopes |
| --- | --- |
| Chat bot | `chat` |
| Agent + tools | `chat`, `ws:run` |
| MCP bootstrap | + `ws:admin` |

## 8. Goal loop safety

`auto_approve_permissions()` только в trusted CI, не в user-facing без sandbox.

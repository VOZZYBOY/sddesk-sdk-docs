---
description: permission.request и auto_approve в headless режиме
icon: lock-open
---

# Разрешения (permissions)

WebSocket-only. Когда агент вызывает опасный tool, сервер шлёт `permission.request`.

## Auto-approve (CI / trusted)

```python
with Agent.create(ws=True) as agent:
    agent.auto_approve_permissions()
    agent.send("npm test").wait()
```

Эквивалент автоматического `permission.response` с `allow`.

## Custom callback

```python
def my_handler(request: dict) -> dict:
    tool = request.get("payload", {}).get("toolName")
    if tool == "run_terminal_cmd":
        return {"type": "allow"}
    return {"type": "deny"}

agent.on_permission(my_handler)
```

## StreamEvent

```python
for event in run.stream():
    if event.type == "permission":
        # event.raw — полный request
        ...
```

## Permission modes (server-side)

Через `send(..., permission_mode=...)` если поддерживается сервером. Дефолт headless: `bypassPermissions` на wire для SDK auto-allow path.

{% hint style="danger" %}
`auto_approve_permissions()` в user-facing боте без sandbox = произвольное выполнение команд на сервере.
{% endhint %}

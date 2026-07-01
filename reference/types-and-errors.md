---
description: Dataclasses и исключения SDK
icon: cube
---

# Типы и исключения

## Options

```python
@dataclass
class LocalAgentOptions:
    cwd: str
    server_entry: str | None = None

@dataclass
class AgentOptions:
    api_key: str | None = None
    base_url: str | None = None
    model: str | None = None
    timeout: float = 120.0
    default_headers: dict[str, str] = field(default_factory=dict)
    extra: dict[str, Any] = field(default_factory=dict)

@dataclass
class ChatTurnOptions:
    model: str | None = None
    conversation_id: str | None = None
    project_id: str | None = None
    skill_ids: list[str] | None = None
    stream: bool = False
    temperature: float | None = None
    attachments: list[dict[str, Any]] | None = None
```

## Exceptions

```python
CursorAgentError(message, is_retryable=False, retry_after=None, status_code=None)
AuthError          # 401 invalid key
ConnectionError    # network
InsufficientScopeError  # missing ws:run etc.
```

## Goal

```python
@dataclass
class GoalState:
    active: bool
    condition: str | None
    ...
```

## Bridge

```python
launch_bridge(workspace, server_entry=None) -> BridgeConnection
detect_runtime_from_id(session_id) -> "local" | "remote"
```

Полный markdown reference: `docs/api.md` в репозитории.

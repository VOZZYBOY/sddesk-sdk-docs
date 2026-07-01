---
description: Справочник Agent — prompt, create, resume, send и lifecycle
icon: robot
---

# Agent

Класс `sddesk.Agent` — главная точка входа SDK.

## Class methods

### `Agent.prompt`

```python
@classmethod
def prompt(
    cls,
    prompt: str,
    *,
    api_key: str | None = None,
    base_url: str | None = None,
    model: str | None = None,
    conversation_id: str | None = None,
    project_id: str | None = None,
    skill_ids: list[str] | None = None,
    temperature: float | None = None,
    timeout: float = 120.0,
    system: str | None = None,
) -> RunResult
```

One-shot HTTP `POST /v1/chat/completions`. Ресурсы освобождаются автоматически.

### `Agent.create`

```python
@classmethod
def create(
    cls,
    *,
    api_key: str | None = None,
    base_url: str | None = None,
    model: str | None = None,
    timeout: float = 120.0,
    default_headers: dict[str, str] | None = None,
    ws: bool = False,
    skill_ids: list[str] | None = None,
    mcp_servers: list[dict[str, Any]] | None = None,
    local: LocalAgentOptions | None = None,
) -> Agent
```

| Параметр | Описание |
| --- | --- |
| `ws` | WebSocket transport |
| `skill_ids` | Дефолтные skills для `send()` (WS) |
| `mcp_servers` | Inline MCP configs → `mcp.add` при connect (`ws:admin`) |
| `local` | Headless bridge, `ws=True` implicit |

### `Agent.resume`

```python
@classmethod
def resume(
    cls,
    session_id: str,
    *,
    api_key: str | None = None,
    base_url: str | None = None,
    model: str | None = None,
    timeout: float = 120.0,
    ws: bool = False,
    local: LocalAgentOptions | None = None,
) -> Agent
```

Устанавливает `agent._session_id` до первого `send()`.

## Instance methods

### `send`

```python
def send(
    self,
    prompt: str,
    *,
    stream: bool = False,
    model: str | None = None,
    conversation_id: str | None = None,
    project_id: str | None = None,
    skill_ids: list[str] | None = None,
    temperature: float | None = None,
    attachments: list[dict[str, Any]] | None = None,
    system: str | None = None,
    cwd: str | None = None,
    time_zone: str | None = None,
) -> Run
```

HTTP: `conversation_id` или `agent.session_id`. WS: `session.start` / `session.continue`.

### Goal loop (WS only)

```python
def set_goal(self, condition: str) -> None
def clear_goal(self) -> None
def get_goal_status(self) -> GoalState
```

### Permissions (WS only)

```python
def on_permission(self, callback: Callable) -> None
def auto_approve_permissions(self) -> None
```

### History & sessions

```python
def load_history(self) -> list[Any]
def delete_session(self, session_id: str | None = None) -> None  # WS
def list_file_changes(self) -> list[FileChange]
```

### Artifacts

```python
def list_artifacts(self, path: str = "") -> list[FileEntry]
def read_artifact(self, path: str) -> bytes
def download_artifact(self, path: str, dest: str) -> None
```

Свойство `agent.artifacts` — `ArtifactsResource`.

## Properties

| Property | Тип | Описание |
| --- | --- | --- |
| `session_id` | `str \| None` | Текущая сессия |
| `base_url` | `str` | URL сервера |
| `is_ws` | `bool` | WS transport |
| `skills` | `SkillsResource` | WS only |
| `mcp` | `McpResource` | WS + `ws:admin` |

## Context manager

```python
def __enter__(self) -> Agent
def __exit__(self, *args) -> None  # closes HTTP/WS, terminates bridge
def close(self) -> None
```

## AsyncAgent

Зеркало с `async with`, `await agent.send()`, `async for event in run.stream()`.

```python
async with AsyncAgent.create(api_key="...", ws=True) as agent:
    run = await agent.send("hi", stream=True)
    async for e in run.stream(): ...
    await run.wait()
```

Нет classmethods `prompt` / `resume` на `AsyncAgent` — используйте sync `Agent` или обёртку.

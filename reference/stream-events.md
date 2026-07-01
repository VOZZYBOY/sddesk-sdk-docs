---
description: StreamEvent types — text, thinking, tool, permission, goal, status
icon: stream
---

# StreamEvent

Нормализованное событие стрима. Отдельно от сырого WS payload.

```python
@dataclass
class StreamEvent:
    type: str
    text: str | None = None
    raw: Any = None
    session_id: str | None = None
    name: str | None = None
```

## Типы событий

| `type` | Источник | `text` / `name` | В `RunResult.content`? |
| --- | --- | --- | --- |
| `text` | SSE delta, WS `session.partial.text`, `stream.message` | assistant delta | **Да** (accumulated) |
| `thinking` | WS `session.partial.thinkingText` | reasoning delta | **Нет** |
| `tool` | WS tool events | `name` = tool name | Нет |
| `permission` | `permission.request` | — | Нет |
| `goal` | goal loop updates | — | Нет |
| `status` | `session.status` | — | Нет |

{% hint style="info" %}
`thinking` и `text` — **разные каналы**. `run.iter_text()` и `result.content` содержат только ответ ассистента, не reasoning.
{% endhint %}

## Factory methods

```python
StreamEvent.text_chunk(text, session_id=None)
StreamEvent.thinking_chunk(text, session_id=None)
StreamEvent.tool_event(name, session_id, raw)
StreamEvent.permission_event(session_id, raw)
StreamEvent.goal_event(session_id, raw)
StreamEvent.status_event(session_id, raw)
```

## Пример обработки

```python
for event in run.stream():
    match event.type:
        case "text":
            print(event.text, end="", flush=True)
        case "thinking":
            log_reasoning(event.text)
        case "tool":
            print(f"\n🔧 {event.name}")
        case "permission":
            handle_permission(event.raw)
        case "goal":
            print(f"\n🎯 goal update")
        case "status":
            pass  # terminal handled in wait()
```

## HTTP vs WS

| Event | HTTP SSE | WebSocket |
| --- | --- | --- |
| `text` | ✓ | ✓ |
| `thinking` | ✗ | ✓ |
| `tool` | ✗ | ✓ |
| `permission` | ✗ | ✓ |
| `goal` | ✗ | ✓ |

## Partial delta tracking

WS `session.partial` приходит **кумулятивно**. SDK использует `PartialDeltaTracker` — выдаёт только дельты, без дублирования текста в `StreamEvent`.

## Сырой протокол

Для отладки: `run.events()` на низкоуровневых путях. Публичный API — `stream()` / `StreamEvent`.
